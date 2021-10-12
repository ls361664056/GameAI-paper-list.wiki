# 用户画像  
> 在游戏开发商/发行商的眼中，得知游戏用户本身的爱好与倾向并以此设计出下一步更新的计划或策划新的产品远远比研究一个超过设计一个超越人类水平的agent重要。同时对于玩家而言，用户画像技术的应用也往往能提升游戏体验感。因此大量围绕用户建模的工作和研究由此展开。
---  
[1]Zhao Shiwei, Runze Wu, Jianrong Tao, Manhu Qu, Hao Li, and Changjie Fan. "**Multi-source Data Multi-task Learning for Profiling Players in Online Games.**" In 2020 IEEE Conference on Games (CoG), pp. 104-111. IEEE, 2020.  
关键字：_用户画像, 多数据来源, 多任务学习, 网络游戏_  
  
这是网易伏羲发布的一篇游戏用户数据分析方法，Multi-source data multi-task(MSDMT),该方法将多种不同属性和来源的数据通过LTSM,CNN,GCN,Attention等网络结构实现了统一训练。并采用了multiple task的方法，同时使用了多个loss函数并共同回传梯度。因为网易的实验范围集中在网易出版的游戏中，具有现代化游戏的属性，因此该方法的实验结果具有较大的代表意义，结果的成功也突出了MSDMT的鲁棒性。  
  
---    
[2]Tao, Jianrong, Yu Xiong, Shiwei Zhao, Yuhong Xu, Jianshi Lin, Runze Wu, and Changjie Fan. "**XAI-Driven Explainable Multi-view Game Cheating Detection.**" In 2020 IEEE Conference on Games (CoG), pp. 144-151. IEEE, 2020. [[pdf](https://ieee-cog.org/2020/papers/paper_57.pdf)]  
关键字：_解释性AI, 作弊检测, 网络游戏, 工业应用_  
  
又是陶建荣老师的一篇paper，只能说不愧是网易，果然玩家的数据已经被上上下下分析透了，这篇paper介绍了网易目前研发出的**EMGCD**(**Explainable Multi-view Game Cheating Detection**)框架，集中收集了大量的不同结构的玩家数据，通过**判定模型与解释模型的结合**，分析玩家是否作弊，并给出理由，这个框架结合了大量的网络（金钱的力量……），从**个体到玩家整体以及自身框架系统优化这三个层面**对玩家的作弊行为做出了判断与归纳。因为这个框架过于复杂，这篇paper从架构的角度出发解释了其模型的原理（背后都是经费在燃烧）。  
  
---  
[3]Loria, Enrica, Johanna Pirker, Anders Drachen, and Annapaola Marconi. "**Do Influencers Influence?–Analyzing Players’ Activity in an Online Multiplayer Game.**" In 2020 IEEE Conference on Games (CoG), pp. 120-127. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2006.00802.pdf)]  
关键字：_社交网络分析, 影响者, 用户行为, 游戏分析学, 游戏用户调查_  
  
这又是一篇分析用户行为的paper，文章定义了游戏中的社交网络，并定义了这个网络中的**中心玩家**和**具有影响力的玩家**，通过多种中心化测量的措施形成玩家的概率分布来定义中心玩家，而影响力玩家在之前的论文中多数将其定义为中心玩家，但是该篇文章从另一个角度出发证明影响力玩家并不一定是中心玩家，并提出了相应的定义算法，**该算法目前在github中开源**。这对于PVP游戏的优化至关重要，**根据这种算法可以改良匹配的机制和活动来预防玩家弃游退坑**。 
  
---
[4]Renaudie, David, Robert Lizatovic, Ahmad Azadvar, Rickard Elmqvist, Klaus Hofmeister, and Björn Kristmannsson. "**Categorical Clustering Applied to the Discovery of Character Builds in TCTD2: the BaT Approach.**" In 2020 IEEE Conference on Games (CoG), pp. 152-159. IEEE, 2020.  
关键字：_玩家建模, 行为分析, 分类聚类, 玩家行为, 性格建立_  
  
本篇论文也是基于用户数据的聚类算法应用，作者先将用户数据按照关键字类型的方式做降维处理，然后应用LDA算法对收集的数据区分cluster，由此来定义玩家中目前存在的玩法有多少种，并已经成功应用在目前的一款FPS现代游戏中，如果想制作游戏玩家玩法分类算法，这篇论文的方法还是值得一试。但和许多数据分析的方法一样，该方法在实时性上还无法做到实时跟进玩家玩法的更新，是基于已收集数据制作的分类。而且由于分类的而非数值的数据过多，在数据预处理的时候需要格外小心。  
  
---  
[5]Kantharaju, Pavan, and Santiago Ontañón. "**Discovering meaningful labelings for RTS game replays via replay embeddings.**" In 2020 IEEE Conference on Games (CoG), pp. 160-167. IEEE, 2020.  
关键字：_实时策略类游戏, Deep Learning, Unsupervised Learning_  
  
改论文叙述了一种无监督学习方式自动给replay中的数据进行标注，作者提出了一种Replay Encode Module(REM)来将Replay的数据转化为n维的numerical vector,后续采用K-medoids方法对生成的feature做标签。该方法需要提供Gamestate的representation与动作的字符串，字符串通过Word2Vec与BiLSTM生成全序列动作的数字representation，与gamestate串联后进过2个BiLSTM与FN生成与输入维度匹配的numerical vector。但该方法的缺点在于目前大多数的3D游戏很难提供准确的GameState，学习的输入并非来自录像，而是游戏日志，需要提供具体的动作，而且自动生成的标签也需要研究者去解读其意义。  
  
---  
[6]Lee J H, Kim Y J, Cheong Y G. **Predicting Quality and Popularity of a Movie From Plot Summary and Character Description Using Contextualized Word Embeddings**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 214-220.[[pdf](https://ieee-cog.org/2020/papers/paper_80.pdf)]  
关键字：_上下文关联embedding, deep learning, 电影好坏预测, NLP_  
  
文章提出了一种基于电影内容和人物概要预测电影是否流行，是否高质量的模型，并试图将模型应用在游戏场景。结果来看在游戏上的预测并不准确，可能是因为使用的全部为电影数据集导致在电影的数据上过拟合。文中使用了ELMO/BERT两个预训练过的模型来处理文本转向量信息，使用向量通过几个Dense来输出预测结果。复现论文并不困难，但是网络的结构上也许需要进一步优化，游戏描述的文本数据和流行度与质量相对电影更难获得。有游戏制作分析兴趣的朋友可以去看一下。  
  
---    
[7]Mathonat R, Boulicaut J F, Kaytoue M. **A behavioral pattern mining approach to model player skills in rocket league**[C]//2020 IEEE conference on games (CoG). IEEE, 2020: 267-274.[[pdf](https://www.researchgate.net/publication/343852416_A_Behavioral_Pattern_Mining_Approach_to_Model_Player_Skills_in_Rocket_League)]  
关键字：_火箭传说, 电竞, 玩家分析与模型化, 模式发掘, 监督学习_   

文章提出了一种**玩家匹配系统**，并在火箭传说中实现了该算法。在众多电子竞技游戏因为受到匹配机制饱受差评的市场氛围下，文章的算法可以是非常有价值了。文中将基于时间序列的玩家胜负率匹配机制加入了玩家在**游戏内技能掌握与释放情况**的因子。文章给出了**技能组合释放的数据处理，加强，标签与模式编码方法**，其中模式挖掘的代码已经开源可以得到---[传送门](https://github.com/Romathonat/RocketLeagueSkillsDetection)。并采用了多种直观的实验测试方法，实验方法值得借鉴与参考。  
  
---
[8]Gray, Robert C., Jichen Zhu, and Santiago Ontañón. "**Regression Oracles and Exploration Strategies for Short-Horizon Multi-Armed Bandits.**" In 2020 IEEE Conference on Games (CoG), pp. 312-319. IEEE, 2020.[[pdf](https://arxiv.org/pdf/2102.05263.pdf)]  
关键字：_多臂老虎机, 玩家建模, 机器学习, 线性回归, 强化学习, 基础算法_  

文章提出了**多臂老虎机问题在短期探索内新型解决方式**，在传统上我们一般认为UCB1是解决此类问题的最佳算法，但是文章基于现实世界的大多数情况对该问题做出了不同的假设，即认为**各个老虎臂之间是有相关性的**，**探索次数应该是有限的短期的**，且**现在的状态是受之前状态影响的**，因此该问题在一定程度上贴近了强化学习问题。文章提出了两种该类问题的模型，以及三种选择加强，分别是取消UCB1常数项C的**UCBT公式**以及**结合了线性回归的$\epsilon-greedy$以及$\epsilon-decreasing$算法**，尽管在理论中如果探索次数足够长，所有的探索算法的平均奖励应该会收敛至相同水平，但在短期探索内，**文中提出的算法均超越了UCB1**。其假设的问题模型十分贴近玩家建模的实际情况，因为玩家的需求容易随着时间改变而改变，并且由于其同一玩家的特点，问题中多臂的相关性问题也十分贴合玩家的特性。  
  
---    
[9] Feng, Andrew, and Andrew S. Gordon. "**Recognizing Multiplayer Behaviors Using Synthetic Training Data.**" In 2020 IEEE Conference on Games (CoG), pp. 463-470. IEEE, 2020. [[pdf](https://people.ict.usc.edu/~gordon/publications/COG2020.PDF)]  
关键字:_监督学习，合成数据，数据加强，玩家模式识别_  
  
文章讨论了在**多单位游戏中单位阵型的模式识别方法**，该方法可以用于游戏运行过程中的数据产生于收集。文章的亮点在于所有的训练数据均基于合成数据，数据的处理流程如下：  
> 1.利用domain knowledge设定阵型的种类  
> 2.利用agents上下帧的位置向量合成简单的黑白矢量图  
> 3.对得到的矢量图进行旋转，扩充，缩放，噪声等数据加强处理  
> 4.利用ResNet/EfficientNet/Ensemble去训练模型  
  
该方法在游戏运行的测试集中取得了85%左右的精确率，证明了该合成方法与数据加强的的有效性。  
  
---
[10]Nikolakaki, Sofia Maria, et al. "**Competitive balance in team sports games.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[pdf](https://arxiv.org/pdf/2006.13763.pdf)]  
关键字：_匹配算法, 游戏平衡, 多人在线, 机器学习_  
  
文章提出了一种轻量的匹配平衡模型，利用精心挑选抽象出的**玩家，玩家队伍，以及匹配三个层次特征**使用轻量的**线性模型**得到了不错的预测效果(**近乎神经网络的预测精确度**)，同时**推理速度提高了将近10倍**。  

---  

# 为Agent建模  
> 我们一般很难解释Agent的性格和行为，因为AI算法的黑盒子特性，但是通过一些第三方的方法，我们可以脱离算法本身去评估分析他们。  
---  
[1]Zhou Y, Li W. **Discovering of Game AIs’ Characters Using a Neural Network based AI Imitator for AI Clustering**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 198-205.[pdf]()  
关键字：_游戏AI, 解释性AI, 性格, 风格学习, 神经网络_  
  
本文作者是北大AI实验室的周昱杉，目前已经在游戏算法领域发表多篇高质量文章，本文提出了利用**基于神经网络（MLP、CNN）的imitator去模仿agent**并通过**设计的评估函数来**得到一个IMI值**表示该Agent是否容易模仿**，**利用IMI值对AI方法进行聚类划分**，对分类的AI方法进行性格特征的评估，提出了一种**脱离agent算法**，通过**第三者网络**来对agent分类的方法。文中目前只涉及了agent**二分类**，留给我们思考的是如何设计更高纬度的IMI值去进行更深层次的聚类划分以及imitator更好的网络结构。  
  
---  
[2]Kantharaju, Pavan, and Santiago Ontañón. "**Discovering meaningful labelings for RTS game replays via replay embeddings.**" In 2020 IEEE Conference on Games (CoG), pp. 160-167. IEEE, 2020.  
关键字：_实时策略类游戏, Deep Learning, Unsupervised Learning_  
  
改论文叙述了一种无监督学习方式自动给replay中的数据进行标注，作者提出了一种Replay Encode Module(REM)来将Replay的数据转化为n维的numerical vector,后续采用K-medoids方法对生成的feature做标签。该方法需要提供Gamestate的representation与动作的字符串，字符串通过Word2Vec与BiLSTM生成全序列动作的数字representation，与gamestate串联后进过2个BiLSTM与FN生成与输入维度匹配的numerical vector。但该方法的缺点在于目前大多数的3D游戏很难提供准确的GameState，学习的输入并非来自录像，而是游戏日志，需要提供具体的动作，而且自动生成的标签也需要研究者去解读其意义。  
  
---  
[3]Pfau, Johannes, Antonios Liapis, Georg Volkmar, Georgios N. Yannakakis, and Rainer Malaka. "**Dungeons & replicants: automated game balancing via deep player behavior modeling.**" In 2020 IEEE Conference on Games (CoG), pp. 431-438. IEEE, 2020.[[pdf](http://antoniosliapis.com/papers/dungeons_and_replicants_automated_game_balancing_via_deep_player_behavior_modeling.pdf)]  
关键字：_自动游戏测试, 平衡化, 深度学习, 生成性用户模型, 模仿学习, video games_  
  
文章主要提出了一种**玩家模型**，**根据玩家之前的释放技能与敌我状态来预测下一个动作模型**，实验场景**基于Aion永恒之塔**，数据由两百多位各类游戏职业玩家的6个月游戏数据为代表。根据该方法来检测战斗中这类技能组合的概率。同时提出了玩家熟练度评估函数。并由这种**玩家模型，在1对1的大量场景中进行agents之间对战**，使用玩家熟练度评估函数来得到各个职业的评分，以此来调整更新的方向。确保一定的游戏平衡性。  
  
---  
