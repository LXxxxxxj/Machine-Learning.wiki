![image.png](https://upload-images.jianshu.io/upload_images/10860788-4b13cd4a90bb1a6f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)、
* Goal: 与z空间维度![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)没有关系的演算法
# Kernel Trick
* 在Dual SVM中，使用二次规划进行求解时，需要计算![https://latex.codecogs.com/gif.latex?Q_D](https://latex.codecogs.com/gif.latex?Q_D)，其中，![https://latex.codecogs.com/gif.latex?q_%7Bn%2Cm%7D%3Dy_ny_mz_n%5ETz_m](https://latex.codecogs.com/gif.latex?q_%7Bn%2Cm%7D%3Dy_ny_mz_n%5ETz_m)，![https://latex.codecogs.com/gif.latex?z_n%5ETz_m%3D%5CPhi%20%28x_n%29%5ET%5CPhi%20%28x_m%29](https://latex.codecogs.com/gif.latex?z_n%5ETz_m%3D%5CPhi%20%28x_n%29%5ET%5CPhi%20%28x_m%29)中引入![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)
* 先转换到z空间再做内积必然会引入![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)参数，从而在![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)很大的时候影响计算速度。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ad13a26af442196a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 将特征转换和z空间计算内积两个步骤合并起来(有可能会简化)
<br>二阶的例子：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4e27f2d613089947.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Kernel Function: 特征转换+内积，一个特征转换对应一个Kernel Function，应是易于计算的
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-9d2fd34a07e35d95.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Kernel SVM with QP**：将内积转化为Kernel Function，其他与Dual SVM相同！
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6cda7609a871b11a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Polynomial Kernel
* 二次多项式的kernel形式是多种的，可以对系数进行放缩构成完全平方式
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cdd6865a8cd1eb53.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 比较来说，第一种和第三种从某种角度来说是一样的，因为都是二次转换，对应到同一个z空间。但是，它们**系数**不同，**内积**就会有差异，那么就代表有不同的**距离**，最终可能会得到不同的**SVM margin**。所以，系数不同，可能会得到不同的SVM分类面，通常第三种简单，更常用
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0e454f3da48c5125.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 不同的转换，对应到不同的几何距离，kernel不同，几何定义不同，margin不同——**需要选择好的kernel**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b269ca9bc318b368.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* General Polynomial Kernel: Q次多项式
<br>三个参数：![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma)控制原来x内积的放缩，![https://latex.codecogs.com/gif.latex?%5Czeta](https://latex.codecogs.com/gif.latex?%5Czeta)控制常数项及转换的系数对应关系，Q次方转换
<br>计算量都为原空间的内积
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0df83f73da7a51ba.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 可以做**高次转换**，只要有kernel
<br>**overfitting问题**：高次转换时可能会发生，但是在SVM中**large margin**可以帮助稍微控制复杂度
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d3decfe4b04cd391.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 高阶的多项式kernel的两个优点：
  1. 通过控制SVM margin，SV数量不会太多，分类面不会太复杂，防止过拟合，减少复杂度
  2. 计算过程避免了对![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)的依赖，大大简化了计算量。
* Special Case: Linear Kernel，Q=1，**首选**，通常解Linear SVM问题即可。**linear first!**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1032d34c99d7fcb0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Gaussian Kernel
* **无限多维转换**，![https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D](https://latex.codecogs.com/gif.latex?%5Cwidetilde%7Bd%7D)是无限的，要求![https://latex.codecogs.com/gif.latex?K%28x%2Cx%5E%7B%27%7D%29](https://latex.codecogs.com/gif.latex?K%28x%2Cx%5E%7B%27%7D%29) efficiently computable！
* 例子：假设原空间是一维的，只有一个特征x，构造一个kernel function为**高斯函数**。
<br>构造的过程正好与二次多项式kernel的过程相反，**反推法+泰勒展开**。紫色->蓝色+红色
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-87c21cbe95611906.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Gaussian函数里面隐含着一个无限多维的转换**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c339ca00d80c4bea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Hypothesis of Gaussian SVM
<br>g是高斯函数的线性组合，高斯函数的中心在SV上面——Radial Basis Function (RBF) kernel
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-83bcc21c679a12f3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* kernel SVM可以获得**large ­margin**的hyperplanes，并且可以通过**高阶的特征转换**使Ein尽可能地小。**kernel的引入大大简化了dual SVM的计算量**。而且，Gaussian kernel能将特征转换扩展到无限维，并使用有限个SV数量的高斯函数构造出gSVM。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-846240a9269a810e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1812afcffc4576ec.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 缩放因子![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma)取值不同，会得到不同的高斯核函数，hyperplanes不同，分类效果也有很大的差异。![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma)变大，标准差变小，高斯函数变尖，overfitting，**需要仔细选择![https://latex.codecogs.com/gif.latex?%5Cgamma](https://latex.codecogs.com/gif.latex?%5Cgamma)！不要太大**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2e5a66bf4dac1734.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Comparison of Kernels
* kernel的优缺点
* Linear Kernel
* Polynomial Kernel
* Gaussian Kernel
* Other Valid Kernels