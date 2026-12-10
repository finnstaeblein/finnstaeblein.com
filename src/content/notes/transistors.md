---
title: Transistors
category: article
significance: 1
creator: several sources (amongst others, Ash, my patient Material Science PhD baddie)
date: 2026-12-09
draft: false
---
* More's observation: transistors per chip double about every two years -> for decades, this also made each transistor cheaper, but that cost decline largely stalled around 2012, bc each new manufacturing generation became so complex that wafer costs rose about as fast as density
* Chips compute using transistors, tiny switches, so more transistors means more operations at once. 
* Why do we want smaller chips and not just reduce cost / chip?: Moving data around costs much more energy and time than the computation itself, especially moving it between separate chips. So instead of using lots of separate chips, we try to pack as many transistors as possible onto one chip by making the transistors smaller. 
* For silicon there is a limit to how small you can make a (silicon) transistor -> to make better chips, researchers look at different materials (specifically ones that are less thick, so they can pack more transistors (made of less atoms) on the same chip)
* Re AI: transistors aren't the whole story. To produce each word, a model has to read its weights from memory, and the chip often sits waiting for that data. So how fast memory can feed the chip matters as much as how many transistors it has. That's why fast memory like HBM became so valuable. 

  * That's also why advanced packaging has become so important: it combines compute and memory chips inside one package, placed millimeters apart with thousands of connections, so data moves between them much faster and with less energy.
  * So what's the constraint to packaging ever more chips close to each other?: Heat, yield, pwoer delivery into a small area, repair cost, diminishing returns
