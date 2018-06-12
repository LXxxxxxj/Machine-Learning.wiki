![image.png](https://upload-images.jianshu.io/upload_images/10860788-a51ee855ce15a971.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Restriction of Break Point
* 假设：当break point k=2时，表示任意两个点之间不能shatter
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-194935ed4ea79e8b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 当N>k时，break point限制了mH(N)值的大小，也就是说影响成长函数mH(N)的因素主要有两个：
  1. 抽样数据集N
  2. break point k（这个变量确定了假设的类型）
# Bounding Function: Basic Cases
* bounding function:B(N,k)
  * N个点中任何k个点不能shatter
  * 当break point为k的时候，成长函数mH(N)可能的最大值，B(N,k)是mH(N)的上界，不一定能达到该值
  * 不用计较hypothesis set中的细节
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c42612c91aceefbc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 求解B(N,k):
  1. 当k=1时，B(N,1)恒为1;
  2. 当N<k时，根据break point的定义，很容易得到B(N,k)=2^N;
  3. 当N=k时，此时N是第一次出现不能被shatter的值，所以最多只能有2^N-1个dichotomies，则B(N,k)=2^N-1。
# Bounding Function: Inductive Cases
* N>k时，B(N,k)<=B(N-1,k)+B(N-1,k-1)
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a2e83a479b50c6a6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* B(N,k)的上限与k有关
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-111cba4598e059b9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 如果能找到一个模型的break point，且是有限大的，那么就能推断出其成长函数mH(N)有界。
# A Pictorial Proof
  ![image.png](https://upload-images.jianshu.io/upload_images/10860788-8bad5ec8e561fb2b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)