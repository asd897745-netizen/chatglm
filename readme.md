# ChatGLM 古诗生成微调实验

本项目基于本地 ChatGLM 模型进行古诗生成微调。输入主题、关键词和体裁后，模型生成对应的五言或七言古诗。

默认模型目录为：

```text
./chatglm
```

该目录需要包含完整的 ChatGLM tokenizer、配置、自定义模型代码和权重文件。基于 Qwen 训练出的 LoRA adapter 不能直接复用于 ChatGLM，需要使用本项目重新训练 ChatGLM LoRA。

---

## 文件说明

### `data/bulid.py`

从原始数据集中构建适合微调训练的 jsonl 数据。

### `data/poem_sfttang.jsonl`

构建好的微调训练数据集，共 5000 条。

### `train.py`

LoRA 微调训练代码，直接运行即可开始训练。

### `data/test.jsonl`

测试集，共 50 条样本。

### `infer.py`

推理生成代码。

不加 `--lora_path` 时，使用原始 ChatGLM 模型推理。

加上 `--lora_path` 时，使用微调后的 ChatGLM LoRA 模型推理。

运行示例：

```bash
python infer.py --lora_path ./output/chatglm_poem_lora_tang --output_file ./output/chatglm_lora_results.jsonl
```

### `chat.py`

命令行交互式对话脚本。

不加 `--lora_path` 时，和原始 ChatGLM 模型对话。

加上 `--lora_path` 时，和微调后的 ChatGLM LoRA 模型对话。

运行示例：

```bash
python chat.py --lora_path ./output/chatglm_poem_lora_tang
```

### `eval.py`

评测脚本。

将 `infer.py` 生成的结果 json 文件导入后，计算三个指标：

- 格式正确率
- 关键词覆盖率
- BLEU-4(char)

---

## 运行方式

### 1. 构建训练数据

```bash
python data/bulid.py
```

运行后会生成：

```text
data/poem_sfttang.jsonl
```

### 2. 训练 LoRA

```bash
python train.py
```

训练完成后会得到微调后的 LoRA 权重。

### 3. Base 模型推理

```bash
python infer.py --output_file ./output/chatglm_base_results.jsonl
```

### 4. LoRA 微调后模型推理

```bash
python infer.py --lora_path ./output/chatglm_poem_lora_tang --output_file ./output/chatglm_lora_results.jsonl
```

### 5. 命令行对话

使用原始 ChatGLM：

```bash
python chat.py
```

使用微调后的 ChatGLM LoRA：

```bash
python chat.py --lora_path ./output/chatglm_poem_lora_tang
```

### 6. 评测结果

```bash
python eval.py --result_file ./output/chatglm_base_results.jsonl
python eval.py --result_file ./output/chatglm_lora_results.jsonl
```

---

## 评测指标

### 格式正确率

判断模型生成的诗是否符合指定体裁，例如五言、七言。

### 关键词覆盖率

统计输入关键词在生成诗句中的出现情况。

### BLEU-4(char)

衡量模型生成的诗和参考诗在字面 n-gram 上的相似程度。

由于古诗生成是开放式任务，BLEU 只作为参考，主要关注格式正确率和关键词覆盖率。

---

## 实验结果


| 模型             | 样本数 | 格式正确率 | 平均关键词覆盖率 | BLEU-4(char) |
| -------------- | --- | ----- | -------- | ------------ |
| ChatGLM Base   | 50  | 60%   | 93.33%   | 6.86         |
| ChatGLM + LoRA | 50  | 94%   | 96%      | 5.37         |


---

## 结果说明

切换到 ChatGLM 后，需要重新训练 LoRA adapter 并运行评测脚本生成新的指标。

评测时主要关注微调后的模型是否更能遵守古诗格式要求，并覆盖输入关键词。

BLEU-4(char) 由于古诗生成具有开放性，只作为辅助参考。