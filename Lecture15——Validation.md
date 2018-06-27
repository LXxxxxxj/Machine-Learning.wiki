![image.png](https://upload-images.jianshu.io/upload_images/10860788-0badff84296c9f5f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **做出合理正确的选择**
# Model Selection Problem
* 可选择参数：演算法A，迭代次数，学习率，特征转换，正则化方式，λ——尝试不同组合
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-471a3b075b5773a5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **模型选择**：Eout未知，避免用视觉化的方式，因为高维数据无法可视化，且人做选择时未考虑人脑的VC dimension
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-78c888a70272729b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 选择**Ein最小**的？
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0fe94307a42a6e9c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  <br>**问题**：泛化能力差，overfitting
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3e0fc5489f3d834c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 选择**Etest最小**的？
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b97069c9502ae7eb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99e02e4ba99bdf29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Comparison between Ein and Etest
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1be62e71b0e2ea4b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Validation
# Leave-One-Out Cross Validation
# V-Fold Cross Validation