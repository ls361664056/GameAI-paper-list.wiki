#### **[1]Bamford, Chris, and Simon M. Lucas. "Neural Game Engine: Accurate learning of generalizable forward models from pixels." In 2020 IEEE Conference on Games (CoG), pp. 81-88. IEEE, 2020.**  
这篇是出自在下学校的paper，有关于**forward model(FM)**的一种方法，forward model是游戏AI中一种重要的模型，对其输入目前的**游戏状态representation**以及即将**执行的动作**，它将**返回预估的下一个游戏状态**，这种游戏状态仿真是几乎是所有agent必备的。这篇paper提出了一种**基于pixels的FM**，即输入游戏的图像与动作，输出下一阶段的图像，不过本文的局限性在于，**这种方法模拟的FM只适用于2D的网格类游戏**。通过**结合深度强化学习以及神经GPU**的方法，该FM模型在通用性与准确性上得到了很好的效果。对于已经了解FM并想进一步探索FM的朋友，这篇paper不失为一篇好文章~  
  
---   
**[2]Lucas, Simon M., Alexander Dockhorn, Vanessa Volz, Chris Bamford, Raluca D. Gaina, Ivan Bravi, Diego Perez-Liebana, Sanaz Mostaghim, and Rudolf Kruse. "A local approach to forward model learning: Results on the game of life game." In 2019 IEEE Conference on Games (CoG), pp. 1-8. IEEE, 2019.**    
关键字：_前向模型，局部前向模型，随机森林，演化算法_   
文章提及了一种局部前向模型的设计方法，聚焦在3X3的grid内实现了对未来状态的准确预测，尽管在复杂游戏中的实验结果不够满意，但是它容易泛化和方便训练的特征对是我们所期待看到的，对于实验的结果我们可以推广3X3至5X5来进一步实验，这种方法有一种好处在于尽管对未来的全局预测是不准确的，但是相较于全随机的预测，RHEA的性能提升了80%，内在的联系是尽管其评估的分数是不准确的，但是其评估的排名是有意义的，能作为一种优化输出的方法。  
  
---  
