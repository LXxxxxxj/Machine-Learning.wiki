![image.png](https://upload-images.jianshu.io/upload_images/10860788-492eeb19304d6b3d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* hypothesis的个数是无限多的时候，机器学习的可行性是否仍然成立？
* 以前的假设：**训练样本D和最终测试h的样本都是来自同一个数据分布**，这是机器能够学习的**前提**。
# Recap and Preview
![image.png](https://upload-images.jianshu.io/upload_images/10860788-01eb00b8036cc674.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 两个核心：
  1. Ein(g)与Eout(g)很接近
  2. Ein(g)很小
  3. （Ein(h)：表示在抽样样本中，h(x)与yn不相等的概率; Eout(h)表示实际所有样本中，h(x)与f(x)不相等的概率是多少）
* **M**的影响：M不能太大也不能太小；M太小，找不到足够小的Ein(g)；M太大，不能保证Ein与Eout很接近
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6ec8996c7be136a7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* IDEA：将无限大的M限定在一个有限的mH内，mH和hypothesis的性质有关系
# Effective Number of Lines
* union bound扩大了上界，这种做法假设各个hypothesis之间没有交集，这是最坏的情况，可是实际上往往不是如此，很多情况下，都是有交集的，也就是说M实际上没那么大。
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4f9c1cc57d5143fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 目的：找出不同BAD events之间的重叠部分，也就是将无数个hypothesis分成有限个类别
* 从输入点来看，得到的线的种类是有限的
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b5309b8da8dc6018.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Effective Number of Hypotheses
* dichotomy(二分法)：将空间中的点（例如二维平面）用一条直线分成正类（蓝色o）和负类（红色x）
* dichotomy H与hypotheses H的关系是：hypotheses H是平面上所有直线的集合，个数可能是无限个，而dichotomy H是平面上能将点完全用直线分开的直线种类，它的上界是2的N次方
  > 用dichotomy代替M
* growth function：mH(H),对于由N个点组成的不同集合中，某集合对应的dichotomy最大，那么这个dichotomy值就是mH(H)，它的上界是2的N次方
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-05936ffd674cc76b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) 
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ff0b3b9546eb4e7d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如何计算growth function?
  1. Positive Rays
  > ![image.png](https://upload-images.jianshu.io/upload_images/10860788-fe88b6908781663c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-ca6c33133382cf9f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  2. Positive Intervals
  > ![image.png](https://upload-images.jianshu.io/upload_images/10860788-4dd3e3bc821e496b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-c2e3796fbb703d54.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  3. Convex Sets(平面，凸集合)
  > ![image.png](https://upload-images.jianshu.io/upload_images/10860788-cea2d6a39e3f4867.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Break Point
![image.png](https://upload-images.jianshu.io/upload_images/10860788-3717e4037ef26bb2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 多项式：good!    <br>指数：bad!    <br>2D perceptrons:??
* break point:第一个不满足2的N次方的N(比如2D perceptrons中的N=4)，与成长速度有关
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-79bdbfefbd209549.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-ec4978eab9d46475.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)