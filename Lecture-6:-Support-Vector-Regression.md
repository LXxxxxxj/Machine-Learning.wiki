![image.png](https://upload-images.jianshu.io/upload_images/10860788-904a7de0d21af1df.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Kernel Ridge Regression
* linear regression: 平方误差，有解析解，ridge regression：有regularization
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fb68972840336b98.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  >目标：**使用Representer Theorem为ridge regression加上kernel**
* Kernel Ridge Regression Problem：问题由求最佳的w转化为求最佳的![https://latex.codecogs.com/gif.latex?%5Cbeta](https://latex.codecogs.com/gif.latex?%5Cbeta)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7eae5dc153db77b9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如何求解![https://latex.codecogs.com/gif.latex?%5Cbeta](https://latex.codecogs.com/gif.latex?%5Cbeta)？
<br>无条件的最优化问题。K是对称矩阵
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cd9e23dbff8b175f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Linear versus Kernel Ridge Regression
<br>Linear要求解的逆矩阵是d*d的，Kernel要求解的逆矩阵是N*N的
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-30b793b7997cde0b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 结果：
<br>![https://latex.codecogs.com/gif.latex?g%28x%29%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%20%5Cbeta%20_nK%28x_n%2Cx%29](https://latex.codecogs.com/gif.latex?g%28x%29%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%20%5Cbeta%20_nK%28x_n%2Cx%29)
# Support Vector Regression Primal

# Support Vector Regression Dual
# Summary of Kernel Models