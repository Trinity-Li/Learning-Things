## **STM32H743VGH6 (LQFP100 封装)** 的完整引脚分类表

---

# 📘 STM32H743VGH6 LQFP100 引脚功能指南

## 1. 电源 & 时钟引脚

|引脚|功能|
|---|---|
|VDD|数字电源 (1.62–3.6V)|
|VSS|数字地|
|VDDA|模拟电源 (ADC/DAC)|
|VSSA|模拟地|
|VCAP_1 / VCAP_2|内部稳压电容连接|
|VREF+|ADC/DAC 参考电压输入|
|VBAT|备份域电池 (RTC 供电)|
|PH0-OSC_IN|外部高速晶振输入 (HSE)|
|PH1-OSC_OUT|外部高速晶振输出 (HSE)|
|PC14-OSC32_IN|外部低速晶振输入 (LSE, 32.768 kHz)|
|PC15-OSC32_OUT|外部低速晶振输出 (LSE)|
|NRST|系统复位引脚|
|BOOT0|启动模式选择|

---

## 2. 模拟接口

|引脚|功能|
|---|---|
|PA0|ADC1_IN0 / ADC2_IN0 / WKUP1|
|PA1|ADC1_IN1 / ETH_REF_CLK|
|PA2|ADC1_IN2 / USART2_TX|
|PA3|ADC1_IN3 / USART2_RX|
|PA4|DAC_OUT1 / SPI1_NSS / ADC1_IN4|
|PA5|DAC_OUT2 / SPI1_SCK / ADC1_IN5|
|PC0|ADC1_IN10|
|PC1|ADC1_IN11 / ETH_MDC|
|PC2_C|ADC1_IN12 / ADC2_IN12|
|PC3_C|ADC1_IN13 / ADC2_IN13|

---

## 3. 通信接口

|接口|主要引脚|说明|
|---|---|---|
|**USART1**|PA9 (TX), PA10 (RX) / PB6, PB7 (复用)|高速串口|
|**USART2**|PA2 (TX), PA3 (RX)|常用调试接口|
|**USART6**|PA11 (TX), PA12 (RX)|与 USB 功能复用|
|**I²C1**|PB6 (SCL), PB7 (SDA) / PB8, PB9|标准/快速模式支持|
|**SPI1**|PA5 (SCK), PA6 (MISO), PA7 (MOSI), PA4/PA15 (NSS)|高速 SPI|
|**SPI2/SPI3**|复用在 PB/PC/PD 引脚|外设扩展|
|**CAN (FDCAN1)**|PD0 (RX), PD1 (TX)|CAN FD|
|**CAN (FDCAN2)**|PB12 (RX), PB13 (TX)|CAN FD|
|**USB OTG_FS**|PA11 (DM), PA12 (DP)|全速 USB|
|**Ethernet RMII**|PA1 (REF_CLK), PA2 (MDIO), PA7 (CRS_DV), PC1 (MDC), PC4/PC5, PG11/PG13/PG14|以太网接口|

---

## 4. 定时器接口

|引脚|功能|
|---|---|
|PA8|TIM1_CH1 / MCO1|
|PA9|TIM1_CH2 / USART1_TX|
|PA10|TIM1_CH3 / USART1_RX|
|PA11|TIM1_CH4 / USB_OTG_FS_DM|
|PA12|TIM1_ETR / USB_OTG_FS_DP|
|其他定时器通道|分布在 PB/PC/PD/PE|

---

## 5. 存储器接口

|引脚|功能|
|---|---|
|PD11|QUADSPI_D0|
|PD12|QUADSPI_D1|
|PD13|QUADSPI_D2|
|PE2|QUADSPI_D3|
|PB10|QUADSPI_CLK|
|PB11|QUADSPI_NCS|
|FMC 接口|部分 PD/PE/PG 引脚|

---

## 6. 调试接口

|引脚|功能|
|---|---|
|PA13|SWDIO / JTMS|
|PA14|SWCLK / JTCK|
|PB3|JTDO / SPI1_SCK|
|PA15|JTDI / SPI1_NSS|
|PB4|NJTRST / SPI1_MISO|

---

⚠️ **说明**：

- LQFP100 封装资源有限，并非所有外设都完整引出。
    
- 引脚功能需通过 **复用 (Alternate Function)** 配置选择，CubeMX 是最直观的工具。
    
- 表格已分类整理，但完整的每个端口 **Alternate Function 映射表** 在手册 **Table 10–20**。


---

# 📘 STM32H743VGH6 功能分类到引脚映射表 (LQFP100)

---

## 1. SPI 接口

|SPI|功能|引脚映射|
|---|---|---|
|**SPI1**|NSS|PA4, PA15|
||SCK|PA5, PB3|
||MISO|PA6, PB4|
||MOSI|PA7, PB5|
|**SPI2**|NSS|PB12|
||SCK|PB13|
||MISO|PB14, PC2|
||MOSI|PB15, PC3|
|**SPI3**|NSS|PA15|
||SCK|PB3|
||MISO|PB4, PC11|
||MOSI|PB5, PC12|
|**SPI4**|NSS|PE11|
||SCK|PE12|
||MISO|PE13|
||MOSI|PE14|

---

## 2. DCMI (数字摄像头接口)

|信号|引脚|
|---|---|
|DCMI_D0|PC6|
|DCMI_D1|PC7|
|DCMI_D2|PC8|
|DCMI_D3|PC9|
|DCMI_D4|PE4|
|DCMI_D5|PD3|
|DCMI_D6|PE5|
|DCMI_D7|PE6|
|DCMI_PIXCLK|PA6|
|DCMI_HSYNC|PA4|
|DCMI_VSYNC|PB7|

---

## 3. CAN (FDCAN)

|控制器|功能|引脚|
|---|---|---|
|**FDCAN1**|RX|PD0|
||TX|PD1|
|**FDCAN2**|RX|PB12|
||TX|PB13|

---

## 4. RS485 (基于 UART/USART)

RS485 没有专用引脚，而是通过 **USART + DE (Driver Enable)** 实现。

|USART|TX|RX|DE/RTS (可作RS485 DE)|
|---|---|---|---|
|**USART1**|PA9, PB6|PA10, PB7|PA12 (DE)|
|**USART2**|PA2, PD5|PA3, PD6|PD4 (DE)|
|**USART3**|PD8|PD9|PD12 (DE)|
|**UART4**|PA0, PC10|PA1, PC11|—|
|**UART5**|PC12|PD2|—|
|**USART6**|PA11|PA12|—|

---

## 5. Ethernet (RMII 模式，LQFP100 引出)

|信号|引脚|
|---|---|
|REF_CLK|PA1|
|MDIO|PA2|
|MDC|PC1|
|CRS_DV|PA7|
|RXD0|PC4|
|RXD1|PC5|
|TX_EN|PG11|
|TXD0|PG13|
|TXD1|PG14|

> ⚠️ 注：MII 模式需要更多引脚，但在 LQFP100 中资源有限，推荐 RMII。

---

## 6. Boot & 调试

|引脚|功能|
|---|---|
|BOOT0|启动模式选择|
|NRST|系统复位|
|PA13|SWDIO (JTMS)|
|PA14|SWCLK (JTCK)|
|PB3|JTDO / TRACESWO|
|PA15|JTDI|
|PB4|NJTRST|

---

## 7. USB OTG FS

|信号|引脚|
|---|---|
|DM|PA11|
|DP|PA12|
|ID|不引出 (仅 OTG HS 支持 ID)|
|VBUS|需外接检测|

---

## 8. QUADSPI (外部 NOR/Flash)

|信号|引脚|
|---|---|
|CLK|PB10|
|NCS|PB11|
|IO0|PD11|
|IO1|PD12|
|IO2|PD13|
|IO3|PE2|

---

✅ 这样你就可以根据需求快速查找：

- 要用 **SPI2**，就看对应的 PB12/13/14/15；
    
- 要接 **摄像头 (DCMI)**，就找 PC6–PC9, PD3, PE4–PE6；
    
- 要跑 **RS485**，就选择合适的 USART 并用 DE 引脚；
    
- 要跑 **以太网 RMII**，只需 PA/PC/PG 部分口。









































