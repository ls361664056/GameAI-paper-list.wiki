# GAMEAI学习paper清单推荐和记录,不断更新，欢迎交流  
## Ps：顺序不重要，可以从中随意浏览，关键字是自己翻译的，有不准确的地方见谅    
### mail adress：Yexin_jinqiangyutaisui@outlook.com  
---  

[1]Rasmussen, Carl Edward, and Malte Kuss. "**Gaussian Processes in Reinforcement Learning**." In NIPS, vol. 4, p. 1. 2003.[[pdf](https://papers.nips.cc/paper/2003/file/7993e11204b215b27694b6f139e34ce8-Paper.pdf)]  
关键字：_高斯过程，强化学习_  
  
这篇论文主要提及了**高斯过程在强化学习中的实现**，并没有涉及深度神经网络，**需要比较良好的概率论和线性代数基础**才能读懂。文中提到的**使用高斯过程去拟合状态价值函数**的方法还是很值得一看的，同时也对经典的**山路车问题**做了比较详细的描述   
  
---
[2]Goumiri, Imene R., Benjamin W. Priest, and Michael D. Schneider. "**Reinforcement Learning via Gaussian Processes with Neural Network Dual Kernels.**" In 2020 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2004.05198.pdf)]      
关键字：_高斯过程，强化学习，深度神经网络_  
  
这篇paper可以看成是上一篇paper的延伸版，在利用高斯过程在预采样的状态值初始化动态系统变量与价值函数时采取了更高的维度和较少的点。也对不同的核函数**CK，NTK**进行了分析，不过对核函数的应用这一块并没很看懂，第二部分的概率论也一度让我很崩溃，但是到了第三部分开始会更加流畅。最重要的思想个人感觉还是**利用高斯过程生成的状态会比0或完全随机来的更有效率**    
   
---
[3]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "**Enhancing the monte carlo tree search algorithm for video game testing.**" In 2020 IEEE Conference on Games (CoG), pp. 25-32. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_26.pdf)]  
关键字：_游戏测试，蒙特卡洛树搜索_  
  
通篇论文读下来绝对是酣畅淋漓，里面提及了多种**MCTS**的加强方法，并且新颖的将该方法用于**bug检测**上，该份应用具有更多的商业价值，但测试平台是GVGAI，因此如何推广利用AI进行bug检测到现代游戏中值得进一步的探索和开发。  
  
---
[4]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "**Automated video game testing using synthetic and human-like agents**." IEEE Transactions on Games (2019). 
关键字：_自动游戏测试，蒙特卡洛树搜索，强化学习，逆强化学习_  
  
因为在读上一篇文章时，里面的一些算法没有十分详尽的描写，我去读了一趟原作者在2019年发表的原始方法。因为内容十分详实，我花了三天才陆陆续续读完这一篇paper。对于想了解如何**利用AI进行游戏测试，寻找bug**的朋友们，这篇paper绝对是**不可错过的精品**。文章定义了**humanlike**和**Synthetic**目标和agent，定义了需要**输入的特征向量**，该文章实现了2D情况下的bug调试，文章的末尾也提及了后续的研究也将涉及到3D游戏的普及。  
  
---  
[5]Torrado, Ruben Rodriguez, Ahmed Khalifa, Michael Cerny Green, Niels Justesen, Sebastian Risi, and Julian Togelius. "**Bootstrapping conditional gans for video game level generation.**" In 2020 IEEE Conference on Games (CoG), pp. 41-48. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_32.pdf)]  
关键字：_GAN, Conditional Embedding, Self-Attention, 自拓展, GVG Framework,PCG_  
  
该篇paper采用了**conditional embedding self-attention GAN**来**生成新的地图**，paper里比较简单的使用了2D的GVGAI框架，但是对于GAN结构的改进和实验结果都令人眼前一亮，**attention机制的加入使得GAN的输出变得相对稳定，里面提到的条件嵌入模型使输出地图的可玩几率得到提升，同时将可玩与冗余度低的输出作为数据添加到训练集中一定程度上缓解了游戏数据集不足的问题**，同时从实验例子上可以学习**游戏数据的representation**。**K-means**也在paper中扮演对输出**地图分级**的角色。另外，对于如何**检测该地图是否可玩**，作者也在例子中粗略提出了自己的算法。但如何应用该算法到如今越发复杂的游戏中仍然值得讨论，例如如何使得一个复杂的3D游戏拥有一种简单的representation值得学者们和开发者更进一步的研究。  

---  
[6]Green, Michael Cerny, Luvneesh Mugrai, Ahmed Khalifa, and Julian Togelius. "**Mario level generation from mechanics using scene stitching.**" In 2020 IEEE Conference on Games (CoG), pp. 49-56. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2002.02992.pdf)]  
关键字： _超级马里奥, 演化算法, 设计模式, PCG_  
  
这篇paper研究了**使用遗传算法实现马里奥地图的生成**，100多个预先定义的**场景片段语料库data被相应的运动轨迹（游戏机制）去represent**，作为遗传算法的基因片段去生成新的地图，并**定义了基因变异方法与评估函数**，但是个人认为这种方法生成的地图多样性将过于依赖初始的场景语料库。当然好处也显而易见，这种生成途径与GAN相比稳定性有很强的保障。  
  
---  
[7]Ye, Chang, Ahmed Khalifa, Philip Bontrager, and Julian Togelius. "**Rotation, translation, and cropping for zero-shot generalization.**" In 2020 IEEE Conference on Games (CoG), pp. 57-64. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2001.09908.pdf)]  
关键字： _泛化, 强化学习, representation, A2C, 零样本泛化, gvgai_  
  
这是一篇有关**深度强化学习机制改进**的paper，近年来的研究表明，对于深度强化学习网络而言，**第一人称视角的游戏比第三人称静态视角的游戏更容易学习到动作对环境的影响**，从这个观点出发，作者对输入给神经网络的**游戏图片进行了数据加强**，将静态的第三人称游戏图片转化为了**以agent为中心的图片**，方便网络更好的学习，并统计了相关的结果，这篇论文通俗易懂，而且观点相当新颖，值得研究者们进一步对深度强化学习的数据加强做更长远的研究。 
  
---  
[8]Xu, Yunqiu, Ling Chen, Meng Fang, Yang Wang, and Chengqi Zhang. "**Deep Reinforcement Learning with Transformers for Text Adventure Games.**" In 2020 IEEE Conference on Games (CoG), pp. 65-72. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_36.pdf)]  
关键字：_文字游戏, 强化学习, NLP_  
  
本文作者提出了深度强化学习在**文字游戏或是互动小说游戏领域**的应用，在Q-learning网络前对收到的文字数据使用了**Transformer**模型来输出动作至Q-learning，并对该transformer提出了自己的改动，分别是对LTSM单元中**subnetwork的先后顺序调整排序**，多个网络块之间**参数共享**，利用**门结构**对各个网络块的输出进行调整。这篇文章给释放了一个很强力的信号就是，纯粹文字搭建起来的游戏,神经网络也能很好的理解并完成游戏的任务。
  
---  
[9]Bamford, Chris, and Simon M. Lucas. "**Neural Game Engine: Accurate learning of generalizable forward models from pixels.**" In 2020 IEEE Conference on Games (CoG), pp. 81-88. IEEE, 2020.  
关键字：_Forword Model,深度强化学习_  
  
这篇是出自QMUL的paper，有关于**forward model(FM)**的一种方法，forward model是游戏AI中一种重要的模型，对其输入目前的**游戏状态representation**以及即将**执行的动作**，它将**返回预估的下一个游戏状态**，这种游戏状态仿真是几乎是所有agent必备的。这篇paper提出了一种**基于pixels的FM**，即输入游戏的图像与动作，输出下一阶段的图像，不过本文的局限性在于，**这种方法模拟的FM只适用于2D的网格类游戏**。通过**结合深度强化学习以及神经GPU**的方法，该FM模型在通用性与准确性上得到了很好的效果。对于已经了解FM并想进一步探索FM的朋友，这篇paper不失为一篇好文章~  
  
---  
[10]Greenwood, Garrison W., and Daniel Ashlock. "**Monte Carlo Tree Search Strategies in 2-Player Iterated Prisoner Dilemma Games.**" In 2020 IEEE Conference on Games (CoG), pp. 89-95. IEEE, 2020.  
关键字：_囚徒困境,MCTS,博弈论_  
  
不得不说游戏AI的领域可以遇见许多有趣的问题，该篇论文讨论了利用**MCTS**去解决**囚徒困境**的方法，由于囚徒困境实际反映了许多现实中的决策问题，在**博弈论**上也是极为经典的问题，该篇研究实际对AI决策有较大的参考价值。对于学习者而言，这篇文章也可以揭示MCTS决策方向的应用，其算法也较易实现，可以作为实践例子。  
  
---  
[11]Mnih, Volodymyr, Koray Kavukcuoglu, David Silver, Alex Graves, Ioannis Antonoglou, Daan Wierstra, and Martin Riedmiller. "**Playing atari with deep reinforcement learning.**" arXiv preprint arXiv:1312.5602 (2013).[[pdf](https://arxiv.org/abs/1312.5602)]  
关键字：_DQN_  
  
这篇paper是(Deep Q-learning Networdk)DQN的发表paper，本来应该是作为基础篇的paper去看的，先列在汇总里，这是任何一个强化学习学习者必读的paper~  
  
---  
[12]Shoham, Yaron, and Jonathan Schaeffer. "**The FESS algorithm: A feature based approach to single-agent search.**" In 2020 IEEE Conference on Games (CoG), pp. 96-103. IEEE, 2020.  
关键字：_启发式搜索, 单智能体, 路径规划, 推箱子_  
  
这篇paper提出了一种**全新的路径规划类算法**FESS，质量极高，在相关的实验测试中**击败了深度学习以及A*-based方法**，十分值得一看，该算法引入了了mulitple heuristic functions和adviosr，利用feature space**将最佳优先搜索和深度优先搜索有效的结合**，在树搜索时极大地提高了选择的质量。并且该方法**确保了收敛性**，即在正确的heuristic和advisor指导下一定能找到解决方案。  
  
---  
[13]Zhao Shiwei, Runze Wu, Jianrong Tao, Manhu Qu, Hao Li, and Changjie Fan. "**Multi-source Data Multi-task Learning for Profiling Players in Online Games.**" In 2020 IEEE Conference on Games (CoG), pp. 104-111. IEEE, 2020.  
关键字：_用户画像, 多数据来源, 多任务学习, 网络游戏_  
  
这是网易伏羲发布的一篇游戏用户数据分析方法，Multi-source data multi-task(MSDMT),该方法将多种不同属性和来源的数据通过LTSM,CNN,GCN,Attention等网络结构实现了统一训练。并采用了multiple task的方法，同时使用了多个loss函数并共同回传梯度。因为网易的实验范围集中在网易出版的游戏中，具有现代化游戏的属性，因此该方法的实验结果具有较大的代表意义，结果的成功也突出了MSDMT的鲁棒性。  
  
---    
[14]Tao, Jianrong, Yu Xiong, Shiwei Zhao, Yuhong Xu, Jianshi Lin, Runze Wu, and Changjie Fan. "**XAI-Driven Explainable Multi-view Game Cheating Detection.**" In 2020 IEEE Conference on Games (CoG), pp. 144-151. IEEE, 2020. [[pdf](https://ieee-cog.org/2020/papers/paper_57.pdf)]  
关键字：_解释性AI, 作弊检测, 网络游戏, 工业应用_  
  
又是陶建荣老师的一篇paper，只能说不愧是网易，果然玩家的数据已经被上上下下分析透了，这篇paper介绍了网易目前研发出的**EMGCD**(**Explainable Multi-view Game Cheating Detection**)框架，集中收集了大量的不同结构的玩家数据，通过**判定模型与解释模型的结合**，分析玩家是否作弊，并给出理由，这个框架结合了大量的网络（金钱的力量……），从**个体到玩家整体以及自身框架系统优化这三个层面**对玩家的作弊行为做出了判断与归纳。因为这个框架过于复杂，这篇paper从架构的角度出发解释了其模型的原理（背后都是经费在燃烧）。
  
---  
[15]Loria, Enrica, Johanna Pirker, Anders Drachen, and Annapaola Marconi. "**Do Influencers Influence?–Analyzing Players’ Activity in an Online Multiplayer Game.**" In 2020 IEEE Conference on Games (CoG), pp. 120-127. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2006.00802.pdf)]  
关键字：_社交网络分析, 影响者, 用户行为, 游戏分析学, 游戏用户调查_  
  
这又是一篇分析用户行为的paper，文章定义了游戏中的社交网络，并定义了这个网络中的**中心玩家**和**具有影响力的玩家**，通过多种中心化测量的措施形成玩家的概率分布来定义中心玩家，而影响力玩家在之前的论文中多数将其定义为中心玩家，但是该篇文章从另一个角度出发证明影响力玩家并不一定是中心玩家，并提出了相应的定义算法，**该算法目前在github中开源**。这对于PVP游戏的优化至关重要，**根据这种算法可以改良匹配的机制和活动来预防玩家弃游退坑**。  
  
---  
[16]Huang, Chao, Like Zhang, Yanqing Jing, and Dajun Zhou. "**Efficient Imitation Learning for Game AI.**" In 2020 IEEE Conference on Games (CoG), pp. 128-135. IEEE, 2020.  
关键字：_模仿学习,轻量快速网络, 分类平衡_  
  
这篇论文是腾讯团队出品的一篇精品，文章提出了一种**轻量级的基于游戏图片的网络模型**，通过**模拟优秀玩家的行为**，**结合了LSTM**达到了惊喜的效果。模型最大的好处是**不依赖于游戏环境**，可以脱离环境进行**离线学习**，避免了强化学习的大量试错环节,并节约了许多训练时间。缺点则是模仿学习很难超越玩家的分数，并且需要获取玩家的数据作为数据集。  
  
---  
[17]Renaudie, David, Robert Lizatovic, Ahmad Azadvar, Rickard Elmqvist, Klaus Hofmeister, and Björn Kristmannsson. "**Categorical Clustering Applied to the Discovery of Character Builds in TCTD2: the BaT Approach.**" In 2020 IEEE Conference on Games (CoG), pp. 152-159. IEEE, 2020.  
关键字：_玩家建模, 行为分析, 分类聚类, 玩家行为, 性格建立_  
  
本篇论文也是基于用户数据的聚类算法应用，作者先将用户数据按照关键字类型的方式做降维处理，然后应用LDA算法对收集的数据区分cluster，由此来定义玩家中目前存在的玩法有多少种，并已经成功应用在目前的一款FPS现代游戏中，如果想制作游戏玩家玩法分类算法，这篇论文的方法还是值得一试。但和许多数据分析的方法一样，该方法在实时性上还无法做到实时跟进玩家玩法的更新，是基于已收集数据制作的分类。而且由于分类的而非数值的数据过多，在数据预处理的时候需要格外小心。  
  
---  
[18]Kantharaju, Pavan, and Santiago Ontañón. "**Discovering meaningful labelings for RTS game replays via replay embeddings.**" In 2020 IEEE Conference on Games (CoG), pp. 160-167. IEEE, 2020.  
关键字：_实时策略类游戏, Deep Learning, Unsupervised Learning_  
  
改论文叙述了一种无监督学习方式自动给replay中的数据进行标注，作者提出了一种Replay Encode Module(REM)来将Replay的数据转化为n维的numerical vector,后续采用K-medoids方法对生成的feature做标签。该方法需要提供Gamestate的representation与动作的字符串，字符串通过Word2Vec与BiLSTM生成全序列动作的数字representation，与gamestate串联后进过2个BiLSTM与FN生成与输入维度匹配的numerical vector。但该方法的缺点在于目前大多数的3D游戏很难提供准确的GameState，学习的输入并非来自录像，而是游戏日志，需要提供具体的动作，而且自动生成的标签也需要研究者去解读其意义。  
  
---  
[19]Schulman J, Wolski F, Dhariwal P, et al. **Proximal policy optimization algorithms**[J]. arXiv preprint arXiv:1707.06347, 2017.[[pdf](https://arxiv.org/pdf/1707.06347)]  
关键字：_PPO2,强化学习_  
  
也是大名鼎鼎的PPO算法，基础的损失函数改进支持off-policy的强化学习，并使其性能提升巨大，目前该算法已经是openAI的baseline算法,本文是PPO2。  
看完原文之后推荐看知乎大神写的解释https://zhuanlan.zhihu.com/p/66302483  
  
---  
[20]Von Moll A, Androulakakis P, Fuchs Z, et al. **Evolutionary Design of Cooperative Predation Strategies**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 176-183.[[pdf](https://ieee-cog.org/2020/papers/paper_65.pdf)]  
关键字：_演化算法，追捕场景_  
  
本篇论文提出了在群体追捕场景中一种基于**演化算法**的轻量的agent动作设计方法，相对而言该篇论文里的群体追捕情况的应用场景比较理想，即使是在游戏条件中，实验的场景依然忽略了障碍物和3d的高度。**不太推荐没有多对多追捕场景实际需求的朋友去阅读**，该篇文章中引入了追捕者和猎物两种群体，其对猎物的动作设计采用了**鸟群算法**，重点的突破在于对追捕者的设计上采用**去中心化**的设计，即个体的动作是独立的，不依赖于另一个追捕者的输出，这可以提升特定场景下追捕者协同玩家的效率。同时作者对EA的使用方法也很有意思，**抽离了时间对游戏状态的影响**，采用固定多样本初始化非仿真模拟的情况去输出fitness值，这点理论上可以进一步改进，但因为演化的是固定的策略而非固定动作，最后的泛化结果竟然还不错。总体上而言，该篇论文的针对场景比较narrow，有需要的朋友还是值得借鉴。  
  
---  
[21]García-Sánchez P, Tonda A, Fernández-Leiva A J, et al. **Optimizing hearthstone agents using an evolutionary algorithm**[J]. Knowledge-Based Systems, 2020, 188: 105032.  
关键字：_炉石传说，演化算法，多目标优化, 游戏平衡化_  
  
该篇论文提出了一种**共同演化算法**，针对炉石传说的游戏场景，为动作选择制定了一种根据feature选择动作的贪婪算法，feature空间的维度为21，其权重决定了输出的动作，本文的演化算法目标为最优或近似最优的权重向量。文章算法的代码已开源[此处为作者代码库](https://github.com/fergunet/SabberStone/blob/master/core-extensions/SabberStoneCoreAi/src/Agent/EVA.cs),文章中的实验结果分析方法与设计思路值得学习，也**为演化算法在卡牌类游戏中的应用提供了一个非常了不起的例子**。  
  
---  
[22]Arulkumaran K, Cully A, Togelius J. **Alphastar: An evolutionary computation perspective**[C]//Proceedings of the genetic and evolutionary computation conference companion. 2019: 314-315.[[pdf](https://arxiv.org/pdf/1902.01724.pdf)]  
关键字：_AlphaStar，演化算法，共同演化, 星际争霸_  
  
极力推荐去看的一篇文章，该篇文章的篇幅很短，但精简的叙述了**Alphastar**（即星际争霸Agent）的运行原理，文章从演化算法的角度出发叙述了**演化计算**在Alphastar中的应用：Lamarckian evolution极大程度提高了网络训练的异步性和分布式性能；Competitive co-evolutionary algorithms用以协同演化population；Quality Diversity的方法来提高网络的全局优化型  
  
---  
[23]Yan S, Yingfeng C, Yujing H, et al. **Exploring Unknown States with Action Balance**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 184-191.  
关键字：_深度强化学习; 探索; 动作平衡, UCB_[[pdf](https://arxiv.org/pdf/2003.04518.pdf)]  
  
一篇出自网易伏羲lab的高质量文章，本文强调了**探索**问题，在RND（**Random-network-distillation**用于解决游戏状态探索问题的神经网络算法）基础上提出了**动作探索奖励**，很好的平衡了开发与探索，并且实验的结果显示了其优越性，文章通俗易懂，如果即使不了解RND也可以在本文中得到一个清晰的解释，同时对**动作如何编码和输入神经网络**本文也提出了一种易懂的编码方式，可以进一步拓展到连续性动作编码中。  
  
---  
[24]Y. Song, H. Kim, T. Yoo, B. -c. Bae and Y. -G. Cheong, "**An Intelligent Storytelling System for Narrative Conflict Generation and Resolution**," 2020 IEEE Conference on Games (CoG), 2020, pp. 192-197, doi: 10.1109/CoG47356.2020.9231592.[[pdf](https://ieee-cog.org/2020/papers/paper_69.pdf)]  
关键字：_故事生成, 矛盾, 计划, 因果威胁_  
  
本文叙述了一套**游戏故事冲突制造与解决系统**，从矛盾推动游戏情节的角度来完整的定义了游戏中故事情节的发展，这对于读者理解RPG等游戏的情节发展与设计起到了一个理论性解释的帮助。文章定义了游戏中的矛盾冲突与解决方案，整体阅读非常流畅清晰，篇幅也不长。极力推荐学习RPG情节设计的朋友去阅读。  
  
---  
[25]Zhou Y, Li W. **Discovering of Game AIs’ Characters Using a Neural Network based AI Imitator for AI Clustering**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 198-205.[pdf]()  
关键字：_游戏AI, 解释性AI, 性格, 风格学习, 神经网络_  
  
本文作者是北大AI实验室的周昱杉，目前已经在游戏算法领域发表多篇高质量文章，本文提出了利用**基于神经网络（MLP、CNN）的imitator去模仿agent**并通过**设计的评估函数来**得到一个IMI值**表示该Agent是否容易模仿**，**利用IMI值对AI方法进行聚类划分**，对分类的AI方法进行性格特征的评估，提出了一种**脱离agent算法**，通过**第三者网络**来对agent分类的方法。文中目前只涉及了agent**二分类**，留给我们思考的是如何设计更高纬度的IMI值去进行更深层次的聚类划分以及imitator更好的网络结构。  
  
---  
[26]Lee J H, Kim Y J, Cheong Y G. **Predicting Quality and Popularity of a Movie From Plot Summary and Character Description Using Contextualized Word Embeddings**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 214-220.[[pdf](https://ieee-cog.org/2020/papers/paper_80.pdf)]  
关键字：_上下文关联embedding, deep learning, 电影好坏预测, NLP_  
  
文章提出了一种基于电影内容和人物概要预测电影是否流行，是否高质量的模型，并试图将模型应用在游戏场景。结果来看在游戏上的预测并不准确，可能是因为使用的全部为电影数据集导致在电影的数据上过拟合。文中使用了ELMO/BERT两个预训练过的模型来处理文本转向量信息，使用向量通过几个Dense来输出预测结果。复现论文并不困难，但是网络的结构上也许需要进一步优化，游戏描述的文本数据和流行度与质量相对电影更难获得。有游戏制作分析兴趣的朋友可以去看一下。  
  
---  
[27]Bouzy B, Rimbaud A, Ventos V. **Recursive Monte Carlo Search for Bridge Card Play**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 229-236.[[pdf](https://ieee-cog.org/2020/papers/paper_82.pdf)]  
关键字：_蒙特卡洛搜索, 非完整信息, 桥牌, 卡牌类游戏._  
  
本文叙述的**递归蒙特卡洛方法**对如今的卡牌类游戏有很大的借鉴作用，在**脱离了human-knowledge**的同时实现了**在线学习**的方法，而且**对代码的改动甚少**，虽然这种提升是**以运算时间为代价**，但其**泛化性**意义非凡，这种思想可以进一步推广到蒙特卡洛搜索树，演化算法等在线算法中，相信其时间消耗的特点可以进一步通过神经网络优化。对蒙特卡洛方法感兴趣的小伙伴们一定不能错过。  
  
---  
[28]Soemers D J N J, Piette E, Stephenson M, et al. **Manipulating the Distributions of Experience used for Self-Play Learning in Expert Iteration**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 245-252.[[pdf](https://arxiv.org/pdf/2006.00283)]  
关键字：_强化学习, 自我学习_  
  
文章提出了一种**基于MCTS**的**自我学习**改进，在**ExpertIteration（ExIt）专家迭代**的基础上提出了三种改进措施，使得agent在**迭代早期**对比ExIt有巨大提升，这种提升在后期有所减弱，但高于平均水平。这三种改进方式的篇幅不长，作者花了很大文墨在**ExIt、IS（Importance Sampling）、WIS（Weighted Importance Sampling）**上，在此基础上理解文章的内容并不困难，文章的**研究方向高度贴合目前off-policy强化学习的研究方向**，而且文章中提出的**实验方法值得借鉴**。  
  
---  
[29]Cook M. **Procedural Generation and Information Games**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 253-260.[[pdf](https://arxiv.org/pdf/2004.01768)]    
关键字：_过程生成, information games_  
  
本文叙述了**环境解密类游戏内容生成**的系统设计方法，文章明确定义了Information Game，提出了两个基于其设计思想设计的游戏，并分别对这两个游戏的生成方法和玩家反馈做了剖析，总体而言没有过多涉及具体算法，但保证了设计思维的顺畅性。除开设计的游戏之外，文章也对PCG的应用也做出了相应的例举。可以期待信息游戏未来的进一步发展  
  
---  
[30]Mathonat R, Boulicaut J F, Kaytoue M. **A behavioral pattern mining approach to model player skills in rocket league**[C]//2020 IEEE conference on games (CoG). IEEE, 2020: 267-274.[[pdf](https://www.researchgate.net/publication/343852416_A_Behavioral_Pattern_Mining_Approach_to_Model_Player_Skills_in_Rocket_League)]  
关键字：_火箭传说, 电竞, 玩家分析与模型化, 模式发掘, 监督学习_  
文章提出了一种**玩家匹配系统**，并在火箭传说中实现了该算法。在众多电子竞技游戏因为受到匹配机制饱受差评的市场氛围下，文章的算法可以是非常有价值了。文中将基于时间序列的玩家胜负率匹配机制加入了玩家在**游戏内技能掌握与释放情况**的因子。文章给出了**技能组合释放的数据处理，加强，标签与模式编码方法**，其中模式挖掘的代码已经开源可以得到---[传送门](https://github.com/Romathonat/RocketLeagueSkillsDetection)。并采用了多种直观的实验测试方法，实验方法值得借鉴与参考。  
  
---  
[31]Lin, Z., M.O.Riedl. "**A Framework for Plug-and-Play Controllable Story Generation with Sketches.**" 2021 Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment.[[pdf](https://ojs.aaai.org/index.php/AIIDE/article/download/18891/18656/22657)]  
关键字：_即插即用, 预训练语言模型, PCG_  
  
本文定义了一个即插即用的内容生成框架，相比传统的语言模型，有以下好处：
1. 可以在任何语言模型的逻辑输出做工作
2. 通过允许连续的向着特定的控制代码转变，促进对生成句子的精细控制
3. 允许在重叠的语境中提供代表风格和主题约束的多个控制代码。这些控制代码可以混合在一起，生成符合多种风格或主题约束的内容。 
  
---   