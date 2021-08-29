### 战斗AI本质上是路径规划类，即产生执行的动作序列的AI系统
  
#### **[1]Ye, Chang, Ahmed Khalifa, Philip Bontrager, and Julian Togelius. "Rotation, translation, and cropping for zero-shot generalization." In 2020 IEEE Conference on Games (CoG), pp. 57-64. IEEE, 2020.**  
这是一篇有关**深度强化学习机制改进**的paper，近年来的研究表明，对于深度强化学习网络而言，**第一人称视角的游戏比第三人称静态视角的游戏更容易学习到动作对环境的影响**，从这个观点出发，作者对输入给神经网络的**游戏图片进行了数据加强**，将静态的第三人称游戏图片转化为了**以agent为中心的图片**，方便网络更好的学习，并统计了相关的结果，这篇论文通俗易懂，而且观点相当新颖，值得研究者们进一步对深度强化学习的数据加强做更长远的研究。 

---  
#### **[2]Xu, Yunqiu, Ling Chen, Meng Fang, Yang Wang, and Chengqi Zhang. "Deep Reinforcement Learning with Transformers for Text Adventure Games." In 2020 IEEE Conference on Games (CoG), pp. 65-72. IEEE, 2020.**
读了这一篇paper后才惊讶的发现**NLP**也可以应用在游戏领域。作者提出了深度强化学习在**文字游戏或是互动小说游戏领域**的应用，在Q-learning网络前对收到的文字数据使用了**Transformer**模型来输出动作至Q-learning，并对该transformer提出了自己的改动，分别是对LTSM单元中**subnetwork的先后顺序调整排序**，多个网络块之间**参数共享**，利用**门结构**对各个网络块的输出进行调整。这篇文章给释放了一个很强力的信号就是，纯粹文字搭建起来的游戏,神经网络也能很好的理解并完成游戏的任务。  
  
---  
#### **[3]Mnih, Volodymyr, Koray Kavukcuoglu, David Silver, Alex Graves, Ioannis Antonoglou, Daan Wierstra, and Martin Riedmiller. "Playing atari with deep reinforcement learning." arXiv preprint arXiv:1312.5602 (2013).**  
**DQN**的全文，**可以作为深度强化学习的入门paper**，当然前提是需要掌握Q-learning，这篇文章可谓是详尽描写了DQN的网络结构与数据输入，后来的深度强化学习方法或多或少有DQN的影子。  
  
---  
#### **[4]Shoham, Yaron, and Jonathan Schaeffer. "The FESS algorithm: A feature based approach to single-agent search." In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.**  
这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  
  
---  
**[5]Huang, Chao, Like Zhang, Yanqing Jing, and Dajun Zhou. "Efficient Imitation Learning for Game AI." In 2020 IEEE Conference on Games (CoG), pp. 128-135. IEEE, 2020.**  
这篇论文是腾讯团队出品的一篇精品，文章提出了一种**轻量级的基于游戏图片的网络模型**，通过**模拟优秀玩家的行为**，**结合了LSTM**达到了惊喜的效果。模型最大的好处是**不依赖于游戏环境**，可以脱离环境进行**离线学习**，避免了强化学习的大量试错环节,并节约了许多训练时间。缺点则是模仿学习很难超越玩家的分数，并且需要获取玩家的数据作为数据集。  
  
---  
**[6]García-Sánchez P, Tonda A, Fernández-Leiva A J, et al. Optimizing hearthstone agents using an evolutionary algorithm[J]. Knowledge-Based Systems, 2020, 188: 105032.**  
该篇论文提出了一种**共同演化算法**，针对**炉石传说**的游戏场景，为动作选择制定了一种根据feature选择动作的贪婪算法，feature空间的维度为21，其权重决定了输出的动作，本文的演化算法目标为最优或近似最优的权重向量。文章算法的代码已开源[此处为作者代码库](https://github.com/fergunet/SabberStone/blob/master/core-extensions/SabberStoneCoreAi/src/Agent/EVA.cs),文章中的实验结果分析方法与设计思路值得学习，也**为演化算法在卡牌类游戏中的应用提供了一个非常了不起的例子**。  
  
---  
**[7]Arulkumaran K, Cully A, Togelius J. Alphastar: An evolutionary computation perspective[C]//Proceedings of the genetic and evolutionary computation conference companion. 2019: 314-315.**  
极力推荐去看的一篇文章，该篇文章的篇幅很短，但精简的叙述了**Alphastar**（即星际争霸Agent）的运行原理，文章从演化算法的角度出发叙述了**演化计算**在Alphastar中的应用：Lamarckian evolution极大程度提高了网络训练的异步性和分布式性能；Competitive co-evolutionary algorithms用以协同演化population；Quality Diversity的方法来提高网络的全局优化型  
  
---  
**[8]Bouzy B, Rimbaud A, Ventos V. Recursive Monte Carlo Search for Bridge Card Play[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 229-236.**  
本文叙述的**递归蒙特卡洛方法**对如今的卡牌类游戏有很大的借鉴作用，在**脱离了human-knowledge**的同时实现了**在线学习**的方法，而且**对代码的改动甚少**，虽然这种提升是**以运算时间为代价**，但其**泛化性**意义非凡，这种思想可以进一步推广到蒙特卡洛搜索树，演化算法等在线算法中，相信其时间消耗的特点可以进一步通过神经网络优化。对蒙特卡洛方法感兴趣的小伙伴们一定不能错过。  
  
---  
**[9]Soemers D J N J, Piette E, Stephenson M, et al. Manipulating the Distributions of Experience used for Self-Play Learning in Expert Iteration[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 245-252.**  
文章提出了一种**基于MCTS**的**自我学习**改进，在**ExpertIteration（ExIt）专家迭代**的基础上提出了三种改进措施，使得agent在**迭代早期**对比ExIt有巨大提升，这种提升在后期有所减弱，但高于平均水平。这三种改进方式的篇幅不长，作者花了很大文墨在**ExIt、IS（Importance Sampling）、WIS（Weighted Importance Sampling）**上，在此基础上理解文章的内容并不困难，文章的**研究方向高度贴合目前off-policy强化学习的研究方向**，而且文章中提出的**实验方法值得借鉴**。  
  
---  
