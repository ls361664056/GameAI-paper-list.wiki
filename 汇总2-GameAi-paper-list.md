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