![image.png](https://upload-images.jianshu.io/upload_images/10860788-cc4e012f8814dc36.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>特征转换：以额外的模型复杂度为代价，易造成过拟合问题！
# What is Overfitting?
* Bad Generalization：
<br>Ein很低，但是Eout很大，不能举一反三（发生在**VC Dimension很大**的时候）
* Bad Generalization and Overfitting
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c50f3a0544618332.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. Bad Generalization：指Ein低，Eout高
  2. overfitting：指Ein变低但是Eout变高的过程！
* Cause of Overfitting: A Driving Analogy
  1. power太多（VC dimension太大）
  2. 有noise
  3. 训练样本数量N不够
# The Role of Noise and Data Size
* 实验事实：二阶的模型比十阶模型泛化能力更好，即使需要解决的问题是高阶的，即**简单的学习模型反而能表现的更好！**
* 解释：**学习曲线**（Ein和Eout随数据量N的变化趋势，其中d为模型阶次）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1f128b7b2d64602e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-41ee184a1c705ce7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 在本实验中，数据量N不大，即对应于上图中的灰色区域：左图，d=2，Ein与Eout相对来说比较接近；右图，d=10，Ein很小，而Eout很大。
* 值得一提的是，如果数据量N很大的时候，上面两图中Ein和Eout都比较接近，但是对于高阶模型，z域中的特征很多的时候，需要的样本数量N很大，且容易发生**维度灾难**。
* 当目标函数阶数很高时（50阶），即使在没有外部noise的情况下，由于**模型很复杂**，复杂度本身就会引入一种‘noise’，此时2阶模型仍然比10阶模型表现好！
# Deterministic Noise
* 什么时候小心overfit会发生
* 假设数据由两部分组成：目标函数f(x)，Qf阶多项式；噪声，服从高斯分布，![https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D](https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D)表示噪声的**强度**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-06646ac76c4e4e5a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 三个变量：数据量N，噪声强度![https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D](https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D)，f(x)阶数Qf。
* 实验研究(N, ![https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D](https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D)),
 (N, Qf)对overfit的影响。Ein(g10)一定小于Ein(g2)，所以overfit measure: Eout(g10)-Eout(g2)
* 实验结果：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c18a254eb71ce9aa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 结果表明：
  1. **stochastic noise**：随机产生，高斯噪声，由强度![https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D](https://latex.codecogs.com/gif.latex?%5Csigma%20%5E%7B2%7D)衡量
  2. **deterministic noise**：固定的，可以计算出来的，由f(x)阶数Qf衡量，模型复杂度。如果目标函数f(x)的复杂度很高的时候，那么跟有noise也没有什么两样。因为目标函数很复杂，那么再好的hypothesis都会跟它有一些差距，这种差距就是deterministic noise。
  3. deterministic noise与stochastic noise不同，但是效果一样。其实deterministic noise类似于一个**伪随机数发生器**，它不会产生真正的随机数，而只产生伪随机数。它的值与hypothesis有关，更复杂的hypothesis set时，deterministic noise理论上会变小，但是由于excessive power变大，所以overfit仍然会变大；且固定点x的deterministic noise值是固定的。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-359810be6a136ce3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  4. excessive power：VC dimension很大
  5. 所以导致overfit发生的四个因素：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ecb09605e6d20dfa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Dealing with Overfitting
* Driving Analogy Revisited
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0f06ed9968fdc8c3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Data Cleaning/Pruning
<br>对训练数据集里**label明显错误**的样本进行**修正**（data cleaning），或者把错误的样本看成是**noise**，进行**剔除**（data pruning）
<br>data cleaning/pruning关键在于如何准确寻找label错误的点或者是noise的点，而且如果这些点相比训练样本N很小的话，这种处理效果不太明显。
* Data Hinting
<br>是针对**N不够大**的情况，如果没有办法获得更多的训练集，那么data hinting就可以对已知的样本进行**简单的处理、变换**，从而获得更多的样本。
<br>对于图片，可以进行平移、旋转等变换，从而让N丰富起来，达到**扩大训练集**的目的。——virtual examples
<br>但是要**注意**一点的就是，新获取的virtual examples可能不再是iid来自于某个distribution。所以新构建的virtual examples要尽量合理，不能太偏离原来的distribution，且是独立同分布的。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-124deed1e115a351.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)