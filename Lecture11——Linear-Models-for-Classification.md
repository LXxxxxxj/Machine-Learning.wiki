![image.png](https://upload-images.jianshu.io/upload_images/10860788-68ef1ec8a5c63114.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Linear Models for Binary Classification
* Linear Models Revisited：因为linear classification的0/1error不好优化，所以希望使用linear regression或者logistic regression来做linear classification
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-060859c31ec4bd64.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Error Functions Revisited
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99da7b79377039ed.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>ys**物理意义**：y表示correctness，s表示score，ys：correctness score越大表示y与s同号（正）
* Visualizing Error Functions：
  1. 当ys>>1时，linear regression的平方损失会很大，不符合0/1 error的特点，但是可以说**当平方误差很小时，0/1 error也会很小**，在ys=1左右很小的区域内，0/1 error与平方损失近似
  2. logistic regression的交叉熵损失与0/1 error吻合得很好，但是不是在任何时候都大于0/1 error
  3. 将交叉熵损失取为以2为底，此时在ys=0时，交叉熵损失与0/1损失相等，且任何时候都大于0/1 error——scaled ce
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-065851e8f93710b4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-395d6df3ca7e1563.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Theoretical Implication of Upper Bound：优化交叉熵损失，同样也会减小0/1 error
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-735f0e23d2e43ff0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Regression for Classification
  1. **使用linear regression来初始化w，然后再使用logistic regression或者PLA/Pocket来优化**
  2. **logistic regression优于pocket**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-55315cb071a6c57c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Stochastic Gradient Descent
* Two **Iterative** Optimization Schemes
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bcbc7106d724e5b5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. PLA：每次迭代只看一个点
  2. Logistic Regression：每次迭代看所有点
  3. 如何使Logistic Regression与PLA一样快？
* Logistic Regression Revisited
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2b83da74d0fd046b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. **随机过程的平均**：随机取n<N个点，然后对这n个点平均，期望值接近N个点的平均
  2. **stochastic gradient**：随机取**一个点**，作为N个点的平均
* Stochastic Gradient Descent (SGD)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5b9eb942862e6a5b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 随机梯度=真实梯度+零均值噪声
  2. 足够的迭代之后，真实的梯度平均与随机梯度平均近似
  3. 简单，计算快，适用于资料量很大或者资料是一笔一笔来（online learning）的情况
  4. 缺点：不稳定
* SGD logistic regression与PLA
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f767f1f5269d900d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. SGD logistic regression = soft PLA：不是有错才更新，而是根据错误的多少来更新，错越多，更新越多！
  2. PLA = SGD logistic regression with ![https://latex.codecogs.com/gif.latex?%5Ceta%20%3D1](https://latex.codecogs.com/gif.latex?%5Ceta%20%3D1) when ![https://latex.codecogs.com/gif.latex?w_%7Bt%7D%5E%7BT%7Dx_%7Bn%7D](https://latex.codecogs.com/gif.latex?w_%7Bt%7D%5E%7BT%7Dx_%7Bn%7D) large：当![https://latex.codecogs.com/gif.latex?w_%7Bt%7D%5E%7BT%7Dx_%7Bn%7D](https://latex.codecogs.com/gif.latex?w_%7Bt%7D%5E%7BT%7Dx_%7Bn%7D)很大的时候，sigmoid函数输出为1
  3. 迭代停止条件：
<br>Gradient Descent：梯度为0
<br>SGD：（相信）迭代足够多次数之后会收敛
  4. **步长**（学习率）如何决定？（0.1附近——0.1126）
# Multiclass via Logistic Regression
* Multiclass Classification：是非题->选择题，常应用于**识别**问题
* Idea：应用binary classification，每次分一个类别——n个类别，n个分类器
> 此时，可以分为三类：可以完全确定类别的地方（n个分类器无重叠），不确定的地方：n个分类器有重叠的地方和n个分类器都没有涉及到的地方
* Solution：做soft分类，不再说Yes/No，而是考虑**可能性**！P(y|x)
> 1. 此时，边界变得模糊，边界处几率小，取几率最大的那个——然后可以组合n个soft分类器
> 2. 几率由sigmoid函数计算得到，由于sigmoid函数单调增，所以在比较大小时可以只考虑![https://latex.codecogs.com/gif.latex?w%5E%7BT%7Dx](https://latex.codecogs.com/gif.latex?w%5E%7BT%7Dx)
> 3. 下图中，k表示第k个分类器
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-45d4f491aa8244d7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **One-Versus-All (OVA)算法**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-82778a7930e2abd9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 优点：效率高，可以并行处理；只要是类似于logistic regression的演算法都可以使用（输出是[0,1]之间的实数，或者输出可以用于比较大小）
  2. 缺点：类别很多时，出现类别不均衡的概率会很大——比如只有很少的负类，此时算法只要预测为正类准确率就会很高
  3. **个别的估计**，没有考虑几率之和为1等因素——multinomial (‘coupled’) logistic regression有考虑这些问题，可能会得到更好的估计
# Multiclass via Binary Classification
* 解决类别不均衡的问题：从所有类别中选择两个类别进行分类（one versus one而不是one versus all，Pairwise），一共有![https://latex.codecogs.com/gif.latex?C_%7Bn%7D%5E%7B2%7D](https://latex.codecogs.com/gif.latex?C_%7Bn%7D%5E%7B2%7D)个分类器
* 如何**组合**？投票
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-43484d4995dd04b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **One-versus-one (OVO)算法**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fdb4c2f0c627f1c8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 有效率，使用的资料量少，稳定，可以和任何binary classification算法搭配（general）
  2. more space, slower prediction, more training