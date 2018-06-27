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
<br>**额外的测试资料无法获得**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99e02e4ba99bdf29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Comparison between Ein and Etest：**折中，验证集**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1be62e71b0e2ea4b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Validation
* 从训练集D中抽出一部分K个数据作为验证集Dval，对应的error记为Eval。
* **前提**是保证Dval**独立同分布**（iid）于P(x,y)，也就是说Dval的选择是从D中**平均随机抽样**得到的，这样能够把Eval与Eout联系起来。D中去除Dval后的数据就是供模型选择的训练数据Dtrain，其大小为N-­k。从Dtrain中选择最好的g，记为![https://latex.codecogs.com/gif.latex?g_m%5E-](https://latex.codecogs.com/gif.latex?g_m%5E-)。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-24decf5596a12950.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 使用Dtrain训练模型，得到最佳的![https://latex.codecogs.com/gif.latex?g_m%5E-](https://latex.codecogs.com/gif.latex?g_m%5E-)，使用Dval验证![https://latex.codecogs.com/gif.latex?g_m%5E-](https://latex.codecogs.com/gif.latex?g_m%5E-)的表现有多好，得到Eval，有如下Hoffding不等式：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4adb4525f388da62.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 选择**Eval最小**的!
<br>假设有M种模型hypothesis set，Dval的数量为K，那么从每种模型m中得到一个在Dval上表现最好的g，再横向比较，从M个g中选择一个最好的![https://latex.codecogs.com/gif.latex?m%5E*](https://latex.codecogs.com/gif.latex?m%5E*)作为我们最终得到的模型。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8cd6e533e8a57a07.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 从学习曲线可知，数据量越大，Eout越小，所以使用N个样本作为训练集要比使用N-k个样本好，即D的Eout要比Dtrain的Eout小
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-113790410aa89c1e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 所以，我们**通常的做法**是通过Dval来选择最好的![https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D%5E-](https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D%5E-)对应的模型![https://latex.codecogs.com/gif.latex?m%5E*](https://latex.codecogs.com/gif.latex?m%5E*)，再对**整体样本集D**使用该模型进行训练，最终得到最好的![https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D](https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D)。
* 使用验证集进行模型选择的整个过程为：
<br>先将D分成两个部分，一个是训练样本Dtrain，一个是验证集Dval。若有M个模型，那么分别对每个模型在Dtrain上进行训练，得到![https://latex.codecogs.com/gif.latex?g_%7Bm%7D%5E-](https://latex.codecogs.com/gif.latex?g_%7Bm%7D%5E-)，再用Dval对每个![https://latex.codecogs.com/gif.latex?g_%7Bm%7D%5E-](https://latex.codecogs.com/gif.latex?g_%7Bm%7D%5E-)进行验证（Eval），选择表现最好的![https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D%5E-](https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D%5E-)，则**该g对应的模型被选择**。最后使用该模型对整个D进行训练，得到最终的![https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D](https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D)。下图展示了整个模型选择的过程：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-9ff79900d276078a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 不等式关系满足：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-34b9cfa6ac4b8c37.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Validation in Practice：
<br>蓝色曲线对应的方法最好！
<br>K很大时，Dtrain太小，得到的![https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D%5E-](https://latex.codecogs.com/gif.latex?g_%7Bm%5E*%7D%5E-)不具有很好的泛化能力，即对应的Eout会增大，甚至当K增大到一定值时，比Ein模型更差。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0b81f94a8bb662ef.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* K的选择：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-877a5da79e655810.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 折中的办法：K=N/5，划分验证集，通常并不会增加整体时间复杂度，反而会减少，因为Dtrain减少了。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6b2eda2661f025bf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Leave-One-Out Cross Validation
* **留一法交叉验证**：平均
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5a70a77696b6f7ca.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 解释
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5904994f404f8988.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 理论基础：Eloocv是否能保证Eout的g足够好？
<br>Eloocv(H,A)在不同数据集上的期望与Eout(g-)的期望很接近
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d87635f231f0871f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 实验：Error与特征数量的关系
<br>从图中我们看出，随着特征数量的增加，Ein不断减小，Eout先减小再增大，虽然Ein是不断减小的，但是它与Eout的差距越来越大，发生了过拟合，泛化能力太差。而Ecv与Eout的分布基本一致，能较好地反映Eout的变化。所以，我们只要使用Leave-­One­-Out方法得到使Ecv最小的模型，就能保证其Eout足够小。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-21fe9fcbe73803da.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# V-Fold Cross Validation
* Leave-One-Out的缺点：计算量、稳定性：跳动
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8007b619ffb7a8ee.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 解决：**降低计算量**——V-fold Cross Validation
<br>留一法计算量主要来源：每次只有一个样本作为验证集，将数据集分成N份
<br>所以可以将数据集分成V(<N)份(通常V=10)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0d91f3e7c032e332.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 实际应用方式：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6fc4e791ca7d0fc6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 交叉验证通常优于一次验证，因为平均后比较稳定，但是计算量大
  2. 通常不需要leave-one-out，常常分为5份或10份
* Validation与其他方式的不同：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99e8cc3304d4ee84.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. 通常的演算法在所有hypothesis set中选择
  2. validation是在初步选择之后再选择
* 通常validation的误差小于test的误差，所以我们更关心test的表现！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ca5cbe7def8d32f5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)