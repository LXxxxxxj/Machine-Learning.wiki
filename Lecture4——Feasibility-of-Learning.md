![image.png](https://upload-images.jianshu.io/upload_images/10860788-95205cb560da0b50.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Learning is Impossible
* 希望我们选择的模型能在未知数据上的预测与真实结果是一致的，而不是在已知的数据集D上寻求最佳效果
* NFL定理：No Free Lunch 表明没有一个学习算法可以在任何领域总是产生最准确的学习器（f未知），除非加上一些假设条件
# Probability to the Rescue
* 独立随机抽样：统计学
* Hoeffding’s Inequality：样本(N)够大的时候，几率很小，v=u大概是对的(PAC)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ed05f8943ec80acb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-be38a0067aa67566.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Connection to Learning
- 罐子的内容对应机器学习的概念(**准确率**，**每个h对应一个罐子，且h固定**，根据h是否等于f对罐子里的弹珠上色)
  1. 罐子中橙色球的概率问题 -> hypothesis与目标函数f相等的可能性(f未知)
  2. 罐子里的一颗颗弹珠 -> 机器学习样本空间的x
  3. 橙色的弹珠 -> h(x)!=f(x)
  4. 绿色的弹珠 -> h(x)=f(x)
  5. 从罐子中抽取的N个球 -> 机器学习的训练样本D **这两种抽样的样本与总体样本之间都是独立同分布的**
  6. 如果样本N够大，且是独立同分布的，那么，从样本中f(xn)!=h(xn)的概率就能推导在抽样样本外的所有样本中f(x)!=h(x)的概率是多少。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8be2cfca799a6399.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
- Added Components
  1. 几率p，用于从罐子里面取样——取样产生资料D，p衡量h与f是否一致
  2. Eout(h)小，h与f就会很接近 
  3. 不是在learning，只是在验证h的好坏（真正的学习：演算法从hypothesis set中选择h=g，选择的标准与要解决的问题有关）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d94b8190eb1ae322.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/10860788-7bd40a8a063e5fb7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Connection to Real Learning
* Bad Sample：Ein与Eout差别很大
* hypothesis的个数有限，样本D的数量N足够大，那么通过演算法A任意选择一个g，都有Ein约等于Eout成立
