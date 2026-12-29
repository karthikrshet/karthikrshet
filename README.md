<div align="center">

<img src="https://raw.githubusercontent.com/karthikrshet/karthikrshet/main/assets/header.svg?v=5" width="720" alt="Karthik Rajesh Shet" />

<br /><br />

<a href="https://karthikshet.com"><img src="https://img.shields.io/badge/karthikshet.com-000000?style=for-the-badge&logo=vercel&logoColor=white" height="28" alt="Portfolio" /></a>
<a href="mailto:kartikrshet@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" height="28" alt="Email" /></a>
<a href="https://www.linkedin.com/in/karthik-rajesh-shet"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" height="28" alt="LinkedIn" /></a>
<a href="https://leetcode.com/u/karthikrshet/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" height="28" alt="LeetCode" /></a>

</div>

I build AI agents and payment systems, and I care most about what happens when something fails: a timeout, a request that arrives twice, a model that makes things up. Based in Bengaluru, founder of [CodeMyFYP](https://codemyfyp.com).

## Start here

| Project | What it does | Look at this |
| :--- | :--- | :--- |
| **[SandPay](https://github.com/karthikrshet/SandPay)**<br><sub>TypeScript</sub> | 15 payment gateways on your own computer: Razorpay, PhonePe, Cashfree, Stripe and more, with failures and signed webhooks | 1,000+ tests. The same five stories end the same way on all 15 gateways |
| **[InvarPay](https://github.com/karthikrshet/InvarPay)**<br><sub>Python</sub> | Payment code that finds out what happened before it charges again. An AI may investigate, and can never move money | A storm of random failures over 800 orders: nobody is charged twice |
| **[TrailCut](https://github.com/karthikrshet/trailcut)**<br><sub>Python, React</sub> | Plans the cheapest way from regular to direct mutual funds, lot by lot, with Indian tax rules | 1,300+ tests. The AI may only quote numbers that the calculator produced |
| **[CodeRAG](https://github.com/karthikrshet/coderag)**<br><sub>Python</sub> | Answers questions about a codebase and shows what a change can break | Every citation is checked without AI. What does not hold is crossed out |
| **[Agent Reliability Lab](https://github.com/karthikrshet/agent-reliability)**<br><sub>Python</sub> | Gives your agent broken tools and hostile messages, then compares the world before and after | 25 scenarios, each proven to tell a careful agent from a careless one |
| **[Career-Agents](https://github.com/karthikrshet/Career-Agents)**<br><sub>JavaScript, TypeScript</sub> | Resume checks, live job search and interview practice, as a website, a command line and an MCP server | My most used project, on [npm](https://www.npmjs.com/package/career-agents) |

**Smaller, and worth a look:** [Ekam](https://github.com/karthikrshet/ekam) lets an agent retry without charging twice · [RunbookAI](https://github.com/karthikrshet/runbook-ai) judges a shell command before an agent may run it · [mcp-kavach](https://github.com/karthikrshet/mcp-kavach) scans MCP servers for poisoned tools · [passkey-payments](https://github.com/karthikrshet/passkey-payments) binds a passkey to the exact amount and payee · [Kaegis](https://github.com/karthikrshet/kaegis-ai) hides personal data from an LLM

## How I build agents that touch money

```text
user ──▶ ┌─────────┐  proposes  ┌──────────────┐  allowed   ┌─────────┐
         │   LLM   │ ─────────▶ │ rules (code) │ ─────────▶ │  tools  │
         └─────────┘            └──────┬───────┘            └────┬────┘
                                       │ not sure                │
                                       ▼                         ▼
                                ┌──────────────┐          ┌─────────────┐
                                │   a person   │          │  audit log  │
                                └──────────────┘          └─────────────┘
```

The model proposes, code decides. An unknown result is not a failure, so nothing is charged again until somebody has looked.

## Work

| | | |
| :--- | :--- | :--- |
| 2025 – now | **CodeMyFYP** | Founder and AI Engineering Lead. A tool-calling Claude agent answers 2,000+ conversations a month |
| 2026 – now | **CodeMyFYP Academy** | Internships for 40+ students, on a platform with five roles and PhonePe payments |
| 2026 – now | **Stealth AI startup** | Founder and CTO |
| 2021 – 2024 | **moneycase** | Founder. A platform for paid links with 10,000+ users |

**Shown at** Razorpay Builders Day 2026 (EnrolPilot, agents that recover failed payments). CodeMyFYP is in Anthropic's Claude Startup Program.

**Learned at** Surana College, Bengaluru (MCA, 2025) and Karnataka University (BCA, 2023). Certificates from the NVIDIA Deep Learning Institute (Generative AI and LLMs), Meta (Full Stack) and Oracle Academy (PostgreSQL). 350+ problems on [LeetCode](https://github.com/karthikrshet/Karthik-LeetCode-Solutions).

**Tools** Python · TypeScript · FastAPI · Fastify · Next.js · PostgreSQL · Redis · Docker · GitHub Actions · MCP · Claude, OpenAI and Gemini

<div align="center">

<br />

<a href="https://github.com/karthikrshet/gitkolam">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/karthikrshet/karthikrshet/output/kolam-dark.svg" />
<img src="https://raw.githubusercontent.com/karthikrshet/karthikrshet/output/kolam.svg" width="720" alt="My year on GitHub drawn as a kolam, one unbroken line around every day" />
</picture>
</a>
<br />
<sub>My year as one unbroken line, drawn by <a href="https://github.com/karthikrshet/gitkolam">gitkolam</a></sub>

<br /><br />

**Hiring an AI engineer, or need an agent that can be trusted with money?** [Write to me](mailto:kartikrshet@gmail.com)

</div>
