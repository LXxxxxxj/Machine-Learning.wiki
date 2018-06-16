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
# Linear Regression for Binary Classification