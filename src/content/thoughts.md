A running list of things on my mind.

- - -

08-12-2026

* It makes absolutely no sense to not release models bc labs concerned whether they are aligned and safe, but then use them for to train new models. It's much higher risk to train a new model.

07-12-2026

* [On June 22nd 1941,](https://www.lesswrong.com/posts/Nm4ewbYovtjq69dvH/pacing-the-front) Germany invaded the Soviet Union, despite their secret 1939 pact to divide up Europe between themselves (the Molotov-Ribbentrop Pact). In the lead-up, the German ambassador, Schulenburg, had spent the last few months personally concerned about what seemed to be worryingly tense relations between Germany and the Soviets. Schulenberg went to Berlin to reassure Hitler that the Soviets seemed to be taking a very friendly and conciliatory posture toward Germany. He delivered Berlin's apparent reassurances to Moscow for issues like German surveillance planes entering Russian territory, or German troop movements toward the Russian border. He acted very much like he believed, and he probably did believe, that the reassurances were sincere.

  It was only hours before the invasion when Schulenberg was actually informed of the attack and given a list of German pretexts that he was to present to the Soviets, and instructed to destroy his embassy's papers and codebooks.

  Schulenberg wasn't in control. Instead of trusting reassurances, the more appropriate way to gauge Germany's intentions was watching their troops pull up on Russia South-Western border.

  This is much like Dario publishing essays about pacing the frontier.

04-07-2026

* How AI-pilled companies save token cost

  1. Distillation: distill a larger teacher model into a smaller student model — generate outputs with the teacher and train the student to match them, yielding similar or improved performance on narrow tasks
  2. Gisting: train the student models to shrink prompt size by giving them a small number of tokens during training that represent the longer prompt
  3. Model routing: automatically send each request to the cheapest model that can handle it (trivial tasks go to the tiny distilled/open model)

09-06-2026

* Compression is Information

  * LLMs are ~3x better at compressing files than DEFLATE (encoding used for .zip files); but takes thousands of times longer
  * mathematically, if you can predict, you can compress (while attention-mechanism for compression is infeasible, this explains why much of what Shannon was doing is now used in modern ML: e.g. cross-entropy, KL)

14-04-2026

* substack article, "[Why Anthropic believes its latest model is too dangerous to release"](https://urldefense.com/v3/__https://substack.com/app-link/post?publication_id=1501429&post_id=193633549&utm_source=post-email-title&utm_campaign=email-post-title&isFreemail=true&r=3p1bng&token=eyJ1c2VyX2lkIjoyMjM0NTA2ODQsInBvc3RfaWQiOjE5MzYzMzU0OSwiaWF0IjoxNzc1NjkwODgxLCJleHAiOjE3NzgyODI4ODEsImlzcyI6InB1Yi0xNTAxNDI5Iiwic3ViIjoicG9zdC1yZWFjdGlvbiJ9.gcaCRzZwcTVzL2YUi3_YPtm75AmCvn_r2dt7vUQZRos__;!!G92We9drHetJ8EofZw!extEpLjqJUovvpe3BhfV3ohxQJP8gO0NzaLL-i6CVWIODBlGBmEq3PzDTC4RCOiBHZikfUVUXemZk-ph1FdYHUwwSAQr9A$), made a good point: mythos might not ever become part of the regular subscription (it just needs to much compute, it's 5x as expensive as Opus)

  * Anthropic's rev more than doubled from February to April 2026 (14->30B)
  * Anthropic notes that if no other company has released a model with “significant capabilities,” then it will delay its release of a model with significant capabilities until either it has a strong argument to proceed with deployment or it loses the lead

13-04-2026

Mythos gets a lot of attention bc it’s able to detect cybersecurity vulnerabilities better than most cybersecurity experts. Note that mythos wasn’t trained specifically for cybersecurity. The reason it’s good at cybersecurity is bc it’s good at everything. Most cybersecurity experts I’ve met are pretty smart. Definitely smarter than the average. So if mythos is so much better than they, what do you think it will do to mind-numbing office jobs? I get less and less convinced that it will take a lot of time for AI to diffuse through the economy. Historically, this was true for technological innovation bc the improvement of email over fax machine was marginal (maybe a speedup by 2-3x?). That's why they still fucking use them in German government. However, this isn’t true here. Mythos could probably do 90% of jobs much better than me. By a magnitude of 10-100x.
