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
<br>Linear要求解的逆矩阵是![https://latex.codecogs.com/gif.latex?d%5Ctimes%20d](https://latex.codecogs.com/gif.latex?d%5Ctimes%20d)的，Kernel要求解的逆矩阵是![https://latex.codecogs.com/gif.latex?N%5Ctimes%20N](https://latex.codecogs.com/gif.latex?N%5Ctimes%20N)的
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-30b793b7997cde0b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 结果：
<br>![https://latex.codecogs.com/gif.latex?g%28x%29%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%20%5Cbeta%20_nK%28x_n%2Cx%29](https://latex.codecogs.com/gif.latex?g%28x%29%3D%5Csum_%7Bn%3D1%7D%5E%7BN%7D%20%5Cbeta%20_nK%28x_n%2Cx%29)
# Support Vector Regression Primal
* Soft-Margin SVM versus Least-Squares SVM
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f857d5a94731fa7b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Tube Regression：中立区
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b10fbf6e808137e5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Tube versus Squared Regression
<br>squared error在s与y相差很大时，容易受到噪声影响
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2f186faa9c0b6c1f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* L2-Regularized Tube Regression
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1e4c78d436fe3d36.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Standard Support Vector Regression Primal
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-baa668ac633993f8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Quadratic Programming for SVR：tube高度：![https://latex.codecogs.com/gif.latex?2%5Cvarepsilon](https://latex.codecogs.com/gif.latex?2%5Cvarepsilon)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8be34b0fb7489205.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Support Vector Regression Dual
* 拉格朗日乘子
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-739a40144934b6af.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* SVM Dual and SVR Dual
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-82216eecc7fdec1e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Sparsity of SVR Solution
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d386b18e31c8d0b2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Summary of Kernel Models
* Map of Linear Models
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-65a2275bbb37a86e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Map of Linear/Kernel Models
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e2ef763d342fc15a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Map of Linear/Kernel Models
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-09c7bc12d44e8b8f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Kernel Models
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c68cf5e186774164.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)