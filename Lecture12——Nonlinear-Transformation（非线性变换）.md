![image.png](https://upload-images.jianshu.io/upload_images/10860788-99b07e13391d73f5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Quadratic Hypotheses
* Linear Hypotheses：线性边界，数学上：![https://latex.codecogs.com/gif.latex?s%3Dw%5E%7BT%7Dx](https://latex.codecogs.com/gif.latex?s%3Dw%5E%7BT%7Dx)，理论上：dvc（复杂度）可以受到控制，Ein与Eout不会相差很远，但是存在某些数据集D，Ein对于所有的“线”总是很大
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e99bcd83e8781a7a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如何不使用“线”的方式进行分类或者其他的学习动作？
* Circular Separable
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-bb0d30140a38112c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Circular Separable and Linear Separable
<br>x非线性转化为z线性；**x空间转化到z空间——特征转换**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-907172b13aba03f1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Linear Hypotheses in Z-Space：只能对应到特殊的二次曲线
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0760273227f7d248.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* General Quadratic Hypothesis Set——要想得到在x空间中的所有可能的二次曲线，需要所有的二次项，一次项，常数项
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-530c517925c8c440.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Nonlinear Transform
* Good Quadratic Hypothesis：“好”：Ein小，**转化到z空间**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-215d2d599ece9f3d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* The Nonlinear Transform Steps：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-68ab9e2df229b9e6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. x空间转换到z空间
  2. 在z空间找到直线
  3. 返回x空间**反对应**找到二次曲线边界（想象）
  4. 注：反运算![https://latex.codecogs.com/gif.latex?%5CPhi%20%5E%7B-1%7D](https://latex.codecogs.com/gif.latex?%5CPhi%20%5E%7B-1%7D)不一定存在。**实际**：将x空间的点通过![https://latex.codecogs.com/gif.latex?%5CPhi](https://latex.codecogs.com/gif.latex?%5CPhi)对应到z空间之后再做判断！
* Nonlinear Model via **Nonlinear Φ + Linear Models**
<br>两个选择：
  1. 特征转换Φ
  2. 线性模型演算法A
* Feature Transform Φ
<br>数字识别问题，我们从**原始的像素值**特征转换(通过对这个问题的了解)为一些实际的concrete特征，比如密度、对称性等等，这也用到了feature transform的思想。
# Price of Nonlinear Transform
* Computation/Storage Price
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a7d8c667c5338db3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-9b4e44fba6e1e1f3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Model Complexity Price
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d2807a66c13cf696.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Generalization Issue
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dd15279a7c324544.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Danger of Visual Choices
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2f423359a53d96d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Structured Hypothesis Sets
* Polynomial Transform Revisited
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a4cdabd1c10b3ba6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0c29743ab4069e23.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Structured Hypothesis Sets
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2da8c8d7a83b8ff9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>从上图中也可以看到，随着变换多项式的阶数增大，虽然 逐渐减小，但是model complexity会逐渐增大，造成 很大，所以阶数不能太高。
* Linear Model First
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b2b39d792b797b29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>**使用非线性变换的最安全的做法，尽可能使用简单的模型，而不是模型越复杂越好。**
<br>**很多时候，线性模型会有很好的效果**