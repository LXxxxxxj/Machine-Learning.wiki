![image.png](https://upload-images.jianshu.io/upload_images/10860788-a45b94157e594daf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Linear Regression Problem
* 银行是否发放信用卡（是非题）->信用额度（实数，回归问题）
* 顾客资料x，用权重w进行加权后直接输出
* 线性回归的预测函数取值在**整个实数空间**，这跟线性分类不同。
* 在一维或者多维空间里，线性回归的目标是找到一条**直线**（对应一维）、一个**平面**（对应二维）或者更高维的**超平面**，使样本集中的点更接近它，也就是**残留误差Residuals**最小化。
* 错误测量方式是基于**最小二乘法**，其目标是计算误差的**最小平方和**对应的权重w，即**squared error**。
* 可能有noise，所以x与y均从某个分布中取样得到->可以说是从某个**联合分布**中取样得到。
* 最小二乘法可以解决线性问题和非线性问题；线性最小二乘法的解是**closed-­form**，即![https://latex.codecogs.com/gif.latex?X%3D%28A%5E%7BT%7DA%29%5E%7B-1%7DA%5E%7BT%7Dy](https://latex.codecogs.com/gif.latex?X%3D%28A%5E%7BT%7DA%29%5E%7B-1%7DA%5E%7BT%7Dy)，而非线性最小二乘法没有closed-­form，通常用**迭代法**求解。
# Linear Regression Algorithm
# Generalization Issue
# Linear Regression for Binary Classification