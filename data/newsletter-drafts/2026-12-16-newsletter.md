---
date: "2026-12-16"
subject: "Engine diagnostic updater hijacked | 99% hit agent problems | Chip prices up"
title: "Hackers hijacked an engine-diagnostic updater, and five other stories for contractors"
preview: "If your shop services its own diesel fleet, check the diagnostic laptops before Friday. Plus: agent controls, chip prices and robot certificates."
---

Six items for Wednesday. The lead is one to act on this week if you keep your own equipment running: hackers turned an engine maker's diagnostic updater into a password stealer. After that: a survey on how often AI agents go wrong, a faster way for ChatGPT to run a computer, new data on tradespeople using AI on their own phones, chip price increases that reach MEP equipment, and a robot certificate that covers the AI but not the machine.

---

**1. The updater for DEUTZ's engine-diagnostic software was hijacked and used to steal passwords.**

Microsoft says attackers took over the domain that feeds the DEUTZ Update Tool, which keeps SerDia diagnostic software current, and pushed credential-stealing scripts to more than a thousand devices at hundreds of organizations starting December 2. It took browser logins, saved Windows credentials, VPN settings and remote-access tools like TeamViewer and AnyDesk. Microsoft thinks, with lower confidence, that an AI attack framework ran some or all of it; the collection script was revised seven times in under two hours. DEUTZ engines sit in construction machines, so a sitework, paving or utility sub with its own shop should find every laptop with the DEUTZ Update Tool installed, disable the updater, and change every password that laptop held from a clean computer. Removing the malware doesn't undo stolen logins.

Source: [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/). Our take: [check shop laptops and rotate passwords](https://constructionaibrief.com/posts/2026-12-16-deutz-serdia-engine-diagnostic-updater-hijacked-ai-attack-framework-credential-stealer-construction-trade-sub-shop-laptops-check-and-rotate).

---

**2. Almost every company running AI agents had one go wrong last year. Only 6% can reliably catch and undo it.**

EY and Oxford Economics surveyed 1,754 senior leaders at organizations with at least $250 million in revenue. Among those using agents, 99% had at least one issue or near miss that needed a person to step in, and 41% let agents make or approve material business decisions. Only 6% can monitor, detect and recover across most of their agents. The 99% includes errors caught before they did damage, and the survey covers large companies, not a 60-person GC. Still, before an agent gets approval rights on invoices, pay apps or vendor bank changes, write down for each one how you'd see what it did, how you'd know it broke a rule, and how you'd reverse it. Any blank means it stays in draft mode.

Source: [Fortune](https://fortune.com/2026/12/11/ai-agents-ey-survey-near-misses-controls/). Our take: [see it, catch it, undo it](https://constructionaibrief.com/posts/2026-12-15-ey-survey-99-percent-ai-agent-near-misses-6-percent-chain-of-control-construction-gc-ops-ap-pay-app-agents-monitor-detect-undo).

---

**3. OpenAI's Skydive lets ChatGPT click through a Mac in real time.**

Skydive streams a live view of the desktop to OpenAI's model and clicks, types and switches apps while you talk to it. OpenAI says it's more than 10 times faster than ChatGPT's earlier computer use. It's Mac-only for now, with Windows promised "soon," and rolling out to Pro and Business Premium users. The target for a trade sub is the rekeying between your accounting system and each GC's pay-app portal, which has no way in except the screen. Most construction back offices run Windows, so the move this month is to time that work: minutes per pay app, per portal, and how many corrections come back. That number tells you whether the subscription pays when the Windows version ships.

Source: [SiliconANGLE](https://siliconangle.com/2026/12/14/openai-launches-skydive-a-faster-real-time-way-for-chatgpt-to-operate-a-mac/). Our take: [time one keying task now](https://constructionaibrief.com/posts/2026-12-15-openai-skydive-chatgpt-operates-mac-live-video-10x-faster-pro-only-windows-soon-construction-trade-sub-gc-portal-pay-apps-time-one-keying-task).

---

**4. Two new reports say tradespeople already use AI on the job, often on personal accounts.**

Google says hands-on occupations, including electricians and mechanics, make up almost 10% of the work-related AI use it measured, mostly as "a diagnostic aide, technical checker, or planning and reporting assistant." Anthropic's latest Economic Index says the construction workers in its data, which comes only from personal plans, are early adopters. Both are vendor studies of their own products, and neither gives a US construction number. The point for a sub owner: your techs may already be photographing nameplates and asking about fault codes on their own phones. Ask at the next toolbox talk who uses it and for what, then decide which answers (code questions, refrigerant charges, breaker sizing) must be checked before anyone acts on them.

Sources: [Google](https://blog.google/innovation-and-ai/technology/ai/ai-economy-atlas-december-2026/), [Anthropic](https://www.anthropic.com/research/economic-index-december-2026-report). Our take: [ask your techs what they use](https://constructionaibrief.com/posts/2026-12-16-google-atlas-anthropic-economic-index-trades-10-percent-work-ai-use-personal-accounts-construction-trade-sub-ask-techs-what-they-use).

---

**5. AI demand is pushing up prices on the ordinary chips inside drives and controllers.**

STMicroelectronics, NXP, Altera, Power Integrations and Semtech have sent price-increase notices taking effect between December and the first quarter of 2027. TrendForce reports AI demand is absorbing packaging and testing capacity, and says NXP has about 80% of its products on lead times over 16 weeks, up from 25% a year earlier. These are the power, analog and control chips in VFDs, BAS controllers, LED drivers and meters. Nobody has reported equipment-level price changes yet, so don't put a percentage in your bid. Do get a written price-hold date from your distributor, match your bid validity to it, and qualify drives and controls as priced to the supplier's quote at release.

Source: [TrendForce](https://www.trendforce.com/news/2026/11/24/news-analog-ic-price-pressures-extend-into-2027-stmicroelectronics-eyes-jan-hikes-nxp-sees-16-week-plus-lead-times). Our take: [shorten quote validity on electronics-heavy lines](https://constructionaibrief.com/posts/2026-12-15-chip-price-hikes-power-management-analog-nxp-st-altera-ai-demand-construction-trade-sub-drives-controls-quote-validity-escalation).

---

**Robotics spotlight: a certificate for the AI, not the robot.**

UL Solutions certified the AI software that directs one of LG's factory robots under UL 3115, its safety outline for AI-based products. LG calls it the first for AI software meant for industrial robots. The certificate covers the model and LG's process for building and running it, with evidence from a proof of concept at LG's Tennessee factory. It doesn't cover the robot hardware, and UL says the outline is meant to sit alongside the machine's own product standards. When a vendor shows you a safety certificate for a site robot, ask which layer it covers (the machine, the AI that decides, or both), which software version was tested, and what stops the machine if the AI is wrong.

Source: [LG](https://www.lg.com/global/newsroom/news/corporate/lg-electronics-earns-world-s-first-ul-3115-certification-for-rob/). Our take: [ask what the certificate actually covers](https://constructionaibrief.com/posts/2026-12-16-lg-ul-3115-robot-ai-software-certification-vla-tennessee-factory-construction-gc-ops-site-robot-vendors-software-vs-machine-certified).

---

That's Wednesday. If someone at your company runs the equipment shop or signs off on AP, forward this to them. We publish again Friday.
