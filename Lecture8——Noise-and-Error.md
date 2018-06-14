![image.png](https://upload-images.jianshu.io/upload_images/10860788-065d19d49bd9d1bc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-46701b453df01041.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Noise and Probabilistic Target
* Data Sets的Noise一般有三种情况:
  1. 由于**人为因素**，正类被误分为负类，或者负类被误分为正类；
  2. **同样特征的样本**被模型分为不同的类；
  3. **样本的特征被错误记录和使用**。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-725626b92eb931a8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Deterministic**：数据集确定，没有Noise。
<br>**Probabilistic Marbles**：有Noise之后，在某点处不再是确定分布，而是概率分布，即对每个(x，y)出现的概率是**P(y|x)**。
**y不再等于f(x)，而是同样由取样得到（i.i.d.）**
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fc11099b091da43b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Target Distribution**：P(y|x)，**目标分布**，它实际上告诉我们**最好的选择**是什么，同时伴随着多少noise。
<br>**P(x)**：哪些点是重要的，P(x)大表示经常可以被采样到
<br>**P(y|x)**:最理想的mini-target
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8446654020d8fe22.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 新的学习流程图:
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f21681fed047d23a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Error Measure
# Algorithmic Error Measure
# Weighted Classification