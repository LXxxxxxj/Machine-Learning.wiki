![image.png](https://upload-images.jianshu.io/upload_images/10860788-7a7f80726639bf3c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Soft­ Margin SVM + Logistic Regression
# Soft-Margin SVM as Regularized Model
* soft-margin更常用。两个工具包：Liblinear，用于linear svm；Libsvm，用于Dual、Kernel SVM
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-9d54f5718f0e3696.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* soft-margin svm：![https://latex.codecogs.com/gif.latex?%5Cxi%20_n](https://latex.codecogs.com/gif.latex?%5Cxi%20_n)不再是一个变数，而是根据b, w算出来的结果。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4e1020b37003e517.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Unconstrained Form
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-053e3412df5218cd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* SVM as Regularized Model
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2f241cfc5d389ebc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# SVM versus Logistic Regression
* **Algorithmic Error Measure of SVM**是0/1 error的上限（且是凸的）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d5f3c157d7cf079d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Connection between SVM and Logistic Regression**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5fe74c9e2840c3dc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Linear Models for Binary Classification
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6b9a6ed5dc72196e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# SVM for Soft Binary Classification
# Kernel Logistic Regression