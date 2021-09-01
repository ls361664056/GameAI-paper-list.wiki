#### **[1]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "Enhancing the monte carlo tree search algorithm for video game testing." In 2020 IEEE Conference on Games (CoG), pp. 25-32. IEEE, 2020.**  

通篇论文读下来绝对是酣畅淋漓，里面提及了多种**MCTS**的加强方法，并且新颖的将该方法用于**bug检测**上，该份应用具有更多的商业价值，但测试平台是GVGAI，因此如何推广利用AI进行bug检测到现代游戏中值得进一步的探索和开发。  
  
---
#### **[2]Ariyurek, Sinan, Aysu Betin-Can, and Elif Surer. "Automated video game testing using synthetic and human-like agents." IEEE Transactions on Games (2019).**  
  
因为在读上一篇文章时，里面的一些算法没有十分详尽的描写，我去读了一趟原作者在2019年发表的原始方法。因为内容十分详实，我花了三天才陆陆续续读完这一篇paper。对于想了解如何**利用AI进行游戏测试，寻找bug**的朋友们，这篇paper绝对是**不可错过的精品**。文章定义了**humanlike**和**Synthetic**目标和agent，定义了需要**输入的特征向量**，该文章实现了2D情况下的bug调试，文章的末尾也提及了后续的研究也将涉及到3D游戏的普及。  
  
---  
**[3]Hernandez D, Gbadamosi C T T, Goodman J, et al. Metagame Autobalancing for Competitive Multiplayer Games[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 275-282.**  
关键字：_游戏更新，自动化平衡，AI测试，多人游戏_  
本文提出了一种基于希望设计的**抽象目标**（例如胜率，策略）来**自动更新符合预期目标的游戏参数系统**，文章采用了大量利用AI进行游戏比赛的方法来测试参数并以此来逼近更新目标，这应该是目前第一个提出游戏自动化平衡的文章，文中定义的系统虽然有**测试环境简单，时间消耗过大，黑盒子过程的特点**，但作为游戏自动化平衡更新测试的雏形，相信工业界和学术界都会在此基础上涌出更优秀的作品。  
  
---  