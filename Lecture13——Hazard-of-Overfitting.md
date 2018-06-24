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
# Dealing with Overfitting