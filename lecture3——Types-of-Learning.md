## Learning with Different Output Space Y
* **binary classification**(二分类-core)：<br>**Y={-1, +1}**
* **Multiclass Classification**(多元分类)：<br>**Y={1, 2, ... , K}**
* **回归分析**：输出为实数或者输出属于一个实数区间（bounded regression) <br>**Y=R**
* **Structured Learning**：输出空间有某种结构，如词性标注，句子->每个词的类别 <br>**Y=structures**
## Learning with Different Data Label yn
* **监督学习**：every xn comes with corresponding yn
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-32d2ccbdbb09a908.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **无监督学习**：无标签，目标分散，难衡量
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5f15e8801a12e837.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
> 1. 聚类：无监督多分类问题
> 1. 密度估计：无监督bounded regression
> 1. 离群点检测（outlier detection）：无监督二分类
* **半监督学习**：只有少数数据有标记，标记代价很大，如人脸识别
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-048e25f4b3be0c8b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **强化学习**：**反馈­修正**，惩罚/奖励，需要另外一个输出的好/不好作为学习动作，序列发生，一点一点学习，如线上广告系统，顾客是否点击作为奖励标准
## Learning with Different Protocol(协议) f(xn,yn)
* **Batch Learning**: 常见，获得的训练数据D是一批的，即一次性拿到整个D，对其进行学习建模，得到我们最终的机器学习模型，g不再改变
* **Online**：在线学习模型，数据是**实时更新**的，数据一个一个进来，同步更新我们的算法，g是变动的，越变越好。
<br>PLA可以很容易适应online protocol
<br>增强学习接近online protocol
* **Active Learning**: Learning by 'Asking'，主动学习
<br>获取样本label比较困难的时候，可以节约时间和成本
<br>improve hypothesis with fewer labels(hopefully) by asking questions **strategically**
## Learning with Different Input Space X
* **concrete features**：具体资料，通常包括人类对这个问题的专业知识，对机器来说比较简单
* **Raw features**：比如说手写数字识别中每个数字所在图片的mxn维像素值；比如语音信号的频谱等。raw features一般比较抽象，经常需要人或者机器来转换为其对应的concrete features，这个转换的过程就是Feature Transform
* **Abstract features**：
> * 输出：评分，实数——回归分析问题
> *  输入：（userid, itemid）
> * 必须为user，item抽取出真正的特征——人想，机器自己学习

![image.png](https://upload-images.jianshu.io/upload_images/10860788-fef884910551ad13.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
