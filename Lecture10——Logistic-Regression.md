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
# Gradient of Logistic Regression Error
# Gradient Descent