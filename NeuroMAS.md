# NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning

Multi-agent LLM training that treats the agent system as a layered network and optimizes all agents jointly from the final task reward.

First public date: 2026-05-16 (arXiv v1). Conference venue: STAI-X 2026 (PMLR 335:611-623).

Authors: Haoran Lu, Luyang Fang, Wenxuan Zhong, Ping Ma.

Classification: 2026 · Agent RL · cooperative multi-agent LLM training.

## Method

Language-agent nodes are arranged in a feed-forward topology and exchange text messages along its edges. Nodes are role-free but structure-aware: each node knows its position and output format, and no node is assigned a role such as planner, critic, or verifier. Each node has its own LoRA adapter on a shared frozen backbone. All adapters are trained jointly with REINFORCE from a single terminal reward on the final answer, without intermediate labels or role-specific rewards.

Depth, width, and connectivity define the architecture. Progressive growth expands a trained topology into a larger one: nodes at corresponding positions inherit their adapters, new nodes are initialized separately, and the expanded system is trained further with the same reward.

## Evidence

The paper evaluates ARC-Challenge, BBH-Navigate, three MMLU subjects, and HumanEval with a Qwen3-0.6B backbone, ARC-Challenge with Gemma-3-1B-IT, and HMMT Feb 2026 with DeepSeek-R1-Distill-Qwen-7B. Comparisons include fixed-backbone collaboration methods, trained multi-agent baselines, and a parameter-matched single-LLM RL control. Findings are author-reported.

## Sources and artifacts

[Paper](https://arxiv.org/abs/2605.16757) · [Official code](https://github.com/haoranlustat/NeuroMAS) (NeuroMAS-3 and the single-LLM RL control on ARC-Challenge).

[Back to 2026 Agent RL](README.md#2026--agent-rl).
