![image.png](https://upload-images.jianshu.io/upload_images/10860788-a45b94157e594daf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Linear Regression Problem
* 银行是否发放信用卡（是非题）->信用额度（实数，回归问题）
* 顾客资料x，用权重w进行加权后直接输出
<br>![https://latex.codecogs.com/gif.latex?h%28x%29%3D%20%5Csum_%7Bi%3D0%7D%5E%7Bd%7Dw_%7Bi%7Dx_%7Bi%7D%3Dw%5E%7BT%7Dx](https://latex.codecogs.com/gif.latex?h%28x%29%3D%20%5Csum_%7Bi%3D0%7D%5E%7Bd%7Dw_%7Bi%7Dx_%7Bi%7D%3Dw%5E%7BT%7Dx)
* 线性回归的预测函数取值在**整个实数空间**，这跟线性分类不同。
* 在一维或者多维空间里，线性回归的目标是找到一条**直线**（对应一维）、一个**平面**（对应二维）或者更高维的**超平面**，使样本集中的点更接近它，也就是**残留误差Residuals**最小化。(最小化Ein，m个样本)
<br>![https://latex.codecogs.com/gif.latex?E_%7Bin%7D%3D%5Cfrac%7B1%7D%7Bm%7D%5Csum_%7Bj%3D1%7D%5E%7Bm%7D%28w%5E%7BT%7Dx%5E%7B%28j%29%7D-y%5E%7B%28j%29%7D%29%5E%7B2%7D](https://latex.codecogs.com/gif.latex?E_%7Bin%7D%3D%5Cfrac%7B1%7D%7Bm%7D%5Csum_%7Bj%3D1%7D%5E%7Bm%7D%28w%5E%7BT%7Dx%5E%7B%28j%29%7D-y%5E%7B%28j%29%7D%29%5E%7B2%7D)
* 错误测量方式是基于**最小二乘法**，其目标是计算误差的**最小平方和**对应的权重w，即**squared error**。
* 可能有noise，所以x与y均从某个分布中取样得到->可以说是从某个**联合分布**中取样得到。
* 最小二乘法可以解决线性问题和非线性问题；
<br>线性最小二乘法的解是**closed-­form**，即
![https://latex.codecogs.com/gif.latex?W%3D%28X%5E%7BT%7DX%29%5E%7B-1%7DX%5E%7BT%7Dy](https://latex.codecogs.com/gif.latex?W%3D%28X%5E%7BT%7DX%29%5E%7B-1%7DX%5E%7BT%7Dy)；
<br>而非线性最小二乘法没有closed-­form，通常用**迭代法**求解。
# Linear Regression Algorithm
* 目标：最小化Ein
* 将Ein计算转化成矩阵的形式
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7efba53c08b9863e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Ein(w)连续，可微（平滑），凸函数（最低点各个方向的梯度均为0）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-229ba2d3cc8e4365.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 求Ein(w)各个方向的梯度
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-60153c162bfee326.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 求W最优解：大部分计算逆矩阵的软件程序，都可以处理伪逆矩阵问题。所以，一般伪逆矩阵是可解的。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cda79dd72289de62.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 线性回归算法：![https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D%3DXW_%7BLIN%7D](https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D%3DXW_%7BLIN%7D)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-02820dc148268283.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) 
# Generalization Issue
* LR是机器学习算法吗？
  1. No！因为这种closed-­form解的形式跟一般的机器学习算法不一样，结果是分析出来的，不是学习出来的，而且在计算最小化误差的过程中没有用到迭代。
  2. Yes！因为从**结果**上看，Ein和Eout都实现了最小化，而且实际上在计算逆矩阵的过程中，也用到了迭代。 
* Eout为什么会很小？（考虑**平均误差**，VC维考虑的是个别的Ein；noise level：噪声，不可避免的误差部分；d+1维（自由度），N样本数）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-33ee75126276c2be.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Hat Matrix
![https://latex.codecogs.com/gif.latex?%5Cwidehat%7BH%7D](https://latex.codecogs.com/gif.latex?%5Cwidehat%7BH%7D)的物理意义：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b3902d81cf943158.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. y是N维空间的一个向量，**粉色区域**表示输入矩阵X乘以不同权值向量w所构成的空间，根据所有w的取值，预测输出都被限定在粉色的空间中。向量![https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D](https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D)就是粉色空间中的一个向量，代表**预测的一种**。y是实际样本数据输出值。
  2. 机器学习的**目的**是在粉色空间中找到一个![https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D](https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D)，使它最接近真实的y，那么我们只要将y在粉色空间上作**垂直投影**即可，投影得到的![https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D](https://latex.codecogs.com/gif.latex?%5Cwidehat%7By%7D)即为在粉色空间内最接近y的向量。这样即可以使平均误差![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D)最小。
  3. 这里trace(I-­H)称为I-­H的**迹**，值为N-­(d+1)。这条性质很重要，**一个矩阵的 trace等于该矩阵的所有特征值(Eigenvalues)之和**。
  4. I­-H这种转换的**物理意义**：原来有一个有N个自由度的向量y，投影到一个有d+1维的空间x（代表一列的自由度，即单一输入样本的参数，如图中粉色区域），而余数**剩余的自由度**最大只有N­-(d+1)种（**能量**）。
* 有噪声时
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dd49ec1bc90cf378.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 图中，粉色空间的红色箭头是目标函数f(x)，虚线箭头是noise，可见，真实样本输出y由f(x)和noise相加得到。
  2. 对noise在粉色空间做**余数变换**(I-H)，同样可以得到![https://latex.codecogs.com/gif.latex?y-%5Cwidehat%7By%7D](https://latex.codecogs.com/gif.latex?y-%5Cwidehat%7By%7D)那条绿色的线
  3. 由上面推导，已知向量y经过I­-H转换为![https://latex.codecogs.com/gif.latex?y-%5Cwidehat%7By%7D](https://latex.codecogs.com/gif.latex?y-%5Cwidehat%7By%7D)，而noise与y是**线性变换关系**，那么根据线性函数知识，我们推导出noise经过I­-H也能转换为![https://latex.codecogs.com/gif.latex?y-%5Cwidehat%7By%7D](https://latex.codecogs.com/gif.latex?y-%5Cwidehat%7By%7D)。
  4. 理解：![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D)与![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D)形式上只差了![https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd&plus;1%7D%7BN%7D](https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd&plus;1%7D%7BN%7D)项，从哲学上来说，![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D)是我们看得到的样本的平均误差，如果有noise，我们把预测往noise那边偏一点，让![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D)好看一点点，所以减去![https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd&plus;1%7D%7BN%7D](https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd&plus;1%7D%7BN%7D)项。那么同时，新的样本![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D)是我们看不到的，如果noise在反方向，那么![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D)就应该加上![https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd&plus;1%7D%7BN%7D](https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd&plus;1%7D%7BN%7D)项。
* 学习曲线
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ced08f1f36aac0a6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>当N足够大时，![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D)与![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bout%7D%7D)逐渐接近，满足![https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D%5Capprox%20%5Coverline%7BE_%7Bout%7D%7D](https://latex.codecogs.com/gif.latex?%5Coverline%7BE_%7Bin%7D%7D%5Capprox%20%5Coverline%7BE_%7Bout%7D%7D)，且数值保持在noise level。这就类似VC理论，证明了当N足够大的时候，这种线性最小二乘法是可以进行机器学习的，算法有效！
# Linear Regression for Binary Classification
* 线性回归与线性分类：将-1，+1当作实数
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f300808940d56078.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 一般情况下，squared error曲线在0/1 error曲线之上，即![https://latex.codecogs.com/gif.latex?err_%7B0/1%7D%5Cleq%20err_%7Bsqr%7D](https://latex.codecogs.com/gif.latex?err_%7B0/1%7D%5Cleq%20err_%7Bsqr%7D)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-075f34db0d6414fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 用squared error代替0/1 error，使得Eout上界变得**宽松**，但是**求解变得方便**，也就是说用线性回归方法仍然可以解决线性分类问题，效果不会太差
<br>**可以使用Wlin来初始化pocket/PLA算法的W0，这样可以使PLA收敛更快！**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cdc15fcf6bd377e1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  