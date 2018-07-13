![image.png](https://upload-images.jianshu.io/upload_images/10860788-c60d92445412a3f1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* soft margin：放宽限制，允许**些许出错**！目标变为分类错误的点越少越好，允许有noise存在。
# Motivation and Primal Problem
* Hard margin SVM仍然可能会**overfit**的原因：一个是由于SVM模型（即kernel）**过于复杂**，转换的维度太多，过于powerful了；另外一
个是由于坚持要**将所有的样本都分类正确(separable)**，即不允许错误存在，造成**模型过于复杂**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3b07e5166585fe03.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 允许有分类错误的点，即把某些点当作是**noise**，放弃这些noise点，但是尽量让这些noise点个数**越少越好**
<br>对于分类错误的点没有限制条件，目标中的第二项表示**noise的个数**
<br>参数C的引入是为了**权衡**目标第一项和第二项的关系，即权衡large margin和noise tolerance的关系，C大代表越不要犯错越好，C小代表在分类正确的点上margin越宽越好（w越小越好）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d0e939b61c410278.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 将两个条件合并，得到目标函数：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3a9c1a77cd8f5af9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 2个不足：最小化目标中第二项是非线性的，不满足QP的条件，所以无法使用dual或者kernel SVM来计算
  2. 然后，对于犯错误的点，有的离边界很近，即error小，而有的离边界很远，error很大，上式的条件和目标**没有区分small error和large error**。
* 继续做修正，区分小错和大错，惩罚的是犯了多大的错误而不再是犯了几个错误，满足QP的形式
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-421c16b55e8d104a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* ![https://latex.codecogs.com/gif.latex?%5Cxi%20_n](https://latex.codecogs.com/gif.latex?%5Cxi%20_n%)表示**每个点犯错误的程度**，越大，错误越大。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bd68a13be78bbf29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Dual Problem
* 对偶问题
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7e9cce6cfc6b127d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 简化：梯度为0
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dc39cd6ebc26f6f7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f3e699585ec0b7c9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Standard Soft-Margin SVM Dual
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-463288ef7025927f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Messages behind Soft-Margin SVM
* Kernel Soft-Margin SVM
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5dc74d25e5de0a06.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 比Hard Margin更灵活，可以**控制C的值得到不同的边界**
  2. 不一定要separable，**总是有解**
* Solving for b，无free SV时，只能给定b的范围，此时b不唯一
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0a76298e1a5f238a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Soft-Margin Gaussian SVM in Action，C越大，边界越复杂——overfit
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dec8193128853bc3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Physical Meaning of αn：**推断数据点在空间的分布情况**
<br>可以分为三类：
<br> free SV: 刚好在fat边界上
<br> Non SV: 不违反边界的点，边界外
<br> Bounded SV: 违反fat边界
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a20bf5ba8bbe102b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Model Selection
* 在Soft­ Margin SVM Dual中，kernel的选择、C等参数的选择都非常重要，直接影响分类效果。
* 例如，对于Gaussian SVM，不同的参数(C, ![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma%))会得到不同的margin。其中横坐标是C逐渐增大的情况，纵坐标是![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma%)逐渐增大的情况。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8dea23b3740878c4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 选择参数最简单最好用的工具就是**validation**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f9c27f4f2ac9ddb7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > Ecv(C, ![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma%))并不是(C, ![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma%))的**连续函数**，很难使用最优化选择（例如梯度下降）。一般做法是**选取不同的离散的(C, ![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma%))值进行组合**，得到最小的Ecv，其对应的模型即为最佳模型。
* Leave-One-Out CV Error for SVM
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-25f4b4febf4ccf6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 通过SV的数量来选择模型，但是SV的数量**不是平滑**的，且只是**误差的一个上限，不是真实的误差**，通常用来排除比较危险的模型
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a07af75da5cdcf6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# 以上都是基于binary classification