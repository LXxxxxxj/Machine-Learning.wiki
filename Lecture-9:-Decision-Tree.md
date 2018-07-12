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
* A **Basic** Decision Tree Algorithm：根据递归定义
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-39b0f4bdf213e301.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-12bd784ce40fa925.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 四个选择：**分支个数，分支条件，终止条件，基本算法**
* Classification and Regression Tree (CART)——常用
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e32e473e63735979.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. 分支的个数C=2，即**二叉树**（binary tree）的数据结构
  > 2. 每个分支最后的gt（树的叶子）是一个**常数**
<br>按照最小化Ein的目标，对于binary/multiclass classification(0/1 error)问题，看正类和负类哪个更多，gt取所占**比例最多**的那一类yn；<br>对于regression(squared error)问题，gt则取所有yn的**平均值**——实数。
* Branching in CART: **Purifying**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d6003bb110a71286.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. CART**分支个数**C=2，一般采用**decision stump**的方法进行**数据切割**。也就是每次在一个维度上，**只根据一个特征feature**将数据一分为二，左子树和右子树，分别**代表不同的类别**
  > 2. 怎么切割才能让数据划分得最好呢（error最小）？
<br>CART中使用**纯净度purifying**来选择最好的**decision stump**。（什么时候常数是一个好的预测？）
<br>purifying的**核心思想**就是每次切割都尽可能让左子树和右子树中**同类样本占得比例最大**或者**yn都很接近**（regression），即**错误率最小**。比如说**classifiacation**问题中，如果左子树全是正样本，右子树全是负样本，那么它的纯净度就很大，说明该分支效果很好。
<br>根据CART中purifying的思想，我们得到选择合适的分支条件b(x)的表达式如上所示。
<br>最好的decision stump重点包含**两个方面**：一个是刚刚介绍的**分支纯净度purifying**，purifying越大越好，而这里使用purifying相反的概念impurity，则impurity越小越好；另外一个是**左右分支纯净度所占的权重**，权重大小**由该分支的数据量决定**，分支包含的样本个数越多，则所占权重越大，分支包含的样本个数越少，则所占权重越小。上式中的|Dc with h|代表了分支c所占的权重。这里b(x)类似于**error function**（这也是为什么使用impurity代替purifying的原因），选择最好的decision stump，让所有分支的不纯度最小化，使**b(x)越小越好**。
* Impurity Functions
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dfd412b6f4a7196b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 方法1：预测值与真实值之间的误差，Ein
<br>方法2：对于classification问题，
<br>**classifition error**：如果某分支条件下，其中一个纯度最大，那么就选择其对应的decision stump，**只考虑纯度最大的那个分支**
<br>**基尼指数**：考虑所有分支的纯度
* Termination in C&RT
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3c29dce8b4210e66.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 迭代终止条件：
  1. 当前各个分支下包含的**所有样本yn都是同类**的，即不纯度impurity为0，表示该分支已经达到了最佳分类程度；
  2. 该特征下**所有的xn相同**，无法对其进行区分，表示没有decision stumps。
  > CART算法遇到迭代终止条件后就成为**完全长成树**（fully­-grown tree）。它每次分支为二，是**二叉树**结构，采用**purify**来选择**最佳的decision stump**来划分，最终得到的叶子（gt(x)）是**常数**。
# Decision Tree Heuristics in CART
* Basic CART Algorithm
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-448c074e34637ba7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 完全长成的树Ein=0，VC Dimension会很大，模型复杂度高，越分割后面结点的数据量就越少，发生**过拟合**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-874038dbdf0891e9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Regularization by Pruning：需要**regularization**来控制整个模型的复杂度
<br>衡量树复杂度：分割次数过多，或者**叶子结点太多**，那么可以令regularizer就为**决策树中叶子的总数**，正则化的目的是**尽可能减少叶子结点数**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-e1ebb41d642c2715.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 1. 如何确定修剪多少叶子？
<br>从完全长成的树出发，剪掉一片叶子，通过Ein来选择最好的那棵树，**重复此过程直到只剩下一片叶子**，然后从这些树中根据regularized decision tree的**error function**来进行选择，确定包含几片叶子的模型误差最小，就选择该模型。比如完成长成的树有10片叶子，剪枝后生成10棵树，从这10棵树里面选择最好的那个——**综合考虑Ein和复杂度**
  > 2. 使用validation set的方式来选择![https://latex.codecogs.com/gif.latex?%5Clambda](https://latex.codecogs.com/gif.latex?%5Clambda)
* 输入特征可以分为：数值输入与**类别输入**
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4563f2e1bf0c8f61.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 决策树可以轻易的处理**类别输入**问题
* 当**某些特征缺失**的时候，没有办法进行切割和分支选择。一种常用的方法就是**surrogate branch**，即**寻找与该特征相似的替代feature**。
<br>确定“替代品”：在决策树**训练**的时候，找出与该特征相似的feature，如果替代的feature与原feature**切割的方式和结果是类似的**，那么就表明二者是相似的，就把该替代的feature也存储下来。当**预测**时遇到原feature缺失的情况，就用替代feature进行分支判断和选择。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f9d0d5b160e7638a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  > 决策树可以轻易的处理**特征缺失**问题
# Decision Tree in Action
* AdaBoost ­Stump算法的切割线是**横跨整个平面**的；而CART算法的切割线是**基于某个条件**的，所以一般不会横跨整个平面。
* 由于CART是基于条件进行切割的，AdaBoost­ Stump是切完全的水平（垂直）刀，所以CART比AdaBoost­ Stump分类切割**更有效率**。
* CART决策树有以下特点:
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-2e7dd8d00123cc7d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)