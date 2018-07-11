![image.png](https://upload-images.jianshu.io/upload_images/10860788-6508964c64016c4f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Decision Tree Hypothesis
* aggregation model：将许多可供选择使用的比较好的hypothesis融合起来，利用集体的智慧组合成G，得到更好的机器学习预测模型
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4638dde32b9124b2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > **blending**：g已知，可以将其作为**特征转换**，然后使用linear/nonlinear模型进行再次学习
<br>**learning**：g未知，只能通过手上的资料重构g，边学习g，边融合
* 决策树：从根结点出发，叶子表示最终的决定
<br>一棵决策树就是一个hypothesis G，一个函数，一个判断的过程。
<br>**g**：表示叶子上的**最终决定**，此处是常数，也可以为linear regression等比较**简单的形式**，base hypothesis
<br>**q**：条件，橘色箭头的判断过程，根据新的状态是否在某条路径上
<br>树的内部结点：内部决策过程，**越简单越好**，**复杂的过程埋藏在连接和路径里面**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-62ea5ab0f6dbd887.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > path view：决策树表示成很多叶子，每一个叶子在一条特定的路径上（根->叶子）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4a596ac96168eac5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Recursive View：递归定义，根据条件，一棵树分割成不同的子树
<br>**b**：**分支条件**
<br>root，树根告诉我们**怎么做**，根据条件选择子树
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5738c45e189c71db.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fe9794ebc8e92d66.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 决策树的优缺点：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a75e84b44fb8ef24.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 优点：
  1. 模型直观，便于理解，应用广泛
  2. 算法简单，容易实现
  3. 训练和预测时，效率较高
  > 缺点：
  1. 缺少足够的理论支持
  2. 如何选择合适的树结构对初学者来说比较困惑
  3. 决策树代表性的演算法比较少
# Decision Tree Algorithm
# Decision Tree Heuristics in C&RT
# Decision Tree in Action