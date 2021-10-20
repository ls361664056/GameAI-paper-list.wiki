# 生成内容（PCG）  
> PCG是近年来最受工业界关注的AI应用之一，对于游戏开发者来说，设计一款游戏是耗时且复杂的，PCG的目标是利用AI去自动生成内容，例如超级马里奥中的新关卡，无主之地中数百万种枪械的生成，网络游戏中的NPC表情呈现等。PCG的商业价值是切实的，可以实实在在地解放游戏设计者的劳动力。也许在未来我们可以实现利用PCG生成一个完整的游戏。  
  
---  
[1]Torrado, Ruben Rodriguez, Ahmed Khalifa, Michael Cerny Green, Niels Justesen, Sebastian Risi, and Julian Togelius. "**Bootstrapping conditional gans for video game level generation.**" In 2020 IEEE Conference on Games (CoG), pp. 41-48. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_32.pdf)]  
关键字：_GAN, Conditional Embedding, Self-Attention, 自拓展, GVG Framework,PCG_  
  
该篇paper采用了**conditional embedding self-attention GAN**来**生成新的地图**，paper里比较简单的使用了2D的GVGAI框架，但是对于GAN结构的改进和实验结果都令人眼前一亮，**attention机制的加入使得GAN的输出变得相对稳定，里面提到的条件嵌入模型使输出地图的可玩几率得到提升，同时将可玩与冗余度低的输出作为数据添加到训练集中一定程度上缓解了游戏数据集不足的问题**，同时从实验例子上可以学习**游戏数据的representation**。**K-means**也在paper中扮演对输出**地图分级**的角色。另外，对于如何**检测该地图是否可玩**，作者也在例子中粗略提出了自己的算法。但如何应用该算法到如今越发复杂的游戏中仍然值得讨论，例如如何使得一个复杂的3D游戏拥有一种简单的representation值得学者们和开发者更进一步的研究。  

---  
[2]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "**Automated video game testing using synthetic and human-like agents**." IEEE Transactions on Games (2019). 
关键字：_自动游戏测试，蒙特生成的地图多样性将过于依赖初始的场景语料库。当然好处也显而易见，这种生成途径与GAN相比稳定性有很强才陆陆续续读完这一篇paper。对于想了解如何**利用AI进行游戏测试，寻找bug**的朋友们，这篇paper绝对是**不可错过的精品**。文章定义了**humanlike**和**Synthetic**目标和agent，定义了需要**输入的特征向量**，该文章实现了2D情况下的bug调试，文章的末尾也提及了后续的研究也将涉及到3D游戏的普及。  

---  
[3]Y. Song, H. Kim, T. Yoo, B. -c. Bae and Y. -G. Cheong, "**An Intelligent Storytelling System for Narrative Conflict Generation and Resolution**," 2020 IEEE Conference on Games (CoG), 2020, pp. 192-197, doi: 10.1109/CoG47356.2020.9231592.[[pdf](https://ieee-cog.org/2020/papers/paper_69.pdf)]  
关键字：_故事生成, 矛盾, 计划, 因果威胁_  
  
本文叙述了一套**游戏故事冲突制造与解决系统**，从矛盾推动游戏情节的角度来完整的定义了游戏中故事情节的发展，这对于读者理解RPG等游戏的情节发展与设计起到了一个理论性解释的帮助。文章定义了游戏中的矛盾冲突与解决方案，整体阅读非常流畅清晰，篇幅也不长。极力推荐学习RPG情节设计的朋友去阅读。  
  
---  
[4]Cook M. **Procedural Generation and Information Games**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 253-260.[[pdf](https://arxiv.org/pdf/2004.01768)]    
关键字：_过程生成, information games_  
  
本文叙述了**环境解密类游戏内容生成**的系统设计方法，文章明确定义了Information Game，提出了两个基于其设计思想设计的游戏，并分别对这两个游戏的生成方法和玩家反馈做了剖析，总体而言没有过多涉及具体算法，但保证了设计思维的顺畅性。除开设计的游戏之外，文章也对PCG的应用也做出了相应的例举。可以期待信息游戏未来的进一步发展  
  
---  
[5]Hernandez D, Gbadamosi C T T, Goodman J, et al. **Metagame Autobalancing for Competitive Multiplayer Games**[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 275-282.[[pdf](https://eprints.whiterose.ac.uk/162107/1/Autobalancing_CoG_paper_3_.pdf)]  
关键字：_游戏更新，自动化平衡，AI测试，多人游戏_  
本文提出了一种基于希望设计的**抽象目标**（例如胜率，策略）来**自动更新符合预期目标的游戏参数系统**，文章采用了大量利用AI进行游戏比赛的方法来测试参数并以此来逼近更新目标，这应该是目前第一个提出游戏自动化平衡的文章，文中定义的系统虽然有**测试环境简单，时间消耗过大，黑盒子过程的特点**，但作为游戏自动化平衡更新测试的雏形，相信工业界和学术界都会在此基础上涌出更优秀的作品。  
  
---  
[6]Hauck, Eduardo, and Claus Aranha. "**Automatic Generation of Super Mario Levels via Graph Grammars.**" In 2020 IEEE Conference on Games (CoG), pp. 297-304. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_105.pdf)]  
关键字：_Procedural Content Generation, 图形语法，超级马里奥_  
文章提出了一种基于**图形语法的PCG算法**，成功应用于马里奥游戏，简单来说**输入人类制造的level**，**输出程序生成的levels**。在人类建立的level中，程序会采用均匀采样的方式在场景中采样设定数量的非空白地点来作为初始起点，在起点的基础上进行扩张，一旦两个扩张的区域即将重合，将生成概念连接点，基于这个概念生成一个图形pattern用于后面的generation。从实验的结果来看，生成的levels具备了**可玩性和稳定性**的特点。但该算法只考虑了模式之间的可到达性，没有考虑模式内的可到达性，因此也会生成无法穿越的场景。同时未考虑一些特殊的穿行技巧例如马里奥吞食蘑菇后可以破除坚硬石块等。该算法已**目前开源**，[传送门](https://github.com/ehauckdo/mario)    
  
---   
[7]van Aanholt, Levi, and Rafael Bidarra. "**Declarative procedural generation of architecture with semantic architectural profiles.**" In 2020 IEEE Conference on Games (CoG), pp. 351-358. IEEE, 2020.[[pdf](https://ieee-cog.org/2020/papers/paper_129.pdf)]  
关键字：_Procedural Content Generation, 建筑, 瓦片单元解决器_  
  
本文提出一种城市内3D建筑的**PCG**方法，通过对5X5X4的单元瓦片的组合，输入空间尺寸的定义，和标签的叙事表达，**该方法可以可控的有效的生成连通性的建筑空间**，通过瓦片集，连通域，与连通约束条件的定义方法构成shape集，在由shape进一步递归生成建筑模型。  
  
---  
[8]Summerville, Adam, Sam Snodgrass, Matthew Guzdial, Christoffer Holmgård, Amy K. Hoover, Aaron Isaksen, Andy Nealen, and Julian Togelius. "**Procedural content generation via machine learning (PCGML).**" IEEE Transactions on Games 10, no. 3 (2018): 257-270. [[pdf](https://arxiv.org/abs/1702.00539)]  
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
[9]González-Duque, Miguel, et al. "**Finding Game Levels with the Right Difficulty in a Few Trials through Intelligent Trial-and-Error.**" 2020 IEEE Conference on Games (CoG). IEEE, 2020. [[pdf](https://arxiv.org/abs/2005.07677)]  
关键字：_动态难度调节，贝叶斯优化，MAP-elites算法，智能试错_  
  
文章**对动态难度调节提出了更加抽象的解释**，将地图紧凑性，敌人密集度等抽象不易衡量的概念**使用MAP-elites进行投射估计**，并利用鲁棒性强的不同类型bot的胜率来衡量难度，并**利用贝叶斯优化最大程度减少实验的次数**，将胜率向60%靠近。  
  
---    
[10]Lin, Z., M.O.Riedl. "**A Framework for Plug-and-Play Controllable Story Generation with Sketches.**" 2021 Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment.[[pdf](https://ojs.aaai.org/index.php/AIIDE/article/download/18891/18656/22657)]  
关键字：_即插即用, 预训练语言模型, PCG_  
  
本文定义了一个即插即用的内容生成框架，相比传统的语言模型，有以下好处：
1. 可以在任何语言模型的逻辑输出做工作
2. 通过允许连续的向着特定的控制代码转变，促进对生成句子的精细控制
3. 允许在重叠的语境中提供代表风格和主题约束的多个控制代码。这些控制代码可以混合在一起，生成符合多种风格或主题约束的内容。 
  
---  
