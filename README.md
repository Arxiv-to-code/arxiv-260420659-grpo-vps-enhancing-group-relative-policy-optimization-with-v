# GRPO-VPS: Enhancing Group Relative Policy Optimization with Verifiable Process Supervision for Effective Reasoning

> Unofficial implementation scaffold — arXiv:2604.20659

[![arXiv](https://img.shields.io/badge/arXiv-2604.20659-b31b1b.svg)](https://arxiv.org/abs/2604.20659)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)]()

## Paper

**GRPO-VPS: Enhancing Group Relative Policy Optimization with Verifiable Process Supervision for Effective Reasoning**  
Jingyi Wang, Lei Zhu, Tengjin Weng, Song-Li Wu, Haochen Tan  
[https://arxiv.org/abs/2604.20659](https://arxiv.org/abs/2604.20659)

### Abstract

Reinforcement Learning with Verifiable Rewards (RLVR) has advanced the reasoning
capabilities of Large Language Models (LLMs) by leveraging direct outcome verification
instead of learned reward models. Building on this paradigm, Group Relative Policy
Optimization (GRPO) eliminates the need for critic models but suffers from indiscriminate
credit assignment for intermediate steps, which limits its ability to identify effective
reasoning strategies and incurs overthinking. In this work, we introduce a model-free and
verifiable process supervision via probing the model's belief in the correct answer
throughout its reasoning trajectory. By segmenting the generation into discrete steps and
tracking the conditional probability of the correct answer appended at each segment
boundary, we efficiently compute interpretable segment-wise progress measurements to
refine GRPO's trajectory-level feedback. This approach enables more targeted and sample-
efficient policy updates, while avoiding the need for intermediate supervision derived
from costly Monte Carlo rollouts or auxiliary models. Experiments on mathematical and
general-domain benchmarks show consistent gains over GRPO across diverse models: up to
2.6-point accuracy improvements and 13.7% reasoning-length reductions on math tasks, and
up to 2.4 points and 4% on general-domain tasks, demonstrating strong generalization.

---

## Overview

This repository provides a structured implementation scaffold for the above paper.
The core algorithms are stubbed out — contributions to complete the implementation are welcome.

## Project Structure

```
.
├── main.py              # Entry point (train / eval / infer)
├── requirements.txt     # Python dependencies
├── config.yaml          # Hyperparameter config
├── data/                # Dataset directory (not included)
└── outputs/             # Training outputs
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Train (stub — implement main.py first)
python main.py --mode train --config config.yaml

# Eval
python main.py --mode eval --checkpoint outputs/checkpoints/best.pt
```

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Model architecture | 🚧 Stub | See `Model.forward()` in main.py |
| Training loop | 🚧 Stub | See `train()` in main.py |
| Data loading | 🚧 Stub | See `load_data()` in main.py |
| Evaluation | 🚧 Stub | See `Model.evaluate()` in main.py |

## Citation

```bibtex
@article{grpo-vps2026,
  title={GRPO-VPS: Enhancing Group Relative Policy Optimization with Verifiable Process Supervision for Effective Reasoning},
  author={Jingyi Wang and Lei Zhu and Tengjin Weng and Song-Li Wu and Haochen Tan},
  journal={arXiv preprint arXiv:2604.20659},
  year={2026}
}
```

## License

MIT
