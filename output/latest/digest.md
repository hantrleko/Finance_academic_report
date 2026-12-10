# 金融经济学每日文献速递（2026-12-10）

共筛选到 **12** 篇文献。

> 📢 **今日综述**
>
> 本期共收录 12 篇论文。研究方向主要集中在金融经济学（8 篇）、房地产金融（2 篇）、风险管理与衍生品（1 篇）。方法上以调查数据、Transformer 模型为主。来源分布：OpenAlex（6 篇）、SSRN（2 篇）、arXiv（2 篇）。

## 1. Joint probabilistic inference of galaxy redshifts and rest-frame spectra from photometric fluxes with latent diffusion
- 来源：openalex
- 作者：Han-Yue Guo, Martin Eriksen
- 期刊/来源：Astronomy and Astrophysics
- 发表日期：2026-12-10
- 引用数：1
- 主题：Galaxy, Physics, Astrophysics, Photometry (optics), Spectral line
- 链接：[DOI](https://doi.org/10.1051/0004-6361/202660855) [链接](https://openalex.org/W7160956566)

**中文摘要（自动生成）**：【金融经济学】广域成像巡天现已为数十亿个天体提供了光度数据，而光谱观测仍较为有限，这促使人们寻找能够从光度数据中提取光谱信息的方法。我们提出了一种生成框架，用于从宽带光度通量中联合概率推断星系的红移和静止帧光谱。该模型为每个星系提供了基于采样的光度-红移概率密度函数（PDF）估计值，并据此得出精确的点估计值，同时重建出保留关键光谱特性的静止帧光谱。

我们使用来自暗能量光谱仪首次数据发布的五百万条光谱对一个光谱自编码器进行了预训练，以学习表示静止帧光谱的低维潜在空间。在给定星系宽带光度通量的条件下，扩散模型联合推断出相应的光谱潜在表示和光度红移。推断出的潜在表示被解码为高分辨率的静止帧光谱，然后通过红移和重采样转换回观测帧。从条件扩散模型中采样可以得到每个星系的完整光度-红移PDF，其点估计的精度与梯度提升决策树模型相当。在大多数情况下，重建的静止帧光谱能够再现整体连续谱形状并捕捉到显著的光谱特征。对于观测光谱信噪比较高的星系，D_n4000指数显示重建光谱与观测光谱之间有很好的一致性。平均而言，光谱重建的残差接近观测光谱的噪声水平。

潜在扩散生成模型使得可以从光度通量中联合推断星系的光度-...。研究方法：调查数据。

## 2. The performance of pre-trained vision transformers for supernova spectral classification using different spectral representations
- 来源：openalex
- 作者：J. Serrano Bell, P. Galvez Molina, V. Contreras Rojas, Willow Fox Fortino, M. Rojas
- 期刊/来源：Astronomy and Astrophysics
- 发表日期：2026-12-10
- 引用数：0
- 主题：Supernova, Artificial intelligence, Pattern recognition (psychology), Spectral line, Computer science
- 链接：[DOI](https://doi.org/10.1051/0004-6361/202662495) [链接](https://openalex.org/W7204192607)

**中文摘要（自动生成）**：【金融经济学】超新星的光谱分类是时域天文学的关键组成部分，在识别Ia型超新星事件以用于宇宙学研究方面发挥着重要作用。近年来，基于神经网络的自动化方法在该领域得到了广泛应用，这反映了人们对能够准确、稳健且能够适应现代天文调查所产生的多样化、大量光谱数据的分类工具的持续关注。在这项研究中，我们探讨了使用基于Transformer的视觉模型进行超新星光谱分类的方法，重点研究了不同光谱可视化表示方式以及微调策略对分类性能的影响，尤其是在将基于图像的架构应用于本质上为1D数据的情况下。我们使用了包含4,011个超新星光谱的数据集，并将其分为三类：普通Ia型超新星、其他Ia型亚型以及核塌缩超新星。这些光谱通过直接通量-波长可视化方法以及通量差值与波长差值热图表示法（旨在突出光谱结构的差异）被编码为线图图像。我们评估了几种预训练的Transformer架构，包括各向同性视觉Transformer（ViTs）、分层Swin Transformer以及一个经过DINOv3预训练的ViT，并研究了微调深度、可视化表示方式以及超参数选择对分类性能的影响。研究发现，普通的通量-波长线图在平均性能上优于专门设计的映射方...。研究方法：Transformer 模型、调查数据。

## 3. The Revealed Preference Approach to Time Risk
- 来源：ssrn
- 作者：Sebastian Ebert, Clément Staner
- 期刊/来源：SSRN Electronic Journal
- 发表日期：2026-12-09
- 引用数：0
- 主题：Preference, Weighting, Econometrics, Patience, Expected utility hypothesis
- 链接：[DOI](https://doi.org/10.2139/ssrn.7763678) [链接](https://openalex.org/W7248869275)

**中文摘要（自动生成）**：【风险管理与衍生品】我们开发了用于衡量时间风险偏好的揭示性偏好测试方法（即衡量人们对事件发生时间早晚的偏好），并将这些方法应用于三项基于凸预算集的新实验数据。这些测试方法用于评估风险偏好的单调性、时间风险态度、随机性（或非）耐心特征，以及现有的风险偏好模型。研究结果强烈支持随机性不耐烦行为的存在，并发现许多受试者的风险偏好行为违反了传统模型中的随机性耐心假设。广义期望贴现效用（Generalized Expected Discounted Utility, GEDU）模型能够最好地描述大多数受试者的风险偏好特征；在某些情况下，引入概率权重后模型的拟合度进一步提高。这些发现对那些假设受试者具有随机性耐心行为的描述性模型提出了质疑，同时强调了基于排名依赖性的广义期望贴现效用模型作为未来理论研究和应用研究的有效框架的潜力。。研究方法：实验方法、随机过程。

## 4. Critical transaction costs in market impact games with convex decay kernels
- 来源：ssrn
- 作者：Tobias Coad
- 期刊/来源：SSRN Electronic Journal
- 发表日期：2026-12-08
- 引用数：0
- 主题：Nash equilibrium, Mathematics, Limit (mathematics), Operator (biology), Regular polygon
- 链接：[DOI](https://doi.org/10.2139/ssrn.7772518) [链接](https://openalex.org/W7248770979)

**中文摘要（自动生成）**：【金融经济学】在Schied和Zhang [9]以及Luo和Schied [5]的研究中，n个代理人在具有衰减核G的瞬态价格影响下平仓，交易成本为θ，风险厌恶系数为γ。研究推测：当θ ≥ (n-1)G(0)/4时（对于代理人持有相同数量的头寸），或者当θ ≥ G(0)/4时（对于代理人持有的头寸总和为零），均衡策略的振荡将完全停止。这一结论在n = 2、γ = 0的情况下已经得到验证，且分别适用于指数核和对数凸核在等距时间网格上的情况。我们证明了这一结论对于所有在0点连续的凸非递增核也成立，无论n和γ取何值：当θ达到或超过这些阈值时，任何时间网格上的均衡策略都不会发生振荡；而当θ低于这些阈值时，所有足够细的时间网格上都会出现振荡。证明过程中使用了时间网格的二阶差分运算符对均衡方程进行处理，从而得到一个非对角线元素为非正且各列元素之和为零的矩阵。对于那些正定但非凸的核，当代理人持有相同数量的头寸时，上述结论可能不成立。我们还研究了无风险厌恶的连续时间情况：对于属于C²类的凸非递增核，我们推导出了一阶方程，证明了该方程有唯一解，且该解永远不会采取错误的方向进行交易；同时证明了该解是确定性策略中的纳...。研究方法：均衡模型。

## 5. Learning to Compete: Intellectual~Property and Generative AI
- 来源：arxiv
- 作者：Peter Achim
- 期刊/来源：arXiv
- 发表日期：2026-12-09
- 引用数：0
- 主题：Economics, Finance
- 链接：[链接](http://arxiv.org/abs/2612.15389v1)

**中文摘要（自动生成）**：【房地产金融】本文构建了一个微观经济框架，用于分析生成式人工智能（Generative AI）作为一种基于提示进行创作的技术。该技术的生产能力源自现有的智力成果。训练语料库的数量和构成决定了其生成具有特定特征作品的准确性。通过将统计学习方法与差异化产品竞争模型相结合，本文探讨了知识产权的经济基础及其最优配置方式。在个体输入权利制度下，人工智能的竞争可能显著抑制智力产品的创作，从而限制其自身的学习能力；而集体输入权利虽然能够维持创作激励，但可能导致训练信息的商业获取变得不具可行性。输出保护机制既能促进人类创作活动的开展，又能通过激励创作具有信息价值的作品来提升人工智能的生成质量。知识产权的最优分配需考虑智力作品的差异化程度、学习效率以及补偿创作者的商业可行性等因素。。

## 6. Level-Dependent Disappointment Preferences
- 来源：arxiv
- 作者：Kemal Ozbek
- 期刊/来源：arXiv
- 发表日期：2026-12-09
- 引用数：0
- 主题：Economics, Finance
- 链接：[链接](http://arxiv.org/abs/2612.15334v1)

**中文摘要（自动生成）**：【金融经济学】我们对涉及货币彩票的偏好进行了公理化处理，在这类彩票中，效用损失的相对权重会随着确定性等价物的变化而变化。一个替代公理将基于“介数”（betweenness）计算得出的局部指标统一到一个共同的伯努利（Bernoulli）尺度上。二元选择能够确定唯一的标准化伯努利指数，以及与每种确定收益相匹配的最佳-最差彩票中的最优奖励概率。我们定义了“递增失望敏感性”和“递减失望敏感性”，并证明了当敏感性保持不变时，Gul的弱独立性（Weak Independence）成立。通过一个奖金计划（bonus-plan）的例子，我们展示了在固定失望概率的情况下，提高共同支付金额如何改变收益的排序；在这种情况下，相同类别的收益仍被归类为“效用损失”。。

## 7. From Inclusiveness to Targeting: A Literature Review of Digital Finance in Promoting Rural Consumption and the Shift Toward a County-Level Research Perspective
- 来源：semantic_scholar
- 作者：Yuan-Jing Wang
- 期刊/来源：Financial Economics Research
- 发表日期：2026-12-03
- 引用数：0
- 主题：Economics
- 链接：[DOI](https://doi.org/10.70267/fer.v3n7.112122) [链接](https://api.semanticscholar.org/CorpusID:297137362)

**中文摘要（自动生成）**：📌 研究问题：数字普惠金融如何影响农村消费及其结构升级？现有研究在县级层面的差异化效应和精准定位方面存在哪些不足？

🔬 研究方法：采用文献综述方法，系统梳理了国内外关于数字普惠金融对农村消费影响的相关研究。

📊 核心发现：数字普惠金融主要通过提升金融可及性、降低交易成本及促进居民收入增长来影响农村消费，但其效果受家庭收入、金融素养及区域条件等因素制约；现有研究多关注整体覆盖与推广效应，对县级层面的差异化影响关注不足。

💡 应用价值：为未来研究视角向县级层面转变提供参考，有助于优化金融服务以更好地满足当地需求，从而提升农村消费的质量和规模。

## 8. Measuring Learning Outcomes in Undergraduate Finance: An Applied Direct-Assessment Approach
- 来源：semantic_scholar
- 作者：Brian D. Fitzpatrick, Shahid I. Ali
- 期刊/来源：Journal of Applied Business and Economics
- 发表日期：2026-12-05
- 引用数：0
- 主题：Business, Economics, Education
- 链接：[DOI](https://doi.org/10.33423/d3dd2t97) [链接](https://api.semanticscholar.org/CorpusID:297337688)

**中文摘要（自动生成）**：【金融经济学】本研究对76名金融专业本科生在三个学期内的学习情况进行了基于概念的前测与后测评估。学生在课程开始和结束时各完成了一次包含10个题目的评估。结果显示，他们的成绩显著提高，t（75）= 14.12，p < .001，效应量较大（Cohen’s d = 1.60）。通过OLS模型分析发现，前测成绩以及累积GPA能够正向预测后测成绩，而前测成绩和性别因素则无法起到预测作用（R2 = 0.176）。研究结果表明，简短的学习评估能够为学习效果的验证及持续改进提供依据。。

## 9. Municipal Property as a Constitutional Ground for the Economic Independence of Local Self-Government
- 来源：openalex
- 作者：Nikolay N. Nadezhin
- 期刊/来源：Municipal property economics law management
- 发表日期：2026-12-10
- 引用数：0
- 主题：Legislation, Independence (probability theory), Private property, Law, Property (philosophy)
- 链接：[DOI](https://doi.org/10.18572/2500-0349-2026-4-2-5) [链接](https://openalex.org/W7214292896)

**中文摘要（自动生成）**：【房地产金融】本文探讨了市政财产作为地方自治经济独立性的独立宪法和法律前提的重要性。文章认为，市政财产及地方预算资金不仅是市政活动的资源基础，更是市政权力真正自主性的物质保障；缺乏这些要素，地方自治作为人民民主的一种形式便会失去其实质意义。研究的方法论基础包括正式的法律分析、系统分析及学说研究，同时还对俄罗斯联邦宪法法院的立法和判例进行了分析。本文的科学创新之处在于：它将市政资产不仅仅视为民事流通的对象，而主要视为具有宪法意义的公共资产，这些资产决定了不同层级公共权力之间权力分配、财政义务及财产构成的界限。文章最后指出，根据2025年3月20日颁布的联邦法律第33-FZ号，评估市政财产的构成及其法律制度时应遵循比例性原则、地方自治物质基础的充足性标准，以及禁止对地方预算施加过度负担的原则。。

## 10. Some Aspects of Legal Regulation of Participation of Local Self-Government Bodies of the Russian Federation in International and Foreign Economic Relations (Part 2)
- 来源：openalex
- 作者：Oleg Kozhevnikov
- 期刊/来源：Municipal property economics law management
- 发表日期：2026-12-10
- 引用数：0
- 主题：Sanctions, Political science, Economic sanctions, Context (archaeology), Local government
- 链接：[DOI](https://doi.org/10.18572/2500-0349-2026-4-12-16) [链接](https://openalex.org/W7214336629)

**中文摘要（自动生成）**：【金融经济学】本文致力于探讨地方政府参与国际及对外经济关系的法律规范的历史与法律发展问题。作者研究了自1991年以来所有关于地方自治的基本法律条文，这些条文明确了在不同发展阶段巩固地方政府在国际关系及对外经济关系领域权力的规范。这些规范展现了现代三级法律体系（联邦、地区和市级）在规范地方政府行使权力方面的积极作用与局限性。通过运用宪法学、市政法学以及国家与法的一般理论所发展出的分析与综合方法，作者基于研究结果得出结论：有必要进一步完善该领域的法律规范，以此作为提高地方政府在制裁背景下保障民众生计能力、以及在我国构建集中统一的公共权力体系框架内推动地方政府发展的新方向之一。。

## 11. Inter-Municipal Cooperation in Urban Agglomeration Management: From Horizontal Forms to Vertical Governance
- 来源：openalex
- 作者：Maria Ashirova
- 期刊/来源：Municipal property economics law management
- 发表日期：2026-12-10
- 引用数：0
- 主题：Urban agglomeration, Institution, Economic geography, Horizontal and vertical, Economies of agglomeration
- 链接：[DOI](https://doi.org/10.18572/2500-0349-2026-4-16-20) [链接](https://openalex.org/W7214359509)

**中文摘要（自动生成）**：【金融经济学】一个城市集聚区由多个自治市镇组成，但本身没有独立的管理机构；因此，各项共同任务的协调依赖于市镇间合作机制。本文探讨了这种合作机制作为集聚区治理的组织与法律框架，并分析了为何这种横向合作形式难以形成稳定的治理结构。研究通过比较制度分析以及对四个集聚区（车里雅宾斯克、萨马拉-托利阿蒂、罗斯托夫和克拉斯诺达尔）的组织与法律结构的对比，来深入剖析这一问题。理论基础包括O. 威廉姆森的交易成本理论，以及空间发展过程中自然因素与制度性规范因素的区分。研究发现，在所有四个案例中，横向合作要么仅停留在形式层面，要么通过权力重新分配被转移到区域层面。这种垂直化趋势的根本原因在于制度限制：根据联邦法律第33-FZ号第75条第2款的规定，市镇间合作机构被禁止被赋予地方自治机构的权力，因此这种混合形式的合作机制无法成为集聚区的真正治理主体。。

## 12. The Right to Work in the Market Conditions: National Specifics
- 来源：openalex
- 作者：Yury E. Monastyrsky
- 期刊/来源：Labor law in Russia and abroad
- 发表日期：2026-12-10
- 引用数：0
- 主题：Presumption, Law, Work (physics), Civil law (Civil law), Legislature
- 链接：[DOI](https://doi.org/10.18572/2221-3295-2026-4-10-13) [链接](https://openalex.org/W7214721393)

**中文摘要（自动生成）**：【金融经济学】本文作者专攻民法领域，探讨了“劳动权”这一法律现象。劳动权是现代经济最重要的基础性资源，但其法律地位具有特殊性：最初在各国表现为个人雇佣关系，如今已发展成为一种与民法相分离的独立权利类型，并被赋予不可剥夺的公共法律保障，其法律地位已提升至宪法层面。在大陆法系国家（尤其是法国），相关立法也经历了演变，某些情况下出现了与泛欧洲法律框架不同的概念性例外。许多研究者认为，市场需求和经济激励因素导致民法规范逐渐“排挤”了劳动权的法律地位，但这一观点难以被所有法律体系所认同，尤其是考虑到俄罗斯联邦所确立的法律原则。劳动关系的法律推定是俄罗斯劳动法与外国劳动法之间的主要概念性差异——在俄罗斯，劳动权是由民法加以补充和规定的。。
