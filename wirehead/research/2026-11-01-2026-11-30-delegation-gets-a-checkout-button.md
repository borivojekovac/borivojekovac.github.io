# Delegation gets a checkout button

Agents found their way into code reviews, meetings, messages and shopping carts in November. Each new surface brings a question about who gets to authorize the next action.

## From prompts to responsibilities

Anthropic's [Claude Ship](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/) extends coding assistance beyond the pull request. Its beta agents can address failing checks and approve routine changes under policies a team sets. The approval step is consequential. A team that lets an agent approve code has to decide which changes qualify, where exceptions go and how to inspect the decision later.

AWS's [Kiro bots](https://venturebeat.com/ai/aws-launches-agentic-ai-kiro-bots-with-memory-and-support-for-recurring-development-jobs) give recurring development jobs a continuing identity. A bot can retain notes, coordinate worker sessions and run on a schedule with its own permissions. AWS also allows different models for the coordinator and its workers. Microsoft's [TokenEconomizer](https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/) approaches repeated work from the cost side. The plugin reads past sessions to propose repository notes, remove unused tools and intervene in failure loops. Its researchers reported lower token costs across 277 bug-fixing tasks with comparable success. That result gives teams a concrete experiment to repeat on their own repositories.

The same move toward continuous work is visible outside engineering. [Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) lets a visible participant draft plans and retrieve connected information during a call. Anthropic also introduced Whiteboards and Sheets. [Adobe's November announcements](https://techcrunch.com/2026/11/10/adobe-adds-more-ai-to-its-products-and-launches-an-mcp/) put more agent features into creative applications and exposed capabilities through Model Context Protocol, opening a route for outside assistants to operate Adobe tools.

## The permission boundary moves

[Netflix's operational knowledge graph](https://www.infoq.com/news/2026/11/netflix-ai-driven-observability/) connects incidents, deployments and infrastructure dependencies to support agent-assisted root-cause investigations. The work makes the context available to an agent a design decision in its own right. [Gemini's computer use on Mac](https://techcrunch.com/2026/11/19/google-gives-gemini-the-ability-to-use-your-mac-for-you/) can navigate native apps and websites with a live preview and controls to pause or approve actions.

Distribution changes the starting point. [Meta brought Muse into Instagram DMs](https://techcrunch.com/2026/11/24/meta-brings-its-muse-ai-assistant-directly-into-instagram-dms/), where users can share a post and ask the agent to follow up. [ChatGPT Wallet](https://techcrunch.com/2026/11/13/chatgpts-new-wallet-lets-ai-agents-shop-and-check-out-for-you/) offered a limited group of US Pro users a checkout flow with purchase review and authentication. The payment token protects card details, while the user still needs to check the transaction.

The other side of the transaction can set its own terms. [United Airlines](https://techcrunch.com/2026/11/12/united-airlines-blocks-ai-agents-from-booking-flights-citing-cybersecurity-risks/) said it would restrict unauthorized personal agents from booking and managing reservations, citing security and regulatory concerns. And [ShellBench coverage](https://techcrunch.com/2026/11/24/even-the-best-ai-agents-struggle-with-everyday-life/) reported that even leading models failed more than a third of its everyday tasks. Across the tested models, 15.7% of attempts missed at least one safety requirement.

The practical test is whether delegation leaves a clear record of intent, permissions, actions and exceptions. A smooth handoff in the interface can conceal a complicated agreement between the user, the agent provider and the service on the other end.

Related registry events: 18, 19, 20, 21, 22, 23, 25, 26, 27, 28, 29

