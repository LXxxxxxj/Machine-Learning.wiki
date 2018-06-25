![image.png](https://upload-images.jianshu.io/upload_images/10860788-06e84a4ed86f65ff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 解决overfitting的有效方法！
# Regularized Hypothesis Set
* regularized fit：更平滑，更接近目标函数，阶数更低，所以要从高阶->低阶(**step back**)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-869dd2ccad5aafac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 不同阶数的hypothesis存在包含关系，低次方的所有项会被包含在高次方里面
<br>**ill-posed problems**：逼近某个函数时，有很多函数满足solution，不知道选择哪个，所以需要加入限制条件，来选择“好”的hypothesis
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a7375520e3b45030.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 二次多项式就是十次多项式加入了一些限制
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6746af7ad93841fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Regression with Constraint：最小化Ein时，加入限制条件
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7b625002178381ad.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Regression with Looser Constraint：任意>=8个为0
<br>稀疏：很多都是0，只有少数不是0，所以计算会很快，但是限制条件中有布林操作？，所以NP hard to solve！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-544de1e306b3e8ac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Regression with Softer Constraint：w被C限定，根据C的大小Hypothesis set有重叠部分
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3c68d4bf96e21922.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Weight Decay Regularization
# Regularization and VC Theory
# General Regularizers