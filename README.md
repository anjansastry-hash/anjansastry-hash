### Anjaneya Sastry Kappagantu

I run large open models on Apple silicon, measure what happens, and report it.

This is my personal account. The work here is my own, done on my own time, and does not speak for AT&T.

#### What I work on

- **Local models with MLX.** I load, fine-tune and test frontier-size open models on a Mac Studio M3 Ultra with 512 GB. When a new model breaks in `mlx-lm`, I report it with numbers.
- **System One: small, fast decision models.** Most of what an agent decides is a quick yes or no, and a small classifier can make that call faster and cheaper than a large model. I test such classifiers on a public benchmark of telecom calls. [`nikasha`](https://github.com/anjansastry-hash/nikasha) is my exam harness for them: one sealed test, many classifiers.
- **Chained System One (under construction).** A new idea for getting more efficiency out of System One models at very little overhead: small language models sit in front and intercept the routine calls.
- **Agents that know when to stop.** [`selective-attachment`](https://github.com/anjansastry-hash/selective-attachment) makes an agent weigh what would be lost before a destructive action, and scale its caution to match.
- **Learning at inference time.** Reinforce-or-Retrain (RoR) is my method for deciding where a human correction should live: in the context, or in the weights. [`delta-mem-mlx`](https://github.com/anjansastry-hash/delta-mem-mlx) ports δ-mem, a small online memory, to MLX.
- **Sanskrit and KANs.** Kolmogorov–Arnold Networks applied to Pāṇinian grammar.

#### In other people's projects

- `ml-explore/mlx-lm` [#1418](https://github.com/ml-explore/mlx-lm/issues/1418): GLM-5.2 failed to load. I reported it, then confirmed the fix with measurements on 512 GB.
- `ml-explore/mlx-lm` [#1416](https://github.com/ml-explore/mlx-lm/pull/1416): a tool-call parser for MiniMax-M3 (open).

#### Talks

- *When Your Agent Is Wrong: Confidence-Gated Routing and Failure Handling for Multi-Server MCP*. MCP Dev Summit Toronto, October 2026. [Recording](https://www.youtube.com/watch?v=zANNbEs0yw8)
- Learning at inference time. Agent Conf Warsaw, September 2026. [Recording](https://www.youtube.com/watch?v=Jh5_gYHHupI)
- *Beyond Scoped Credentials: Gating Autonomous Agent Actions on Loss and Irreplaceability*. Identity Week America, September 2026.
- *Where Does a "No" Go? Guardrails, Context or Weights*. Atlanta Developers' Conference, October 2026.
- *Fine-Tuning Frontier Models on Apple Silicon: A Practical Guide to MLX-Powered Local LLMs*.

Coming up in 2027: *Learning at Inference Time: TTT, TAO, and δ-mem Locally on Apple Silicon* at AI Developer World in February, and Identity Week America in September.

The full list is on [Sessionize](https://sessionize.com/anjaneya-sastry-kappagantu/).

#### Day job and the rest

Lead Principal Solution Architect at AT&T, with 25+ years in enterprise and telecom BSS, the ordering and billing systems behind a phone company. I was AT&T's solution architect for the first iPhone launch. Aerospace engineer by training. Professional tabla player.

[LinkedIn](https://www.linkedin.com/in/anjsastry) · [Sessionize](https://sessionize.com/anjaneya-sastry-kappagantu/)
