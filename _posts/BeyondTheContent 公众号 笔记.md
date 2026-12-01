# [JEFF BEZOS/杰夫 贝索斯 · Amazon 内部工作方法](https://mp.weixin.qq.com/s?__biz=MzY5MTE1ODU1NA==&mid=2247492482&idx=1&sn=a044093a3590ce3efde1ab21faeb57fd&chksm=f54698b8160301dce5e45e625825bb1191190b68a6ee3b050a9e4213344508fd6f296024b1b4&sessionid=1793343743&scene=126&subscene=90&clicktime=1793343956&enterid=1793343956&ascene=3&fasttmpl_type=0&fasttmpl_fullversion=8499561-zh_CN-zip&fasttmpl_flag=0&realreporttime=1793343956573&devicetype=android-36&version=28004f38&nettype=ctnet&abtest_cookie=AAACAA%3D%3D&lang=zh_CN&session_us=gh_be5b4e2e1641&countrycode=CN&exportkey=n_ChQIAhIQqIRwWyDDp0S%2FqAI3ZW%2FiFxLxAQIE97dBBAEAAAAAAFVVDMVII3gAAAAOpnltbLcz9gKNyK89dVj0YONrA%2FRxb4zDilDrjDIEHPEgn343w5aUqvrhLvqSK4YGZ4SaVbf54HS%2FfaXb46W2lp4YSBAcDFJ4W2JSUkun%2FF1sF%2FDbBoVAPU%2FobUUBCgH6qEsK7tujjgwOVCRj9Tztp%2Fi8wrAfZqGAMRyZIgDJ2LT6wf5CrJev0P3Se5imLMX0vdK2oorWFXn0wmK%2FN9EHLz9%2FmBa8qxoSZeWucQebOEKo9kAObPLjfUXvvIJWhd1mi7hjTePDrE4eSl9GL3uyKhyxDC6liwgwG7o%3D&pass_ticket=jNB%2FIj6sj8e%2FxaYMoXYagf%2F0%2FhyrsuVYrvZ0tUhTwTS5ZZq5N7HVKX%2B0CzNhtgwXOLTp7dfeBdwuWQk7Gkhc5g%3D%3D&wx_header=3)

## 技术组织API接口化

问题：每个人都很忙，为什么没有人真正把项目做出来？

分析：问题可能不在沟通技巧，而在必须沟通才能行动的依赖关系太多。

思路：能否把工作重新分组，让完成某一目标的团队拥有足够独立性？

方案：

1. **单线程负责人制度**：每项核心产品或计划，明确由一名专职领导负责，并配备同样以此为优先事项的团队。
2. **技术组织具备边界清晰的服务接口**：
   1. 团队通过**明确的 API 协议**进行调用，减少人与人之间不断发邮件协调底层服务的必要。
   2. 一旦内部能力能够像产品一样被调用，团队就可以并行工作。明确的 API 就像组织内部的服务合同。
   3. 一支团队说明自己提供什么能力、输入什么请求、保证什么结果、如何处理错误；其他团队便可以在这个公开边界内自由调用，而不必事先知道服务背后每个人是谁。

## 会前6页纸阅读

会议前，所有人花20分钟 安静阅读完 （高质量写作的）完整叙述结构的备忘录（6页纸），再开始讨论。

不允许PPT：

1. 排除 漂亮的**模板**、演讲的**语气技巧**与临场发挥、**职级**的 干扰。
2. 创造了一种相对**公平的讨论起点**。
3. **信息**在同一时刻以**相同内容呈现**给大家。

<!-- -->

1. 清晰叙述
2. 共享信息
3. 允许质疑：
   1. Bezos先假设每句话可能不成立，再寻找证据支持它。
   2. 他质疑的是论证内容，不是作者人品。
   3. 员工不应该因为领导提出质疑就觉得自己受到人格攻击，也不应该因为材料由受尊敬的团队写成，就省去推敲。
   4. 通过连续追问，一群人才能将表面一致的陈述逐渐打磨成能支撑资源决策的判断。
   5. Bezos花更多时间承认还有不知道的东西，在逻辑跳跃处停下来重新审视。（许多管理会议的隐性问题，是领导者太快想要作出判断，于是只寻找能支持自己意见的信息。）

书面管理的好处：

1. 严密的备忘录可以让人重新检查当时的证据、限制条件和被否决的方案。
2. 如果环境已经变化，新的负责人便能够明确指出旧判断哪些部分失效，而不是只说前任领导曾经同意。
3. 这种可追溯的思考记录，对长周期产品和人员变动频繁的大型组织特别重要。

# [《电话不停》By阿里·伊曼纽尔](https://mp.weixin.qq.com/s?__biz=MzY5MTE1ODU1NA==&mid=2247492182&idx=1&sn=8ef90b157fc5f6026dfc46eb05b88dd3&chksm=f43fc923c3484035984b17a972a982967792c81f025e1bcf678f8e6d72c29197499904da2dd2&cur_album_id=4636952567179329538&scene=190#rd)

**《Roll the Calls》By Ari Emanuel**

每个人都可以给自己设计课程，而老师不一定来自大学。

真正值得观察的是他的目标选择：如果低起点能把你送进最优秀的生态，那它对长期职业生涯的价值，也许远远超过一份眼下体面的工作。

有人提出任务，先说可以；如果尚不懂怎么做，就争取在真正需要交付以前学会。这种方法当然存在过度承诺的风险。

他把自己想学的领域，变成主动承担的工作。——先去找到最懂的人，再通过实际问题和交易学习。

经纪人不应该只为已有机会讨价还价，还应该主动创造交易结构，改变价值如何被创造、如何被分配。

“人生不是彩排。首演就在此刻，幕布已经升起。”

阿里发现最好的反击常常不是加入争吵，而是关掉噪音，重新服务客户、继续拨号。无论行业战争看起来多复杂，终究要回到自己能直接控制的生产动作。

不重要；就像堵车，最糟糕的是停在那里，就算不知道哪条路一定正确，也得踩油门先走。

等领域还有太多不懂。他的做法不是回学校，而是通过电话给自己设计课程：读到有意思的人，找到联系方式；反复联系，直到能够深入交谈；再通过见面、讨论具体交易和长期交往建立知识网络。

# [Luxottica Leonardo Del Vecchio](https://mp.weixin.qq.com/s?__biz=MzY5MTE1ODU1NA==&mid=2247491530&idx=1&sn=a3cacd00f1dac5247579295f581fdc23&chksm=f43c34bfc34bbda9902ec65c87879fd4e1b2202e2336e441a88d339c01a70cd072654ccc6e7f&cur_album_id=4636952567179329538&scene=190#rd)

如果你从 A 到 Z 真正理解业务，就很少会遇到完全无法解决的问题。

Del Vecchio 一生不断重复的模式：先找到行业里最好的合作对象，先从他们身上学习和借力，然后问自己——为什么这个关键环节不是我的？

“时尚更赚钱”：一个原本按功能购买的产品，一旦进入自我表达领域，产业利润结构会完全改变。

和终端顾客的直接关系。只有真正拥有零售网络，才能及时理解口味和趋势怎样变化，知道应该押什么产品，也知道利润真正在哪里。

把手上的工作做到最好，然后继续下一步。

# 《The Nolan Variations: The Movies, Mysteries, and Marvels of Christopher Nolan》By Tom Shone

每拍一部电影，他都必须相信自己正在拍有史以来最好的电影。

一个人既然决定把自己全部倒进去，就不可能只打算做一件还算不错的东西。作品最后未必真能成为最好的电影，创作者却必须相信它可能做到。

头脑需要不被信息填满的时间。

他已经知道自己想做什么，于是给自己设计了一套课程。大部分时间都用来学习那份未来工作，他没有把精力平均分给所有课堂。那是一套真正由学生推动的教育。他在其中学到了大量把电影实际组装起来的手艺。
