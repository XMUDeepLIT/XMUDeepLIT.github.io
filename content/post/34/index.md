---
title: 课题组1篇论文被 AAAI 2027 录用
date: 2026-12-02T00:00:00+08:00
---
&emsp;&emsp;AAAI（AAAI Conference on Artificial Intelligence）是由人工智能促进协会（Association for the Advancement of Artificial Intelligence）主办的人工智能领域国际顶级学术会议，也是中国计算机学会（CCF）推荐的 A 类国际学术会议。AAAI 2027 将于 2027 年 2 月 16 日至 23 日在加拿大蒙特利尔的蒙特利尔会议中心举行。本届会议共收到42024篇论文投稿，其中5545篇论文被录用，录用率13.19%。

<!--more-->
- - -
- 论文标题：Less Effort, More Gains: Back-Briefing for Efficient Human–AI Collaboration
- 录用类型：AAAI 2027, Main Technical Track
- 论文作者：Hongyong Zeng†, Ante Wang†, Yaoxiang Wang, Yujie Lin, Jingyao Liu, Hongyao Tu, Derek F. Wong, Jinsong Su*, Shuangyuan Yang*
- 完成单位：厦门大学，清华大学，澳门大学
![](1.png)
- 论文简介：在基于大语言模型的人机协作任务中，用户需求往往难以一次性完整表达。现有主流协作范式包括直接回答（Direct Answering）和主动提问（Proactive Questioning）。然而，前者需要用户反复阅读与核验模型输出，以判断任务完成情况；后者则容易引入冗余的提问与对话轮次，增加用户的交互负担。为此，本文提出新型人机协作范式 Back-Briefing，使大语言模型在生成完整回答的同时提供简洁的任务简报（Task Brief），帮助用户快速判断任务完成情况，减少不必要的阅读与沟通。进一步地，本文构建决策感知用户模拟框架，对用户的注意力分配与选择性阅读行为进行建模，模拟用户先浏览简报、再根据简报信息决定是否阅读完整回答的过程，并通过拒绝采样微调（RFT）和直接偏好优化（DPO），使模型学习兼顾任务质量与交互效率的协作策略。自动评测与真实用户实验表明，Back-Briefing 在代码生成和文档编辑任务中实现了任务性能与交互效率的协同提升。
