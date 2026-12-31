# Agents need permission to act

Period · October 1–31, 2026  
Theme · Agent products, identity and interoperability

October’s agent launches moved the contest from answering questions toward completing work across applications. The new products depend on access to business data, accounts and merchants. That dependence is making identity and permission systems as important to the experience as the model itself.

## A workspace for delegated tasks

Google announced a unified business agent in Gemini on October 8, framing it as a way to carry out multistep work. Anthropic introduced Claude Duet on October 22 for professionals and small businesses, with background work in a virtual machine and outputs such as briefings and dashboards. The two launches target overlapping workflows, with their usefulness ultimately determined by the applications they can reach. [12](https://techcrunch.com/2026/10/08/google-brings-agentic-ai-to-gemini-starting-with-businesses/) [11](https://techcrunch.com/2026/10/22/claude-duet-app-is-anthropics-bet-on-agents/)

Uber and OpenAI offered a concrete adoption example. They announced that ChatGPT Work would expand from a 1,000-person pilot to roughly 30,000 employees worldwide. Uber described early uses in operations, finance and product work. Google’s subsequent Connected Apps Platform made it easier for businesses to integrate services with Gemini and Search. The announcements establish distribution plans. They leave the size of any sustained productivity gain open. [13](https://techcrunch.com/2026/10/22/uber-puts-all-30000-employees-on-chatgpt-work/) [14](https://techcrunch.com/2026/10/28/as-ai-agents-reshape-the-web-google-opens-gemini-and-search-to-more-apps/)

## The plumbing is becoming portable

GitHub’s Universe announcements and Octoverse report put agent-assisted development at the center of its platform story. Microsoft Research’s Agent Lightning v1.0 addressed a related engineering problem by letting teams train agents through the same harnesses they use in deployment. Microsoft reported a SWE-bench Verified improvement from 41.8% to 56.4% for one Qwen coding setup. That result describes a particular training experiment. [15](https://blog.github.com/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/) [17](https://www.microsoft.com/en-us/research/blog/agent-lightning-v1-0-a-3500-line-lightweight-agentic-rl-framework-for-training-agents-with-real-harnesses/)

Anthropic donated Agent Skills to the Agentic AI Foundation on October 22. The format packages instructions and supporting files around SKILL.md, and Anthropic said more than 70 platforms had integrated it. InfoQ’s coverage of AGNTCon and MCPCon placed the donation alongside other foundation projects and growing attention to security and identity. Portable instructions make reuse easier, while the receiving system still needs to decide what a skill may access. [16](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)

## A purchase needs an accountable actor

1Password announced a flow that asks a person to approve an agent’s sign-in and fills the credentials on its behalf. American Express proposed a framework to capture and authenticate purchase intent throughout a transaction. Both approaches make a human decision part of the action’s authorization. [18](https://techcrunch.com/2026/10/22/1password-launches-a-way-for-ai-agents-to-log-in-on-your-behalf-without-seeing-your-password/) [19](https://techcrunch.com/2026/10/13/amex-introduces-a-framework-to-prevent-ai-agents-from-making-unauthorized-purchases/)

Walmart’s Agent Gateway shows why merchants also want a role in this process. The retailer introduced its own route for agent transactions while Amazon had reportedly blocked some shopping agents. An assistant cannot assume that a user’s request automatically grants access to a merchant’s systems. [20](https://techcrunch.com/2026/10/21/while-amazon-blocks-ai-agents-walmart-rolls-out-the-welcome-mat/)

For teams building agents, the useful unit of design is an authorized action. Record who requested it, which account and permissions it used, what was approved, and how the action can be reviewed or reversed. Those boundaries determine how far useful delegation can safely extend.

## Sources

- [Anthropic introduces Claude Duet](https://techcrunch.com/2026/10/22/claude-duet-app-is-anthropics-bet-on-agents/) · 2026-10-22
- [Google brings a unified agent to business Gemini](https://techcrunch.com/2026/10/08/google-brings-agentic-ai-to-gemini-starting-with-businesses/) · 2026-10-08
- [Uber expands ChatGPT Work to its global workforce](https://techcrunch.com/2026/10/22/uber-puts-all-30000-employees-on-chatgpt-work/) · 2026-10-22
- [Google opens its connected-app platform more widely](https://techcrunch.com/2026/10/28/as-ai-agents-reshape-the-web-google-opens-gemini-and-search-to-more-apps/) · 2026-10-28
- [GitHub outlines its Universe 2026 stack updates](https://blog.github.com/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/) · 2026-10-28
  - [GitHub Blog](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) · 2026-10-28
- [Anthropic donates Agent Skills to the AAIF](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 2026-10-22
  - [InfoQ](https://www.infoq.com/news/2026/10/agntcon-mcpcon-2026/) · 2026-10-26
- [Microsoft releases Agent Lightning v1.0](https://www.microsoft.com/en-us/research/blog/agent-lightning-v1-0-a-3500-line-lightweight-agentic-rl-framework-for-training-agents-with-real-harnesses/) · 2026-10-07
- [1Password launches agent-mediated sign-ins](https://techcrunch.com/2026/10/22/1password-launches-a-way-for-ai-agents-to-log-in-on-your-behalf-without-seeing-your-password/) · 2026-10-22
- [American Express proposes an intent framework for agent purchases](https://techcrunch.com/2026/10/13/amex-introduces-a-framework-to-prevent-ai-agents-from-making-unauthorized-purchases/) · 2026-10-13
- [Walmart launches an agent gateway](https://techcrunch.com/2026/10/21/while-amazon-blocks-ai-agents-walmart-rolls-out-the-welcome-mat/) · 2026-10-21

Related registry events: 11, 12, 13, 14, 15, 16, 17, 18, 19, 20
