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
* ![https://latex.codecogs.com/gif.latex?%5Cxi%20_n](https://latex.codecogs.com/gif.latex?%5Cxi%20_n)表示**每个点犯错误的程度**，越大，错误越大。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bd68a13be78bbf29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Dual Problem
# Messages behind Soft-Margin SVM
# Model Selection