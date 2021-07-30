#### **[1]Bamford, Chris, and Simon M. Lucas. "Neural Game Engine: Accurate learning of generalizable forward models from pixels." In 2020 IEEE Conference on Games (CoG), pp. 81-88. IEEE, 2020.**  
这篇是出自在下学校的paper，有关于**forward model(FM)**的一种方法，forward model是游戏AI中一种重要的模型，对其输入目前的**游戏状态representation**以及即将**执行的动作**，它将**返回预估的下一个游戏状态**，这种游戏状态仿真是几乎是所有agent必备的。这篇paper提出了一种**基于pixels的FM**，即输入游戏的图像与动作，输出下一阶段的图像，不过本文的局限性在于，**这种方法模拟的FM只适用于2D的网格类游戏**。通过**结合深度强化学习以及神经GPU**的方法，该FM模型在通用性与准确性上得到了很好的效果。对于已经了解FM并想进一步探索FM的朋友，这篇paper不失为一篇好文章~  
  
--- 