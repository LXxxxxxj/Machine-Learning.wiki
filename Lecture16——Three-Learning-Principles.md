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
* 如果抽样有偏差的话，那么学习的结果也产生了偏差，这种情形称之为抽样偏差Sampling Bias
* 从技术上来说，就是**训练数据和测试数据要服从同一个分布，最好都是独立同分布的**，这样训练得到的模型才能更好地具有代表性。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fead714dcb2e48af.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8baaa515f8130684.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **处理取样偏差**：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-db7daa61f4c197e9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 不一定要维持测试和训练（validation）数据一模一样的分布，要**了解测试环境，使得测试和训练环境尽可能的一致**
  2. 比如，测试使用的是最后的数据（时间轴），训练时可以使**加强时间轴最后的数据，比如更大的权重**，或者**不能随机取验证集，而是取时间轴最后的数据作为验证集**，使得训练或验证的过程与测试的过程尽可能接近！
# Data Snooping
* 在模型选择时应该尽量避免偷窥数据，因为这样会使我们人为地倾向于某种模型，而不是根据数据进行随机选择。“人脑的VC Dimension”
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6b2f4e8adcfb667a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 事实上，数据偷窥发生的情况有很多，不仅仅指我们看到了原始数据。什么意思呢？
<br>其实，当你在使用这些数据的任何过程，都是间接地偷看到了数据本身，然后你会进行一些模型的选择或者决策，这就增加了许多的model complexity，也就是引入了**污染**。
* **处理偷窥**：
<br>在机器学习过程中，避免“偷窥数据”非常重要，但实际上，完全避免也很困难。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c0206cc7a0c730cb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5ebb2e64ba694de4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>实际操作中，有一些方法可以帮助我们尽量避免偷窥数据。
  1. 小心使用验证集数据。
  2. 第一个方法是“看不见”数据。就是说当我们在选择模型的时候，尽量用我们的经验和知识来做判断选择，而不是通过数据来选择。**先选模型，再看数据。**
  3. 第二个方法是保持怀疑。就是说对别人（或自己）的论文或者研究成果要时刻保持警惕与怀疑，要**通过自己的研究与测试来进行模型选择**，这样才能得到比较正确的结论。
# Power of Three
* 机器学习相关的三个领域：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6b2cc7bd98eb6a1f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 三个理论保证
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a195e61ee4963cb8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 三个线性模型
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-39db939edb1b6535.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 三种重要的工具
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e47b9da1d632105b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 三个锦囊妙计
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c7ff2874bfd691b8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 三个未来机器学习的方向
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-909abcb10ef4ccab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)