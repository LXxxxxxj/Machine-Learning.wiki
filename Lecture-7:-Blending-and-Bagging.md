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
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a77cc89fbc630c65.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Any Blending
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8ff037e790f9ef22.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Blending in Practice
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-37a4a8324f1c4b34.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Bagging (Bootstrap Aggregation)