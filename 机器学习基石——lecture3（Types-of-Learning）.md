* **binary classification**(二分类-core)：<br>**Y={-1, +1}**
* **Multiclass Classification**(多元分类)：<br>**Y={1, 2, ... , K}**
* **回归分析**：输出为实数或者输出属于一个实数区间（bounded regression) <br>**Y=R**
* **Structured Learning**：输出空间有某种结构，如词性标注，句子->每个词的类别 <br>**Y=structures**
* **监督学习**：every xn comes with corresponding yn
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-32d2ccbdbb09a908.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **无监督学习**：无标签，目标分散，难衡量
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5f15e8801a12e837.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
> 1. 聚类：无监督多分类问题
> 1. 密度估计：无监督bounded regression
> 1. 离群点检测（outlier detection）：无监督二分类
* **半监督学习**：只有少数有标记，标记代价很大，如人脸识别
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-048e25f4b3be0c8b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **强化学习**：惩罚/奖励，需要另外一个输出的好/不好作为学习动作，序列发生，一点一点学习，如线上广告系统，顾客是否点击作为奖励标准