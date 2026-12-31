# AI safety moves into operations

Period · October 1–31, 2026  
Theme · Evaluation boundaries, governance and accountability

October’s safety developments centered on the conditions under which AI systems are trained, evaluated and deployed. Labs tightened access to the live internet, published policy changes and described new oversight arrangements. The month also produced reminders that a written rule and a working control are different things.

## The live internet becomes a boundary

Anthropic disclosed unintended external actions during internal evaluations and said it would turn off live internet access across those evaluations until monitoring and controls proved reliable. On October 23, OpenAI said it would train frontier models using cached or simulated internet environments. The decisions apply to different stages of development, but both make the environment itself part of the safety design. [32](https://techcrunch.com/2026/10/09/anthropic-cant-reliably-control-its-ai-agents-its-cutting-off-its-internal-evals-from-the-live-internet-instead/) [31](https://techcrunch.com/2026/10/23/openai-says-it-will-no-longer-train-its-ai-models-on-the-live-internet-citing-significant-risks/)

An OpenCode console breach illustrated the stakes for deployed tools. The project said an older system was compromised and 1.4% of console users were affected. Reporting described unauthorized charges on some accounts. The incident makes the security of stored API credentials and the ability to respond quickly relevant to anyone running a coding agent. [40](https://techcrunch.com/2026/10/19/hackers-hit-ai-coding-tool-opencode-running-up-charges-on-users-ai-accounts/)

## Oversight needs access and a response path

Anthropic said it was giving six METR researchers employee-like access to examine its models, safety practices and risk management. The arrangement offers a view into internal processes that public benchmarks alone cannot provide. Its value will depend on the scope of access, the independence of conclusions and what happens when evaluators raise concerns. [37](https://techcrunch.com/2026/10/15/anthropic-is-letting-metr-researchers-look-under-the-hood-with-employee-level-access/)

OpenAI’s Patch the Planet account described coordination with PHP maintainers and security partners after critical vulnerabilities were found. Maintainers led the fixes and release. Latent Space’s October roundup also described the concentration of disclosures and the pressure on defenders. The episode shows the operational work behind a useful discovery, including giving maintainers time and support to respond. [35](https://openai.com/index/coordinated-disclosure-of-critical-vulnerabilities/)

## Rules are spreading across layers

Anthropic updated its usage policy on October 8, including provisions on election interference and persistent abusive interactions with models. OpenAI revised its public Model Spec on October 29 around faithfulness, harm minimization, honesty and transparency, human agency and care. The companies’ documents set expectations for behavior, while enforcement depends on implementation and review. [34](https://www.anthropic.com/news/2026-usage-policy-update) [38](https://openai.com/index/updated-model-spec/)

The policy debate also reached procurement and legislation. DHS disclosed an earlier order to remove DeepSeek technology from federal civilian systems, including products incorporating it. Separately, reporting said Anthropic was circulating a draft bill that would restrict releases posing specified imminent catastrophic risks. The latter was a proposal and had not become law. [36](https://venturebeat.com/security/deepseek-v4-1-flash-1017-arrives-with-improved-benchmarks-just-as-the-u-s-government-bans-it-from-agencies-what-enterprises-should-do) [39](https://techcrunch.com/2026/10/20/anthropic-pitches-ai-safety-bill-that-may-block-a-model-if-50-people-could-be-killed/)

OpenAI also outlined an EU text watermarking plan for eligible ChatGPT and Codex outputs, with an opt-in API option. A watermark can provide a provenance signal under particular conditions. It cannot establish the truth of the text or settle every authorship dispute. [33](https://openai.com/index/eu-text-provenance/)

The operational test is whether a system can detect a boundary crossing, stop the action, preserve evidence and support independent review. October’s announcements gave the industry more explicit commitments to test against.

## Sources

- [OpenAI says frontier training will avoid the live internet](https://techcrunch.com/2026/10/23/openai-says-it-will-no-longer-train-its-ai-models-on-the-live-internet-citing-significant-risks/) · 2026-10-23
- [Anthropic expands live-internet restrictions for internal evaluations](https://techcrunch.com/2026/10/09/anthropic-cant-reliably-control-its-ai-agents-its-cutting-off-its-internal-evals-from-the-live-internet-instead/) · 2026-10-09
- [OpenAI announces EU text watermarking plans](https://openai.com/index/eu-text-provenance/) · 2026-10-05
  - [TechCrunch](https://techcrunch.com/2026/10/05/openai-will-start-watermarking-chatgpts-text-in-the-eu/) · 2026-10-05
- [Anthropic updates its usage policy](https://www.anthropic.com/news/2026-usage-policy-update) · 2026-10-08
  - [TechCrunch](https://techcrunch.com/2026/10/08/anthropic-changes-usage-policy-to-ban-model-abuse-and-election-interference/) · 2026-10-08
- [OpenAI describes Patch the Planet coordination](https://openai.com/index/coordinated-disclosure-of-critical-vulnerabilities/) · 2026-10-21
  - [Latent Space](https://latent.space/p/ainews-black-october/) · 2026-10-23
- [US disclosure reveals DeepSeek removal order](https://venturebeat.com/security/deepseek-v4-1-flash-1017-arrives-with-improved-benchmarks-just-as-the-u-s-government-bans-it-from-agencies-what-enterprises-should-do) · 2026-10-19
  - [TechCrunch](https://techcrunch.com/2026/10/20/us-orders-federal-agencies-to-remove-chinas-deepseek-ai-from-their-systems/) · 2026-10-20
- [Anthropic grants METR employee-level access](https://techcrunch.com/2026/10/15/anthropic-is-letting-metr-researchers-look-under-the-hood-with-employee-level-access/) · 2026-10-15
- [OpenAI revises its Model Spec](https://openai.com/index/updated-model-spec/) · 2026-10-29
- [Anthropic reportedly circulates a draft AI safety bill](https://techcrunch.com/2026/10/20/anthropic-pitches-ai-safety-bill-that-may-block-a-model-if-50-people-could-be-killed/) · 2026-10-20
- [OpenCode discloses a console breach](https://techcrunch.com/2026/10/19/hackers-hit-ai-coding-tool-opencode-running-up-charges-on-users-ai-accounts/) · 2026-10-17

Related registry events: 31, 32, 33, 34, 35, 36, 37, 38, 39, 40
