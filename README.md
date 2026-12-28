## Hi there 👋 I'm Fang Chengjie.

### ✨&nbsp; About Me

🎓 I'm a graduate student majoring in Software Engineering at the **University of Science and Technology of China**.

- 🔧 I work on **RL algorithm infrastructure** for LLM post-training — the whole training ↔ rollout loop: FSDP/Megatron trainer, vLLM/SGLang rollout engines, weight sync & rollout scheduling, in [verl](https://github.com/verl-project/verl).
- 🎯 My main focus is **train–inference inconsistency (训推不一致)**: the same policy scoring differently in the rollout engine and in the trainer. I work on measuring and bounding that gap — weight/data sync and staleness, MoE routing & kernel nondeterminism, precision / quantization mismatch — and on keeping the training signal consistent with what the sampler actually produced.
- 🧪 Upstream contribution: [verl#9601](https://github.com/verl-project/verl/pull/9601) — multi-turn tool-agent loop with score centering (rollout / algo / tests).
- 🧠 Earlier work: **agentic RL on τ²-bench** — failure attribution → trajectory distillation → SFT → GRPO, with ablations on reward shaping and KL anchoring.
- ⚙️ Also spent time on operator-level optimization: fused LayerNorm / embedding CUDA kernels in Paddle.
- 💬 Ask me about **RL infra, GRPO/PPO internals, rollout–train logprob alignment, Python, C++, algorithms**.
- 📫 Reach me at [fangchengjie@outlook.com](mailto:fangchengjie@outlook.com).
