# 朱超逸 · Chaoyi Zhu

**[访问我的个人网站 ↗](https://zhuchaoyi86-netizen.github.io/)**　[项目手记](https://zhuchaoyi86-netizen.github.io/#/work) · [行旅摄影](https://zhuchaoyi86-netizen.github.io/#/photos/all) · [诗稿](https://zhuchaoyi86-netizen.github.io/#/poetry) · [个人简历](https://zhuchaoyi86-netizen.github.io/#/resume)

中国地质大学（北京） · 信息管理与信息系统<br>
北京大学国家发展研究院 · 经济学辅修

主要使用 **Python 做数据清洗、统计分析和网络模拟**。目前对计算社会科学和消费者行为比较感兴趣，尤其关注信息如何在社交网络中传播，以及人们如何回应网上的商品评价。

## 技术路线

| 环节 | 常用工具 | 我做过的工作 |
| --- | --- | --- |
| 采集与清洗 | Python · pandas · Excel | 在易达威将八爪鱼与出版社参考脚本的半自动流程改为[自动采集](https://github.com/zhuchaoyi86-netizen/ewa-faculty-crawler-workflow)。输入院校官网后，脚本定位名录、用 OCR 补读图片简介并按院系导出 Excel。通用版与操作手册交给团队复用。 |
| 变量与统计 | Python · statsmodels · OLS | 把文本中的情绪词密度和正负评价分别编码，比较加入控制变量前后的估计结果。 |
| 网络模拟 | NumPy · SIS | 从互动记录构建网络，固定初始人数和退出概率，重复模拟，比较不同起点的传播轨迹。 |
| 数据应用 | SQL · MariaDB · JavaScript | 关联餐厅、用户与评价表。将模拟订单汇总成经营指标，支持从图表追溯到单笔订单。 |
| 数字人文 | SQLite · Python · JavaScript | 在[电影地图](https://cineatlas-world.pages.dev/)中按导演、年代、主题检索影片，导出时校验引用和图片。 |

## 数据研究

### 同样从 40 人开始，选谁会影响传播？

我把 Stack Overflow 上 2,407 位用户的互动记录连成一张网，分别选联系最多、联系最少和随机抽取的 40 人作为起点，在五档传播概率下共做了 **1,500 次 SIS 模拟**。

传播概率为 0.20 时，第 10 步的活跃比例分别为 31.54%、21.29% 和 23.15%。联系最多的一组比随机组高 **8.39 个百分点**。到了最后 50 步，两组的平均活跃比例只差约 0.006 个百分点。起点对传播速度的影响，在这个例子里比对长期活跃水平的影响更明显。

[实验设计](https://github.com/zhuchaoyi86-netizen/network-diffusion/blob/main/SEEDING.md) · [模拟代码](https://github.com/zhuchaoyi86-netizen/network-diffusion/blob/main/scripts/seeding.py) · [结果表](https://github.com/zhuchaoyi86-netizen/network-diffusion/blob/main/reference/seeding/summary.csv) · [交互图表](https://zhuchaoyi86-netizen.github.io/#/work/diffusion)

### 一篇推荐既写优点也提缺点，会收到更多赞吗？

从 9,999 条小红书商品笔记中，我筛出 **2,899 条食品推荐**，其中 359 条同时包含正面和负面评价。我分别考察了两个问题，措辞有多强烈，以及评价是否有褒有贬。

控制字数、配图数量和发布时间等因素后，褒贬并存的笔记获得的点赞较少。采用稳健标准误后，情绪词密度与点赞量的关联未达到常用显著性水平。账号影响力和曝光量也可能影响点赞，因此不能据此判断读者是否更信任作者。

[研究摘要](https://github.com/zhuchaoyi86-netizen/xiaohongshu-sentiment-study/blob/main/研究摘要.md) · [变量构建](https://github.com/zhuchaoyi86-netizen/xiaohongshu-sentiment-study/blob/main/scripts/add_sentiment_variables.py) · [基础回归代码](https://github.com/zhuchaoyi86-netizen/xiaohongshu-sentiment-study/blob/main/scripts/run_sentiment_models.py) · [样本筛选](https://zhuchaoyi86-netizen.github.io/#/work/sentiment)

## 商业分析与交互作品

### [CineAtlas · 世界电影地图 ↗](https://cineatlas-world.pages.dev/)

[![CineAtlas 世界电影地图](previews/cineatlas.jpg)](https://cineatlas-world.pages.dev/)

从[《重庆森林》](https://cineatlas-world.pages.dev/?view=movie&id=tt0109424)走进王家卫的作品年表，或沿着[影史脉络](https://cineatlas-world.pages.dev/?view=history)查看导演之间的影响与合作。片库收录 **60 位导演、283 部电影**，由 SQLite 维护，Python 校验后导出到网页。[源码与数据说明](https://github.com/zhuchaoyi86-netizen/cineatlas)

### [乐小鲜 · 校园水果店经营分析 ↗](https://zhuchaoyi86-netizen.github.io/lexiaoxian/)

我把课程小组的 Axure 原型扩展成一个可以核账的运营台。用 **7 天、122 笔模拟订单**，按商家和日期查看实收、有效订单、客单价和退款。点开趋势图上的某一天，可以逐笔核对订单。

[![乐小鲜经营概览，展示实收变化、商品收入占比和待处理售后](previews/lexiaoxian.jpg)](https://zhuchaoyi86-netizen.github.io/lexiaoxian/)

试着批准一笔 9.90 元的模拟退款，核对一周实收能否从 2,052.80 元变为 2,042.90 元。操作只保存在当前浏览器中。[查看演示步骤与源码](https://github.com/zhuchaoyi86-netizen/lexiaoxian)

| [个人网站 ↗](https://zhuchaoyi86-netizen.github.io/) | [一人食地图 ↗](https://zhuchaoyi86-netizen.github.io/solo-dining/) |
| :--- | :--- |
| [![个人网站，东京摄影封面](previews/portfolio.jpg)](https://zhuchaoyi86-netizen.github.io/) | [![一人食地图，按人均预算筛选北京餐厅](previews/solo-dining.jpg)](https://zhuchaoyi86-netizen.github.io/solo-dining/) |
| 用原生 JavaScript 串联研究手记、简历、诗稿与 25 张旅行照片。按地点或颜色浏览同一组影像。 [源码](https://github.com/zhuchaoyi86-netizen/zhuchaoyi86-netizen.github.io) | 和同学在 XAMPP 搭建 PHP 网站，使用 SQL 关联用户、餐厅和评价，按用户统计打卡与收藏。公开版可按预算筛选 24 家餐厅、查看 50 道菜。 [源码](https://github.com/zhuchaoyi86-netizen/solo-dining) |
| **[中国近代文学图鉴 ↗](https://zhuchaoyi86-netizen.github.io/modern-chinese-literature/)** | **[动漫追番资料站 ↗](https://zhuchaoyi86-netizen.github.io/acg-anime-guide/)** |
| [![中国近代文学图鉴，1840 至 1949 年的作家与作品](previews/modern-chinese-literature.jpg)](https://zhuchaoyi86-netizen.github.io/modern-chinese-literature/) | [![动漫追番资料站，作品检索与首播年代分布](previews/acg-anime-guide.jpg)](https://zhuchaoyi86-netizen.github.io/acg-anime-guide/) |
| 把 42 位作家的生卒年放到同一条时间轴上，按时代查作品、社团与活动地点。 [源码](https://github.com/zhuchaoyi86-netizen/modern-chinese-literature) | 用 Node.js 合并资料并去重，按年代和题材检索 3,013 部作品，查看系列观看顺序。 [源码](https://github.com/zhuchaoyi86-netizen/acg-anime-guide) |

## 个人兴趣 · Beyond Code

平时喜欢读文学、历史和哲学，也看动漫，偶尔写几首旧体诗。旅行时常带着相机，个人网站里收录了我在[伊豆海边](https://zhuchaoyi86-netizen.github.io/#/photos/izu/cove)和其他地方拍的照片。
