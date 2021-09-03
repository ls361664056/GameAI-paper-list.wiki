#### **[1]Rasmussen, Carl Edward, and Malte Kuss. "Gaussian Processes in Reinforcement Learning." In NIPS, vol. 4, p. 1. 2003.**  

这篇论文主要提及了**高斯过程在强化学习中的实现**，并没有涉及深度神经网络，**需要比较良好的概率论和线性代数基础**才能读懂。文中提到的**使用高斯过程去拟合状态价值函数**的方法还是很值得一看的，同时也对经典的**山路车问题**做了比较详细的描述   
  
---
#### **[2]Goumiri, Imene R., Benjamin W. Priest, and Michael D. Schneider. "Reinforcement Learning via Gaussian Processes with Neural Network Dual Kernels." In 2020 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2020.**    

这篇paper可以看成是上一篇paper的延伸版，在利用高斯过程在预采样的状态值初始化动态系统变量与价值函数时采取了更高的维度和较少的点。也对不同的核函数**CK，NTK**进行了分析，不过对核函数的应用这一块并没很看懂，第二部分的概率论也一度让我很崩溃，但是到了第三部分开始会更加流畅。最重要的思想个人感觉还是**利用高斯过程生成的状态会比0或完全随机来的更有效率**  
  
---  
#### **[3]Vaswani, Ashish, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin. "Attention is all you need." In Advances in neural information processing systems, pp. 5998-6008. 2017.**  
  
这篇paper即大名鼎鼎的Attention奠基之作，attention在CV，语音，NLP等各个DL领域已经广泛应用而且是目前的主流趋势，在游戏AI领域，attention最近也涌现出了各式各样的模型应用。虽然这一篇没有讲游戏应用，但是对AI学习者来讲看一下绝对是有必要的（虽然我之前也没看过）。看得时候可以跳着看，重点看二三四章，相关结论和实验因为涉及NLP（知识盲区），我在看paper的时候没怎么关注。  

---  
#### **[4]Mnih, Volodymyr, Koray Kavukcuoglu, David Silver, Alex Graves, Ioannis Antonoglou, Daan Wierstra, and Martin Riedmiller. "Playing atari with deep reinforcement learning." arXiv preprint arXiv:1312.5602 (2013).**  
**DQN**的全文，**可以作为深度强化学习的入门paper**，当然前提是需要掌握Q-learning，这篇文章可谓是详尽描写了DQN的网络结构与数据输入，后来的深度强化学习方法或多或少有DQN的影子。  
  
---  
#### **[5]Shoham, Yaron, and Jonathan Schaeffer. "The FESS algorithm: A feature based approach to single-agent search." In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.**  
这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  
  
---  
**[6]Kantharaju, Pavan, and Santiago Ontañón. "Discovering meaningful labelings for RTS game replays via replay embeddings." In 2020 IEEE Conference on Games (CoG), pp. 160-167. IEEE, 2020.**
改论文叙述了一种无监督学习方式自动给replay中的数据进行标注，作者提出了一种Replay Encode Module(REM)来将Replay的数据转化为n维的numerical vector,后续采用K-medoids方法对生成的feature做标签。该方法需要提供Gamestate的representation与动作的字符串，字符串通过Word2Vec与BiLSTM生成全序列动作的数字representation，与gamestate串联后进过2个BiLSTM与FN生成与输入维度匹配的numerical vector。但该方法的缺点在于目前大多数的3D游戏很难提供准确的GameState，学习的输入并非来自录像，而是游戏日志，需要提供具体的动作，而且自动生成的标签也需要研究者去解读其意义。  
  
---
**[7]Schulman J, Wolski F, Dhariwal P, et al. Proximal policy optimization algorithms[J]. arXiv preprint arXiv:1707.06347, 2017.**  
也是大名鼎鼎的PPO算法，基础的损失函数改进支持off-policy的强化学习，并使其性能提升巨大，目前该算法已经是openAI的baseline算法。  
看完原文之后推荐看知乎大神写的解释https://zhuanlan.zhihu.com/p/66302483  
  
---  
**[8]Yan S, Yingfeng C, Yujing H, et al. Exploring Unknown States with Action Balance[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 184-191.**  
一篇出自网易伏羲lab的高质量文章，本文强调了**探索**问题，在RND（**Random-network-distillation**用于解决游戏状态探索问题的神经网络算法）基础上提出了**动作探索奖励**，很好的平衡了开发与探索，并且实验的结果显示了其优越性，文章通俗易懂，如果即使不了解RND也可以在本文中得到一个清晰的解释，同时对**动作如何编码和输入神经网络**本文也提出了一种易懂的编码方式，可以进一步拓展到连续性动作编码中。  
  
---  
**[9]Bouzy B, Rimbaud A, Ventos V. Recursive Monte Carlo Search for Bridge Card Play[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 229-236.**  
本文叙述的**递归蒙特卡洛方法**对如今的卡牌类游戏有很大的借鉴作用，在**脱离了human-knowledge**的同时实现了**在线学习**的方法，而且**对代码的改动甚少**，虽然这种提升是**以运算时间为代价**，但其**泛化性**意义非凡，这种思想可以进一步推广到蒙特卡洛搜索树，演化算法等在线算法中，相信其时间消耗的特点可以进一步通过神经网络优化。对蒙特卡洛方法感兴趣的小伙伴们一定不能错过。  
  
---      
**[10]Soemers D J N J, Piette E, Stephenson M, et al. Manipulating the Distributions of Experience used for Self-Play Learning in Expert Iteration[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 245-252.**  
文章提出了一种**基于MCTS**的**自我学习**改进，在**ExpertIteration（ExIt）专家迭代**的基础上提出了三种改进措施，使得agent在**迭代早期**对比ExIt有巨大提升，这种提升在后期有所减弱，但高于平均水平。这三种改进方式的篇幅不长，作者花了很大文墨在**ExIt、IS（Importance Sampling）、WIS（Weighted Importance Sampling）**上，在此基础上理解文章的内容并不困难，文章的**研究方向高度贴合目前off-policy强化学习的研究方向**，而且文章中提出的**实验方法值得借鉴**。  
  
---  
[11]Bravi, Ivan, and Simon M. Lucas. "**Rinascimento: using event-value functions for playing Splendor**." In 2020 IEEE Conference on Games (CoG), pp. 283-290. IEEE, 2020.  
关键字：_通用算法, 事件价值函数, 超参数优化_  
在游戏中我们往往容易遇到**奖励函数稀疏**的情况，这种情况下近些年的做法是鼓励agent进行explore以发现未探索到的空间，而本文则提出了一种**事件价值函数**，在状态的变化中加入游戏事件的触发作为探索的奖励，文中通过实验证明了这种方法的**鲁棒性**和**应对噪声的稳定性**，并定义了**如何设计一个事件价值函数**，**对不同复杂度的事件的性能与计算资源进行比较**。相信这种事件奖励机制能够作为稀疏奖励的解决方案之一。  
  
---  
