我们一般很难解释Agent的性格和行为，因为AI算法的黑盒子特性，但是通过一些第三方的方法，我们可以脱离算法本身去评估分析他们。  
---  
**[1]Zhou Y, Li W. Discovering of Game AIs’ Characters Using a Neural Network based AI Imitator for AI Clustering[C]//2020 IEEE Conference on Games (CoG). IEEE, 2020: 198-205.**  
本文作者是北大研究生周昱杉，目前已经在游戏算法领域发表多篇高质量文章，本文提出了利用**基于神经网络（MLP、CNN）的imitator去模仿agent**并通过**设计的评估函数来**得到一个IMI值**表示该Agent是否容易模仿**，**利用IMI值对AI方法进行聚类划分**，对分类的AI方法进行性格特征的评估，提出了一种**脱离agent算法**，通过**第三者网络**来对agent分类的方法。文中目前只涉及了agent**二分类**，留给我们思考的是如何设计更高纬度的IMI值去进行更深层次的聚类划分以及imitator更好的网络结构。
  
---  
**[2]Kantharaju, Pavan, and Santiago Ontañón. "Discovering meaningful labelings for RTS game replays via replay embeddings." In 2020 IEEE Conference on Games (CoG), pp. 160-167. IEEE, 2020.**  
该论文叙述了一种无监督学习方式自动给replay中的数据进行标注，作者提出了一种Replay Encode Module(REM)来将Replay的数据转化为n维的numerical vector,后续采用K-medoids方法对生成的feature做标签。该方法需要提供Gamestate的representation与动作的字符串，字符串通过Word2Vec与BiLSTM生成全序列动作的数字representation，与gamestate串联后进过2个BiLSTM与FN生成与输入维度匹配的numerical vector。但该方法的缺点在于目前大多数的3D游戏很难提供准确的GameState，学习的输入并非来自录像，而是游戏日志，需要提供具体的动作，而且自动生成的标签也需要研究者去解读其意义。