![image.png](https://upload-images.jianshu.io/upload_images/10860788-01bbfb92138778a8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Dual：对偶，SVM的另外一种形式，延申到各种应用
# Motivation of Dual SVM
* 非线性SVM：**large margin**限制了复杂度（VC Dimension小），**特征转换**增加了边界的复杂性（Ein小），但是![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D%3Ed](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D%3Ed)，QP难以求解
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-86886367dc46ceb8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 转化为与![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)无关的SVM，只与数据量有关，与转化到的空间无关
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-79986912eb6f02ed.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 其中的数学推导非常复杂，不做详细数学论证，但是会从概念和原理上进行简单的推导
  <br>‘Equivalent’ SVM：原SVM的**对偶问题**。
* 关键工具：**拉格朗日乘子**，Lagrange Multipliers
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8d3f7e90d36cd7d5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 在regularization问题中，λ是已知常量，求解过程变得容易。
<br>那么，对于dual SVM问题，同样可以引入λ，将条件问题转换为非条件问题，只不过λ是**未知参数**，且个数是N（每一个约束条件对应一个λ），需要对其进行求解。
* 拉格朗日函数：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1552dd1b82171bd3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > **拉格朗日函数**：包含三个参数：b，w， ![https://latex.codecogs.com/gif.latex?%5Calpha](https://latex.codecogs.com/gif.latex?%5Calpha)
* 有条件——>无条件：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-922a1fd3cf249aa5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 最优化过程：对于每一个b, w，调整![https://latex.codecogs.com/gif.latex?%5Calpha%20_n%5Cgeq%200](https://latex.codecogs.com/gif.latex?%5Calpha%20_n%5Cgeq%200)，使得拉格朗日函数值最大，作为(b, w)的代表值，然后取所有**拉格朗日函数值——代表值**中最小时对应的b, w
<br>**最大化**使得**不满足约束条件**的(b, w)的拉格朗日函数值（代表值）取到![https://latex.codecogs.com/gif.latex?%5Cinfty](https://latex.codecogs.com/gif.latex?%5Cinfty)，此时![https://latex.codecogs.com/gif.latex?1-y_n%28w%5ETz_n&plus;b%29%3E0](https://latex.codecogs.com/gif.latex?1-y_n%28w%5ETz_n&plus;b%29%3E0)，![https://latex.codecogs.com/gif.latex?%5Calpha%20_n%3D%5Cinfty](https://latex.codecogs.com/gif.latex?%5Calpha%20_n%3D%5Cinfty)；满足约束条件的取为![https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7B2%7Dw%5ETw](https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7B2%7Dw%5ETw)，此时![https://latex.codecogs.com/gif.latex?1-y_n%28w%5ETz_n&plus;b%29%5Cleq%200](https://latex.codecogs.com/gif.latex?1-y_n%28w%5ETz_n&plus;b%29%5Cleq%200)，![https://latex.codecogs.com/gif.latex?%5Calpha%20_n%3D0](https://latex.codecogs.com/gif.latex?%5Calpha%20_n%3D0)。在**最小化**过程中不满足的被淘汰！
# Lagrange Dual SVM
* 拉格朗日对偶问题：SVM的max与min交换，解决了对偶问题，就得到了SVM问题的**下界**。
![image.png](https://upload-images.jianshu.io/upload_images/10860788-e973e7de6a030103.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* ![https://latex.codecogs.com/gif.latex?%5Cgeq](https://latex.codecogs.com/gif.latex?%5Cgeq)是一种**弱对偶关系**
<br>对于QP，如果**函数是凸的（convex primal）；原问题有解（feasible primal），即数据在z空间线性可分；约束条件是线性的（linear constraints），**此时上述不等式关系就变成**强对偶关系**，![https://latex.codecogs.com/gif.latex?%5Cgeq](https://latex.codecogs.com/gif.latex?%5Cgeq)变成=，即**一定存在满足条件的解![https://latex.codecogs.com/gif.latex?%28b%2Cw%2C%5Calpha%20%29](https://latex.codecogs.com/gif.latex?%28b%2Cw%2C%5Calpha%20%29)**，使等式左边和右边都成立，SVM的解就转化为右边的形式。
<br>原问题转换成解右边的问题，右边问题的第一步min是关于(b, w)的**无条件最优化问题**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d6cc1e15e6d5edc0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* SVM对偶问题的解已经转化为无条件形式：（里面的最小化问题无条件）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a51bab8160c21134.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 上式括号里面的是对拉格朗日函数![https://latex.codecogs.com/gif.latex?L%28b%2Cw%2C%5Calpha%20%29](https://latex.codecogs.com/gif.latex?L%28b%2Cw%2C%5Calpha%20%29)计算最小值。那么根据**梯度下降**算法思想：**最小值位置满足(参数的)梯度为零。**
<br>先**对b求梯度**，代入并化简
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bb19aaa5e21c82fa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>再**对w求梯度**，代入并化简
![image.png](https://upload-images.jianshu.io/upload_images/10860788-f74f6857ae9622ea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 问题转化为只与![https://latex.codecogs.com/gif.latex?%5Calpha%20_n](https://latex.codecogs.com/gif.latex?%5Calpha%20_n)有关的最优化问题，需要满足三个条件——KKT条件，求得![https://latex.codecogs.com/gif.latex?%5Calpha%20_n](https://latex.codecogs.com/gif.latex?%5Calpha%20_n)后代入KKT条件，可以求得(b, w)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-237ad383d18f3846.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Solving Dual SVM
# Messages behind Dual SVM