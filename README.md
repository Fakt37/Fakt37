<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-m-dark.svg"><source media="(max-width: 600px)" srcset="assets/header-m-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="Andrey Semerikov, AI Engineer and AI Builder"></picture>

I dig into the problem, design the system, build the first version with AI agents and take it to production.

[Telegram](https://t.me/fakt37) &nbsp;·&nbsp; [Email](mailto:fakt37@gmail.com) &nbsp;·&nbsp; [YouTube](https://www.youtube.com/@psalab_canbus)

<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-m-dark.svg"><source media="(max-width: 600px)" srcset="assets/stats-m-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg"><img src="assets/stats-light.svg" width="100%" alt="500+ tasks closed with agents in 2026, 69 MCP tools, 9 agent roles, 581 API operations"></picture>

### Products

<p>
<a href="https://loreon.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/loreon-dark.svg"><img src="assets/loreon-light.svg" width="276" alt="Loreon: production tracking and video archive for US studios"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/gemboard-dark.svg"><img src="assets/gemboard-light.svg" width="276" alt="Gemboard: B2B SaaS for teamwork"></picture>
<a href="https://psalab.ru"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/psalab-dark.svg"><img src="assets/psalab-light.svg" width="276" alt="PSA LAB: my own product for Citroen and Peugeot cars"></picture></a>
</p>

The code lives in private repositories, so here is how the interesting parts work.

<details>
<summary><b>Loreon: replacing GraphQL with typed procedures</b></summary>
<br>

**Problem.** The first version of the backend carried a GraphQL layer and modules that the new version did not need.

**Solution.** I cut the unused modules first, then moved the API to oRPC, area by area. The API description is generated from the code, and a role matrix checks who may call each procedure.

**Result.** One typed contract instead of schemas, resolvers and code generation. The whole stack starts locally with one command, and the same checks run against it. Every removed module is recorded with the commit to restore it from.

</details>

<details>
<summary><b>Gemboard: an MCP server that survives agent mistakes</b></summary>
<br>

**Problem.** During a deploy, the server restarted in the middle of a request. The document was created, but the agent got an error, tried again and created a second one.

**Solution.** On restart the server now finishes the requests it has already accepted. Every create call also carries a key computed from the tool and its arguments. A random key would not help: a retry is a new call and would get a new key.

**Result.** A repeated call within 90 seconds returns the first answer instead of a duplicate. The trade-off is deliberate: two identical creates in a row become one, so the window is short.

</details>

<details>
<summary><b>PSA LAB: from the car's bus to the screen</b></summary>
<br>

<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/arch-m-dark.svg"><source media="(max-width: 600px)" srcset="assets/arch-m-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/arch-dark.svg"><img src="assets/arch-light.svg" width="100%" alt="Car CAN bus, then PSA LAB board, then Android apps; psalab.ru serves accounts, payments, licenses and signed updates"></picture>

**Problem.** The car knows a lot about itself, but an Android head unit shows almost none of it.

**Solution.** A board listens to the bus and sends compact binary frames to the apps. It never writes to the bus, so it cannot interfere with the car. Tires, dashcam and voice are separate apps that work without each other.

**Result.** A product people can order: hardware, firmware, apps, website, licenses and updates over the air.

</details>

### How I work with agents

1. **Plan before code.** An architect agent reviews the plan and can reject it before anything is written.
2. **Isolated workspaces.** Every task gets its own copy of the repositories, so parallel agents do not collide.
3. **A separate skeptic.** The agent that wrote the code does not approve it. Another one asks what proves the problem is gone.
4. **Reproduce before and after.** A bug is fixed only when it was seen before the change and is gone after it.
5. **Done means checked live.** Green tests are not enough. I added this rule after tasks with green builds failed on the real device.

### What I do

**AI engineering.** AI harnesses for teams, agent skills, MCP servers, RAG and evals.<br>**Zero to one.** From an idea to a product with releases, monitoring and billing.<br>**System design.** Architecture, data models, access control and integrations.

### Stack

<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stack-m-dark.svg"><source media="(max-width: 600px)" srcset="assets/stack-m-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="AI: Claude Code, Codex, MCP, RAG, Evals, Gemini, TwelveLabs. Product: TypeScript, Node.js, React, Next.js, GraphQL, PostgreSQL, Redis. Platform: Docker, GitHub Actions, Temporal, Vitest, Kotlin, Android, ESP32"></picture>

<sub>Russian (native), English (reading and writing for work)</sub>
