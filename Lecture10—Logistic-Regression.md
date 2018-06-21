![image.png](https://upload-images.jianshu.io/upload_images/10860788-85a5a81ddf04aac3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Logistic Regression Problem
* 有没有心脏病（**binary classification**）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4bc9c2cabc9d4973.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 2个月后心脏病发的可能性——感兴趣的是**概率值**是多少，而不是由这个值产生的结果！（**soft binary classification**）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-19a4955bb11aa8bd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **soft binary classification**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99da3f4bebb9e958.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. label：P(+1|x)(无噪声-理想)
  2. 实际数据可以看成是**有噪声**的版本，即**使用hard binary classification的标签**，但是目标函数不一样！
* Logistic Hypothesis：将加权后的值借助一个logistic function转化为一个[0,1]之间的值
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-91d7f76576723fd1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Logistic Function**：是做Binary Classification时的一个版本而已，函数是**平滑的、单调的S型函数**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-043db0c6263acd8d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Logistic Regression Error
* 三个线性模型：linear classification、linear regression、logistic regression
<br>共同点：都需要将特征x与w线性组合
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c6e43e3ee74d90ce.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Likelihood：用f产生资料D，几率很大
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-cb32c564ef426ea5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a8eef07aec71815c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Likelihood of Logistic Hypothesis：似然性，如果我们找到了hypothesis很接近target function，也就是说，在所有的Hypothesis set中找到一个hypothesis与target function最接近，能**产生同样的数据集D**，包含y输出label，则称这个hypothesis是**最大似然likelihood**。
<br>**sigmoid函数关于点(0，1/2)对称，1-h(x)=h(-x)**
<br>**P(xn)对于所有的h来说都是一样的，可以忽略**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d6a90f1a1caf539f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Cross-Entropy Error**：**point-wise error measure，在一个x和一个y上就可以衡量**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c0ba57f7da83c405.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-22b75dbead03f580.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-4add277f99eed29d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6f6e1e7aaa8efce6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Gradient of Logistic Regression Error
* 找到w，使Ein(w)最小（Ein(w)连续，平滑，可微（二次可微），凸函数———梯度为0时的w即为最优解）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ab56e352c29cc753.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 对Ein(w)求微分：**链式求导法则**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99ae5b78e345e3f5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 最小化Ein(w)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-44362d3a8e199cc3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-9fd2cd9d0588f2a2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* PLA迭代优化：v表示方向，![https://latex.codecogs.com/gif.latex?%5Ceta](https://latex.codecogs.com/gif.latex?%5Ceta)表示步长
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1e70780e655abf57.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>**在做梯度修正时，如果![https://latex.codecogs.com/gif.latex?y_%7Bn%7Dw%5E%7BT%7Dx_%7Bn%7D](https://latex.codecogs.com/gif.latex?y_%7Bn%7Dw%5E%7BT%7Dx_%7Bn%7D)很小，表示w在此样本上的预测结果是错的，此时Ein(w)很大，即此样本得到的权重会很大，重点修正**
# Gradient Descent