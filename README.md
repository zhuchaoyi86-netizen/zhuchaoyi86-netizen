# 朱超逸 · Chaoyi Zhu

**[访问我的个人网站 ↗](https://zhuchaoyi86-netizen.github.io/)**　[项目手记](https://zhuchaoyi86-netizen.github.io/#/work) · [行旅摄影](https://zhuchaoyi86-netizen.github.io/#/photos/all) · [诗稿](https://zhuchaoyi86-netizen.github.io/#/poetry) · [个人简历](https://zhuchaoyi86-netizen.github.io/#/resume)

中国地质大学（北京） · 信息管理与信息系统本科生<br>
北京大学 · 经济学辅修

我主要用 **Python 做数据清洗、统计分析和网络模拟**。目前对计算社会科学和消费者行为比较感兴趣，尤其关注信息如何在社交网络中传播，以及人们如何回应网上的商品评价。

## 技术与方法 · Technical Skills

| 方向 | 工具与方法 | 项目实践 |
| --- | --- | --- |
| 数据处理 | Python、pandas、Excel | 在出版社参与数据清洗与核验，在课程研究中筛选文本、构建分析样本 |
| 统计分析 | statsmodels、多元线性回归 | 将文本特征转化为变量，比较不同模型的估计结果，做稳健性检验 |
| 网络建模 | NumPy、SIS 传播模型 | 从用户互动记录构建网络，设计重复模拟实验，比较不同传播策略 |
| 系统开发与设计 | SQL、MariaDB、PHP、JavaScript、Axure RP | 参与数据库应用开发，设计产品原型和交互页面 |

## 研究项目 · Selected Research

### 01　社会网络中的信息扩散

同样从 40 个人开始，一项新技术的传播会因为最先接触它的人不同而改变吗？

我用 Stack Overflow 上 2,407 位用户的互动记录构建网络，分别从联系最多、联系最少和随机选取的用户开始传播，共进行了 1,500 次 SIS 模拟。传播概率设为 0.20 时，到第 10 步，以联系最多的用户为起点的网络活跃比例比随机组高约 8.4 个百分点。到最后 50 步，两组的平均活跃比例已基本相同。

[模型与代码](https://github.com/zhuchaoyi86-netizen/network-diffusion) · [实验设计与结果](https://zhuchaoyi86-netizen.github.io/#/work/diffusion)

### 02　小红书食品推荐中的情感表达与用户反馈

一篇推荐既写优点也提缺点，会收到更多赞吗？

我从 9,999 条商品笔记中筛出 2,899 条食品推荐，其中 359 条同时包含正面和负面评价。用多元回归控制字数、配图数量和发布时间等因素后，褒贬并存的笔记获得的点赞仍然较少。这个结果反映了样本中的相关性，无法据此判断读者是否更信任作者。

[样本与回归代码](https://github.com/zhuchaoyi86-netizen/xiaohongshu-sentiment-study) · [研究详情](https://zhuchaoyi86-netizen.github.io/#/work/sentiment)

## 设计与开发 · Selected Works

| 在线体验 | 技术与实现 | 源码 |
| --- | --- | --- |
| [中国近代文学图鉴](https://zhuchaoyi86-netizen.github.io/modern-chinese-literature/) | 用 JavaScript 串联作家、流派和篇目，沿着 1840—1949 年的时间线阅读。 | [GitHub](https://github.com/zhuchaoyi86-netizen/modern-chinese-literature) |
| [一人食](https://zhuchaoyi86-netizen.github.io/solo-dining/) | 小组项目 · 完整版用 PHP、PDO 和 MariaDB 管理餐厅、菜品与评价。在线版可按预算选店、看地图。 | [GitHub](https://github.com/zhuchaoyi86-netizen/solo-dining) |
| [乐小鲜](https://zhuchaoyi86-netizen.github.io/lexiaoxian/) | 从 Axure RP 原型到 JavaScript 交互页面，用模拟订单展示校园水果店的经营情况。 | [GitHub](https://github.com/zhuchaoyi86-netizen/lexiaoxian) |

## 个人兴趣 · Beyond Code

平时喜欢读文学、历史和哲学，也看动漫，偶尔写几首旧体诗。旅行时常带着相机，个人网站里收录了我在[伊豆海边](https://zhuchaoyi86-netizen.github.io/#/photos/izu/cove)和其他地方拍的照片。
