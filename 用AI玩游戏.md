# 战斗AI以及基础算法  
> 这一类AI的实现是目前最广泛受人们认知的AI应用，战斗AI本质上是路径规划类，即产生执行的动作序列的AI系统，其中有些算法类的改动被我归结在这一类AI中，即其改动具有更大的泛化性。  

[1]Ye, Chang, Ahmed Khalifa, Philip Bontrager, and Julian Togelius. "**Rotation, translation, and cropping for zero-shot generalization.**" In 2020 IEEE Conference on Games (CoG), pp. 57-64. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2001.09908.pdf)]  
关键字： _泛化, 强化学习, representation, A2C, 零样本泛化, gvgai_  

这是一篇有关**深度强化学习机制改进**的paper，近年来的研究表明，对于深度强化学习网络而言，**第一人称视角的游戏比第三人称静态视角的游戏更容易学习到动作对环境的影响**，从这个观点出发，作者对输入给神经网络的**游戏图片进行了数据加强**，将静态的第三人称游戏图片转化为了**以agent为中心的图片**，方便网络更好的学习，并统计了相关的结果，这篇论文通俗易懂，而且观点相当新颖，值得研究者们进一步对深度强化学习的数据加强做更长远的研究。 

---
[2]Xu, Yunqiu, Ling Chen, Meng Fang, Yang Wang, and Chengqi Zhang. "**Deep Reinforcement Learning with Transformers for Text Adventure Games.**" In 2020 IEEE Conference on Games (CoG), pp. 65-72. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_36.pdf)]  
关键字：_文字游戏, 强化学习, NLP_  

本文作者提出了深度强化学习在**文字游戏或是互动小说游戏领域**的应用，在Q-learning网络前对收到的文字数据使用了**Transformer**模型来输出动作至Q-learning，并对该transformer提出了自己的改动，分别是对LTSM单元中**subnetwork的先后顺序调整排序**，多个网络块之间**参数共享**，利用**门结构**对各个网络块的输出进行调整。这篇文章给释放了一个很强力的信号就是，纯粹文字搭建起来的游戏,神经网络也能很好的理解并完成游戏的任务。 

---
[3]Mnih, Volodymyr, Koray Kavukcuoglu, David Silver, Alex Graves, Ioannis Antonoglou, Daan Wierstra, and Martin Riedmiller. "**Playing atari with deep reinforcement learning.**" arXiv preprint arXiv:1312.5602 (2013).[[pdf](https://arxiv.org/abs/1312.5602)]  
关键字：_DQN_  

**DQN**的全文，**可以作为深度强化学习的入门paper**，当然前提是需要掌握Q-learning，这篇文章可谓是详尽描写了DQN的网络结构与数据输入，后来的深度强化学习方法或多或少有DQN的影子。  

---
[4]Shoham, Yaron, and Jonathan Schaeffer. "**The FESS algorithm: A feature based approach to single-agent search.**" In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.  
关键字：_启发式搜索, 单智能体, 路径规划, 推箱子_  

这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  

---
[5]Huang, Chao, Like Zhang, Yanqing Jing, and Dajun Zhou. "**Efficient Imitation Learning for Game AI.**" In 2020 IEEE Conference on Games (CoG), pp. 128-135. IEEE, 2020.  
关键字：_模仿学习,轻量快速网络, 分类平衡_  

这篇论文是腾讯团队出品的一篇精品，文章提出了一种**轻量级的基于游戏图片的网络模型**，通过**模拟优秀玩家的行为**，**结合了LSTM**达到了惊喜的效果。模型最大的好处是**不依赖于游戏环境**，可以脱离环境进行**离线学习**，避免了强化学习的大量试错环节,并节约了许多训练时间。缺点则是模仿学习很难超越玩家的分数，并且需要获取玩家的数据作为数据集。  


---
[6]García-Sánchez P, Tonda A, Fernández-Leiva A J, et al. **Optimizing hearthstone agents using an evolutionary algorithm**[J]. Knowledge-Based Systems, 2020, 188: 105032.  
关键字：_炉石传说，演化算法，多目标优化, 游戏平衡化_  

该篇论文提出了一种**共同演化算法**，针对炉石传说的游戏场景，为动作选择制定了一种根据feature选择动作的贪婪算法，feature空间的维度为21，其权重决定了输出的动作，本文的演化算法目标为最优或近似最优的权重向量。文章算法的代码已开源[此处为作者代码库](https://github.com/fergunet/SabberStone/blob/master/core-extensions/SabberStoneCoreAi/src/Agent/EVA.cs),文章中的实验结果分析方法与设计思路值得学习，也**为演化算法在卡牌类游戏中的应用提供了一个非常了不起的例子**。  

---
[7]Arulkumaran K, Cully A, Togelius J. **Alphastar: An evolutionary computation perspective**[C]//Proceedings of the genetic and evolutionary computation conference companion. 2019: 314-315.[[pdf](https://arxiv.org/pdf/1902.01724.pdf)]  
关键字：_AlphaStar，演化算法，共同演化, 星际争霸_  

极力推荐去看的一篇文章，该篇文章的篇幅很短，但精简的叙述了**Alphastar**（即星际争霸Agent）的运行原理，文章从演化算法的角度出发叙述了**演化计算**在Alphastar中的应用：Lamarckian evolution极大程度提高了网络训练的异步性和分布式性能；Competitive co-evolutionary algorithms用以协同演化population；Quality Diversity的方法来提高网络的全局优化型  

---
[8]Bouzy B, Rimbaud A, Ventos V. **Recursive Monte Carlo Search for Bridge Card Play**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 229-236.[[pdf](https://ieee-cog.org/2020/papers/paper_82.pdf)]  
关键字：_蒙特卡洛搜索, 非完整信息, 桥牌, 卡牌类游戏._  

本文叙述的**递归蒙特卡洛方法**对如今的卡牌类游戏有很大的借鉴作用，在**脱离了human-knowledge**的同时实现了**在线学习**的方法，而且**对代码的改动甚少**，虽然这种提升是**以运算时间为代价**，但其**泛化性**意义非凡，这种思想可以进一步推广到蒙特卡洛搜索树，演化算法等在线算法中，相信其时间消耗的特点可以进一步通过神经网络优化。对蒙特卡洛方法感兴趣的小伙伴们一定不能错过。  

---
[9]Soemers D J N J, Piette E, Stephenson M, et al. **Manipulating the Distributions of Experience used for Self-Play Learning in Expert Iteration**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 245-252.[[pdf](https://arxiv.org/pdf/2006.00283)]  
关键字：_强化学习, 自我学习_  

文章提出了一种**基于MCTS**的**自我学习**改进，在**ExpertIteration（ExIt）专家迭代**的基础上提出了三种改进措施，使得agent在**迭代早期**对比ExIt有巨大提升，这种提升在后期有所减弱，但高于平均水平。这三种改进方式的篇幅不长，作者花了很大文墨在**ExIt、IS（Importance Sampling）、WIS（Weighted Importance Sampling）**上，在此基础上理解文章的内容并不困难，文章的**研究方向高度贴合目前off-policy强化学习的研究方向**，而且文章中提出的**实验方法值得借鉴**。  

---
[10]Rasmussen, Carl Edward, and Malte Kuss. "**Gaussian Processes in Reinforcement Learning**." In NIPS, vol. 4, p. 1. 2003.[[pdf](https://papers.nips.cc/paper/2003/file/7993e11204b215b27694b6f139e34ce8-Paper.pdf)]  
关键字：_高斯过程，强化学习_  

这篇论文主要提及了**高斯过程在强化学习中的实现**，并没有涉及深度神经网络，**需要比较良好的概率论和线性代数基础**才能读懂。文中提到的**使用高斯过程去拟合状态价值函数**的方法还是很值得一看的，同时也对经典的**山路车问题**做了比较详细的描述   


---
[11]Goumiri, Imene R., Benjamin W. Priest, and Michael D. Schneider. "**Reinforcement Learning via Gaussian Processes with Neural Network Dual Kernels.**" In 2020 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2004.05198.pdf)]      
关键字：_高斯过程，强化学习，深度神经网络_  

这篇paper可以看成是上一篇paper的延伸版，在利用高斯过程在预采样的状态值初始化动态系统变量与价值函数时采取了更高的维度和较少的点。也对不同的核函数**CK，NTK**进行了分析，不过对核函数的应用这一块并没很看懂，第二部分的概率论也一度让我很崩溃，但是到了第三部分开始会更加流畅。最重要的思想个人感觉还是**利用高斯过程生成的状态会比0或完全随机来的更有效率**    

---
[12]Kantharaju, Pavan, and Santiago Ontañón. "**Discovering meaningful labelings for RTS game replays via replay embeddings.**" In 2020 IEEE Conference on Games (CoG), pp. 160-167. IEEE, 2020.  
关键字：_实时策略类游戏, Deep Learning, Unsupervised Learning_  

改论文叙述了一种无监督学习方式自动给replay中的数据进行标注，作者提出了一种Replay Encode Module(REM)来将Replay的数据转化为n维的numerical vector,后续采用K-medoids方法对生成的feature做标签。该方法需要提供Gamestate的representation与动作的字符串，字符串通过Word2Vec与BiLSTM生成全序列动作的数字representation，与gamestate串联后进过2个BiLSTM与FN生成与输入维度匹配的numerical vector。但该方法的缺点在于目前大多数的3D游戏很难提供准确的GameState，学习的输入并非来自录像，而是游戏日志，需要提供具体的动作，而且自动生成的标签也需要研究者去解读其意义。  

---
[13]Schulman J, Wolski F, Dhariwal P, et al. **Proximal policy optimization algorithms**[J]. arXiv preprint arXiv:1707.06347, 2017.[[pdf](https://arxiv.org/pdf/1707.06347)]  
关键字：_PPO2,强化学习_  

也是大名鼎鼎的PPO算法，基础的损失函数改进支持off-policy的强化学习，并使其性能提升巨大，目前该算法已经是openAI的baseline算法,本文是PPO2。  
看完原文之后推荐看知乎大神写的解释https://zhuanlan.zhihu.com/p/66302483  

---
[14]Yan S, Yingfeng C, Yujing H, et al. **Exploring Unknown States with Action Balance**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 184-191.  
关键字：_深度强化学习; 探索; 动作平衡, UCB_[[pdf](https://arxiv.org/pdf/2003.04518.pdf)]  

一篇出自网易伏羲lab的高质量文章，本文强调了**探索**问题，在RND（**Random-network-distillation**用于解决游戏状态探索问题的神经网络算法）基础上提出了**动作探索奖励**，很好的平衡了开发与探索，并且实验的结果显示了其优越性，文章通俗易懂，如果即使不了解RND也可以在本文中得到一个清晰的解释，同时对**动作如何编码和输入神经网络**本文也提出了一种易懂的编码方式，可以进一步拓展到连续性动作编码中。  

---
[15]Bravi, Ivan, and Simon M. Lucas. "**Rinascimento: using event-value functions for playing Splendor**." In 2020 IEEE Conference on Games (CoG), pp. 283-290. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2006.05894)]  
关键字：_通用算法, 事件价值函数, 超参数优化_  
在游戏中我们往往容易遇到**奖励函数稀疏**的情况，这种情况下近些年的做法是鼓励agent进行explore以发现未探索到的空间，而本文则提出了一种**事件价值函数**，在状态的变化中加入游戏事件的触发作为探索的奖励，文中通过实验证明了这种方法的**鲁棒性**和**应对噪声的稳定性**，并定义了**如何设计一个事件价值函数**，**对不同复杂度的事件的性能与计算资源进行比较**。相信这种事件奖励机制能够作为稀疏奖励的解决方案之一。  

---
[16]Gray, Robert C., Jichen Zhu, and Santiago Ontañón. "**Regression Oracles and Exploration Strategies for Short-Horizon Multi-Armed Bandits.**" In 2020 IEEE Conference on Games (CoG), pp. 312-319. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2102.05263.pdf)]  
关键字：_多臂老虎机, 玩家建模, 机器学习, 线性回归, 强化学习, 基础算法_  

文章提出了**多臂老虎机问题在短期探索内新型解决方式**，在传统上我们一般认为UCB1是解决此类问题的最佳算法，但是文章基于现实世界的大多数情况对该问题做出了不同的假设，即认为**各个老虎臂之间是有相关性的**，**探索次数应该是有限的短期的**，且**现在的状态是受之前状态影响的**，因此该问题在一定程度上贴近了强化学习问题。文章提出了两种该类问题的模型，以及三种选择加强，分别是取消UCB1常数项C的**UCBT公式**以及**结合了线性回归的$\epsilon-greedy$以及$\epsilon-decreasing$算法**，尽管在理论中如果探索次数足够长，所有的探索算法的平均奖励应该会收敛至相同水平，但在短期探索内，**文中提出的算法均超越了UCB1**。强烈推荐学习。  

---
[17]Gaina, Raluca D., Diego Perez-Liebana, Simon M. Lucas, Chiara F. Sironi, and Mark HM Winands. "**Self-adaptive rolling horizon evolutionary algorithms for general video game playing.**" In 2020 IEEE Conference on Games (CoG), pp. 367-374. IEEE, 2020. [[pdf](https://ieee-cog.org/2020/papers/paper_137.pdf)]  
关键字：_RHEA,在线学习，超参数自学习，调整器设计_   

文章在RHEA（Rolling Horizon Evolutionary algorithms）的基础上对其进行改动，原先该算法尽管已经具有强大的泛化能力，但其超参数例如突变的方式是在其学习过程中不可改变的，往往需要实验者大量实验后手动选择，文章对这种情况做出了算法改动，**使算法在评估过程中可以进行参数改动**的评估，并利用新产生的后代之间的fitness差值作为变动参数的新score。并就在这个基础上**提出了五种参数调整器用于参与RHEA的参数选择过程**。文中在18种GVGAI games上测试了这些调参器，并由此**得出了一些有趣的RHEA策略分析结果**，例如mutation的方法和概率的选择。该方法的提出也一定程度上顺应了AI自调参的设计理念，非常推荐对EA感兴趣的朋友去阅读。  

---
[18]Perez-Liebana, Diego, Muhammad Sajid Alam, and Raluca D. Gaina. "**Rolling Horizon NEAT for General Video Game Playing.**" In 2020 IEEE Conference on Games (CoG), pp. 375-382. IEEE, 2020.[[pdf](https://arxiv.org/abs/2005.06764)][[code](https://github.com/GAIGResearch/rhNEAT/)]  
关键字：_神经网络，EA，拓补结构改变，RHEA_  

NeuroEvolution of Augmenting Topologies(NEAT)是**目前EA在神经网络上使用**的一种方法，即**通过EA的方式来改变NN的权重以及拓补结构**。文章将这种方法**与RHEA结合**，由此产生了新的**在线学习方法rhNEAT**，在rhNEAT中每一个individual的gene表示NN的encoding，即权重和连接方式，其突变方式采用了NEAT中定义的突变方式，包括**NN拓补结构，权重的改变**。即rhNETA包含了两重演化，包括节点网络以及外部个体之间的演化。在GVGAI测试的实验结果表明该方法在**应对复杂游戏特征时（例如稀疏奖励，欺诈奖励）具有比简单的RHEA或MCTS更具优势**，但其**总体胜率并无明显优势**。  

---
[19]Justesen, Niels, Miguel González-Duque, Daniel Cabarcas, Jean-Baptiste Mouret, and Sebastian Risi. "**Learning a behavioral repertoire from demonstrations.**" In 2020 IEEE Conference on Games (CoG), pp. 383-390. IEEE, 2020.[[pdf](https://arxiv.org/abs/1907.03046)]  
关键字:_星际争霸2, 模仿学习, 在线调整_  

文章对模仿学习做出了一种简单的加强，即**在输入端另外添加了n个输入node输入behavior feature**，并且利用t-distributed Stochastic Neighbor Embedding(t-SNE)对设定的behavior feature做降维处理。由此创建**可控制的不同玩法风格的agent**，并**与简单的IL agent相比具有明显的胜率优势**。  

---
[20]Balla, Martin, Simon M. Lucas, and Diego Perez-Liebana. "**Evaluating Generalisation in General Video Game Playing.**" In 2020 IEEE Conference on Games (CoG), pp. 423-430. IEEE, 2020.[[pdf](https://arxiv.org/abs/2005.11247)]  
关键字：_深度强化学习，泛化，GVGAI_  

文章研究在**GVGAI环境下DRL agent的泛化性研究**，对比了A2C与A3C，文章采用了三种Agent来测试GVGAI，分别是**A2C,GAP,PopArt**。在各类游戏中使用了单一难度或两种难度的关卡进行训练，用以测试在不同难度的关卡下agent的表现。分析可以得出DRL agent的一些泛化性特点以及不同训练数据对其的支撑。  

---
[21]Pfau, Johannes, Antonios Liapis, Georg Volkmar, Georgios N. Yannakakis, and Rainer Malaka. "**Dungeons & replicants: automated game balancing via deep player behavior modeling.**" In 2020 IEEE Conference on Games (CoG), pp. 431-438. IEEE, 2020.[[pdf](http://antoniosliapis.com/papers/dungeons_and_replicants_automated_game_balancing_via_deep_player_behavior_modeling.pdf)]  
关键字：_自动游戏测试, 平衡化, 深度学习, 生成性用户模型, 模仿学习, video games_  

文章主要提出了一种**玩家模型**，**根据玩家之前的释放技能与敌我状态来预测下一个动作模型**，实验场景**基于Aion永恒之塔**，数据由两百多位各类游戏职业玩家的6个月游戏数据为代表。根据该方法来检测战斗中这类技能组合的概率。同时提出了玩家熟练度评估函数。并由这种**玩家模型，在1对1的大量场景中进行agents之间对战**，使用玩家熟练度评估函数来得到各个职业的评分，以此来调整更新的方向。确保一定的游戏平衡性。  

---
[22]Pleines, Marco, Jenia Jitsev, Mike Preuss, and Frank Zimmer. "**Obstacle Tower Without Human Demonstrations: How Far a Deep Feed-Forward Network Goes with Reinforcement Learning.**" In 2020 IEEE Conference on Games (CoG), pp. 447-454. IEEE, 2020.[[pdf](https://arxiv.org/abs/2004.00567)]  
关键字:_深度强化学习, 3D游戏, 泛化性实验_  

在本文中，一种**无人类知识的深度前馈网络被应用于3D游戏的测试当中**(OB,该游戏每年都会举办agent比赛来测试泛化性)，文章很好的叙述了在3D游戏中应用DRL的可能性，并提出了**易于复现的简单前馈网络**，且**对连续的多动作分支做出了很好的示范**，但是网络存在进一步调整的空间，例如引入LSTM等记忆单元来提高agent的动作合理性，增强游戏状态的输入等。结果证明agent具有一定的泛化性和复杂动作实现可能性，但其对于游戏状态仍然不够敏感，只具有短期的记忆能力。  

---
[23]Kanervisto, Anssi, Christian Scheller, and Ville Hautamäki. "**Action space shaping in deep reinforcement learning.**" In 2020 IEEE Conference on Games (CoG), pp. 479-486. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2004.00980.pdf)]  
关键字：_视频游戏, 强化学习, 深度学习, 动作空间, 重塑_  

文章探索了**强化学习的动作空间定义方法**，探索了对于**连续动作，多动作分支，多离散动作的处理方法与实验数据对比**，文章研究的方法如下：  
> 1. Remove actions, 移除不必要的动作，来减少动作的选择  
> 2. Discretize continuous actions， 将连续的空间离散化，例如鼠标的移动等  
> 3. Convert multi-discrete actions to discrete， 将多个离散动作分支利用组合的方式简化到单个空间  

实验从数据上验证了以上离散方法的鲁棒性，更进一步的研究方向是在强化学习的过程中自动减少离散动作空间。   

---
[24]Mouret, Jean-Baptiste, and Jeff Clune. "**Illuminating search spaces by mapping elites.**" arXiv preprint arXiv:1504.04909 (2015).[[pdf](https://arxiv.org/pdf/1504.04909.pdf)]  
关键字：_基础算法，照明算法，MAP-elites，高维度，抽象低维空间，EA_  

本文是演化计算领域一篇**非常经典**的文章，定义了**MAP-Elites**算法，该算法**吸收了EA的演化特征**，初始随机生成高维的参数空间序列，并**将该高维空间的整体序列投射到低维度的特征空间**，不同序列可以投射到相同的特征空间点，每个特征空间点使用最高的高维空间fitness值。该方法的**设计相当简单**，但**其性能和精确度与vanilla EA比有巨大的优势**。  


---
[25]Daochen Zha, Jingru Xie, et al. "**Mastering DouDizhu with Self-Play Deep Reinforcement Learning.**" ICML 2021. [[pdf](https://arxiv.org/pdf/2106.06135.pdf)]  
关键字：_合作博弈，蒙特卡洛，斗地主_  

实验结果表明**DouZero比之前所有斗地主AI都要强，并且高于人类平均水平**。相较于之前的AI针对斗地主的难点做出各种trick，本文使用神经网络以及并行演员机制加强传统MC方法得到DMC，此方法可以说一力降十会，颇有种大道至简的感觉。MC方法不被看好主要有两点1.需要完整episode（必须到终点）。 2.方差较大。 对于斗地主来说第一点不是问题，针对第二点作者使用多进程采样来弥补，**加强后的MC方法比当前流行的强化学习算法效果要好**。这也是作者想表达的思想：简单的方法在特定的任务上可以取得很好的效果。

------
| | 简述 |
| ----------- | ----------- |
|paper| [26] Baier, Hendrik, and Michael Kaisers. "**Guiding Multiplayer MCTS by Focusing on Yourself.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. |
|获取地址| [[Semantic Scholar](https://www.semanticscholar.org/paper/Guiding-Multiplayer-MCTS-by-Focusing-on-Yourself-Baier-Kaisers/0ca2889ee555b6070db40a7401f6b5be4bdd51bb)]|
|分类/解决了什么问题|MCTS, 多对手, 抽象对手模型, 渐进式拓宽搜索, 搜索更promising的区域|
|相关工作|Paranoid search, Best-Reply Search (BRS) |
|性质/优势与缺点| 1. 多对手环境下具有达到更深搜索节点的能力 <br/> 2. 在计算资源无穷条件下向MiniMax搜索收敛 <br/> 3. 搜索时更关注自身节点|
|主要实现方法（核心思想）|1. **渐进式扩宽**： 在初始给定数量的iteration后封锁绝大多数搜索分支，再根据访问次数去逐渐解封搜索分支 <br/> 2.**抽象对手模型**： 利用MCTS的历史对手选择以及分数来更新玩家自身前后做出相同选择的抽象对手模型分数值，由此来加剧树搜索的深度|
|实验环境简述|tick时间为250ms，实验在不同玩家数量的中国跳棋，Rolit，Focus等3个游戏环境中对比胜率|
|实验比较对象|Paranoid search, Best-Reply Search (BRS)，自身组件的消融实验|
|                          | 简述 （[详解在这里](https://zhuanlan.zhihu.com/p/482189374)） |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [27]Enmin Zhao#, Renye Yan#, Jinqiu Li, Kai Li, Junliang Xing*. **High-Performance Artificial Intelligence for Heads-Up No-Limit Poker via End-to-End Reinforcement Learning**. In AAAI 2022. |
| 获取地址                 | [预发表版](https://aaai-2022.virtualchair.net/poster_aaai2268) |
| 分类/解决了什么问题      | 之前提出的德扑AI基本都是用CFR算法，这篇文章用强化学习的方法实现AI，性能好的同时所需资源也少 |
| 相关工作                 | DeepStack、Libratus和Rebel                                   |
| 性质/优势与缺点          | 第一个通过强化学习方法实现达到职业水平的德扑AI。超参数比较多。 |
| 主要实现方法（核心思想） | 卡牌和动作输入分开，改进loss的PPO-Clip，提出k-best选择模型的方法 |
| 实验环境简述             | 消融实验，与之前的各种编码方式，loss设计，和模型选择方式进行对比。后面直接与德扑AI和职业玩家进行实战。 |
| 实验比较对象             | Slumbot：开源的德扑AI， OpenStack：作者复现DeepStack的版本，和职业玩家 |



# 游戏测试  

> 近年来游戏领域不断涌现了使用AI来替代游戏测试者的文章，该方向着重强调利用AI有目的性的更新，寻找游戏bug等测试性工作。  

[1]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "**Enhancing the monte carlo tree search algorithm for video game testing.**" In 2020 IEEE Conference on Games (CoG), pp. 25-32. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_26.pdf)]  
关键字：_游戏测试，蒙特卡洛树搜索_  

通篇论文读下来绝对是酣畅淋漓，里面提及了多种**MCTS**的加强方法，并且新颖的将该方法用于**bug检测**上，该份应用具有更多的商业价值，但测试平台是GVGAI，因此如何推广利用AI进行bug检测到现代游戏中值得进一步的探索和开发。  

---
[2]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "**Automated video game testing using synthetic and human-like agents**." IEEE Transactions on Games (2019). 
关键字：_自动游戏测试，蒙特卡洛树搜索，强化学习，逆强化学习_  

因为在读上一篇文章时，里面的一些算法没有十分详尽的描写，我去读了一趟原作者在2019年发表的原始方法。因为内容十分详实，我花了三天才陆陆续续读完这一篇paper。对于想了解如何**利用AI进行游戏测试，寻找bug**的朋友们，这篇paper绝对是**不可错过的精品**。文章定义了**humanlike**和**Synthetic**目标和agent，定义了需要**输入的特征向量**，该文章实现了2D情况下的bug调试，文章的末尾也提及了后续的研究也将涉及到3D游戏的普及。  

---
[3]Hernandez D, Gbadamosi C T T, Goodman J, et al. **Metagame Autobalancing for Competitive Multiplayer Games**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 275-282.[[pdf](https://eprints.whiterose.ac.uk/162107/1/Autobalancing_CoG_paper_3_.pdf)]  
关键字：_游戏更新，自动化平衡，AI测试，多人游戏_  
本文提出了一种基于希望设计的**抽象目标**（例如胜率，策略）来**自动更新符合预期目标的游戏参数系统**，文章采用了大量利用AI进行游戏比赛的方法来测试参数并以此来逼近更新目标，这应该是目前第一个提出游戏自动化平衡的文章，文中定义的系统虽然有**测试环境简单，时间消耗过大，黑盒子过程的特点**，但作为游戏自动化平衡更新测试的雏形，相信工业界和学术界都会在此基础上涌出更优秀的作品。  

---
[4]Pfau, Johannes, Antonios Liapis, Georg Volkmar, Georgios N. Yannakakis, and Rainer Malaka. "**Dungeons & replicants: automated game balancing via deep player behavior modeling.**" In 2020 IEEE Conference on Games (CoG), pp. 431-438. IEEE, 2020.[[pdf](http://antoniosliapis.com/papers/dungeons_and_replicants_automated_game_balancing_via_deep_player_behavior_modeling.pdf)]  
关键字：_自动游戏测试, 平衡化, 深度学习, 生成性用户模型, 模仿学习, video games_  

文章主要提出了一种**玩家模型**，**根据玩家之前的释放技能与敌我状态来预测下一个动作模型**，实验场景**基于Aion永恒之塔**，数据由两百多位各类游戏职业玩家的6个月游戏数据为代表。根据该方法来检测战斗中这类技能组合的概率。同时提出了玩家熟练度评估函数。并由这种**玩家模型，在1对1的大量场景中进行agents之间对战**，使用玩家熟练度评估函数来得到各个职业的评分，以此来调整更新的方向。确保一定的游戏平衡性。  

---
# 路径规划  

> 路径规划问题是游戏AI领域重要的分支，因为路径规划问题直接映射大量的现实问题，例如交通问题，无人驾驶路线规划等。同时该问题也可以视为战斗型AI的子集  
> 在该领域，经典的基础算法为Dijkstra、A*、以及熟知的强化学习  

[1]Shoham, Yaron, and Jonathan Schaeffer. "**The FESS algorithm: A feature based approach to single-agent search.**" In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.  
关键字：_启发式搜索, 单智能体, 路径规划, 推箱子_  

这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  

---
[2]Von Moll A, Androulakakis P, Fuchs Z, et al. **Evolutionary Design of Cooperative Predation Strategies**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 176-183.[[pdf](https://ieee-cog.org/2020/papers/paper_65.pdf)]  
关键字：_演化算法，追捕场景_  

本篇论文提出了在群体追捕场景中一种基于**演化算法**的轻量的agent动作设计方法，相对而言该篇论文里的群体追捕情况的应用场景比较理想，即使是在游戏条件中，实验的场景依然忽略了障碍物和3d的高度。**不太推荐没有多对多追捕场景实际需求的朋友去阅读**，该篇文章中引入了追捕者和猎物两种群体，其对猎物的动作设计采用了**鸟群算法**，重点的突破在于对追捕者的设计上采用**去中心化**的设计，即个体的动作是独立的，不依赖于另一个追捕者的输出，这可以提升特定场景下追捕者协同玩家的效率。同时作者对EA的使用方法也很有意思，**抽离了时间对游戏状态的影响**，采用固定多样本初始化非仿真模拟的情况去输出fitness值，这点理论上可以进一步改进，但因为演化的是固定的策略而非固定动作，最后的泛化结果竟然还不错。总体上而言，该篇论文的针对场景比较narrow，有需要的朋友还是值得借鉴。  

---
[3]Yan S, Yingfeng C, Yujing H, et al. **Exploring Unknown States with Action Balance**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 184-191.  
关键字：_深度强化学习; 探索; 动作平衡, UCB_[[pdf](https://arxiv.org/pdf/2003.04518.pdf)]  

一篇出自网易伏羲lab的高质量文章，本文强调了**探索**问题，在RND（**Random-network-distillation**用于解决游戏状态探索问题的神经网络算法）基础上提出了**动作探索奖励**，很好的平衡了开发与探索，并且实验的结果显示了其优越性，文章通俗易懂，如果即使不了解RND也可以在本文中得到一个清晰的解释，同时对**动作如何编码和输入神经网络**本文也提出了一种易懂的编码方式，可以进一步拓展到连续性动作编码中。  

---
[4]K. Czechowski, T. Odrzygóźdź, M. Zbysiński, M. Zawalski, K. Olejnik, Y. Wu, Ł. Kuciński, and P. Miłoś, “**Subgoal search for complex reasoning tasks**,” arXiv.org, 25-Aug-2021. [[pdf](https://arxiv.org/abs/2108.11204)].  
关键字:_次级目标, 推理, 路径规划，增强学习_

文章基于人类在完成最终目标前会先达成数个小目标的思考模式，开发出了一个名为k-th step ahead subgoal（KSubS）的方法。用次级目标可以有效减少search space，引出高层级检索图表，提高检索效率。

该方法有四个元件: 规划器，次级目标生成器，低层级政策，价值函数。
* 规划器：本文实施了了MCTS以及BestFS两种方法。此元件用于检索由次级目标引出的路径图表。
* 次级目标生成器：基于transformer的自回归(AutoRegressive)模型，经过使用专家级数据的被监督学习，可以产生数个距离当前state k-step远的次级目标。
* 低层级政策：用于生成从当前state到次级目标的行为序列。如果次级目标不可到达，会返还空的行为序列。此元件用于修剪生成的次级目标集合。
* 价值函数：给予每一个state一个价值。此价值基于该state距离解答(solution)的距离。

KSub与MCTS或BestFS的混合应用在Sokoban，魔方以及Inequality Benchmark for Theorem Proving中展现出比明显高于MCTS或BestFS单独应用的成功率。

然而，该方法在使用上有数个制约，其结果的质量会受制于训练的数据的质量以及在生成次级目标后，state space的质量。

---
[5]Bulitko, Vadim. "**Evolving Initial Heuristic Functions for Agent-Centered Heuristic Search.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[IEEE xplore](https://ieeexplore.ieee.org/document/9231637)]  
关键字：_演化计算，启发式函数演化，寻路_  

本文对A*等寻路算法中使用的**启发式函数**进行了**演化实验**，传统意义上，曼哈顿距离，欧几里何距离等简单的启发式函数被广泛的应用在寻路系统中，但由于地图的变化，其**启发式搜索的函数值并不一定是最优函数**，因此在不同的地图下实时寻路系统往往会存在一种更优的启发式函数，本文使用了基础的LRTA *作为检验启发式函数的实时寻路算法来检测启发式函数的平均耗时。并**将启发式函数的运算操作抽象成了语法树**，来利用演化算法向最优化发展。  

---


# 前向模型  
> 在研究游戏AI的过程中我们往往会用到前向模型（FM），即根据目前的游戏状态去仿真未来的游戏状态，这种机制对于基于模型的AI方法例如RHEA，MCTS是至关重要的，而FM往往是不可得的，因此许多工业界的研究者转向使用基于像素的深度强化学习绕开FM。但即便如此FM对于我们比较测试以及设计agents都提供了巨大的便利，在前向模型不可得的情况下，如何学习建立前向模型也成为了目标  

[1]Bamford, Chris, and Simon M. Lucas. "**Neural Game Engine: Accurate learning of generalizable forward models from pixels.**" In 2020 IEEE Conference on Games (CoG), pp. 81-88. IEEE, 2020.  
关键字：_Forword Model,深度强化学习_  

这篇是出自QMUL的paper，有关于**forward model(FM)**的一种方法，forward model是游戏AI中一种重要的模型，对其输入目前的**游戏状态representation**以及即将**执行的动作**，它将**返回预估的下一个游戏状态**，这种游戏状态仿真是几乎是所有agent必备的。这篇paper提出了一种**基于pixels的FM**，即输入游戏的图像与动作，输出下一阶段的图像，不过本文的局限性在于，**这种方法模拟的FM只适用于2D的网格类游戏**。通过**结合深度强化学习以及神经GPU**的方法，该FM模型在通用性与准确性上得到了很好的效果。对于已经了解FM并想进一步探索FM的朋友，这篇paper不失为一篇好文章~  

---
[2]Lucas, Simon M., Alexander Dockhorn, Vanessa Volz, Chris Bamford, Raluca D. Gaina, Ivan Bravi, Diego Perez-Liebana, Sanaz Mostaghim, and Rudolf Kruse. "**A local approach to forward model learning: Results on the game of life game.**" In 2019 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2019.[[pdf](https://arxiv.org/pdf/1903.12508)]    
关键字：_前向模型，局部前向模型，随机森林，演化算法_   
文章提及了一种局部前向模型的设计方法，聚焦在3X3的grid内实现了对未来状态的准确预测，尽管在复杂游戏中的实验结果不够满意，但是它容易泛化和方便训练的特征对是我们所期待看到的，对于实验的结果我们可以推广3X3至5X5来进一步实验，这种方法有一种好处在于尽管对未来的全局预测是不准确的，但是相较于全随机的预测，RHEA的性能提升了80%，内在的联系是尽管其评估的分数是不准确的，但是其评估的排名是有意义的，能作为一种优化输出的方法。  

---
[3]Ovalle, Alvaro, and Simon M. Lucas. "**Bootstrapped model learning and error correction for planning with uncertainty in model-based RL.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[pdf](https://arxiv.org/abs/2004.07155)]  
关键字：_Forward Model learning, RHEA, Multi-heading, Error correction, Bootstrapping_  

文章提出了一种前向模型学习方法，创新性的使用了bootstrapped的方法，利用ensemble来提高了学习的FM的准确性，且假设学习的FM一定存在错误，着重强调纠错机制，即产生的输出不满足约束条件时，可以根据ensemble来纠错，另外文章为了防止过拟合加入了Randomized Prior Function(随机先验函数)。实验结果证明该方法在应对随机变量上相较于无纠错机制的模型有明显的优势。  

---
# 博弈论  
> 博弈论（game theory）往往在现代决策中扮演很重要的角色，也是现代哲学的一个分支，游戏AI的领域同样有学者研究如何利用AI去做出博弈论中的经典决策  

### **以下是一些有趣的知识：**  
囚徒困境：  
> 假设有两个即将坐牢的兄弟，两个人被分开秘密审讯，每个人有两个选项，保全伙伴或是出卖伙伴。  
> 如果两人都选择保全伙伴，两个人都能减刑3年；  
> 如果两人都选择出卖伙伴，两个人都能减刑1年；  
> 如果一人都选择出卖，一人选择做好人，做好人的将不加不减，做坏人的可以减刑5年；  
> 人性的考验中，你该如何选择（滑稽脸）  

---
[1]Greenwood, Garrison W., and Daniel Ashlock. "**Monte Carlo Tree Search Strategies in 2-Player Iterated Prisoner Dilemma Games.**" In 2020 IEEE Conference on Games (CoG), pp. 89-95. IEEE, 2020.  
关键字：_囚徒困境,MCTS,博弈论_  

不得不说游戏AI的领域可以遇见许多有趣的问题，该篇论文讨论了利用**MCTS**去解决**囚徒困境**的方法，由于囚徒困境实际反映了许多现实中的决策问题，在**博弈论**上也是极为经典的问题，该篇研究实际对AI决策有较大的参考价值。对于学习者而言，这篇文章也可以揭示MCTS决策方向的应用，其算法也较易实现，可以作为实践例子。  

---



|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [2]Heinrich, Lanctot, Silver. "**Fictitious self-play in extensive-form games.**" ICML, 2015. |
| 获取地址                 | [Citeseer](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.708.5254&rep=rep1&type=pdf) |
| 分类/解决了什么问题      | 提出两个fictitious play(fp)的变种方法将其引用到扩展式博弈上。 |
| 相关工作/参考资料        | [blog讲解](https://towardsdatascience.com/fictitious-self-play-30b76e30ec6a) |
| 性质/优势与缺点          | XFP缺陷明显，FSP显然更值得研究，所以有了下面[3]这篇文章。    |
| 主要实现方法（核心思想） | 1. **Extensive-Form Fictitious Play (XFP)**： 基于当前策略和最佳策略迭代跟新策略，收敛有理论保证。缺点是计算需要遍历所有状态。 <br/> 2.**Fictitious Self Play (FSP)**： 引入机器学习，使用RL逼近最佳策略，SL逼近平均策略。基于采样，收敛还是个open problem。 |
| 实验环境简述             | 与德扑类似但问题规模较小的Leduc Hold’em和River poker         |
| 实验比较对象             | XFP与FSP                                                     |

---

|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [3]Heinrich, Silver. "**Deep Reinforcement Learning from Self-Play in Imperfect-Information Games.**" 2016，arxiv引用200+，二作是AlphaGo作者 |
| 获取地址                 | [pdf](https://arxiv.org/pdf/1603.01121)                      |
| 分类/解决了什么问题      | 在Fictitious Self Play (FSP)的基础上引入神经网络加了两个trick实现端到端的训练 |
| 相关工作                 | [blog讲解](https://towardsdatascience.com/neural-fictitious-self-play-800612b4a53f) |
| 性质/优势与缺点          | 第一个用强化学习端到端实现求解NE的方法。                     |
| 主要实现方法（核心思想） | 采样过程的策略以概率形式从平均策略和最佳策略中选择，所有采样数据放$M_{rl}$，只有最佳策略采样数据放$M_{sl}$然后迭代更新。 |
| 实验环境简述             | Leduc Hold’em和Limit Texas Hold’em                           |
| 实验比较对象             | NFSP，去掉trick的NFSP，DQN                                   |

|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [4]Huale Lia , Xuan Wang, et al. "**RLCFR: Minimize Counterfactual Regret by Deep Reinforcement Learning**" 2020，哈工大的工作 |
| 获取地址                 | [pdf](https://arxiv.org/abs/2009.06373)                      |
| 分类/解决了什么问题      | 尝试将RL与CFR结合起来，增强CFR的泛化能力（其实CFR也算是一种RL方法，但这里是将环境看成MDP，将CFR当成一种action选择） |
| 相关工作                 | CFR及相关扩展方法                                            |
| 性质/优势与缺点          | 第一次见到尝试将RL与CFR结合起来的方法，直接将CFR套在MDP框架下，实验表明在扑克游戏上泛化能力比以往的都要强。 |
| 主要实现方法（核心思想） | 将CFR放到RL框架下，用DQN进行训练。其中Action为七种CFR及扩展方法，Station的输出为当前策略的遗憾值，agent的输入为最近三次迭代的遗憾值，Reward由可利用度得到。 |
| 实验环境简述             | 三种简化版的德扑游戏：Kuhn，Leduc ，Royal                    |
| 实验比较对象             | 四种方法： CFR，LCFR，DCFR，ECFR                             |

