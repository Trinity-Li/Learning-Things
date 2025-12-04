这是一个 Jupyter Notebook（`.ipynb`）文件，它完整地演示了如何使用 **PEFT**（Parameter-Efficient Fine-Tuning，参数高效微调）库中的 **Prompt Tuning**（提示调优）方法，来微调一个大型因果语言模型（Causal LM）。

这个项目的**核心思想**是：我们不去改变一个大型模型（如 5.6 亿参数的 `bloomz-560m`）的任何原始权重，而是只训练几个（在这个例子中是 8 个）新添加的“虚拟提示” token。

下面是这个 Notebook 的**完整内容总结**，按照代码单元格的执行顺序：

---

### 1. ⚙️ 设置：导入与配置（单元格 1-2）

- **导入 (Cell 1)**：导入所有必需的库，包括 `transformers`（用于加载模型和分词器）、`peft`（用于 Prompt Tuning）、`torch`（用于训练）和 `datasets`（用于加载数据）。
    
- **配置 (Cell 2)**：
    
    - **模型**：指定基础模型为 `bloomz-560m`（一个 5.6 亿参数的模型）。
        
    - **PEFT 配置**：设置 `PromptTuningConfig`。这是最关键的配置：
        
        - `task_type=TaskType.CAUSAL_LM`：任务类型为因果语言模型（文本生成）。
            
        - `prompt_tuning_init=PromptTuningInit.TEXT`：使用一段文本来初始化虚拟提示。
            
        - `num_virtual_tokens=8`：**只训练 8 个虚拟 token**。
            
        - `prompt_tuning_init_text`：用于初始化的文本是 `"Classify if the tweet is a complaint or not:"`。
            
    - **数据**：数据集为 `"twitter_complaints"`（推文抱怨分类）。
        
    - **超参数**：设置 `max_length = 64`, `lr = 3e-2` (一个非常高的学习率，这对于 PEFT 是正常的), `num_epochs = 10`, `batch_size = 8`。
        

---

### 2. 📚 数据准备（单元格 3-5）

- **加载 (Cell 3)**：从本地脚本加载 `twitter_complaints` 数据集。数据集包含一个很小的训练集（50 行）和一个较大的测试集（3399 行）。
    
- **映射 (Cell 3)**：将数据集中数字格式的 `Label`（例如 `2`）映射为人类可读的 `text_label`（例如 `"no complaint"`）。
    
- **预处理 - 训练 (Cell 4)**：
    
    - 定义 `preprocess_function`，这是**将分类任务转换为文本生成任务**的关键。
        
    - 它将每条数据转换成一个**单一序列**，格式为：`"Tweet text : [推文内容] Label : [标签文本]"`。
        
    - **核心技巧**：它创建了一个 `labels` 序列，其中**输入部分（推文）被 `-100` 遮盖（mask）**，只有**标签部分（如 "no complaint"）**才参与损失计算。这强迫模型学会“填空”：在看到 "Label : " 后生成正确的标签。
        
    - 所有序列都被**左填充（Left Padding）**到 `max_length = 64`。
        
    - 该函数被应用到数据集上，并创建了 `train_dataloader` 和 `eval_dataloader`（注意：这里训练集和评估集都使用了那个 50 条的小训练集）。
        
- **预处理 - 测试 (Cell 5)**：
    
    - 定义了一个**不同**的 `test_preprocess_function`。
        
    - 这个函数**只准备输入提示**（例如 `"Tweet text : [推文内容] Label : "`），**不包含答案**。
        
    - 这模拟了真实的**推理（Inference）**场景，即你向模型提问，等待它生成答案。
        

---

### 3. 🧠 模型构建与 PEFT 包装（单元格 6-9）

- **加载基础模型 (Cell 6)**：使用 `AutoModelForCausalLM.from_pretrained` 加载了完整的、5.6 亿参数的 `bloomz-560m` 模型。
    
- **包装 PEFT (Cell 8)**：
    
    - 使用 `get_peft_model(model, peft_config)` 将基础模型“改造”为 PEFT 模型。
        
    - 此操作会**冻结（freeze）** `bloomz-560m` 的所有原始参数，并**只**添加那 8 个虚拟提示作为可训练参数。
        
- **验证参数 (Cell 8)**：
    
    - `model.print_trainable_parameters()` 的输出确认了这一点：
        
    - `trainable params: 8,192` （8 个虚拟 token * 1024 隐藏层维度 = 8192）
        
    - `all params: 559,222,784`
        
    - `trainable%: 0.00146%`
        
    - **这证明了你只训练了模型 0.0015% 的参数来实现微调。**
        
- **查看模型 (Cell 9)**：打印 `model` 结构，显示它现在是一个 `PeftModelForCausalLM`，其内部包含了一个 `PromptEmbedding` 模块。
    

---

### 4. 🚀 训练与评估（单元格 10-11）

- **设置 (Cell 10)**：创建 `AdamW` 优化器。`model.parameters()` **自动只包含那 8,192 个可训练参数**。同时创建了一个线性学习率调度器。
    
- **训练循环 (Cell 11)**：
    
    - 将模型移到 GPU（`model.to(device)`）。
        
    - 执行 10 个周期的标准训练循环（`model.train()`, `loss.backward()`, `optimizer.step()`）。
        
    - 在每个周期后，在评估集上（`model.eval()`）计算**困惑度 (Perplexity, PPL)**。
        
    - **结果**：`eval_ppl`（评估集困惑度）从 `91053` (非常高，表示模型一开始完全不懂) **迅速下降到 `151.48`**。这表明模型**成功学会**了在看到提示后生成正确的标签。
        

---

### 5. 🔬 推理、保存与加载（单元格 12-16）

- **实战测试 1 (Cell 12)**：
    
    - 从测试集中取出第 33 条数据，准备成“提问”格式（`"Tweet text : ... Label : "`）。
        
    - 使用 `model.generate()` **让模型自己生成答案**。
        
    - **结果**：模型成功生成了 `... Label : no complaint...`，表明训练有效。
        
- **保存 (Cell 13)**：
    
    - `model.save_pretrained(peft_model_id)` **只保存了那个微小的 PEFT 适配器**（即 8,192 个参数），而不是整个 5.6 亿参数的模型。
        
- **验证保存 (Cell 14)**：
    
    - 使用 shell 命令 `!du -h` (磁盘占用) 和 `!tree -h` (文件结构) 来检查保存的文件。
        
    - **结果**：`adapter_model.bin`（权重文件）只有 **33K-36K**！这证明了 PEFT 的高效：**你用 30 多 KB 的文件就“捕获”了对 5.6 亿参数模型的微调。**
        
- **重新加载 (Cell 15)**：
    
    - 演示了如何重新加载模型用于部署：
        
    - 1. 加载**基础模型** `bloomz-560m`。
            
    - 2. 加载**PEFT 配置** `PeftConfig`。
            
    - 3. 使用 `PeftModel.from_pretrained` 将**微小的适配器“附加”**到基础模型上。
            
- **实战测试 2 (Cell 16)**：
    
    - 对**重新加载**的模型进行了另一次推理测试（第 4 条数据）。
        
    - **结果**：模型再次成功生成了 `... Label : no complaint...`，**验证了保存和加载流程的正确性**。