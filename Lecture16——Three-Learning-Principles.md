![image.png](https://upload-images.jianshu.io/upload_images/10860788-985c74f17709b26d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 验证集是为了模拟test数据！
# Occam’s Razor
* 奥卡姆剃刀定律：在所有可能选择的模型中，我们应该选择**能够很好地解释已知数据并且十分简单**的模型，越简单越好！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-db786ad6925f43d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 什么样的模型是简单的？为什么简单的更好？
* 简单的模型一方面指的是简单的hypothesis h，简单的hypothesis就是指**模型使用的特征比较少**，例如多项式阶数比较少。简单模型另一方面指的是模型H包含**有效的hypothesis数目有限**，不会太多。（成长函数很慢）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-81625602194154a2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 两种简单模型的关联：
<br>若Hypothesis set H的大小为![https://latex.codecogs.com/gif.latex?2%5El](https://latex.codecogs.com/gif.latex?2%5El)，则一个hypothesis h最多需要l个参数（特征）来描述，也就是说，hypothesis特征数目越少，H中hypothesis数目也就越少。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b51a2adbafe306ef.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 简单的是好的：
<br>用简单的模型来解释资料时，结果有显著性。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0b7c2c4f8284cbd9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a07b382a5c64ed0c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Sampling Bias
# Data Snooping
# Power of Three