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
* Matrix Form of Regularized Regression Problem
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4461ae55007d092a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 这个限定条件从**几何角度**上的意思是，权重w被限定在半径为![https://latex.codecogs.com/gif.latex?%5Csqrt%7BC%7D](https://latex.codecogs.com/gif.latex?%5Csqrt%7BC%7D)的球内，而球外的w都不符合要求，即便它是靠近Ein(w)梯度为零的w。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-637ad85263636212.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如何解带约束条件的优化问题：**拉格朗日乘子法**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1a6cedaa187338be.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 蓝色椭圆形：沿着像山谷一样的抛物线向下走
  2. 如上图所示，假设在空间中的一点w，根据梯度下降算法，w会朝着![https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D](https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D)的方向移动（图中蓝色箭头指示的方向），在没有限定条件的情况下，w最终会取得最小值![https://latex.codecogs.com/gif.latex?w_%7Blin%7D](https://latex.codecogs.com/gif.latex?w_%7Blin%7D)，即“谷底”的位置。
  3. 现在，加上限定条件，即w被限定在半径为![https://latex.codecogs.com/gif.latex?%5Csqrt%7BC%7D](https://latex.codecogs.com/gif.latex?%5Csqrt%7BC%7D)的球内，w距离原点的距离不能超过球的半径，球如图中红色圆圈所示![https://latex.codecogs.com/gif.latex?w%5ETw%3DC](https://latex.codecogs.com/gif.latex?w%5ETw%3DC)。
  4. 那么，这种情况下，w不能到达![https://latex.codecogs.com/gif.latex?w_%7Blin%7D](https://latex.codecogs.com/gif.latex?w_%7Blin%7D)的位置，最大只能位于**球（边）上**，沿着球的切线方向移动（图中绿色箭头指示的方向）。
  5. 假设现在w已位于球边，如何判断是否为**最佳解**？——判断其是否可以继续沿山坡向下滚（只能沿**球的切线方向**，否则不满足限制条件！）
  6. 与绿色向量垂直的向量（图中红色箭头指示的方向）是圆切线的法向量，即w的方向，w不能向红色箭头方向移动。那么随着迭代优化过程，只要![https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D](https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D)与w点切线方向不垂直，那么根据向量知识，![https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D](https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D)一定在w点切线方向上有不为零的分量，即w点会继续移动。只有当![https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D](https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D)与绿色切线垂直，即与红色法向量（即![https://latex.codecogs.com/gif.latex?w_%7BREG%7D](https://latex.codecogs.com/gif.latex?w_%7BREG%7D)）平行的时候，![https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D](https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20E_%7Bin%7D)在切线方向上就没有不为零的分量了，也就表示这时w达到了最优解的位置
<br>**向量![https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20Ein%28w_%7BREG%7D%29](https://latex.codecogs.com/gif.latex?-%5Ctriangledown%20Ein%28w_%7BREG%7D%29)与向量![https://latex.codecogs.com/gif.latex?w_%7BREG%7D](https://latex.codecogs.com/gif.latex?w_%7BREG)平行**
* 目标
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1421adfab08e1689.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 线性回归：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b2db3ddf3abfb58a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Regularization and VC Theory
# General Regularizers