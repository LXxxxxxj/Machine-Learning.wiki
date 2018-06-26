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
* 如果![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)已知且大于0
  1. 线性回归：![https://latex.codecogs.com/gif.latex?%5Ctriangledown%20E_%7Bin%7D%28w_%7BREG%7D%29](https://latex.codecogs.com/gif.latex?%5Ctriangledown%20E_%7Bin%7D%28w_%7BREG%7D%29)已经求得，所以得到关于![https://latex.codecogs.com/gif.latex?w_%7BREG%7D](https://latex.codecogs.com/gif.latex?w_%7BREG%7D)的线性方程
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a1b134172dc06a87.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>**最优解**：![image.png](https://upload-images.jianshu.io/upload_images/10860788-e262251caa9fd106.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>因为![https://latex.codecogs.com/gif.latex?Z%5ETZ](https://latex.codecogs.com/gif.latex?Z%5ETZ)是半正定矩阵，![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)>0，所以![https://latex.codecogs.com/gif.latex?Z%5ETZ&plus;%5Clambda%20I](https://latex.codecogs.com/gif.latex?Z%5ETZ&plus;%5Clambda%20I)一定是正定矩阵，即一定**可逆**
<br>统计学上叫做ridge regression（岭回归）
  2. 更一般的情况，比如logistic regression，此时方程不是线性的（**积分**）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b2b0007f37052eea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>**最优解**：![image.png](https://upload-images.jianshu.io/upload_images/10860788-1e9506f229e6bb91.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>问题转化为最小化无限制条件的![https://latex.codecogs.com/gif.latex?E_%7Baug%7D%28w%29](https://latex.codecogs.com/gif.latex?E_%7Baug%7D%28w%29)，这个函数称为Augmented Error，第二项是限定条件regularizer，也称为weight-­decay regularization
* 结果：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a49a68dffa95a7a0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 从图中可以看出，当![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)=0时，发生了过拟合；当![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)=0.0001时，拟合的效果很好；当![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)=0.01和1 时，发生了欠拟合。我们可以把![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)看成是一种penality，即**对hypothesis复杂度的惩罚**，![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)越大，w就越小，对应于C值越小，即这种惩罚越大，拟合曲线就会越**平滑**，高阶项就会削弱，容易发生欠拟合。![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)一般取比较小的值就能达到良好的拟合效果，过大过小都有问题，但究竟取什么值，要根据具体训练数据和模型进行分析与调试。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7d227a041299a7fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 这种regularization不仅可以用在多项式的hypothesis中，还可以应用在logistic regression等其他hypothesis中，都可以达到防止过拟合的效果。
* Some Detail: Legendre Polynomials
<br> 做**polynomial transform**时，如果![https://latex.codecogs.com/gif.latex?x%5Cin%20%5B-1%2C&plus;1%5D](https://latex.codecogs.com/gif.latex?x%5Cin%20%5B-1%2C&plus;1%5D)，当q很大时，![https://latex.codecogs.com/gif.latex?x%5Eq](https://latex.codecogs.com/gif.latex?x%5Eq)会很小，要想此项起作用，就需要很大的w，而正则化则是使w很小——**过度惩罚**了高阶项的w
<br>**解决办法**：**垂直基底**，为了避免出现这种数据大小差别很大的情况，可以使用Legendre Polynomials，各项之间正交，内积为0
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a0a57699ee657d5d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Regularization and VC Theory
* Regularization and VC Theory
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-eb70c4a3d1f322c5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Augmented Error：C与某些![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)对应，但是并没有真正限制在H(C)，在做最佳化时，某种角度考虑了所有w，但是只使用了某些w
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6a77882657cd282f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Eaug(w)比Ein更接近于Eout!
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5aa0f1f9bb31360b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* VC Dimension：有效的dvc小于理论上的dvc
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2f360b38cbd51e1d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5d6b039127acfa8c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# General Regularizers
* 那么通用的Regularizers，即![https://latex.codecogs.com/gif.latex?%5COmega%20%28w%29](https://latex.codecogs.com/gif.latex?%5COmega%20%28w%29)，应该选择什么样的形式呢？一般地，我们会朝着**目标函数的方向**进行选取。有三种方式：target­-dependent, plausible, friendly，选择的不好的时候，![https://latex.codecogs.com/gif.latex?%5Clambda%3D0](https://latex.codecogs.com/gif.latex?%5Clambda%3D0)可以保证！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b652e38d9c7694bd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* L2 and L1 Regularizer：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0c75d63d4e3a4167.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. L2：凸函数，平滑，处处可微，**易于优化**！
  2. L1：凸函数，w=0时不可微分，难解！**解常常是稀疏（很多w=0）的，比较快（只需要不是0的项）**！最优解常常发生在正方形顶点上，因为在边上椭圆的梯度方向不太可能平行于正方形边的法线方向，所以会有向着顶点移动的梯度分量！
* The Optimal λ：noise越大，λ越大！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d7163b32f2627de1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)