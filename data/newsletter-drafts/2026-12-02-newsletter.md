---
date: "2026-12-02"
subject: "Only 47% of contractors have an AI policy | Gemini swap | 150-day permit clock"
title: "Fewer than half of contractors have a written AI policy, and five other stories for contractors"
preview: "A new survey says 62% of construction firms caught staff using AI with project data without permission. Most still have no written rules."
---

Six items for midweek. The lead is a survey of construction firms that shows how far AI use has run ahead of the rules for it. The rest: a model swap that may have changed your precon tools overnight, a permitting bill that puts a date on litigation risk, an FBI campaign open to small firms, a cheaper US-built model, and free photo search.

---

**1. Every construction firm in a new survey is using or exploring AI. Only 47% have a written policy for it.**

Law firm Jones Walker surveyed 125 U.S. construction executives and managers across GCs, design-builders, subs and suppliers. 62% said an employee used AI with project, owner or company information without authorization in the past year. 18% reported an AI output error that affected a bid, schedule or decision. Only 7% routinely put AI terms in project or vendor contracts, while 83% at least occasionally see owners ask about AI disclosure or governance. If you don't have a policy, one page is enough to start: which tools are approved, what data never goes into them, and who checks AI output before it reaches a bid or schedule.

Source: [Contractor](https://www.contractormag.com/technology/news/55422239/construction-ai-adoption-outpaces-governance-and-cybersecurity-controls).

---

**2. Google now answers Gemini 2.5 Pro requests with a Flash model, and your precon tools won't tell you.**

Since December 1, API calls to `gemini-2.5-pro` route to Gemini 3.8 Flash and bill at Flash rates, per Google's changelog. Google also lists breaking changes, including removed sampling settings and stricter function-calling checks. If someone on your team built a spec extractor or quote leveler on 2.5 Pro, it will likely keep returning clean-looking tables. Whether every line item and exclusion is still there is a different question. Rerun one past bid where you know the right answer before the tool touches a live one.

Source: [Google Gemini API changelog](https://aistudio.google.com/docs/changelog). Our take: [rerun one old bid today](https://constructionaibrief.com/posts/2026-12-01-google-gemini-2-5-pro-silently-rerouted-3-8-flash-december-1-construction-estimator-homemade-spec-quote-tools-rerun-known-bid).

---

**3. Congress passed a permitting bill that generally gives opponents 150 days to sue over a federal approval.**

The House passed the Bipartisan American Affordability and Jobs Act 249-176 on December 1. The Senate had already cleared it, and it goes to the President. The bill also sets how data centers pay for the grid costs they add, which ties it straight to the AI power buildout. On an energy, transmission or data center job with a federal permit, get the federal decision date from the owner, add 150 days, and put that date on the schedule. Long-lead releases before it carry litigation risk. State and local approvals aren't covered.

Source: [AP via Anchorage Daily News](https://www.adn.com/nation-world/2026/12/01/house-passes-bill-to-speed-up-permitting-reviews-for-energy-and-infrastructure-projects/). Our take: [put the date on the schedule](https://constructionaibrief.com/posts/2026-12-02-house-passes-baaja-permitting-bill-150-day-lawsuit-window-data-centers-pay-transmission-construction-gc-ops-federal-permit-clock-schedule).

---

**4. The FBI started a 90-day campaign to help businesses of any size prepare for AI-speed hacking.**

Countershift runs from November 30 through March 1 across all 55 FBI field offices, with CISA and the NSA. It explicitly includes small local businesses. It isn't a grant or a free audit, but it's a reason to answer three questions in writing before the year ends: who can lock a hacked account at 6 p.m. on a Friday, how your office confirms a new vendor or a password-reset caller is real, and how a job runs if email and the project platform are down for three days.

Source: [Axios via Yahoo News](https://www.yahoo.com/news/us/articles/exclusive-fbi-program-targets-ai-223240373.html). Our take: [settle who pulls the plug](https://constructionaibrief.com/posts/2026-12-01-fbi-countershift-90-day-ai-cyberattack-campaign-55-field-offices-construction-gc-ops-vendor-access-who-pulls-the-plug-jobsite-offline).

---

**5. Amazon released Ergo, a free US-built model for coding and agent work, at $1 per million input tokens.**

Output is $3 per million on Amazon's Bedrock, and the weights can be downloaded and used commercially. AWS's Peter DeSantis told CNBC that customers were asking whether they'd still have access to non-US open models in a few months, which matters if you do federal work. For a sub whose office runs a quote leveler or invoice matcher through an AI service, it's worth a test. Judge it on cost and errors per finished job on your own past work, not price per token. Reasoning models can burn a lot of tokens thinking.

Source: [CNBC](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html). Our take: [price it per job](https://constructionaibrief.com/posts/2026-12-02-amazon-ergo-us-open-weights-coding-model-1-dollar-bedrock-construction-trade-sub-office-homemade-tools-federal-jobs-price-per-task).

---

**6. Mistral released a free model that finds photos and video clips from a typed description.**

Mistral Multimodal Embed is about 1.24 billion parameters under an Apache 2.0 license, so you can run it on your own hardware. Typing "standing water in the excavation" or "wall open before drywall" to search a closed job's photo archive is the use case for claims and backcharges. It's a building block, not an app: someone has to index the photos and build the search. It isn't built for drawings or documents.

Source: [Mistral](https://mistral.ai/news/mistral-multimodal-embed/). Our take: [test it on one job's photos](https://constructionaibrief.com/posts/2026-12-01-mistral-clipstral-free-model-search-photos-video-by-description-construction-gc-ops-jobsite-photo-archive-not-drawings).

---

**Robotics spotlight: Caterpillar is building autonomous tasks on a free Nvidia model.**

Nvidia said December 1 that Caterpillar is using its open Alpamayo 2 Edge model "to develop autonomous tasks across its construction equipment fleet." There's no product, date or price yet. The same day, Nvidia said TÜV Rheinland certified its IGX Thor robot chip to the IEC 61508 functional-safety standard. As The Neuron put it, "a certificate for the chip does not certify a whole robot or its worksite." When autonomy gets pitched to your sitework crew, ask for the safety certificate covering the whole machine, not the chip.

Source: [Nvidia](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries). Also: [The Neuron](https://www.theneuron.ai/robotics-insider/nvidia-gr00t-2-alpamayo-2-edge-robotics-gtc-dc/). Our take: [the chip isn't the machine](https://constructionaibrief.com/posts/2026-12-02-nvidia-alpamayo-2-edge-caterpillar-autonomous-construction-equipment-igx-thor-iec-61508-chip-not-machine-construction-trade-sub-sitework-dealer-questions).

---

That's Wednesday. We publish again Friday.

*Construction AI Brief covers AI for contractors three times a week. Forward this to whoever would write your AI policy, or [subscribe at constructionaibrief.com](https://constructionaibrief.com/?utm_source=cab&utm_medium=newsletter&utm_campaign=trend_cta).*
