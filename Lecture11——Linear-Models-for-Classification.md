![image.png](https://upload-images.jianshu.io/upload_images/10860788-68ef1ec8a5c63114.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Linear Models for Binary Classification
* Linear Models Revisited：因为linear classification的0/1error不好优化，所以希望使用linear regression或者logistic regression来做linear classification
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-060859c31ec4bd64.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Error Functions Revisited
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99da7b79377039ed.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>ys**物理意义**：y表示correctness，s表示score，ys：correctness score越大表示y与s同号（正）
* Visualizing Error Functions：
  1. 当ys>>1时，linear regression的平方损失会很大，不符合0/1 error的特点，但是可以说**当平方误差很小时，0/1 error也会很小**，在ys=1左右很小的区域内，0/1 error与平方损失近似
  2. logistic regression的交叉熵损失与0/1 error吻合得很好，但是不是在任何时候都大于0/1 error
  3. 将交叉熵损失取为以2为底，此时在ys=0时，交叉熵损失与0/1损失相等，且任何时候都大于0/1 error——scaled ce
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-065851e8f93710b4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-395d6df3ca7e1563.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Theoretical Implication of Upper Bound：优化交叉熵损失，同样也会减小0/1 error
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-735f0e23d2e43ff0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Regression for Classification
  1. **使用linear regression来初始化w，然后再使用logistic regression或者PLA/Pocket来优化**
  2. **logistic regression优于pocket**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-55315cb071a6c57c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Stochastic Gradient Descent
# Multiclass via Logistic Regression
# Multiclass via Binary Classification