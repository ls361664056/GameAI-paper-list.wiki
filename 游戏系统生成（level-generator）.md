#### **[1]Torrado, Ruben Rodriguez, Ahmed Khalifa, Michael Cerny Green, Niels Justesen, Sebastian Risi, and Julian Togelius. "Bootstrapping conditional gans for video game level generation." In 2020 IEEE Conference on Games (CoG), pp. 41-48. IEEE, 2020.**  
  
该篇paper采用了**conditional embedding self-attention GAN**来**生成新的地图**，paper里比较简单的使用了2D的GVGAI框架，但是对于GAN结构的改进和实验结果都令人眼前一亮，**attention机制的加入使得GAN的输出变得相对稳定，里面提到的条件嵌入模型使输出地图的可玩几率得到提升，同时将可玩与冗余度低的输出作为数据添加到训练集中一定程度上缓解了游戏数据集不足的问题**，同时从实验例子上可以学习**游戏数据的representation**。**K-means**也在paper中扮演对输出**地图分级**的角色。另外，对于如何**检测该地图是否可玩**，作者也在例子中粗略提出了自己的算法。但如何应用该算法到如今越发复杂的游戏中仍然值得讨论，例如如何使得一个复杂的3D游戏拥有一种简单的representation值得学者们和开发者更进一步的研究。  

---  
#### **[2]Green, Michael Cerny, Luvneesh Mugrai, Ahmed Khalifa, and Julian Togelius. "Mario level generation from mechanics using scene stitching." In 2020 IEEE Conference on Games (CoG), pp. 49-56. IEEE, 2020.**  
这篇paper研究了**使用遗传算法实现马里奥地图的生成**，100多个预先定义的**场景片段语料库data被相应的运动轨迹（游戏机制）去represent**，作为遗传算法的基因片段去生成新的地图，并**定义了基因变异方法与评估函数**，但是个人认为这种方法生成的地图多样性将过于依赖初始的场景语料库。当然好处也显而易见，这种生成途径与GAN相比稳定性有很强的保障。   

---  