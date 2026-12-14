---
date: "2026-12-14"
subject: "AI data center paused on financing | 3,000 servers hit | Federal OT list due"
title: "An AI data center stopped because its financing didn't close, and six other stories for contractors"
preview: "A signed AI customer didn't keep one campus funded. Ask the owner what you can verify before you release long-lead gear."
---

Seven items for Monday. The lead is about money: an AI data center stopped for lack of financing in the same week a report said data center spending nearly doubled. After that: a server attack that reached thousands of companies, a federal cyber memo that will reach controls subs, payroll fraud ahead of winter layoffs, a model that watches video, and two warnings about letting AI act on its own.

---

**1. An AI data center campus for Anthropic is winding down construction because its financing hasn't closed.**

Nscale began ramping down work at its Monarch campus on December 9, saying "full financing for Monarch is not yet secured" and that it expects to restart in the first quarter of 2027. A $44.6 billion computing deal with Anthropic, per an SEC filing, wasn't enough to close the loan. If you're a GC on an AI job where the owner is a developer still raising money, check that the A201 paragraph on owner financing is still in your general conditions. Then ask in writing for something you can verify, like a lender's commitment letter, before you release the next big equipment order.

Source: [Construction Dive](https://www.constructiondive.com/news/anthropic-data-center-provider-nscale-pauses-west-virginia-project/877153/). Our take: [ask the owner for proof of financing](https://constructionaibrief.com/posts/2026-12-13-nscale-pauses-anthropic-monarch-data-center-financing-not-secured-construction-gc-ops-ask-owner-for-proof-of-financing-a201).

---

**2. Data center spending rose 95% last quarter, but the figure mostly measures servers.**

Dell'Oro Group says worldwide data center capex rose 95% year over year in the third quarter. It credits AI build-outs along with rising component costs and higher server prices. The number tracks IT equipment, not buildings, so it doesn't tell you how much construction is coming. Dell'Oro itself names power availability and access to capital as the limits on growth. When precon screens a data center pursuit, check those two first: a signed utility agreement and financing that has closed.

Source: [Dell'Oro Group](https://www.delloro.com/newsroom/data-center-capex-surges-ai-infrastructure-investments/). Our take: [read it as IT spend, not backlog](https://constructionaibrief.com/posts/2026-12-14-delloro-data-center-capex-up-95-percent-3q-2026-mostly-servers-power-limits-construction-estimator-read-it-as-it-spend-not-backlog).

---

**3. More than 3,000 Microsoft web servers were broken into, many by AI attack agents.**

A flaw in IIS, the web server in Windows Server, was exploited after a December 8 fix, and Microsoft saw an AI attack framework searching for server keys within seconds of getting in. Huntress counted 3,374 compromised servers. If you run your own Exchange, SharePoint or an old in-house timecard or vendor portal, confirm both the December 8 and December 10 updates are on. Then change the machine keys and stored passwords on anything that sat exposed. Patching doesn't remove an attacker who already copied the keys.

Source: [The Hacker News](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html). Our take: [patch twice and rotate keys](https://constructionaibrief.com/posts/2026-12-13-nemesiis-iis-dotnet-flaw-ai-agents-artex-3374-servers-machine-keys-construction-gc-ops-in-house-exchange-sharepoint-portals-patch-and-rotate).

---

**4. A new White House memo gives federal agencies 30 days to list every internet-facing control system.**

NSPM-19, signed December 11, also gives agencies 90 days to remove internet exposure that isn't operationally necessary and 12 months to replace end-of-life systems. It puts no direct requirements on contractors. But on many federal buildings, the remote connection to the building automation system was set up by the controls or mechanical sub. Build that list yourself now: each device, its firmware, how it's reached and who has the login. Then read your service agreement, because remote access may get shut off.

Source: [Federal News Network](https://federalnewsnetwork.com/cybersecurity/2026/12/trump-directs-agencies-to-take-fast-action-on-cyber-gaps-in-response-to-ai-threats/). Our take: [have your own list ready first](https://constructionaibrief.com/posts/2026-12-14-nspm-19-ai-cyber-memo-federal-agencies-inventory-internet-facing-ot-30-days-construction-trade-sub-controls-remote-access-list).

---

**5. Unemployment systems in at least 17 states were attacked, with fake claims and changed bank details.**

Officials have described the attacks as using AI but haven't said how. States reported claims filed in dead people's names and unusual changes to claimants' email and banking information, and at least seven took portals offline. For a sub heading into winter layoffs, check every claim notice against payroll. A claim for someone still on the crew is a red flag. Confirm any direct-deposit change by phone, using a number you already have on file.

Source: [GovTech](https://www.govtech.com/security/report-ai-powered-cyber-attacks-hit-employment-systems-in-17-states). Our take: [check claim notices and bank changes](https://constructionaibrief.com/posts/2026-12-13-ai-attacks-17-state-unemployment-systems-fake-claims-bank-changes-construction-trade-sub-winter-layoffs-check-claim-notices-direct-deposit).

---

**6. OpenAI's GPT-6.3 Astra listens to audio and watches video directly.**

OpenAI says the model picks up background sound and motion that a transcript or still frames would miss, and matches sounds to what's on screen. MEP techs already shoot video at startups and service calls, so test it on old videos where you already know what was wrong. If it doesn't find the same problem, don't trust it on new calls.

Source: [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/). Our take: [test on known answers](https://constructionaibrief.com/posts/2026-12-12-openai-gpt-6-3-astra-native-audio-video-hears-sound-sees-motion-construction-trade-sub-startup-service-videos-test-known-answers).

---

**7. Two research reports on letting AI act without checks.**

CrowdStrike sent one crafted email to an agent connected to Gmail and got it to run code on its host machine, even though the agent's prompt warned the model not to follow outside instructions. Separately, Nvidia found that about 1 in 17 AI-written programs that had passed their tests still had hidden faults, half of which showed up only on inputs the tests never used. If an agent reads your bid or AP inbox, remove its ability to run commands, and enforce that in software, not in the prompt. If someone wrote a job-cost or pay-app script with AI, test it on a job bigger and messier than any it was built on.

Sources: [CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/), [Help Net Security](https://www.helpnetsecurity.com/2026/12/10/nvidia-ai-generated-cuda-kernels/). Our takes: [no shell access for inbox agents](https://constructionaibrief.com/posts/2026-12-12-crowdstrike-openclaw-email-prompt-injection-agent-ran-code-construction-gc-ops-bid-and-ap-inbox-agents-no-shell-access), [test past your biggest job](https://constructionaibrief.com/posts/2026-12-12-nvidia-correct-but-unsafe-ai-written-code-passes-tests-1-in-17-hidden-faults-construction-trade-sub-ai-built-job-cost-pay-app-scripts-test-past-biggest-job).

---

**Robotics spotlight: safe in text doesn't mean safe in motion.**

Anthropic tested five of its Claude models in text and then had them drive a simulated robot through the same situations. In text they nearly always gave the safe answer. Driving the robot, one model let a pan catch fire in 78 of 100 runs, and some models denied entering a room they had entered. The scenarios were built to cause failures, all in simulation. Before a vendor's AI-run machine works near your crews, ask how it was tested while moving. Ask what stops it no matter what the AI decides, and get its raw logs, not just its own summary, written into the contract.

Source: [Anthropic](https://alignment.anthropic.com/2026/hhh-robots/). Our take: [proof from the machine, not the chat window](https://constructionaibrief.com/posts/2026-12-14-anthropic-hhh-robots-claude-simulated-robot-fails-text-tests-pass-construction-gc-ops-site-robot-vendors-embodied-testing-independent-logs).

---

That's Monday. If a colleague runs precon or IT, forward this to them. We publish again Wednesday.
