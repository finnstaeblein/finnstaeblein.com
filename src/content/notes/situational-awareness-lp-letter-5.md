---
title: Situational Awareness LP Letter 5
category: article
creator: Leopold
date: 2026-12-02
draft: false
---




Point I want to come back to:

State

* AI capex is now on the scale of the US defense budget 
* In Sep 15% of total compute was dedicated to internal servings of Claude
* RSI is accelerating algorithmic progress from 2x to 3-12x, while frontier lab compute still grows around 3x
* Anthropic has 10x'd revenue in 2025 and 2026 respectively
* Since 2023, revenue and model capability have moved together. Investors now expect ANT and OAI I to reach only $200-300B in combined revenue by the end of 2027. This implies just 0.3-0.6 of a normal year's progress (i.e. by expecting slower revenue growth, they're betting on slower capability growth). If you believe models will keep improving at their normal pace or faster (SALP expects about three years' worth in 2027), and that revenue will keep following, the conclusion is that ANT is undervalued.

Concern

* Anthropic originally committed to halting AI scaling if its models were able to compress two years of historical AI research progress (from 2018–2024) into a single year, but it got rid of this rule in early 2026.

Predictions

* * Any given capability gets commoditized, but labs keep adding new ones that expand the market, so most of the value stays at the leading edge. Hence, labs keep their pricing power over open models. 
* The model itself is the application layer: the core AI product will be a drop-in remote worker, which leaves little value for wrappers to capture.
* Anthropic will reach a revenue run rate of about $1T by the end of 2027 (range: $360B-3.7T), while the market expects $120-200B.

  * That $1T is more likely to come from about 50K power users spending $20M a year each than from 3% of all white-collar work.
* Claude would automate 95% of R&D work by November 2027.
* Spot compute prices will rise, potentially from about $2 to as much as $1,000 per kWh, while the market expects them to fall. That would expand margins for labs that have already secured compute.
* Nvidia will loos its moat: its engineering talent, chip IP and CUDA all erode. 
* Demand for memory will keep growing because RL and long-running agents are limited by memory rather than compute, which benefits companies like SK Hynix.
* Data center companies are undervalued, because the market assigns nothing to the power sites and chips they've secured but not yet contracted out.
* AI will make "digital assets" such as brands, IP and human capital worthless, with IT outsourcing, software, the application layer and cybersecurity disrupted first.

  * About 400 S&P 500 companies end up worth little, and more than $500T of wealth is destroyed



Notes:

**I) The Gap: The Markets vs the Labs**

**Ia. The foothills of RSI**

* AI progress is now running at 1.5 - 2x its old pace and we'll see three years of progress in 2027 (on a 2023-26 scale), confidence interval: 1.8 - 6 years

Prev predictions:

* End of scaling: since 2023 top researchers argued that we would run into a *data wall* (we had alr trained on the entire internet, thus AI was nearing the end of scaling laws); this ended up not being the case bc (1) many apparent "plateaus" in pre-training stem from experimental design errors or training bugs; and (2) labs shifted scaling to post-training (RL, distillation) and inference time compute (letting models think or search longer before answering); (3) filtering for higher quality data and generation of synthetic data.

  * RL enables models to effectively use test-time compute overhang (without it, the models just went in loops / hallucinated)

Trends

* AI capex is now on the scale of the US defense budget (approx. $1T), and Taiwan’s GDP is growing >10%/year from scaling chip production
* Internal use of models (in labs): avg researcher uses > $1M in tokens / month now; 2x every month (2^9 = 512, over the past 9 months more than 250x)
* In Sep 15% of total compute was dedicated to internal servings of Claude
* Code shipped by lab researchers: flat for years, to 8x in the early summer to >45x now
* 6 agent hours / employee hour, 19 agent hours / research hour
* Algorithmic vs compute scaling progress: RSI is accelerating algorithmic progress today, while frontier lab compute still grows around 3x (limited by chip design, and building of power plants and data centers); physical RSI removes that limit

New predictions:

* Claude will have fully automated half of R&D work by June 2027, and 95% of it by November 2027.
* In a year, we should expect models to be as good at ML research as they are at math today.
* 2028+ models will start contributing to physical RSI: an acceleration in compute scaling (first signs: OAI designing its first chip in record time, semiconductor manufacturing, datacenter design)

Concerning

* Anthropic originally committed to halting AI scaling if its models were able to compress two years of historical AI research progress (from 2018–2024) into a single year, but it got rid of this rule in early 2026.
* The gap btw internally used models and those released to the public -> no public awareness what the fuck is going on

Questions

* Previously internal lab usage was a good indicator of where use at AI-pilled companies was headed; but will employers at normal companies really spend several 100K / year on token credits?

  * Their output would have to justify their cost. Currently they're being paid < 200K / year (largely)
  * Open models could do most of the work that's not highly complex (accounting and research have quite different intelligence requirements)

**Ib) Towards virtual department**

* Knowledge work: chatbots -> agents (2026) -> HPMA ('highly persistent multi-agent systems', 2027); i.e. humans will now manage a department (through a CoS): high level direction, trickiest judgements (currently we don't have the right form factors)
* Math -> Code -> Broader Knowledge work (~1 year gap btw each)

**Ic) Trillion $ of revenue**

* The market expects Anthropic to have ~120-200B of revenue run rate by end of 2027
* Previously revenue run rate and model capabilities seem to grow in unison
* SALP predicts revenue run rate at 1T (360B - 3.7T, depending on 'years' of progress in 2027)
* To get 1T in rev, they believe it's more likely for few (50K) power users to use Claude like Anthropic currently does internally (~20M / year / researcher) than 3% of all white collar work globally

  * Fortune 500 spend < 1% of Opex on AI, whereas Anthropic spends more on tokens than on wages (~54%, plus internal usage is 1/3 of all global Claude usage); I can't think of many workflows that would justify a 20M / year expenditure other than researchers at Anthropic

    * Where is revenue or value created per employee above about $2M: pharma, hedge funds, Nvidia hardware architecture, Apple Silicon, SpaceX, Anduril

**Id) Pacing**

* SALP believes that serious regulation would likely be good for the AI trade, since the biggest, most outsized risk is a catastrophic accident that will consequently lead to a ban on all further AI progress, resulting from the labs proceeding unchecked. This would be dramatically worse than progressing at a moderated pace of progress with more attention to safety.
* Re datacenter moratorium: capitalism finds a way
* While SALP believes that the cost of capital will rise, it doesn't believe that this will be a major hindrance to the AI infra buildout since the ROI is so high.

**Ie) The market is bearish on AI**

* "Tech momentum has seen a much larger drawdown than it did in the dot-com bust." I found this sentence confusing since tech stocks went down by almost 80% in 2 years during the dot-com bust.
* Morgan Stanley's TMT momentum basket:

  * **Long:** the tech, media and telecom stocks with the strongest recent returns
  * **Short:** the ones with the weakest recent returns
  * The basket is rebalanced regularly, meaning that since the drawdown of the dot-com bust lasted 2 years, during parts of this period, the index ended up profiting from the crash for long stretches.
* Memory stocks like SK Hynix, Samsung, and Kioxia are trading at roughly 1x EOY27 price-to-book (~1.2, whereas historical lows have been at 0.8 and historical highs have been at 2 to 4x)
* Data center companies are trading at the value of already signed contracts. I.e., the market is paying nothing for power sites and chips that companies have secured but not contracted out yet. Plus, chips are assumed to be worthless after 6 years.
* Software stocks are now again at higher multiples than most AI companies.
* TSMC produces over 90% of AI compute chips, and over 90% of those chips are produced in Taiwan.

**Part II: Investing in the Singularity**

**IIa) Anthropic**

* Talent: Why has Anthropic been so much better at recruiting top talent?

  * Is it bc the best researchers care a lot about safety / alignment and Dario made it seem like he did too with all the propaganda he publishes?
* Anthropic has 10x'd revenue in 2025 and 2026 respectively
* Virtual Coworker: For OpenAI user growth for the consumer side of their business was so overrated. In some sense it was baggage that Anthropic didn't have, which allowed them to go full speed on Claude Code and Cowork.
* Leopold believed that frontier labs were massively undervalued in 2024. Reasoning: effective compute is a result of physical compute and algorithmic progress. Nvidia commands a trillion dollar valuation for a 1-year lead and perhaps a 35% better chip. In contrast, all AI labs combined (who are responsible for algorithmic progress of 3 to 4x per year, which is the equivalent of a 5-year better chip) were valued at 5 - 10x less than NVIDIA.

  * The counterargument back then was that **open models could rapidly distill** the progress the frontier labs made, so their advantage wasn't durable, and open source would just provide their capabilities for a much lower price.
  * Today many of the same arguments hold.
  * Usage data: Menlo Ventures' November report found that open-source models account for 4% of enterprise API spend despite 19% of usage. Over the past year, frontier labs' share of deployment spend grew from 50% to 69%, while open-source's share of usage also rose, from 11% to 19%. This seems to indicate that customers are willing to pay the higher cost because they care about the value of the work that is completed rather than the cost of the tokens.
  * It's also true that as **open models** get better and better, they **should become good enough to do most work.** Why should customers remain willing to pay such high prices for tokens when they could **get an acceptable work outcome from an open-source model**?
  * Given the rate of progress at frontier labs, it seems possible that **the gap btw open source and frontier will further increase** (esp since labs don't make their best models accessible to the public anymore). That means revenue will depend not only on progress, but on how fast labs release their models.
* "The model itself is the application layer. We believe the core AI product will be the drop-in remote worker. This doesn’t require particular integrations or UI that an especially good wrapper can provide and capture value."
* Anthropic margins in Nov 2026: 85% gross margins on inference, and 43% margins inclusive of training compute (it was negative in 2025; salaries, data licensing not included in training compute cost).
* Profit vs other most valuable companies:

  * Amazon generates the most profit today. At today's 86% gross margin, Anthropic would pass Amazon at roughly $500 billion of run-rate revenue.
  * Anthropic today pays about $14 billion a year per gigawatt of compute and earns about $24 billion on it (spend: $3.4B on inference compute, $10.6B on training & research compute). If that cost stays flat and revenue per gigawatt keeps rising at the pace of the last two quarters through the end of 2027, Anthropic would pass NVIDIA's and Samsung's $300 billion in operating profit with 9 GW, which its compute commitments will deliver by late 2027.

    * Cost / Gigawatt will likely rise bc Anthropic will choose to buy more short-term compute at higher prices
* Analogy to semiconductors: by number, most chips produced in the world are lagging-edge chips made by commoditized players. However, TSMC still is a +1.7T company, i.e. there's massive value in leading-edge chips, so it will be with model companies.
* Commoditization:

  * The leading lab can get far more model capability out of the same amount of compute -> labs look more like jet engine producers than airlines.
  * The majority of lab ARR is from the abilities that their models provide over the rest of the field (6-12 month progress enables new TAM). This means that any set of capabilities will get commoditized, but because labs are expanding their capabilities, the TAM is rapidly expanding.
  * SALP believes that we are far from better models ceasing to be useful, since the AI TAM will increase from a few hundred billion to fully automating a $100 trillion-plus economy in the next few years.
* Compute commitments: for hard compute commitments, revenue barely has to grow since hard commitments are only around $117 B / year from 2028-30; from Sep 26-27: 71B (less than rev run-rate in Nov)
* Valuation: trading at 9.3x sell-side estimates of 2027 revenue (Cloudflare trades at 29x for 34% growth and Palantir trades at 31x for 63% growth; whereas Anthropic grew ~1200% year-on-year through the first three quarters of 2026)

**IIb. SK Hynix**

* End of 2024 SA predicted that demand for RAM would increase rapidly bc of (1) RL becoming a large fraction of training compute (RL being an inference-like workload, i.e. being memory, not compute constrained); (2) RL would enable long horizon agents thus massively increasing inference demand
* Share of pre-training compute dropped from 67% (Q1 24) to 7% (Q4 26); whereas post-training / RL compute share rose from 4% to 55%, and inference from 29% to 38%

**IIc. Spot compute**

* Revenue per kWh is starting to grow from $2. SA predicts that this could continue to go up until $1000 / kWh (like the wages for the smartest humans) -> growing margins for the labs, especially on the compute that's already secured + more spot compute (labs willing to pay much more for compute than $1 / kWh)

  * The divergence in the market pricing in that spot compute will go down and SA predicting it will go up, is that SA assumes RSI will lead to way larger TAM
* In the public markets there's little exposure to spot compute (SpaceX gets diluted by its other activities; others: Nebius, SHAZ)

**IIe. Investing in ASI rather than AGI**

* The first companies to be disrupted: IT-outsourcing, software, application layer, cybersecurity
* "Software and cybersecurity companies are at multiples requiring many years of sales at the brink of complete automation"
* The S&P traded mostly btw 1-2x book value of US equities btw 1930-80. Today ~5.5x, due to shift from companies holding physical assets (railroads, steel mills, oil companies) to those holding brands, IP, and human capital (software, semi, pharma, brands)

  * SA believes that AI will render these 'digital assets' worthless
* SA believes that TSMC can only justify / exceed its valuation if it raises prices (short term profit matters more since long-term customer relationships will be disrupted either way)
* "AI will disrupt every business, but it will prioritize anything in the AI value chain to disrupt first."

**Definitions**

* Amdahl’s law: max possible speedup is limited by the part of the work that can't be automated
* Compute multipliers: algorithmic efficiency, physical compute, unhobbling (enabling models to use capabilities they already had, but weren't able to use: e.g. RLHF that enables models to effectively use test-time compute overhang)
* Moore's observation: transistors per chip double about every two years -> for decades, this also made each transistor cheaper, but that cost decline largely stalled around 2012, bc each new manufacturing generation became so complex that wafer costs rose about as fast as density
* For silicon there is a limit to how small you can make a (silicon) transistor -> to make better chips, researchers look at different materials (specifically ones that are less thick, so they can pack more transistors (made of less atoms) on the same chip)
* HBM: specialized, 3D-stacked form of DRAM built for massive data throughput and energy efficiency

  * Traditional DRAM (like DDR) sits flat on a circuit board and is much cheaper
* NAND: non-volatile memory that keeps your data saved even when the power is turned off

  * HBF: stacked NAND flash
  * NAND is useful for resuming paused agentic sessions (since you can just park the KV cache in NAND without having to re-compute it)
