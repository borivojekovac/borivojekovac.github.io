# The model market is splitting over control

Period · October 1–31, 2026  
Theme · Model access, open weights and inference costs

October gave developers a crowded set of choices about where intelligence should run and who should control it. OpenAI and Anthropic pushed smaller or faster models into everyday workflows, Google widened access to its flagship, and Meta and Mistral put open weights into the discussion. The meaningful differences increasingly sit in deployment rights, latency and the cost of completing a task.

## The inexpensive tier is getting more capable

OpenAI brought GPT-6 and its interactive interface to a wider ChatGPT audience on October 7. The interface can generate controls, charts and task-specific visual tools alongside text. Later in the month, GPT-6.1 Terra targeted computer use and high-volume work. OpenAI listed standard API rates of $1 per million input tokens and $5 per million output tokens. The company also made Terra available in Work and Codex. [1](https://openai.com/index/gpt-6-for-everyone/) [2](https://openai.com/index/introducing-gpt-6-1-terra/)

Anthropic’s Haiku 5.5 took a similar economic angle. The company positioned it for summaries, classification and subagents, estimating an average running cost about 75% below Haiku 4.5. Google broadened Gemini 4 Argon access on October 13 after a restricted preview. VentureBeat reported introductory rates of $2 and $10 per million input and output tokens. Those figures describe token prices and company claims, and the cost of a finished workflow depends on how many tokens and retries it consumes. [3](https://www.anthropic.com/claude-haiku-5-5) [4](https://venturebeat.com/technology/google-makes-gemini-4-argon-broadly-available-with-limited-time-low-api-pricing-of-2-10-per-1m-token)

## Open weights have a deployment cost

Meta introduced Muse Wonder and Wonder Full for more demanding work, citing its own frontier comparisons. It subsequently released the multimodal Muse Spark Open, with 816 billion parameters and a stated million-token context window. Reporting on Mac support also highlighted the substantial memory required for local use. A downloadable model gives an organization more deployment control while leaving it responsible for hardware and operations. [5](https://techcrunch.com/2026/10/12/meta-releases-its-first-frontier-model-muse-wonder/) [6](https://techcrunch.com/2026/10/15/meta-launches-an-open-weight-model-that-runs-on-macs/)

Mistral made the gap between announcement and availability particularly visible. It introduced the trillion-parameter Large 4 through a guarded hosted endpoint on October 6, then released the weights on October 29. The company emphasized self-hosting for organizations that want to control sensitive deployments. Reflection’s Beam offered another open-weight proposition, claiming competitive reasoning with less inference compute. Its 501 billion total parameters include a smaller active subset, illustrating why parameter counts alone tell buyers little about running costs. [7](https://techcrunch.com/2026/10/06/mistrals-new-1t-model-aims-to-leapfrog-closed-and-open-rivals/) [8](https://techcrunch.com/2026/10/29/mistral-releases-weights-for-its-trillion-parameter-ai-model-targeting-cybersecurity/) [9](https://techcrunch.com/2026/10/05/reflection-debuts-beam-a-open-weight-ai-model-to-rival-chinese-models-at-lower-compute-cost/)

## Access is also a policy question

DeepSeek released a V4.1 Flash update on October 17, advertising improvements in coding and complex tasks. Two days later, VentureBeat reported the US government’s disclosure of an earlier order removing DeepSeek technology from federal civilian agencies. The same model can therefore be technically attractive and ineligible for a particular buyer. [10](https://venturebeat.com/security/deepseek-v4-1-flash-1017-arrives-with-improved-benchmarks-just-as-the-u-s-government-bans-it-from-agencies-what-enterprises-should-do)

The practical comparison now needs three columns. Measure task success and latency on representative work, calculate total cost including retries and infrastructure, and check whether the deployment and procurement terms fit the intended environment. A model leaderboard can inform that decision, but it cannot make it.

## Sources

- [OpenAI rolls GPT-6 and Intelligent UI out more broadly](https://openai.com/index/gpt-6-for-everyone/) · 2026-10-07
  - [TechCrunch](https://techcrunch.com/2026/10/07/chatgpt-is-getting-a-lot-more-visual-with-the-launch-of-a-new-interface/) · 2026-10-07
- [OpenAI introduces GPT-6.1 Terra](https://openai.com/index/introducing-gpt-6-1-terra/) · 2026-10-26
- [Anthropic launches Claude Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5) · 2026-10-07
- [Google broadens access to Gemini 4 Argon](https://venturebeat.com/technology/google-makes-gemini-4-argon-broadly-available-with-limited-time-low-api-pricing-of-2-10-per-1m-token) · 2026-10-13
- [Meta introduces Muse Wonder and Wonder Full](https://techcrunch.com/2026/10/12/meta-releases-its-first-frontier-model-muse-wonder/) · 2026-10-12
- [Meta releases Muse Spark Open weights](https://techcrunch.com/2026/10/15/meta-launches-an-open-weight-model-that-runs-on-macs/) · 2026-10-15
- [Mistral previews the trillion-parameter Large 4](https://techcrunch.com/2026/10/06/mistrals-new-1t-model-aims-to-leapfrog-closed-and-open-rivals/) · 2026-10-06
- [Mistral releases Large 4 weights](https://techcrunch.com/2026/10/29/mistral-releases-weights-for-its-trillion-parameter-ai-model-targeting-cybersecurity/) · 2026-10-29
- [Reflection unveils its Beam model](https://techcrunch.com/2026/10/05/reflection-debuts-beam-a-open-weight-ai-model-to-rival-chinese-models-at-lower-compute-cost/) · 2026-10-05
- [DeepSeek updates V4.1 Flash](https://venturebeat.com/security/deepseek-v4-1-flash-1017-arrives-with-improved-benchmarks-just-as-the-u-s-government-bans-it-from-agencies-what-enterprises-should-do) · 2026-10-17

Related registry events: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
