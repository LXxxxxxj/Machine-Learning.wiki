![image.png](https://upload-images.jianshu.io/upload_images/10860788-a033a5aaf3fcd6dc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Random Forest Algorithm
* Bagging and Decision Tree
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-91b3dfec0e43f6a2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > Bagging**降低**variance，因为Bagging采用**投票**的形式，将所有gt uniform结合起来，起到了**求平均**的作用，从而降低variance
<br>Decision Tree**增大**variance，因为Decision Tree每次切割的方式不同，而且分支包含的样本数在逐渐减少，所以它对不同的资料D会比较敏感一些，从而不同的D会得到比较大的variance。
<br>**aggregation of aggregation**：使用Bagging的方式把众多的Decision Tree进行uniform结合起来
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-699335abd9ef4f36.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Random Forest算法流程
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-34b7b181537da4e4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **优点**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8566faacd89ccd6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > **bagging**过程可以由不同机器完成，因为每棵树互相独立，没有依赖关系，易**平行化**，且**决策树**很**有效率**
<br>将所有的决策树通过bagging的形式结合起来，**可以避免单个完全长成的决策树造成的过拟合问题**
* Bagging是通过**随机抽取训练集**来达到g的多样化，另一种方式是**随机抽取特征**，从高维向低维投影
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a08d9e0530b0dee5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > Random Forest算法的作者建议在构建CART**每个分支b(x)**的时候，都可以**重新选择子特征**来训练，从而得到更具有多样性的决策树。
* **Feature Expansion**
<br>这种方法使每次分支得到的不再是单一的子特征集合，而是子特征的线性组合
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b914e9a38aa7c45f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 不同分支i下的pi是不同的，而且向量pi中大部分元素为零，因为我们选择的只是一部分特征，这是一种**低维映射**。
# Out-Of-Bag Estimate

# Feature Selection
# Random Forest in Action