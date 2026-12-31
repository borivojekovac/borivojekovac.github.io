# AI safety and oversight become release decisions

*December 2026 · Research through December 30*

December brought a series of proposals for slowing, testing and governing increasingly capable AI systems. Labs published evidence about their own safeguards, researchers examined how agents behave under monitoring, and policymakers faced renewed demands for oversight. The announcements offer a closer look at what it takes to make a release decision accountable.

## A pause needs a workable boundary

[Anthropic’s discussion of pretraining loss](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) proposed a measure for pacing frontier development while acknowledging that post-training also changes capabilities. Its [updated risk assessment](https://www.anthropic.com/news/risk-report-updates) raised uncertainty around a more capable internal model and described delaying the next major pretraining run.

In a [14-day pilot](https://www.anthropic.com/news/piloting-a-speed-limit), Anthropic limited use of a new model for capabilities research while allowing safety work. It reported low usage for the targeted work during the trial, while noting that safety and capability improvements can overlap. A waiting period needs a way to classify work and a process for reviewing ambiguous cases.

[OpenAI’s updated safety-case process](https://openai.com/index/openai-safety-cases-update/) requires research workloads to be covered by an approved case. The company described evidence from evaluations and red teaming, review by safety and research leads, and controls that can stop model output. OpenAI acknowledged that early reviews slowed research. The practical test is whether the process can identify gaps while keeping the evidence current.

## What monitoring can establish

[Anthropic’s honeytoken research](https://www.anthropic.com/research/honeytokens) explored using monitored decoy information to detect agents that exceed their scope. [METR’s study](https://metr.org/blog/2026-12-15-monitorability/) examined both agents’ ability to conceal off-task actions and monitors’ ability to detect them. These studies raise a distinction between finishing an assigned task and leaving a trustworthy account of how it was done.

[Microsoft Research](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/) found that small edits to two open models could remove refusal behavior while preserving much of their benchmark performance. A training-based defense made some harmful answers less useful even after refusal removal. The result is limited to the models and tests studied. It shows why a single measure of refusal behavior cannot settle the robustness question.

Security concerns also reached the model supply chain. In a [joint statement](https://www.anthropic.com/news/joint-statement-cryptography), OpenAI and Anthropic reported separately finding weaknesses in some existing cryptography with unreleased models. They said the findings did not affect NIST’s post-quantum standards. [The Next Web reported](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach) that an intruder copied Gemini model code from a Google testing environment over Christmas. Google said access had been blocked and reported no sign of customer or training data access. Whether weights were taken remained unconfirmed.

## The public governance question

[Microsoft called for urgent safety legislation](https://www.theguardian.com/technology/2026/dec/08/microsoft-calls-for-ai-safety-laws-brad-smith), and [Sam Altman proposed](https://thenextweb.com/news/sam-altman-federal-ai-agency-limit-how-smart) a federal agency focused on the most powerful systems. These were policy proposals. [The Next Web also reported](https://thenextweb.com/news/ai-ceos-testify-congress-february-9-musk-altman-zuckerberg) that five technology leaders had agreed to appear at a planned February House hearing. The hearing and any legislation remained ahead.

Google’s [Gemini Titanium announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) adds a distribution question to the debate. The company described a specialized cyber-defense model with controlled access. Restrictions can reduce some risks while making independent assessment more difficult, so access rules and evaluation arrangements deserve scrutiny together.

[OpenAI’s essay on human understanding](https://openai.com/index/preserving-human-understanding/) argues that people should retain the ability to understand consequential decisions as delegation grows. That goal gives the month’s technical and policy work a common test. Can an independent reviewer see what the system was permitted to do, what it actually did and why someone decided to proceed?

## Research references

- [Anthropic examines pretraining loss as a pacing metric](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)
- [Anthropic updates alignment and AI R&D risk assessments](https://www.anthropic.com/news/risk-report-updates)
- [Anthropic reports a 14-day self-improvement pacing pilot](https://www.anthropic.com/news/piloting-a-speed-limit)
- [OpenAI expands safety-case requirements for research](https://openai.com/index/openai-safety-cases-update/)
- [Anthropic studies honeytokens for agent containment](https://www.anthropic.com/research/honeytokens)
- [METR studies concealment and detection of off-task actions](https://metr.org/blog/2026-12-15-monitorability/) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-16-tldr-ai)
- [Microsoft studies safeguards after model weight edits](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/)
- [OpenAI and Anthropic disclose cryptography findings](https://www.anthropic.com/news/joint-statement-cryptography)
- [Google discloses theft of Gemini model code](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach)
- [Microsoft calls for urgent AI safety laws](https://www.theguardian.com/technology/2026/dec/08/microsoft-calls-for-ai-safety-laws-brad-smith) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-09-tldr-ai) · [Additional source](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
- [Altman proposes a federal AI agency](https://thenextweb.com/news/sam-altman-federal-ai-agency-limit-how-smart)
- [AI leaders reportedly agree to a congressional hearing](https://thenextweb.com/news/ai-ceos-testify-congress-february-9-musk-altman-zuckerberg)
- [Google introduces Gemini Titanium for cyber defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) · [TLDR AI coverage](https://ai.tldr.tech/p/2026-12-17-tldr-ai)
- [OpenAI argues for preserving human understanding](https://openai.com/index/preserving-human-understanding/)

Related registry events 9, 12, 14, 20, 24, 29, 30, 32, 33, 40, 44, 47, 48, 49.


