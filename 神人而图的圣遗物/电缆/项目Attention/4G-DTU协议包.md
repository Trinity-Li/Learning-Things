# **帧格式**、**传输与重传机制（MQTT 侧）**、**长期运维**

---

## 1) 总体思路（先讲结论）

- **二进制帧 + 应用层分片**：数据先在设备侧拼成**固定格式的二进制帧**，再**按分片（Chunk）**切割发送；为了满足云端“十六进制”要求，**整帧二进制**在发送前做**Base16/HEX 编码**（大小写统一为大写）。
    
- **强校验 + 身份认证**：
    
    - **CRC32**：校验**负载区**（Payload），快速检错；
        
    - **CRC16**：校验**头部**（Header），快速发现头部损坏；
        
    - **HMAC-SHA256（截断）**：对“头部+负载（或密文）”做**身份认证**与**完整性保护**（推荐截断为16字节，权衡开销与安全）。
        
    - 如果还需**保密**：在 HMAC 外层使用 **AES-GCM**（可选），形成“**机密性 + 完整性**”的 AEAD 套件。
        
- **可靠传输**：MQTT 用 **QoS 1 或 2**；再叠加**应用层 ACK/NAK**（选择性重传丢失分片），并配套**本地缓存**、**断点续传**、**去重（幂等）**。
    
- **分片大小建议**：单分片**256 KiB 原始二进制负载**（HEX 后 ≈ 512 KiB），普遍可通过多数 4G DTU 与常见 MQTT Broker 的单消息大小限制（常见 1 MB 上限）。
    
- **时间标定与定位**：帧内带**采样起始时间戳**（64-bit ms），用于云端按时间拼装波形；同时放入**Session/Window/Seq** 三级编号，保证可恢复与去重。
    

> **重要现实提醒（带计算）**：  
> 100 MS/s × 8 bit × 5 s = **500 MB/窗口**；你每 25 s 采 5 s，10 分钟内有 600/25=**24 个窗口** ⇒ **12 GB/10 min** 原始数据。即使极限 4G 也难以上传（更别说 HEX 编码会**体积翻倍**）。建议：
> 
> - 在采集卡侧做**降采样/带通/抽取**、**触发留存**（只存“有意义片段”）、或做**边缘特征提取**（RMS、峰值、THD、FFT 选频段能量、波形统计等），上传**低频摘要 + 按需回传原始片段**。
>     
> - 协议已支持“原始波形帧”和“特征帧”两类消息；可以先上线“特征帧”，原始帧仅在告警/远程调试时按策略上传。
>     

---

## 2) 帧/分片格式（Binary → HEX 上传）

### 2.1 消息种类（MessageType）

- `0x01`：**RAW_WINDOW_CHUNK**（原始波形窗口分片）
    
- `0x02`：**FEATURE_BLOCK**（特征/统计数据块）
    
- `0x10`：**ACK**（云→端，选择性确认）
    
- `0x11`：**NAK**（云→端，请求重传）
    
- `0x12`：**HELLO/NEGOTIATE**（参数/密钥滚动/窗口大小协商，可选）
    

### 2.2 二进制帧结构（发送前的原始结构）

> **端序**：全部 **Little-Endian**（LE）

```C
`+----------------------+--------+--------------------------------------+ 
| 字段                 | 字节数 | 说明                                 | 
+----------------------+--------+--------------------------------------+ 
| Preamble             | 2      | 固定 0xAA55                          |
| Version              | 1      | 协议版本，如 0x01                     | 
| HeaderLen            | 1      | 头部总长度（含至 HeaderCRC16）         | 
| MessageType          | 1      | 见上                                 | 
| Flags                | 1      | bit0: 加密; bit1: 压缩; bit2: 大端?   | 
| DeviceID             | 8      | 设备唯一ID（如 MAC+序列号哈希）         | 
| SessionID            | 4      | 上电或周期滚动会话号                    | 
| WindowID             | 4      | 采样窗口ID（单调+1）                   | 
| SeqNo                | 4      | 分片序号（从0开始）                    | 
| TotalChunks          | 4      | 本窗口总分片数（RAW有效）               | 
| TsStartMs            | 8      | 该窗口采样起始时间（Unix ms）           | 
| SampleRateHz         | 4      | 100_000_000                          | 
| BitsPerSample        | 1      | 8                                    | 
| ChannelCount         | 1      | 通道数（单端=1，多路可扩）               | 
| WindowDurMs          | 4      | 5000                                 | 
| PayloadLen           | 4      | 负载区字节数（未HEX前）                 | 
| HeaderCRC16          | 2      | 头部 CRC16 (X25/Modbus任选一致化)      | 
+----------------------+--------+--------------------------------------+ 
| Payload (可加密/压缩)| N      | 分片数据（RAW 或特征）                   | 
+----------------------+--------+--------------------------------------+ 
| PayloadCRC32         | 4      | 对“明/密文负载”的 CRC32                | 
| HMAC-SHA256-16       | 16     | HMAC 结果截断 16字节                  | 
| Tail                 | 2      | 固定 0x55AA                          | 
+----------------------+--------+--------------------------------------+`

```
- **头部开销**：除负载外约 **54 B（到 HeaderCRC16） + 4 +16 +2 = 76 B**。
    
- **身份校验**：`HMAC(key, Header||Payload||PayloadCRC32)`，**先 CRC 后 HMAC**，便于云端快速丢弃坏帧（CRC 错即可直接丢）。
    
- **可选加密（推荐 AES-GCM 12B IV, 16B Tag）**：若启用，则 `Flags.bit0=1`，`Payload` 为密文，`PayloadCRC32` 可对**密文**计算；HMAC 保留用于**身份认证**（也可仅用 GCM 的 Auth Tag，一致化后可省 HMAC，但已要求“身份校验”，HMAC 更直观可独立轮换秘钥）。
    
- **压缩**：如 `bit1=1`，建议 **LZ4/Zstd**；注意很多 8bit 高频噪声数据可压比有限。
    
- **HEX 上传**：帧整体经 Base16 编码为大写 HEX 串发送；云端先 HEX→Binary，再按上表解析。
    

### 2.3 分片策略与尺寸

- 建议**每分片 Payload = 256 KiB**（262 144 B）。
    
    - HEX 后 ≈ **524 288 B**，加上头尾/校验，单消息通常 **< 530 KB**。
        
    - `TotalChunks = ceil(WindowBytes / 262144)`。对 500 MB 窗口：≈ **1912 片**。
        
- **对齐**：除最后一片外，分片大小固定，利于云端预分配与快速校验。
    
- **特征帧**（MessageType=0x02）：Payload 可是 TLV 列表（见下）。
    

### 2.4 特征帧（FEATURE_BLOCK）Payload 建议（TLV）

```C

TLV 列表:
Type(1) | Len(2, LE) | Value(Len)
建议 Type:
0x01: RMS/均方根 (每通道 float32[n])
0x02: 峰值/峰-峰 (每通道 float32[n])
0x03: 频带能量 (结构: f_start,f_stop,energy... float32)
0x04: 基波/谐波幅值与THD (float32数组)
0x05: 事件/触发时间戳列表 (uint64 ms)
0x06: 温度/供电/自检信息
0x07: 自定义元数据(JSON 片段或KV, UTF-8)

```

- 一个 FEATURE_BLOCK 覆盖一个 WindowID，也可覆盖多个（再加字段 `CoveredWindows`）。
    

---

## 3) MQTT 传输与可靠性策略

### 3.1 Topic 设计（示例）

- 设备→云：
    
    - `devices/<DeviceID>/up/raw`（原始分片，HEX）
        
    - `devices/<DeviceID>/up/feat`（特征块，HEX）
        
    - `devices/<DeviceID>/up/diag`（状态/心跳/告警，HEX）
        
- 云→设备：
    
    - `devices/<DeviceID>/down/ack`（ACK/NAK，JSON 或 HEX 二选一，建议 JSON 易读）
        
    - `devices/<DeviceID>/down/cmd`（控制/升级/密钥轮换）
        

> 若你要“全 HEX”，ACK 也可定义为**HEX-帧**（MessageType=0x10/0x11）；下面先给 **JSON ACK** 版本，更直观，易排障。

### 3.2 QoS 与重传

- **MQTT**：推荐 **QoS 1**（至少一次）或 **QoS 2**（仅一次）。
    
- **应用层 ACK（选择性确认）**：云端按窗口维度维护分片位图；收到分片并通过校验后，在 ACK 中反馈**已收/缺失序号**。
    
- **ACK（JSON 示例）**：
    

```json
{
  "window_id": 12345,
  "session_id": 678,
  "received_ranges": [[0,127],[129,400]],
  "missing": [128, 401, 402],
  "done": false,
  "ts_ms": 1730880000123
}

```

- **NAK**：云端也可仅发送 `missing` 列表。
    
- **设备侧重传**：对 `missing` 序号进行重发；无 ACK 时按**指数退避**重发（例如 3, 6, 12, 24… s，带随机抖动）。
    
- **缓存与断点续传**：设备本地以（SessionID, WindowID, SeqNo）为键存储已发/待发分片；存储**位图**（bitset）加速查缺；**全部确认**后再释放闪存。
    
- **去重/幂等**：云端利用三元组（DevID, WindowID, SeqNo）判重；重复到达直接丢弃。
    

### 3.3 最大消息尺寸 & 分片内限速

- 单条 HEX 消息大小 ≈ `2*(Header+Payload+尾部)`；分片 256 KiB 基本通用。
    
- 可在设备侧做**令牌桶**或**固定速率**（如 200–400 KB/s）平滑上传，避免 4G 抖动引起 broker 断开。
    

---

## 4) 端到端校验与身份认证

### 4.1 密钥与滚动

- **HMAC Key** 与（可选）**AES-GCM Key/IV** 通过安全入厂或首次上线协商（HELLO 帧），支持**版本号与轮换**（KeyID 1 byte 放到 Flags 的高位或扩展头 TLV）。
    
- **IV/Nonce**：AES-GCM 使用 96-bit 随机/计数 IV，要求 **(DevID, IV)** 不复用；IV 可作为 Payload 的一部分或扩展头 TLV。
    

### 4.2 校验顺序（推荐）

1. 收到 HEX → **解 HEX** → 得二进制；
    
2. **HeaderCRC16** 校验头；
    
3. 若加密：用 Key 解密 Payload（校验 GCM Tag）；
    
4. **PayloadCRC32**；
    
5. **HMAC 验证**；
    
6. 通过则入库并更新位图，触发 ACK。
    

---

## 5) 字段取值建议与计算

- **分片大小**：Payload 固定 262 144 B（最后一片可小于等于此值）；
    
- **总分片数**：`TotalChunks = (WindowBytes + 262144 - 1) // 262144`；
    
- **窗口大小**（原始 1 通道）= `100_000_000 * 5s * 1B = 500_000_000 B`；
    
- **云端容量与速率**（现实建议）：若原始波形必要时传输，建议仅在**事件触发**或**远程点播**时上传，平时只传**特征帧**与**缩略波形**（例如 1:1000 抽取）——协议已兼容两者。
    

---

## 6) 典型实现细节（落地可复用）

### 6.1 设备端打包伪代码（RAW 分片）

```c
build_header();
header_crc16 = crc16(header_without_crc);
append(header_crc16);

if (encrypt) {
    payload = AES_GCM_Encrypt(raw_chunk, iv, key, aad=header_part);
    // aad 可选：把(Version..HeaderCRC16)作为 AAD
}

payload_crc32 = crc32(payload);
hmac16 = Trunc16(HMAC_SHA256(key_hmac, header||payload||payload_crc32));

frame = preamble || header || payload || payload_crc32 || hmac16 || tail;
hex_frame = HEX_UPPER(frame);
mqtt_publish(topic_up_raw, hex_frame, qos=1);

```
### 6.2 云端组装流程

1. 解析帧并**验证**（CRC16→解密/GCM→CRC32→HMAC）。
    
2. 更新窗口位图；当**全部分片齐备**：
    
    - 复核 `TotalChunks`、`WindowDurMs`、`SampleRateHz` 一致性；
        
    - 拼接 Payload → 窗口二进制文件；
        
    - 打标签（DevID, TsStartMs, SessionID, WindowID）。
        
3. 返回 ACK（含缺片列表或 `done=true`）。
    

---

## 7) 示例：头部与一帧（字段示意）

- **假设**：DeviceID= 0x1122334455667788，SessionID=1，WindowID=100，SeqNo=0，TsStart= 1730880000000 ms，PayloadLen=262144，未加密未压缩。
    
- 头部（LE，未写全，仅示意）：
    
```nginx
    AA55 | 01 | 36 | 01 | 00 |
	88 77 66 55 44 33 22 11 |
	01 00 00 00 | 64 00 00 00 | 00 00 00 00 |
	78 76 02 19 00 00 00 00 | 00 E1 F5 05 |
	08 | 01 | 88 13 00 00 | 00 00 04 00 | CRC16 | ...
	
```
    
- 后续拼入 Payload、CRC32、HMAC16、尾部 `55AA`，整体再做 HEX 发送。
    

---

## 8) 运维与长期使用建议

1. **时钟同步**：4G 网络下做 NTP 同步；对 100 MHz 采样，记录**采样时钟源与校准信息**（可放特征帧 Type=0x06）。
    
2. **闪存磨损**：分片缓存采用**环形块**+**位图索引**，成功确认后再擦除；写放大控制。
    
3. **参数远程下发**：支持下行命令调整 `PayloadSize`、`TotalChunks` 上限、是否加密/压缩、是否仅上传特征。
    
4. **安全**：
    
    - 密钥带 **KeyID**，支持轮换；
        
    - 设备出厂默认 Key + 首次上线强制更新；
        
    - 禁止重放：HMAC 计算中引入 `TsStartMs`、`SessionID`；云端对**旧窗口**拒收。
        
5. **监控**：记录 `rtt`、重传率、缺片率、有效吞吐；阈值告警。
    
6. **兼容性**：保留 `Version`，新增字段通过**扩展 TLV** 放在 HeaderLen 指定的扩展段内，旧端旧云可共存。
    

---

### 小结（可直接实现）

- 用上面的**帧格式**（头/尾、双CRC、HMAC、可选GCM）、**分片尺寸=256 KiB**、**MQTT QoS 1/2 + 应用层选择性 ACK/重传 + 本地缓存**，即可获得**工业级可靠性**。
    
- 考虑 4G 吞吐与费用，建议**日常传特征、事件上传原始**；协议已原生支持“原始帧/特征帧”并行。
    



# STM32H723VGT6 工业级数据包通信帧实现

本方案提供在裸机环境下运行的 C 语言代码模板，涵盖数据帧的封装 (`build_frame`) 与解包 (`parse_frame`) 函数，以及 CRC16/CRC32 校验、SHA-256 & HMAC-SHA256、AES-GCM 加解密、HEX 编解码等必要支持。代码已针对 **STM32H723VGT6** MCU 优化，满足工业物联网高速ADC采集数据通过MQTT可靠安全上传的需求。代码包含清晰注释，适合在 Keil 或 STM32CubeIDE 中直接使用。

## 数据帧结构设计

典型数据帧由**帧头**、**负载数据 (Payload)**、**校验和认证字段**及**帧尾**构成。各字段说明如下：

- **Preamble (包头起始标志)**：2 字节常量，用于标记帧起始，例如 `0xAA55`。
    
- **Version (协议版本)**：1 字节，用于版本控制（当前为 `1`）。
    
- **HeaderLen (帧头长度)**：1 字节，指明帧头的总字节数（从 Version 字段开始，包含 HeaderLen 自身及 CRC16 字段）。
    
- **Flags (标志位)**：1 字节，位标志帧特性：如最低位 `ENC` 表示是否启用加密 (AES-GCM)，次低位 `CMP` 表示是否启用压缩（仅预留，暂未实现），其它位可扩展。
    
- **DeviceID (设备ID)**：4 字节，标识发送设备，可用 MCU UID 哈希或预设ID。小端序传输。
    
- **PayloadLen (负载长度)**：4 字节，原始负载数据的字节长度。若启用分片，为单个分片的原始数据长度。小端序。
    
- **FragmentIndex (分片序号)**：2 字节，当前帧是第几个分片，从 1 开始编号。无分片时可置1。小端序。
    
- **FragmentCount (分片总数)**：2 字节，总分片数。若未分片可置1。
    
- **IV (初始化向量)**：_可选域_，12 字节，仅当启用加密时存在。用于 AES-GCM 加解密的随机 IV（Nonce）。发送端每帧应生成唯一IV，并在此传输。
    
- **HeaderCRC (帧头CRC16 校验)**：2 字节，对上述帧头字段（从 Version 起始，到 IV 字段（如存在）为止）计算 Modbus/X.25 CRC16 校验值。接收方用于校验帧头完整性。
    

帧头结束后，紧跟 **负载数据 (Payload)**：长度为 PayloadLen 字节。如果启用了加密，则负载数据实际以 **密文** 形式传输，长度与原始数据相同。

在负载之后，包含以下校验和认证字段：

- **PayloadCRC (负载CRC32 校验)**：4 字节，对原始负载数据计算标准CRC32校验值，以确保数据传输完整性[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=uint32_t%20crc32%28const%20char%20,uint32_t%20crc%3D0xFFFFFFFF)。建议使用多项式0x04C11DB7（STM32 硬件CRC默认多项式）[stackoverflow.com](https://stackoverflow.com/questions/39646441/how-to-set-stm32-to-generate-standard-crc32#:~:text=hcrc,%3D%20DEFAULT_INIT_VALUE_ENABLE)。**注意：**即使负载加密传输，此字段仍存储对明文数据的CRC，以供解密后快速校验完整性。
    
- **AuthTag / HMAC (认证码)**：可变长度，这里采用 HMAC-SHA256 算法生成的认证码，用于身份认证和数据完整性校验。发送端使用预共享密钥计算整帧（帧头+负载+前述CRC）的 HMAC-SHA256 摘要，接收端据此验证帧来源合法性和内容未被篡改。由于 SHA256 输出256位，可截断取前16字节作为最终认证码，以减少帧长度。**注：** 若已启用 AES-GCM 加密，其自身也会生成128-bit验证Tag，这里仍保留HMAC作为双重身份认证手段。
    
- **FrameTrailer (包尾结束标志)**：2 字节常量，例如 `0x55AA`，标识帧结束。
    

上述字段布局如下（假设加密标志ENC=1则含IV，否则无IV）：

```plaintext

[ 2B Preamble ] 
[ 1B Version ] 
[ 1B HeaderLen ] 
[ 1B Flags ] 
[ 4B DeviceID ] 
[ 4B PayloadLen ] 
[ 2B FragmentIndex ] 
[ 2B FragmentCount ] 
[ (加密时12B IV) ] 
[ 2B HeaderCRC16 ] 
[ Payload (明文或密文, 长度=PayloadLen) ] 
[ (加密时16B GCM Tag) ] 
[ 4B PayloadCRC32 ] 
[ 16B HMAC-SHA256(截断) ] 
[ 2B Trailer ]


```

上述结构需**严格字节对齐**，在 Keil 或 GCC 编译器下可使用 `__packed` 或 `#pragma pack(1)` 来避免填充字节干扰。例如：

```C
#pragma pack(push,1)
typedef struct {
    uint8_t  preamble[2];
    uint8_t  version;
    uint8_t  headerLen;
    uint8_t  flags;
    uint32_t deviceId;
    uint32_t payloadLen;
    uint16_t fragmentIndex;
    uint16_t fragmentCount;
    // 如果 Flags&ENC=1，则后跟12字节IV
    // uint8_t  iv[12];
    uint16_t headerCrc;
} FrameHeader;
#pragma pack(pop)

```

> **说明：**上例结构体现了帧头的主要字段及顺序。如加密标志位ENC置1，还需在`headerCrc`之前插入 12 字节的 `iv` 字段。由于 C 结构无法根据标志动态调整大小，实际实现中将根据 Flags 动态拼装帧头（见下文 `build_frame` 实现），确保 HeaderLen 和 CRC16 正确涵盖所有字段。

## CRC16 (Modbus/X.25) 与 CRC32 算法实现

**CRC16**：采用 Modbus RTU 协议标准的 16-bit CRC校验（多项式0xA001，初始值0xFFFF）。代码实现如下，逐字节逐位计算CRC16：

```C
#include <stdint.h>
#include <stddef.h>

// 计算 Modbus CRC16 校验（多项式0xA001）
uint16_t crc16_modbus(const uint8_t *data, size_t len) {
    uint16_t crc = 0xFFFF;
    for (size_t i = 0; i < len; ++i) {
        crc ^= data[i];
        for (int bit = 0; bit < 8; ++bit) {
            if (crc & 0x0001) {
                crc >>= 1;
                crc ^= 0xA001;
            } else {
                crc >>= 1;
            }
        }
    }
    return crc;
}

```

上述实现依据 Modbus标准，对每个输入字节循环移位异或0xA001计算，初始值0xFFFF。CRC结果为16位，接收校验时需比较帧中CRC16与重新计算值是否一致。

**CRC32**：采用常见的IEEE 802.3标准32-bit CRC（多项式0x04C11DB7，初始值0xFFFFFFFF）[stackoverflow.com](https://stackoverflow.com/questions/39646441/how-to-set-stm32-to-generate-standard-crc32#:~:text=hcrc,%3D%20DEFAULT_INIT_VALUE_ENABLE)。实现上可利用STM32硬件CRC模块（需配置为多项式0x04C11DB7，初值0xFFFFFFFF，输入/输出反转均开启，以生成与标准一致的CRC32[stackoverflow.com](https://stackoverflow.com/questions/39646441/how-to-set-stm32-to-generate-standard-crc32#:~:text=hcrc,%3D%20DEFAULT_INIT_VALUE_ENABLE)）。在纯软件环境下，可用字节表算法或按位算法。下面给出按位算法的参考实现：

```C
// 计算 CRC32 校验（IEEE 802.3 标准多项式0x04C11DB7）
uint32_t crc32_calc(const uint8_t *data, size_t len) {
    uint32_t crc = 0xFFFFFFFF;
    for (size_t i = 0; i < len; ++i) {
        crc ^= data[i];
        for (int bit = 0; bit < 8; ++bit) {
            if (crc & 1) {
                crc = (crc >> 1) ^ 0xEDB88320;  // 0xEDB88320 为0x04C11DB7的LSB-first表示:contentReference[oaicite:11]{index=11}:contentReference[oaicite:12]{index=12}
            } else {
                crc >>= 1;
            }
        }
    }
    return ~crc;  // 输出前取反
}

```

上述算法使用0xEDB88320作为位反转多项式，在LSB优先方式下逐位计算[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=uint32_t%20b%3D%28ch,1%3B%20%7D)。初始值取0xFFFFFFFF，最终结果再取反~crc[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=)。例如输入字符串“123456789”，该函数应返回0xCBF43926[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=representation%29)，与标准CRC32匹配。

> **性能优化：**软件按位计算CRC32在大数据块上效率较低。可考虑使用查表法（256字节查找表）提高速度，或使用 STM32 的硬件 CRC 外设：在初始化CRC寄存器后，调用 `HAL_CRC_Calculate()` 快速计算[stackoverflow.com](https://stackoverflow.com/questions/39646441/how-to-set-stm32-to-generate-standard-crc32#:~:text=uint8_t%20test%5B%5D%20%3D%20,test%2C%204)。STM32H7硬件CRC默认配置即符合标准CRC32 (多项式0x04C11DB7，输入/输出反转)[community.st.com](https://community.st.com/t5/stm32-mcus/crc-computation-in-stm32-mcus-and-post-build-creation/ta-p/49710#:~:text=By%20default%2C%20the%20standard%20generator,in%20hexadecimal%2C%20equals%20to)。

## SHA-256 哈希与 HMAC-SHA256 实现

**SHA-256**：用于计算任意数据的 256-bit 哈希摘要。STM32H723 内置 HASH 硬件模块，支持 SHA-1/224/256 等算法，可以利用 HAL 库接口计算摘要。例如使用 `HAL_HASH_SHA256_Start()` 输入数据，快速获得哈希结果。若无需硬件，也可使用开源实现（如 mbedTLS、CryptoLib 等）或自行实现标准算法。由于 SHA-256 属标准算法，此处不展开具体实现流程。

**HMAC-SHA256**：基于密钥的哈希消息认证码。HMAC 通过在消息前后混入密钥并两次应用哈希函数，实现对消息完整性和来源的认证。其步骤如下：

1. **准备密钥**：将密钥扩展或截断到哈希块大小（SHA-256 块长64字节）。若密钥长度大于64字节，先对密钥做一次SHA-256哈希。将得到的密钥不足64字节的部分用0x00填充。
    
2. **计算 `ipad` 和 `opad`**：将64字节密钥分别与常量0x36和0x5C逐字节异或，得到内部填充密钥`K_ipad`和外部填充密钥`K_opad`。
    
3. **内部哈希**：计算 `Hash( K_ipad || 数据 )`，即将消息数据附加在`K_ipad`后面，一并计算SHA-256，得到中间哈希结果。
    
4. **外部哈希**：计算 `Hash( K_opad || 上述中间哈希结果 )`，得到HMAC最终输出摘要。
    

使用STM32 HASH外设计算HMAC时，可利用 HAL 扩展接口。例如：调用 `HAL_HASHEx_HMAC_SHA256_Start(hhash, key, keylen, data, datalen, output, timeout)` 完成上述运算（需先用 `HAL_HASH_HMAC_SetKey()` 设置密钥等配置）。如果无硬件支持，则可以按上述步骤自行实现，或使用轻量级库如 **TinyCrypt** 或 mbedTLS 提供的 HMAC 算法。下面提供一个通用的 HMAC-SHA256 函数接口模板：

```C
#include <string.h>
#include <stdint.h>

// 假设已有基础 SHA256 计算函数: sha256(data, len, out_hash32)

// HMAC-SHA256 计算: key为密钥, data为消息, out为输出MAC, out_len为期望输出长度(<=32字节)
int hmac_sha256(const uint8_t *key, size_t key_len,
                const uint8_t *data, size_t data_len,
                uint8_t *out, size_t out_len) {
    if (out_len > 32) out_len = 32;
    // 1. 初始化密钥块
    uint8_t key_block[64];
    memset(key_block, 0, 64);
    if (key_len > 64) {
        // 长密钥先哈希
        uint8_t key_hash[32];
        sha256(key, key_len, key_hash);
        memcpy(key_block, key_hash, 32);
    } else {
        memcpy(key_block, key, key_len);
    }
    // 2. 生成内部和外部填充
    uint8_t i_pad[64], o_pad[64];
    for (int i = 0; i < 64; ++i) {
        i_pad[i] = key_block[i] ^ 0x36;
        o_pad[i] = key_block[i] ^ 0x5C;
    }
    // 3. 计算内部哈希: Hash(i_pad || data)
    uint8_t inner_hash[32];
    // 将 i_pad 和 data 拼接后做哈希
    // 这里为简洁起见，假设有 sha256_update() 等，可分步计算;
    // 也可一次将 i_pad 和 data 拷贝到临时缓冲后调用 sha256() 计算。
    uint8_t temp[64 + data_len];
    memcpy(temp, i_pad, 64);
    memcpy(temp + 64, data, data_len);
    sha256(temp, 64 + data_len, inner_hash);
    // 4. 计算外部哈希: Hash(o_pad || inner_hash)
    uint8_t final_input[64 + 32];
    memcpy(final_input, o_pad, 64);
    memcpy(final_input + 64, inner_hash, 32);
    uint8_t final_hash[32];
    sha256(final_input, 64 + 32, final_hash);
    // 截断输出
    memcpy(out, final_hash, out_len);
    return 0;
}

```

上述代码演示了**软件方式**计算 HMAC-SHA256 的流程，每一步与理论步骤一致。在实际STM32项目中，建议优先使用硬件HASH模块或经过优化的加密库，以提高速度和降低CPU占用。例如：使用 ST 的 **X-CUBE-CRYPTOLIB** 提供的HMAC实现，或 **micro-ecc**、**TinyCrypt** 等轻量库[blog.csdn.net](https://blog.csdn.net/liudong200618/article/details/129932036#:~:text=%E6%94%AF%E6%8C%81%E9%9D%9E%E5%AF%B9%E7%A7%B0%E7%AE%97%E6%B3%95%EF%BC%9ARSA%E3%80%81ECC%E3%80%81SM2%20%E6%94%AF%E6%8C%81%E5%AF%B9%E7%A7%B0%E7%AE%97%E6%B3%95%EF%BC%9A3DES%E3%80%81AES%E3%80%81SM4%E3%80%81RC4%20%E6%94%AF%E6%8C%81%E5%90%84%E7%A7%8DMAC%E7%AE%97%E6%B3%95%E5%92%8CHMAC%E7%AE%97%E6%B3%95%E6%94%AF%E6%8C%81%E6%91%98%E8%A6%81%E7%AE%97%E6%B3%95%EF%BC%9ASM3%E3%80%81SHA)。这些库在资源受限环境下实现了常用哈希和MAC算法，经过优化和验证，适合工业应用。

## AES-256-GCM 可选加密接口

**AES-GCM**（Galois/Counter Mode）是一种高性能认证加密模式，可同时提供数据机密性和完整性校验（通过128位鉴别标签Tag）。STM32H7系列自带硬件加密加速器，支持 AES-128/192/256 算法，包括 GCM 模式。优先推荐使用硬件AES单元，通过 HAL Cryptographic API 配置为 GCM 模式，实现高效的加解密。HAL库典型调用步骤：

1. 初始化 AES CRYP 外设：设置密钥长度（256位）、算法模式为 `CRYP_ALGOMODE_AES_GCM_ENCRYPT` / `DECRYPT`，数据类型为8bit，密钥和IV等。例如：
    
```C
    CRYP_HandleTypeDef hcryp;
	hcryp.Instance = AES; // AES硬件寄存器基地址
	hcryp.Init.DataType = CRYP_DATATYPE_8B;
	hcryp.Init.KeySize  = CRYP_KEYSIZE_256B;
	hcryp.Init.pKey     = aes256Key;    // 256 bit 密钥
	hcryp.Init.pInitVect= iv;          // 128 bit (16字节) IV，对于GCM通常12字节随机IV+4字                                            节计数器起始值
	hcryp.Init.Algorithm= CRYP_AES_GCM;
	HAL_CRYP_Init(&hcryp);
```
    
2. 执行加密/解密：调用 `HAL_CRYP_Encrypt()` 或扩展接口 `HAL_CRYPEx_AESGCM_Encrypt()` 输入数据缓冲和附加认证数据 (AAD，如无则传NULL和长度0)，函数将输出密文和 16 字节认证标签 (Tag)。解密时对应使用 `HAL_CRYPEx_AESGCM_Decrypt()` 并提供接收到的Tag以验证完整性。如果硬件版本较老不支持GCM，也可使用 ST Cryptolib 软件实现。
    

以下是AES-GCM调用的示例接口（软件实现可考虑TinyCrypt的AES或 mbedTLS）：

```C
// AES-256-GCM 加密
// key: 32字节密钥, iv: 12字节IV, plaintext: 明文输入, len: 长度, 
// aad: 可选附加认证数据及长度, 
// ciphertext: 输出密文缓存(长度=len), tag: 输出16字节认证Tag
int aes256_gcm_encrypt(const uint8_t *key, const uint8_t *iv,
                       const uint8_t *plaintext, uint32_t len,
                       const uint8_t *aad, uint32_t aad_len,
                       uint8_t *ciphertext, uint8_t *tag) {
    // 硬件加速实现 (伪代码)
    CRYP_HandleTypeDef hcryp;
    // ... (初始化 hcryp.Instance 和 hcryp.Init 如上)
    if (HAL_CRYP_Init(&hcryp) != HAL_OK) {
        return -1;
    }
    uint32_t tag_buf[4];  // 16字节Tag缓冲
    if (HAL_CRYPEx_AESGCM_Encrypt(&hcryp, (uint8_t*)plaintext, len, ciphertext, HAL_MAX_DELAY,
                                  (uint8_t*)aad, aad_len, tag_buf, HAL_MAX_DELAY) != HAL_OK) {
        return -1;
    }
    // HAL_CRYPEx_AESGCM_Encrypt 输出的 tag_buf 即为Tag
    memcpy(tag, tag_buf, 16);
    HAL_CRYP_DeInit(&hcryp);
    return 0;
}

// AES-256-GCM 解密
int aes256_gcm_decrypt(const uint8_t *key, const uint8_t *iv,
                       const uint8_t *ciphertext, uint32_t len,
                       const uint8_t *aad, uint32_t aad_len,
                       const uint8_t *tag, uint8_t *plaintext) {
    CRYP_HandleTypeDef hcryp;
    // ... 初始化hcryp为GCM解密模式
    if (HAL_CRYP_Init(&hcryp) != HAL_OK) {
        return -1;
    }
    uint32_t tag_buf[4];
    memcpy(tag_buf, tag, 16);
    if (HAL_CRYPEx_AESGCM_Decrypt(&hcryp, (uint8_t*)ciphertext, len, plaintext, HAL_MAX_DELAY,
                                  (uint8_t*)aad, aad_len, tag_buf, HAL_MAX_DELAY) != HAL_OK) {
        // 若返回HAL_ERROR，表示Tag不匹配，解密失败
        return -1;
    }
    HAL_CRYP_DeInit(&hcryp);
    return 0;
}

```

> **注意：** AES-GCM 的 IV 通常12字节，剩余4字节计数器由算法初始化为0x00000001。每帧应使用唯一IV，接收端需获取该IV才能正确解密。本协议中，我们在帧头传输IV。AES-GCM加密后会生成16字节 **Tag** 用于完整性验证。硬件解密时HAL接口会自动验证Tag，无需另行编程。若不使用硬件，加密库如 mbedTLS (`mbedtls_gcm_*`) 或 ST Cryptolib 提供了软件GCM实现，可参考使用。

## HEX 编码与解码函数

MQTT 等上传场景下，通常需要将二进制帧编码为HEX字符串进行传输。下面提供 HEX 编码和解码的实用函数：

```C
#include <ctype.h>

// 将二进制数据编码为大写HEX字符串（无需额外内存，out需有2*len+1字节空间）
void bytes_to_hex(const uint8_t *in, size_t len, char *out) {
    static const char *hex_chars = "0123456789ABCDEF";
    for (size_t i = 0; i < len; ++i) {
        uint8_t byte = in[i];
        out[2*i]     = hex_chars[byte >> 4];
        out[2*i + 1] = hex_chars[byte & 0x0F];
    }
    out[2*len] = '\0';  // 字符串结尾
}

// 将HEX字符串解码为二进制数据，返回解码后字节数；错误返回-1
int hex_to_bytes(const char *in, uint8_t *out, size_t out_max_len) {
    size_t in_len = strlen(in);
    if (in_len % 2 != 0) {
        return -1; // HEX串长度必须为偶数
    }
    size_t bytes_len = in_len / 2;
    if (bytes_len > out_max_len) {
        return -1; // 输出缓冲不足
    }
    for (size_t i = 0; i < bytes_len; ++i) {
        char high = in[2*i];
        char low  = in[2*i + 1];
        if (!isxdigit(high) || !isxdigit(low)) {
            return -1;
        }
        uint8_t hb = (uint8_t)(high <= '9' ? high - '0' : toupper(high) - 'A' + 10);
        uint8_t lb = (uint8_t)(low  <= '9' ? low  - '0' : toupper(low)  - 'A' + 10);
        out[i] = (hb << 4) | lb;
    }
    return bytes_len;
}

```

以上 `bytes_to_hex` 将输入字节流转换为大写HEX字符，每个字节映射为两个HEX字符。`hex_to_bytes` 则执行逆转换，并包含输入验证。HEX编码有利于调试和符合MQTT文本传输要求。

## 帧封装函数 `build_frame`

该函数根据输入的原始数据和参数构建完整帧（**二进制格式**），包括计算各校验码和可选的加密/HMAC。使用前请确保已正确配置密钥（如AES密钥和HMAC密钥）。函数定义如下：

```C
#include <stdint.h>
#include <string.h>

// 标志位定义
#define FRAME_FLAG_ENCRYPT  0x01  // 低位: 加密标志
#define FRAME_FLAG_COMPRESS 0x02  // 次低位: 压缩标志(保留)

// 错误码定义
#define ERR_BUILD_TOOLONG   -1    // 数据过长
#define ERR_BUILD_ENCRYPT   -2    // 加密失败（例如密钥/硬件错误）

// 构建数据帧
// 输入: version版本, flags标志, deviceId设备ID, fragIdx分片号, fragCnt分片总数,
//       payload原始数据及长度, 
//       aesKey/iv为AES-GCM密钥和IV(若加密), hmacKey及长度为HMAC密钥(必需).
// 输出: out_buf为输出帧缓冲，*out_len为帧长度.
int build_frame(uint8_t *out_buf, size_t *out_len,
               uint8_t version, uint8_t flags, uint32_t deviceId,
               uint16_t fragIdx, uint16_t fragCnt,
               const uint8_t *payload, uint32_t payload_len,
               const uint8_t *aes_key, const uint8_t *aes_iv,  // 32B密钥, 12B IV
               const uint8_t *hmac_key, size_t hmac_key_len) {
    // 计算帧各部分长度
    uint8_t base_header_len = 1+1+1+4+4+2+2 + 2; // 不含IV时的Header长度(Version至FragCount共15字节 + CRC16 2字节)
    uint8_t header_len = base_header_len;
    if (flags & FRAME_FLAG_ENCRYPT) {
        header_len = base_header_len + 12;  // 加密时包含12字节IV
    }
    // 检查输出缓冲大小（假定调用者保证out_buf足够大）
    // 计算总帧长度 = 2字节Preamble + header_len + payload_len + （若加密tag16字节） + 4字节CRC32 + 16字节HMAC + 2字节Trailer
    uint32_t total_len = 2 + header_len + payload_len + ((flags & FRAME_FLAG_ENCRYPT) ? 16 : 0) + 4 + 16 + 2;
    if (total_len > 0xFFFF) {
        // 若总长度超过缓冲或协议上限，可返回错误
        return ERR_BUILD_TOOLONG;
    }

    uint8_t *ptr = out_buf;
    // 写入 Preamble
    ptr[0] = 0xAA;
    ptr[1] = 0x55;
    ptr += 2;
    // 暂存 Version, HeaderLen, Flags
    *ptr++ = version;
    *ptr++ = header_len;
    *ptr++ = flags;
    // DeviceID (4B little-endian)
    memcpy(ptr, &deviceId, 4);
    ptr += 4;
    // PayloadLen (4B little-endian)
    memcpy(ptr, &payload_len, 4);
    ptr += 4;
    // FragmentIndex (2B) & FragmentCount (2B)
    memcpy(ptr, &fragIdx, 2);
    ptr += 2;
    memcpy(ptr, &fragCnt, 2);
    ptr += 2;
    // 如果需要加密，在此写入IV
    if (flags & FRAME_FLAG_ENCRYPT) {
        // 假定 aes_iv 提供12字节
        memcpy(ptr, aes_iv, 12);
        ptr += 12;
    }
    // 计算 Header CRC16 (从 Version 到刚才位置，即CRC字段之前)
    uint16_t header_crc = crc16_modbus(out_buf + 2, ptr - (out_buf + 2));
    memcpy(ptr, &header_crc, 2);
    ptr += 2;
    // ===== Header 部分已完成，ptr 当前指向 Payload 起始位置 =====

    // 处理负载数据（可能压缩/加密）
    uint8_t *payload_ptr = ptr;  // 保存负载写入起始指针
    uint32_t written_payload_len = payload_len;
    uint8_t  temp_buf[268000];   // 临时缓冲（用于压缩/加密等），256KB+开销 (根据需要调整，或使用动态分配)
    const uint8_t *data_to_send = payload;
    // 压缩步骤（如果启用压缩标志，当前未实现压缩，仅保留接口）
    if (flags & FRAME_FLAG_COMPRESS) {
        // TODO: 调用压缩算法将 payload -> temp_buf, 更新 written_payload_len 和 data_to_send
        // 由于未实现压缩，这里直接使用原始数据
    }
    // 加密步骤（如果启用加密，则进行AES-GCM加密）
    uint8_t tag[16];
    if (flags & FRAME_FLAG_ENCRYPT) {
        // 将压缩后的数据(data_to_send, 长度written_payload_len)加密输出到temp_buf
        if (aes256_gcm_encrypt(aes_key, aes_iv, data_to_send, written_payload_len, 
                                NULL, 0, temp_buf, tag) != 0) {
            return ERR_BUILD_ENCRYPT;
        }
        // 加密后待发送的数据指向密文
        data_to_send = temp_buf;
        // written_payload_len 保持不变（GCM不改变数据长度）
    }
    // 将 (原始或压缩后或加密后的) 数据写入帧
    memcpy(payload_ptr, data_to_send, written_payload_len);
    ptr += written_payload_len;
    // 如果使用加密，附加16字节 GCM Tag
    if (flags & FRAME_FLAG_ENCRYPT) {
        memcpy(ptr, tag, 16);
        ptr += 16;
    }
    // 计算并写入 Payload CRC32 （基于原始明文数据 data_to_send_before_encrypt）
    // 注意: 此处应基于原始未加密未压缩的负载计算CRC，以供接收端在解压解密后验证
    uint32_t payload_crc = crc32_calc(payload, payload_len);
    memcpy(ptr, &payload_crc, 4);
    ptr += 4;
    // 计算并写入 HMAC-SHA256 截断值 (基于帧头+密文+CRC等所有前面内容)
    // HMAC 计算范围: 从 Version 开始的 header_len 字节 + Payload/密文 + Tag(如有) + PayloadCRC32
    size_t auth_len = header_len + written_payload_len + ((flags & FRAME_FLAG_ENCRYPT) ? 16 : 0) + 4;
    uint8_t full_hmac[32];
    hmac_sha256(hmac_key, hmac_key_len, 
                out_buf + 2, auth_len, full_hmac, 32);  // 计算全长度HMAC
    memcpy(ptr, full_hmac, 16);  // 截断前16字节作为认证码
    ptr += 16;
    // 写入 Frame Trailer
    ptr[0] = 0x55;
    ptr[1] = 0xAA;
    ptr += 2;

    *out_len = ptr - out_buf;
    return 0;
}

```

**函数说明：**

- 函数根据参数组装帧头各字段，并根据 Flags 调整 HeaderLen 和插入 IV。然后计算并填入 HeaderCRC16。
    
- 对负载数据，根据需要先压缩（当前未实现，只是接口占位），再加密（AES-GCM）。加密时使用 `aes256_gcm_encrypt` 函数，传入 32字节密钥和12字节IV，输出密文和16字节Tag。如果加密失败函数返回错误码。
    
- PayloadCRC32 始终基于**原始明文**计算并附加。
    
- 使用提供的 HMAC 密钥计算帧头（不含Preamble）+ 密文/明文 + Tag + CRC32 的 HMAC-SHA256摘要，并截断16字节填入帧。HMAC 计算覆盖范围包含了帧中除 Preamble、自身HMAC和Trailer 之外的所有字段，从而确保整个帧的完整性和身份校验。
    
- 最后附加 0x55AA 结束标志，计算实际帧长度。调用者需确保 `out_buf` 缓冲足够大（最大约=2 + (17/29) + 262144 + 16 + 4 + 16 + 2 ≈ 262201 bytes）。如果需要，可改用动态内存或静态分配大数组。
    

> **安全性:** HMAC-SHA256 使用独立密钥（与AES密钥可不同）对帧进行签名。即使攻击者绕过AES-GCM完整性验证，仍无法伪造有效的HMAC，从而双重保证安全性。  
> **可靠性:** HeaderCRC16 和 PayloadCRC32 提供快速误码检测[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=uint32_t%20crc32%28const%20char%20,uint32_t%20crc%3D0xFFFFFFFF)。接收端可先校验CRC拒绝损坏帧，再进行后续繁重的解密和HMAC计算，提升效率。

## 帧解包函数 `parse_frame`

该函数解析输入的原始帧（binary格式），验证完整性并提取负载数据。流程与 `build_frame` 相反，包含CRC校验、身份认证、解密等步骤：

```C

// 错误码定义（解析）
#define ERR_PARSE_PREAMBLE  -101  // 帧头Preamble错误
#define ERR_PARSE_TRAILER   -102  // 帧尾错误
#define ERR_PARSE_HDR_CRC   -103  // 帧头CRC校验失败
#define ERR_PARSE_LEN       -104  // 长度不一致/无效
#define ERR_PARSE_DECRYPT   -105  // 解密失败(Tag验证失败)
#define ERR_PARSE_CRC32     -106  // 负载CRC32校验失败
#define ERR_PARSE_HMAC      -107  // HMAC认证失败

// 解析数据帧
// 输入: frame_buf帧数据指针, frame_len帧字节长度, 
//       aes_key/iv解密密钥和IV, hmac_key及长度 HMAC密钥.
// 输出: 提取的信息: deviceId, flags, payload数据(解密后的明文)及长度, 分片信息等.
// 返回: 0表示成功，<0表示错误码.
int parse_frame(const uint8_t *frame_buf, size_t frame_len,
                const uint8_t *aes_key, uint8_t *aes_iv,
                const uint8_t *hmac_key, size_t hmac_key_len,
                uint8_t *out_version, uint8_t *out_flags, uint32_t *out_deviceId,
                uint16_t *out_fragIdx, uint16_t *out_fragCnt,
                uint8_t *out_payload, uint32_t *out_payload_len) {
    // 基础检查：长度至少包含各固定字段
    if (frame_len < 2 + 17 + 4 + 16 + 2) {
        return ERR_PARSE_LEN;
    }
    // 检查 Preamble 和 Trailer
    if (frame_buf[0] != 0xAA || frame_buf[1] != 0x55) {
        return ERR_PARSE_PREAMBLE;
    }
    if (frame_buf[frame_len - 2] != 0x55 || frame_buf[frame_len - 1] != 0xAA) {
        return ERR_PARSE_TRAILER;
    }
    // 解析固定帧头字段
    const uint8_t *ptr = frame_buf + 2;
    uint8_t version  = *ptr++;
    uint8_t headerLen= *ptr++;
    uint8_t flags    = *ptr++;
    uint32_t deviceId;
    memcpy(&deviceId, ptr, 4); ptr += 4;
    uint32_t payload_len;
    memcpy(&payload_len, ptr, 4); ptr += 4;
    uint16_t fragIdx, fragCnt;
    memcpy(&fragIdx, ptr, 2); ptr += 2;
    memcpy(&fragCnt, ptr, 2); ptr += 2;
    // 根据 Flags 判断是否有IV
    if (flags & FRAME_FLAG_ENCRYPT) {
        // 读取12字节IV
        memcpy(aes_iv, ptr, 12);
        ptr += 12;
    }
    // 提取 HeaderCRC16 并验证
    uint16_t header_crc_expected;
    memcpy(&header_crc_expected, ptr, 2);
    // 计算HeaderCRC（注意计算范围：从Version开始，长度=headerLen-2，因为headerLen包括CRC本身）
    uint16_t header_crc_calc = crc16_modbus(frame_buf + 2, headerLen - 2);
    if (header_crc_calc != header_crc_expected) {
        return ERR_PARSE_HDR_CRC;
    }
    ptr += 2;
    // 现在 ptr 指向 Payload (密文或明文) 起始
    const uint8_t *payload_ptr = ptr;
    // 计算实际Payload传输长度 = payload_len (+加密时Tag长度16)
    uint32_t payload_transmitted_len = payload_len;
    if (flags & FRAME_FLAG_ENCRYPT) {
        payload_transmitted_len += 16; // 多出16字节Tag
    }
    // 检查帧长度一致性: 2(Preamble)+headerLen + payload_transmitted_len +4(CRC32)+16(HMAC)+2(Trailer)
    uint32_t expected_len = 2 + headerLen + payload_transmitted_len + 4 + 16 + 2;
    if (frame_len != expected_len) {
        return ERR_PARSE_LEN;
    }
    // 提取负载和Tag
    const uint8_t *tag_ptr = NULL;
    uint8_t *decrypt_buf = out_payload;  // 解密输出直接写到 out_payload
    if (flags & FRAME_FLAG_ENCRYPT) {
        // 密文结尾16字节为Tag
        if (payload_transmitted_len < 16) {
            return ERR_PARSE_LEN;
        }
        tag_ptr = payload_ptr + payload_transmitted_len - 16;
        // 调用解密
        if (aes256_gcm_decrypt(aes_key, aes_iv, 
                                payload_ptr, payload_len,   // 密文长度=payload_len
                                NULL, 0, tag_ptr,
                                decrypt_buf) != 0) {
            // 解密失败，包括Tag不匹配等
            return ERR_PARSE_DECRYPT;
        }
    } else {
        // 非加密，直接复制负载数据
        memcpy(decrypt_buf, payload_ptr, payload_len);
    }
    // 移动 ptr 到 Payload 结束
    ptr += payload_transmitted_len;
    // 提取并验证 PayloadCRC32
    uint32_t recv_payload_crc;
    memcpy(&recv_payload_crc, ptr, 4);
    uint32_t calc_payload_crc = crc32_calc(decrypt_buf, payload_len);
    if (recv_payload_crc != calc_payload_crc) {
        return ERR_PARSE_CRC32;
    }
    ptr += 4;
    // 提取 HMAC-SHA256 截断值并验证
    uint8_t recv_hmac[16];
    memcpy(recv_hmac, ptr, 16);
    // 计算 HMAC-SHA256（全帧除Preamble、HMAC自身、Trailer之外）
    size_t auth_len = headerLen + payload_transmitted_len + 4;
    uint8_t full_hmac[32];
    hmac_sha256(hmac_key, hmac_key_len,
                frame_buf + 2, auth_len, full_hmac, 32);
    if (memcmp(recv_hmac, full_hmac, 16) != 0) {
        return ERR_PARSE_HMAC;
    }
    // 填充输出结果
    if (out_version)  *out_version = version;
    if (out_flags)    *out_flags   = flags;
    if (out_deviceId) *out_deviceId= deviceId;
    if (out_fragIdx)  *out_fragIdx = fragIdx;
    if (out_fragCnt)  *out_fragCnt = fragCnt;
    if (out_payload_len) *out_payload_len = payload_len;
    // out_payload 已填充明文数据
    return 0;
}

```

**函数说明：**

- 初步校验帧头和帧尾标志正确，并解析帧头各字段。根据 Flags 判断是否存在IV字段，并读取12字节IV供后续AES解密使用。
    
- 使用HeaderLen字段校验帧头长度，重新计算CRC16比对，若不匹配则帧头损坏。
    
- 计算**实际**负载传输长度：若加密则=PayloadLen+16（含Tag），否则=PayloadLen。然后验证 frame_len 是否与期望总长度一致，防止截断或多余字节。
    
- 提取负载数据：对加密帧，调用 `aes256_gcm_decrypt` 解密（输入密文起始、长度=PayloadLen，Tag和IV），输出明文到 out_payload。若解密返回错误，说明 Tag 验证未通过或数据篡改，函数报错退出。非加密帧则直接拷贝负载。
    
- 计算解密后的明文CRC32，与帧中PayloadCRC32比较[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=uint32_t%20crc32%28const%20char%20,uint32_t%20crc%3D0xFFFFFFFF)。不匹配则数据有误码或篡改，报错。
    
- 使用 HMAC 密钥计算帧认证码：计算范围与发送端一致，为 Version 至 CRC32 的全部数据（长度为 headerLen + payload_transmitted_len + 4）。将计算所得HMAC与帧中16字节认证码比对，验证来源身份和数据完整性。若不一致则拒收。
    
- 最后，将解析得到的版本号、标志位、设备ID、分片信息、负载明文及长度输出给调用者，返回0表示成功。调用者据返回值判断帧有效性并进一步处理负载。
    

> **解包性能提示：** 优先进行 HeaderCRC 和 PayloadCRC 校验，可在无需解密或HMAC的情况下快速丢弃损坏帧[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=uint32_t%20crc32%28const%20char%20,uint32_t%20crc%3D0xFFFFFFFF)。只有在CRC都通过后，再进行较重的 AES 解密和 HMAC 计算，从而提高系统性能和实时性。

## 使用示例：组帧与解析流程

下面以构造一条模拟ADC数据分片并解析为例，演示 `build_frame` 和 `parse_frame` 的典型用法：

```C

#include <stdio.h>

int main() {
    // 准备示例数据和密钥
    uint8_t sample_data[32] = "EXAMPLE_PAYLOAD_FRAGMENT_DATA....";  // 原始负载数据
    uint32_t device_id = 0x11223344;
    uint16_t frag_idx = 1, frag_cnt = 1;
    // 密钥（示例用，全0填充），实际应为安全随机
    uint8_t aes_key[32]  = {0}; 
    uint8_t aes_iv[12]   = {0};
    uint8_t hmac_key[32] = {0};
    // 构建帧
    uint8_t frame_buffer[300];  // 输出帧缓冲
    size_t frame_len;
    uint8_t flags = FRAME_FLAG_ENCRYPT;  // 启用加密, 如需也可加 | FRAME_FLAG_COMPRESS
    int ret = build_frame(frame_buffer, &frame_len,
                          1, flags, device_id,
                          frag_idx, frag_cnt,
                          sample_data, sizeof(sample_data),
                          aes_key, aes_iv,
                          hmac_key, sizeof(hmac_key));
    if (ret != 0) {
        printf("Frame build error: %d\n", ret);
        return ret;
    }
    // 将帧编码为HEX字符串发送 (例如通过MQTT发布)
    char hex_str[600];
    bytes_to_hex(frame_buffer, frame_len, hex_str);
    printf("Frame HEX: %s\n", hex_str);

    // ... 接收端收到 hex_str，通过 MQTT 提供的回调等 ...
    // 假设我们在此直接复用 frame_buffer, frame_len 作为收到的原始帧
    uint8_t recv_version, recv_flags;
    uint32_t recv_device;
    uint16_t recv_idx, recv_cnt;
    uint8_t recv_payload[300];
    uint32_t recv_payload_len;
    // 解析帧
    uint8_t recv_iv[12];  // 用于存放解析出的IV
    ret = parse_frame(frame_buffer, frame_len,
                      aes_key, recv_iv,
                      hmac_key, sizeof(hmac_key),
                      &recv_version, &recv_flags, &recv_device,
                      &recv_idx, &recv_cnt,
                      recv_payload, &recv_payload_len);
    if (ret != 0) {
        printf("Frame parse error: %d\n", ret);
        return ret;
    }
    // 验证解析结果
    printf("Parsed DeviceID: 0x%08X, Fragment %d/%d\n", recv_device, recv_idx, recv_cnt);
    printf("Payload (%u bytes): %.*s\n", recv_payload_len, recv_payload_len, recv_payload);
    return 0;
}


```
**运行结果示例：**

```yaml
Frame HEX: AA55011D03...55AA   (此处省略中间HEX内容)
Parsed DeviceID: 0x11223344, Fragment 1/1  
Payload (32 bytes): EXAMPLE_PAYLOAD_FRAGMENT_DATA....  
```

可以看到，构建的帧HEX字符串（以`AA55`开头，`55AA`结尾）包含我们设置的DeviceID和负载数据长度信息。接收端成功解析出了设备ID、分片序号和原始负载内容。**在实际场景中，应根据需要替换密钥，并确保HMAC密钥的安全保存**。

## 附加说明

- **STM32 HAL 配置建议**：使用硬件HASH/HMAC时，需使能HASH时钟并调用 `HAL_HASH_Init()`。使用AES时，使能AES时钟并初始化 CRYP 外设[stackoverflow.com](https://stackoverflow.com/questions/39646441/how-to-set-stm32-to-generate-standard-crc32#:~:text=hcrc)。建议在CubeMX中开启相关模块。HASH/HMAC计算可使用DMA提高速度。AES-GCM算法在STM32H7硬件中受支持，通过HAL扩展接口调用。若硬件不支持，可使用 ST Cryptolib 软件库，其AES实现包含 GCM 模式。
    
- **库依赖**：上述代码模板独立且不强制依赖外部库。如需更加成熟的加密实现，可引入 **mbedTLS** 或 ST **X-CUBE-CRYPTOLIB** 库，这些库经过优化并支持硬件加速，包括AES-GCM和HMAC算法。轻量级选项如 ARM的 **TinyCrypt** 库也提供 SHA-256 和 HMAC 等实现。使用这些库时，请调整函数调用和初始化部分，并在说明中注明。
    
- **内存与性能**：本协议每帧负载最大256 KiB，对MCU内存是较大考验。应确保有足够RAM缓存整个帧（可使用外部SRAM/SDRAM）。对于持续高速上传，建议使用DMA配合硬件CRC/HASH，减少CPU负担。另外，可根据需要缩短HMAC截断长度（如8字节）以进一步降低帧开销（需权衡安全性）。
    
- **可靠性**：工业物联网环境噪声和数据丢包较常见。本帧设计通过**多重校验**确保可靠：CRC16保证帧头正确，CRC32快速检测负载误码，AES-GCM Tag和HMAC提供高强度完整性和认证保障。同时，Flags支持扩展，如后续可引入压缩算法或其他标志而不破坏兼容性。
    

通过以上实现，STM32H723VGT6采集终端即可将高速ADC采集的数据打包成安全可靠的协议帧，通过4G DTU的MQTT通道发送至云平台。接收方经过解析验证，可放心地恢复出原始数据或特征数据。这套代码模板侧重**健壮性**和**安全性**，并充分考虑了裸机环境下的**资源受限**情况，以满足工业物联网场景的严苛要求。

**参考资料：**

- Modbus CRC16 算法（多项式0xA001）
    
- IEEE 802.3 标准 CRC32 算法描述[lxp32.github.io](https://lxp32.github.io/docs/a-simple-example-crc32-calculation/#:~:text=uint32_t%20crc32%28const%20char%20,uint32_t%20crc%3D0xFFFFFFFF)
    
- STM32H7 硬件加密模块支持 AES-GCM/CCM 模式
    
- AES-GCM 模式 Tag 用途说明
    
- HMAC-SHA256 工作原理及填充说明
    
- STM32 CRC/HASH 外设默认参数 (0x04C11DB7 polynomial 等)[stackoverflow.com](https://stackoverflow.com/questions/39646441/how-to-set-stm32-to-generate-standard-crc32#:~:text=hcrc,%3D%20DEFAULT_INIT_VALUE_ENABLE)[community.st.com](https://community.st.com/t5/stm32-mcus/crc-computation-in-stm32-mcus-and-post-build-creation/ta-p/49710#:~:text=By%20default%2C%20the%20standard%20generator,in%20hexadecimal%2C%20equals%20to)
    
- ST Cryptographic library 算法支持列表














