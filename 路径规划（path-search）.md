### 路径规划问题是游戏AI领域重要的分支，因为路径规划问题直接映射大量的现实问题，例如交通问题，无人驾驶路线规划等。同时该问题也可以视为战斗型AI的子集  
> 在该领域，经典的基础算法为Dijkstra、A*、以及被我熟知的强化学习  
  
#### **[1]Shoham, Yaron, and Jonathan Schaeffer. "The FESS algorithm: A feature based approach to single-agent search." In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.**  
这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  
  
---  