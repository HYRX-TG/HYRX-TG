<div align="center">

# 唐博韬 · HYRX-TG

**5 年云 / 裸金属运维 → AI 应用落地**

Agent · RAG · 大模型推理部署

[技术博客](https://hyrx-tg.github.io/)　|　[邮箱](mailto:3142824371@qq.com)

</div>

---

## 一句话

**把 AI 从 demo 送进生产环境** —— 我懂生产环境会怎么刁难一个系统。

## 精选项目

| 项目 | 是什么 | 关键结果 |
| :-- | :-- | :-- |
| **[aiops-roadmap](https://github.com/HYRX-TG/aiops-roadmap)** | AIOps 智能告警研判闭环：9 类告警源 → 指纹去重/门控降噪 → P0–P3 分流 → RAG 检索 → LLM 研判 → 护栏审批，附 13 区 300 节点知识图谱前端 | 压测降噪 **67.9%**；进模型仅 **18.5%**；12 场景盲测研判 **10/24 → 24/24** |
| **[embroidery-agent](https://github.com/HYRX-TG/embroidery-agent)** | 知绣坊：刺绣企业**私有化双大脑**客服 Agent（云端 API + 本地 Qwen），BM25+FAISS 混合检索 + 多 Agent 编排 + LoRA 微调 | 数据不出内网；**146 条**黄金评测集；LoRA 训练 loss **2.44 → 2.10** |
| **[qwen3-medical-sft](https://github.com/HYRX-TG/qwen3-medical-sft)** | Qwen3-0.6B 中文医疗 R1 推理风格微调 | **12G** 消费级显卡可完整训练 |
| **[strata-inference-tuning](https://github.com/HYRX-TG/strata-inference-tuning)** | 本地大模型推理性能调优实战：从基线、假设、实验到结论的完整方法论 | 实测推翻 5 项主流优化；确认原厂配置局部最优；定位到引擎架构才是瓶颈 |

## 项目分类导航

| 方向 | 项目 |
| :-- | :-- |
| **AIOps / 智能运维** | [aiops-roadmap](https://github.com/HYRX-TG/aiops-roadmap) |
| **Agent / RAG 落地** | [embroidery-agent](https://github.com/HYRX-TG/embroidery-agent) |
| **模型训练与微调** | [qwen3-medical-sft](https://github.com/HYRX-TG/qwen3-medical-sft) |
| **推理部署与调优** | [strata-inference-tuning](https://github.com/HYRX-TG/strata-inference-tuning) · [local-llm-console](https://github.com/HYRX-TG/local-llm-console) |
| **内容沉淀** | [技术博客](https://hyrx-tg.github.io/) · [图床 tbt_images](https://github.com/HYRX-TG/tbt_images) |

## 技术栈

**AI 应用**　`RAG`（混合检索 / rerank / grounding） · `Agent`（多 Agent 编排 / MCP） · `Prompt` · `评测`（Recall@K / faithfulness）

**训练与微调**　`LoRA / QLoRA` · `知识蒸馏` · `LLaMA-Factory` · `RLHF`

**推理部署**　`Ollama` · `vLLM` · `三元量化 / nvfp4 KV` · `MTP 投机解码` · `前缀缓存` · `KV Cache`

**云原生**　`K8s` · `OpenStack` · `Ceph` · `Prometheus / Grafana / ELK` · `Docker` · `Ansible / Jenkins`

**语言**　`Python` · `TypeScript` · `FastAPI` · `Next.js`

## 我在写什么

博客 **131 篇**技术复盘，三条主线：

- **AIOps 实战（6 篇）**：知识图谱前端 + 告警引擎内核 + Dify / StackStorm 编排闭环 + 虚拟机故障注入实验
- **大模型单卡部署（3 篇）**：12G 显存跑 27B —— 三元量化、nvfp4 KV、MTP 投机解码的实测与踩坑
- **NLP 工程**：手写 BiLSTM-CRF 医学 NER，含一个 `loss=-9930` 的 bug 复盘

→ https://hyrx-tg.github.io/

## 经历

| 时间 | 角色 |
| :-- | :-- |
| 2024.09 – 2026.03 | 同方有云（中国电信天翼云）· 裸金属运维工程师 · 参与 DeepSeek R1 部署、落地内部 Ollama 私有化 |
| 2023.05 – 2024.06 | 北京乐和通科技 · 云运维工程师 |
| 2021.06 – 2023.03 | 查特深冷工程系统 · 云运维工程师 |
| 2026.03 – 至今 | 全职 AI 转型：系统课程 + 三个落地项目 |

<sub>常州大学 · 控制工程 · 本科（2017.09 – 2021.06）</sub>
