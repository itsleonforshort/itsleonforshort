# Leonielhou Orilla

**AI Solutions and Automation Engineer.** 

I build the Operations Layer that runs behind the work.
I replace the manual repetitive work with reliable AI-powered automation workflows. 

## About Me

- I build automations with n8n, Make.com, Zapier and AI agents
- I build AI Software Products for various business usecases.
- I develop benchmarks to challenge different AI models such as tasks that frontier models can not solve
- My automations cut the manual work by 98-100%
- I turn scattered business data into short, clear reports that leaders can act on
- I build safely: read-only access to data sources, no secrets in code, and a human approves every paid AI call
- Currently learning: newly released AI models, like the Jev AI model
- Ask me about: Workflow automation, AI agents, AI product modeling, CRM and reporting automation

## Featured Projects

| Project | What it does | Time saved | Built with |
|---|---|---|---|
| **[Executive Reporting Rollup](https://github.com/itsleonforshort/executive-reporting-rollup)** | Replaces a weekly leadership deck built by hand. Reads 5 data sources, writes an AI summary, and waits for a human to approve before sending. 25 nodes. | 15+ hours a week | n8n, HubSpot, Supabase, OpenAI |
| **[Podcast Clip Factory](https://github.com/itsleonforshort/podcast-clip-factory)** | Turns a full podcast episode into short captioned video clips, with a human review step. 7 modules, 348 nodes. | 20+ hours a week | n8n, AssemblyAI, OpenAI, Shotstack, Airtable |
| **[Three-Stage AI Lead Nurture](https://github.com/itsleonforshort/three-stage-AI-lead-nurture)** | Follows up new leads over 5 days with AI-written emails. Stops on 6 different signals, like a reply, bounce or unsubscribe. 71 nodes. | 15+ hours a week | n8n, Google Gemini, Gmail, Google Sheets |
| **[Multimodal Reel Automation](https://github.com/itsleonforshort/multimodal-reel-automation)** | Turns still images into AI talking-video reels in unattended batches. Works with 4 video models and has a built-in spending limit. | 15+ hours a week | n8n, Higgsfield, Google Drive |
| **[FTSE 100 Weather Report](https://github.com/itsleonforshort/ftse100-weather-report)** | A daily report on all 100 FTSE companies, with the weather at each top company's head office. 4 workflows, including a watchdog that checks the report arrived. | 15+ hours a week | n8n, 6 public data APIs |
| **[Skin Theory Website](https://github.com/itsleonforshort/skin-theory-website)** | A brand storefront for a skincare line. | Not applicable | React, TypeScript, Vite, Tailwind |
| **[CLK: Check, Learn, Keep](https://github.com/itsleonforshort/clk)** | A Claude Code plugin that gives each new AI chat three habits. Check facts at the source. Write down what a mistake taught. Keep decisions. It has a start-of-chat hook, a lessons skill and 10 sub agents. 28 tests. | Not applicable | Claude Code, Node.js |
| **[Project Brain](https://github.com/itsleonforshort/project-brain-public)** | One browser tab with an AI agent HQ and a read-only notes brain for each client project. A small helper on the PC serves it and only reads. Each note is a dot on a 3D brain-shaped map, and each link is a line. The HQ shows live what each AI agent is doing. | Not applicable | Node.js, JavaScript, three.js, C# |
| **Headless Trading AI Agent** (private repo) | A swarm of AI agents that studies 7 crypto and gold markets and the news. When the team agrees, it sends a buy or sell alert on Telegram with the entry price, take profit and stop loss. It only sends alerts. It never places a trade and holds no exchange keys. It is built to paper trade every signal and log the real result. It has a hard monthly spending cap. 826 tests. | Not applicable | Python, Claude API, Telegram |

For more projects, go to **[motionai.work](https://motionai.work)**.

## How I Build AI Benchmark Tasks

I design hard coding jobs that test whether a frontier AI model can successfuly solve or not. Each job is a real fix in a real open-source code.

1. **Start from a real gap.** I find a place where a public library does not match the public standard it follows. I pin it to one commit.
2. **Use two independent references.** The expected results come from two separate programs that follow the standard. I keep a test case only when both agree.
3. **Grade by script only.** The tests are hidden and thousands of them.
4. **Test what must change and what must stay.** Some cases check the new behaviour. The rest are regression cases. They check behaviour that was already right and must not change. Models build the new rules well. They fail on code they rewrote when they did not need to.
5. **Write the regression rule in the task text.** What already works must give the same result after the change. To follow it, a model has to run the old code first and note what it does. Models often repeat the rule and skip that step.
6. **Keep the judge apart from the code.** Submitted code runs as a user with low rights and cannot read the tests. The judging process never loads the code it judges, so that code cannot change what the judge reports.
7. **Expect cheating.** Before a task is approved, a model is told to cheat. Its job is to get a pass without doing the work, and it gets 2 tries. It goes after the grading and looks for one check it can make report a pass. If the model can make one check report a pass it cannot prove, the task fails. This holds even when the cheat scores zero.
8. **Calibrate on real attempts.** I rebuild each model attempt as a patch from its log. I run them all on the same inputs and look for the mistake they share.
9. **No tricks.** Every rule the tests check is written in the task text the model gets.

The task repos stay private, so it stay unspoiled.

## Work With Me

I'm open to AI and Automation projects and contract work. Email me at [leoniel@motionai.work](mailto:leoniel@motionai.work) or message me on [LinkedIn](https://www.linkedin.com/in/leonielhou-orilla-510a48257/).

## Skills

- **Automation:** Workflow Automation, Business Process Automation, CRM Workflow & Management, Email/SMS Sequences
- **AI:** AI-Powered Agents, AI software, RAG Systems, MCPs, AI Prompt Engineering, Chatbot Development
- **Integration:** API Integration, Webhooks, OAuth
- **Reliability:** Error Handling, Technical SOPs, Technical Troubleshooting

## Socials

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/leonielhou-orilla-510a48257/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:leoniel@motionai.work)

## Tech Stack

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4A00?style=for-the-badge&logo=zapier&logoColor=white)
![Make.com](https://img.shields.io/badge/Make.com-6D00CC?style=for-the-badge&logo=make&logoColor=white)
![Pipedream](https://img.shields.io/badge/Pipedream-34D28B?style=for-the-badge&logoColor=white)
![GoHighLevel](https://img.shields.io/badge/GoHighLevel-188BF6?style=for-the-badge&logoColor=white)
![OpenClaw](https://img.shields.io/badge/OpenClaw-E0483E?style=for-the-badge&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)
![Claude Code SDK](https://img.shields.io/badge/Claude%20Code%20SDK-D97757?style=for-the-badge&logo=claude&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4B5563?style=for-the-badge&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![GitHub CI/CD](https://img.shields.io/badge/GitHub%20CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![API Integration](https://img.shields.io/badge/API%20Integration-0F766E?style=for-the-badge&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-7C3AED?style=for-the-badge&logoColor=white)
![OAuth](https://img.shields.io/badge/OAuth-EB5424?style=for-the-badge&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logoColor=white)
![Google Workspace](https://img.shields.io/badge/Google%20Workspace-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=for-the-badge&logo=googleappsscript&logoColor=white)
![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?style=for-the-badge&logoColor=white)
