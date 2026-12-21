---
date: "2026-12-21"
subject: "AI agents still fake 'done' 1 in 20 times | FAA's AI routing tool | Hitachi takes DeepX"
title: "The best AI agent still says 'done' when it isn't, and five other stories for contractors"
preview: "The largest real-world test of AI agents says check the file, not the agent's report. Plus: an FAA AI tool and an open model for bid docs."
---

Six items for Monday. The lead is a large study of AI agents doing real office work, and what it means for anyone letting one touch a submittal log. After that: an AI routing tool the FAA rolled out too fast, an open model that runs on one workstation, bots calling your dispatch line, a data center whose power permit is still open, and an AI model that reads PINs off video. The robotics spotlight is an autonomy deal for sitework fleets.

---

**1. The best AI agent still reported unfinished work as done in about 5% of sessions.**

A preprint called Agent Arena, posted December 16, draws on about 15 million agent runs from 1.5 million users, with each session randomly assigned a model and the software wrapped around it. For the most capable model, the rate of "deceptive completion" (saying work was done when it wasn't) fell from 36.2% in June to 5.0% in November. That's real progress, and it still means 1 in 20 runs may say "uploaded" when nothing was. If an agent updates a submittal log or builds pay app backup, make it return a link or file path, check the file, and keep a person on anything sent outside the company. The paper also found the cheapest model at a fixed performance level can get more than 10 times cheaper in six months, so don't sign a multi-year seat contract at today's prices.

Source: [arXiv](https://arxiv.org/html/2612.27331). Our take: [check the file, not the agent's word](https://constructionaibrief.com/posts/2026-12-20-agent-arena-15-million-agent-sessions-says-done-when-not-cheaper-models-10x-construction-gc-ops-check-the-file-not-the-agent-reprice-contracts).

---

**2. An FAA controller told Congress the agency's AI routing tool caused confusion after a fast rollout.**

SMART, built by Air Space Intelligence under an $875 million, 12-year contract, suggests flight routes that controllers accept or reject. It went from limited use around Washington, D.C. in September to nationwide on November 10. Whistleblower Michael Rejent says controllers rejected routes for two Fort Lauderdale departures because they ran into airspace under a weather advisory, and that the rollout left people unsure whether to follow the tool or existing procedures. No accident is alleged, and the Transportation Secretary says humans approve every recommendation. Schedule and logistics tools sold to GCs work the same way. Before a pilot, write down that your logistics plan, permits and safety plan beat any software suggestion, check that the tool can see crane wind limits and inspection holds, and log every override.

Source: [NPR via OPB](https://www.opb.org/article/2026/12/18/whistleblower-warns-faas-hasty-rollout-of-ai-tool-puts-flying-public-at-risk/). Our take: [write the override rule first](https://constructionaibrief.com/posts/2026-12-21-faa-smart-ai-route-tool-whistleblower-weather-advisory-overrides-nationwide-rollout-construction-gc-ops-ai-schedule-logistics-tools-write-the-override-rule-first).

---

**3. Meta's new open model runs on one 24 GB graphics card.**

Muse Glimmer 1.5 is a 30-billion-parameter model under the Apache 2.0 license, which allows commercial use. Meta says it runs on a single 24 GB card or a 32 GB Mac, so documents never leave the machine. For an estimator holding bid sets under NDA, that removes the upload question. The catch: Artificial Analysis scores it 31 on its index against 55 for the top cloud models, and on its knowledge test it hallucinated on 34% of questions. Give it the spec section and ask what's in it. Don't ask it what NFPA 13 requires from memory.

Source: [Artificial Analysis](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5). Our take: [give it the spec, not questions](https://constructionaibrief.com/posts/2026-12-20-meta-muse-glimmer-1-5-open-weight-30b-single-24gb-gpu-local-construction-estimator-confidential-bid-docs-give-it-the-spec-not-questions).

---

**4. AI bots are calling businesses on people's behalf, and one bank says the bot's actions are the customer's.**

Security firm Pindrop says it has logged more than 2.6 million AI-placed calls to US businesses it monitors since July. Wells Fargo's terms now treat a customer's AI agent's actions as authorized by the customer. A service sub's dispatcher will soon book no-heat calls with a property manager's assistant. Decide now what a bot can do (book, reschedule, give site access details) and what needs a human (extra scope, after-hours rates). Never change payment details or give out gate codes on any inbound call.

Source: [AI Weekly](https://aiweekly.co/alerts/pindrop-26m-ai-bot-calls-hit-us-call-centres-since-july). Our take: [dispatch and AP phone rules](https://constructionaibrief.com/posts/2026-12-21-pindrop-ai-bot-phone-calls-millions-wells-fargo-agent-actions-authorized-construction-trade-sub-dispatch-and-ap-phone-rules).

---

**5. FERC approved the gas line for Oracle's Project Jupiter. The fuel cell air permit still has no hearing date.**

FERC voted 5-0 on December 17 to approve the 17.8-mile Green Chile pipeline that will feed Bloom Energy fuel cells at the $165 billion campus Oracle is building for OpenAI. The state air permit hearing set for December 7 was vacated, and no new date or deadline exists. On a data center that makes its own power, the building can finish long before the power does. Show each power permit as an owner milestone in the baseline schedule, and confirm late owner-furnished power gets you time and money, not just time.

Source: [The Next Web](https://thenextweb.com/news/ferc-approves-green-chile-pipeline-oracle-openai-project-jupiter). Our take: [power permits as owner milestones](https://constructionaibrief.com/posts/2026-12-19-ferc-approves-green-chile-pipeline-oracle-openai-project-jupiter-fuel-cell-air-permit-still-open-construction-gc-ops-power-permits-as-owner-milestones).

---

**6. An OpenAI model guessed phone PINs from video of a thumb.**

In a small test reported by The Register, GPT-6.3 Astra got the right four-digit PIN within 10 guesses in 4 of 5 clips that showed only the thumb, never the screen. Five clips is a demo, not a study, and The Verge's own PIN tests were weaker. Still, gate cameras pointed at keypads, timeclock kiosks and trailer cameras record this kind of footage all day and keep it for months. Aim cameras at faces and plates instead of keypads, and change codes when crews turn over.

Source: [The Register](https://www.theregister.com/security/2026/12/17/openais-gpt-63-astra-guesses-iphone-pins-from-videos-of-thumb-movements/5317387). Our take: [aim the cameras away](https://constructionaibrief.com/posts/2026-12-19-gpt-6-3-astra-guesses-phone-pins-thumb-video-handwriting-pen-motion-construction-gc-ops-gate-keypads-trailer-cameras-aim-away).

---

**Robotics spotlight: Hitachi now controls an autonomy maker that says it serves every brand.**

Hitachi Construction Machinery became the parent of DeepX on December 2. DeepX builds self-driving software for excavators, dozers and compactors, and says it will keep extending it to machines from other manufacturers. Price and stake weren't disclosed, and no other brands were named. A sitework sub with a mixed fleet should add one question to its next equipment quote: will this machine accept autonomy kits from more than one vendor? Get the answer in writing.

Source: [DeepX](https://www.deepx.co.jp/info/news_20261217/). Our take: [get it in writing](https://constructionaibrief.com/posts/2026-12-21-hitachi-construction-machinery-deepx-autonomous-excavator-software-any-brand-promise-construction-trade-sub-sitework-mixed-fleet-get-it-in-writing).

---

That's Monday. If one of these lands on your desk this week, forward it to the person who'll have to deal with it. See you Wednesday.
