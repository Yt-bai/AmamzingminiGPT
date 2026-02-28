# 🚀Amamzing！MiniGPT
 ## 👍2025年11月，Andrej Karpathy 做了一个端到端的mini ChatGPT 复刻训练框架。
 #### 📚在单台 GPU 节点上跑通，并且代码“hackable”（好读、好改）。它覆盖了 LLM 的主要阶段：tokenizer 训练 → 预训练 → 微调 → 评估 → 推理 → 聊天 Web UI
 #### 📚README 里给了一个很强的主张：你可以用相对低的算力成本，在短时间内训练出 GPT-2 能力级别的模型，并通过类似 ChatGPT 的 Web UI 跟它对话。
 #### 📚不仅提供“训练模型”的代码（Transformer/训练循环/推理），还把数据准备和 tokenizer训练也一起打包成同一套流程里。也就是说，你可以从原始文本出发，在同一个 repo 里训练出自己的 BPE 词表，然后再用它把文本转成 token 去训练模型。
 附上链接：https://github.com/karpathy/nanochat

