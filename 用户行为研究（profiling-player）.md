### 在游戏领域中，有许多用户的数据需要分析，以此来调整游戏的更新方向和预测玩家的行为(例如是否作弊，购买偏好等)。  
  
---  
**[1]Zhao Shiwei, Runze Wu, Jianrong Tao, Manhu Qu, Hao Li, and Changjie Fan. "Multi-source Data Multi-task Learning for Profiling Players in Online Games." In 2020 IEEE Conference on Games (CoG), pp. 104-111. IEEE, 2020.**  
这是网易伏羲发布的一篇游戏用户数据分析方法，Multi-source data multi-task(MSDMT),该方法将多种不同属性和来源的数据通过LTSM,CNN,GCN,Attention等网络结构实现了统一训练。并采用了multiple task的方法，同时使用了多个loss函数并共同回传梯度。因为网易的实验范围集中在网易出版的游戏中，具有现代化游戏的属性，因此该方法的实验结果具有较大的代表意义，结果的成功也突出了MSDMT的鲁棒性。  
  
---  
**[2]Tao, Jianrong, Yu Xiong, Shiwei Zhao, Yuhong Xu, Jianshi Lin, Runze Wu, and Changjie Fan. "XAI-Driven Explainable Multi-view Game Cheating Detection." In 2020 IEEE Conference on Games (CoG), pp. 144-151. IEEE, 2020.**  
又是陶建荣老师的一篇paper，只能说不愧是网易，果然玩家的数据已经被上上下下分析透了，这篇paper介绍了网易目前研发出的**EMGCD**(**Explainable Multi-view Game Cheating Detection**)框架，集中收集了大量的不同结构的玩家数据，通过**判定模型与解释模型的结合**，分析玩家是否作弊，并给出理由，这个框架结合了大量的网络（金钱的力量……），从**个体到玩家整体以及自身框架系统优化这三个层面**对玩家的作弊行为做出了判断与归纳。因为这个框架过于复杂，这篇paper从架构的角度出发解释了其模型的原理（背后都是经费在燃烧）。  
  
---  
**[3]Loria, Enrica, Johanna Pirker, Anders Drachen, and Annapaola Marconi. "Do Influencers Influence?–Analyzing Players’ Activity in an Online Multiplayer Game." In 2020 IEEE Conference on Games (CoG), pp. 120-127. IEEE, 2020.**  
这又是一篇分析用户行为的paper，文章定义了游戏中的社交网络，并定义了这个网络中的**中心玩家**和**具有影响力的玩家**，通过多种中心化测量的措施形成玩家的概率分布来定义中心玩家，而影响力玩家在之前的论文中多数将其定义为中心玩家，但是该篇文章从另一个角度出发证明影响力玩家并不一定是中心玩家，并提出了相应的定义算法，**该算法目前在github中开源**。这对于PVP游戏的优化至关重要，**根据这种算法可以改良匹配的机制和活动来预防玩家弃游退坑**。  
  
---  