<div align="center">

# SpeedAI Lab

**Research on LLM architectures, agents, and AI for science.**

[![Website](https://img.shields.io/badge/Website-speedai.com-1f6feb?style=flat-square&logo=googlechrome&logoColor=white)](https://speedai.com)
[![GitHub](https://img.shields.io/badge/GitHub-SpeedAI--Lab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/SpeedAI-Lab)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-SpeedAI--Lab-ffd21e?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/SpeedAI-Lab)
[![ModelScope](https://img.shields.io/badge/ModelScope-SpeedAI--Lab-6d28d9?style=flat-square&logo=modelscope&logoColor=white)](https://www.modelscope.cn/organization/SpeedAI-Lab)
[![Contact](https://img.shields.io/badge/Contact-team%40speedai.com-2ea44f?style=flat-square&logo=maildotru&logoColor=white)](mailto:team@speedai.com)

</div>

---

## About

SpeedAI Lab is the research organization behind **[SpeedAI](https://speedai.com)**, a platform
that helps researchers search, read, write, and reason over scientific literature.

Our research is organized around three directions: the **architectures** that make large language
models cheaper and more capable, the **agents** built on top of them, and the **scientific
workflows** they can automate. We prefer work that ships — open code, released checkpoints, and
reproducible evaluation setups — so each direction below is paired with what we have released.

<!-- TODO(填写): 一句话补充团队背景，例如成立时间 / 依托单位 / 所在地 -->

---

## Research Areas

### 1. LLM Architecture

Making attention cheap over long contexts, without giving up retrieval quality.

- Gated linear attention and state-space hybrids (GDN, KDA, GDN2, Mamba-2, RWKV-7) as alternatives
  to full attention.
- Memory design — how recurrent state is initialized and allocated across heads and layers.
- Reproducible training and evaluation: one entry point for many architecture × method
  combinations, with published checkpoints, samples, and predictions.

### 2. Agents

Turning models into systems that can carry out multi-step work rather than answer single questions.

- Long-horizon task execution, planning, and tool use.
- Retrieval and memory for agents that operate over large document collections.
- Evaluation of agent reliability under real, noisy research workloads.

### 3. AI4Science

Applying the above to how research itself gets done, and to the scientific models that do the work.

- **Scientific models** — domain foundation models trained on scientific data: molecular structures,
  materials, biological sequences, and experimental measurements. We study pretraining objectives,
  data curation and representation, scaling behavior, and evaluation against domain-specific tasks
  rather than generic benchmarks.
- **Scientific reasoning** — how models acquire and use domain knowledge, and where they still fail
  on quantitative, mechanistic, and experimental reasoning.
- Literature understanding, synthesis, and writing assistance.
- Agentic research tooling for search, reading, and data analysis.
- Benchmarks that measure usefulness to researchers instead of benchmark-only scores, including
  [Codar-Bio-Bench](https://github.com/SpeedAI-Lab/Codar-Bio-Bench).

---

## Featured Repositories

Selected releases across architectures and agents:

| Repository | What it is | Links |
| --- | --- | --- |
| **[Codar-Bio-Bench](https://github.com/SpeedAI-Lab/Codar-Bio-Bench)** | Evidence-grounded benchmark for autonomous agents on 20 open-ended bioinformatics studies, with 347 research criteria, 62 figure units, and four complementary evaluation signals. | [Paper](https://arxiv.org/abs/2612.25928) · [Project page](https://speedai.com/research/codar-bio-bench) · [Hugging Face](https://huggingface.co/datasets/SpeedAI-Lab/Codar-Bio-Bench) · [ModelScope](https://www.modelscope.cn/datasets/SpeedAI-Lab/Codar-Bio-Bench) |
| **[DAMI](https://github.com/SpeedAI-Lab/DAMI)** | Dual-Axis Memory Initialization for Enhanced Long-Context Retrieval in Gated Linear Attention. One training entry point covering 15 combinations of GDN / KDA / GDN2 / Mamba-2 / RWKV-7 × Random / PoST / DAMI. | [Paper](https://arxiv.org/abs/2610.41994) · [Project page](https://speedai.com/research/dami) · [Hugging Face](https://huggingface.co/SpeedAI-Lab/DAMI) · [ModelScope](https://www.modelscope.cn/models/SpeedAI-Lab/DAMI) |

<!-- TODO(填写): 有新论文/开源项目时，按上面一行格式继续追加 -->

---

## Contact

For collaborations, research internships, or questions about the code, write to us — we are always
glad to talk with people working on the same problems.

- Website: [speedai.com](https://speedai.com)
- Email: [team@speedai.com](mailto:team@speedai.com)

---

<div align="center">
<sub>SpeedAI Lab · LLM architectures · agents · AI for science</sub>
</div>
