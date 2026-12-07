---
date: "2026-12-07"
subject: "DOJ asks what your AI did | AI deposition transcripts OK'd | Data center pay"
title: "The Justice Department wants a record of what your AI did, and five other stories for contractors"
preview: "Prosecutors will now ask whether a company can show what its AI did and who signed off. If AI touches your pay apps, keep that record."
---

Six items for Monday. Two of them come down to the same thing: AI is drafting more of the record, and someone has to be able to show who checked it. The lead is a Justice Department memo on AI records. After that: a court ruling on AI deposition transcripts, a cheap transcription model for meeting minutes, what OpenAI's revenue stall means for data center subs, a jump in attacks on homemade AI servers, a free street-level weather forecast, and a humanoid robot joining Air Force inspections.

---

**1. Federal prosecutors will ask whether you can show what your AI did and who approved it.**

A December 3 memo from Attorney General Todd Blanche tells prosecutors to check whether a company's records "permit a reliable account" of the instructions people gave an AI tool, what the tool did, and who had oversight. It adds no new legal duties, and it says plainly that handing a task to AI doesn't shield the company. A footnote points to the False Claims Act, and pay apps and invoices to a federal owner are claims for payment. If AI drafts your pay apps, matches invoices or builds certified payroll on federal work, keep its inputs and outputs, record a dated approval for each submission, and ask your software vendor what it logs and for how long.

Source: [U.S. Department of Justice](https://www.justice.gov/opa/pr/department-justice-super-intelligence-task-force-issues-guidance-corporate-compliance), [ComplexDiscovery](https://complexdiscovery.com/doj-ai-compliance-guidance-reconstruct-ai-actions/). Our take: [keep the record now](https://constructionaibrief.com/posts/2026-12-07-doj-memo-prosecutors-ask-if-companies-can-reconstruct-what-their-ai-did-construction-trade-sub-federal-jobs-pay-apps-certified-payroll-keep-the-record).

---

**2. A state supreme court ruled that deposition transcripts don't need a certified court reporter, in a case against a construction company.**

On December 4 the Texas Supreme Court held in *In re Hughey*, a wrongful-termination suit against Reddico Construction, that a video-recorded deposition can be transcribed by "any reliable means," including a speech-to-text service. The court didn't find the technology accurate. It left accuracy fights to the trial judge. Delay, defect and payment disputes all depend on depositions of PMs and supers, and their testimony is full of RFI numbers, spec sections and dollar amounts that speech-to-text gets wrong. When one of your people is deposed, block time for them to read the full transcript against the video, with the project file open.

Source: [Supreme Court of Texas opinion](https://www.txcourts.gov/media/1463765/250463.pdf). Our take: [read and correct every page](https://constructionaibrief.com/posts/2026-12-07-texas-supreme-court-in-re-hughey-ai-deposition-transcripts-skribe-reddico-construction-gc-ops-witness-read-and-correct-check-jargon).

---

**3. Microsoft's new transcription model takes a 10,000-word project vocabulary for 10 cents an hour.**

MAI-Transcribe-2.5 went into public preview December 3 at $0.10 per hour of audio, and it can be given up to 10,000 terms to expect. On a project, that list is every equipment tag, product name, sub and person, which are the words generic dictation usually gets wrong. It also labels speakers, though Microsoft's own figures show it still gets speakers wrong in some meetings. It's a reasonable engine for drafting OAC minutes. A person who was in the room still checks who committed to what before the minutes go out.

Source: [Microsoft Azure AI Foundry blog](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/mai-transcribe-2-5-1-on-multilingual-accuracy-and-speed-at-0-10-per-hour-of-audi/4578746). Our take: [load the project vocabulary, check who said what](https://constructionaibrief.com/posts/2026-12-06-microsoft-mai-transcribe-2-5-10000-keyword-biasing-10-cents-hour-construction-gc-ops-oac-meeting-minutes-project-vocabulary-check-who-said-what).

---

**4. OpenAI's revenue reportedly stalled near $50 billion, and AI infrastructure stocks fell.**

The Wall Street Journal reported OpenAI's annualized revenue was about $50 billion at the end of November, flat for two months and roughly 20% below its internal target. CoreWeave and other GPU cloud providers dropped sharply on Friday. No data center jobs have been reported cancelled. But on many AI builds the money runs from a few AI labs through a cloud provider and a developer before it reaches the GC and then you. For each data center job, write down the owner and lender, whether there's a payment bond, your next lien or notice deadline, and how many days your last three pay apps took to get paid.

Source: [Blockspace, citing the WSJ](https://blockspace.media/insight/openai-revenue-misses-q4-target/), [FinanceFeeds](https://financefeeds.com/openai-revenue-stalls-50-billion-ai-stocks-falling/). Our take: [check who is paying](https://constructionaibrief.com/posts/2026-12-06-openai-revenue-stalls-50-billion-ai-stocks-fall-neoclouds-construction-trade-sub-data-center-jobs-payment-protections-lien-deadlines).

---

**5. AWS says attempts to exploit AI software rose about 800% this year.**

AWS's decoy network recorded about 6.2 million attempts to exploit known flaws in AI software in the third quarter, up from about 680,000 in the first. A new AI server now gets hit in a median of 107 minutes, and the fastest took 87 seconds. That matters to any sub that has set up its own model server or an MCP connector so an assistant can search the project drive. List every AI tool your office runs, put each one behind a login, and keep it off the open internet.

Source: [Amazon](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence). Our take: [keep homemade AI tools off the internet](https://constructionaibrief.com/posts/2026-12-05-aws-madpot-ai-software-exploit-attempts-up-800-percent-87-seconds-construction-trade-sub-homemade-ai-servers-mcp-off-the-internet).

---

**6. Ai2 released a free model that sharpens the government's short-range weather forecast to blocks about 330 feet across.**

Vernier takes NOAA's 3 km HRRR forecast and produces 100 m maps of temperature, dew point and wind up to 48 hours out. In Ai2's own paper, it cut HRRR's wind-speed error by 59% and its dew-point error by 38% at stations it never trained on. That's useful for planning pours, coatings and roofing, where the product data sheet sets temperature and dew-point limits. It's a research model, not a product. Ai2 says it underestimates strong winds and shouldn't be used for safety-critical calls, so crane and high-work decisions stay with measured wind at height.

Source: [arXiv](https://arxiv.org/abs/2611.39922). Our take: [pour and coating windows, not crane calls](https://constructionaibrief.com/posts/2026-12-07-ai2-vernier-100-meter-weather-forecast-wind-temperature-dew-point-construction-gc-ops-pour-and-coating-windows-not-crane-calls).

---

**Robotics spotlight: the Air Force is adding a humanoid to the drones and robot dogs that inspect its planes.**

Asylon Robotics will add Agility's Digit humanoid to its drone and quadruped inspection work at the Warner Robins Air Logistics Complex under an 18-month SBIR contract, with a planned fleet manager so one operator can assign tasks to all three. The speed targets are goals, not results. The structure is what a GC can copy: each machine covers ground the others can't reach, the robots flag defects, and a human inspector makes the call. Use the same split for robot site walks and QA/QC scans.

Source: [Robotics & Automation News](https://roboticsandautomationnews.com/2026/12/03/asylon-robotics-wins-multi-million-dollar-us-air-force-contract-to-integrate-agilitys-humanoid-robot-into-aircraft-inspections/108014/). Our take: [robots flag, people decide](https://constructionaibrief.com/posts/2026-12-06-air-force-asylon-agility-digit-humanoid-drones-robot-dogs-aircraft-inspection-one-operator-construction-gc-ops-site-robots-flag-humans-decide).

---

That's the week's start. We publish again Wednesday.

*Construction AI Brief covers AI for contractors three times a week. Forward this to whoever signs your pay apps, or [subscribe at constructionaibrief.com](https://constructionaibrief.com/?utm_source=cab&utm_medium=newsletter&utm_campaign=trend_cta).*
