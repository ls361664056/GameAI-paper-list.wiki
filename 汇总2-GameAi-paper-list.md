# GAMEAI学习paper清单推荐和记录,不断更新，欢迎交流  
## Ps：顺序不重要，可以从中随意浏览，关键字是自己翻译的，有不准确的地方见谅    
### mail adress：Yexin_jinqiangyutaisui@outlook.com  
---
[31]Hernandez D, Gbadamosi C T T, Goodman J, et al. **Metagame Autobalancing for Competitive Multiplayer Games**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 275-282.[[pdf](https://eprints.whiterose.ac.uk/162107/1/Autobalancing_CoG_paper_3_.pdf)]  
关键字：_游戏更新，自动化平衡，AI测试，多人游戏_   

本文提出了一种基于希望设计的**抽象目标**（例如胜率，策略）来**自动更新符合预期目标的游戏参数系统**，文章采用了大量利用AI进行游戏比赛的方法来测试参数并以此来逼近更新目标，这应该是目前第一个提出游戏自动化平衡的文章，文中定义的系统虽然有**测试环境简单，时间消耗过大，黑盒子过程的特点**，但作为游戏自动化平衡更新测试的雏形，相信工业界和学术界都会在此基础上涌出更优秀的作品。  

---
[32]Lucas, Simon M., Alexander Dockhorn, Vanessa Volz, Chris Bamford, Raluca D. Gaina, Ivan Bravi, Diego Perez-Liebana, Sanaz Mostaghim, and Rudolf Kruse. "**A local approach to forward model learning: Results on the game of life game.**" In 2019 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2019.[[pdf](https://arxiv.org/pdf/1903.12508)]    
关键字：_前向模型，局部前向模型，随机森林，演化算法_   

文章提及了一种局部前向模型的设计方法，聚焦在3X3的grid内实现了对未来状态的准确预测，尽管在复杂游戏中的实验结果不够满意，但是它容易泛化和方便训练的特征对是我们所期待看到的，对于实验的结果我们可以推广3X3至5X5来进一步实验，这种方法有一种好处在于尽管对未来的全局预测是不准确的，但是相较于全随机的预测，RHEA的性能提升了80%，内在的联系是尽管其评估的分数是不准确的，但是其评估的排名是有意义的，能作为一种优化输出的方法。  

---
[33]Bravi, Ivan, and Simon M. Lucas. "**Rinascimento: using event-value functions for playing Splendor**." In 2020 IEEE Conference on Games (CoG), pp. 283-290. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2006.05894)]  
关键字：_通用算法, 事件价值函数, 超参数优化_  

在游戏中我们往往容易遇到**奖励函数稀疏**的情况，这种情况下近些年的做法是鼓励agent进行explore以发现未探索到的空间，而本文则提出了一种**事件价值函数**，在状态的变化中加入游戏事件的触发作为探索的奖励，文中通过实验证明了这种方法的**鲁棒性**和**应对噪声的稳定性**，并定义了**如何设计一个事件价值函数**，**对不同复杂度的事件的性能与计算资源进行比较**。相信这种事件奖励机制能够作为稀疏奖励的解决方案之一。  

---
[34]Hauck, Eduardo, and Claus Aranha. "**Automatic Generation of Super Mario Levels via Graph Grammars.**" In 2020 IEEE Conference on Games (CoG), pp. 297-304. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_105.pdf)]  
关键字：_Procedural Content Generation, 图形语法，超级马里奥_  

文章提出了一种基于**图形语法的PCG算法**，成功应用于马里奥游戏，简单来说**输入人类制造的level**，**输出程序生成的levels**。在人类建立的level中，程序会采用均匀采样的方式在场景中采样设定数量的非空白地点来作为初始起点，在起点的基础上进行扩张，一旦两个扩张的区域即将重合，将生成概念连接点，基于这个概念生成一个图形pattern用于后面的generation。从实验的结果来看，生成的levels具备了**可玩性和稳定性**的特点。但该算法只考虑了模式之间的可到达性，没有考虑模式内的可到达性，因此也会生成无法穿越的场景。同时未考虑一些特殊的穿行技巧例如马里奥吞食蘑菇后可以破除坚硬石块等。该算法已**目前开源**，[传送门](https://github.com/ehauckdo/mario)    

---
[35]Gray, Robert C., Jichen Zhu, and Santiago Ontañón. "**Regression Oracles and Exploration Strategies for Short-Horizon Multi-Armed Bandits.**" In 2020 IEEE Conference on Games (CoG), pp. 312-319. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2102.05263.pdf)]  
关键字：_多臂老虎机, 玩家建模, 机器学习, 线性回归, 强化学习, 基础算法_  

文章提出了**多臂老虎机问题在短期探索内新型解决方式**，在传统上我们一般认为UCB1是解决此类问题的最佳算法，但是文章基于现实世界的大多数情况对该问题做出了不同的假设，即认为**各个老虎臂之间是有相关性的**，**探索次数应该是有限的短期的**，且**现在的状态是受之前状态影响的**，因此该问题在一定程度上贴近了强化学习问题。文章提出了两种该类问题的模型，以及三种选择加强，分别是取消UCB1常数项C的**UCBT公式**以及**结合了线性回归的$\epsilon-greedy$以及$\epsilon-decreasing$算法**，尽管在理论中如果探索次数足够长，所有的探索算法的平均奖励应该会收敛至相同水平，但在短期探索内，**文中提出的算法均超越了UCB1**。非常值得查看。  

---
[36]van Aanholt, Levi, and Rafael Bidarra. "**Declarative procedural generation of architecture with semantic architectural profiles.**" In 2020 IEEE Conference on Games (CoG), pp. 351-358. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_129.pdf)]  
关键字：_Procedural Content Generation, 建筑, 瓦片单元解决器_  

本文提出一种城市内3D建筑的**PCG**方法，通过对5X5X4的单元瓦片的组合，输入空间尺寸的定义，和标签的叙事表达，**该方法可以可控的有效的生成连通性的建筑空间**，通过瓦片集，连通域，与连通约束条件的定义方法构成shape集，在由shape进一步递归生成建筑模型。  

---
[37]Gaina, Raluca D., Diego Perez-Liebana, Simon M. Lucas, Chiara F. Sironi, and Mark HM Winands. "**Self-adaptive rolling horizon evolutionary algorithms for general video game playing.**" In 2020 IEEE Conference on Games (CoG), pp. 367-374. IEEE, 2020. [[pdf](https://ieee-cog.org/2020/papers/paper_137.pdf)]  
关键字：_RHEA,在线学习，超参数自学习，调整器设计_   

文章在RHEA（Rolling Horizon Evolutionary algorithms）的基础上对其进行改动，原先该算法尽管已经具有强大的泛化能力，但其超参数例如突变的方式是在其学习过程中不可改变的，往往需要实验者大量实验后手动选择，文章对这种情况做出了算法改动，**使算法在评估过程中可以进行参数改动**的评估，并利用新产生的后代之间的fitness差值作为变动参数的新score。并就在这个基础上**提出了五种参数调整器用于参与RHEA的参数选择过程**。文中在18种GVGAI games上测试了这些调参器，并由此**得出了一些有趣的RHEA策略分析结果**，例如mutation的方法和概率的选择。该方法的提出也一定程度上顺应了AI自调参的设计理念，非常推荐对EA感兴趣的朋友去阅读。  

---
[38]Moallem, Jonathan D., and William L. Raffe. "**A Review of Agency Architectures in Interactive Drama Systems.**" In 2020 IEEE Conference on Games (CoG). IEEE, 2020.[[pdf](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9231655)]

关键字：_交互剧情系统, 交互剧情, 智能体结构, 综述, 推进_

本文是一篇**综述**类型的文章。首先按照时间线，从90年代的故事剧情生成开始介绍，到后来的交互式剧情系统，再到后面的交互剧情中的智能体，讲述了该领域的**背景**，和一些专有名词的定义。然后介绍了交互式剧情系统的**分类**，按照作者对剧情推进控制的多少，将其分为中心式，去中心式和混合式，同时论述了不同方法的优缺点。

---
[39]Perez-Liebana, Diego, Muhammad Sajid Alam, and Raluca D. Gaina. "**Rolling Horizon NEAT for General Video Game Playing.**" In 2020 IEEE Conference on Games (CoG), pp. 375-382. IEEE, 2020.[[pdf](https://arxiv.org/abs/2005.06764)][[code](https://github.com/GAIGResearch/rhNEAT/)]  
关键字：_神经网络，EA，拓补结构改变，RHEA_  

NeuroEvolution of Augmenting Topologies(NEAT)是**目前EA在神经网络上使用**的一种方法，即**通过EA的方式来改变NN的权重以及拓补结构**。文章将这种方法**与RHEA结合**，由此产生了新的**在线学习方法rhNEAT**，在rhNEAT中每一个individual的gene表示NN的encoding，即权重和连接方式，其突变方式采用了NEAT中定义的突变方式，包括**NN拓补结构，权重的改变**。即rhNETA包含了两重演化，包括节点网络以及外部个体之间的演化。实验的结果表明该方法在**应对复杂游戏特征时（例如稀疏奖励，欺诈奖励）具有比简单的RHEA或MCTS更具优势**，但其**总体胜率并无明显优势**。  

---
[40]Justesen, Niels, Miguel González-Duque, Daniel Cabarcas, Jean-Baptiste Mouret, and Sebastian Risi. "**Learning a behavioral repertoire from demonstrations.**" In 2020 IEEE Conference on Games (CoG), pp. 383-390. IEEE, 2020.[[pdf](https://arxiv.org/abs/1907.03046)]  
关键字:_星际争霸2, 模仿学习, 在线调整_  

文章对模仿学习做出了一种简单的加强，即**在输入端另外添加了n个输入node输入behavior feature**，并且利用t-distributed Stochastic Neighbor Embedding(t-SNE)对设定的behavior feature做降维处理。由此创建**可控制的不同玩法风格的agent**，并**与简单的IL agent相比具有明显的胜率优势**。  

---
[41]Balla, Martin, Simon M. Lucas, and Diego Perez-Liebana. "**Evaluating Generalisation in General Video Game Playing.**" In 2020 IEEE Conference on Games (CoG), pp. 423-430. IEEE, 2020.[[pdf](https://arxiv.org/abs/2005.11247)]  
关键字：_深度强化学习，泛化，GVGAI_  

文章研究在**GVGAI环境下DRL agent的泛化性研究**，对比了A2C与A3C，文章采用了三种Agent来测试GVGAI，分别是**A2C,GAP,PopArt**。在各类游戏中使用了单一难度或两种难度的关卡进行训练，用以测试在不同难度的关卡下agent的表现。分析可以得出DRL agent的一些泛化性特点以及不同训练数据对其的支撑。  

---
[42]K. Czechowski, T. Odrzygóźdź, M. Zbysiński, M. Zawalski, K. Olejnik, Y. Wu, Ł. Kuciński, and P. Miłoś, “**Subgoal search for complex reasoning tasks**,” arXiv.org, 25-Aug-2021. [[pdf](https://arxiv.org/abs/2108.11204)].  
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
[43]Pfau, Johannes, Antonios Liapis, Georg Volkmar, Georgios N. Yannakakis, and Rainer Malaka. "**Dungeons & replicants: automated game balancing via deep player behavior modeling.**" In 2020 IEEE Conference on Games (CoG), pp. 431-438. IEEE, 2020.[[pdf](http://antoniosliapis.com/papers/dungeons_and_replicants_automated_game_balancing_via_deep_player_behavior_modeling.pdf)]  
关键字：_自动游戏测试, 平衡化, 深度学习, 生成性用户模型, 模仿学习, video games_  

文章主要提出了一种**玩家模型**，**根据玩家之前的释放技能与敌我状态来预测下一个动作模型**，实验场景**基于Aion永恒之塔**，数据由两百多位各类游戏职业玩家的6个月游戏数据为代表。根据该方法来检测战斗中这类技能组合的概率。同时提出了玩家熟练度评估函数。并由这种**玩家模型，在1对1的大量场景中进行agents之间对战**，使用玩家熟练度评估函数来得到各个职业的评分，以此来调整更新的方向。确保一定的游戏平衡性。  

---
[44]Pleines, Marco, Jenia Jitsev, Mike Preuss, and Frank Zimmer. "**Obstacle Tower Without Human Demonstrations: How Far a Deep Feed-Forward Network Goes with Reinforcement Learning.**" In 2020 IEEE Conference on Games (CoG), pp. 447-454. IEEE, 2020.[[pdf](https://arxiv.org/abs/2004.00567)]  
关键字:_深度强化学习, 3D游戏, 泛化性实验_  

在本文中，一种**无人类知识的深度前馈网络被应用于3D游戏的测试当中**(OB,该游戏每年都会举办agent比赛来测试泛化性)，文章很好的叙述了在3D游戏中应用DRL的可能性，并提出了**易于复现的简单前馈网络**，且**对连续的多动作分支做出了很好的示范**，但是网络存在进一步调整的空间，例如引入LSTM等记忆单元来提高agent的动作合理性，增强游戏状态的输入等。结果证明agent具有一定的泛化性和复杂动作实现可能性，但其对于游戏状态仍然不够敏感，只具有短期的记忆能力。  

---
[45] Feng, Andrew, and Andrew S. Gordon. "**Recognizing Multiplayer Behaviors Using Synthetic Training Data.**" In 2020 IEEE Conference on Games (CoG), pp. 463-470. IEEE, 2020. [[pdf](https://people.ict.usc.edu/~gordon/publications/COG2020.PDF)]  
关键字:_监督学习，合成数据，数据加强，玩家模式识别_  

文章讨论了在**多单位游戏中单位阵型的模式识别方法**，该方法可以用于游戏运行过程中的数据产生于收集。文章的亮点在于所有的训练数据均基于合成数据，数据的处理流程如下：  
> 1. 利用domain knowledge设定阵型的种类  
> 2. 利用agents上下帧的位置向量合成简单的黑白矢量图  
> 3. 对得到的矢量图进行旋转，扩充，缩放，噪声等数据加强处理  
> 4. 利用ResNet/EfficientNet/Ensemble去训练模型  

该方法在游戏运行的测试集中取得了85%左右的精确率，证明了该合成方法与数据加强的的有效性。  

---
[46]Kanervisto, Anssi, Christian Scheller, and Ville Hautamäki. "**Action space shaping in deep reinforcement learning.**" In 2020 IEEE Conference on Games (CoG), pp. 479-486. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2004.00980.pdf)]  
关键字：_视频游戏, 强化学习, 深度学习, 动作空间, 重塑_  

文章探索了**强化学习的动作空间定义方法**，探索了对于**连续动作，多动作分支，多离散动作的处理方法与实验数据对比**，文章研究的方法如下：  
> 1. Remove actions, 移除不必要的动作，来减少动作的选择  
> 2. Discretize continuous actions， 将连续的空间离散化，例如鼠标的移动等  
> 3. Convert multi-discrete actions to discrete， 将多个离散动作分支利用组合的方式简化到单个空间  

实验从数据上验证了以上离散方法的鲁棒性，更进一步的研究方向是在强化学习的过程中自动减少离散动作空间。   

---
[47]Summerville, Adam, Sam Snodgrass, Matthew Guzdial, Christoffer Holmgård, Amy K. Hoover, Aaron Isaksen, Andy Nealen, and Julian Togelius. "**Procedural content generation via machine learning (PCGML).**" IEEE Transactions on Games 10, no. 3 (2018): 257-270. [[pdf](https://arxiv.org/abs/1702.00539)]  
关键字: _PCG，机器学习，综述，人工智能, 设计工具, 数据 reprensentation, 模式分析_  

本文是**近年来对PCGML最详尽的总结**，大量PCGML的研究也在本文提出的future work上进一步被提出与实现。总而言之，**本文对PCG的地位犹如CNN之于DNN**，是**PCG研究上的里程碑**。文章对当时的应用于**PCG的ML方法与应用**，**数据的representation方式**做出了总结，以及提出了**PCGML的限制和outlook**。大致的PCGML数据代表方式与训练方法总结如下：  
> 1. 数据representation：
>> * Sqquences: 利用顺序的向量来作为输入(输出)数据  
>> * Grid: 使用2D的网格结构来作为输入(输出)数据  
>> * Graph： 使用原始图像作为输入(输出)数据  
>
> 2. PCGML训练方法：  
>> * Backpropagation: 利用反向传播作为训练NN的方法来  
>> * Evolution: 使用演化计算方法来训练NN或是直接生成结果  
>> * Frequency Count：使用统计学与马尔科夫链变种来计算概率  
>> * Expectation Maximization: 利用EA算法来训练无监督学习模型  
>> * Matrix Factorization： 矩阵因子化是一种数学方法来将输入的矩阵分解到更低维度的方法  

---
[48]Ovalle, Alvaro, and Simon M. Lucas. "**Bootstrapped model learning and error correction for planning with uncertainty in model-based RL.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[pdf](https://arxiv.org/abs/2004.07155)]  
关键字：_Forward Model learning, RHEA, Multi-heading, Error correction, Bootstrapping_  

文章提出了一种前向模型学习方法，创新性的使用了bootstrapped的方法，利用ensemble来提高了学习的FM的准确性，且假设学习的FM一定存在错误，着重强调纠错机制，即产生的输出不满足约束条件时，可以根据ensemble来纠错，另外文章为了防止过拟合加入了Randomized Prior Function(随机先验函数)。实验结果证明该方法在应对随机变量上相较于无纠错机制的模型有明显的优势。  

---
[49]Mouret, Jean-Baptiste, and Jeff Clune. "**Illuminating search spaces by mapping elites.**" arXiv preprint arXiv:1504.04909 (2015).[[pdf](https://arxiv.org/pdf/1504.04909.pdf)]  
关键字：_基础算法，照明算法，MAP-elites，高维度，抽象低维空间，EA_  

本文是演化计算领域一篇**非常经典**的文章，定义了**MAP-Elites**算法，该算法**吸收了EA的演化特征**，初始随机生成高维的参数空间序列，并**将该高维空间的整体序列投射到低维度的特征空间**，不同序列可以投射到相同的特征空间点，每个特征空间点使用最高的高维空间fitness值。该方法的**设计相当简单**，但**其性能和精确度与vanilla EA比有巨大的优势**。  

---
[50]González-Duque, Miguel, et al. "**Finding Game Levels with the Right Difficulty in a Few Trials through Intelligent Trial-and-Error.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[pdf](https://arxiv.org/abs/2005.07677)]  
关键字：_动态难度调节，贝叶斯优化，MAP-elites算法，智能试错_  

文章**对动态难度调节提出了更加抽象的解释**，将地图紧凑性，敌人密集度等抽象不易衡量的概念**使用MAP-elites进行投射估计**，并利用鲁棒性强的不同类型bot的胜率来衡量难度，并**利用贝叶斯优化最大程度减少实验的次数**，将胜率向60%靠近。  

---
[51]Nikolakaki, Sofia Maria, et al. "**Competitive balance in team sports games.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[pdf](https://arxiv.org/pdf/2006.13763.pdf)]  
关键字：_匹配算法, 游戏平衡, 多人在线, 机器学习_  

文章提出了一种轻量的匹配平衡模型，利用精心挑选抽象出的**玩家，玩家队伍，以及匹配三个层次特征**使用轻量的**线性模型**得到了不错的预测效果(**近乎神经网络的预测精确度**)，同时**推理速度提高了将近10倍**。  

---
[52]Bulitko, Vadim. "**Evolving Initial Heuristic Functions for Agent-Centered Heuristic Search.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[IEEE xplore](https://ieeexplore.ieee.org/document/9231637)]  
关键字：_演化计算，启发式函数演化，寻路_  

本文对A*等寻路算法中使用的**启发式函数**进行了**演化实验**，传统意义上，曼哈顿距离，欧几里何距离等简单的启发式函数被广泛的应用在寻路系统中，但由于地图的变化，其**启发式搜索的函数值并不一定是最优函数**，因此在不同的地图下实时寻路系统往往会存在一种更优的启发式函数，本文使用了基础的LRTA *作为检验启发式函数的实时寻路算法来检测启发式函数的平均耗时。并**将启发式函数的运算操作抽象成了语法树**，来利用演化算法向最优化发展。  

---

[53]Daochen Zha, Jingru Xie, et al. "**Mastering DouDizhu with Self-Play Deep Reinforcement Learning.**" ICML 2021. [[pdf](https://arxiv.org/pdf/2106.06135.pdf)]  
关键字：_合作博弈，蒙特卡洛，斗地主_  

实验结果表明**DouZero比之前所有斗地主AI都要强，并且高于人类平均水平**。相较于之前的AI针对斗地主的难点做出各种trick，本文使用神经网络以及并行演员机制加强传统MC方法得到DMC，此方法可以说一力降十会，颇有种大道至简的感觉。MC方法不被看好主要有两点1.需要完整episode（必须到终点）。 2.方差较大。 对于斗地主来说第一点不是问题，针对第二点作者使用多进程采样来弥补，**加强后的MC方法比当前流行的强化学习算法效果要好**。这也是作者想表达的思想：简单的方法在特定的任务上可以取得很好的效果。

---
[54]Lin, Z., M.O.Riedl. "**A Framework for Plug-and-Play Controllable Story Generation with Sketches.**" 2021 Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment.[[pdf](https://ojs.aaai.org/index.php/AIIDE/article/download/18891/18656/22657)]  
关键字：_即插即用, 预训练语言模型, PCG_  

本文定义了一个即插即用的内容生成框架，相比传统的语言模型，有以下好处：
1. 可以在任何语言模型的逻辑输出做工作
2. 通过允许连续的向着特定的控制代码转变，促进对生成句子的精细控制
3. 允许在重叠的语境中提供代表风格和主题约束的多个控制代码。这些控制代码可以混合在一起，生成符合多种风格或主题约束的内容。 

---


| | 简述 |
| ----------- | ----------- |
|paper| [55]Baier, Hendrik, and Michael Kaisers. "**Guiding Multiplayer MCTS by Focusing on Yourself.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. |
|获取地址| [[Semantic Scholar](https://www.semanticscholar.org/paper/Guiding-Multiplayer-MCTS-by-Focusing-on-Yourself-Baier-Kaisers/0ca2889ee555b6070db40a7401f6b5be4bdd51bb)]|
|分类/解决了什么问题|MCTS, 多对手, 抽象对手模型, 渐进式拓宽搜索, 搜索更promising的区域|
|相关工作|Paranoid search, Best-Reply Search (BRS) |
|性质/优势与缺点| 1. 多对手环境下具有达到更深搜索节点的能力 <br/> 2. 在计算资源无穷条件下向MiniMax搜索收敛 <br/> 3. 搜索时更关注自身节点|
|主要实现方法（核心思想）|1. **渐进式扩宽**： 在初始给定数量的iteration后封锁绝大多数搜索分支，再根据访问次数去逐渐解封搜索分支 <br/> 2.**抽象对手模型**： 利用MCTS的历史对手选择以及分数来更新玩家自身前后做出相同选择的抽象对手模型分数值，由此来加剧树搜索的深度|
|实验环境简述|tick时间为250ms，实验在不同玩家数量的中国跳棋，Rolit，Focus等3个游戏环境中对比胜率|
|实验比较对象|Paranoid search, Best-Reply Search (BRS)，自身组件的消融实验|

---

|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [56]Heinrich, Lanctot, Silver. "**Fictitious self-play in extensive-form games.**" ICML, 2015. |
| 获取地址                 | [Citeseer](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.708.5254&rep=rep1&type=pdf) |
| 分类/解决了什么问题      | 提出两个fictitious play(fp)的变种方法将其引用到扩展式博弈上。 |
| 相关工作/参考资料        | [blog讲解](https://towardsdatascience.com/fictitious-self-play-30b76e30ec6a) |
| 性质/优势与缺点          | XFP缺陷明显，FSP显然更值得研究，所以有了下面[57]这篇文章。   |
| 主要实现方法（核心思想） | 1. **Extensive-Form Fictitious Play (XFP)**： 基于当前策略和最佳策略迭代跟新策略，收敛有理论保证。缺点是计算需要遍历所有状态。 <br/> 2.**Fictitious Self Play (FSP)**： 引入机器学习，使用RL逼近最佳策略，SL逼近平均策略。基于采样，收敛还是个open problem。 |
| 实验环境简述             | 与德扑类似但问题规模较小的Leduc Hold’em和River poker         |
| 实验比较对象             | XFP与FSP                                                     |

---

|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [57]Heinrich, Silver. "**Deep Reinforcement Learning from Self-Play in Imperfect-Information Games.**" 2016，arxiv引用200+，二作是AlphaGo作者 |
| 获取地址                 | [pdf](https://arxiv.org/pdf/1603.01121)                      |
| 分类/解决了什么问题      | 在Fictitious Self Play (FSP)的基础上引入神经网络加了两个trick实现端到端的训练 |
| 相关工作                 | [blog讲解](https://towardsdatascience.com/neural-fictitious-self-play-800612b4a53f) |
| 性质/优势与缺点          | 第一个用强化学习端到端实现求解NE的方法。                     |
| 主要实现方法（核心思想） | 采样过程的策略以概率形式从平均策略和最佳策略中选择，所有采样数据放$M_{rl}$，只有最佳策略采样数据放$M_{sl}$然后迭代更新。 |
| 实验环境简述             | Leduc Hold’em和Limit Texas Hold’em                           |
| 实验比较对象             | NFSP，去掉trick的NFSP，DQN                                   |

|      |
| ---- |

---

|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [58]Huale Lia , Xuan Wang, et al. "**RLCFR: Minimize Counterfactual Regret by Deep Reinforcement Learning**" 2020，哈工大的工作 |
| 获取地址                 | [pdf](https://arxiv.org/abs/2009.06373)                      |
| 分类/解决了什么问题      | 尝试将RL与CFR结合起来，增强CFR的泛化能力（其实CFR也算是一种RL方法，但这里是将环境看成MDP，将CFR当成一种action选择） |
| 相关工作                 | CFR及相关扩展方法                                            |
| 性质/优势与缺点          | 第一次见到尝试将RL与CFR结合起来的方法，直接将CFR套在MDP框架下，实验表明在扑克游戏上泛化能力比以往的都要强。 |
| 主要实现方法（核心思想） | 将CFR放到RL框架下，用DQN进行训练。其中Action为七种CFR及扩展方法，Station的输出为当前策略的遗憾值，agent的输入为最近三次迭代的遗憾值，Reward由可利用度得到。 |
| 实验环境简述             | 三种简化版的德扑游戏：Kuhn，Leduc ，Royal                    |
| 实验比较对象             | 四种方法： CFR，LCFR，DCFR，ECFR                             |

|                          | 简述 （[详解在这里](https://zhuanlan.zhihu.com/p/482189374)） |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [59]Enmin Zhao#, Renye Yan#, Jinqiu Li, Kai Li, Junliang Xing*. **High-Performance Artificial Intelligence for Heads-Up No-Limit Poker via End-to-End Reinforcement Learning**. In AAAI 2022. |
| 获取地址                 | [预发表版](https://aaai-2022.virtualchair.net/poster_aaai2268) |
| 分类/解决了什么问题      | 之前提出的德扑AI基本都是用CFR算法，这篇文章用强化学习的方法实现AI，性能好的同时所需资源也少 |
| 相关工作                 | DeepStack、Libratus和Rebel                                   |
| 性质/优势与缺点          | 第一个通过强化学习方法实现达到职业水平的德扑AI。超参数比较多。 |
| 主要实现方法（核心思想） | 卡牌和动作输入分开，改进loss的PPO-Clip，提出k-best选择模型的方法 |
| 实验环境简述             | 消融实验，与之前的各种编码方式，loss设计，和模型选择方式进行对比。后面直接与德扑AI和职业玩家进行实战。 |
| 实验比较对象             | Slumbot：开源的德扑AI， OpenStack：作者复现DeepStack的版本，和职业玩家 |

|                          | 简述 （[详解在这里](https://zhuanlan.zhihu.com/p/498150267)） |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [60]Youpeng Zhao, Jian Zhao, Xunhan Hu, Wengang Zhou, Houqiang Li. **DouZero+: Improving DouDizhu AI by Opponent Modeling and Coach-guided Learning**. 中科大的工作 |
| 获取地址                 | [预发表版](https://arxiv.org/submit/4258329/withdraw)        |
| 分类/解决了什么问题      | 在DouZero的基础上进行两方面的改进                            |
| 相关工作                 | DouZero                                                      |
| 性质/优势与缺点          | 最后结果挺明显的，但作者说提升不明显。。为诚实的作者点赞     |
| 主要实现方法（核心思想） | 对手建模：预测下一个玩家的手牌。Coach Guided Learning：会过滤掉不平衡的牌局（地主和农民手牌相差悬殊），提高效率。 |
| 实验环境简述             | 对手建模idea验证，消融实验，最后与DouZero比较。              |
| 实验比较对象             | 因为DouZero是SOTA，本文也是在此基础上的改进，所以比较对象就是DouZero |
