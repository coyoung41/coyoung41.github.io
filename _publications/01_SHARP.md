---
title: "Less Tuning, Better Planning: Simplifying Offline Reinforcement Learning via Planning"
collection: publications
category: conferences
# permalink: /publication/2024-02-17-paper-title-number-4
excerpt: 'Offline RL is often sensitive to hyperparameters that must be chosen with online evaluation. We propose SHARP (Soft Horizon AggRegation for Planning), which aggregates multi-horizon action advantages using ensemble uncertainty, and SHARP-BC, which uses a simple behavior-cloning action proposer. On D4RL locomotion and Adroit, SHARP-BC matches or beats existing offline planning methods with one shared planning configuration and less sensitivity to offline RL hyperparameters.'
date: 2027-01-01
venue: 'ICLR 2027. ICML 2026 DEMO Workshop, spotlight'
paperurl: 'https://openreview.net/forum?id=su2U0XecdI'
# citation: 'Your Name, You. (2024). &quot;Paper Title Number 3.&quot; <i>GitHub Journal of Bugs</i>. 1(3).'
header:
  teaser: "publications/01_SHARP.jpeg"   # small thumbnail shown on the /publications/ list
#   image:  "publications/sharp.png"   # (optional) banner shown at the top of this paper's own page
---

Offline reinforcement learning (RL) aims to learn effective policies entirely from precollected data, making it attractive for domains where online interaction is expensive or unsafe. Yet, existing offline RL methods are highly sensitive to hyperparameters and design choices, often requiring online evaluation to identify a good configuration, undermining the offline setting. This work investigates whether plug-and-play model-based planning can improve both policy performance and robustness to offline RL hyperparameters. We focus on two stages of the planning pipeline: test-time planning and offline policy extraction. For test-time planning, we find that performance is highly sensitive to the planning horizon, reflecting a trade-off between incorporating long-term information and accumulating model error. To address this, we propose Soft Horizon AggRegation for Planning (SHARP), which evaluates candidate actions across multiple horizons and softly aggregates their advantages using uncertainty estimates from an ensemble of dynamics models. For policy extraction, we find that Q-function exploitation can improve zero-shot policy performance but provides little additional benefit when the policy serves as an action proposer for planning, whereas behavioral regularization remains essential. Consequently, simple behavior cloning is sufficient as an action proposer. Building on these findings, we propose SHARP-BC, a plug-and-play planning method. Across D4RL locomotion and Adroit dexterous manipulation tasks, SHARP-BC achieves competitive or superior performance to existing offline planning methods using a shared planning configuration across tasks without task-specific tuning while substantially reducing sensitivity to the underlying offline RL hyperparameters.