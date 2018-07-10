![image.png](https://upload-images.jianshu.io/upload_images/10860788-b100590f82b1430a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
> 已经得到一些hypothesis和features，可以帮助预测，与我们的目标有若干的**一致性**，如何将**不同的有预测性的**hypothesis和features结合起来，让模型更好——**融合模型**
# Motivation of Aggregation
* 融合模型
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4c8ea073c894b239.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  * 选择一个最好的模型——validation
  * 融合预测结果——**投票法**或者**带权重投票**
  * 有条件的融合，与输入x有关
* 数学符号表示
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ef262e0edbc79d14.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* selection：仅依靠一个最好的g——validation
  <br>aggregation：**将多个弱学习器融合**，得到一个更好的学习器
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bafd0d5a01d40500.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **为什么aggregation会work？**
<br>aggregation可以将简单的融合，得到比较复杂的model，相当于feature transform
<br>aggregation可以选择比较中间的结果，相当于regularization
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ca8adcde00b0ee4b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Uniform Blending
* blending：gt已知，关注如何将它们融合起来
* Uniform Blending (Voting) for **Classification**
<br>所有g的权重相同，
<br>**g很不相同时才会有效果**，少数服从多数
<br>**多类别**时，统计每个类别得几票，选择票数最多的类别
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-20cd770fd56c34fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Uniform Blending for **Regression**
<br>取**平均值——更稳定**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4e6c2ad3e1132031.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* aggregation work的**前提**：g要多样（**diverse hypotheses**），要有不一样
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-67d228f7fb895f6b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 理论分析：**平方误差**
<br>g的**平均表现**比G差，最好的g与G相比的结果未知
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-150eac1296b01fab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 每一轮，从某个分布中iid采样N个样本，学习得到gt，
<br>每一轮样本不同（每次都采样），T趋于无穷时，得到g的期望值![https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D)，是对于产生样本过程的平均
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bd9918b64ec3bcb4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* gt与![https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D)的关系
<br>演算法表现的期望值=gt与共识的偏差期望值（**方差**）+共识的表现（**偏差**）
<br>uniform blending是在**减小方差**，所以演算法的平均表现有可能会变好。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0910da80949d064f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Linear and Any Blending
* Linear Blending：已知gt，投票时每一个的权重不同，为![https://latex.codecogs.com/gif.latex?%5Calpha%20_t](https://latex.codecogs.com/gif.latex?%5Calpha%20_t)，即对g**线性组合**得到G
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e4d3918a1fca9b21.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 计算![https://latex.codecogs.com/gif.latex?%5Calpha%20_t](https://latex.codecogs.com/gif.latex?%5Calpha%20_t)
<br>**先得到gt，再对gt做线性回归得到权重**，gt相当于在做**transform**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a52e6034fe83061b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* linear blending = LinModel + hypotheses as transform + **constraints**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-9446e929cded781d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 有constraints时如何求解？对于binary classification，限制条件可以忽略
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2a7a61dd9c9d67a5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Linear Blending versus Selection
<br>使用Etrain来选择g，使用Eval来计算![https://latex.codecogs.com/gif.latex?%5Calpha](https://latex.codecogs.com/gif.latex?%5Calpha)
<br>即，先使用**Dtrain**来选择![https://latex.codecogs.com/gif.latex?g%5E-](https://latex.codecogs.com/gif.latex?g%5E-)，将![https://latex.codecogs.com/gif.latex?g%5E-](https://latex.codecogs.com/gif.latex?g%5E-)线性组合使用**Dval**学习得到权重![https://latex.codecogs.com/gif.latex?%5Calpha](https://latex.codecogs.com/gif.latex?%5Calpha)，最后使用所有数据得到g代替![https://latex.codecogs.com/gif.latex?g%5E-](https://latex.codecogs.com/gif.latex?g%5E-)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a77cc89fbc630c65.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Any Blending：G(t)可以是g(t)的任何函数形式（非线性）——**Stacking**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8ff037e790f9ef22.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Blending in Practice
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-37a4a8324f1c4b34.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Bagging (Bootstrap Aggregation)——uniform
* blending的做法就是将已经得到的gt进行aggregate的操作，操作形式如下：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5d521fc4e8449592.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>learning：**一边学习gt，一边把它合起来（决定aggregate操作方式）**？
* 如何得到**不同的g**？
<br>可以选取**不同模型H**；可以设置**不同的参数**，例如GD的学习率、迭代次数n，SVM的C等；可以由**算法的随机性**得到，例如PLA、随机种子等；可以选择**不同的数据样本**，**数据的随机性**，例如cross validation的![https://latex.codecogs.com/gif.latex?g%5E-](https://latex.codecogs.com/gif.latex?g%5E-)，每一份数据可能不一样。这些方法都可能得到不同的gt。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3ad00ec86889e586.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如何利用已有的一份数据集来构造出不同的gt？
<br>首先，回顾一下之前介绍的bias-­variance，即一个演算法的平均表现可以被拆成两项，一个是所有gt的共识（bias），更稳定，一个是不同gt之间的差距是多少（variance）。其中每个gt都是需要**新的数据集**的。只有一份数据集的情况下，如何构造新的数据集？
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-de78cc9847c84fba.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 上式中计算![https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D)需要无限多个g的平均，且每个g由新的资料产生，所以为了得到![https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7Bg%7D)，需要做**两个近似**：
<br>T有限但是很大
<br>由已有数据集D构造出![https://latex.codecogs.com/gif.latex?D_t%5Csim%20P%5EN](https://latex.codecogs.com/gif.latex?D_t%5Csim%20P%5EN)，独立同分布
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cf99e7bf65fa63b6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 工具：bootstrapping，统计学工具，得到满足第二个条件的资料，**从已有数据集D中模拟出其他类似的样本Dt**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e06947014745476a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* bootstrapping的做法是**有放回的采样**，即随机选出一个样本后放回去，再采样下一个样本。随机过程！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0cbde51edc36860d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* bootstrap aggregation: Bagging，**元算法**，组合**基算法**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3c5034cb5612bfd1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8650aa3b0c0a4e14.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Bagging Pocket in Action
<br>只有当**演算法对数据样本分布的随机性比较敏感**的情况下，才有比较好的表现，因为此时才能得到不一样的g
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b0d7f576139f46ef.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)