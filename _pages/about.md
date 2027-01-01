---
layout: about
title: about
permalink: /
subtitle: kkm97183 [at] uw [dot] edu

profile:
  align: right
  image: prof_pic.jpg
  image_circular: True # crops the image to make it circular
  more_info: >
    MS @ University of Washington <br>
    kkm97183 [at] uw [dot] edu

news: true # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

I am an M.S. student at the University of Washington, advised by Prof. [Sherry Yang](https://sherryy.github.io/) (NYU), working on AI research agents, world models, and trustworthy AI. Previously, I conducted research with Prof. [Huan Zhang](https://www.huan-zhang.com/) (UIUC) on LLM reasoning and safety, and with Prof. [David I. Inouye](https://www.davidinouye.com/) (Purdue) on statistical machine learning. I received my B.S. from Purdue University with distinction and was twice selected as an NSF Summer Research Fellow, advised by Prof. [Siva Theja Maguluri](https://sites.google.com/site/sivatheja/) (Georgia Tech) and Prof. [Lin Tan](https://www.cs.purdue.edu/homes/lintan/) (Purdue).

Research I have led:

* **AI Scientist.** I built a machine learning engineering scientist with a learned world model to resolve the execution cost bottleneck. The 4B world model predicts experiment outcomes (error traces, training logs, and validation scores) without running code, matching real runs on 77.9% of held out programs compared to 41.1% for much larger prompted models, and enables confidence gated test time scaling that improves agent performance while cutting real execution time by 24% to 46% ([MLE-World](https://mle-world.github.io/)).
* **Trustworthy AI.** I jointly led a comprehensive open source benchmark for evaluating chain of thought monitorability in LLMs and long horizon tool calling agents under concealment stress tests ([MonitorBench](https://arxiv.org/abs/2603.28590), COLM 2026). I also investigated the fragility of benchmark contamination detection in reasoning models, showing that CoT SFT contamination leaves memorization detectors near random and that RL post training (GRPO/PPO) can theoretically conceal prior contamination ([Fragility of Contamination Detection](https://arxiv.org/abs/2510.02386), ICLR 2026).
* **Reinforcement Learning.** I proposed training RL agents on episodes in reverse order to strengthen goal directed reward signals and improve sample efficiency across policy gradient algorithms ([Backward Curriculum RL](https://arxiv.org/abs/2212.14214), IEEE RO-MAN 2023 Oral).

I’m open to collaboration. Please email me if you’d like to discuss ideas.
