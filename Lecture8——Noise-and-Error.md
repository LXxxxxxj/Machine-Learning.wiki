![image.png](https://upload-images.jianshu.io/upload_images/10860788-065d19d49bd9d1bc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/10860788-46701b453df01041.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Noise and Probabilistic Target
* Data Sets的Noise一般有三种情况:
  1. 由于**人为因素**，正类被误分为负类，或者负类被误分为正类；
  2. **同样特征的样本**被模型分为不同的类；
  3. **样本的特征被错误记录和使用**。

![image.png](https://upload-images.jianshu.io/upload_images/10860788-725626b92eb931a8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Deterministic**：数据集确定，没有Noise。
<br>**Probabilistic Marbles**：有Noise之后，在某点处不再是确定分布，而是概率分布，即对每个(x，y)出现的概率是**P(y|x)**。
**y不再等于f(x)，而是同样由取样得到（i.i.d.）**
  
![image.png](https://upload-images.jianshu.io/upload_images/10860788-fc11099b091da43b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Target Distribution**：P(y|x)，**目标分布**，它实际上告诉我们**最好的选择**是什么，同时伴随着多少noise。
<br>**P(x)**：哪些点是重要的，P(x)大表示经常可以被采样到
<br>**P(y|x)**：最理想的mini-target

![image.png](https://upload-images.jianshu.io/upload_images/10860788-8446654020d8fe22.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 新的学习流程图:

![image.png](https://upload-images.jianshu.io/upload_images/10860788-f21681fed047d23a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Error Measure
* 衡量g与f接近程度：![https://latex.codecogs.com/png.latex?E_%7Bout%7D](https://latex.codecogs.com/png.latex?E_%7Bout%7D)
* 一般的误差测量形式：E(g,f)
* g对错误的衡量有三个特性：
  1. out-­of-sample：样本外的未知数据
  2. pointwise：对每个数据点x进行测试，最后进行抽样平均
  3. classification：看prediction与target是否一致，classification error通常称为 **0/1 error**
* PointWise error measure
  1. 对数据集的每个点**计算错误**并计算平均。
  2. 有noise时，f(x)->y~p(y|x)
  3. 机器学习中最常用也是最简单的一种错误衡量方式，未来课程中，我们主要考虑这种方式
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-82899b91b520c682.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  4. 两种方式：
<br>**0/1 error**：对/错，常用于**分类**
<br>**squared error**：预测与真实标签的接近程度，用于**回归**，实数问题，关心的是错误的距离，而不是对错
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dfe42536375d1e6c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Ideal Mini­-Target：由**P(y|x)和err共同决定**
  1. 0/1 error：选择P(y|x)最大的值
  2. squared error：选择加权平均值
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fba2942f2da4d13e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Learning Flow with Error Measure：VC的推导和思想适用于几乎所有的H和err（稍作修改，回归问题，多元分类等等）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5895bb50fbbb88c9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>绝对值误差：L1误差，选择the weighted median值
# Algorithmic Error Measure
* Error有两种：false accept和false reject
  1. 0/1 error对于这两种错误平等对待
  2. 但是，根据不同的机器学习问题，false accept和false reject应该有不同的权重，这和实际情况是符合的，比如是超市优惠，那么false reject应该设的大一些；如果是安保系统，那么false accept应该设的大一些。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5e0dd146c4aa756e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 机器学习演算法A的cost function error估计有多种方法，真实的err一般难以计算，常用的替代方法有plausible或者friendly，根据具体情况而定
  1. plausible：找一些有意义的错误衡量，noise的量很少，**可以说服自己**，不好设计演算法
  2. friendly：好设计演算法，闭式解，凸优化，**好做**
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dcd2cbd3771216e7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Learning Flow：err，真正的目标；![https://latex.codecogs.com/png.latex?%5Cwidehat%7Berr%7D](https://latex.codecogs.com/png.latex?%5Cwidehat%7Berr%7D)：使演算法能够更好地优化的误差（好做）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-265fea05efb6fe4e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Weighted Classification
* 实际上，机器学习的Cost Function即来自于这些error，也就是算法里面的迭代的**目标函数**，通过优化使得Error（Ein）不断变小。
* cost function中，false accept和false reject赋予不同的权重，在演算法中体现。对不同权重的错误惩罚，可以选用**virtual copying**的方法，转化为0/1 error问题
* 调整这些**权重**也许可以解决**数据不平衡**问题
<br> ![image.png](https://upload-images.jianshu.io/upload_images/10860788-1ac19c25c812ff5d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)