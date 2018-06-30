![image.png](https://upload-images.jianshu.io/upload_images/10860788-04b9416fef79898b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Large-Margin Separating Hyperplane
* **linear classification**，对于**线性可分**的情况，我们可以使用**PLA/pocket算法**用**直线、平面或者超平面**把正负类分开。
  >数学上，将数据的特征x**加权**计算分数，与0比较后决定分类

  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-8a404ad56131752d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 对于线性可分的数据，划分的直线（超平面）并**不唯一**。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-85be358eefa2c0a5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. 使用PLA进行划分时，具有**随机性**。
  > 2. 都满足VC bound要求，模型复杂度![https://latex.codecogs.com/gif.latex?%5COmega%20%28H%29](https://latex.codecogs.com/gif.latex?%5COmega%20%28H%29)是一样的，即具有一定的泛化能力。
  > 3. 但是右边的划分更好，为什么？
* 简单的解释
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c6756c4e84200c2c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-63e5275973f5726d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. ![https://latex.codecogs.com/gif.latex?x_n](https://latex.codecogs.com/gif.latex?x_n)：训练数据，x：测试数据，与训练数据**相近**，但是由于测量误差、数据收集等原因，测量数据与训练数据会有一点点偏差，所以，希望对与训练数据有些许偏差的测试数据也能正确分类。
  > 2. 若要保证对未知的测量数据也能进行正确分类，最好让分类直线距离正类负类的点都有一定的距离。
  > 3. 这样能让每个样本点附近的圆形区域是“安全”的。圆形区域越大，表示分类直线**对测量数据误差的容忍性**越高，越“安全”。
  <br>**圆形区域半径**：点距离分类直线的最小距离
  > 4. 左边分类线与右边分类线的最大差别：对**测量误差的容忍度**不同
  > 5. 如果每一笔训练资料距离分类线越远的话，就表示分类线可以忍受更多的测量误差（noise）。**noise是造成overfitting的主要原因，而测量误差也是一种noise**。
  > 6. 所以，如果**分类线**对测量误差的容忍性越好的话，表示这是一条不错的分类线。那么，我们的**目标就是找到这样一条最“健壮”的线**，即**距离数据点越远越好**。
* 线与点有多远：比较“胖”，能容忍误差，**robustness=离线最近的点到线的距离，margin**
* Large-Margin Separating Hyperplane
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6ae90584d41f25cc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>目的就是找到使margin最大时对应的w值，所以，满足如下两个条件：（转化为**最优化问题**）
  > 1. 分类正确，即所有![https://latex.codecogs.com/gif.latex?y_nw%5ETx_n%3E0](https://latex.codecogs.com/gif.latex?y_nw%5ETx_n%3E0)（同号）
  > 2. margin（边界）最大化
# Standard Large-Margin Problem
* 求解最优化问题
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-338af6e14384b838.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 首先需要计算每个点到直线(平面)的距离
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-611b75d006c55961.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **平面->分类面**：分类面需要**满足条件1**，所以可以去掉绝对值：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-51fe1911c472ca4a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **分类面->特殊的分类面**，更简化：同一个分类面上的线可以用不同的方程式来表达，所以对w, b进行缩放不会产生影响。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-75a2c278b3b0a05f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Standard Large-Margin Hyperplane Problem**：放松约束条件，最小的=1——>每一个都大于等于1（必要条件）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-980bdcaad655797f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Support Vector Machine
# Reasons behind Large-Margin Hyperplane