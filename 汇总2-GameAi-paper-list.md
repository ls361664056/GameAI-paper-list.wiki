# GAMEAI学习paper清单推荐和记录,不断更新，欢迎交流  
## Ps：顺序不重要，可以从中随意浏览，关键字是自己翻译的，有不准确的地方见谅    
### mail adress：Yexin_jinqiangyutaisui@outlook.com  
---  
**[31]Mathonat R, Boulicaut J F, Kaytoue M. A behavioral pattern mining approach to model player skills in rocket league[C]//2020 IEEE conference on games (CoG). IEEE, 2020: 267-274.**  
关键字：_火箭传说, 电竞, 玩家分析与模型化, 模式发掘, 监督学习_  
文章提出了一种**玩家匹配系统**，并在火箭传说中实现了该算法。在众多电子竞技游戏因为受到匹配机制饱受差评的市场氛围下，文章的算法可以是非常有价值了。文中将基于时间序列的玩家胜负率匹配机制加入了玩家在**游戏内技能掌握与释放情况**的因子。文章给出了**技能组合释放的数据处理，加强，标签与模式编码方法**，其中模式挖掘的代码已经开源可以得到---[传送门](https://github.com/Romathonat/RocketLeagueSkillsDetection)。并采用了多种直观的实验测试方法，实验方法值得借鉴与参考。  
  
---  
**[32]Hernandez D, Gbadamosi C T T, Goodman J, et al. Metagame Autobalancing for Competitive Multiplayer Games[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 275-282.**  
关键字：_游戏更新，自动化平衡，AI测试，多人游戏_  
本文提出了一种基于希望设计的**抽象目标**（例如胜率，策略）来**自动更新符合预期目标的游戏参数系统**，文章采用了大量利用AI进行游戏比赛的方法来测试参数并以此来逼近更新目标，这应该是目前第一个提出游戏自动化平衡的文章，文中定义的系统虽然有**测试环境简单，时间消耗过大，黑盒子过程的特点**，但作为游戏自动化平衡更新测试的雏形，相信工业界和学术界都会在此基础上涌出更优秀的作品。  
  
---  
**[33]Lucas, Simon M., Alexander Dockhorn, Vanessa Volz, Chris Bamford, Raluca D. Gaina, Ivan Bravi, Diego Perez-Liebana, Sanaz Mostaghim, and Rudolf Kruse. "A local approach to forward model learning: Results on the game of life game." In 2019 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2019.**    
关键字：_前向模型，局部前向模型，随机森林，演化算法_   
文章提及了一种局部前向模型的设计方法，聚焦在3X3的grid内实现了对未来状态的准确预测，尽管在复杂游戏中的实验结果不够满意，但是它容易泛化和方便训练的特征对是我们所期待看到的，对于实验的结果我们可以推广3X3至5X5来进一步实验，这种方法有一种好处在于尽管对未来的全局预测是不准确的，但是相较于全随机的预测，RHEA的性能提升了80%，内在的联系是尽管其评估的分数是不准确的，但是其评估的排名是有意义的，能作为一种优化输出的方法。  
  
---  
[34]Bravi, Ivan, and Simon M. Lucas. "**Rinascimento: using event-value functions for playing Splendor**." In 2020 IEEE Conference on Games (CoG), pp. 283-290. IEEE, 2020.  
关键字：_通用算法, 事件价值函数, 超参数优化_  
在游戏中我们往往容易遇到**奖励函数稀疏**的情况，这种情况下近些年的做法是鼓励agent进行explore以发现未探索到的空间，而本文则提出了一种**事件价值函数**，在状态的变化中加入游戏事件的触发作为探索的奖励，文中通过实验证明了这种方法的**鲁棒性**和**应对噪声的稳定性**，并定义了**如何设计一个事件价值函数**，**对不同复杂度的事件的性能与计算资源进行比较**。相信这种事件奖励机制能够作为稀疏奖励的解决方案之一。  
  
---  
[35]Hauck, Eduardo, and Claus Aranha. **"Automatic Generation of Super Mario Levels via Graph Grammars."** In 2020 IEEE Conference on Games (CoG), pp. 297-304. IEEE, 2020.  
关键字：_Procedural Content Generation, 图形语法，超级马里奥_  
文章提出了一种基于**图形语法的PCG算法**，成功应用于马里奥游戏，简单来说**输入人类制造的level**，**输出程序生成的levels**。在人类建立的level中，程序会采用均匀采样的方式在场景中采样设定数量的非空白地点来作为初始起点，在起点的基础上进行扩张，一旦两个扩张的区域即将重合，将生成概念连接点，基于这个概念生成一个图形pattern用于后面的generation。从实验的结果来看，生成的levels具备了**可玩性和稳定性**的特点。但该算法只考虑了模式之间的可到达性，没有考虑模式内的可到达性，因此也会生成无法穿越的场景。同时未考虑一些特殊的穿行技巧例如马里奥吞食蘑菇后可以破除坚硬石块等。该算法已**目前开源**，[传送门](https://github.com/ehauckdo/mario)    
  
---  
