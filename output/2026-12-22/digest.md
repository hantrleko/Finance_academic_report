# 金融经济学每日文献速递（2026-12-22）

共筛选到 **12** 篇文献。

> 📢 **今日综述**
>
> 本期共收录 12 篇论文。研究方向主要集中在金融经济学（7 篇）、银行与信贷（2 篇）、保险与养老（2 篇）。方法上以实验方法、优化方法为主。来源分布：OpenAlex（4 篇）、SSRN（2 篇）、arXiv（2 篇）。其中 2 篇命中顶级期刊白名单。

## 1. Merge and Guide: Unifying Model Merging and Guided Decoding for Controllable Multi-Objective Generation
- 来源：openalex
- 作者：Guofu Xie, Chen Zhang, Xiao Zhang, Yunsheng Shi, Ting Yao
- 期刊/来源：Computational Linguistics
- 发表日期：2026-12-22
- 引用数：1
- 主题：Merge (version control), Computer science, Controllability, Decoding methods, Algorithm
- 链接：[DOI](https://doi.org/10.1162/coli.a.671) [链接](https://openalex.org/W4414969833)

**中文摘要（自动生成）**：【金融经济学】摘要  
用户的信息需求往往具有高度多样性。一个关键挑战在于如何在测试过程中快速适应多样化的用户需求，同时实现可控的多目标生成。现有的基于合并的方法由于忽视了模型调优过程中各目标之间的影响，因而无法达到最佳性能。此外，这些方法仅在参数层面实施控制，而由于从参数到最终模型输出的路径漫长且复杂，这种控制方式不够直接，难以获得最优结果。在解码阶段引入控制机制可以提供更直接的指导方式。然而，现有方法通常会汇总多个专家模型的输出结果（logits），这严重依赖于专家模型的能力，并导致较大的计算开销。为了解决这些问题，我们提出了一种两阶段融合与引导（Merge-And-Guide, MAGE）框架，该框架利用模型融合来实现引导解码。在引导解码的过程中，我们首先识别了引导信息与基础模型之间的关键兼容性问题。为了解决这一问题，我们在第一阶段提出动态构建基础模型的方法：首先寻找一系列能够考虑多个目标影响的骨干模型，从而得到更加稳健的基础模型；在第二阶段，我们分别准备显式和隐式的价值模型，然后通过模型融合将这些价值模型整合为统一的指导信息，用以指导第一阶段得到的基础模型的解码过程。我们通过实验研究了...。研究方法：实验方法。

## 2. Optimization frameworks and learning algorithms for discrete-time mean field games
- 来源：openalex
- 作者：Xin Guo, Mathieu Laurière
- 期刊/来源：Foundations and Trends® in Optimization
- 发表日期：2026-12-22
- 引用数：0
- 主题：Markov decision process, Uniqueness, Convergence (economics), Field (mathematics), Computation
- 链接：[DOI](https://doi.org/10.1108/ftopt-03-2025-0043) [链接](https://openalex.org/W7225144193)

**中文摘要（自动生成）**：【金融经济学】本专著探讨了具有有限状态和行动空间的离散时间平均场博弈，重点关注优化模型与学习算法的应用。研究从马尔可夫决策过程（MDPs）和有限玩家随机博弈出发，引入了平均场纳什均衡的概念，在适当的假设下证明了均衡的存在性与唯一性，并阐述了平均场均衡如何在大型有限玩家博弈中近似实现均衡解。通过将MDPs的线性规划模型与占优测度及原始-对偶方法相结合，该专著将均衡计算与数学优化技术联系起来。书中介绍了固定点迭代、虚拟博弈、在线镜像下降法等基于优化的算法，并分析了它们的收敛性质与局限性。通过数值实例，展示了群体运动、交通路由、流行病控制以及多均衡解的计算应用。本书融合了实例分析、理论成果与实用算法，并通过参考文献为读者提供了与相关学术研究的联系。。研究方法：随机过程、优化方法、均衡模型。

## 3. The Valuation Hierarchy: Why Some Sectors Command Premium Multiples
- 来源：ssrn
- 作者：Soubhik Das
- 期刊/来源：SSRN Electronic Journal
- 发表日期：2026-12-21
- 引用数：0
- 主题：Earnings before interest, taxes, depreciation, and amortization, Valuation (finance), Economics, Earnings, Multiple
- 链接：[DOI](https://doi.org/10.2139/ssrn.7760139) [链接](https://openalex.org/W7247544279)

**中文摘要（自动生成）**：【金融经济学】为什么软件公司的1美元收益能够卖出比建筑承包商更高的价格？本文认为，大多数跨行业估值溢价实际上并非真正的溢价，而是由于不同行业在商业模式和经济特性上的差异所导致的。作者提出了一种对收入倍数的对数分解方法，将这种差异分解为利润率和定价因素两部分，并将其应用于美国20家人工智能/前沿科技及民用基础设施领域的上市公司。人工智能公司的市盈率（收入倍数）为基础设施公司的7.5倍，但其中92%的差异（以对数形式表示）可以通过EBITDA利润率来解释；换句话说，每单位EBITDA所对应的溢价仅为17%。在市场层面，标普500信息技术板块在2026年末的预期市盈率（17.3）低于工业板块（21.7）和消费必需品板块（23.7），这一变化主要是由于指数盈利预期的上升（33.6%），而非股价的下跌所致。作者将这些发现与股市的运行机制联系起来，分析了指数倍数的谐波均值结构、成长行业的持续周期，以及溢价可能通过价格或收益两种方式被消除的机制。。

## 4. Beyond the Scalar Standard Monetary Information Loss, Structural Limits, and the Case for Functional Separation
- 来源：ssrn
- 作者：Serkan Kara
- 期刊/来源：SSRN Electronic Journal
- 发表日期：2026-12-18
- 引用数：0
- 主题：Valuation (finance), Mathematics, Scalar (mathematics), Mathematical economics, Probabilistic logic
- 链接：[DOI](https://doi.org/10.2139/ssrn.7683772) [链接](https://openalex.org/W7225898933)

**中文摘要（自动生成）**：【货币政策与宏观经济】**背景与问题陈述**：在动态的、多维的经济体系中，单一的标量货币单位能否作为通用的价值标准？传统的货币理论将价格汇总视为一个优化问题，而生物物理学和生态经济学则指出了标量价值评估的物理局限性。本文通过证明货币信息的丢失是数学上必然发生的现象，而非汇总方法的缺陷，从而解决了这一根本性的结构冲突。

**核心数学结果（四条独立路径）**：我证明了对于任意连续的标量价值函数 f: U ⊆ ℝⁿ → ℝ（其中 n ≥ 2），它在每个开集上都是非单射的，即会将经济上不同的状态映射到相同的货币价值上。这一结构限制通过四个互补的规则性类别独立得到验证：  
1. **微分核（C¹ 函数）**：秩-零定理（dim ker Df(x) = n-1）；  
2. **克拉克核（局部利普希茨函数）**：广义梯度（dim ker_C ≤ n-1）；  
3. **拓扑核（连续函数）**：博苏克-乌拉姆定理（在所有开集上均非单射）；  
4. **组合核（离散价格目录）**：加权赫芬达尔碰撞指数 ρ_f^disc > 0。  
这四条路径共同构成了一个统一的、不受规则性影响的“上限定理”，用于描述标量价...。研究方法：优化方法。

## 5. The Optimality of the Straight-Jacket Auction
- 来源：arxiv
- 作者：Joseph Basford, Daniele Condorelli
- 期刊/来源：arXiv
- 发表日期：2026-12-21
- 引用数：0
- 主题：Economics, Finance
- 链接：[链接](http://arxiv.org/abs/2612.34781v1)

**中文摘要（自动生成）**：【金融经济学】垄断者向一位具有加性偏好且价值在单位区间上均匀分布的买家出售多种商品。我们证明了Giannakopoulos和Koutsoupias（2018年）的猜想：即使卖方可以提供抽奖机制，直筒拍卖（Straight-Jacket Auction）也能实现任何有限数量商品的预期收入最大化。买家自行选择购买的商品，并支付一个仅与其购买数量相关的价格。当购买数量为正时，商品的边际价格会持续下降；当购买数量为零时，边际价格为零。我们证明，在几乎所有情况下，最优拍卖机制都是唯一的。因此，即使价值联合分布发生微小变化，卖方也不会因维持原有价格而遭受任何一级收入损失。我们的证明完全基于分析方法。。

## 6. Optimal Dynamic Pricing under Price Bounds and Market Penetration Constraints: A Bass Diffusion Approach
- 来源：arxiv
- 作者：Achraf Bouhmady, Nadia Raissi, Mustapha Serhani
- 期刊/来源：arXiv
- 发表日期：2026-12-21
- 引用数：0
- 主题：Economics, Finance
- 链接：[链接](http://arxiv.org/abs/2612.34464v1)

**中文摘要（自动生成）**：【金融经济学】我们研究了当垄断者需要将新耐用产品的价格控制在监管机构或市场惯例设定的价格区间 [P_min, P_max] 内，并且累计销售额必须达到最低市场渗透率 x(T) >= eta N 时，该垄断者应如何在整个产品生命周期内制定价格。需求遵循具有指数价格响应的 Bass 扩散模型。我们在价格恒定的情况下推导出了扩散路径的封闭形式，并明确了目标的实现可行性阈值；同时证明了最优价格路径的存在性，并通过 Pontryagin 最大值原理对其进行了描述。由于哈密顿量在极值路径上是常数，因此必要条件也是充分条件；最优价格呈现出一种反馈机制，即其仅通过 Bass 采用率来影响累计销售额。我们的主要研究发现如下：在累计销售额达到 Bass 曲线拐点之前，最优价格呈非递减趋势；达到拐点后则转为非递增趋势。因此，任何最优策略都包含“价格下限 → 价格上涨 → 价格上限 → 价格下降 → 再次价格下限”的子序列；而在拐点之前进行降价从来都不是最优选择。通过以季度 iPhone 销量数据为基准的数值模拟发现，如果始终维持价格上限，将无法实现 50% 的市场渗透率目标。最优策略应从价格下限开始，持续上调价格，...。研究方法：模型校准。

## 7. Capital Market Reaction to the 2025 Replacement of the Minister of Finance: An Event Study of LQ45 Banking Stocks on the Indonesia Stock Exchange
- 来源：semantic_scholar
- 作者：Jelita Amelia, Cristine Prestarika Lukito
- 期刊/来源：Economics & business journal :
- 发表日期：2026-12-18
- 引用数：0
- 主题：Economics, Business
- 链接：[DOI](https://doi.org/10.61536/escalate.v4i4.1046) [链接](https://api.semanticscholar.org/CorpusID:298228321)

**中文摘要（自动生成）**：【银行与信贷】涉及战略性经济官员的政治事件可能会影响投资者的看法，并引发资本市场的反应。2025年9月印度尼西亚财政部长更迭，增加了人们对未来财政政策和银行业前景的不确定性。本研究聚焦于银行业，旨在通过分析LQ45指数中银行股票的异常收益和交易量活动（TVA），来探讨市场对这一部长更迭的反应。研究采用了定量分析方法和事件研究法，设置了为期11个交易日的事件窗口（t-5至t+5）。通过目的性抽样，从LQ45指数中的银行股票中选取了7家样本公司。数据来源包括每日股票收盘价、雅加达综合指数（JCI）、交易量和流通股数等二手资料。数据分析使用了Shapiro-Wilk正态性检验、单样本t检验、单样本Wilcoxon符号秩检验和配对样本t检验。结果显示，在t-3、t0、t+3和t+5这三个时间点均出现了显著的异常收益，其中在公告日（t=0）的负面反应最为强烈，收益率为-4.1%。事件发生前后的交易量也存在显著差异（p=0.046）。这些发现表明银行业对财政领导层变动非常敏感，说明部长更迭这一事件包含了能够影响投资者行为的信息；不过市场反应具有选择性，并且在事件窗口内的分布并不均匀。。研究方法：事件研究。

## 8. When Cooperation Pays: Industry‐Finance Cooperation and the Cost of Debt
- 来源：semantic_scholar
- 作者：Hai-Tong Li, Xin-Yue Zhang, Bo Huang, Yi-Xuan Wang
- 期刊/来源：Economics & Politics
- 发表日期：2026-12-15
- 引用数：0
- 主题：Economics, Business
- 链接：[DOI](https://doi.org/10.1111/ecpo.70084) [链接](https://api.semanticscholar.org/CorpusID:298088133)

**中文摘要（自动生成）**：【金融经济学】我们研究了产业与金融合作如何影响企业的债务成本。以中国的产业金融合作试点项目为准自然实验对象，我们采用分阶段差异-in-differences（DID）模型进行分析，发现该政策确实降低了企业的债务成本。作用机制主要体现在信息透明度的提高、债权人保护力的增强以及企业投资纪律的改善等方面。对于那些拥有较好本地技术环境或信息与融资条件较弱的企业而言，债务成本的下降幅度更为显著。此外，该政策对企业价值和生产率的影响在债务成本较高的企业中更为积极。我们的研究结果表明，政府引导下的产业金融合作有助于改善企业的债务融资环境。。研究方法：自然实验、实验方法。

## 9. Decision Assistance and Steering in Health Insurance
- 来源：nber
- 作者：Ian McCarthy, Evan Saltzman
- 期刊/来源：NBER Working Papers
- 发表日期：
- 引用数：0
- 主题：Economics, Finance
- 链接：[链接](https://www.nber.org/papers/w36149#fromrss)

**中文摘要（自动生成）**：【保险与养老】在许多市场中，消费者依赖代理人或其他中介机构来辅助决策。这些代理人对消费者决策的影响，以及企业对其代理人行为的影响，对这些市场的效率具有重大意义。在本文中，我们利用2014年至2019年间加州平价医疗法案（ACA）保险交易所的参保数据，研究了决策辅助与企业引导对消费者福利的影响。研究发现，私人代理人有助于改善消费者的保险计划选择，并确保家庭持续参保；相比之下，基于佣金的引导行为所带来的福利成本相对较低。具体而言，使用决策辅助服务的参保者选择劣质保险计划的可能性降低了42%。我们还发现，企业通过支付代理人佣金能够显著影响消费者的决策——每月向代理人支付的佣金每增加1美元，就能使通过代理人辅助完成的参保人数增加相当于净月保费降低1.44美元的效果。将这些估计结果纳入保险公司的定价结构模型后，我们权衡了决策辅助带来的福利价值与佣金所造成的扭曲效应。我们的反事实分析表明：如果取消代理人服务且不提供其他决策辅助方式，未参保者的比例将上升6.5个百分点，整体福利水平也会下降；而用导航员替代代理人则基本不会改变保险覆盖范围，同时由于避免了佣金的转嫁，保费还会降低。。研究方法：结构模型。

## 10. Differential Impacts of Medicare, Medicaid, and Private Health Insurance
- 来源：nber
- 作者：Marcus Dillender
- 期刊/来源：NBER Working Papers
- 发表日期：
- 引用数：0
- 主题：Economics, Finance
- 链接：[链接](https://www.nber.org/papers/w36150#fromrss)

**中文摘要（自动生成）**：【保险与养老】医疗保险既会影响患者获得的医疗服务类型，也会影响这些服务的费用。然而，比较不同医疗保险类型的因果关系的证据仍然较为有限。本文利用科罗拉多州的相关行政医疗数据，分析了在医疗紧急情况下，医疗保险（Medicare）相较于私人保险（private insurance）和医疗补助计划（Medicaid）的效应。研究结果表明，与私人保险相比，医疗保险使医疗服务的相对价值单位增加了9.5%；与医疗补助计划相比，则增加了12.3%。尽管如此，与私人保险相比，医疗保险降低了总体医疗费用的46%，这说明医疗保险较低的收费标准足以抵消额外医疗服务所带来的成本增加。而与医疗补助计划相比，医疗保险反而使总体医疗费用增加了27%。医疗保险降低了患者的自付费用和财务风险（相对于私人保险而言），但相对于医疗补助计划而言，这一效果并不明显。研究还表明，不同的医疗保险类型会导致医疗服务利用度和支出水平的显著差异；当不同保险公司的支付费率存在较大差异时，较高的医疗服务利用度并不一定会带来更高的支出。。

## 11. To AI or Not to AI: The Role of Artificial Intelligence in Graduate Medical Education
- 来源：openalex
- 作者：Christopher Burrows, Stephanie Bowen
- 期刊/来源：Forum for United Leaders in Graduate Medical Education journal
- 发表日期：2026-12-22
- 引用数：0
- 主题：Accreditation, Graduate medical education, Medical education, Artificial intelligence, Work (physics)
- 链接：[DOI](https://doi.org/10.70785/kmst5737) [链接](https://openalex.org/W7252669361)

**中文摘要（自动生成）**：【银行与信贷】研究生医学教育（Graduate Medical Education, GME）的管理工作受到复杂的认证标准、大量的文件处理以及高风险的沟通需求的制约。随着对协调员、项目负责人和教职员工的管理要求持续增加，人工智能（Artificial Intelligence, AI）为提升运营效率和生产力提供了强大的工具。在研究生医学教育领域，核心问题并非AI是否会取代医疗专业人员——这显然是不可能的。相反，关键在于如何以负责任和符合伦理的方式利用AI，作为辅助工具来支持GME领导者们已经在进行的重要工作。。

## 12. AUTOMATED FRUIT FRESH AND DAMAGE RECOGNITION USING CNN ENSEMBLE TRANSFER LEARNING
- 来源：openalex
- 作者：Bharath Kumar T, Deepak Prashar
- 期刊/来源：Fruit Growing Research
- 发表日期：2026-12-22
- 引用数：0
- 主题：Bottleneck, Computer science, Food spoilage, Key (lock), Artificial intelligence
- 链接：[DOI](https://doi.org/10.33045/fgr.v42.2026.18) [链接](https://openalex.org/W7252669422)

**中文摘要（自动生成）**：【金融经济学】减少家庭水果浪费是可持续发展目标12.3的关键目标之一，该目标旨在到2030年将全球食物损失和浪费量减少一半。水果变质的一个主要原因是无法及时发现早期损伤的迹象。本文提出了一种基于卷积神经网络（CNN）的集成模型，用于水果新鲜度分类，以帮助家庭更科学地管理食物库存并制定减少浪费的策略。该模型以水果照片作为输入数据，将三个预训练网络（ResNet-50、VGG16和DenseNet）提取的特征进行融合处理，形成统一的特征序列，再输入到线性层中进行分类。数据集包含六类水果：新鲜苹果、新鲜橙子、新鲜香蕉、腐烂苹果、腐烂橙子和腐烂香蕉，共计8400张图片。该模型在Kaggle数据集上的测试准确率为99.39%，其性能已通过与其他现有系统进行对比验证。模型的准确率、精确度、召回率和F分数等指标均体现了其对新鲜水果和腐烂水果的有效分类能力。然而，处理大量样本时，普通的CPU硬件难以满足需求，此时可能需要使用高性能计算设备（如GPU）来提升处理效率。。
