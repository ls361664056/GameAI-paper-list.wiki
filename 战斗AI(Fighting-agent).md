#### **[1]Ye, Chang, Ahmed Khalifa, Philip Bontrager, and Julian Togelius. "Rotation, translation, and cropping for zero-shot generalization." In 2020 IEEE Conference on Games (CoG), pp. 57-64. IEEE, 2020.**  
这是一篇有关**深度强化学习机制改进**的paper，近年来的研究表明，对于深度强化学习网络而言，**第一人称视角的游戏比第三人称静态视角的游戏更容易学习到动作对环境的影响**，从这个观点出发，作者对输入给神经网络的**游戏图片进行了数据加强**，将静态的第三人称游戏图片转化为了**以agent为中心的图片**，方便网络更好的学习，并统计了相关的结果，这篇论文通俗易懂，而且观点相当新颖，值得研究者们进一步对深度强化学习的数据加强做更长远的研究。 

---  
#### **[2]Xu, Yunqiu, Ling Chen, Meng Fang, Yang Wang, and Chengqi Zhang. "Deep Reinforcement Learning with Transformers for Text Adventure Games." In 2020 IEEE Conference on Games (CoG), pp. 65-72. IEEE, 2020.**
读了这一篇paper后才惊讶的发现**NLP**也可以应用在游戏领域。作者提出了深度强化学习在**文字游戏或是互动小说游戏领域**的应用，在Q-learning网络前对收到的文字数据使用了**Transformer**模型来输出动作至Q-learning，并对该transformer提出了自己的改动，分别是对LTSM单元中**subnetwork的先后顺序调整排序**，多个网络块之间**参数共享**，利用**门结构**对各个网络块的输出进行调整。这篇文章给释放了一个很强力的信号就是，纯粹文字搭建起来的游戏,神经网络也能很好的理解并完成游戏的任务。  
  
---  
#### **[3]Mnih, Volodymyr, Koray Kavukcuoglu, David Silver, Alex Graves, Ioannis Antonoglou, Daan Wierstra, and Martin Riedmiller. "Playing atari with deep reinforcement learning." arXiv preprint arXiv:1312.5602 (2013).**  
**DQN**的全文，**可以作为深度强化学习的入门paper**，当然前提是需要掌握Q-learning，这篇文章可谓是详尽描写了DQN的网络结构与数据输入，后来的深度强化学习方法或多或少有DQN的影子。  
  
---  