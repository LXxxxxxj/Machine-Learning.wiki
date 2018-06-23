![image.png](https://upload-images.jianshu.io/upload_images/10860788-6acff70ba6861c44.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-98e15ab1e1536301.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Definition of VC Dimension
* **recap**
  1. N^(k-1)是Bound function B(N,k)的上界，且比B(N,k)**稀疏**很多。
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-839c4b54dd8e4ad3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  2. VC bound可以转换为**只与k和N相关**，一般情况下样本N足够大，所以我们只考虑k值(k>=3)
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-85d226dcbcb72c68.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **VC Dimension**：在VC维上，hypothesis set可以shatter**某N个点**，不一定是所有N个点，=minimum(k)-1（k不存在时为无穷）<br>（**定义**：某假设集H能够shatter的最多inputs的个数，即最大完全正确的分类能力，注意，只要存在一种分布的inputs能够正确分类即满足）。
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cac82916829936ec.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **好hypothesis set**：VC维有限->Ein与Eout很接近(无论演算法A是否能够选出Ein很小的h)，与**算法、样本数据分布和目标函数**都没有关系
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-1e81287f00f2e070.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# VC Dimension of Perceptrons
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-5700b37d0d355360.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* d维PLA，dvc=d+1
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-76cb0ea8b72c34e4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-cf1dd75f215bfe0a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-5eb35f5e96abd1e0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-dd913f5ee8a89067.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Physical Intuition of VC Dimension
* Degrees of Freedom：VC维的**物理意义**是hypothesis set**自由度**是多少，即hypothesis set能够做到多少事情，产生多少dichotomy，与参数的个数相等，但不一定总是成立。
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f7e24827423a0cda.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-7c8bf58454ab5c01.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Interpreting VC Dimension
* **VC Bound Rephrase: Penalty for Model Complexity**
  * 泛化误差，置信区间
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ba2fbdc350bcb03d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-64c382b76cea9996.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-fc912ffb4f2be5b0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-771291619041667a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  * 样本复杂度（Sample Complexity）(上限的上限的上限——**宽松**)
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-15afaa9b5eebcb73.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-edcfcc1b77b81155.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# 总结
![image.png](https://upload-images.jianshu.io/upload_images/10860788-8ca373e2c0b11fc4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)