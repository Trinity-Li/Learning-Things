
**总的来说，对于TDR系统高速信号处理的苛刻要求，最适合的方案是采用一种“内核裸机化，外围RTOS化”的混合架构。** 它的核心是裸机开发中最高效的中断驱动模型，同时利用FreeRTOS来管理非时间关键的并发任务，从而兼顾极致性能与系统复杂度的管理。

下面，我们来详细对比纯裸机和纯RTOS方案的优劣，并阐述为什么混合架构是最佳选择。

---

### **方案一：纯裸机开发 (Bare-Metal)**

这种方案不使用任何操作系统，完全通过主循环（Super-loop）状态机和中断来驱动。

#### **架构**

正如方案文档第5节所述，裸机架构的核心是一个事件驱动的状态机 。

1. **核心驱动**: 系统的“心跳”是DMA的“半传输完成(HT)”和“全传输完成(TC)”中断 。
    
2. **中断服务程序(ISR)**: ISR的职责被严格限定为“尽可能快地完成任务然后退出” 。它只做两件事：设置一个全局标志位（例如`is_buffer_ready = PING_BUFFER;`）并切换缓冲区指针。
    
3. **主循环 `main()`**: `while(1)`循环不断地轮询（polling）这个标志位。一旦发现标志位被设置，就进入`PROCESSING`状态，调用信号处理函数链 。处理完毕后进入`TRANSMITTING`状态发送结果，然后回到`WAITING_FOR_BUFFER`状态 。
    

#### **优势**

- **极致的性能与确定性**: 没有操作系统内核的调度开销和上下文切换延迟。从中断触发到CPU开始处理数据，延迟最低且固定，这对于满足文档中提到的“硬实时截止时间”至关重要 。
    
- **最低的延迟**: 中断响应最快，能确保在下一次DMA中断到来前（对于120MB/s和240KB缓冲区，约1ms） 完成所有关键计算。
    
- **资源占用最小**: 无需为操作系统内核和任务堆栈分配额外的RAM和Flash。
    

#### **劣势**

- **可扩展性与维护性差**: 随着功能增加（例如，增加USB存储、更复杂的UI、网络功能），`while(1)`循环会变得异常臃肿和复杂。所有任务都耦合在主循环中，容易产生“意大利面条式代码”。
    
- **并发处理复杂**: 必须手动将长任务（如发送一整段波形数据）拆分成小块，以避免阻塞主循环，影响对下一次数据缓冲区的响应。
    

---

### **方案二：使用FreeRTOS**

这种方案将系统的不同功能模块划分为独立的任务（Task），由RTOS内核进行调度。

#### **架构**

1. **数据采集中断**: DMA的HT/TC中断依然是最高优先级。但ISR不再是设置一个全局标志位，而是释放一个**信号量 (Semaphore)**。
    
2. **高优先级数据处理任务 (`TDR_Process_Task`)**: 这是系统中优先级最高的任务。它绝大部分时间处于阻塞状态，等待上述信号量。一旦ISR释放信号量，RTOS会立刻唤醒此任务，开始对刚刚填满的缓冲区进行信号处理。
    
3. **中优先级通信任务 (`Comm_Task`)**: 负责打包数据并通过UART/CAN等接口发送。它等待一个**消息队列 (Message Queue)**。当`TDR_Process_Task`计算出结果后，会将结果打包成消息放入队列，`Comm_Task`随即被唤醒并发送数据。
    
4. **低优先级任务 (`UI_Task`, `System_Task`等)**: 负责处理按键、屏幕刷新、LED状态指示等非时间关键的操作。
    

#### **优势**

- **结构清晰，模块化强**: 每个任务各司其职，代码逻辑内聚，便于开发、测试和维护。增加新功能只需创建一个新任务，不会影响现有核心逻辑。
    
- **简化并发任务管理**: RTOS完美地解决了任务并发问题。例如，当`Comm_Task`正在通过慢速的UART发送一整段波形时 ，高优先级的`TDR_Process_Task`仍然可以抢占CPU，及时响应下一次DMA中断，处理新的数据。
    

#### **劣势**

- **上下文切换开销**: 这是在高速信号处理中**最致命的缺点**。当DMA中断释放信号量后，RTOS内核需要保存当前任务的上下文、调度并恢复`TDR_Process_Task`的上下文，这个过程会引入几十微秒（μs）的延迟和不确定性（Jitter）。在1ms的硬实时期限面前 ，这点开销虽然不大，但增加了系统设计的复杂性和风险。
    
- **资源消耗**: RTOS本身需要占用一定的Flash和RAM，并且每个任务都需要独立的堆栈空间。
    

---

### **结论与最终推荐方案：混合架构**

对比上述两种方案，我们可以得出结论：

- **纯裸机**能最好地保证数据处理的**硬实时**性能，但牺牲了软件架构的**优雅性和可扩展性**。
    
- **纯RTOS**能提供优秀的**软件架构**，但为时间最关键的环节引入了**不必要的性能开销和不确定性**。
    

因此，**最适合TDR系统的方案是结合两者的优点，采用一种混合架构：**

1. **将硬实时部分“裸机化”**:
    
    - **数据采集流水线 (DCMI+DMA) 完全由硬件驱动** 。
        
    - **DMA中断服务程序 (ISR) 按照裸机方式编写**，其优先级设置为系统最高。ISR的任务极其简单：判断是哪个缓冲区完成，然后直接**释放一个二进制信号量**给RTOS任务。
        
2. **将非硬实时部分“RTOS化”**:
    
    - 创建一个**最高优先级的`TDR_Process_Task`**。此任务是系统中唯一的硬实时任务，它只等待DMA中断发出的信号量。一旦被唤醒，它将不被任何其他任务抢占，直到处理完当前数据缓冲区。这确保了它能像在裸机环境中一样，拥有对CPU的绝对控制权，满足处理时间要求。
        
    - 将TDR算法处理后的结果（如故障距离、波形数据指针等）打包，通过**消息队列**发送给其他任务 。
        
    - 创建**中低优先级的任务**来处理通信、UI、系统管理等。这些任务以异步、解耦的方式消费`TDR_Process_Task`产生的数据。
        

**这种混合架构的优势在于**： 它将FreeRTOS的上下文切换开销从“中断响应”的关键路径中移出，保证了数据处理任务的及时唤醒；同时，又充分利用了RTOS强大的任务管理能力，将复杂的后台任务（如分包发送大数据帧 ）清晰地分离开来，使得整个系统既有裸机般的性能，又有操作系统带来的结构清晰和易于扩展的优点。这完全符合您提供的这份专业开发方案中所蕴含的“事件驱动”和“分离耗时计算”的设计哲学 。
本文档旨在提供一个基于 **“内核裸机化，外围RTOS化”** 混合架构的详细软件编写方案。该方案专为STM32H7系列MCU设计，旨在满足TDR系统对高速数据处理的硬实时要求，同时保证软件系统的结构清晰与可扩展性。

## 1. 项目代码结构

建议将项目代码按功能模块划分，创建以下文件结构：

```
/Core
  /Inc
    - main.h
    - tdr_system_init.h
    - tdr_acquisition.h
    - tdr_processing.h
    - tdr_communication.h
    - tdr_ui.h
    - FreeRTOSConfig.h
  /Src
    - main.c
    - stm32h7xx_it.c      // 中断服务函数
    - tdr_system_init.c
    - tdr_acquisition.c
    - tdr_processing.c
    - tdr_communication.c
    - tdr_ui.c
```

- **`tdr_system_init`**: 负责所有底层初始化，包括时钟、MPU、GPIO、外设等。
    
- **`tdr_acquisition`**: 负责DCMI+DMA的数据采集流水线配置和中断处理。这是系统的“裸机内核”。
    
- **`tdr_processing`**: 包含所有信号处理算法（滤波, STA/LTA, CFD等）。
    
- **`tdr_communication`**: 负责通信协议的实现（打包、COBS、CRC）和发送任务。
    
- **`tdr_ui`**: 负责用户界面（按键、显示等）任务。
    

## 2. 系统启动与初始化流程 (`main.c`)

`main()` 函数的职责是完成所有初始化并启动RTOS调度器，之后它就不再扮演重要角色。

```
// main.c

// 全局RTOS对象句柄
TaskHandle_t       h_processTask;
TaskHandle_t       h_commTask;
TaskHandle_t       h_uiTask;
QueueHandle_t      q_resultsQueue;
SemaphoreHandle_t  sem_bufferReady;

int main(void)
{
  // 1. HAL库底层初始化
  HAL_Init();

  // 2. 系统时钟、MPU、Cache配置 (至关重要！)
  // 必须在此处配置MPU，将DMA缓冲区标记为非缓存区域
  TDR_System_Init(); 

  // 3. 硬件外设初始化
  TDR_GPIO_Init();        // 包括ADC通道选择 MUX
  TDR_Comm_Init();        // UART/CAN 初始化
  TDR_UI_Init();          // LCD, 按键等初始化
  
  // 4. 初始化数据采集流水线 (DCMI + DMA)
  // 此函数会配置好DMA，但先不启动
  TDR_Acquisition_Init(); 

  // 5. 创建RTOS对象
  // 创建一个二进制信号量，用于从ISR通知处理任务
  sem_bufferReady = xSemaphoreCreateBinary();

  // 创建一个消息队列，用于从处理任务向通信任务传递结果
  // 假设每个结果包大小为 sizeof(TdrResult_t)，队列深度为8
  q_resultsQueue = xQueueCreate(8, sizeof(TdrResult_t));

  // 6. 创建RTOS任务
  xTaskCreate(TDR_Process_Task, "ProcessTask", 4096, NULL, tskIDLE_PRIORITY + 3, &h_processTask);
  xTaskCreate(TDR_Comm_Task,    "CommTask",    2048, NULL, tskIDLE_PRIORITY + 2, &h_commTask);
  xTaskCreate(TDR_UI_Task,      "UITask",      1024, NULL, tskIDLE_PRIORITY + 1, &h_uiTask);

  // 7. 启动数据采集
  // 在启动调度器前，手动选择初始通道并启动DMA
  Select_ADC_Channel_A(); // 假设从A通道开始
  TDR_Acquisition_Start();

  // 8. 启动RTOS调度器，此后控制权交给FreeRTOS
  vTaskStartScheduler();

  // 程序永远不会运行到这里
  while (1)
  {
  }
}
```

## 3. 硬实时核心：数据采集与中断 (`tdr_acquisition.c`)

这是系统的“裸机心脏”，必须保证最高的执行效率和确定性。

#### **数据缓冲区定义**

```
// tdr_acquisition.h

#define FRAME_POINTS   (120 * 1024) // 示例: 120k采样点
#define BUFFER_SIZE    (FRAME_POINTS * sizeof(uint8_t))

// 使用MPU配置为非缓存区域！
// __attribute__((section(".dma_buffer"))) 用于链接脚本定位到AXI SRAM
uint8_t dma_buffer[BUFFER_SIZE] __attribute__((section(".dma_buffer")));

// 缓冲区状态
typedef enum {
    BUFFER_STATE_PING,
    BUFFER_STATE_PONG
} BufferState_t;

// 全局变量，用于ISR和任务间通信
volatile BufferState_t ready_buffer_state; 
```

#### **DMA中断服务程序 (ISR)**

这是连接裸机世界和RTOS世界的桥梁。它必须极度精简。

```
// stm32h7xx_it.c

extern SemaphoreHandle_t sem_bufferReady;
extern volatile BufferState_t ready_buffer_state;

// DMA传输完成一半的回调
void HAL_DCMI_LineEventCallback(DCMI_HandleTypeDef *hdcmi)
{
    // 在STM32H7的DCMI中，没有直接的半传输回调，
    // 我们需要在DMA的HT中断中处理
}

// DMA中断处理函数 (关键！)
void DMA2_Stream3_IRQHandler(void) // 假设DCMI使用DMA2 Stream3
{
  BaseType_t xHigherPriorityTaskWoken = pdFALSE;

  // 判断是半传输(HT)还是全传输(TC)中断
  if (__HAL_DMA_GET_FLAG(&hdma_dcmi, DMA_FLAG_HTIF3_7)) // 半传输完成
  {
    __HAL_DMA_CLEAR_FLAG(&hdma_dcmi, DMA_FLAG_HTIF3_7);
    
    // Ping缓冲区已满，通知处理任务
    ready_buffer_state = BUFFER_STATE_PING;
    
    // 释放信号量，唤醒处理任务
    xSemaphoreGiveFromISR(sem_bufferReady, &xHigherPriorityTaskWoken);
  }
  else if (__HAL_DMA_GET_FLAG(&hdma_dcmi, DMA_FLAG_TCIF3_7)) // 全传输完成
  {
    __HAL_DMA_CLEAR_FLAG(&hdma_dcmi, DMA_FLAG_TCIF3_7);
    
    // Pong缓冲区已满，通知处理任务
    ready_buffer_state = BUFFER_STATE_PONG;

    // 释放信号量，唤醒处理任务
    xSemaphoreGiveFromISR(sem_bufferReady, &xHigherPriorityTaskWoken);
  }
  
  // 如果有更高优先级的任务被唤醒，执行上下文切换
  portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

**注意**: 在 `FreeRTOSConfig.h` 中，必须正确配置 `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`，确保DMA中断的优先级高于此值，才能在ISR中安全调用`FromISR`系列API。

## 4. FreeRTOS 任务实现

#### **A. 高优先级 - 数据处理任务 (`TDR_Process_Task`)**

这是系统中唯一的硬实时任务，它必须在下一次DMA中断到来前完成计算。

```
// tdr_processing.c

void TDR_Process_Task(void *argument)
{
    uint8_t* p_buffer_to_process;

    for(;;)
    {
        // 1. 等待信号量，任务在此处阻塞，不消耗CPU
        if(xSemaphoreTake(sem_bufferReady, portMAX_DELAY) == pdPASS)
        {
            // 2. 根据ISR设置的状态，获取待处理缓冲区的指针
            if (ready_buffer_state == BUFFER_STATE_PING) {
                p_buffer_to_process = &dma_buffer[0];
            } else {
                p_buffer_to_process = &dma_buffer[BUFFER_SIZE / 2];
            }

            // 3. 【关键】缓存维护：让CPU的Cache失效
            // 如果没有使用MPU，此步必不可少！
            // SCB_InvalidateDCache_by_Addr((uint32_t*)p_buffer_to_process, BUFFER_SIZE / 2);

            // 4. 执行TDR信号处理算法链
            TdrResult_t result;
            Run_Noise_Filter(p_buffer_to_process, &result);
            Run_STALTA_Detection(p_buffer_to_process, &result);
            Run_CFD_Timing(p_buffer_to_process, &result);
            Calculate_Distance(&result);

            // 5. 将处理结果发送到消息队列，供其他任务使用
            xQueueSend(q_resultsQueue, &result, (TickType_t)10);
        }
    }
}
```

#### **B. 中优先级 - 通信任务 (`TDR_Comm_Task`)**

此任务负责与上位机通信，实现了计算与通信的解耦。

```
// tdr_communication.c

void TDR_Comm_Task(void *argument)
{
    TdrResult_t received_result;
    uint8_t tx_packet[128];

    for(;;)
    {
        // 1. 等待消息队列，任务在此阻塞
        if(xQueueReceive(q_resultsQueue, &received_result, portMAX_DELAY) == pdPASS)
        {
            // 2. 将结果打包成协议格式
            uint32_t packet_len = TDR_Packetize_Result(&received_result, tx_packet);

            // 3. 执行COBS编码和CRC计算
            // ...

            // 4. 通过UART/CAN发送数据包
            // 这个发送函数可以是阻塞的，不会影响高优先级的数据处理任务
            TDR_Send_Packet(tx_packet, packet_len);
        }
    }
}
```

#### **C. 低优先级 - UI任务 (`TDR_UI_Task`)**

此任务处理所有与用户交互相关的、非时间关键的操作。

```
// tdr_ui.c

void TDR_UI_Task(void *argument)
{
    for(;;)
    {
        // 1. 检查按键输入
        Check_Key_Press();

        // 2. 更新LCD显示（例如，显示最新的故障距离）
        Update_Display();

        // 3. 任务延时，让出CPU给其他任务
        vTaskDelay(pdMS_TO_TICKS(50)); // 每50ms运行一次
    }
}
```

这份指南为您描绘了整个项目的软件骨架。按照这个结构进行填充，您就可以构建一个既能满足硬实时处理需求，又具备良好模块化和可扩展性的高性能TDR系统。祝您编码顺利！