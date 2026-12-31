# Frontier models and the open-weight price race

*December 2026 · Research through December 30*

December’s model releases made the choice of an AI system more consequential and more complicated. OpenAI and Anthropic pushed their flagship models into coding and professional work, while Amazon, Nvidia, Mistral and the Qwen team offered alternatives that organizations can deploy or adapt themselves. Google and Meta pursued efficiency at different points in the market. The result is a wider set of trade-offs among capability, latency, cost and control.

## The premium end moves quickly

[OpenAI’s GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) emphasized coding, visual design and professional tasks. OpenAI reported strong agentic coding results and compared cost per task at particular reasoning settings. [Anthropic’s Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) followed later in the month at the same token prices as their predecessors. Anthropic also made Sonnet the default on its Free plan and described routing some sensitive requests to earlier models.

A benchmark ranking can help shortlist models. Its usefulness depends on the workload, the agent harness and the effort setting. A model that completes a coding task with fewer retries may be cheaper in practice even when its token price is higher. Buyers should compare completed work, review time and failure rates under their own conditions.

## More ways to control deployment

[Amazon’s Ergo](https://www.aboutamazon.com/amazon-ergo) brought the company into the open-weight reasoning market for enterprise agents and software development. [Nvidia’s Nemotron 4 announcement](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) paired a general model with domain-focused offerings and a risk benchmark. Both announcements tie model choice to the infrastructure and distribution channels that serve it.

The [Qwen4 release](https://huggingface.co/blog/qwen4) offered a multimodal mixture-of-experts design with support across several inference runtimes. [Mistral’s previews of Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) added another efficient open-weight option, developed with Nvidia. [Thinking Machines Lab’s Inkling 2 Mini Base](https://thinkingmachines.ai/news/inkling-2-mini-base/) addressed a different audience, researchers who want to study and customize post-training behavior. A base model requires a different deployment plan from a ready-to-use assistant.

Open weights create room to inspect, host and customize a model. The operator still needs to account for hardware, serving software, security and ongoing evaluation. The cost of running a model depends on utilization and the expertise available to maintain it.

## Efficiency becomes a product decision

[Meta’s Muse Ember 1.1](https://research.meta.ai/blog/muse-ember-1-1) focused on cost per task relative to earlier models, while [Google’s Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) targeted fast, high-volume work. These releases point to a practical division of labor. A team can use a lighter model for repeatable steps and reserve a more capable system for difficult work, provided it can detect when the lighter model needs help.

December’s announcements supply useful candidates for that decision. They leave the final comparison to the people running the workflow. Measure the cost of a verified result, keep the evaluation set representative and revisit the choice as models and prices change.

## Research references

- [OpenAI introduces GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
- [Anthropic releases Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Amazon introduces open-weight Ergo](https://www.aboutamazon.com/amazon-ergo) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-02-tldr-ai)
- [Nvidia expands the Nemotron open-model family](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-02-tldr-ai)
- [Qwen4 brings hybrid multimodal design to open weights](https://huggingface.co/blog/qwen4)
- [Mistral previews Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-18-tldr-ai)
- [Thinking Machines releases Inkling 2 Mini Base](https://thinkingmachines.ai/news/inkling-2-mini-base/) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-14-tldr-ai)
- [Meta releases Muse Ember 1.1](https://research.meta.ai/blog/muse-ember-1-1) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-09-tldr-ai)
- [Google introduces Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-21-tldr-ai)

Related registry events 1, 4, 13, 19, 27, 28, 35, 36, 39.


