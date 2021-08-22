### 路径规划问题是游戏AI领域重要的分支，因为路径规划问题直接映射大量的现实问题，例如交通问题，无人驾驶路线规划等。同时该问题也可以视为战斗型AI的子集  
> 在该领域，经典的基础算法为Dijkstra、A*、以及熟知的强化学习  
  
#### **[1]Shoham, Yaron, and Jonathan Schaeffer. "The FESS algorithm: A feature based approach to single-agent search." In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.**  
这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  
  
---   
**[2]Von Moll A, Androulakakis P, Fuchs Z, et al. Evolutionary Design of Cooperative Predation Strategies[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 176-183.**  
本篇论文提出了在群体追捕场景中一种基于**演化算法**的轻量的agent动作设计方法，相对而言该篇论文里的群体追捕情况的应用场景比较理想，即使是在游戏条件中，实验的场景依然忽略了障碍物和3d的高度。**不太推荐没有多对多追捕场景实际需求的朋友去阅读**，该篇文章中引入了追捕者和猎物两种群体，其对猎物的动作设计采用了**鸟群算法**，重点的突破在于对追捕者的设计上采用**去中心化**的设计，即个体的动作是独立的，不依赖于另一个追捕者的输出，这可以提升特定场景下追捕者协同玩家的效率。同时作者对EA的使用方法也很有意思，**抽离了时间对游戏状态的影响**，采用固定多样本初始化非仿真模拟的情况去输出fitness值，这点理论上可以进一步改进，但因为演化的是固定的策略而非固定动作，最后的泛化结果竟然还不错。总体上而言，该篇论文的针对场景比较narrow，有需要的朋友还是值得借鉴。  
  
---  
**[3]Yan S, Yingfeng C, Yujing H, et al. Exploring Unknown States with Action Balance[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 184-191.**  
一篇出自网易伏羲lab的高质量文章，本文强调了**探索**问题，在RND（**Random-network-distillation**用于解决游戏状态探索问题的神经网络算法）基础上提出了**动作探索奖励**，很好的平衡了开发与探索，并且实验的结果显示了其优越性，文章通俗易懂，如果即使不了解RND也可以在本文中得到一个清晰的解释，同时对**动作如何编码和输入神经网络**本文也提出了一种易懂的编码方式，可以进一步拓展到连续性动作编码中。  
  
---  