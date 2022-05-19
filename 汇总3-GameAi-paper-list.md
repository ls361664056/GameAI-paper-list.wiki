# GAMEAI学习paper清单推荐和记录,不断更新，欢迎交流  

## Ps：顺序不重要，可以从中随意浏览，关键字是自己翻译的，有不准确的地方见谅    

### mail adress：Yexin_jinqiangyutaisui@outlook.com  

---

|                          | 简述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| paper                    | [61]Yunsheng Zhang, Dong Yan, Bei Shi, Haobo Fu, Qiang Fu, Hang Su, Jun Zhu, Ning Chen: **Combining Tree Search and Action Prediction for State-of-the-Art Performance in DouDiZhu.** ijcai 21 清华和腾讯的工作 |
| 获取地址                 | [ijcai](https://www.ijcai.org/proceedings/2021/470)          |
| 分类/解决了什么问题      | 将AlphaZero算法扩展到斗地主游戏上                            |
| 相关工作                 | AlphaZero                                                    |
| 性质/优势与缺点          | 是看到的第一个把AlphaZero算法扩展到非完美信息博弈环境下的文章，并且效果达到SOTA。 |
| 主要实现方法（核心思想） | 之前的MCTS关注于节点信息，这里将其扩展为Action-Prediction MCTS，节点代表公共信息（观众视角下的历史记录），专注于动作预测。己方节点的action选取由puct得到，其他玩家的直接由网络输出采样得到。 |
| 实验环境简述             | 与有经验的人类玩家对弈294盘，与之前的斗地主AI比较elo分       |
| 实验比较对象             | 有经验的人类玩家，之前的斗地主AI                             |