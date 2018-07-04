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
# Polynomial Kernel
# Gaussian Kernel
# Comparison of Kernels