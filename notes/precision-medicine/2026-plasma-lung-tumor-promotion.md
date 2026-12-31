# Plasma signals of lung tumor promotion for molecular cancer prevention

<!-- wechat-style-reviewed: 2026-12-31 -->

一位有长期吸烟史、年龄超过 50 岁的人，可能符合肺癌筛查条件，却未必会在近期发生肺癌。把这类人全部纳入药物预防试验，真正发生终点事件的人仍然太少；只按年龄和重度吸烟史筛选，又会漏掉轻度或从不吸烟者。

CANTOS 随机心血管预防试验的探索性分析曾提示，抗炎药 canakinumab 可能降低肺癌发生率；但另外针对转移性一线或辅助治疗场景的非小细胞肺癌试验未显示疗效。两类证据共同提示 IL-1β 抑制可能存在一个很早的干预窗口，真正的问题是：怎样在临床可见肿瘤出现以前，找到更可能受益的人？

这项研究给出的答案不是一个“肿瘤释放量”指标，而是一组由 14 种血浆蛋白构成的肺部炎症信号。作者先在 48,099 名 UK Biobank 参与者中发现它，再用外部人群、肺组织单细胞数据、EGFR 驱动的小鼠模型、颗粒物暴露实验和 CANTOS 生物标志物亚组追问同一件事：这组信号是否在读取一个有利于肿瘤启动的肺泡微环境。

结果支持它用于风险富集，却还不足以成为临床用药伴随诊断。CANTOS 高签名亚组的 NNT 点估计为 55（95% CI 30–343）；低签名组虽报告为 1,516，但原文未给置信区间，且对应 OR 为 0.91（95% CI 0.34–2.48，\(p=0.803\)），不能把 1,516 当作稳定的正向疗效估计。连续签名与治疗的交互检验为 \(p=0.19\)，这仍是需要前瞻验证的探索性结果。

## 01｜为什么只看年龄和吸烟史还不够

现行筛查主要覆盖有显著吸烟史的中老年人。它适合决定谁接受低剂量 CT，却不够精细到决定谁应长期接受抗炎药：高风险标签下的绝对肺癌发生率仍低，预防试验需要很大样本量。

另一端是轻度或从不吸烟者。TALENT 队列中 93.3% 的参与者从不吸烟，说明仅依赖重度吸烟史会遗漏一部分真实病例。

这篇论文因此寻找的不是“有没有吸烟暴露”，而是暴露、突变细胞与宿主肺部反应是否已经共同形成了一个可在血液中读出的促肿瘤状态。

## 02｜这项研究到底做了多大规模

发现阶段使用 UK Biobank 的 48,099 人，其中 375 人在随访中诊断肺癌。每人的基线血浆测量 2,923 种蛋白，采血到诊断的中位时间为 5.6 年；数据按 75:25 分为训练集和同一 UK Biobank 内的留出测试集。

8 个外部蛋白组数据集按 Results 的汇总口径包括 2,198 例肺癌和 53,641 名非癌对照，其中 UKCTOCS 提供诊断前纵向样本。官方 Table S1 的八行若直接相加却是 2,600 例和 56,462 名，论文没有给出去重或分析集构造的算式；两套口径必须并列保留。作者另外分析了 TRACERx 的术前术后样本、以从不吸烟者为主的 TALENT、4,651 名 CANTOS 生物标志物亚组参与者，以及人肺图谱和早期肺腺癌演化病变转录组；这几部分回答的问题和样本口径并不相同。

机制部分并非只做相关性解释。作者在多种肺上皮谱系中启动 EGFR-L858R，结合 Trp53 缺失、颗粒物暴露、IL-1β 刺激或阻断、单细胞/单核 RNA 测序、肺切片活成像和小鼠纵向血浆蛋白组，追踪信号从何而来。

## 03｜14 种蛋白比现有风险模型多提供了什么

模型最终保留 14 种蛋白——CXCL17、CDCP1、GDF15、PIGR、TNFSF13B、PLAUR、MMP12、CEACAM5、WFDC2、ALPP、PRSS8、LAMP3、SFTPD 和 SFTPA1——以及年龄、吸烟状态、包年数和既往 COPD。留出测试集有 12,025 人、75 例肺癌；组合模型 AUC 为 0.865（95% CI 0.824–0.902），优于 LLPv3 的 0.806（0.758–0.850；DeLong \(p=0.01\)）。其余比较模型依次为 LCRAT 0.774、PLCOm2012 0.766、Bach 0.758 和 LLPv2 0.677。

蛋白单独模型与临床变量单独模型的区分能力相近（DeLong \(p=0.26\)），但把两类信息合并后，模型显著优于任一单独模型。蛋白的增量因此不是替代年龄和吸烟史，而是补上临床变量未捕获的生物学状态。

在固定 20% 假阳性率时，组合模型灵敏度为 0.776（95% CI 0.687–0.857），高于 LLPv3 的 0.622（95% CI 0.518–0.718）。原文把这一点位差异的 \(p=0.0012\) 称为 DeLong 检验；但 Methods 只定义了 AUC 差异的 DeLong 检验，现有材料不足以复现固定假阳性率点位的这一 \(p\) 值。相对 LLPv3，最明显的增益出现在诊断前 2–4 年。

图 1 的关键不是单独某一种蛋白，而是三层一致性：汇总 8 个外部数据集的随机效应分析后，14 种蛋白各自的合并关联方向均为正；UKCTOCS 中 WFDC2、CXCL17 和 CEACAM5 在 98 例未来病例里于诊断前约 2 年开始高于 150 名对照；基因表达又主要定位于肺上皮、髓系细胞和成纤维细胞。

需要区分两种“验证”。外部数据复现的是 14 个单蛋白的合并关联方向，不是完整 XGBoost 模型在 8 个数据集中的校准、灵敏度和临床净获益；完整模型的性能比较仍主要来自同一 UK Biobank 的留出集。

![Fig. 1：14 蛋白风险签名的发现、验证和组织来源](../../assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig1-plasma-risk-signature.png)

## 04｜这组信号来自已经形成的肿瘤吗

数据更像是在读取肺部损伤和促肿瘤微环境，而不是单纯读取肿瘤体积。GTEx 的 19,788 个样本中，这组基因在肺组织的表达高于其他组织；Human Lung Cell Atlas 的 50,000 个细胞子集中，信号以肺泡Ⅱ型细胞和分泌型上皮细胞最突出。

如果信号主要由成熟肿瘤释放，它理应随分期升高，并在切除后下降。TRACERx 可用血浆蛋白组全队列纳入 482 人，签名没有随肿瘤分期升高；在至少 2 年未复发且有术后样本的子集中，切除肿瘤后也未显著下降，但论文没有报告这一配对子集的确切 n。

但“不是肿瘤负荷”不等于“肺癌特异”。这组签名在 COPD、特发性肺纤维化和当前吸烟者中也升高；柴油交叉实验被作者概括为 6 个可测成分中 3 个升高，但按 Methods 预设的 fold-change 门槛只有 1 个同时达标，更没有验证完整签名。它更适合作为肺部炎症和肿瘤促进状态的风险读数，不能直接当作确诊肺癌的检测。

## 05｜不同起源的上皮细胞为什么会走向同一危险状态

作者分别在基底细胞、神经内分泌细胞、club 细胞和肺泡Ⅱ型细胞中启动 EGFR-L858R，并在 EPT 模型中同时删除 Trp53。四组小鼠都形成了肺腺癌。相比前两组，club 和肺泡Ⅱ型细胞组更早检出肺结节，生存期也更短。

按上述顺序，首次检出结节的比较纳入 9、8、12、13 只小鼠，生存和终点组织学比较纳入 9、7、12、13 只。到了终点，无论看组织形态，还是比较整块肿瘤的 RNA 表达谱（每组分别取 5、4、5、5 只小鼠各 1 个肿瘤），都很难区分细胞起源。

真正共同的地点是肺泡。基底细胞来源的突变细胞可在气管中停留 12 个月而不形成病灶，同一只小鼠却在肺泡区形成 SPC 阳性肺腺癌。论文展示的一次代表性肺切片活成像实验使用 n=4 只小鼠、每只 2–3 个视野，并重复 2 次且方向一致；其中 EGFR 突变 club 细胞向肺泡迁移的比例为 33%，对照为 1%。

这些细胞在形成腺瘤前经历了什么？作者用只引入 EGFR-L858R 的 ET 小鼠和野生型对照，分析了 100 只小鼠的 37,627 个细胞核。单核 RNA 测序追踪了基底、club 和肺泡Ⅱ型细胞。神经内分泌细胞数量太少，未纳入这项分析。

与同一谱系的野生型细胞相比，三种来源的突变细胞逐渐汇聚到类似 KAC 的状态。KAC 是一种可塑性较高的肺泡过渡状态，Krt8、Cldn4 和 Itga2 表达较高。来自基底和 club 细胞的 KAC 仍保留部分起源特征。

空间分析覆盖了四种起源。诱导后 20–36 周，作者在四组 ET 小鼠的肺泡增生灶和腺瘤中都观察到 EGFR-L858R 与 Cldn4 双阳性细胞。按基底、神经内分泌、club 和肺泡Ⅱ型细胞的顺序，四组分别有 4、5、3、3 只小鼠，双阳性细胞密度的组间差异未达显著。

那么，血浆中的蛋白信号会随突变细胞的变化一起增强吗？单核测序检出了 14 种蛋白对应基因中的 12 个。基于这 12 个基因的表达评分在野生型 club 和肺泡Ⅱ型细胞中最高，在突变细胞和 KAC 中反而下降。这提示周围未突变细胞可能是血浆信号的来源之一。

![Fig. 2：不同上皮谱系向 KAC 状态和肺泡生态位汇聚](../../assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig2-lineage-kac-convergence.png)

## 06｜颗粒物和 IL-1β 怎样把血浆信号与癌变连起来

作者分析了 39 只小鼠的 42,463 个未发生重组、未表达 EGFR-L858R 的 tdTomato 阴性/EGFR-wild-type 肺细胞。颗粒物单独使野生型肺泡Ⅱ型细胞上调 Sftpa1、Wfdc2 和 Lamp3；仅有邻近 EGFR 突变克隆时，野生型上皮和髓系细胞也会上调多种签名基因；两者共同存在时，肺泡Ⅱ型细胞和肺泡巨噬细胞的反应更广。

IL-1β 是这条联系的候选中介。小鼠肺泡类器官中 12 个可测签名基因有 8 个在 IL-1β 后升高；在 2 份独立人胎肺样本、2 次独立实验的肺泡Ⅱ型类器官中，4 个高表达候选有 3 个升高。颗粒物处理肺切片还会增加 Lamp3 蛋白释放。

更关键的是，颗粒物改变的不只是签名。相对 PBS，颗粒物在 EGFR 突变肺内（n=11–12/组）和同一小鼠来源的配对肺切片（n=8）中都增加 Cldn4+ KAC；对 34,459 个谱系标记细胞核的分析显示，颗粒物暴露 KAC 的 1,298 个上调基因中，超过 30% 与晚期肺腺癌程序重叠。第 10 周的组织学比较分别使用 PBS n=9、5 μg 颗粒物 n=10、50 μg n=10，分布随剂量从增生偏向侵袭性癌。它支持颗粒物把早期过渡状态推向恶性，而不只是造成短暂炎症。

小鼠血浆提供了时间维度。野生型小鼠的信号在颗粒物暴露 3 周后短暂升高，停止暴露 7 周后回到基线；EGFR-dox 小鼠则在第 3–10 周持续升高。人群中，当前吸烟者的签名高于既往或从不吸烟者；6 人交叉实验以 300 μg/m³ 柴油尾气或过滤空气暴露 2 小时，并在 24 小时后采血。作者按 Table S8 的 nominal \(p\) 值标出 MMP12（FC 1.626，\(p=0.0286\)）、PLAUR（FC 1.422，\(p=0.0264\)）和 TNFSF13B（FC 1.316，\(p=0.0498\)）升高；但按 Methods 声明的 FC≥1.5 且 \(p\le0.05\)，只有 MMP12 达标。

TALENT 蛋白组总队列包括 251 例未来病例与 501 名匹配对照，但 PM2.5 分层后的各组 n 没有单列。病例类型也有原文冲突：Methods 把 251 例都写作 incident invasive LUAD，Results 却称其中 62.1% 为 adenocarcinoma。

对照中有 4/10 个可测蛋白与较高 PM2.5 相关；高 PM 的未来病例相对低 PM 对照有 7/10 个蛋白升高，10 蛋白总分也最高。病例内部高 PM 与低 PM 的总分差异为 \(p=0.014\)。这仍是按住址估算的一年暴露关联，不能当作个体剂量—反应实验。

这些结果建立的是“暴露或突变克隆—IL-1β 炎症—周围肺细胞—血浆信号”的证据链。它们仍未证明 14 种蛋白本身推动癌变，也未证明人血浆的全部变化都来自 KAC 周围生态位。

![Fig. 3：颗粒物、EGFR 突变克隆和 IL-1β 对签名的诱导](../../assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig3-pm-signature-induction.png)

## 07｜它真的能筛出更适合抗 IL-1β 预防的人吗

CANTOS 生物标志物亚组共 4,651 人，只能测到 14 种蛋白中的 10 种。基线高签名组后来发生肺癌 62/2,326（2.67%），低签名组为 17/2,325（0.73%）；高低组的调整 HR 为 2.15（95% CI 1.23–3.77）。

这个按中位数划分的高低组并非完全随时间漂移：在安慰剂组具有基线和 12 个月可比较测量的 1,314 人中，82% 仍处于同一中位数分组（\(\chi^2=536\)，\(p<0.001\)；Cohen's \(\kappa=0.64\)），净重分类指数为 −0.02。这里的 1,314 是可比较人群的分母，不是保持原分组的人数。结果支持一年内的中等稳定性，却不等于已经建立跨平台绝对阈值。

按每 1 个 pooled SD 计算，签名在基线、3 个月和 12 个月与后续肺癌的 HR 分别为 1.609（95% CI 1.217–2.127，\(p=0.00085\)）、1.554（1.165–2.071）和 1.690（1.251–2.282），三个时间点之间未见效应修饰（Wald \(p=0.604\)）。原文另报未经同一 pooled-SD 口径说明的连续基线签名 HR 为 8.82（95% CI 2.79–27.82）；两种尺度不同，不能直接比较 HR 大小。

本次回顾性分析将 CANTOS 的 canakinumab 治疗臂合并比较，未报告各剂量在签名亚组内的单独效应，因此以下数字不能归属于某一种剂量方案。在高签名组，安慰剂与 canakinumab 的肺癌发生率分别为 3.88% 和 2.06%，OR 为 0.52（95% CI 0.31–0.86，\(p=0.013\)）；低签名组分别为 0.78% 和 0.72%，OR 为 0.91（95% CI 0.34–2.48，\(p=0.803\)）。由绝对风险差换算，高签名组 NNT 为 55（95% CI 30–343）；低签名组的 1,516 只是没有置信区间的点估计，结合其宽 OR 区间和不显著结果，不能解释为已证实但幅度较小的获益。

图 4E 列出随访各时点仍处于风险集的人数。第 0 个月，高、低签名组分别为 2,325 人和 2,324 人，各比上文的基线人数少 1 人。原文未解释这一差额，图 4C 也未逐臂列出发生率的分母。

签名越高，治疗获益就越大吗？与安慰剂相比，canakinumab 在高签名组的 HR 为 0.53（95% CI 0.32–0.87），低签名组为 0.92（95% CI 0.34–2.48）。直接检验连续签名与治疗的交互作用时，\(p=0.19\)。两组的治疗效应是否有差异，仍需要验证。

在人组织中，作者重分析了 165 份手术切除的早期肺腺癌演化病变及其 165 份邻近正常组织的 bulk RNA。病变包括非典型腺瘤样增生（AAH）25 份、原位腺癌（AIS）69 份和微浸润腺癌（MIA）71 份；队列中 92% 为从不吸烟者、69% 为女性，MIA 的非浸润区与浸润区分开分析。

签名从正常到 AAH 升高（\(p=1.19\times10^{-4}\)），从 AAH 到 AIS 继续升高（\(p=1.19\times10^{-2}\)），在 MIA 的非浸润区与浸润区之间则保持稳定。签名与 KAC 转录特征的线性相关为 \(R^2=0.47\)、\(p=3.7\times10^{-57}\)。这是横断面手术标本的组织 bulk RNA 分类比较，不能证明同一病灶沿正常—AAH—AIS—MIA 纵向演进，也不能把组织 GSVA 当作血浆蛋白测量；它同样不能证明 KAC 制造了血浆信号或驱动病变进展。

小鼠干预结果支持生物学合理性：在同一只小鼠来源的配对肺切片中，抗 IL-1β 相对 IgG 降低 Cldn4 阳性细胞，但本地 PDF 图注没有单列这一比较的 n；补充类器官实验汇总 3 次独立实验，抗 IL-1β 组 8 只小鼠相对 IgG 组 7 只小鼠的类器官形成效率下降；体内阻断实验为 n=10/组，抗 IL-1β 相对 IgG 降低第 10 周 EGFR-L858R 阳性病灶密度。但这些结果仍不是一项按签名前瞻入组的人体肺癌预防试验。

![Fig. 4：CANTOS 风险分层、早期肺腺癌演化病变和 KAC 阻断](../../assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig4-cantos-prevention-stratification.png)

## 08｜这项研究真正改变了什么

最重要的概念变化，是把肺癌预防标志物从“尽早发现一个已经存在的肿瘤”转向“发现一个正在帮助肿瘤启动的组织状态”。这一解释与信号可早于诊断多年、与分期关系不强，且在 TRACERx 最后可用的术后随访样本中未显著下降相符，但组织来源仍是机制推断。

在试验设计上，它提出一种可执行的富集路径：先用临床危险因素定义候选人群，再用相对稳定的血浆信号提高事件率，最后检验 IL-1β 等干预是否只在特定生物学状态中有效。近期价值是优化预防试验入组，而不是直接给个人开具 canakinumab。

这套框架也比单纯追求更高 AUC 多走了一步。作者用组织定位、谱系追踪、环境暴露和药物阻断解释模型为何可能有效；即便最终 14 蛋白组合需要调整，“风险模型—组织机制—可干预靶点”的连接方式仍可迁移。

## 09｜对我们的研究有什么可借鉴

迁移到胃癌或胃癌前病变时，可以把“吸烟史—肺部促肿瘤签名—短期肺癌”改写为“Hp/病理分层—黏膜或血浆促癌状态—异型增生/早癌”。重点不是病例与健康人的横断面 AUC，而是在已知高风险人群中预测谁将在可干预时间窗内进展。

队列应预先保留临床基线模型，再检验蛋白组、免疫组库、克隆性造血或微生物信号带来的增量。外部验证必须复制完整模型的校准、阈值和决策净获益，不能只复现单个分子方向。

机制上可采用同样的三角验证：前瞻血液信号提供时间顺序，单细胞/空间组学定位信号来源，类器官或动物扰动验证候选通路。真正进入预防试验前，还需要按标志物分层的随机设计来检验治疗交互，而不是事后比较两个亚组的显著性。

## 10｜这些结果仍需要冷静看待

首先，UK Biobank 分析是回顾性的，而且缺少基线 CT。中位采血至诊断约 5 年降低了全部病例均为隐匿肿瘤的可能，却不能完全排除这一解释；TALENT 的中位诊断间隔只有 144 天，更接近发现已经存在的早期病灶。

其次，CANTOS 参与者有既往心肌梗死且 hsCRP 不低于 2 mg/L，并不是普通肺癌筛查人群。生物标志物分析没有预设充分效能，合并了 canakinumab 治疗臂，且治疗交互 \(p=0.19\)，NNT 分层只能用于产生假设。该重分析也没有按签名亚组报告感染或其他伤害；[原始 CANTOS 正式论文](https://www.nejm.org/doi/full/10.1056/NEJMoa1707914)中，合并 canakinumab 组的致死性感染或脓毒症发生率为每 100 人年 0.31，对照组为 0.18（\(p=0.02\)），因此高签名组 NNT 不能单独建立净获益。

模型开发还有一个未决的复现风险。Methods 一处称训练集与留出集分别插补，另一处又称只在训练集拟合插补模型后应用于留出集；与此同时，肺癌结局和随访时长被列为插补预测变量。Zenodo 代码归档尚未本地审计，因此目前不能确认留出集标签是否进入插补，也不能排除由此造成的乐观偏倚。

第三，Olink 和 SomaScan 给出相对定量，不同数据集使用血浆或血清、不同平台和蛋白面板，不能直接共享一个绝对阈值。8 个数据集也不是 8 个完全独立的前瞻队列：LC3 与 EPIC 有人群重叠，EPIC-Norfolk 是 EPIC 子集；deCODE 还合并了 610 例 incident 和 232 例 prevalent 病例，与 Results 将总计 2,198 例统称为 incident 的口径存在张力。作者也没有在这些数据中完整验证最终 XGBoost 的校准和临床净获益。

第四，颗粒物暴露由居住邮编和卫星年均值近似，不能代表工作场所、个体防护或终生暴露。柴油交叉实验只有 6 人；Table S8 又使用双侧等方差非配对 t 检验，没有利用交叉设计的配对结构，也不同于 Methods 所称 Welch 检验。人胎肺类器官 qPCR 也只有 2 次独立实验。

第五，小鼠结论依赖腺病毒 Cre、EGFR-L858R、部分模型中的 Trp53 缺失和基底细胞实验所需的 polidocanol 损伤。病毒和组织损伤本身可能制造炎症；Cldn4 单标记免疫荧光会低估 KAC 的异质性，KAC 是否是不同细胞起源走向恶变的必经状态也没有证明。KAC 只占突变细胞约 7.3%–9.8%，如此少的细胞如何对应系统血浆信号仍不清楚。

此外，Fig. 2 的 snRNA-seq 在每个基因型、时间点和谱系内将 10 只小鼠混样，Fig. 2N 又在细胞核层级使用 t 检验；这些细胞核不能等同于 10 个独立的小鼠层级生物学重复，相应显著性不能替代 mouse-level 验证。

第六，人组织结果来自 165 份手术切除病变的横断面 bulk RNA，其中已经包括 MIA 的浸润区，而且 92% 的研究对象从不吸烟、69% 为女性。它不能建立同一病灶的纵向演进轨迹，也不能直接外推到更广泛人群或等同于循环血浆蛋白信号。

最后，官方 Tables S1–S9 现已逐表补审，Data supplements、Zenodo 当前 12.0 GB 归档和 Videos S1–S11 仍未纳入本地证据包。表格又暴露出队列分母、柴油统计方案和单细胞 marker 附件映射等冲突；Zenodo 的概念 DOI 与旧 record DOI 关系现已核清，但纵向小鼠蛋白组公式的歧义仍在。这些问题不推翻主结果，却会影响独立复现和精确定标。

---

## 技术附录

### 论文基本信息

- 正式书目信息：Cell. 2026 Jun 25;189(13):3903–3921.e26
- DOI：10.1016/j.cell.2026.05.005
- PubMed：PMID 42242224；PMCID PMC13573819
- 勘误查新：截至 2026-10-17，Cell 与 PubMed 正式记录未检出 Correction 或 Erratum。
- 官方页面：[ScienceDirect article and supplements](https://www.sciencedirect.com/science/article/pii/S0092867426005222)
- 第一作者：Tej Pandya 等
- 共同资深/通讯作者：William Hill、Clare E. Weeden、Charles Swanton
- Lead contact：Charles Swanton
- 研究领域：肺癌风险预测、血浆蛋白组、精准预防、空气污染、IL-1β、肺泡过渡状态
- 关键词：lung cancer prevention、plasma proteomics、CANTOS、canakinumab、particulate matter、EGFR、KAC、IL-1β、XGBoost
- 本地 PDF：`pdfs/processed/plasma-lung-tumor-promotion-cell-2026.pdf`
- 全文证据包：`tmp/2026-plasma-lung-tumor-promotion-llm-pack.md`
- 解析清单：`tmp/2026-plasma-lung-tumor-promotion-manifest.json`
- 数据与代码归档：论文正文给出的 Zenodo concept DOI [10.5281/zenodo.15800192](https://doi.org/10.5281/zenodo.15800192) 截至 2026-10-17 仍指向 [record 20666667](https://zenodo.org/records/20666667)（2026-06-12）；该 record 含 `2606_upload.tar.gz`，大小 12,001,203,918 bytes，MD5 `a6c8cf43ca8abaeee6031c847a8b1009`。本地尚未解析该归档；record 同时限定为学术、非商业用途，因此可发现归档不等于无条件开放许可。
- 官方补充表：[S1](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc1.xlsx)、[S2](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc2.xlsx)、[S3](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc3.xlsx)、[S4](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc4.xlsx)、[S5](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc5.xlsx)、[S6](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc6.xlsx)、[S7](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc7.xlsx)、[S8](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc8.xlsx)、[S9](https://ars.els-cdn.com/content/image/1-s2.0-S0092867426005222-mmc9.xlsx)

### PDF 解析质量与全文覆盖

- 抽取引擎：PyMuPDF；PDF 共 46 页，抽取 1,690 个句子 ID。
- 可读内容：主文、Fig. 1–4、STAR Methods、Key Resources、资源可用性、Fig. S1–S9 及其图注均可读取。
- 补充覆盖：官方 Tables S1–S9 已逐表审计；工作簿没有 `Pxxx.Sxxxx` 句子 ID，因此补表结论按 Table、worksheet 和字段引用，不与 PDF 的 1,690 个 ID 混计。
- 仍缺材料：Data supplements 与 Zenodo 当前 12,001,203,918-byte 归档未纳入本地证据包；Videos S1–S11 的官方附件可访问，但本轮未做逐帧审计，因此迁移轨迹仍以 PDF 图注和代表性静态结果为边界。XGBoost 最终超参数、插补合并和随机 seed 也未由表格补齐。
- 版面问题：双栏阅读顺序会把正文与图注拼接；图内标签、参考文献和 Key Resources 被错误分类；上下标、基因型和跨页句子有断裂。正文数字优先取可恢复的叙述句和完整图注，无法恢复的图内指数不静默补写。
- 章节误判：解析器报告 `results=807`、`methods=296`。人工复位后，实质 Results 为 243 个 ID；真实实验/分析 Methods 为 290 个 ID。55 个 Results 被误标为 Methods，参考文献与 Key Resources 又被大量误标为 Results。

| 内容块 | 真实 ID 范围 | 覆盖 | 处理方式 |
|---|---|---:|---|
| 标题、作者和 Introduction | `P001.S0001–P005.S0022` | 137/137 | 用于题名、问题背景、摘要交叉检查 |
| Results | `P005.S0023–P013.S0026` | 243/243 | 按原文顺序逐段翻译、解释并映射正文 |
| Discussion、限制、资源、致谢、贡献与利益声明 | `P013.S0027–P017.S0002` | 174/174 | 用于边界、冲突和资源审计 |
| Supplement 在线提示 | `P017.S0003` | 1/1 | 记录在线补充材料存在 |
| References | `P017.S0004–P020.S0139` | 532/532 | 识别为文献条目，不当作 Results |
| Key Resources | `P021.S0001–P023.S0034` | 78/78 | 提取试剂、数据集、引物和软件 |
| Methods | `P023.S0035–P031.S0031` | 290/290 | 逐段翻译、解释并保留参数 |
| Additional Resources | `P031.S0032–P031.S0033` | 2/2 | 核对注册试验编号 |
| 页脚伪影 | `P032.S0001` | 1/1 | 标记为 `ll`，不作为证据 |
| 内嵌补充图 | `P032.S0002–P046.S0007` | 232/232 | 检查 Fig. S1–S9 图注、样本和统计说明 |
| **全文** | 以上互斥范围 | **1690/1690** | 无未覆盖 ID |

### 主图索引

| 原文图表 | 样本与比较 | 核心信息 | 图像文件 | 正文位置 |
|---|---|---|---|---|
| Fig. 1 | UKBB 48,099 人；8 个外部数据集；UKCTOCS、GTEx、HLCA、TALENT | 14 蛋白+临床变量预测未来肺癌，信号富集于肺上皮和髓系/基质细胞 | `assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig1-plasma-risk-signature.png` | [03｜14 种蛋白比现有风险模型多提供了什么](#03｜14-种蛋白比现有风险模型多提供了什么) |
| Fig. 2 | 基底、神经内分泌、club、AT2 谱系；EPT 生存 n=9/7/12/13；三种谱系的 37,627 个细胞核 | 三种来源的突变细胞汇聚于 KAC 样状态，签名在突变细胞内反而下降 | `assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig2-lineage-kac-convergence.png` | [05｜不同起源的上皮细胞为什么会走向同一危险状态](#05｜不同起源的上皮细胞为什么会走向同一危险状态) |
| Fig. 3 | T/ET × PBS/PM；42,463 野生型肺细胞；小鼠纵向血浆；TALENT | PM、EGFR 克隆和 IL-1β 诱导周围细胞及血浆签名 | `assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig3-pm-signature-induction.png` | [06｜颗粒物和 IL-1β 怎样把血浆信号与癌变连起来](#06｜颗粒物和-il-1β-怎样把血浆信号与癌变连起来) |
| Fig. 4 | CANTOS 4,651 人；165 份手术切除病变（AAH 25、AIS 69、MIA 71）及 165 份邻近正常；KAC 干预 | 高签名亚组的探索性 canakinumab 获益及 KAC/IL-1β 干预证据 | `assets/precision-medicine/2026-plasma-lung-tumor-promotion/fig4-cantos-prevention-stratification.png` | [07｜它真的能筛出更适合抗 IL-1β 预防的人吗](#07｜它真的能筛出更适合抗-il-1β-预防的人吗) |

### Fig. 1 完整 panel 注释

- A：UKBB 机器学习流程。48,099 人的基线 Olink 2,923 蛋白与临床变量进入 75% 训练/25% 测试；递归特征消除和 XGBoost 得到 14 蛋白加年龄、吸烟状态、包年数和 COPD 的组合模型。来源：`P004.S0060–P004.S0062`、`P005.S0023–P005.S0026`。
- B：8 个外部蛋白组数据集对 14 种蛋白做随机效应 meta-analysis，展示相对风险和 95% CI，Wald 检验。Results 汇总为 2,198 例/53,641 名非癌对照，Table S1 八行简单相加却为 2,600/56,462；论文未说明去重算式。来源：`P004.S0063`、`P005.S0027–P006.S0003`。
- C：UKBB 留出集 12,025 人、75 例肺癌的 ROC，对比组合模型、LLPv3 和 LCRAT，图内 AUC 分别为 0.865、0.806、0.774。Results 另把固定 20% 假阳性率时的灵敏度差异 \(p=0.0012\) 称为 DeLong 检验，但 Methods 只定义 AUC 差异的 DeLong 检验，现有材料不足以复算这一点位检验。来源：`P004.S0014`、`P004.S0064`、`P006.S0004–P006.S0006`、`P029.S0003`。
- D：按诊断前 2 年窗口计算 AUC 和 95% CI；组合模型在诊断前 2–4 年相对 LLPv3 增益最大。来源：`P004.S0065`、`P006.S0007`。
- E：UKCTOCS 中 98 例未来病例和 150 名对照每年测量 WFDC2、CXCL17、CEACAM5，平均每人 5 次；LOESS 显示诊断前变化，Wilcoxon 的 \(-\log_{10}p\) 截断于 4。来源：`P005.S0027–P005.S0028`、`P006.S0009–P006.S0010`。
- F：Human Lung Cell Atlas 50,000 个细胞子集的单基因表达、聚合分数和细胞数，Wilcoxon 检验。来源：`P005.S0029`、`P006.S0014`。
- G：健康小鼠肺 scRNA-seq 中对应 12 个可检出基因的细胞类型表达。来源：`P005.S0029`、`P006.S0015–P006.S0018`。
- H：GTEx 19,788 个样本、946 名供者的组织 GSVA；肺相对其他组织最高，Wilcoxon 检验。来源：`P005.S0030–P005.S0031`、`P006.S0013`。
- I：UKBB 留出集中采血后 5 年内不同疾病的签名 GSVA，显示 COPD/IPF 等呼吸病也可升高。来源：`P005.S0032–P005.S0033`、`P006.S0019–P006.S0020`。
- J：TALENT 251 例、501 名对照中可测 10 种蛋白的 OR 和 95% CI，仅标注 \(p<0.05\) 的 Wald 检验。来源：`P005.S0034`、`P006.S0023–P006.S0025`。

### Fig. 2 完整 panel 注释

- A：以谱系限制性 Cre 在 T、ET、EPT 小鼠中启动报告、EGFR-L858R 和/或 Trp53 缺失，按时间做 microCT 和取材。来源：`P006.S0030–P008.S0004`、`P007.S0027–P007.S0028`。
- B：EPT 生存曲线，基底/神经内分泌/club/AT2 分别 n=9/7/12/13，log-rank 检验。来源：`P007.S0029–P007.S0030`、`P008.S0007`。
- C：四种谱系终点代表性组织学。D：每只小鼠最高病理等级。E：终点病灶位于肺泡或支气管内；D/E 用 two-way ANOVA+Sidak，差异不显著。来源：`P007.S0031–P007.S0035`、`P008.S0008–P008.S0013`。
- F：club 靶向 ET 小鼠在诱导后 6 周的 PCLS 三维活成像，E-cadherin 为蓝、tdTomato 为粉，显示气道内分裂和气道向肺泡迁移。来源：`P008.S0029–P008.S0031`。
- G：T 与 ET club 细胞在 6 周时向肺泡迁移的比例；n=4 小鼠、每只 2–3 个视野，重复 2 次；two-way ANOVA+Tukey。来源：`P008.S0032–P008.S0033`。
- H：分选基底、club、AT2 来源 tdTomato 阳性野生型或突变细胞做 snRNA-seq；每个基因型/时间/谱系汇集 10 只小鼠，因此不保留独立 mouse-level 重复。来源：`P008.S0034`。
- I：37,627 nuclei 的细胞簇 UMAP。J：投射既有小鼠 KAC signature。K：按野生型、早期、晚期和起源拆分，虚线圈出 KAC 富集簇。来源：`P008.S0035–P008.S0036`。
- L：起源谱系主要细胞群及 KAC 比例随时间变化。M：14 蛋白基因集在 UMAP 上的分数，检出 12/14 个基因。N：各谱系从野生型到早晚期的分数，按细胞核做 t 检验+Bonferroni；多重校正不解决前述混样后的生物学重复层级问题。来源：`P008.S0037–P008.S0038`、`P010.S0001–P010.S0006`。
- 补图 S3G–K：按基底、神经内分泌、club、AT2 顺序，EPT 小鼠首次经月度 microCT 检出直径 >0.3 mm 病灶的样本量为 9/8/12/13，终点 bulk RNA-seq 为 5/4/5/5 只各 1 瘤，终点免疫组化为 9/7/12/13。来源 `P008.S0007–P008.S0009`、`P037.S0008–P037.S0016`。
- 补图 S5F–H：ET 小鼠空间分析按同一顺序为 4/5/3/3 只，前两组在第 20、36 周取材，后两组在第 20 周取材。逐鼠计算多个肺泡病灶中每平方毫米双阳性细胞数的均值，单因素方差分析未见显著组间差异。H 为三种谱系按拟时序排列的签名评分。来源 `P008.S0023–P008.S0024`、`P010.S0001–P010.S0006`、`P039.S0019–P040.S0006`。

### Fig. 3 完整 panel 注释

- A：T/ET 小鼠接受 PBS 或 PM 3 周，每组计划 10 只；分选 tdTomato 阴性细胞做 scRNA-seq。B/C：按条件和细胞类型显示 UMAP；实际分析 39 只小鼠、42,463 个细胞、18 类细胞。来源：`P009.S0004–P009.S0006`、`P010.S0008–P010.S0010`。
- D：野生型 AT2、肺泡/间质巨噬细胞和单核细胞中 12 个可检出基因的条件差异；颜色为标准化百分比变化，大小为调整后 \(-\log_{10}p\)，只显示 Wilcoxon \(p<0.05\)。来源：`P009.S0007–P009.S0008`、`P010.S0011–P010.S0014`。
- E：按小鼠 pseudobulk 后的签名 GSVA，Wilcoxon 检验。来源：`P009.S0009`、`P010.S0014–P010.S0016`。
- F：既有小鼠 AT2+基质细胞类器官数据中 IL-1β 对 12 个基因的影响，Wilcoxon 调整后 \(p<0.05\)。来源：`P009.S0010–P009.S0014`、`P010.S0019`。
- G：EGFR-dox 或野生型小鼠接受 PBS/PM，基线及第 3、10、15 周取血做 SomaScan。来源：`P009.S0015–P009.S0016`、`P010.S0024–P010.S0025`。
- H：相对基线的 14 蛋白签名 LOESS，n=4–6/组，阴影为 95% CI，linear mixed-effects model。I：各蛋白在 3/10/15 周相对基线变化热图。来源：`P010.S0028–P010.S0030`、`P012.S0001–P012.S0004`。
- J：TALENT 中未来病例和对照按 PM2.5 中位数分层，比较可测 10 种蛋白，Wilcoxon 检验。来源：`P010.S0031–P010.S0032`、`P012.S0009–P012.S0013`。

### Fig. 4 完整 panel 注释

- A：CANTOS 亚组按基线签名高低的累计肺癌发生率，最多 60 个月，Wald \(p=0.002\)；另报连续基线签名 HR 8.82（95% CI 2.79–27.82）。B：安慰剂组具有基线和 12 个月可比测量的 1,314 人中，82% 保持同一中位数分组，Cohen's \(\kappa=0.64\)，NRI 为 −0.02；按每 1 个 pooled SD 的基线、3 月和 12 月 HR 分别为 1.609、1.554 和 1.690，时间点交互 \(p=0.604\)。HR 8.82 与 pooled-SD HR 尺度不同，不能直接比较。来源：`P011.S0004–P011.S0007`、`P012.S0019–P012.S0022`。
- C：基线签名×治疗组的肺癌风险，卡方检验；canakinumab 各剂量治疗臂被合并，未报告签名亚组内的剂量特异效应。D：按签名组计算 NNT，Wald 检验；高组为 55（95% CI 30–343），低组 1,516 仅有点估计、没有 CI。E：按签名和治疗分层的累计发生率，仅高签名组的 log-rank 检验达到显著水平。0 月在险人数为高签名 canakinumab 1,554/安慰剂 771、低签名 canakinumab 1,550/安慰剂 774。高、低组分别合计 2,325、2,324 人，较基线各少 1 人。Fig. 4A 同样列出这两个在险人数，0 月事件数各为 1，原文未说明差额原因。Fig. 4C 的各治疗臂风险分母未单列。高组 OR 0.52（0.31–0.86，\(p=0.013\)），低组 OR 0.91（0.34–2.48，\(p=0.803\)），高、低组 HR 分别为 0.53（95% CI 0.32–0.87）和 0.92（95% CI 0.34–2.48），连续签名与治疗的交互 \(p=0.19\)。来源：`P011.S0008–P011.S0010`、`P012.S0020`、`P013.S0002–P013.S0006` 及 Fig. 4A、E 图面。
- F：165 份手术切除病变及 165 份邻近正常组织的 bulk RNA GSVA；AAH 25、AIS 69、MIA 71，研究对象 92% 为从不吸烟者、69% 为女性，MIA 的非浸润区与浸润区分开分析，Dunn 检验。来源：`P011.S0011–P011.S0013`、`P013.S0008–P013.S0010`。
- G：14 蛋白与 KAC signature 的线性回归和 95% CI，较大点表示条件均值；\(R^2=0.47\)。来源：`P012.S0026–P012.S0027`、`P013.S0011`。
- H：EGFR-dox 小鼠 PM/PBS 3 周后的 CLDN4+EGFR-L858R+ 细胞，n=11–12/组，Mann–Whitney。I：8 只小鼠配对 PCLS 接受 PBS/PM，paired Wilcoxon。来源：`P012.S0028–P012.S0030`、`P013.S0016`。
- J：不同上皮状态上调基因与晚期 LUAD 的重叠，Fisher 检验。来源：`P012.S0031`、`P013.S0021`。
- K：EGFR-dox 小鼠接受 PBS、5 或 50 μg PM 3 周，在第 10 周比较增生、腺瘤和不同等级癌，two-way ANOVA+Tukey。来源：`P012.S0032–P012.S0034`、`P013.S0022`。
- L：同一只小鼠来源 PM 暴露 PCLS 的 IgG 与抗 IL-1β 配对比较，检测 Cldn4+ 细胞，paired Wilcoxon。M：PM 暴露 ET/CMV-Cre 小鼠同步接受 IgG 或抗 IL-1β，第 10 周用人 EGFR-L858R 抗体染色并计数病灶，n=10/组，Welch t test。这里是小鼠组织中的人 EGFR-L858R 转基因染色，不是人患者组织。来源：`P012.S0035–P012.S0038`、`P013.S0024–P013.S0025`。

### Results 证据覆盖审计

| 原文句子 ID | 忠实中文含义 | 正文对应位置 | 证据边界 |
|---|---|---|---|
| `P005.S0023–P005.S0035`（13） | UKBB 数据、模型输入、14 种蛋白及 Fig. 1E–J 图注开端 | 02–04 | `P005.S0027` 把外部验证正文与 Fig. 1E 图注拼接 |
| `P006.S0001–P006.S0011`（11） | 8 队列 meta、留出集模型比较、UKCTOCS 纵向蛋白 | 03 | 外部复制不等于完整 XGBoost 外部验证 |
| `P006.S0012–P006.S0027`（16） | 人/鼠组织来源、疾病特异性、TRACERx、TALENT | 03–04 | TALENT 中位诊断间隔仅 144 天 |
| `P006.S0028–P007.S0035`（39） | 谱系限制性 EGFR 模型和 Fig. 2A–E | 05 | p7 含大量图内标签；基因型跨页断裂 |
| `P008.S0001–P008.S0021`（21） | 四谱系肿瘤起始、肺泡定位、迁移及 Wnt 抑制 | 05 | 基底迁移事件太少，不能定量 |
| `P008.S0022–P008.S0039`（18） | 37,627 nuclei 的早期谱系追踪和 Fig. 2F–N | 05 | 神经内分泌谱系因细胞少未进入 snRNA |
| `P009.S0001–P009.S0016`（16） | Fig. 3 图内标签及 A–G 图注 | 06 | 计划 40 只、实际分析 39 只 |
| `P010.S0001–P010.S0007`（7） | KAC 轨迹完成，签名在突变/KAC 内下降 | 04–05 | 支持但不证明肿瘤外来源 |
| `P010.S0008–P010.S0022`（15） | PM/EGFR 对微环境、IL-1β 类器官和 Lamp3 释放 | 06 | 多处 heading 吞并正文，已按上下句恢复 |
| `P010.S0023–P011.S0003`（13） | 小鼠纵向血浆及 Fig. 3H–J 图注 | 06 | `P010.S0027` 跨整页图后续接 `P012.S0001` |
| `P011.S0004–P011.S0013`（10） | Fig. 4A–F 图注 | 07 | 图注本身不提供所有效应量 |
| `P012.S0001–P012.S0015`（15） | 小鼠持续签名、吸烟、柴油和 TALENT PM | 06 | `STAR Methods` 触发误分类；4/10 蛋白名已按跨句恢复 |
| `P012.S0016–P012.S0025`（10） | CANTOS 亚组、风险关联与时间稳定性 | 07 | 只覆盖 10/14 蛋白，事后分析 |
| `P012.S0026–P012.S0038`（13） | Fig. 4G–M 图注 | 07 | 被误标为 Methods，仍属于 Results |
| `P013.S0001–P013.S0012`（12） | canakinumab 亚组效应、NNT、早期肺腺癌演化病变和 KAC 相关 | 07 | 治疗交互 \(p=0.19\)；手术标本横断面 bulk RNA 不能证明纵向进展或等同于血浆测量 |
| `P013.S0013–P013.S0026`（14） | PM 推动 KAC、34,459 细胞 snRNA、抗 IL-1β 阻断 | 06–07 | 小鼠机制不能替代人体预防验证 |
| **合计** | 真实 Results 全部覆盖 | — | **243/243，无缺口** |

这里的 243/243 表示所有 Results 来源 ID 已分类并映射，不表示每个效应量或统计检验都已由现有材料独立复算；固定假阳性率检验、插补实现和剂量特异效应仍受上述边界限制。

### Methods 与复现信息

#### 人群队列和数据结构

- UKBB：总队列 502,401 人、37–73 岁、2006–2010 年招募；54,219 人有基线 Olink 2,923 蛋白，按预先癌症等规则排除后分析 48,099 人。375 人后续肺癌、47,724 人未发生；无 formal power calculation。来源：`P024.S0010–P024.S0014`、`P028.S0043`。
- 8 个外部数据集为 EPIC、EPIC-Norfolk 两批、ARIC、CKB、LC3、UKCTOCS 和 deCODE。Results 汇总为 2,198 例/53,641 名非癌对照，Table S1 八行直接相加为 2,600/56,462；已知重叠不足以闭合差值，论文没有给出去重或分析集构造规则。平台相对定量不允许直接跨队列比较；未做有充分效能的性别或 ancestry 分层。来源：`P024.S0015–P024.S0020`。
- TRACERx：N=482，术前和至少 2 年未复发者的术后随访样本；无 formal power。Olink NPX 用 GSVA R v3.23、默认参数、`kcdf="Gaussian"`。来源：`P024.S0021–P024.S0023`、`P030.S0016–P030.S0017`。
- CANTOS：原试验 10,061 人，既往心肌梗死且 hsCRP≥2 mg/L，39 国，2011–2017 年，中位随访 3.7 年，由 Novartis AG 赞助；生物标志物亚组使用 baseline SomaScan v3 的 4,785 蛋白，无 formal power。本文使用其中 4,651 人的 10/14 aptamer 平均 RFU，以队列中位数二分；各剂量 canakinumab 治疗臂在本次分析中合并。Cox 调整 BMI、吸烟和年龄；NNT 为绝对风险差倒数。论文未给剂量特异或签名分层的伤害结果；原始试验的安全性数字见 [Ridker et al., NEJM 2017](https://www.nejm.org/doi/10.1056/NEJMoa1707914)。来源：`P024.S0024–P025.S0003`、`P030.S0030–P031.S0004`。
- TALENT：台湾 17 个中心、2015–2019 年；入组胸片阴性。Methods 将 251 例称为 incident invasive LUAD，并与 501 名对照按年龄、性别、基线吸烟 1:2 匹配，81.3% 女性；但 Results 又称这 251 例中 62.1% 为 adenocarcinoma，病例类型存在内部不一致。设计效能为 \(\alpha=0.05\)、80% power 检出每 SD OR 约 1.25–1.30；4 个 Olink Target 96 panel 只覆盖 10/14 蛋白。QC 排除带 warning 的样本、样本中位 NPX 偏离总体中位数超过 ±5 SD，以及超过 50% 测量低于板特异 LOD 的蛋白。来源：`P006.S0023–P006.S0025`、`P025.S0004–P025.S0011`、`P030.S0011–P030.S0012`。
- UKCTOCS：纵向分析为 248 名女性、98 例未来肺癌和 150 名对照，诊断前 5 年逐年血清；Table S1 却列 100/150。Olink Oncology II 蛋白标准化为均值 0、SD 1，以默认 span 的 LOESS 拟合纵向轨迹，再做年龄调整 Cox HR/SD。来源：`P029.S0010–P029.S0015`。
- LC3：Methods 为 6 个前瞻队列、731 例/731 名匹配对照，conditional logistic OR/SD；Table S1 的对应 `IARC` 行为 729/729。deCODE 用 610 incident 与 232 prevalent cases、37,892 controls 做 SomaScan v4 logistic regression；Table S1 的 incident 列为 610，但同一行病例吸烟分类合计 842，混用了两类病例分母。来源：`P029.S0016–P029.S0022`。
- EPIC 使用 SomaScan v4 并调整吸烟量/年数、BMI、教育，baseline hazard 按年龄、性别、中心分层。EPIC-Norfolk 是 EPIC 子集；Methods 的 291/749 和 698/1,010 是两批 assay case/control 子队列，并非肺癌病例/非癌对照。Table S1 的肺癌分析口径实际为 67/1,045 和 103/1,548；两批无 bridging sample。LC3 与 EPIC、EPIC-Norfolk 与 EPIC 存在人群重叠，不应仅因检测平台不同就视为完全独立。来源：`P029.S0023–P029.S0031`。
- CKB 初始蛋白组子队列为 2,029 人、31 例，使用 4 个 Olink panel/2,941 蛋白；Methods 随后称排除 13 名基线癌症史者和 3 名无 Olink 数据者，却没有重述最终分析人数。Table S1 为 30 例/2,007 名非癌参与者，但同一行病例吸烟分类仍合计 31，算术仍不闭合。Cox 按性别和地区分层并调整年龄、末次进食、温度及平方项和教育。ARIC 使用 SomaScan 5k、log2 RFU 和多变量 Cox，协变量包括中心、性别、吸烟与包年数、BMI、腰臀比、糖尿病、身高、体力活动指标、饮酒、蛋白推断吸烟评分、PEER 因子和遗传主成分。来源：`P030.S0001–P030.S0010`。

#### 机器学习和统计验证

UKBB 按吸烟、性别、收入、教育、结局、年龄、BMI 和包年数做 75:25 多标签分层；后三项先四分位化，使用 `iterative-stratification` v0.1.7 的 `MultilabelStratifiedShuffleSplit()`。待插补变量及缺失率为吸烟状态 <1%、被动吸烟 10.0%、包年数 15.4%、BMI <1%、家庭年收入 14.6%（按 £31,000 二分）和教育 1.3%（学位/专业资质二分）。MICE v3.17.0 还把肺癌结局、随访时长、土地利用回归 PM 暴露、基线年龄和性别作为预测变量；生成 15 套完整数据，连续变量用 predictive mean matching，多分类用 random forest，二分类用 logistic regression，每套数据独立进入同一分析流程。来源：`P028.S0023–P028.S0035`。

蛋白缺失超过 25% 者排除。Probatus v3.1.2 递归特征消除使用 5-fold×5 repeats；Optuna v3.5 TPE 做 100 次 trial，每轮去除 SHAP 最低 20% 特征；XGBoost v2.0.3 以 ROC-AUC 为目标。完整分析队列的 375 例与 47,724 名非病例提示严重失衡，因此只在各交叉验证训练折内把病例和对照随机下采样至 1:1；100 个交叉验证模型的概率取均值，留出集保持原始类比例。

最终模型与 `lcmodels` v4.1.1 实现的风险模型比较，`pROC` v1.18.5 做 DeLong 检验，并按诊断前 2 年窗口分析。Results 另把固定假阳性率 20% 时的灵敏度差异 \(p=0.0012\) 称为 DeLong 检验（`P006.S0006`），但 Methods 只定义 AUC 差异的 DeLong 检验（`P029.S0003`）；当前文本和 pROC 1.18.5 方法说明不足以复算该点位检验。外部队列按设计使用 Cox HR、logistic OR 或 conditional OR，再用 `metafor` v5.0-1 随机效应 meta-analysis。

复现时需核对两点：Methods 一处称训练集与留出集分别插补（`P028.S0028`），随后又称只在训练集拟合插补模型并应用留出集（`P028.S0031`）；插补预测变量还包含后续肺癌结局和随访时间（`P028.S0030`）。12.0 GB Zenodo 归档尚未本地解析，因此不能确认留出集标签是否进入插补，也不能排除乐观偏倚。PDF 另未给最终搜索空间、最终超参数或 15 套插补结果的合并规则。来源：`P028.S0023–P029.S0009`。

#### 动物模型、暴露和组织学

- 功能实验用雌雄 6–15 周小鼠；单细胞/单核实验只用雌鼠以降低性别转录差异。C57BL/6J、免疫完整、SPF、实验前 naïve。T=`Rosa26 LSL-tdTomato/+`；ET=`Rosa26 LSL-tTA/LSL-tdTomato;TetO-EGFR-L858R`；EPT 为 ET 再加 `Trp53fl/fl`；EGFR-dox=`CCSP-rtTA;TetO-EGFR-L858R`。来源：`P023.S0035–P023.S0045`。
- 小鼠肺类器官每孔使用 2,000–10,000 个分选的 tdTomato+ 活细胞，与 MLg2908 肺成纤维细胞按 1:5 混合。培养基为 DMEM/F12、10% FBS、100 U/mL penicillin–streptomycin、1× ITS、1 mM L-glutamine 和 1 mM HEPES；与 growth-factor-reduced Matrigel 按 1:1 混合，100 μL 接种于 24-well、0.4 μm Transwell，14 天计数。MLg2908 在 37°C、5% CO₂ 培养，并做 mycoplasma 和 STR 质控。来源：`P024.S0001–P024.S0005`。
- CMV-Cre 为 \(2.5\times10^7\) particles/50 μL；谱系限制性 Cre 为 \(2.5\times10^8\)/50 μL；snRNA 为 \(1\times10^{10}\)/50 μL。基底细胞模型先给 2% polidocanol 13.5 μL。PM SRM2786 为 50 μg/50 μL、每周 3 次、连续 3 周。来源：`P025.S0025–P025.S0032`。
- microCT 每月一次，结节需最大径≥0.3 mm 且下一次扫描继续增大。组织 10% formalin 过夜、4 μm 切片；检测 EGFR-L858R、RFP、Cldn4、SPC、Krt5、synaptophysin、CC10，以及 IL-1β RNAscope+CD68。病理由兽医病理学家判读并对基因型/处理盲法。来源：`P025.S0033–P026.S0009`。
- 流式制样时，肺组织用 Liberase TM/TH 各 75 μg/mL 和 DNase I 25 μg/mL，在 37°C、180 rpm 消化 30 min，经 100 μm 滤膜后于 4°C、300g 离心 5 min；气管先以 dispase 16 U/mL 室温处理 40 min，再以 trypsin-EDTA 在 37°C 处理 20 min。分选仪为 BD Influx、Aria Fusion 或 Aria III。来源：`P026.S0013–P026.S0019`。

#### 单细胞、单核和组织扰动

- snRNA/multiome 使用 10x Epi Multiome ATAC+GEX。T 条件为 CC10 3 周 n=10、basal/Krt5 10 周 n=10、SPC 3 周 PBS n=20/PM n=10；ET 条件为 basal 10/20 周各 n=10、CC10 3/10 周各 n=10、SPC 3/10 周 PBS/PM 各 n=10；EPT-SPC 25 周肿瘤 n=2，分别分析。同一 SPC-PBS 数据同时用于 Fig. 2 和 Fig. 4。Fig. 2 每个基因型/时间点/谱系的 10 只小鼠被混样，因此不保留独立 mouse-level 重复；Bonferroni 校正处理多重比较，但不解决生物学重复层级问题。CellRanger-ARC 2.0.1，自定义 mm10 GENCODE vM23/Ensembl 98+tdTomato+EGFR-L858R；R 4.3.2、Seurat 4.4、DoubletFinder 2.0.4。QC：\(200<nFeature<7500\)，线粒体/核糖体<20%，血红蛋白/血小板<10%；SCTransform v2，Bonferroni。来源：`P026.S0020–P026.S0035`。
- scRNA 每组计划 10 只，用 TotalSeq hashtag；混样固定为 60% immune、19% tdTomato− epithelium、1% tdTomato+ epithelium、20% other。CellRanger 7.1，沿用相同 QC；一个 WT-PBS 小鼠因细胞组成异常在分析前排除。按 mouse hashtag 用 `AggregateExpression` pseudobulk 和 DESeq2。来源：`P027.S0001–P027.S0018`。
- PCLS：2% agarose，300 μm 切片，LGK974 100 nM，活成像 72 h。PM 试验用 EGFR-dox 小鼠预先 doxycycline 5 天，6 mm core/400 μm 切片，tetracycline 2.5 μg/mL，Methods 写 PM 100 μg/mL、抗 IL-1β 或 IgG 100 μg/mL；Fig. S7B 图注却写 PM 50 μg/mL，剂量不能静默统一。LAMP3 ELISA 和 CLDN4 成像。来源：`P027.S0025–P028.S0003`、`P042.S0004–P042.S0005`。
- 补充图 S9 的体内阻断为 anti-IL-1β 200 μg 或 hamster IgG，与 PM 50 μg 同期给药，每周 3 次、连续 3 周；类器官形成率汇总自 3 次独立实验，IgG n=7、anti-IL-1β n=8。来源：`P046.S0006–P046.S0007`。
- 人胎肺 AT2 类器官来自 17 和 20 周男性胎肺。qPCR 每次 4 孔（2 对照、2 个 IL-1β 100 ng/mL 48 h），2 次独立实验；5 ng RNA/反应、45 cycles、comparative Ct，two-way ANOVA+Sidak。来源：`P025.S0019–P025.S0024`、`P031.S0018–P031.S0025`。
- 小鼠 bulk RNA：约 2 mm³ EPT 肿瘤，25 million PE100、polyA；Kallisto 0.45/GRCm38、DESeq2 1.38.3。人早期肺腺癌演化病变 bulk RNA：165 份手术切除病变（AAH 25、AIS 69、MIA 71；92% 从不吸烟者、69% 女性）及 165 份邻近正常组织，MIA 的非浸润区与浸润区分开分析；Cutadapt、STAR 2.5.2a two-pass ENCODE3/hg38+GENCODE v42、RSEM 1.3.3；保留 duplicate reads <80% 的文库，并排除表达蛋白编码基因不足 75% 的样本。来源：`P013.S0008–P013.S0009`、`P028.S0004–P028.S0022`。
- 对既有小鼠肺类器官数据 GSE144468 的复分析使用 DoubletFinder 2.0.4、SCTransform v2、Seurat integration 和 `FindMarkers`；小鼠品系、年龄等实验细节仍需回查原始数据论文。来源：`P024.S0007–P024.S0009`、`P027.S0020–P027.S0024`。

#### 环境暴露与蛋白组

- 人柴油交叉实验 n=6（4 男、2 女，40–66 岁），300 μg/m³ 柴油或过滤空气暴露 2 h、间隔 1 月、24 h 后采血；70 μL 血浆，SomaScan v1.3/1,307 蛋白。Methods 声称 Welch t、FC≥1.5 且 \(p\le0.05\)；Table S8 实际公式为双侧等方差非配对 `T.TEST(DE,FA,2,2)`，既不是 Welch，也未利用 crossover 的配对结构。表内没有全局 Methods 所称的 BH 校正列。来源：`P025.S0014–P025.S0016`、`P030.S0018–P030.S0023`。
- TALENT PM2.5 用入组前一年居住邮编连接 0.01° 卫星网格，并取 11 km 半径均值；模型调整年龄、BMI、肺癌家族史和性别。来源：`P030.S0011–P030.S0015`。
- GTEx 分析覆盖 946 名供者、最多 54 个非病变组织位点；先算签名 GSVA，再用 Wilcoxon 比较肺与表达次高的非肺组织。HLCA 下采样 50,000 个细胞，采用 `ann_level_3`；将 FAM83D+ smooth muscle 重标为 fibromyocyte，以 normalized counts 和 `AddModuleScore` 计算签名。来源：`P030.S0024–P030.S0029`。
- 小鼠血浆在基线及 3/10/15 周采样，SomaScan 11K v5 同批、两板均分；4 个盲法技术重复，CV 超过第 95 百分位的 539 个蛋白去除，PCA 排除 1 只小鼠。RFU 先 log 转换，再逐鼠计算第 3/10/15 周减 baseline 的 \(\Delta RFU\)；lme4 1.1-37、emmeans 1.11.1 比较 time 0 vs 3/10/15 周并做 BH 校正。来源：`P031.S0005–P031.S0017`。
- 胎肺类器官 RNA 用 RNeasy Mini Kit（100 μL RLT Plus）提取、TURBO DNA-free Kit 做 DNase I 处理、DeNovix 测浓度；Luna Universal One-Step RT-qPCR Kit 在 QuantStudio 3 上运行。来源：`P031.S0018–P031.S0025`。
- 全局统计通常双侧、BH 校正、\(p<0.05\)；主要环境为 R 4.4.3/Python 3.13.2，单细胞 R 4.3.2，小鼠 bulk RNA R 4.2.3；正态性用 Q-Q plot 或 Shapiro–Wilk。来源：`P031.S0026–P031.S0031`。

#### Key Resources 与复现标识

- 主要组织学抗体：human EGFR-L858R（Cat#3197，RRID:AB_1903955）、RFP（600-401-379，AB_2209751）、Cldn4（36-4800，AB_2533262）、SPC（ab211326，AB_2927746）、Krt5（ab64081，AB_1139385）、synaptophysin（SAB4200544，AB_3718600）、CC10（sc-130411，AB_2183388）和 CD68（ab283654，AB_2922954）。体内阻断用 anti-mouse/rat IL-1β（BE0246，AB_2687727），对照为 Armenian hamster IgG（BE0091，AB_1107773）。来源：`P021.S0002–P021.S0017`；双栏抽取错位，标识按 PDF 第 21 页资源表逐行复核。
- 细胞分选抗体为 CD16/CD32（553142，AB_394657）、CD45-BV421（103133，AB_10899570）、CD31-BV421（102423，AB_2562186）、TER-119-BV421（116234，AB_2562917）、CD326/EpCAM-APC-Fire750（118230，AB_2629758）、CD45.2-AF647（109817，AB_492871）和 E-cadherin-AF647（147308，AB_2563955）；TotalSeq-A0301–A0310 的 Cat# 为 155801、155803、155805、155807、155809、155811、155813、155815、155817、155819。来源：`P021.S0004–P021.S0016`；同样按原表复核。
- 病毒标识为 Ad5-CMV-Cre `#VVC-U of Iowa-5`、Ad5-mSPC-Cre `#VVC-Berns-1168`、Ad5-CC10-Cre `#VVC-Berns-1166`、Ad5-CGRP-Cre `#VVC-Berns-1160`、Ad5-bk5-Cre `#VVC-Berns-1547`；关键化学品包括 polidocanol Cat#P9641、SRM2786 Cat#NIST2786、Liberase TH/TM Cat#5401135001/5401119001。来源：`P021.S0018–P021.S0025`；名称—标识按 PDF 原表复核。
- 关键 assay 为 IL-1β RNAscope Cat#316898、10x Multiome bundle CG000338、10x 3′ v3.1 dual-index CG000315、murine LAMP3 ELISA abx530670、RNeasy Mini Kit 74104、Luna One-Step RT-qPCR E3005 和 TURBO DNA-free AM1907。小鼠品系标识为 TetO-EGFR-L858R MGI:3690078、Rosa26-tTA #008600、Rosa26-LSL-tdTomato #007914、Trp53fl/fl #008462、CCSP-rtTA #006232。来源：`P022.S0001–P023.S0007`。
- qPCR 引物（5′→3′）：WFDC2 `AGAACTGCACGCAAGAGTG` / `TTGAGGTTGTCGGCGCATT`；CXCL17 `TGCTGCCACTAATGCTGATGT` / `CTCAGGAACCAATCTTTGCACT`；LAMP3 `GCGTCCCTGGCCGTAATTT` / `TGCTTGCTTAGCTGGTTGCT`；SFTPD `CCTTACAGGGACAAGTACAGCA` / `CTGTGCCTCCGTAAATGGTTT`；GAPDH `GGATTTGGTCGTATTGGG` / `GGAAGATGGTGATGGGATT`。来源：`P023.S0008–P023.S0012`。

### Methods 证据覆盖审计

| 原文句子 ID | 忠实中文含义 | 方法学解释 | 复现注意点 |
|---|---|---|---|
| `P023.S0035–P024.S0009`（21） | 小鼠模型、饲养、基因型、肺类器官及既有类器官数据 | 定义 T/ET/EPT/EGFR-dox 和 3D organoid | 多个引用号/页眉为抽取碎片 |
| `P024.S0010–P025.S0012`（31） | UKBB、8 个外部队列、TRACERx、CANTOS、TALENT | 人群来源、纳排、样本量、伦理和检测平台 | 多队列无 formal power；相对定量不可直接跨平台 |
| `P025.S0013–P026.S0012`（38） | 柴油、早期肺腺癌演化病变 RNA、人胎类器官、动物处理、microCT、组织学 | 暴露与动物实验输入—输出 | `P025.S0038` 跨页接 `P026.S0001` |
| `P026.S0013–P027.S0024`（47） | 流式、snRNA/multiome、scRNA 及既有类器官 scRNA | 细胞制备、QC、聚类和差异表达 | 多组 pooled mice，限制生物学重复；seed 未给具体值 |
| `P027.S0025–P028.S0022`（38） | PCLS、Wnt/PM/抗 IL-1β、ELISA、mouse/human bulk RNA | 活成像和转录组处理 | `P027.S0040` 跨页；Cutadapt/Fiji 版本未给 |
| `P028.S0023–P029.S0006`（28） | UKBB ML 开发与留出验证 | 分层、MICE、RFE、Optuna、XGBoost、下采样、bagging | 结局参与插补、最终超参数与 15 套插补合并方式需代码核查 |
| `P029.S0007–P030.S0017`（42） | 外部 meta、各队列模型、TALENT PM、TRACERx GSVA | 处理异质队列的 HR/OR 与随机效应 | 队列重叠、效应尺度和平台不同 |
| `P030.S0018–P031.S0004`（18） | 柴油、GTEx、HLCA、CANTOS score/Cox/NNT | 人暴露、组织定位和试验亚组统计 | CANTOS 事后中位数二分，不能替代交互验证 |
| `P031.S0005–P031.S0031`（27） | 小鼠血浆、胎肺 qPCR、全局统计 | 纵向 mixed model 与实验统计 | 原文 mixed-model 响应名称存在歧义 |
| **合计** | 真实 Methods 全部覆盖 | — | **290/290，无缺口** |

这里的 290/290 表示主 PDF 来源 ID 已分类并映射，不表示补表、代码和分析参数均足以复现。官方工作簿的新增证据单独审计如下。

### 官方 Tables S1–S9 审计

| 补充表 | 实际范围 | 新增可核验信息 | 证据边界或冲突 |
|---|---:|---|---|
| S1 `S1_Details of validation cohort` | 8 个队列行 | 各队列病例、非癌人群、诊断间隔、年龄、吸烟和性别 | 行合计 2,600/56,462，不等 Results 的 2,198/53,641；UKCTOCS、LC3/IARC、CKB 和 deCODE 另有行内或 Methods 分母冲突，不能自行择一 |
| S2 `S2_Benchmarking of models` | 5 个既有模型 | LLPv3、LCRAT、PLCOm2012、Bach、LLPv2 的 AUC 与 95% CI | 都来自同一 UKBB 留出集；不是独立外部验证 |
| S3 `S3_HLCA_expression` | 210 个比较 | 14 个签名基因×15 类其他细胞；AT2 为 64 名供者，比较组为 4–62 名供者 | 统计单位是 donor，不是下采样的 50,000 个细胞；表内不提供原始表达矩阵 |
| S4 `supptable_wtpbs_per_gene_cellty` | 144 个比较 | 12 个小鼠可检出基因×12 类对照细胞，均为 n=9 vs 9 的 mouse-level 摘要 | 只覆盖 WT-PBS 条件，不等于完整扰动数据 |
| S5 `S5_Cell_numbers` | 5 类谱系靶向 | polidocanol 后 basal airway 标记细胞均值由 5 增至 307，范围由 2–7 扩至 13–1,343 | purity 脚注写 alveolar/airway，但 0.8、0.997 和 1.0 实际符合 airway/(airway+alveolar)，表内公式方向不一致 |
| S6、S7、S9 marker 表 | 30,124/52,200/36,200 行；9/18/13 簇 | 分别给出 p、log2FC、表达比例、Bonferroni 值、cluster 和 gene | 不是 raw counts 或细胞数，且无 sample/mouse/condition 映射；PDF 把 S6 交叉引用到 Fig. 2、S9 引到 Fig. S8，但两表的簇标签与相应图恰好相反，官方附件—分析映射疑似倒置，本文不静默互换 |
| S8 `S8_Filtered_air` | 6 个可测签名蛋白×6 人两种暴露 | 给出个体 log2 强度、FC 和缓存 \(p\) 值 | 只有 MMP12 同时满足 Methods 的 FC 与 \(p\) 门槛；公式为等方差非配对检验，不是 Methods 所称 Welch，也未按 crossover 配对 |

Tables S1–S9 没有给出 TALENT 的四个 PM/病例分层 n，也没有解决 251 例的组织学口径冲突；S6/S7/S9 又缺原始 counts 和 mouse 映射，因此不能从 marker 表独立重建 PM 差异分析。

### 数据、代码和材料可用性

- 论文称小鼠 sn/scRNA、bulk RNA、蛋白组、processed TRACERx 数据和原始代码已存入 Zenodo；当前 record 限定为学术、非商业用途，且 12.0 GB 归档尚未本地解析，因此不能表述为已经完成审计的无条件开放数据。
- 官方 Tables S1–S9 的直链见“论文基本信息”；Videos S1–S11 的官方附件可访问，但本轮没有逐帧纳入证据审计，Data supplements 也仍未本地解析。
- 正文 Resource availability 两次给出 `10.5281/zenodo.15800192`（`P014.S0028–P014.S0029`、`P014.S0044–P014.S0045`），Key Resources deposited-data 行给出 `10.5281/zenodo.19372114`（`P022.S0003–P022.S0006`）。截至 2026-10-17，Zenodo API 显示前者是 concept DOI，后者是同一五-record 版本链中的旧 record，并非第二个独立仓库；concept DOI 当前解析到 `10.5281/zenodo.20666667`。复现应锁定 `20666667` 及其文件校验信息，而不是把两个论文内 DOI 当作互相冲突的数据源。
- UKBB 为 application 82693；ARIC/BioLINCC、EPIC、EPIC-Norfolk 和 CKB 按各自程序申请，TALENT 需联系 P.C. Yang。CANTOS 个体数据不能公开，须经 Novartis 独立科学审查；UKCTOCS 的同意范围不允许公开入库，申请联系 Usha Menon；TRACERx 由数据访问委员会控制。来源：`P014.S0030–P014.S0043`。
- 已有小鼠类器官 scRNA 为 GSE144468；人早期肺腺癌演化病变 bulk RNA 为 EGAD50000000637。来源：`P024.S0007–P024.S0008`、`P025.S0017–P025.S0018`。
- 论文称未产生新的独特试剂，其他复分析信息可向 Charles Swanton 索取。来源：`P014.S0025–P014.S0027`、`P014.S0046`。
- Additional Resources 登记号：CANTOS `NCT01327846`、TALENT `NCT02611570`、TRACERx `NCT01888601`、COPA `NCT02236039`。来源：`P031.S0032–P031.S0033`。

### 利益冲突与专利

- 以下仅摘录与 CANTOS 再分析及本文专利最直接相关的声明；完整 Declaration of interests 见 `P016.S0003–P016.S0039`。
- CANTOS 由 Novartis AG 赞助（`P024.S0025`）。C.S. 曾收取 Novartis honoraria，自 2026 年 3 月起担任 Novartis 非执行董事，并持有 Novartis 股权（`P016.S0007`、`P016.S0011–P016.S0012`）。这些事实构成解释试验再分析时应披露的利益关系，但本身不证明结果无效。
- T.P.、M.A.、O.B.、N.R.N.、W.H.、M.M.L.、C.E.W.、M.Z.、L.Y.L. 和 C.S. 被列为肺癌血浆蛋白组风险预测专利申请 PCT/EP2025/086701 的发明人（`P016.S0018`）。T.P.、M.A.、N.R.N. 和 C.S. 还被列为另一项与本文方法有关、仍处优先权期且未公开的英国专利申请发明人（`P016.S0020`）。

### 证据强度、原文冲突和不可外推结论

**直接支持较强的结论**

- 14 种蛋白在 UKBB 中与临床变量共同提高留出集排序性能，所有蛋白在外部 meta 中方向一致。
- 信号与肺上皮、髓系/基质细胞、吸烟和 PM 暴露相关，不随肿瘤分期或切除明显改变。
- 多种 EGFR 突变上皮谱系在小鼠肺泡生态位汇聚到 KAC；PM/IL-1β 可扩大或重编程这一状态，IL-1β 阻断可抑制部分早期表型。

**合理但尚未直接证明的推断**

- 14 蛋白血浆信号主要由 KAC 周围未突变肺细胞产生。
- 高签名可作为 canakinumab 人体肺癌预防的治疗预测标志物。
- KAC 是不同人类肺腺癌驱动和细胞起源共有、必需的预防瓶颈。

**原文内部冲突、已核清的版本边界或歧义**

- Zenodo DOI：正文的 `10.5281/zenodo.15800192` 是 concept DOI，Key Resources 的 `10.5281/zenodo.19372114` 是同一版本链的旧 record；这仍是发表 PDF 中的引用口径差异，但不是两个仓库冲突。2026-10-17 查新时，concept DOI 指向 2026-06-12 的 `10.5281/zenodo.20666667`，其唯一文件为 12,001,203,918-byte `2606_upload.tar.gz`（MD5 `a6c8cf43ca8abaeee6031c847a8b1009`）；该归档尚未进入本地证据审计，并受学术、非商业用途限制。
- 外部病例口径：Results 将 8 个数据集汇总为 2,198 例 incident/53,641 名非癌对照（`P005.S0027–P006.S0002`），Table S1 八行却合计 2,600/56,462；Methods 又说明 deCODE 合并 610 例 incident 与 232 例 prevalent 病例（`P029.S0020–P029.S0022`）。LC3/EPIC 与 EPIC-Norfolk/EPIC 存在人群重叠，但论文没有给出能闭合差值的去重算式。
- Table S1 的局部口径：UKCTOCS 为 100 例，而纵向分析为 98；`IARC` 行为 729/729，而 LC3 Methods 为 731/731；CKB 为 30/2,007，但病例吸烟栏合计 31，Methods 初始也是 31/2,029；deCODE 的 incident 列为 610，病例吸烟栏却合计 842，恰含 232 例 prevalent。上述差异均保留，不自行合并。
- 柴油统计：Results 和 Table S8 高亮 MMP12、PLAUR、TNFSF13B 三种升高，但后二者 FC 只有 1.422 和 1.316，不满足 Methods 的 FC≥1.5；Table S8 又使用双侧等方差非配对 t 检验，不是 Methods 所称 Welch，也未利用 6 人 crossover 的配对结构。
- 单细胞补表映射：PDF 把 Table S6 引向 Fig. 2、把 S9 引向 Fig. S8；S6 的 9 个 AT2–LUAD 簇却对应 Fig. S8，S9 的 13 个气道/谱系簇对应 Fig. 2。本文保留这个官方交叉引用疑点，不擅自交换附件编号。
- Table S5 的 location purity 脚注写 alveolar/airway，数值却符合 airway/(airway+alveolar)；PCLS 的 PM 剂量在 Methods 为 100 μg/mL、Fig. S7B 图注为 50 μg/mL。
- 小鼠纵向蛋白组先计算各时间点相对基线的 \(\Delta RFU\)，随后公式写为 `Baseline RFU ~ Time + (1 | Individual Mouse)`，并把响应解释为 baseline value（`P031.S0014–P031.S0015`）。公式的响应名称与前一步描述不一致，不能静默修正。
- 固定 20% 假阳性率的灵敏度差异 \(p=0.0012\) 在 Results 被称为 DeLong 检验，但 Methods 只定义 AUC 差异的 DeLong 检验；现有材料不能复算该点位检验。
- MICE 一处写训练集与留出集分别插补，另一处写训练集拟合后应用于留出集；结局和随访时间被列为插补预测变量。归档代码尚未本地审计，是否有留出集标签进入插补仍是未决风险，不能直接断言已经泄漏。
- Fig. 2 的 snRNA-seq 在每个基因型/时间点/谱系内混合 10 只小鼠，再对细胞核层级做 t 检验；Bonferroni 校正不恢复 mouse-level 生物学重复。
- CANTOS 的 canakinumab 治疗臂为合并分析；低签名组 NNT 1,516 没有置信区间，且对应 OR 0.91（0.34–2.48，\(p=0.803\)）。该点估计不能被写成稳定的小幅获益，也不能归属于某个剂量。
- TALENT Methods 把 251 例写作 incident invasive LUAD（`P025.S0007`），Results 却称同一病例集只有 62.1% 为 adenocarcinoma（`P006.S0024`）。Tables S1–S9 没有解决这是术语、纳入范围还是文本错误。
- PDF 未报告 QuPath、Fiji、AnalyzeDirect、APEX 和 Cutadapt 的版本，也未给单细胞预处理所称随机 seed 的具体数值；这些是现有方法文本之外的复现缺口，不能由本笔记补全。

**不能从本研究外推的结论**

- 不能把签名当作肺癌确诊指标，或给出跨平台通用绝对阈值。
- 不能据此建议普通筛查人群接受 canakinumab，也没有完整评估预防的获益—伤害平衡。
- 不能把 EGFR/Trp53/病毒 Cre 小鼠中的谱系结论直接推广到所有驱动类型、所有人类肺腺癌和其他器官。
- 不能把 CANTOS 亚组内显著性差异解释为已经证实的治疗交互。

### 发布前检查

- [x] 一级标题为论文正式英文原题；
- [x] 开头从肺癌预防入组困境切入；
- [x] 前五段给出论文核心答案；
- [x] 正文使用连续问题式编号；
- [x] 关键结果包含样本、数字和比较对象；
- [x] 图表紧跟对应 Results 叙事；
- [x] 明确写出“这些结果仍需要冷静看待”；
- [x] Results 243/243、Methods 290/290、全文 1690/1690 的 PDF 来源 ID 已分类覆盖；
- [x] 原文冲突、低置信解析、官方 Tables S1–S9 与仍缺材料的边界已保留；
- [x] `SUMMARY.md`、分类 README、`STYLE_REVIEW_LOG.md` 已更新；
- [x] HonKit 构建和内部链接已验证。
