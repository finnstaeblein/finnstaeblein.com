---
title: Nvidia Deep Dive
category: article
creator: Drew Cohen
date: 2026-11-24
url: https://x.com/DrewCohenMoney/status/2123793645711348022
draft: false
---
* $362B in revenue over the last 12 months (up 103% y/y)
* Nvidia expects 70% growth in its chip capacity next year, while it expects demand to rip eby 100% (i.e. even higher margins?)
* Operating margins at 65% (up from 20% 3 years ago)
* Datacenter revenue represents 92% (networking 17%, datacenter compute 83%), edge compute 7%

  * Networking makes up 17% of that revenue, datacenter compute 77%
  * Edge computing means running computation on the device where data is created (rather than sending it to a data center). This new grouping reflects Nvidia’s efforts to position all of its revenue as AI native rather than include a bracket from consumer hardware. e.g. Nvidia includes gaming cards for PCs in the edge computing group.
* HGK: multiple GPUs connected through Nvidia’s own networking (NVLink)
* Intel still a partner for certain CPU needs
* Over time Nvidia moved from selling a chip to selling an AI system (100 chips w/ networking) so even when competitors individual chips test faster in isolation,N video might still hold better performance across its fully integrates system since the chip, the rack-level networking, and the software all get optimized together.
* The reason that all hyperscalers have built their own chip is that the compute / dollar ratio can be more attractive if their chip isn’t as good as Nvidias (since they operate at such mastic scale) —> eventually they might cut out Nvidia and just use their own chips

  * Amazon: Trainium, Google: TPU, Microsoft: Maia, Meta: MTIA
  * Oracle is one of the few hyperscalers without its own chip
  * Mostly the performance ratio for Nvidias GPUs is still better than for those custom chips, but the TPU and AMDs GPU surpass it in some chip benchmarks. (On a per chip basis TPUs are found to be 19% cheaper, but on full Nvidia system, performance per dollar came out 30% better than the TPU).
* Nvidia sells to smaller neocloudsd that can’t afford designing their own chip + to countries that want to build data centers to achieve AI sovereignity
* CUDA moat is shrinking bc AI is becoming very good at translating / optimizing code to machine-executable instructions 

  * CUDA takes code written in a language such as PyTorch or JAX and compiles it into low-level instructions telling a GPU's millions of transistors how to move electricity to execute that program (prob Nvidia's strongest MOAT)
* Training vs inference complexity risk seems to decrease as inference becomes more complex (with agentic workflows coordinating many steps or agents at once, often waiting on one piece of work to finish before another proceeds) thus NVlink matters for inference much like  for training
* Since Nvidia's GPUs are more general purpose, datacenter providers might prefer them over custom built chips as they the risk of them becoming obsolete is less (bc of massive compute constraints today, this matters less)
