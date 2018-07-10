![image.png](https://upload-images.jianshu.io/upload_images/10860788-2710894af161e7a5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Motivation of Boosting
* 简单的hypotheses gt；
* 融合成复杂的预测模型G；
* 演算法A在找出g的过程中，不断**放大错误样本**，**更加关注关键的样本**（错误样本）。
# Diversity by Re-weighting
* 数学原理
* 回顾Bagging。核心：Bootstrapping，通过对原始数据集D不断进行bootstrap（**有放回**）的抽样动作，得到与D类似的数据集![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t)，每组![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t)都能得到相应的gt，从而进行aggregation的操作。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-26aec9f4aa4f3b08.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 将得到的![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t)输入**base algorithm**，找出Ein(**0/1 error**)最小时的gt。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1bb858379813660b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. Bootstrap时，**某个样本可能出现多次**，所以使用![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D)表示原始数据集D中第n个样本在![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7BD%7D_t)中出现的次数，相当于**权重因子**。
  > 2. ![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D)越大，表示对该样本的**惩罚越多**
  > 3. 所以，bagging其实是通过bootstrap的方式，来得到这些u值，作为犯错样本的权重因子，再用**base algorithm**最小化包含u的error function，得到不同的gt。这个error function被称为**bootstrap-­weighted error**。
* Weightd Base Algorithm
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b154338a236202aa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* soft-margin SVM中
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4e24990441053f37.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>logistic regression
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-01924f55c12f1416.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如何改变u，使得g越不一样越好？
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-200e4f15170f693b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)\
* gt由![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D)得到，![https://latex.codecogs.com/gif.latex?g_%7Bt&plus;1%7D](https://latex.codecogs.com/gif.latex?g_%7Bt&plus;1%7D)由![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D)得到，所以如果gt在![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D)上表现很不好（error很大）时，gt与![https://latex.codecogs.com/gif.latex?g_%7Bt&plus;1%7D](https://latex.codecogs.com/gif.latex?g_%7Bt&plus;1%7D)差别就会很大
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b8851f1d69cbc7fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 具体实现：表现很差的衡量方式是error接近**随机**（0.5）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-59c5727279f7ab6e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 等价处理
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-69cf72b053a66078.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 希望在![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D)时，gt犯错的点数=没犯错的点数
<br>可以通过根据![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t%29%7D)时的错误率（数）来re-weighting得到![https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D](https://latex.codecogs.com/gif.latex?u_n%5E%7B%28t&plus;1%29%7D)，**错误的样本在下一轮时权重更大！**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-090745851cad1c45.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Adaptive Boosting Algorithm——linear
* ‘Optimal’ Re-weighting
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-490435f68d222c4d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 新的**尺度因子**：**放大错误，缩小正确的点**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ab0c9eef4840e1e4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 初步的演算法
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8b6b6e9931263b51.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. 为了保证第一次Ein最小，一开始的u取1/N
  > 2. G(x)？uniform？但是g2表现很不好；linear？non-linear？
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-26ee285381357c43.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 研究一种算法，将所有的g(t)进行**linear组合**。
<br>方法是计算gt的同时，就能计算得到其线性组合系数![https://latex.codecogs.com/gif.latex?%5Calpha%20_t](https://latex.codecogs.com/gif.latex?%5Calpha%20_t)，即**aggregate linearly on the fly**。
<br>这种算法使最终求得G的时候，所有g的线性组合系数![https://latex.codecogs.com/gif.latex?%5Calpha](https://latex.codecogs.com/gif.latex?%5Calpha)也求得了，不用再重新计算了。
* **Linear Aggregation on the Fly**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d1ee105cf0eb985a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 计算![https://latex.codecogs.com/gif.latex?%5Calpha%20_t](https://latex.codecogs.com/gif.latex?%5Calpha%20_t)及其物理意义
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f3d88ce45e62360f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > ![https://latex.codecogs.com/gif.latex?%5Cepsilon%20_t](https://latex.codecogs.com/gif.latex?%5Cepsilon%20_t)表示**错误率**
<br>融合时，好的gt权重应该大，所以![https://latex.codecogs.com/gif.latex?%5Calpha%20_t](https://latex.codecogs.com/gif.latex?%5Calpha%20_t)与![https://latex.codecogs.com/gif.latex?%5Cepsilon%20_t](https://latex.codecogs.com/gif.latex?%5Cepsilon%20_t)应该成反比，与**尺度因子**成正比
* 完整的Adaptive Boosting算法（**AdaBoost**）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-612fd11a5d5e2068.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 理论基础——VC Bound
<br>第二项是模型复杂度付出的代价，dvc(H)是gt的VC Dimension
<br>**前提**：![https://latex.codecogs.com/gif.latex?%5Cepsilon%20_t%5Cleq%20%5Cepsilon%20%3C%20%5Cfrac%7B1%7D%7B2%7D](https://latex.codecogs.com/gif.latex?%5Cepsilon%20_t%5Cleq%20%5Cepsilon%20%3C%20%5Cfrac%7B1%7D%7B2%7D)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c95011662fcf96ab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Adaptive Boosting in Action
* **decision stump模型**：选择一个“弱弱”的算法A，经过多次迭代得到Ein=0
<br>“弱弱”的算法A：比如2D平面的垂直或者水平直线
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-063b37793be25639.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)