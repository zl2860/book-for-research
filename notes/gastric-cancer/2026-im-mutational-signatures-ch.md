# Mutational Signatures and Clonal Hematopoiesis in Intestinal Metaplasia across Countries with Varying Stomach Cancer Incidence

<!-- wechat-style-reviewed: 2026-12-30 -->

发现胃肠化生以后，临床上最难回答的问题往往不是“它是不是癌前病变”，而是“这个人究竟有多大概率会继续进展”。

大多数胃肠化生长期稳定，文中给出的年进展风险约为 0.18%–0.25%。如果所有患者都接受同样密集的胃镜随访，成本和负担很高；如果只依赖年龄、幽门螺杆菌和胃肠化生评估系统（OLGIM）分期，又可能漏掉已经开始克隆演化的病灶。

地区差异让问题更复杂。日本、韩国等胃癌高风险地区，与新加坡、北美等中低风险地区相比，不仅发病率不同，幽门螺杆菌菌株、上皮突变过程和宿主炎症背景也可能不同。

这项研究分析了 1,582 个胃肠化生样本。作者给出的答案是：高深度测序可以找到低频上皮克隆，SBS17 描绘了不同于年龄累积的突变过程；真正进入早期胃肿瘤关联或模型的候选变量，则是 ARID1A 截短突变、mutation count 和高水平克隆性造血。把分子变量加入临床模型后，受试者工作特征曲线下面积（AUC）从 0.72 升至 0.773，但模型只有 26 例早期胃肿瘤事件，尚不能直接改变随访方案。

## 01｜只看幽门螺杆菌，为什么还不够

幽门螺杆菌（Hp）是胃癌最重要的危险因素之一，但感染状态无法解释所有个体差异。胃肠化生形成后，胃内环境已经改变，细菌丰度可能下降；一次检测阴性也不等于从未感染。

作者在高风险地区观察到更高的高丰度 Hp 检出率：韩国近期队列为 24/106，日本为 2/33，而近期新加坡队列为 3/218。日本和韩国菌株还在 CagA N 端变异上与新加坡菌株分离，高风险地区 CagA variant 与 ASPP2 的结合更强。

![Fig. 1：跨国家 IM 队列与 Hp 菌株差异](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig1-page4.png)

简明图注：Fig. 1 从六地样本分布进入 Hp 菌株系统发育，再用结构模型和四次独立 co-IP 比较 CagA–ASPP2 结合。地区差异与体外结合结果相互支持，但尚不能估计某个 CagA variant 对个体进展风险的独立贡献。

这说明问题不只是“有没有 Hp”。感染年代、菌株毒力和宿主上皮已经积累的分子改变，都可能影响后续风险。

## 02｜这项研究到底做了多大规模

研究以 1,582 个胃肠化生（IM）样本和 98 个正常胃样本为主体。靶向基因面板（panel）覆盖 277 个人基因和 6 个 Hp 基因，平均测序深度达到 1,108×。

近期招募的胃窦胃肠化生来自新加坡、韩国、香港、美国、日本和台湾；作者同时加入既往新加坡 TransGCEP1000 队列。除此之外，作者从突变 VAF 较可观的样本中选取 20 对 IM–normal 做平均 60.5× 全基因组测序（WGS）。另一个韩国跨阶段队列包含 14 人、38 份正常胃、异型增生或早期胃癌样本，用于酶促甲基化测序（EM-seq）；它不是同一批 IM 的配对甲基化组。

转录组、单细胞、胃与唾液微生物组、类器官、FISH 和 Stereo-seq 并不是彼此独立的展示。它们围绕同一条主线工作：先用高深度 DNA 测序寻找低频克隆，再用多模态数据解释这些克隆可能对应的细胞状态和黏膜生态。

## 03｜为什么常规深度会漏掉低频克隆

胃肠化生中的体细胞突变等位基因频率很低。作者比较后发现，全基因组测序只能恢复高深度 panel 检出的 17.5% 体细胞突变；模拟 100× 全外显子组测序（WES）只能恢复 15.5% 体细胞突变，以及 15.1% 可能改变蛋白的驱动突变。

这不是单纯的技术细节。如果测序深度不够，体量最小的异常克隆会直接从数据里消失，研究者可能误以为癌前组织没有 driver；低 VAF 本身却不能证明这些克隆出现得最早。

IntOGen 分析先排除 hypermutated samples，再从其余样本寻找正选择信号。官方 Supplementary Table S3 的 47 个基因都以 1,498 份 non-hypermutated IM 为分母；主文按 combination q < 0.005 报告 47 个显著突变基因和 2,100 个驱动突变，其中 25 个基因此前未在胃肠化生中报告。也就是说，这组 driver discovery 数字不能直接以全部 1,582 份 IM 为分母。

## 04｜哪些上皮 driver 真正关联早期胃肿瘤

在 Fig. 2 汇总的 1,095 个胃窦 IM 中，日本/韩国受试者的每样本体细胞突变数中位数为 28.5，华人受试者为 20（Wilcoxon P = 4.1 × 10^-11）；人群频率部分比较 909 份华人样本（新加坡 836、香港 52、美国 13、台湾 8）与 142 份日本/韩国样本。跨地区合并的 EGN 分析比较 ARID1A truncating mutation 携带者与未携带者：携带者发生同期或后续 early gastric neoplasia（EGN，高级别异型增生或早期胃癌）的优势比为 6.2（P = 1.5 × 10^-3）。

![Fig. 2：跨地区 driver landscape 与 ARID1A 风险](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig2-page6.png)

简明图注：Fig. 2 的 driver 图谱覆盖 1,095 个胃窦 IM，人群频率比较包括 909 份跨四地华人样本和 142 份日本/韩国样本；跨地区合并后，ARID1A 截短突变携带者相对未携带者更常见同期或后续 EGN（OR = 6.2，P = 1.5 × 10^-3）。这是队列内关联，不是已经外部纵向验证的预测标志。

## 05｜KRAS–MAPK 改变能否提供干预线索

另一组改变落在 KRAS–MAPK 通路。104 个同时有靶向 DNA 和 bulk RNA-seq 的 IM 中，10 个带有 KRAS/MAPK driver alterations；与其余 94 个样本相比，它们的 KRAS、ERK 和交集 signature 均升高。把对照随机下采样为 10 个、重复 1,000 次后，KRAS–ERK signature 仍有 983 次方向一致。

作者建立了 6 个 IM 和 4 个正常胃来源类器官；Fig. 3G 的 1 μmol/L、72 小时活力实验实际比较每组 4 个生物学重复，IM 类器官活力下降更多（线性混合效应模型 P < 0.0005）。但单独抑制 ERK 或 STAT3 没有复现这种选择性，因此不能把结果简化成某一条通路已经成为癌前治疗靶点。

![Fig. 3：KRAS–MAPK 改变、细胞状态与类器官实验](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig3-page8.png)

简明图注：Fig. 3 的 bulk 比较为 10 个带 KRAS/MAPK driver alterations 的 IM 对 94 个无可检出改变的 IM；类器官共建立 6 个 IM 和 4 个正常胃来源，Fig. 3G 的药物活力实验则为每组 4 个生物学重复。转录程序与 pyrvinium 敏感性方向一致，但单独抑制 ERK 或 STAT3 没有复现，不能据此把该通路定为人体干预靶点。

## 06｜SBS17 为什么不像普通的年龄累积噪音

20 个经 VAF 富集选择的 IM WGS 样本中，作者识别到 SBS1、SBS5/40、SBS17 和 SBS18；“正常胃中不典型”来自 79 例已发表外部正常胃数据，胃癌比较来自 122 例 ICGC 数据，并非直接在这 20 个 matched normal 上重做 signature。

靶向 panel 也不是重新无偏搜索全部 COSMIC signatures。Methods 只把 WGS 预选出的 SBS1、SBS5、SBS17a、SBS17b、SBS18 和 SBS40 拟合到 1,095 个胃窦 IM，再合并为四类；论文没有报告判定单样本“检出 SBS17”的最低 exposure 或 fit-quality 阈值。因此，287/1,095（26.2%）是受限 signature projection 的结果；选择性 WGS 集合中的 60% 也不能与它互作直接患病率复现。

按复制时序四分位分层后，SBS17 的突变频率从最早复制四分位（T1）到最晚复制四分位（T4）增加 14.5 倍；SBS18、SBS1 和 SBS5/40 的相应倍数仅为 5.0、2.0 和 3.0。SBS17 与吸烟状态的 Wilcoxon P = 6.2 × 10^-3，却没有随年龄显著增加。Fig. 4H 主图未直接给分母；Supplementary Table S1 可复算为从不吸烟 819 人、既往吸烟 141 人、当前吸烟 131 人，另 4 人缺失（有状态者 n = 1,091）。但论文仍未报告效应量、单一 Wilcoxon 的确切两组比较或年龄/地区调整，不能把这个 P 值直接解释为独立吸烟效应。

类器官中的 OXPHOS、氧耗和 8-oxo-dG 结果把 SBS17 与氧化损伤联系起来，但 assay 分母并不相同：表达富集比较 6 个 IM 与 4 个正常类器官，OCR 和 8-oxo-dG 各为 3 对 3 个类器官系；论文未报告它们与 20 个 WGS 样本的逐样本配对或样本级链接。这些实验仍不能证明 OXPHOS 直接制造了 SBS17。

![Fig. 4：SBS17、复制时序与氧化损伤](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig4-page10.png)

简明图注：Fig. 4 先在 20 对 IM–normal WGS 中识别突变签名，再映射到 1,095 个胃窦 IM，其中 287 个检出 SBS17；SBS17 在最晚复制四分位（T4）相对最早复制四分位（T1）增加 14.5 倍，并与 IM 类器官的 OXPHOS/氧化损伤读出同向。后者仍是关联证据，不能证明 OXPHOS 直接产生 SBS17。

甲基化数据给出了另一层背景。在独立的韩国跨阶段队列中，14 人、38 份正常胃、异型增生和早期胃癌样本的 CIN/MSI 相关病灶出现广泛低甲基化：受检 CpG 中 6,741,487 个（35.7%）低甲基化，而 326,646 个（1.7%）高甲基化。IM 中的 SBS17 mutations 与该队列后续病变的低甲基化区域重叠，原文将其 specificity 报为 75.7%；这是跨队列、跨阶段的区域重叠，既没有 IM methylome，也不能证明时间顺序。

## 07｜造血克隆能增加多少风险分层信息

作者在 1,067 名受试者中识别到 286 个已报道的克隆性造血（CH）相关基因突变，涉及 225 人，主要 driver 为 DNMT3A、TET2、ASXL1 和 PPM1D。

这里的 CH 并非统一由外周血检测。作者使用配对血液或唾液 DNA 判断造血来源，并以配对 IM 降低白细胞污染的影响；因此，本节所说“造血克隆”不等于每位受试者都接受了同一种外周血检测流程。完整调用方向和阈值见技术附录。

临床关联分析纳入 765 名 OLGIM II–IV 期受试者。官方 Supplementary Table S1 标出 43 个 Dysplasia flag，其中 26 个同时标为 EGN，另 17 个为非 EGN dysplasia；两者不是 43 + 26 个互斥事件。但这也不是单一纵向预测队列：GCEP1000 提供长期随访的 312 人和 9 例 EGN，近期本地及国际样本的 453 人和 17 例 EGN 只有基线结局。因此，联合分析的 OR 与 AUC 混合了随访中新发和入组时已经存在的结局，不能等同于纯前瞻预测。

在这套联合数据中，当 CH 变异等位基因频率超过 5% 时，high CH 在多变量分析中仍与 EGN 相关（OR = 4.19，95% CI 1.50–11.74；P = 6.4 × 10^-3）；ARID1A 截短突变的多变量 OR 为 4.54（95% CI 1.52–13.55；P = 6.7 × 10^-3）。

只使用 OLGIM、年龄和性别的模型 AUC 为 0.720（图内区间 0.633–0.808）；加入 mutation count、ARID1A truncating mutation 和 high CH 后为 0.773（0.681–0.865）。

不过在 Fig. S5 展示的 operating point 上，灵敏度从 85% 降到 65%，特异度从 54% 升到 81%；论文没有说明阈值如何选择，AUC 上升不等于各项临床性能都上升。

在随访至少 5 年的 GCEP1000 子集中，312 人只有 9 例 EGN；high CH 与 ARID1A 截短突变的多变量 OR 分别为 10.62（95% CI 2.43–46.45）和 11.51（95% CI 2.28–58.20），区间很宽，AUC 则从 0.671（0.511–0.831）提高到 0.811（0.624–0.998）。

Methods 的 `glm` 和“单变量显著后进入多变量”只明确对应二元关联分析；即使这个子集有长期随访，作者也没有建模随访时长、删失或固定预测时间窗，不能把它称为 5 年风险模型。

Supplementary Fig. S5 虽列出固定的临床与分子变量集，却没有另报 ROC/PR 模型怎样拟合和评估，也没有 train/test、交叉验证、bootstrap、校准或决策曲线。因此这些很可能是表观 AUC，不能当作泛化性能。

![Fig. 5：CH driver、临床关联与风险模型](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig5-page13.png)

简明图注：Fig. 5 在 1,067 名受试者中描绘 CH，风险模型使用 765 人；43 个 Dysplasia flag 中包含 26 个 EGN，并非 69 个互斥事件。模型比较临床基线变量与加入 mutation count、ARID1A truncating mutation、high CH 后的组合；AUC 由 0.720 升至 0.773，但事件少且没有独立外部验证。

## 08｜造血克隆先关联到哪些黏膜变化

克隆性造血（CH）常见于血液系统老化。作者想知道，造血克隆较大时，胃肠化生（IM）组织里的免疫细胞组成是否也会改变。

高 CH 组的 IM 组织中，PIGR 突变更常见（合并各突变类型，OR = 2.3，P = 0.031）。关联主要来自截短突变（OR = 2.8，P = 0.017），错义突变或框内插入缺失的关联未达统计学显著（OR = 1.7，P = 0.43）。

PIGR 是把抗体 IgA 运过上皮细胞、送到黏膜表面的受体。作者提出，若截短突变妨碍这一过程，即使组织中产生 IgA 的浆细胞增多，黏膜表面的抗菌防御仍可能减弱。

研究没有直接测量 IgA 转运。PIGR 突变状态与其表达量也未见显著关联（P = 0.43）。突变共现分析采用未调整的 Fisher 检验，未控制年龄和总突变负荷，也未校正多重比较，无法据此判定受体功能丧失或 CH 先于 PIGR 突变发生。

单细胞 RNA 测序比较了 3 份高 CH 与 10 份低 CH 的 IM 样本。高 CH 组的免疫细胞占比更高（P = 0.049），差异主要来自 IgA 阳性浆细胞和成熟 T 细胞。

作者再用组织整体 RNA 测序（bulk RNA-seq）估算各类细胞的丰度。与 94 份无 CH 或低 CH 的 IM 样本相比，20 份高 CH 样本中 IgA 阳性浆细胞和成熟 T 细胞的估算丰度均较高，P 值分别为 0.0069 和 0.0034。

两组样本数相差较大。作者每次随机抽取 20 份低 CH 样本，与 20 份高 CH 样本比较，重复 1,000 次。其中 99.4% 的比较仍显示高 CH 组的 IgA 阳性浆细胞丰度中位数更高（比例检验 P = 0.006）。原文未报告成熟 T 细胞的同类下采样结果。

IgA 阳性浆细胞的估算丰度与细菌测序读段数呈正相关（r = 0.43，P = 1.1 × 10^-5），与人源读段数未见显著相关（r = 0.056，P = 0.59）。

## 09｜“口腔来源”证据走到了哪一步

菌属分析另从上述 114 份 bulk RNA-seq 中排除 10 份 bacterial reads <0.02% 的样本（最终 n = 104），原文未报告排除后 high/low CH 的各自分母。

补表中的菌属差异仍属探索性：high CH 组相对 low CH 组的 Streptococcus、Neisseria、Fusobacterium 和 Gemella 中位丰度分别为 4.1、15.6、9.7 和 6.1 倍（P = 0.0082、0.012、0.0079、0.0011），未见多重比较校正说明。PIGR truncation 与 Streptococcus 丰度相关（单侧 Wilcoxon P = 0.034），与 Helicobacter 则不相关（P = 0.80），这项阴性对照让结论更具体，也仍不足以闭合因果链。

“这些菌可能来自口腔”也有两层样本支持。美国队列报告 32 份唾液样本，并称其有配对 IM 靶向测序数据；主文还报告独立新加坡队列有 173 份唾液样本、来自 154 人。但官方 Supplementary Table S1 只枚举 155 个 Saliva/shotgun-metagenomics 样本 ID，且 155 个 ID 均唯一，表内没有患者映射可以复现 154 人。材料没有解释 173 到 155 的差额，也没有证明两个口径本应完全相同；本文将它登记为未解释的主文—补表分母差异，并列保留而不判断哪一个数字正确。

按主文口径，新加坡唾液中丰度最高的 20 个菌属有 13 个也见于 IM RNA-seq；在这 13 个菌属中，IM RNA-seq 的 high CH 组方向都更高，其中 9 个只有未经多重校正的名义 Wilcoxon P < 0.05。这支持菌属层面的口腔来源线索，却没有追踪同一菌株从口腔进入胃黏膜。

FISH 和 Stereo-seq 使用的不是 IM，而是胃癌组织。正文没有报告 FISH 的病例分母；Stereo-seq 才是 4 例，其中 2 例检出 Streptococcus 空间簇：1 例与 CXCL8 高表达区域重叠，另 1 例与肠型上皮和 IgA plasma-cell signatures 重叠。预选 oral-microbiome reads 较高的 15 例胃癌切片中，4 例见局灶 Gram-positive cocci。这些结果只能为机制模型提供探索性支持。

![Fig. 6：CH、PIGR、IgA 与口腔菌的关联模型](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig6-page14.png)

简明图注：Fig. 6 的单细胞比较为 3 个 CH-high 对 10 个 CH-low IM，bulk 免疫细胞比较为 20 个 high CH 对 94 个 non/low CH IM，菌属分析排除 10 份低 bacterial-read 样本后为 n = 104；FISH 的病例分母未报告，Stereo-seq 来自 4 例胃癌，只有 2 例检出 Streptococcus 空间簇。这些结果支持横断面关联和机制线索，不能证明 CH 先造成黏膜屏障与微生物改变。

但需要强调：共现、免疫组成和空间重叠构成的是一条机制线索，不是完整因果链。论文尚未证明 CH 先导致 PIGR 改变，再导致口腔菌定植并最终推动胃癌。

## 10｜这项研究真正改变了哪一步

胃肠化生过去常被当作一个静态病理标签。这项研究把它重新描述为一个由多层横断面证据刻画的演化状态：上皮细胞积累 driver 和 mutational signatures，部分患者同时出现 CH，并伴随不同的黏膜免疫与微生物特征。

近期最现实的价值不是用某一个 marker 取代胃镜，而是为前瞻风险模型指定候选变量。ARID1A truncation、mutation burden 和 high CH 是否真能改变随访强度，仍要在独立、事件数充足的纵向队列中重新训练、校准和验证。

KRAS/MAPK-altered IM 和 pyrvinium 类器官结果也提供了干预线索，但距离人体癌前干预还有很长距离。选择性、毒性、体内可达性和真实预防效果都尚未建立。

![Fig. 7：Correa cascade 中的综合模型和转化机会](../../assets/gastric-cancer/2026-im-mutational-signatures-ch/fig7-page17.png)

简明图注：Fig. 7 把 Hp 菌株、上皮 driver/SBS、CH、免疫和微生物放回 Correa cascade。蓝框是作者提出的风险分层或干预机会，不是新增实验，也都尚未在患者中验证。

## 11｜对我们的研究有什么可借鉴

如果要迁移到胃癌精准预防队列，可以把病理分层、高深度上皮 mutation panel、外周血 CH、吸烟与 Hp 暴露、口腔/胃微生物组和长期 EGN 终点放在同一设计中。

风险模型必须保留 OLGIM 等临床基线，再检验 ARID1A truncation、mutation burden 和 high CH 能带来多少增量预测。SBS17 可作为过程或暴露候选，但本研究没有检验 SBS17–EGN 关联，不能预先把它当作进展预测变量。

机制研究则可以从 CH driver 分层开始。TET2、DNMT3A 和 ASXL1 不一定对应同一种黏膜炎症程序，需要用配套单细胞、空间转录组、IgA repertoire 和微生物组逐一验证。

## 12｜这些结果仍需要冷静看待

首先，跨国家样本很多，但联合模型并不是纯前瞻队列：长期随访的 GCEP1000 为 312 人、9 例 EGN，近期本地及国际样本为 453 人、17 例基线 EGN。关联分析在同一数据内做单变量筛选，ROC/PR 模型如何拟合与评估则没有另报；也没有 survival/time-to-event 建模、固定预测时间窗、重采样验证、校准或外部验证。因此，“预测未来进展”的证据没有 765 人、26 例 EGN 和表观 AUC 看起来那么强。

其次，高深度靶向 panel 以深度换广度。它适合捕捉低 VAF 克隆，却会遗漏 panel 外 driver、结构变异和非编码调控改变。

第三，SBS17、低甲基化与 OXPHOS 的关系仍以相关和跨队列区域重叠为主；用于 signature discovery 的 20 对 WGS 又是 VAF 富集选择，约 60× 深度仍可能漏掉小亚克隆。论文未报告 OXPHOS 表达、OCR/8-oxo-dG 与 WGS 的逐样本链接；SBS17–吸烟分析虽可复算组内分母，却仍未报效应量、确切比较或混杂调整。pyrvinium 依赖药理抑制，Supplementary Fig. S1 只给每条件 3 次技术重复且未说明独立生物学重复；DCA 扰动也只用了一个正常类器官系 PT001N，图注未报独立重复数，更没有 SBS17 长期累积读出。

第四，微生物分析容易受到低丰度 reads、污染和反向因果影响。靶向 panel 本来并非为非 Hp 菌检测而设计；FISH、单细胞和空间数据虽提供多模态支持，但样本量有限，而且原位/空间验证来自胃癌组织。CH–PIGR–IgA–口腔菌这条链仍需要前瞻性队列和扰动实验。

最后，官方补充包现可取得 Supplementary Figures S1–S7 和 Tables S1–S14，但仍没有本文可直接复算的 Source Data。MSKCC 对照不是可比健康对照：56 种非血液肿瘤中 76.3% 为白人，有治疗史资料者中 58.9% 接受过治疗；且其总人数在 Results/Fig. 5 中为 24,146、Methods 中为 24,126。Fig. 5A 按 1,067 名受试者，Fig. 5C 按 1,095 份样本（234 + 861）。模型又限定 OLGIM II–IV，不能外推 OLGIM I 或 all-comer；跨地区频率还混合采样地、祖源、年代和 Hp 根除，组间 909:142 失衡，不能据此解释国家发病率因果。

---

## 技术附录

以下内容保留论文基本信息、完整主图说明、Results/Methods 证据、复现参数和证据边界。读者正文已经展示 7 张主图各自的真实图页，附录不重复嵌入；完整 panel 图注、图像路径和正文位置均保留。

### 基本信息

- 原文题名：Mutational Signatures and Clonal Hematopoiesis in Intestinal Metaplasia across Countries with Varying Stomach Cancer Incidence
- 期刊：Cancer Discovery 16, 497-520
- 年份：2026
- DOI：10.1158/2159-8290.CD-25-0778
- 第一作者：Kie Kyon Huang、Takeshi Hagihara
- 通讯作者：Patrick Tan、Khay Guan Yeoh
- 研究领域：胃癌癌前病变、胃肠化生、体细胞突变、突变签名、克隆性造血、微生物组、精准预防
- 关键词：intestinal metaplasia、gastric cancer、Correa cascade、Helicobacter pylori、SBS17、ARID1A、KRAS/MAPK、PIGR、clonal hematopoiesis、Streptococcus anginosus
- 数据来源：EGA `EGAD50000001538`（EM-seq）、`EGAD50000001539`（WGS）、`EGAD50000001540`（targeted sequencing）、`EGAD50000002010`（transcriptome）；GCEP1000 为 `EGAD00001010129`（targeted panel）、`EGAD00001010131`（bulk RNA-seq）、`EGAD00001010157`（WGS）、`EGAD00001010166`（scRNA-seq），均需申请访问（`P022.S0029–P022.S0033`）。
- 代码来源：主 PDF 未报告独立代码仓库；Methods 仅给出所用工具、版本或项目链接。
- 图像截取说明：已将主文 Fig. 1–7 的真实图页渲染为图片，位于 `assets/gastric-cancer/2026-im-mutational-signatures-ch/`；相邻的正文/续图注页不再误作主图展示。
- 本地 PDF：`pdfs/processed/intestinal-metaplasia-mutational-signatures-ch-2025.pdf`
- 本地 PDF SHA-256：`e788d7ec5dd8c25a19faeeea4fcc83b0ed10c418c3fbb1a8fe256acdf5a5c4e7`
- LLM pack：`tmp/im-mutational-signatures-ch-llm-pack.md`
- Manifest：`tmp/im-mutational-signatures-ch-manifest.json`

### PDF 解析质量与覆盖审计

- 抽取方式：使用 `scripts/build_pdf_llm_pack.py`，PyMuPDF 引擎。
- 总体覆盖：24 页、1,164 个句子 ID；1,164/1,164 已按 title/introduction、Results、Discussion、Methods、数据可用性、披露/作者贡献和 References 分类，未覆盖 ID：无。
- 主 Results：按论文版面校正为 `P003.S0015–P016.S0015`，521/521 个 ID。自动标签只正确识别 165 个；另有 356 个因跨页图注和双栏顺序被误标为 `supplementary`。
- 主 Methods：按原文 Methods 标题校正为 `P018.S0004–P022.S0028`，226/226 个 ID。自动标签只正确识别 115 个；另有 111 个在第 20–22 页被误标为 `supplementary`。数据可用性另覆盖 `P022.S0029–P022.S0033` 的 5/5 个 ID。
- Discussion：`P016.S0016–P018.S0003`，61/61 个 ID；其中作者明确列出随访、panel、药理扰动、SBS17 因果、微生物检测以及小规模单细胞/空间分析六类限制。
- 版面问题：图页 `P004`、`P006`、`P008`、`P010`、`P013`、`P014`、`P017` 混入坐标轴、页码和跨栏图注；`P007.S0043–P009.S0002`、`P011.S0042–P012.S0005`、`P012.S0052–P015.S0002`、`P017.S0030–P018.S0003` 跨图页或跨页续接。本文只把可与正文/图注相互核对的图内数字作为证据。
- 补充材料：本地 PDF 不含 supplements；本次另从[官方 PMC 补充包](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13056296/supplementaryFiles)取得 Supplementary Figures S1–S7（DOCX，SHA-256 `ce6d65fa27014bba9d2bab6d2f6ed87ae0827913b8b2adf8605da2baebc02721`）和 Tables S1–S14（XLSX，SHA-256 `76893d7a6c097131cc534954f77fa13719988fa51356fb594fb1386a8aef429a`）并做定向复核。补充材料不分配主 PDF 句子 ID；Source Data 仍未包含在该包中。
- 低置信点：图表 OCR 中有拆词与希腊字母噪音；Methods 的 `P019.S0010–P019.S0012` 写作 “Student t test (two-way)”，原意可能是 two-tailed，但不能静默修正；MSKCC 对照总人数在 Results 为 24,146、Methods 为 24,126，见下文冲突记录。`fig5-page14.png` 与 `fig6-page14.png` 内容哈希完全相同，是保留未改的历史别名；前者不再嵌入。

### 读者正文来源定位

- 年进展风险：`P012.S0041–P012.S0043`。
- 47 个 driver genes 与 1,498 份 non-hypermutated IM 分母：`P005.S0019–P005.S0021`、`P019.S0015–P019.S0018`。
- 靶向 panel 的受限 SBS projection：`P020.S0008–P020.S0015`。
- SBS17 与吸烟状态及可复算分母：`P011.S0015–P011.S0016`、`P011.S0051`。
- 血液/唾液 CH calling 方向和阈值：`P020.S0046–P021.S0002`。
- 765 人临床分析的队列构成与结局时间轴：`P021.S0010–P021.S0014`。
- 美国与新加坡唾液样本口径：`P003.S0024`、`P015.S0035–P015.S0036`。
- 唾液—IM 菌属重叠：`P015.S0037–P015.S0039`。

### 补充材料定向复核

- Supplementary Table S3 的 47 个显著基因均以 1,498 份 non-hypermutated IM 为 `SAMPLES`/百分比分母，与 Methods 先排除 hypermutated samples 一致。S3 的 `MUTATIONS` 列合计 2,668，但该列未定义是否仅含主文所称的 protein-altering driver mutations，也没有给出 2,668 到 2,100 的映射；因此保留主文 2,100，不把 S3 合计替换为 driver 数或宣称两者矛盾。
- Supplementary Table S10（`Sheet 10`, B8:O11、B51:O54）给出正文第 07 节采用的多变量效应量：765 人分析中 high CH 的 EGN OR 4.19（95% CI 1.50–11.74），ARID1A truncation OR 4.54（1.52–13.55）；312 人 GCEP1000 子集中两者分别为 10.62（2.43–46.45）和 11.51（2.28–58.20）。后者仅 9 个 EGN，宽区间提示估计不稳定。联合 EGN 模型的 Hong Kong 和 Taiwan 项还出现 OR `0 (0–Inf)`；这提示稀疏数据/分离问题，Methods 未报告惩罚 logistic regression。
- Supplementary Table S12（`Sheet 12`, C45:F60）列出 high/low CH 的菌属中位丰度倍数与 P 值：Neisseria 15.6/0.012、Streptococcus 4.1/0.0082、Porphyromonas 8.4/0.026、Actinomyces 3.2/0.028、Fusobacterium 9.7/0.0079、Capnocytophaga 11.9/0.042、Leptotrichia 7.0/0.040、Gemella 6.1/0.0011、Haemophilus 13.7/0.031；表内未说明多重比较校正，均按探索性结果解读。
- Supplementary Table S11 支持 PIGR truncation 与 Streptococcus abundance 的单侧 Wilcoxon P = 0.034，同时给出 Helicobacter 阴性结果 P = 0.80。Supplementary Fig. S5 给出全体 765 人 clinical 与 clinical+genomic 模型的 AUC 0.720（0.633–0.808）和 0.773（0.681–0.865），GCEP1000 312 人则为 0.671（0.511–0.831）和 0.811（0.624–0.998）；相应 average precision 为 0.094 对 0.178、0.062 对 0.315。图示 operating point 中，全体队列的灵敏度/特异度由 85%/54% 变为 65%/81%，GCEP1000 则由 67%/75% 变为 78%/83%；它没有报告阈值选择、两模型 AUC 差异检验、重采样校正、校准或外部验证。
- Supplementary Table S1 可枚举 155 个 `Saliva` 样本 ID；它们均来自 Singapore，均标为 shotgun metagenomics 和 Table S12 纳入，且 ID 唯一。补表没有患者映射，也没有解释它与主文 173 份样本/154 人的分母差异，因此不能据此把主文分母改成 155。该表另有 765 行标记 `Figure 5E = Yes`；交叉结局列得到 722 个 Dysplasia/EGN 均否、17 个 Dysplasia 是而 EGN 否、26 个两者均是，说明 26 个 EGN 嵌套在 43 个 Dysplasia flag 中。标记 `Figure 4E,H = Yes` 的 1,095 人中，吸烟状态为 No 819、Previous 141、Yes 131、缺失 4；有状态者共 1,091 人。
- Supplementary Fig. S1 的相关药物 panel 每条件只有 3 次技术重复并标为 representative results，未说明独立生物学重复。Supplementary Fig. S2 的 DCA 实验只使用一个正常类器官系 PT001N：5 mmol/L、24 小时的 basal/maximal respiration P = 0.0166/0.0386（单侧 Welch）；同一细胞系处理 2 周后 ROS/γH2AX 增加，但图注未给重复数，也没有 SBS17 accumulation 终点。

---

### 本论文主图与完整 panel 注释

| 原文图表 | 完整 panel 注释 | 样本、比较与统计 | 图像文件 | 正文位置 |
|---|---|---|---|---|
| Fig. 1 | A：六个国家/地区的样本、胃癌年龄标化率及测序/组织学 Hp 阳性率；B：Hp-positive 样本系统发育；C：日本/韩国 clade 与新加坡 clade 的 CagA E106D、R109K、N228H；D：变异在 cagA 上的位置；E：CagA–ASPP2 结构模型；F：两类 CagA 与野生型/不结合 ASPP2 的 reciprocal co-IP。 | 全图队列 1,680 份组织（1,582 IM、98 normal）；高丰度 Hp 比较为韩国 24/106、日本 2/33、新加坡近期 3/218；co-IP 四次独立重复。来源 `P003.S0030–P005.S0018`、图注 `P004.S0018–P004.S0034`。 | `fig1-page4.png` | [01](#01｜只看幽门螺杆菌，为什么还不够) |
| Fig. 2 | A：1,095 个胃窦 IM 的 36-gene oncoprint 与 EGN forest plot；B：SOX9、ARID1A 等在不同人群的 lollipop/frequency；C：国际队列和 TransGCEP1000 中 ARID1A truncation 与 EGN。 | Chinese-ancestry `n = 909`（新加坡 836、香港 52、美国 13、台湾 8）对 Japanese/Korean `n = 142`；ARID1A 合并 OR 6.2、P = 1.5 × 10^-3。来源 `P005.S0019–P006.S0030`。 | `fig2-page6.png` | [04](#04｜哪些上皮-driver-真正关联早期胃肿瘤) |
| Fig. 3 | A：KRAS、BRAF、MAP2K1 gain-of-function 与 MAP2K4、MAP3K1、NF1 loss-of-function；B：KRAS/MAPK-mutant bulk RNA GSEA；C：scRNA epithelial type、cell cycle 与 KRAS–ERK score；D：CDX2；E：胃/肠谱系表达；F：severe 对 mild IM organoid；G：pyrvinium 活力。 | Bulk 为 10 个 mutant 对 94 个无可检出改变；down-sampling 1,000 次；organoid 为 6 IM 对 4 normal，Fig. 3G 为 1 μmol/L、72 h、每组 4 个 biological replicates，linear mixed-effects P < 0.0005。来源 `P007.S0001–P009.S0007`、图注 `P008.S0002–P008.S0008` 与 `P009.S0037–P009.S0046`。 | `fig3-page8.png` | [05](#05｜kras–mapk-改变能否提供干预线索) |
| Fig. 4 | A：20 对 IM–normal WGS 的四类 SBS；B：79 个正常胃、20 个 IM、122 个胃癌；C：各 signature VAF；D：复制时序；E：6 IM 对 4 normal organoid 的 OXPHOS；F：OCR；G：8-oxo-dG；H：年龄和吸烟。 | SBS17 在最晚复制四分位（T4）相对最早复制四分位（T1）增加 14.5×；OCR 与 8-oxo-dG 各用 3 IM 对 3 normal organoid lines，basal/maximal OCR P = 0.035/0.015，8-oxo-dG 每个 organoid 六次 technical replicates；论文未报告这些类器官与 20 个 WGS 样本的逐样本链接。吸烟状态可由 S1 复算为 819/141/131（No/Previous/Yes；另缺失 4），但单一 Wilcoxon 的确切 contrast 未报。Targeted 映射为 287/1,095。来源 `P009.S0008–P011.S0019`、图注 `P010.S0047–P010.S0057` 与 `P011.S0043–P011.S0052`。 | `fig4-page10.png` | [06](#06｜sbs17-为什么不像普通的年龄累积噪音) |
| Fig. 5 | A：1,067 名受试者的 CH oncoprint；B：DNMT3A、TET2、ASXL1、PPM1D 与 MSKCC 对照；C：CH 与年龄/IM mutation count；D：CH gene 与吸烟；E：dysplasia/EGN logistic regression。 | 风险模型 `n = 765`；S1 的 43 个 Dysplasia flag 包含全部 26 个 EGN，不能相加为 69 个事件。GCEP1000 `n = 312`（20 个 Dysplasia flag、9 个 EGN）。Fig. 5C 用 234 个 CHIP-positive 与 861 个 CHIP-negative IM samples，与 1,067 名受试者口径不同。来源 `P012.S0013–P015.S0002`、图注 `P013.S0031–P013.S0037`。 | `fig5-page13.png` | [07](#07｜造血克隆能增加多少风险分层信息) |
| Fig. 6 | A：high CH 关联的 IM drivers；B：PIGR mutation type；C：PIGR 与 CH genes；D：作者提出的屏障—微生物—炎症模型；E：scRNA immune composition；F：bulk deconvolution 与 bacterial/human reads；G：菌属差异；H：Streptococcus/S. anginosus FISH；I：Streptococcus 与 CXCL8 空间重叠。 | scRNA 为 3 high 对 10 low CH；bulk 为 20 对 94，仅 IgA+ plasma-cell abundance 另做 1,000 次平衡下采样；114 份 bulk 中排除 10 份 bacterial reads <0.02% 的样本后，微生物分析 `n = 104`，主文未报排除后的 high/low 分组数；FISH 分母未报告，Stereo-seq 4 例中 2 例检出空间簇。来源 `P015.S0003–P016.S0015`；A–E 正式图注见 `P014.S0023–P014.S0034`，F–I 续图注见 `P015.S0040–P015.S0048`。 | `fig6-page14.png` | [09](#09｜口腔来源证据走到了哪一步) |
| Fig. 7 | 在 Correa cascade 上整合 Hp 菌株、上皮 driver/SBS、CH、免疫和微生物，并标出风险分层、pyrvinium 与抗菌等转化设想。 | 概念总结图，不是新增实验；蓝框中的干预均未在患者中验证。来源 `P017.S0001–P017.S0033`。 | `fig7-page17.png` | [10](#10｜这项研究真正改变了哪一步) |

### 生物学故事前情

胃肠化生是 Correa cascade 中连接慢性萎缩性胃炎和异型增生/胃癌的关键癌前阶段。传统上，领域把风险主要放在幽门螺杆菌感染、OLGIM 分期、家族史、吸烟饮酒等临床流行病学因素上；但这些指标很难解释为什么大多数 IM 不进展，而少数病灶会跨过异型增生和早期癌的门槛。

这篇文章把 IM 当作一个正在演化的生态系统，而不是单纯的组织学状态。作者同时看三类事件：上皮细胞内的 driver mutations 和 mutational signatures，非上皮血液系统的 clonal hematopoiesis，以及黏膜免疫-微生物互作。它的核心问题是：不同胃癌风险国家中的 IM 是否已经带有可解释地区发病率差异和未来进展风险的分子轨迹？

读这篇文章要抓住两条主线。第一条是上皮内事件：ARID1A、SOX9、KRAS/MAPK、SBS17 等改变如何标记 IM 的克隆演化和增殖状态。第二条是非上皮事件：CH 是否通过改变免疫炎症状态、PIGR/IgA 屏障和口腔来源细菌定植，推动 IM 向后期 Correa cascade 进展。

### 重要缩写表

| 缩写 | 中文含义 | 本文语境中的具体指代 | 阅读时注意 |
|---|---|---|---|
| IM | intestinal metaplasia，胃肠化生 | 胃癌前病变，主要分析对象 | 不是所有 IM 都会进展为胃癌 |
| Hp | Helicobacter pylori，幽门螺杆菌 | 通过靶向 panel 中 6 个 Hp 基因 coverage 推断感染/菌株变异 | IM 形成后 Hp 可下降，因此阴性不等于从未感染 |
| EGN | early gastric neoplasia | 高级别异型增生或早期胃癌 | 本文风险预测的关键终点之一 |
| OLGIM | Operative Link on Gastric Intestinal Metaplasia Assessment | 基于 IM 范围和严重度的临床分期 | 仍是临床风险分层基础，分子指标是在其上加信息 |
| VAF | variant allele frequency | 突变等位基因频率，反映克隆比例和测序检测阈值 | IM 突变 VAF 很低，所以需要高深度测序 |
| WGS | whole-genome sequencing | 20 对 IM-normal 用于突变签名和全基因组分布 | 深度约 60x，不足以完整捕捉低 VAF driver |
| SBS | single-base substitution signature | 单碱基替换突变签名 | SBS17 是本文重点关注的 IM-associated signature；见于 IM/胃癌，外部正常胃中不典型 |
| CH | clonal hematopoiesis | 血液/唾液正常样本中的造血克隆扩增突变 | 本文作为非上皮风险因子，而非血液肿瘤诊断 |
| CHIP | clonal hematopoiesis of indeterminate potential | 文中按 VAF > 2% 定义的 CH 事件 | 高 CH 另按 VAF > 5% 分层 |
| PIGR | polymeric immunoglobulin receptor | 黏膜上皮转运 IgA 的受体，truncating mutation 与高 CH 共现 | 作者据此提出屏障受损假说；本文只观察到共现和菌群关联，未证实功能丧失 |
| Sa | Streptococcus anginosus | 文章关注的口腔来源细菌之一 | FISH 和 Stereo-seq 在胃癌组织中做探索性验证 |
| OXPHOS | oxidative phosphorylation | IM organoid 中增强的线粒体氧化磷酸化 | 与 SBS17/氧化损伤关联主要是相关性证据 |

### 论文详细解读

#### 研究问题与科学背景

胃癌发病率在国家和地区之间差异很大，日本和韩国等高风险地区明显高于新加坡、北美等中低风险地区。Hp 是最强风险因素之一，但仅用 Hp 感染不能完全解释地区差异和 IM 个体间进展差异。IM 患者总体有更高胃癌风险，但绝对年进展风险较低，临床上不可能对所有 IM 患者进行同等强度随访。

作者提出的科学瓶颈是：IM 阶段是否已经积累了足够的遗传、表观遗传、突变过程和免疫-微生物变化，可以解释胃癌风险异质性，并用于识别真正高危的 IM 患者。

#### 研究设计与数据结构

本文用 277 个 human genes 和 6 个 Hp genes 的高深度靶向 DNA sequencing 分析 1,582 个 IM 样本，平均深度 1,108x。新近招募队列包括新加坡 218、韩国 106、香港 62、美国 36、日本 33、台湾 8 个 antral IM，并有配对 germline；同时加入既往 TransGCEP1000 新加坡 IM 样本 1,119 个和正常胃样本 98 个。

作者还加入多个数据模态：从突变 VAF 较可观的样本中选 20 个 IM-normal 配对做 WGS，平均覆盖 60.5x；独立的韩国跨阶段队列用 14 人的 normal、dysplasia、early gastric cancer 共 38 个样本做 EM-seq；部分样本另有 bulk RNA-seq、scRNA-seq、IM microbiome、saliva microbiome、organoid 和 Stereo-seq 数据。整体设计以靶向深测序为主轴，再用不同样本集的 WGS、转录组、表观组、类器官和微生物空间证据补强机制解释。

#### 方法速览与分析框架

靶向测序用于捕捉低 VAF IM 突变。作者用统一 pipeline 调用 somatic mutations，并说明 WGS 或模拟 100x WES 只能恢复一小部分低频突变，因此高深度 panel 是本文发现 IM driver 的技术前提。

driver gene 发现用 IntOGen pipeline，先排除 hypermutated samples，再在 1,498 份 IM 中整合 7 个互补算法并做组合 q 值。突变签名分析先在 20 个经 VAF 富集选择的 WGS IM 样本上用 SigProfilerAssignment 推断 SBS1、SBS5/40、SBS17、SBS18；靶向数据不是重新搜索全部 signatures，而是把 WGS 得到的 SBS1、SBS5、SBS17a、SBS17b、SBS18、SBS40 六项受限拟合到 1,095 个 antrum IM。CH 调用采用“反向 tumor-normal”思路：把 blood/saliva 当作待检测对象，IM 当作对照，筛选血液/唾液 VAF 更高的造血克隆突变。

临床风险部分用 logistic regression，把年龄、性别、OLGIM、mutation count、ARID1A truncation、CH/高 CH 等变量与 dysplasia 或 EGN 关联。机制部分则通过 bulk/scRNA-seq deconvolution、PathSeq/lefser 微生物分析、FISH、IHC 和 Stereo-seq 连接 CH、PIGR、IgA+ plasma cells 和口腔菌。

#### 原文结果完整梳理

##### Data Collection

来源范围：`P003.S0015–P003.S0029`。

作者首先建立跨国家 IM 图谱：1,582 个 IM 加 98 个正常胃样本，主数据为高深度 targeted DNA-seq。最近收集的 antrum IM 来自 6 个国家/地区，并结合新加坡早期队列。这个设计使文章能同时比较地理风险、Hp、driver genes、SBS signatures 和 CH。

关键技术点是测序深度。IM 里许多 somatic mutations 的 VAF 很低，若使用常规 WES/WGS 深度会大量漏检。作者后续结果表明，WGS 只能恢复靶向 panel 检出的 17.5% somatic mutations；模拟 100x WES 只能恢复 15.5% somatic mutations 和 15.1% driver protein-altering mutations。

##### Geographic Patterns of Hp Strains and Infection

来源范围：`P003.S0030–P005.S0018`（含 Fig. 1 全 panel 图注与图页文本）。

中文图注（基于原文图注）：Fig. 1 展示 6 个国家/地区 IM 样本分布、测序和组织学 Hp 阳性率、Hp-positive 样本的系统发育结构、CagA 变异位点、CagA-ASPP2 结构模型和免疫共沉淀验证。核心信息是高风险日本/韩国 Hp strain 与新加坡 strain 在 CagA N 端变异上分离，并且高风险地区 CagA variant 与 ASPP2 结合更强。

Hp 阳性率在高风险地区更高。韩国近期 IM 中高丰度 Hp 为 24/106，日本为 2/33，而近期新加坡仅 3/218；香港、美国、台湾近期样本未检测到高丰度 Hp。既往新加坡 2000-2010 队列 Hp 水平更高，提示根除策略和采样年代会影响观察到的 Hp burden。

Hp 变异也有地区差异。作者在 Hp-positive 样本中看到日本/韩国与新加坡菌株的系统发育分离，并把差异定位到 cagA 的 E106D、R109K、N228H。高风险地区 CagA variant 与 ASPP2 结合更强，而东南亚常见 variant 结合减弱。作者据此提出：不仅 Hp 是否存在重要，Hp virulence gene 的遗传多样性也可能影响 Correa cascade 起点和地区胃癌风险。

##### Driver Gene Landscape of Trans-geographic IM Samples

来源范围：`P005.S0019–P006.S0030`（含 Fig. 2 全 panel 图注与图页文本）。

中文图注（基于原文图注）：Fig. 2 展示 36 个代表性 driver genes 的 oncoprint、不同人群/地区的关键 driver mutation rate，以及 ARID1A truncating mutations 与 EGN 的关联。图中重点是跨四地华人样本中 SOX9 truncation 频率高，而日本/韩国高风险人群中 ARID1A、ARID2、ERBB3 等更常见。

IntOGen 在排除 hypermutated samples 后的 1,498 份 IM 中识别 47 个显著突变基因，共 2,100 个 driver mutations，其中 25 个此前未在 IM 中报告。Supplementary Table S3 的 `MUTATIONS` 列合计 2,668，但列定义没有说明它是否等同于主文的 protein-altering driver mutations，不能直接替换 2,100。独立 48 个 IM 仅再次检出其中 35/47（74.5%），不是重跑显著性、频率或结局验证；另有 37/47（78.7%）至少出现在正常胃、TCGA pan-GI cancer 或 IntOGen 胃癌 driver 资源之一。

antrum IM 的平均 somatic mutation count 为 23，平均 VAF 2.9%，中位 VAF 1.7%。日本/韩国样本突变率高于跨四地的华人样本。SOX9 mutation 尤其在 Chinese-ancestry populations 中更常见，909 个样本中 114 个有 SOX9 mutations，其中 94 个是 truncating mutations；而高风险日本/韩国人群中 ARID1A、ARID2、ERBB3、KMT2D、KDM6A、CREBBP、PREX2 更常见。

最有转化价值的是 ARID1A。跨地区合并分析显示，ARID1A truncating mutations 与 concurrent 或 eventual EGN 关联，OR 6.2，P = 1.5e-3。作者将其解释为 SWI/SNF 失活可能促进 enhancer accessibility、lineage fidelity 和 epithelial plasticity 改变，从而提高 IM 向 neoplasia 转化的可能。

##### KRAS-MAPK mutations in IM

来源范围：`P007.S0001–P009.S0007`（Fig. 3 跨第 8–9 页；图注分别为 `P008.S0002–P008.S0008` 与 `P009.S0037–P009.S0046`）。

中文图注（基于原文图注）：Fig. 3 展示 KRAS、BRAF、MAP2K1 的 gain-of-function 以及 MAP2K4、MAP3K1、NF1 的 loss-of-function 改变；bulk RNA-seq 显示 KRAS-ERK signatures 富集，支持通路活性升高；scRNA-seq 显示 cycling intestinal stem/TA cells KRAS-ERK 分数更高；IM organoid 通过 CDX2 和转录组确认，并对 pyrvinium 更敏感。

KRAS/MAPK 通路改变存在于一部分 IM 中。作者观察到 KRASG12D、BRAFD594G、MAP2K1F53L 等激活性突变，以及 MAP2K4、MAP3K1、NF1 等负调控因子的失活。104 个同时有 DNA 和 bulk RNA-seq 的 IM 样本中，10 个带 KRAS/MAPK driver alterations，这些样本显著上调 KRAS、ERK 和 KRAS-ERK intersected signatures；下采样 1,000 次后结果仍稳定。

单细胞分析把通路激活定位到增殖相关细胞状态。KRAS-ERK signature 在 gastric stem cells 中较高，也在 cycling intestinal stem cells 和 transit-amplifying cells 中显著升高。作者提出 KRAS-ERK 可能促进静息 IM stem cells 进入细胞周期，推动肠型谱系扩增。

类器官实验提供药物干预线索。作者建立 6 个 IM 和 4 个正常胃 organoids，IM organoids 表达 CDX2、REG4、FABP1、CDX1 等肠型标志。severe IM organoids 的 KRAS-ERK signaling 更高；在 Fig. 3G 的 1 μmol/L、72 小时实验中，每组 4 个 biological replicates，IM organoid viability 比正常胃 organoid 降得更多（linear mixed-effects P < 0.0005），100 nmol/L pyrvinium 也降低 IM 的 colony-forming ability。单独 ERK 或 STAT3 inhibition 没有复现同等选择性，说明 pyrvinium 作用可能不只是单一路径抑制。

##### SBS17 Is an IM-associated Mutational Signature

来源范围：`P009.S0008–P011.S0019`（Fig. 4 跨第 10–11 页；图注分别为 `P010.S0047–P010.S0057` 与 `P011.S0043–P011.S0052`）。

中文图注（基于原文图注）：Fig. 4 展示 20 个 IM WGS 样本的 SBS1、SBS5/40、SBS17、SBS18 组成；与正常胃和胃癌比较；SBS17 的 VAF 偏低；SBS17 在 late-replicating regions 高度富集；IM organoids 中 OXPHOS、OCR 和 8-oxo-dG 增强；SBS17 与吸烟相关而不随年龄显著增加。

20 个经突变 VAF 富集选择的 IM WGS 样本中识别 4 类主导 signature：SBS1、SBS5/40、SBS17、SBS18。正常胃的比较来自已发表的 79 例外部数据，胃癌比较来自 122 例 ICGC 数据，并非直接在这 20 个 matched normal 上重做 signature；SBS17 在 IM 和胃癌中出现、在外部正常胃中不典型。SBS17 mutations 的 VAF 低于其他 SBS mutations，支持其更多代表晚期或 subclonal events；选择性入组与约 60× 深度也限制人群代表性和小克隆检出率。

SBS17 的基因组分布有鲜明特征。按 replication timing 四分位分层后，SBS17 的突变频率从 T1 到 T4 增加 14.5 倍，SBS18、SBS1 和 SBS5/40 的相应倍数只有 5.0、2.0 和 3.0。作者将其与 OXPHOS、氧化损伤、8-oxo-dG 和 nucleotide pool damage 联系起来。OXPHOS pathway 比较为 6 个 IM 对 4 个正常类器官，basal/maximal OCR 与 8-oxo-dG 各为 3 对 3 个类器官系；论文未报告这些类器官与 20 个 WGS 样本的逐样本配对或样本级链接。DCA 增强 OXPHOS 后可提高 ROS 和 DNA damage，但作者明确承认这还不能证明 OXPHOS 直接造成 SBS17。

在只拟合 WGS 预选六项 signature 的受限 projection 中，1,095 个 antrum IM 里 SBS5/40 和 SBS1 几乎普遍存在，SBS18 和 SBS17 分别在约 28.9% 和 26.2% 样本中可检测；Methods 未报告单样本 exposure 或 fit-quality 判定阈值。WGS 选择集中 SBS17 为 60%，两者不能直接当患病率复现。高风险国家 IM 的所有 signature mutation rate 均更高，其中 SBS17 enrichment 更明显。SBS1、SBS5/40、SBS18 与年龄相关，SBS17 不随年龄显著相关，但与吸烟显著相关。它可视为突变过程或暴露候选；本文没有做 SBS17–EGN 关联，不能称为进展风险 biomarker。

##### Hypomethylation in Developing Gastric Cancer

来源范围：`P011.S0020–P012.S0005`。

作者对韩国 14 名患者的 38 份 matched normal、dysplasia 和 early gastric cancer 做 EM-seq。PCA/层次聚类得到两组：一组以 CIN/MSI 病灶为主（14 份中的 10 份），另一组以缺少 CIN/MSI/EBV 特征的 normal 或病灶为主（24 份中的 22 份；Fisher P = 1.1 × 10^-4）。

CIN+/MSI+ 组相对另一组有 6,741,487 个低甲基化 CpG（35.7%）和 326,646 个高甲基化 CpG（1.7%）；按 1 kb 区域分析则为 750,775 个低甲基化区域（38.4%）和 11,273 个高甲基化区域（0.57%），阈值均为 q < 0.001、甲基化差异 >10%。原文把 SBS17 在这些低甲基化区域中的 specificity 报为 75.7%，并称它在晚复制、低甲基化区域进一步增加；本地 PDF 没有给出该 specificity 的独立公式。它支持区域重叠，不证明低甲基化、晚复制或 OXPHOS 中任何一项单独造成 SBS17。

##### Germline variants associated with dysplasia and EGN

来源范围：`P012.S0006–P012.S0012`。

在 47 个 somatic driver genes 中，44 个也观察到 protein-altering germline variants；其中 8 个 ClinVar pathogenic/likely pathogenic variants 涉及 11 人。BCORL1 同时出现 germline 与 somatic variants 时，与 EGN（OR = 3.72，P = 0.033）和 dysplasia（OR = 3.97，P = 0.0048）相关；BCOR 和 DDX3X 的双重改变也分别与 dysplasia 相关（OR = 2.71、4.00；P = 0.039、0.029）。这些事件稀少且来自探索性列联分析，不能当作已验证的遗传风险标志。

##### Clonal Hematopoiesis in IM Samples

来源范围：`P012.S0013–P015.S0002`（Fig. 5 图页插在正文续句之间）。

中文图注（基于原文图注）：Fig. 5 展示 1,067 名 IM subject 中 CH mutations 的分布，DNMT3A、TET2、ASXL1、PPM1D 等 CH genes 的突变位置与 MSKCC pan-cancer CH 数据对照，CH carriers 年龄更大且 IM somatic mutation rate 更高，ASXL1 mutation 与吸烟相关；logistic regression 显示 high CH 与 dysplasia/EGN 风险相关。

作者在 1,067 名 IM subjects 中识别 286 个 reported CH gene mutations，分布于 225 人。显著 CH driver genes 为 DNMT3A、TET2、ASXL1、PPM1D，突变谱与既往 MSK-IMPACT 大队列中的 CH 规律一致，例如 DNMT3A R882 missense、TET2/ASXL1 truncation、PPM1D 3' 区域 truncation。

CH 不是统一用外周血得到：作者把配对 blood 或 saliva 作为 Mutect2 的待检输入、IM 作为对照，要求至少 5 条支持 reads、blood/saliva VAF ≥2% 且至少为配对 IM 的 2 倍。Results 对 subtraction 方向的文字与 Methods 相反，本文按参数完整的 Methods 解释，并在冲突栏保留原句问题。

CH carriers 年龄更大，IM somatic mutation rate 更高。ASXL1 mutation 在吸烟者中更常见，符合 CH 与烟草暴露关系的既往认识。关键临床分析中，作者把 CH 分为 CHIP VAF > 2% 和 high CH VAF > 5%。在 765 名 unique IM subjects 中，CHIP、高 CH、mutation rate、ARID1A truncation、年龄、男性、OLGIM stage III/IV 均与 dysplasia 有关；多变量中 high CH、男性、OLGIM stage III 独立关联 dysplasia。

对 EGN 终点，高 CH 和 ARID1A truncation 在多变量模型中仍显著。765 人由长期随访的 GCEP1000 312 人/9 例 EGN 与只有基线结局的近期样本 453 人/17 例 EGN 组成；Results 把 26 例统称为 “progressed to EGN”，与 Methods 的时间轴不一致。风险模型中，临床变量 OLGIM、年龄、性别的 AUC 为 0.720（0.633–0.808）；加入 mutation count、ARID1A truncating mutation 和 high CH 后为 0.773（0.681–0.865）。GCEP1000 子集中，AUC 从 0.671（0.511–0.831）升至 0.811（0.624–0.998）。这个结果支持把 CH 作为候选关联变量，但事件数少、联合模型并非纯前瞻预测且缺少外部验证，尚不能称为可部署的血液预测指标。

##### CH expansions are associated with altered IM Microbiome-Immune Landscapes

来源范围：`P015.S0003–P016.S0015`（Fig. 6 全 panel 图注分别为 `P014.S0023–P014.S0034` 与 `P015.S0040–P015.S0048`）。

中文图注（基于原文图注）：Fig. 6 展示 high CH 与 IM driver genes 的共现，其中 PIGR truncating mutation 与 high CH 关联；PIGR 参与 IgA transcytosis；CH-high IM 中 IgA+ plasma cells 和 mature T cells 增加；口腔来源细菌如 Streptococcus、Neisseria、Gemella、Fusobacterium 增加；FISH 和 Stereo-seq 在胃癌组织中显示 Streptococcus/Sa 与 CXCL8 炎症区域空间重叠。

作者进一步问 CH 如何影响 IM 进展。合并各突变类型后，PIGR mutations 整体与 high CH 相关（OR = 2.3，P = 0.031），特别是 truncating mutations（OR = 2.8，P = 0.017）；missense/in-frame 不显著（OR = 1.7，P = 0.43），PIGR expression 也不随 mutation status 改变（P = 0.43）。PIGR truncation 还与 TET2 CH mutation 共现（OR = 2.9，P = 0.044）。这些是未调整的 Fisher tests，没有控制年龄、总突变负荷或多重检验，提示屏障线索而非已证实的功能丧失。

微生物结果支持“屏障-口腔菌-炎症”的模型。PIGR truncation 与 Streptococcus abundance 升高有关（P = 0.034），与 Helicobacter 不相关（P = 0.80）。scRNA-seq 中 high CH IM 的 total immune cells 增多（3 对 10，P = 0.049）；bulk RNA-seq 在 20 对 94 中复现 IgA+ plasma cells（P = 0.0069）和 mature T cells（P = 0.0034）的升高。平衡下采样只针对 IgA+ plasma-cell abundance：20 个 high-CH 样本每次与 20 个随机 low-CH 样本比较，1,000 次中有 99.4% 仍为 high CH 更高（P = 0.006），原文未为 mature T cells 报告同类结果。IgA+ plasma cell abundance 与 bacterial reads 相关（r = 0.43，P = 1.1 × 10^-5），与 human reads 不相关（r = 0.056，P = 0.59）。

CH-high IM 中多个口腔来源菌属升高，包括 Streptococcus、Neisseria、Gemella、Actinomyces、Haemophilus、Porphyromonas、Fusobacterium；补表给出倍数但未说明多重校正。Fig. 6G 的菌属分析从 114 份 bulk RNA-seq 中排除 10 份 bacterial reads <0.02% 的样本，最终 n = 104；原文未报排除后的 high/low CH 分组数。美国队列报告 32 份唾液样本并称其有配对 IM 靶向数据，原文总口径仍是 32 samples；新加坡主文为 173 份/154 人，而 Supplementary Table S1 只能枚举 155 个唯一 saliva IDs，材料未解释差额。唾液 top-20 genera 与 IM RNA-seq 重合 13 个，其中 9/13 只有未经多重校正的名义 P < 0.05，也没有菌株级来源追踪。FISH 在胃癌组织中的病例分母未报告；Stereo-seq 只做 4 例胃癌，2 例检出 Streptococcus 空间簇。预选 oral-microbiome reads 较高的 15 例胃癌切片中，4 例见局灶 Gram-positive cocci。由于对象不是 IM、样本少且有预选，这部分更适合作为机制假说支持。

#### 作者结论与证据强度

作者直接观察到：跨国家 IM 队列中存在复发 driver genes，且部分 driver frequencies 具有地区差异；ARID1A truncation 与 EGN 相关；KRAS/MAPK-altered IM 有相应 signature 富集和类器官药物敏感性；SBS17 见于 IM/胃癌、在外部正常胃中不典型，并与 late replication、OXPHOS/氧化损伤和吸烟相关；high CH 在本队列内与 dysplasia/EGN 独立相关，而 high CH 与 mutation count、ARID1A truncation 一并加入临床变量后提高了内部表观 AUC。

合理但仍需验证的是：CH 通过 PIGR、IgA 屏障、口腔菌定植和慢性炎症推动 IM 向胃癌进展。本文有共现、转录组、微生物、FISH 和空间组学证据，但关键因果链条仍缺少前瞻性大队列和实验扰动验证。

原文没有证明的是：SBS17 可单独作为临床进展预测指标，pyrvinium 可用于人体 IM 干预，或者针对非 Hp 口腔菌的抗菌策略能降低 IM 进展风险。这些都应视为转化机会，而非已成熟的临床建议。

### Results 证据覆盖审计

| 原文句子 ID | 忠实中文含义 | 读者正文对应 | 证据边界 |
|---|---|---|---|
| `P003.S0015–P003.S0029`（15/15） | 1,582 个 IM、98 个 normal、六地近期队列与 TransGCEP1000；20 对 WGS、14 人/38 份 EM-seq 及唾液微生物组。 | 02、03、09 | 不同分析的样本/受试者分母不同；主文唾液 173 份/154 人与 S1 可枚举 155 个 IDs 的差额未解释。 |
| `P003.S0030–P005.S0018`（62/62） | Hp 检出、历史感染、地区系统发育、CagA 三个位点、AlphaFold 接触与 co-IP。 | 01 | Hp 丰度受根除年代和 IM 后生态改变影响；CagA–ASPP2 对地区风险的贡献仍是机制推断。 |
| `P005.S0019–P006.S0030`（52/52） | IntOGen 47 genes/2,100 drivers、独立 48 IM 验证、地区频率、ARID1A–EGN 与深度下采样。 | 03、04 | 47 genes 的发现分母为 1,498 份 non-hypermutated IM；S3 的 2,668 `MUTATIONS` 口径未定义。Panel 也限定候选空间。 |
| `P007.S0001–P009.S0007`（58/58） | KRAS/MAPK mutations、10 对 94 bulk GSEA、1,000 次下采样、scRNA cell states、6 对 4 organoids 与药物实验。 | 05 | Pyrvinium 不是单一路径特异抑制剂；药理和类器官结果不能替代遗传扰动或人体预防试验。 |
| `P009.S0008–P011.S0019`（115/115） | 20 对 WGS 的四类 SBS、克隆结构、SBS17 的 T4 对 T1 14.5×、OXPHOS/OCR/8-oxo-dG/DCA、1,095 个 panel 映射及年龄/吸烟。 | 06 | Targeted 结果是对六项 WGS-derived signatures 的受限 projection 且未报单样本阈值；DCA 仅一个 PT001N 系，不能闭合 SBS17 因果。 |
| `P011.S0020–P012.S0005`（38/38） | 14 人/38 份 EM-seq、CIN/MSI 分组、CpG/region 低甲基化以及 SBS17 与晚复制低甲基化区域重叠。 | 06 | 没有纵向顺序或扰动，不能确定甲基化与 SBS17 的因果方向。 |
| `P012.S0006–P015.S0002`（120/120） | Germline variants；CH calling 结果、年龄/吸烟、765 人临床模型、26 个 EGN 与 GCEP1000 风险分析；Fig. 5 图页。 | 07 | Calling 以 blood/saliva 为待检输入；765 人混合 312 人纵向与 453 人 baseline-only 队列，AUC 没有独立外部验证。 |
| `P015.S0003–P016.S0015`（61/61） | High CH–PIGR、3 对 10 scRNA、20 对 94 bulk、口腔菌/唾液、Gram/IHC、FISH 与 4 例胃癌 Stereo-seq。 | 08–09 | 32 samples 不是 32 对；13/20 重叠中 9/13 仅名义显著且无菌株追踪；FISH/Stereo-seq 来自胃癌而非 IM。 |

审计结论：主 Results 连续范围 `P003.S0015–P016.S0015` 的 521/521 个 ID 已完成来源区间归类，未归类 ID：无。Manifest 自动标为 `results` 的 165 个 ID 均属主 Results；另有 356 个真实 Results ID 因图页、双栏和跨页续接被误标为 `supplementary`，已人工校正。这里的 521/521 是 ID inventory 完整性，不表示正文逐句复述了每个数字。

### 独立方法学详解

#### 研究对象、样本和数据结构

主队列为跨国家 IM 样本，包含新近招募的 antrum IM 和既往新加坡 GCEP1000 队列。样本类型包括 IM、正常胃、配对 germline、部分 dysplasia/early gastric cancer、唾液和胃癌组织。临床信息包括年龄、吸烟、IM severity、OLGIM stage、家族史、dysplasia 或 EGN 结局。

这个设计的优点是样本量大、地理来源多、靶向测序深度高；缺点是不同国家样本采集时间、随访长度和临床终点成熟度不一致。GCEP1000 有较长随访，国际样本多为基线记录，因此进展风险分析仍主要依赖有限终点数。

#### 实验流程和数据生成

靶向 panel 使用 Agilent SureSelect XT HS2，覆盖 277 个人类基因和 6 个 Hp 基因，NovaSeq PE150 测序。WGS 使用 NEBNext Ultra II DNA library prep，NovaSeq PE150，平均约 60x。EM-seq 用 NEBNext Enzymatic Methyl-seq，结合 lambda/pUC19 controls 做甲基化 QC。

转录组层面使用 bulk RNA-seq 和 scRNA-seq，并复用此前数据加新样本。Organoid RNA-seq 用 SMART-Seq v4、HiSeq 4000、HISAT2/featureCounts，并与 GSE74843、GSE112369 合并后用 ComBat 校正。organoid 实验从正常胃和 IM 建立类器官，用 CDX2 immunostaining 和 RNA-seq 证明 IM identity，随后做 pyrvinium、ERK inhibitor、STAT3 inhibitor 处理和 ATP/colony assays。微生物部分结合 targeted DNA-seq、bulk RNA-seq PathSeq、bioBakery/Terra、唾液 shotgun metagenomics、Gram stain、FISH 和 Stereo-seq。

#### 数据预处理和特征构建

DNA reads 对齐到 hs37d5，靶向测序用 molecular barcode 去重复，WGS 用 MarkDuplicates。germline mutation 用 HaplotypeCaller，somatic mutation 用 Mutect2。深测序 somatic calling 为提高敏感性调整 Mutect2 参数，并用 gnomAD、panel of normals、contamination 和 read orientation artifact filters 控制假阳性。最终 somatic variants 要求至少 5 条 variant-supporting reads 且 VAF >= 1%。

Hp status 由 6 个 Hp genes 的 coverage 推断，>=1x 进入系统发育分析。driver genes 用 IntOGen 从 somatic mutations 中寻找正选择信号。SBS signatures 用 WGS 先拟合 COSMIC signatures，再把 SBS1、SBS5/40、SBS17、SBS18 映射到 targeted sequencing。CH calling 反向使用 blood/saliva as tumor、IM as control，并要求 blood/saliva VAF >= 2%，且至少为 matched IM VAF 的 2 倍。

#### 统计学分析方法

Fisher exact test 用于二分类变量关联，例如 Hp positivity、CagA variants、driver mutation frequency、PIGR truncation 与 high CH 共现。其输入是 2x2 或类似列联表，估计 odds ratio 和 P value；适合稀疏突变事件，但不能处理多个混杂变量。

Wilcoxon test 用于比较非正态连续变量，例如 mutation count、signature exposure、bacterial abundance、immune cell abundance。它检验分布位置差异，但不直接估计可解释的绝对效应大小；多重比较时需要结合 FDR 或明确探索性解释。

Pearson/Spearman correlation 用于 signature exposure 与年龄、IgA+ plasma cells 与 bacterial reads 等连续变量关系。Pearson 假设线性关系，Spearman 更关注秩相关；相关性不能证明因果。

Logistic regression 用于 dysplasia/EGN 关联分析。输入包括临床变量和分子变量，输出 OR、P value 和多变量独立关联；Methods 明确说明先做单变量分析，再把显著变量放入多变量分析，但没有说明这一筛选流程也用于 ROC/PR 模型。Supplementary Fig. S5 只列出固定的临床变量集与临床加分子变量集，没有另报模型怎样拟合或评估，也没有 train/test、交叉验证、bootstrap、校准或决策曲线。即便 GCEP1000 有长期随访，论文报告的结局/关联分析仍是二元的；S5 只给 ROC/PR，未报告 time-to-event 方法，因此没有处理随访时长、删失或预测时间窗。联合分析只有 26 个 EGN、部分地点 OR 为 `0 (0–Inf)`，纵向子集只有 9 个 EGN；所报 AUC 应视为稀疏事件下未经验证的表观区分度。

Linear mixed-effects model 用于 organoid drug response/OCR 等实验，适合处理 biological replicates 和个体来源差异。GSEA/fgsea 用于判断 KRAS、ERK、OXPHOS 等 gene sets 是否在排序基因列表中系统富集，输出 NES 和 FDR。

#### 统计模型、机器学习模型或计算框架

IntOGen 是 driver discovery 框架，整合多个算法对突变频率、功能影响、聚集性和背景突变率进行正选择评估。本文先排除 hypermutated samples，以 1,498 份 non-hypermutated IM 为发现分母；它的优点是降低单一算法偏差，局限是候选基因受 panel 设计限制，不能发现 panel 外 driver。

SigProfilerAssignment 是突变签名分解工具，把每个突变按 trinucleotide context 分配到 COSMIC signatures。WGS 更适合签名发现，因为覆盖非编码区域；本文对 targeted panel 只拟合 WGS 预选出的六项 signatures，再合并为四类，而且没有报告单样本 exposure/fit-quality 阈值。它是受限 projection，不是无偏 signature discovery；panel 对 SBS17/SBS18 这类偏 late-replicating noncoding regions 的 signature 还可能灵敏度不足。

CIBERSORTx 和 ESTIMATE 用于从 bulk RNA-seq 推断免疫成分。它们依赖 reference signature 和表达去卷积假设，适合生成群体层面证据，但不能替代单细胞验证。

PathSeq、lefser、Kraken2 和 Stereo-seq SAW 用于微生物 reads 识别和空间定位。微生物 reads 在人组织转录组中常有低丰度和污染风险，因此本文结合 saliva、FISH、Gram stain、IHC 和 spatial transcriptomics 增强可信度。

#### 验证策略、稳健性和混杂控制

独立 48 个 IM 再次检出 35/47（74.5%）driver genes，另有 37/47（78.7%）出现在正常胃、TCGA pan-GI cancer 或 IntOGen 胃癌资源至少之一；前者不是显著性、频率或结局的独立重验证。KRAS/MAPK RNA-seq 结果通过 1,000 次 down-sampling 控制组间样本数不平衡。CH 风险结果通过排除测序深度偏离均值 ±1 SD 的样本进行敏感性分析，说明 coverage 差异不是主要驱动。

微生物和免疫结果用 scRNA-seq、bulk deconvolution、saliva metagenomics、FISH、IHC、Stereo-seq 多种证据链互相支持。弱点是空间和单细胞样本量较小，且许多分析是横断面关联。

#### 可重复性资源和迁移注意点

原始数据存放在 EGA：EM-seq、WGS、targeted sequencing、transcriptomic sequencing 以及 GCEP1000 相关 targeted panel、bulk RNA-seq、WGS、scRNA-seq 均需向 Singapore Gastric Cancer Consortium Data Access Committee 申请。

迁移到自己的 IM 队列时，最关键的是测序深度和 paired germline。低 VAF IM 突变不能用常规低深度 WES 直接复现；CH 分析也需要可靠 blood/saliva germline sequencing，并要处理白细胞污染、panel of normals 和 CH VAF 阈值。若做微生物分析，需要独立的污染控制、阴性对照和原位验证。

#### 关键复现参数

- Targeted panel：Agilent SureSelect XT HS2 custom tier 2；每个样本 100 ng DNA，16 个样本等量合并至每次 hybridisation 1.5 μg；NovaSeq 6000 PE150。Reads 对齐 hs37d5，并用 molecular barcode 去重复。深测序 Mutect2 使用 `--force-active true --pruning-lod-threshold -4 --max-reads-per-alignment-start 0`，再经过 gnomAD、panel of normals、contamination 和 orientation-artifact filters；最终至少 5 条 variant-supporting reads 且 VAF ≥1%（`P018.S0009–P018.S0031`）。
- WGS：NEBNext Ultra II DNA Library Prep Kit 建库，NovaSeq 6000 PE150；从突变 VAF 较可观者选择 20 对 IM–normal，平均覆盖 60.5×，对齐 hs37d5 后以 MarkDuplicates 处理重复 reads。该选择不代表总体 IM，约 60× 也可能漏掉小亚克隆（`P003.S0022`、`P018.S0017–P018.S0026`）。
- Hp/CagA：六个 Hp genes 覆盖 ≥1× 才进入系统发育；961 个 SNVs，RAxML `GTRGAMMA`，FDR <0.05；AlphaFold 3 输入 CagA aa 1–251 与 ASPP2 aa 684–891，原子距离 ≤3.5 Å 定义接触。HEK293T 转染 48 小时后裂解，IP 抗体/磁珠在 4°C overnight，4%–20% SDS-PAGE；co-IP 结果为四次独立重复（`P018.S0032–P019.S0012`）。
- Organoid 培养液：50% Wnt3A-conditioned、10% R-Spondin-1-conditioned、HEPES 10 mmol/L、GlutaMAX 2 mmol/L、B27 1×、N-acetyl-L-cysteine 1 mmol/L、EGF 50 ng/mL、FGF10 100 ng/mL、noggin 100 ng/mL、gastrin I 1 nmol/L、A83-01 2 μmol/L、Y-27632 10 μmol/L。活力实验每孔 1,000 cells/5 μL Matrigel，处理 3 天；colony assay 每孔 500 cells/5 μL，pyrvinium 100 nmol/L；IC50 用 GraphPad Prism 10.2.3，IM/normal 比较用 `lme4`/`lmerTest`，colony 多重比较用 two-stage Benjamini–Krieger–Yekutieli、Q=1%（`P019.S0022–P019.S0041`）。
- OXPHOS/氧化损伤：通路 GSEA 为 6 个 IM 对 4 个 normal organoids。Seahorse OCR 为 PT001N/PT033N/PT038N 对 PT030IM/PT031IM/PT047IM；8-oxo-dG 为同 3 个 normal lines 对 PT030IM/PT031IM/PT070IM，每系 6 个 technical replicates。论文未报告这些类器官与 20 个 WGS 样本的逐样本配对或样本级链接。Seahorse 每孔约 150 个、平均直径约 100 μm 的 organoids，依次加入 oligomycin A 5 μmol/L、FCCP 0.5 μmol/L、rotenone 2 μmol/L 与 antimycin A 2 μmol/L；DCA 5 mmol/L 预处理 24 小时，OCR 按 DNA 量归一。Supplementary Fig. S2 的 DCA/OCR、2 周 ROS 与 γH2AX 均来自一个正常类器官系 PT001N，图注未报独立重复数。ROS 用 CellROX 10 μmol/L、37°C 30 分钟；γH2AX 在 4°C 染色 30 分钟（`P020.S0015–P020.S0035`）。
- EM-seq：200 ng genomic DNA 加 lambda negative 与 methylated pUC19 positive controls，Covaris 打断至平均 300 bp，NovaSeq X Plus PE150；BWA-Meth、Picard MarkDuplicates、MethylDackel。Controls 平均甲基化为 1.5% 与 97.5%；methylKit 阈值 FDR <0.001、差异 >10%，聚类用 top 50% variable CpG、Pearson distance、Ward.D2（`P020.S0036–P020.S0045`）。
- CH/临床模型：blood/saliva 作为 Mutect2 “tumor”、matched IM 作为 control，并关闭 normal-artifact filter；至少 5 条支持 reads、blood/saliva VAF ≥2%，且至少为 matched IM VAF 的 2×。Logistic regression 用 R `glm`，单变量显著项进入同一数据的多变量关联分析；Supplementary Fig. S5 没有另报 ROC/PR 模型的拟合或评估流程。GCEP1000 取最早胃窦 biopsy，排除既往 HGD/胃癌和 OLGIM I；最终 765 人混合长期随访 GCEP1000 312 人/9 例 EGN 与仅有 baseline outcome 的近期样本 453 人/17 例 EGN（`P020.S0046–P021.S0014`）。
- Saliva/microbiome：采集 2 mL 唾液，50°C 60 分钟后每份 500 μL、−80°C 保存；250 μL 用 PowerFecal Pro 提取，6.0 m/s bead-beating 40 秒；NovaSeq X Plus PE150、约 6 GB/样本。主文报告新加坡 173 份唾液/154 人，Supplementary Table S1 仅可枚举 155 个唯一 `Saliva`/shotgun IDs 且没有患者映射。PathSeq abundance 以 bacterial/human reads ×10^6 归一；bacterial reads <0.02% 的 RNA-seq 样本排除；lefser 比较菌属，CIBERSORTx relative mode 推断 7 类免疫细胞，ESTIMATE 计算 immune score（`P021.S0015–P021.S0035`）。
- 原位验证：IHC 的 MPO/CXCL8/CXCL2 分别为 1:10,000、1:100、1:50；Gram stain 为 crystal violet 与 safranin 各 1 分钟。FISH probe 1 μmol/L，88°C 3 分钟预热、42°C overnight；Stereo-seq 用 5 μm FFPE、DNBSEQ-T7 和 SAW `--detect-microorganism`/Kraken2，在 bin50 中去除 bacterial counts <5，并过滤 genes <3、total counts <20 或 mitochondrial transcripts >5% 的 bins；StereoMap/Stereopy 进行 total-count normalization、`log1p` 与 Leiden clustering（`P021.S0036–P022.S0028`）。

### Methods 证据覆盖审计

| 原文句子 ID | 忠实中文含义 | 方法学解释 | 复现注意点 |
|---|---|---|---|
| `P018.S0004–P018.S0008`（5/5） | 六地伦理审批、书面知情同意和 Helsinki 声明。 | 界定多中心人体样本合规性。 | 逐中心明细可查官方 Supplementary Table S1；主文没有统一展开。 |
| `P018.S0009–P018.S0031`（23/23） | Targeted/WGS 建库、PE150、hs37d5、去重复、HaplotypeCaller/Mutect2 与最终过滤。 | 高深度 panel 以灵敏度换取基因组广度。 | Mutect2 为提高灵敏度修改参数；1% VAF 和 5-read 阈值依赖深度。 |
| `P018.S0032–P019.S0014`（31/31） | Hp coverage/phylogeny、CagA–ASPP2 结构和 co-IP，以及 bulk/scRNA 数据构成。 | 把地区菌株变异连接到蛋白互作，并说明转录组复用。 | “two-way” t test 原文措辞低置信；bulk 104、scRNA 18，其中新增 high-CH 为 10/2。 |
| `P019.S0015–P019.S0021`（7/7） | IntOGen 七算法与 weighted voting、artifact removal；fgsea 的 KRAS/ERK/intersection top 200。 | Driver discovery 与转录通路验证。 | 先排除 hypermutated samples，S3 的 47 个基因以 1,498 份 IM 为分母；候选仍受 277-gene panel 限制。 |
| `P019.S0022–P020.S0007`（34/34） | Organoid 培养、RNA-seq、batch correction、药物/colony assay、western blot 与 CDX2/EPCAM staining。 | 在正常与 IM 来源类器官中验证状态和药物敏感性。 | Supplementary Fig. S1 已从官方包复核；关键 panel 仅 3 次技术重复且未说明独立生物学重复，遗传扰动缺失。 |
| `P020.S0008–P020.S0045`（38/38） | SigProfiler、8-oxo-dG、Seahorse/DCA、ROS/γH2AX、EM-seq、QC 和 methylKit。 | 连接 signature、代谢/氧化读出与甲基化区域。 | Targeted 只受限拟合六项 WGS-derived signatures；DCA 仅一个正常类器官系且没有 SBS17 累积读出，不能闭合机制。 |
| `P020.S0046–P021.S0014`（18/18） | 反向 CH calling、MSKCC 对照、临床 endpoint、`glm`、纳排和 765 人构成。 | 区分造血克隆与 IM/白细胞污染，并建立临床关联模型。 | 765 人混合 312 人纵向队列与 453 人 baseline-only 队列；Results/Methods 对 calling 方向、结局时间轴和 MSKCC 总人数的文字不一致。 |
| `P021.S0015–P022.S0028`（70/70） | 唾液 shotgun、PathSeq/lefser、CIBERSORTx/ESTIMATE、IHC、Gram、FISH、Stereo-seq/SAW/Kraken2 与 QC。 | 用多模态证据连接菌属、免疫组成与空间炎症。 | 主文 173 份/154 人与 S1 可枚举的 155 个 saliva IDs 差额未解释；FISH/Stereo-seq 来自胃癌，样本少。 |

审计结论：主 Methods 连续范围 `P018.S0004–P022.S0028` 的 226/226 个 ID 已完成来源区间归类，未归类 ID：无；数据可用性 `P022.S0029–P022.S0033` 的 5/5 个 ID 同样已归类。Manifest 自动标为 `methods` 的 115 个 ID 均属主 Methods；后 111 个真实 Methods ID 被误标为 `supplementary`，已人工校正。这里的 226/226 是 ID inventory 完整性，不表示每个参数都在笔记中逐句重述。

### 生物学与临床意义

这篇文章把 IM 风险从“病理分期 + Hp 暴露”推进到“上皮克隆演化 + 突变过程 + 系统性造血克隆 + 黏膜免疫微生物生态”。ARID1A truncation、mutation count 和 high CH 是值得进入独立纵向验证的候选风险变量；SBS17 则是过程/暴露候选，本文没有证明它预测 EGN。任何一项目前都不能用于识别单个患者的真实进展概率。

临床转化边界也很清楚：这些 marker 目前不能替代内镜和病理，也不能直接指导药物干预。更现实的近期工作是把分子指标预先写入外部验证方案，检验其能否在 OLGIM、年龄和性别之外稳定改善校准、决策曲线和随访资源分配。

### 局限性与危险假设

第一，国际样本随访时间短，很多国家的临床结局是 baseline observation，因此“进展风险”仍主要依赖少量事件和新加坡长期队列。第二，靶向 panel 无法发现 panel 外 driver、结构变异和非编码调控突变。第三，SBS17 与 OXPHOS 的机制关系仍是相关性，缺少长期扰动后突变累积读出。第四，pyrvinium 的类器官结果提示可干预性，但药物选择性、毒性、体内可达性和真实预防效果都未证明。第五，微生物结果存在低丰度 reads、污染和因果方向问题，尽管作者用了多模态证据降低风险。

### 证据强度、原文冲突与不能外推的结论

**直接数据支持：** 高深度 panel 能比约 60× WGS 或模拟 100× WES 检出更多低 VAF IM mutations；ARID1A truncation、high CH 与 EGN 在本队列内相关；KRAS/MAPK-altered IM 有相应转录程序；SBS17 与 late replication、吸烟和低甲基化区域相关；high CH 组的免疫/微生物组成存在横断面差异。

**合理但尚未直接证明：** OXPHOS 造成 SBS17；CH 先促成 PIGR truncation，再破坏 IgA 屏障、允许口腔菌扩增并推动 IM 进展；pyrvinium 能安全阻断人体癌前演化；加入这些分子变量后会改善真实临床净获益。

**原文数字和解析冲突：**

- MSKCC 对照总人数在 Results `P012.S0020`/Fig. 5 图注为 24,146，在 Methods `P021.S0003` 为 24,126；不能静默统一。
- Fig. 5A 以 1,067 名 subjects 为分母；Fig. 5C 图注却写 234 CHIP-positive 加 861 CHIP-negative IM samples，共 1,095 份。受试者与样本可能重复，主 PDF 未给逐一映射。
- Results `P012.S0014` 写成从 IM 变异中减去 normal variants，字面方向与 Methods `P020.S0048–P021.S0001` 明确的 blood/saliva as “tumor”、IM as control 相反。正文按参数完整的 Methods 描述，原句歧义仍保留。
- Results `P012.S0046` 称 765 人中的 26 例都 “progressed to EGN”；Methods `P021.S0010–P021.S0014` 却说明其中近期样本 453 人/17 例 EGN 只有 baseline outcome。只有 GCEP1000 的 312 人/9 例 EGN 来自长期随访，不能把联合 26 例统一写成随访进展。
- Methods `P021.S0006` 把 dysplasia 括注为 low-grade、把 EGN 定义为 high-grade dysplasia 或 adenocarcinoma，文字上像两个分开的终点；但 Supplementary Table S1 在 765 个 Fig. 5E 纳入者中把全部 26 个 EGN 同时标为 Dysplasia，另有 17 个非 EGN Dysplasia。本文按补表登记为嵌套 flags，不把 43 与 26 相加。
- Methods `P019.S0013` 报 bulk RNA-seq 总数 104；Results/Fig. 6F `P015.S0024`、`P015.S0042` 却是 20 high CH + 94 non/low CH = 114。Fig. 6G 在排除 10 份 bacterial reads <0.02% 样本后为 104，不能消解 Methods 对 bulk 总数的冲突。
- 主文 `P003.S0024` 报新加坡 173 份唾液样本/154 人；官方 Supplementary Table S1 只枚举 155 个唯一 `Saliva`、shotgun-metagenomics/Table S12 样本 ID，也没有患者映射。材料未解释差额或两个口径是否本应一致，故登记为未解释的分母差异而不判断谁正确。
- 主文报告 47 个显著基因中的 2,100 个 driver mutations；Supplementary Table S3 的未定义 `MUTATIONS` 列合计 2,668。补表没有说明后者是否包含非 protein-altering events，也没有给出两者映射，因此保留 2,100 且不把 2,668 宣称为确定冲突。
- `P019.S0010–P019.S0012` 把 CagA co-IP 的检验写成 “Student t test (two-way)”。这可能意指 two-tailed，但原文没有澄清，本笔记保留原措辞。
- Fig. 3–6 跨双栏/跨页，`P007.S0043–P009.S0002`、`P011.S0042–P012.S0005` 和 `P012.S0052–P015.S0002` 被抽取器拆开；图页坐标轴文字不能单独当作结果来源。
- 数据可用性在 `P022.S0033` 跨栏后截断于 “Data”；八个 accession 可完整读出，但申请机构名称需结合正文语境理解。

**不能从本研究外推：** 不能把横断面关联写成 CH 导致胃黏膜改变；不能把胃癌组织中的 Streptococcus 空间重叠当作 IM 原位验证；不能把 AUC 提升当作已经外部验证或校准的随访工具；不能把类器官活力下降写成人体预防疗效；也不能认为 277-gene panel 已覆盖全部 IM driver 和突变过程。

### 深度研究洞察

最值得学习的是作者把 CH 引入胃癌癌前病变研究。CH 通常被看作血液系统老化现象，本文则把它作为潜在的系统性修饰因素，连接到 IM epithelial mutations、PIGR、IgA、口腔菌和 EGN 风险。现有数据支持相关网络，不足以证明 CH 是这些黏膜改变的来源。

第二个洞察是 SBS17 的定位。作者没有只说“IM 有 SBS17”，而是把它放在 WGS vs normal/gastric cancer、VAF、replication timing、OXPHOS、8-oxo-dG、吸烟和地理风险中解释。这个多层证据结构比单纯 signature detection 更有说服力。

第三个洞察是高深度 targeted panel 的价值。对于癌前病变，低 VAF 是常态；如果研究问题是早期克隆演化，panel 深度可能比全外显子/全基因组广度更关键。本文为 IM、Barrett、炎症性肠病癌前病变等研究提供了技术论证。

### 可借鉴或迁移的思路

可迁移到胃癌精准预防队列的框架是：OLGIM/病理分层 + high-depth epithelial mutation panel + blood CH panel + smoking/Hp history + oral/gastric microbiome + longitudinal EGN endpoint。若样本量允许，可预先验证 ARID1A truncation、mutation burden 和 high CH；SBS17 exposure 与 PIGR status 应先作为探索性机制变量，不能假定具有进展预测价值。

可迁移到机制研究的方向是 CH-high IM 的免疫微环境。可以建立 CH mutation carrier 与 non-carrier 的前瞻 IM biopsy 队列，配套单细胞、空间转录组、IgA repertoire、mucosal microbiome 和外周血炎症因子，验证 TET2/DNMT3A/ASXL1 不同 CH driver 是否对应不同黏膜炎症程序。

可迁移到干预研究的方向包括两类：一类是 KRAS/MEK/ERK/OXPHOS 相关上皮干预，另一类是非 Hp 口腔菌和黏膜免疫屏障干预。原文只提出 non-Hp antibiotic 的可能性；probiotic、oral hygiene 与目标试验模拟是编者延伸，需另行建立证据与安全边界。

### 可复用学术表达

以下为编者拟写，非原文直接引语：

- IM is not only a histologic intermediate but an evolutionary state shaped by epithelial and nonepithelial somatic alterations. 这类表达适合把癌前病变从静态病理概念转为动态演化概念。
- High-depth targeted sequencing is required when the biological signal resides in low-VAF premalignant clones. 适合写测序策略理由。
- CH may act as a systemic modifier of tissue-specific cancer risk through inflammatory and mucosal immune pathways. 适合写 CH 与实体癌前病变连接的假说。
- Molecular risk stratification should be interpreted as an addition to, rather than a replacement for, established histopathologic staging. 适合写临床转化边界。

### 相关论文与概念

- Correa cascade：normal mucosa -> chronic gastritis/atrophy -> IM -> dysplasia -> gastric cancer，是本文所有结果的临床病理坐标。
- OLGIM staging：当前 IM 风险分层基础，适合作为分子模型的临床 backbone。
- SBS17 in upper GI premalignancy：Barrett esophagus、esophageal adenocarcinoma 和胃癌中均有相关观察，可作为跨上消化道癌前病变比较方向。
- Clonal hematopoiesis and solid cancer risk：CH 与肺癌、肝癌、结直肠癌等实体瘤风险的关联为本文提供外部背景。
- PIGR/IgA mucosal barrier：连接上皮突变、免疫屏障和微生物定植的核心生物学概念。
- Streptococcus anginosus in gastric cancer：本文把近期口腔菌-胃癌进展线索推进到原位和空间层面。
