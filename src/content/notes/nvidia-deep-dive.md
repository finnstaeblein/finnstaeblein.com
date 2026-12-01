---
title: Nvidia Deep Dive
category: article
creator: Drew Cohen
date: 2026-11-24
url: https://x.com/DrewCohenMoney/status/2123793645711348022
draft: false
---
SUMMARY NOTES



BUSINESS OVERVIEW

* $362B in revenue over the last 12 months (up 103% y/y)
* Operating margins at 65% (up from ~30% 5 years ago)
* Nvidia expects 70% growth in its chip capacity next year, while it expects demand to rip by 100% (i.e. even higher margins?)
* Datacenter revenue represents 92%, edge compute ~8%
*    Networking makes up 17% of datacenter revenue, datacenter compute 83%
*    Edge computing means running computation on the device where data is created (rather than sending it to a data center). This new grouping reflects Nvidia's efforts to position all of its revenue as AI native rather than include a bracket from consumer hardware. E.g. Nvidia includes gaming cards for PCs in the edge computing group.



PRODUCTS

* HGX: multiple GPUs connected through Nvidia's own networking (NVLink)
* Intel still a partner for certain CPU needs
* Over time Nvidia moved from selling a chip to selling an AI system (e.g. Vera Rubin NVL72: 72 GPUs + 36 CPUs w/ networking). So even when competitors' individual chips test faster in isolation, Nvidia might still hold better performance across its fully integrated system, since the chip, the rack-level networking, and the software all get optimized together.



COMPETITION: HYPERSCALERS' CUSTOM CHIPS

* The reason that all hyperscalers have built their own chip is that the compute/dollar ratio can be more attractive even if their chip isn't as good as Nvidia's (since they operate at such massive scale) -> eventually they might cut out Nvidia and just use their own chips
*    Amazon: Trainium, Google: TPU, Microsoft: Maia, Meta: MTIA
*    Oracle is one of the few hyperscalers without its own chip
*    Mostly the performance ratio for Nvidia's GPUs is still better than for those custom chips, but the TPU and AMD's GPU surpass it in some chip benchmarks. (On a per chip basis TPUs are found to be 19% cheaper, but on the full Nvidia system, performance per dollar came out 30% better than the TPU.)
* Nvidia sells to smaller neoclouds that can't afford designing their own chip + to countries that want to build data centers to achieve AI sovereignty
* Closed-model labs could shift workloads to their own chips (OpenAI designing one, Anthropic reportedly too), but the market looks more likely to stay diversified across many models



MOATS

* CUDA takes code written in a language such as PyTorch or JAX and compiles it into low-level instructions telling a GPU's millions of transistors how to move electricity to execute that program (prob Nvidia's strongest moat)
*    CUDA moat is shrinking bc AI is becoming very good at translating / optimizing code to machine-executable instructions
*    Alternatives: Google XLA, Amazon Neuron, AMD ROCm, OpenAI Triton
* Training vs inference risk seems to decrease as inference becomes more complex (with agentic workflows coordinating many steps or agents at once, often waiting on one piece of work to finish before another proceeds), thus NVLink matters for inference much like for training
* Since Nvidia's GPUs are more general purpose, datacenter providers might prefer them over custom-built chips, as the risk of them becoming obsolete is lower (bc of massive compute constraints today, this matters less)
* Nvidia moved from a \~2-year to a \~1-year chip architecture cycle, but has to keep outperforming to justify its price premium



RISKS

* Leadership transition: Jensen Huang resigning after two personal scandals; CFO Colette Kress is interim CEO. Jensen had ~60 direct reports, and bold moves (investments, guarantees, sovereign deals) are harder for an interim leader to make. Prob the biggest risk right now.
* Circular financing (Nvidia invests $30-40B in both ANT and OAI + several neocloud providers, which then buy GPUs)
*    \~$100B equity investments + \~$100B credit guarantees, roughly 1 year of earnings
* AI spending risk
* Datacenter pushback risk (esp. Texas)



VALUATION

* At $140/share: $3.4T market cap, \~15x trailing earnings, \~8.5x 2027 earnings (stock down ~35%)
* Key question: is Nvidia a cyclical chip business or a secular grower?
* Bottom-up revenue model: datacenter capacity, Nvidia's share of assumed capacity, plus Nvidia's revenue per gigawatt (rising from about $18B to $25B with Blackwell and now toward $40B with Vera, as Nvidia's products increasingly include networking and other data center equipment alongside chips)
*    Assuming 55% market share, 40 GW of total datacenter capacity: $1 trillion in data center revenue plus about $50 billion in edge revenue (~$460B NOPAT)
*    15x / 20x / 25x multiples imply \~$7T / $9.2T / $11.5T, or \~22% / 28% / 33% annualized returns
* Chips are generally assumed to last roughly 4 to 6 years before needing replacement -> recurring revenue
* Bear case: earnings halve to ~$118B, Nvidia gets re-rated as a cyclical -> multiple compresses
