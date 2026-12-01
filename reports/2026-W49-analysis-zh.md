# 腦中風與腦血管疾病週報（驗證版）— 2026-W49

本文把 stroke-uptodate 2026-W49 週報（涵蓋 2026-11-23 至 2026-11-30；blob SHA 937cfbb4716fcda00de3f9282c7c251e8983c2e5）的候選項目，逐一和 PubMed E-utilities、CrossRef、期刊原頁（JNIS、NEJM）、SVIN 2026 會議摘要頁、ClinicalTrials.gov API v2、AHA 新聞室、ESC 新聞稿、NeurologyLive／Medscape／ESO 原文比對後整理。另外用 PubMed 依 Entrez 日期補搜了同期的主要期刊，補進 repo 沒抓到的 JAMA Neurology、NEJM、Neurology、ESJ 與 Neurocritical Care 文章（標為「PubMed 補充」）。

本週沒有新的藥物或器材核准：asundexian 的 FDA 核准（2026-11-09）W47 已分析過。最重要的是兩篇證據整合：JAMA Neurology 的 minor stroke network meta-analysis 顯示 IVT 不比 DAPT 好，而且 sICH 與死亡較多；IJS 的 cilostazol 更新系統性回顧納入 34 個 RCT。除另外註明的項目外，內容都只到摘要層級。本文不是個別病人處方，也不是急性決策工具。

## 本週五個重點訊號

1. **Minor stroke：DAPT 優於 IVT（JAMA Neurol，bayesian NMA，20 個 RCT，n=49,400）**：IVT vs DAPT 的 90 天 mRS 0–1 OR 0.89（95% CrI 0.75–1.04），沒有差異；IVT 的 sICH OR 5.48（1.93–13.38）、死亡 OR 1.74（1.08–2.68）。所有結果中 DAPT 的 SUCRA 排名都最高。★★★｜可能影響實務（強化現行做法）｜只讀摘要。
2. **Cilostazol 次級預防的更新 SR（IJS，34 個 RCT，n=16,740）**：recurrent ischemic stroke OR 0.75（0.65–0.87）、hemorrhagic stroke OR 0.46（0.33–0.66）、all stroke OR 0.68（0.59–0.77）、MACE OR 0.71（0.61–0.82）。對認知沒有明確效果；頭痛、心悸、腹瀉、心搏過速較多。★★★｜依情境而定（lacunar／SVD、出血風險較高、亞洲族群）｜只讀摘要。
3. **降壓在各種心血管風險層級都有效（NEJM，BPLTTC IPD meta-analysis，51 個試驗，n=357,440）**：收縮壓每降 5 mmHg，major CV event（含 stroke）HR 0.90（0.88–0.92），各風險十分位之間沒有異質性。5 年 NNT：最高風險十分位 38，最低十分位 255。摘要未分開報告 stroke 的結果。★★｜可能影響實務（一般心血管預防）｜讀到 NEJM 網頁摘要。
4. **ICH 使用 ACE-I 與預後較佳有關，ARB 沒有（ESJ，INTERACT1+2 合併的次分析，n=2,896）**：ACE-I vs 沒有用降壓藥，90 天死亡或依賴 OR 0.69（0.51–0.94；P=.018）；ARB 沒有相同的關聯。降壓策略與藥物類別之間有交互作用（探索性）。★★｜假說生成｜只讀摘要。
5. **AHA 科學聲明：2050 年美國中風負擔（Stroke）**：預估 2050 年約 1,940 萬美國成人有中風病史（男性 >900 萬，6.1%；女性 >1,040 萬，6.7%），總經濟負擔從約 650 億美元增加到約 4,230 億美元。20–44 歲、Hispanic 與 Asian 族群增幅最大。★★｜依情境而定（衛生政策與預防）｜摘要＋AHA 新聞稿。

---

## 一、靜脈血栓溶解治療（IVT）

### Minor ischemic stroke：IVT、DAPT 與 SAPT 的 network meta-analysis（JAMA Neurology）［PubMed 補充］

| 項目 | 內容 |
|---|---|
| 研究設計 | 系統性回顧與 fixed-effects bayesian network meta-analysis，再用 fixed-effects reference prediction model 納入單臂資料。假說與結果在資料萃取前預先設定 |
| 族群 | 20 個 RCT、49,400 人（1,092 篇篩選後）；直接納入 NIHSS ≤5 的試驗，較廣族群的試驗則取 NIHSS ≤5 亞組資料 |
| 介入／比較 | 靜脈血栓溶解藥 vs DAPT vs SAPT |
| 終點 | 主要：90 天 mRS 0–1。次要：recurrent stroke。安全性：sICH、全因死亡 |
| 結果 | IVT vs DAPT 的 mRS 0–1 OR 0.89（95% CrI 0.75–1.04），沒有差異 |
| 安全性 | IVT 的 sICH OR 5.48（1.93–13.38）、死亡 OR 1.74（1.08–2.68）（reference prediction）。所有結果都是 DAPT 的 SUCRA 最高 |
| 限制 | 只讀摘要。納入試驗清單、alteplase 與 TNK 是否分開、disabling 與 non-disabling deficit 是否區分、recurrent stroke 的數字都**待確認**。fixed-effects 模型併入單臂資料，會增加對模型假設的依賴；許多資料取自大型試驗的亞組 |
| 分類 | **可能影響實務（強化現行做法）**：non-disabling minor stroke 以 DAPT 為預設，不常規 IVT |
| 來源 | [JAMA Neurol 10.1001/jamaneurol.2026.4573](https://doi.org/10.1001/jamaneurol.2026.4573) · PMID 43111812 · online 2026-11-30（涵蓋期間內）· Abdelmalak S, van der Ende NAM, …, Coutts SB, Hill MD |

臨床意義：這篇和近年 IVT vs DAPT 的 RCT 方向一致（摘要的 Importance 提到「近期 RCT 未證明 IVT 優於 DAPT」，但沒有列出試驗名稱）。重點是 sICH 約 5 倍、死亡約 1.7 倍的訊號。要注意 NIHSS ≤5 不等於 non-disabling，有 disabling deficit 或 LVO 的 minor stroke 是否適用，摘要沒有交代，**待全文確認**。台灣實務上，急診 minor stroke 以 CHANCE／POINT／INSPIRES 式 DAPT 為主的做法得到支持；健保給付條件請以最新公告為準（本次未查證）。

### 住院前 Hospital Frailty Risk Score 與 IVT 後一年死亡（BMC Neurology；Medscape 報導）［涵蓋期間邊界］

| 項目 | 內容 |
|---|---|
| 研究設計 | 德國單中心回溯性世代研究（2014–2019），Kaplan-Meier 與 Cox regression |
| 族群 | ≥65 歲接受 IVT 的 AIS，423 人（排除接受 MT 者）；HFRS <5 有 360 人（85.2%），≥5 有 63 人（14.9%）。HFRS 只用入院時已存在的診斷碼計算 |
| 暴露 | HFRS（109 個 ICD-10 碼加權） |
| 終點 | 一年死亡（Medscape：以民政登錄確認生存狀態） |
| 結果 | 一年死亡 20.6% vs 34.9%（log-rank p=0.016）。校正年齡、性別、CCI、入院 NIHSS、ASPECTS 後，HFRS 每增加 1 分 HR 1.085（95% CI 1.015–1.160；p=0.017）（多變項分析 n=354，85 人死亡）。加入 HFRS 後模型適配改善（LRT p=0.028） |
| 安全性 | 不適用。Medscape 報導院內結果組間無差異 |
| 限制 | 單中心、回溯性；行政碼衍生的 HFRS 可能因德國給付導向編碼而低估；沒有未治療對照組，也沒有功能結果，無法評估 frailty 是否修飾 IVT 效益；比例風險假設輕度違反（Medscape） |
| 分類 | **依情境而定**：用於預後溝通與出院後照護規劃，**不應**用來拒絕再灌流治療（作者明言） |
| 來源 | [BMC Neurol 10.1186/s12883-026-05617-7](https://doi.org/10.1186/s12883-026-05617-7) · PMID 43067664 · online 2026-11-21（早於涵蓋期間 2 天；Medscape 報導 2026-11-27 在期間內）· Schnieder M 等 · [Medscape](https://www.medscape.com/viewarticle/higher-hospital-frailty-risk-score-before-thrombolysis-2026a1001a27) |

### Controversies in Stroke：有出血性 CAA 影像標記的病人該不該溶栓？（Stroke）

Sellimi A, Puy L, Lebeau R, Greenberg SM, Werring DJ。辯論型文章，PubMed 沒有摘要，本次**未取得內文**。主題（CMB 負擔、cSS 與 IVT 後出血風險）和台灣急診 MRI-first 或高齡病人的決策直接相關，建議找全文閱讀。[10.1161/STROKEAHA.126.053517](https://doi.org/10.1161/strokeaha.126.053517) · PMID 43071789 · online 2026-11-23

## 二、動脈機械取栓與神經介入（EVT）

### DMVO 取栓使用 balloon guide catheter 的結果（JNIS）

| 項目 | 內容 |
|---|---|
| 研究設計 | 多機構回溯性世代研究（2018–2024；Utah、Cooper、Iowa），另做 1:1 propensity score matching 敏感度分析 |
| 族群 | 前循環 DMVO（M2、M3 或 ACA）接受 EVT，245 人：BGC 58 人、非 BGC 187 人 |
| 介入／比較 | BGC vs 非 BGC |
| 終點 | 主要：90 天 mRS 0–2。次要：FPE、mFPE、mTICI ≥2b 與 ≥2c，以及出院和 30 天 mRS 0–2 |
| 結果 | BGC 組入院 NIHSS 較低（P=0.027）、全身麻醉較少（P=0.005）、LKW 到穿刺時間較長（P=0.001）。FPE（P=0.739）、successful reperfusion（P=0.401）、90 天良好結果（P=0.609）都相近。多變項分析中 BGC 不是任何結果的獨立預測因子；入院 NIHSS 是功能結果的主要預測因子。PSM（每組 58 人；C-statistic 0.70；配對後 SMD 都 <0.11）結果一致 |
| 安全性 | 摘要沒有報告 sICH 與死亡，**待確認** |
| 限制 | 回溯性、非隨機、BGC 組樣本小；摘要只給 P 值，沒有各組百分比 |
| 分類 | **假說生成**：不支持在 DMVO 常規使用 BGC，需要 RCT |
| 來源 | [JNIS 10.1136/jnis-2026-026389](https://doi.org/10.1136/jnis-2026-026389) · PMID 43073052 · online 2026-11-23 · Gautam D, …, Grandhi R（讀到期刊頁摘要；全文需訂閱） |

臨床意義：DMVO 取栓器材（例如 DISTALS 的 Tigertriever 13）正在發展，這篇提醒 access 系統的選擇目前沒有證據支持非用 BGC 不可。LVO 方面，PROTECT-MT 的 HRQoL 次分析同樣不支持常規 BGC（但該文 online 2026-08-31，不在本週範圍，見剔除清單）。

### ［會議摘要］取栓時「兩點」收縮壓下降不能預測出院結果（SVIN 2026，Abstract 1115）

| 項目 | 內容 |
|---|---|
| 研究設計 | 單中心回溯性研究（University of Miami，2023–2025）；SVIN 2026 poster |
| 族群 | MT 病人 248 人（完整資料 212 人）；median 72 歲、NIHSS 16、ASPECTS 9；全身麻醉 99.2%；eTICI ≥2b 95.1% |
| 暴露 | 進血管攝影室時的 SBP 到再灌流前最低 SBP 的絕對與相對下降 |
| 終點 | 出院 mRS 0–2；次要：sICH、追蹤 ASPECTS |
| 結果 | SBP 下降發生在 87.5%，median 絕對下降 29.0 mmHg、相對下降 21.1%。絕對下降每 10 mmHg aOR 0.94（0.84–1.06；P=.312）；相對下降每 10% aOR 0.91（0.74–1.13；P=.412）。加入模型後 c-statistic 只增加 0.012–0.020（DeLong P ≥.136）。只有 prereperfusion nadir SBP 每高 10 mmHg aOR 1.18（1.00–1.38；P=.044），但它在數學上等於「到院 SBP 減去下降值」，作者提醒不宜過度詮釋 |
| 安全性 | sICH 12.6%（31/246），和下降幅度無關（絕對 aOR 1.08，0.96–1.23；相對 aOR 1.23，0.96–1.58） |
| 限制 | 單中心；出院 mRS 而不是 90 天；兩個時間點無法反映低血壓的持續時間與變異度 |
| 分類 | **假說生成**：稀疏的血壓紀錄不足以做術中風險分層；不推翻「避免術中低血壓」的既有觀念 |
| 來源 | SVIN 2026 Abstract 1115（Bartkevitch Rodrigues P, Wahood W, Rodriguez-Calienes A 等；DOI 推定為 10.1161/svi270000_1115，原始摘要頁本次擷取逾時，**未讀到原文**）。數據全部取自 [NeurologyLive 2026-11-23](https://www.neurologylive.com/view/2-point-blood-pressure-decline-fails-predict-thrombectomy-outcomes) |

### DISTALS（Tigertriever 13，DMVO）：本週沒有新資料

repo 再次列出 NeurologyLive 的短片（W48 已列為背景）。PubMed 搜尋 DISTALS／Tigertriever 沒有新的期刊全文；可查到的仍是會議摘要（ISC 2026 主要終點 86.3% vs 27.7%，p<0.001；ESOC 2026 LB146；JNIS ESMINT／SNIS 摘要）。依去重規則不另立 [更新]。NCT05152524 · [ESJ 會議摘要 10.1093/esj/aakag023.1865](https://doi.org/10.1093/esj/aakag023.1865)

## 三、抗血小板與急性／次級預防

### Cilostazol 用於中風次級預防與認知退化：更新系統性回顧（IJS）

| 項目 | 內容 |
|---|---|
| 研究設計 | 更新版 SR 與 meta-analysis（PROSPERO 登錄，依 PRISMA）；檢索 MEDLINE、EMBASE（2019-01 至 2026-08），並交叉核對 1990–2019 的舊檢索 |
| 族群 | 中風、SVD 或認知障礙的成人；2019 年後新增 14 個 RCT，加上舊有 20 個，共 34 個 RCT（n=16,740） |
| 介入／比較 | cilostazol（單用或併用其他抗血小板） vs 對照（各試驗不同） |
| 終點 | 復發中風、MACE、依賴、憂鬱、認知等長期結果 |
| 結果 | recurrent ischemic stroke OR 0.75（0.65–0.87）、hemorrhagic stroke OR 0.46（0.33–0.66）、all stroke OR 0.68（0.59–0.77）、MACE OR 0.71（0.61–0.82）、dependency OR 0.86（0.73–0.99）、depression OR 0.33（0.20–0.53）；情緒分數有不顯著的改善趨勢。慢性期長期試驗與 lacunar stroke ≥40% 的試驗效果較一致，但 meta-regression 的關聯弱，校正對照組抗血小板方案後再減弱 |
| 安全性 | 頭痛、心悸、腹瀉、頭暈、心搏過速或心律不整增加 |
| 限制 | 只讀摘要；對照組（aspirin、clopidogrel、placebo、DAPT 等）異質；納入試驗的地區分布與停藥率**待確認**；認知相關試驗少且方法不一 |
| 分類 | **依情境而定**：慢性期次級預防，特別是 lacunar／SVD、出血風險顧慮較大的病人；對認知的效果只屬假說生成 |
| 來源 | [IJS 10.1177/17474930261513878](https://doi.org/10.1177/17474930261513878) · PMID 43099291 · online 2026-11-26 · Shi Y, Eskandaripour M, Bath PM, Wardlaw JM |

臨床意義：hemorrhagic stroke 降低約一半，是 cilostazol 和 aspirin 相比最常被引用的優點，這篇更新再次支持。台灣臨床常用 cilostazol，但頭痛與心悸造成的停藥是實務障礙。健保給付條件**待確認**（本次未查）。

### ［PubMed 補充］CATIS-2 次分析與 INSPIRES 事後分析（CNS Neurosci Ther，簡述）

- CATIS-2（NCT03479554）依嚴重度分層：早期與延後（第 8 天）降壓的 90 天死亡或依賴，minor stroke 5.6% vs 4.3%（OR 1.32，0.95–1.82）、中重度 26.1% vs 23.2%（OR 1.24，0.97–1.58），交互作用 p=0.74。中重度者早期降壓的 recurrent stroke 8.3% vs 5.1%（OR 1.73，1.14–2.63）。探索性。[10.1002/cns.71274](https://doi.org/10.1002/cns.71274) · PMID 43079758 · online 2026-11-24
- INSPIRES 事後分析（n=4,515）：stress hyperglycemia 最高四分位與 90 天 recurrent stroke 相關（glycemic gap HR 1.50，1.09–2.08；ABG/HbA1c HR 1.54，1.10–2.16）。[10.1002/cns.71292](https://doi.org/10.1002/cns.71292) · PMID 43104832 · online 2026-11-28

## 四、心房顫動抗凝血與 Factor XIa 抑制劑

### ［PubMed 補充］AF 合併 ICH 後的口服抗凝：frequentist-bayesian meta-analysis（Neurocritical Care）

| 項目 | 內容 |
|---|---|
| 研究設計 | SR 與 meta-analysis（frequentist、bayesian 與 trial sequential analysis）；檢索到 2026-04-30 |
| 族群 | 自發性 ICH 後的 AF 成人；5 個 RCT，733 人（納入試驗名稱摘要沒有列出，**待確認**） |
| 介入／比較 | 開始口服抗凝 vs 不抗凝 |
| 終點 | 主要：MACE |
| 結果 | MACE RR 0.59（95% CI 0.37–0.94；I²=24%）；bayesian 分析在 10 種情境中有 6 種 P(RR<0.8) >90% |
| 安全性 | 摘要沒有報告復發 ICH 的數字，**待確認** |
| 限制 | 檢索截止日（2026-04-30）早於 ENRICH-AF 在 ESC 2026（8 月）發表的時間，所以**沒有納入**目前最大的 ENRICH-AF（n=948，主要終點中性、major bleeding 增加）；樣本小 |
| 分類 | **假說生成**：結論可能因 ENRICH-AF 而改變 |
| 來源 | [Neurocrit Care 10.1007/s12028-026-02717-7](https://doi.org/10.1007/s12028-026-02717-7) · PMID 43073627 · online 2026-11-24 · Cheng X 等 |

### 背景：ESO 部落格「Anticoagulation After ICH in Atrial Fibrillation」（2026-11-27）

這是教育性綜述，沒有新資料。內容已和原始來源核對：
- COCROACH（Lancet Neurol 2023，PMID 37839434）：ischemic MACE 4% vs 19%（HR 0.27，0.13–0.56）；hemorrhagic MACE 7% vs 5%（HR 1.80，0.77–4.21），與 PubMed 摘要一致。
- PRESTIGE-AF（Lancet 2025，PMID 40023176，2025 年發表，非新證據）：first ischemic stroke HR 0.05（0.01–0.36）；first recurrent ICH HR 10.89（90% CI 1.95–60.72），未達不劣性，與 PubMed 摘要一致。
- ENRICH-AF（NCT03950076）：ESC 2026 新聞稿為 948 人，主要終點 11.8% vs 12.8%（HR 0.88，0.61–1.26；p=0.48）；ISTH major bleeding 11.6% vs 5.2%（HR 2.23，1.39–3.59）；2023 年後停止收 lobar ICH 與 convexity SAH。PubMed 尚未查到期刊全文。

臨床意義（依情境而定）：AF 合併 ICH 後是否抗凝仍需個別化（考慮出血部位與機轉、CAA 影像標記、LAAO 選項）。正在進行的 ASPIRE、CLEARANCE、STROKECLOSE、A3ICH 值得追蹤。[ESO 部落格](https://eso-stroke.org/blog-anticoagulation-after-ich-atrial-fibrillation/) · [ESC 新聞稿](https://www.escardio.org/news/press/press-releases/safer-stroke-prevention-strategies-are-needed-for-patients-with-atrial-fibrillation-after-intracranial-haemorrhage/)

### Factor XIa：本週沒有新資料

NeurologyLive「Clinical Forum Examines Role of Factor XI Inhibition in Stroke Care」（2026-11-27）是 2026-10-27 的論壇紀要（專家意見）。FDA 核准 asundexian（2026-11-09）與 OCEANIC-STROKE 已於 W47 分析。註：該報導寫 recurrent stroke「8.5% → 6.2%」，NEJM 摘要是 ischemic stroke 8.4% vs 6.2%，以 NEJM 為準。

## 五、出血性中風與腦血管外科

### ICH 使用 ACE-I 與 ARB 和 90 天結果（ESJ，INTERACT1/2 合併資料）

| 項目 | 內容 |
|---|---|
| 研究設計 | INTERACT1 與 INTERACT2 合併資料的次分析；multiple logistic regression，含降壓藥類別 × 試驗組別（intensive vs guideline BP target）交互項 |
| 族群 | 急性 ICH 2,896 人：ARB 304、ACE-I 1,332、其他降壓藥 676、無降壓藥 584（依口服降壓藥使用分組；用藥時間點是中風前或住院中，摘要沒有寫清楚，**待確認**） |
| 暴露／比較 | ACE-I 或 ARB vs 無降壓藥 |
| 主要終點 | 90 天死亡或依賴（mRS 3–6） |
| 結果 | ACE-I OR 0.69（95% CI 0.51–0.94；P=.018）；ARB 沒有相同的關聯（摘要沒有給數字）；降壓策略與藥物類別有顯著交互作用（作者稱探索性） |
| 安全性 | 摘要沒有報告 |
| 限制 | 觀察性次分析，有適應症干擾（confounding by indication）；藥物類別不是隨機分派；先前的斑馬魚模型與 INTERACT2 分析由同一團隊提出，屬假說驗證的延伸 |
| 分類 | **假說生成**（需要前瞻性 RCT 比較降壓藥類別） |
| 來源 | [ESJ 10.1093/esj/aakag146](https://doi.org/10.1093/esj/aakag146) · PMID 43097528 · online 2026-11-26 · Paterson A, …, Anderson CS, Kasher PR, Parry-Jones AR |

### 破裂腦 AVM：神經外科 vs 血管內治療的死亡與中風（ESJ，荷蘭 5 中心）［PubMed 補充］

回溯性世代研究（2012–2021），264 人（手術 147、血管內 117）。7 天內 periprocedural 死亡或中風：11.6% vs 29.9%；到最後一次治療後 90 天：12.2% vs 31.6%。完全閉塞：89.1% vs 74.4%。非隨機分派，血管內組 AVM 特徵較不利，作者提醒謹慎解讀。**依情境而定**（個別化選擇治療方式）。[10.1093/esj/aakag152](https://doi.org/10.1093/esj/aakag152) · PMID 43111239 · online 2026-11-30

### SAH 相關

- **ASTIM 試驗計畫書（ESJ）**：中國 27 中心的 PROBE RCT，372 位 aSAH（Hunt-Hess 2–4、modified Fisher 2–4、72 小時內），比較 intraventricular ICP 監測引導（ICP ≤20 mmHg） vs 標準照護，主要終點 3 個月 mRS 0–2。ClinicalTrials.gov：NCT06288659，狀態 ACTIVE_NOT_RECRUITING，primary completion 2026-07-29（actual）。只有計畫書，沒有結果。[10.1093/esj/aakag153](https://doi.org/10.1093/esj/aakag153) · PMID 43111237
- **ESO SAH 指引與 ISAT 資料爭議（ESJ 通訊三篇）**：Dmytriw 等指出指引有不準確之處，且遺漏 ISAT 預設結果資料（10.1093/esj/aakag148，PMID 43111234）；Macdonald 評論（10.1093/esj/aakag150，PMID 43111235）；指引作者 Vergouwen、Etminan 回應（10.1093/esj/aakag151，PMID 43111236）。都沒有摘要，內容**未讀**。

### Stroke 社論：左側半球 ICH 介入的差距（Stockbridge MD, Keser Z）

這是社論，沒有摘要與內文，不做摘述。[10.1161/STROKEAHA.126.057872](https://doi.org/10.1161/strokeaha.126.057872) · PMID 43071786

## 六、腦小血管疾病、血管性認知障礙與復健

### 中風前已有與新發的中風後認知障礙（ESJ，義大利）［PubMed 補充］

ischemic、hemorrhagic stroke 或 TIA 病人共 966 人，6 個月時有 328 人完成神經心理評估（66% 失訪或無法評估，其中 148 人死亡）。認知障礙 221 人（67.4%）：pre-SCI（IQCODE >3.3）80 人（24.4%），新發 PSCI 141 人（43.0%）。急性期校正 MoCA 較低（OR 0.770，0.692–0.858）與年齡較大（OR 1.039，1.008–1.070）與新發 PSCI 獨立相關。pre-SCI 的全腦皮質萎縮較明顯（OR 1.150，1.081–1.234），病前 IADL 較差（OR 2.132，1.339–3.395）。選擇性失訪可能造成低估。**依情境而定**（急性期認知篩檢與試驗設計）。[10.1093/esj/aakag154](https://doi.org/10.1093/esj/aakag154) · PMID 43111238 · online 2026-11-30

### 失語症恢復的預測因子（Stroke 綜述，Wilson SM, Price CJ 等 32 位作者）

這是敘述性綜述，提出三大決定因素：語言網絡完整性、殘存腦組織的神經可塑性、時間。病灶位置與範圍可解釋超過一半的變異。早期快速恢復主要來自再灌流與功能解離（diaschisis）緩解，長期則靠神經可塑性帶來小幅但有意義的進步；密集語言治療與社會參與很重要。**依情境而定**（復健規劃與醫病溝通）。[10.1161/STROKEAHA.126.055602](https://doi.org/10.1161/strokeaha.126.055602) · PMID 43075751 · online 2026-11-24

### Amyloid 與 WMH 對認知退化的階段依賴關聯（Neurology）

新加坡 harmonization cohort（n=448）與 ADNI（n=1,245）。在認知正常者中，amyloid × WMH 的交互作用顯著（global cognition β=-0.042，-0.068 至 -0.016；ADNI β=-0.081，-0.136 至 -0.026），MCI 階段則是兩者各自獨立相關。**假說生成**（和 anti-amyloid 治療反應的解讀有關）。[10.1212/WNL.0000000000218823](https://doi.org/10.1212/wnl.0000000000218823) · PMID 43077653 · online 2026-11-24

## 七、神經影像、到院前照護與系統

### ［會議摘要］MSU 與 EMS 啟動病人的病灶－症狀對應差異（SVIN 2026，Abstract 1083）

| 項目 | 內容 |
|---|---|
| 研究設計 | 單中心回溯性研究（Stony Brook，2019–2020）；voxel-based lesion-symptom mapping（VLSM） |
| 族群 | MSU 營運時段內接受 EVT 的 LVO 病人 99 人：MSU 50、EMS 49 |
| 比較 | MSU 啟動 vs 傳統 EMS 送醫 |
| 終點 | 初始 NIHSS 子項（預設：facial palsy、arm weakness、aphasia）與 DWI 病灶位置的對應 |
| 結果 | 兩組人口學、共病、病因、梗塞體積、功能結果沒有差異。MSU 組只有 aphasia 出現顯著 cluster（最大 12,375 voxels，左大腦白質，peak t=4.84）；EMS 組只有對側上肢無力出現 cluster（16,909 voxels，右大腦白質，peak t=4.45）。NeurologyLive 補充：到院至穿刺 median 56.5 vs 98 分鐘（P<.001）；90 天 mRS 0–2 為 50.0% vs 46.9% |
| 限制 | 樣本小、單中心、回溯性；VLSM 用的是取栓後病灶 |
| 分類 | **假說生成**（到院前辨識：失語可能較容易觸發 MSU 啟動） |
| 來源 | [SVIN Abstract 1083，10.1161/svi270000_1083](https://www.ahajournals.org/doi/10.1161/svi270000_1083)（online 2026-11-18，讀到完整摘要）· [NeurologyLive 2026-11-25](https://www.neurologylive.com/view/lesion-symptom-patterns-differ-between-mobile-stroke-unit-ems-cases) |

### ［PubMed 補充］ANGEL-ACT 登錄：EVT 後 24 小時內的抗栓治療（Clin Neuroradiol）

1,706 人中 60.7% 在 24 小時內開始 antiplatelet；AF 病人只有 3.4% 用 OAC。中心間 median OR 2.65。90 天死亡的標準化 RR 0.69（0.54–0.91），但作者的偏差分析顯示，未測量的干擾足以完全解釋此關聯，**不應解讀為治療效果**。[10.1007/s00062-026-01741-6](https://doi.org/10.1007/s00062-026-01741-6) · PMID 43076935 · online 2026-11-24

## 八、預後、族群風險與流行病學

### AHA 科學聲明：美國 2050 年中風負擔與成本預測（Stroke）

| 項目 | 內容 |
|---|---|
| 研究設計 | 科學聲明（模型推估）：以 NHANES（2015-01 至 2020-03）與 MEPS（2015–2019）估計近年盛行率與成本，再依人口結構變化推估到 2050 |
| 結果 | 2050 年：男性 >900 萬（約 1.48 億人的 6.1%）、女性 >1,040 萬（約 1.54 億人的 6.7%）。>80 歲的 Black、AI/AN、多種族成人盛行率 25%–30%，White 為 16%。Hispanic 與 Asian 的絕對人數依年齡增加 2–6 倍。45–64 歲的年度照護成本（經通膨調整）增加 5 倍，達 1,420 億美元。20–44 歲與 Hispanic、AI/AN、多種族族群成本增加 >1000% |
| AHA 新聞稿補充 | 「近 2,000 萬人，約為現在的兩倍」；總經濟負擔從約 650 億增加到約 4,230 億美元（含直接醫療、生產力損失與早逝的終身收入損失）；20–44 歲成本從 79 億增加到 844 億美元 |
| 限制 | 模型假設風險因子趨勢不變，沒有納入 GLP-1 等新療法的可能影響（作者自述）；美國資料 |
| 分類 | **依情境而定**（衛生政策）；科學聲明本身不做治療建議 |
| 來源 | [Stroke 10.1161/STR.0000000000000539](https://doi.org/10.1161/str.0000000000000539) · PMID 43070175 · online 2026-11-23 · Aparicio HJ（chair）, Madsen TE（vice chair）等 · [AHA 新聞稿](https://newsroom.heart.org/news/number-of-u-s-adults-living-with-stroke-projected-to-double-to-nearly-20-million-by-2050) |

### BPLTTC：降壓治療在整個心血管風險光譜的效益（NEJM）［PubMed 補充］

| 項目 | 內容 |
|---|---|
| 研究設計 | 隨機試驗的 IPD meta-analysis（BPLTTC）；PROSPERO CRD42018099283；British Heart Foundation 資助 |
| 族群 | 51 個試驗，357,440 人（介入 169,042、對照 188,398）；依預測 5 年 MACE 風險分十分位（median 12.3%；最低 <4%，最高 >27%） |
| 介入／比較 | 降壓藥 vs placebo、活性對照或常規照護 |
| 終點 | 首次 major CV event（致死或非致死 stroke、IHD，或致死或住院的心衰竭） |
| 結果 | median 追蹤 4.2 年，事件 11.4% vs 13.0%；SBP 每降 5 mmHg HR 0.90（0.88–0.92），各十分位沒有差異。5 年絕對風險降幅：最高十分位 2.6 vs 最低 0.4 個百分點；NNT 38 vs 255 |
| 安全性 | CV／血流動力學事件 12.0 vs 6.5／1000 人年；腎臟事件 3.3 vs 2.2；神經前庭或跌倒相關 19.1 vs 16.6；相對增加不隨風險層級改變 |
| 限制 | 讀到 NEJM 網頁摘要，未讀全文。摘要沒有分開報告 stroke 的效果，也沒有既往中風亞組，**待確認**；跨越數十年、多種藥物的試驗 |
| 分類 | **可能影響實務（一般心血管預防）** |
| 來源 | [NEJM 10.1056/NEJMoa2607848](https://doi.org/10.1056/NEJMoa2607848) · PMID 43084787 · 刊出 2026-11-26（CrossRef；PubMed Entrez 2026-11-25）· Bidel Z, Nazarzadeh M, …, Woodward M, Rahimi K |

### 跨性別與性別多元者的腦血管疾病風險（Neurology）［PubMed 補充］

用 2010–2026 年資料（資料庫名稱摘要沒有寫，**待確認**），以年齡、出生性別、種族、族裔做 1:1 PSM，每組 35,585 人。TGD vs cisgender：any cerebrovascular disease RR 1.28（1.15–1.42）、ischemic stroke RR 1.40（1.18–1.65）、hemorrhagic stroke RR 1.42（1.06–1.89）、TIA RR 1.25（1.00–1.55）、carotid stenosis RR 1.52（1.26–1.83）。GAHT 沒有效果修飾（皆 p>0.05）；高血壓、血脂異常、菸草與物質使用等風險因子也較高。**假說生成**。[10.1212/WNL.0000000000218812](https://doi.org/10.1212/wnl.0000000000218812) · PMID 43112527 · online 2026-11-30

## 九、進行中高優先臨床試驗與方法學追蹤

- **ASTIM（NCT06288659）**：aSAH ICP 監測引導治療的 RCT，已過 primary completion（2026-07-29），結果待發表。
- **ENRICH-AF（NCT03950076）**：ESC 2026 已發表口頭結果，期刊全文待發表。
- **DISTALS（NCT05152524）**：期刊全文仍待發表。
- **AF 合併 ICH 進行中試驗（依 ESO 部落格）**：ASPIRE（apixaban vs aspirin）、CLEARANCE、STROKECLOSE、A3ICH（LAAO）。
- **方法學**：Kumar S「What We Prescribe and What Our Patients Receive: Intention-to-Treat and Real-World Effectiveness」（Stroke，10.1161/STROKEAHA.126.058013，PMID 43071791），是 W48 已分析 ITT 方法學綜述（PMID 43055107）的相關評論，沒有摘要，未讀內文。

## 十、台灣臨床情境備註

- Minor stroke：JAMA Neurol NMA 支持台灣多數中心「non-disabling minor stroke → DAPT」的做法。但 disabling minor stroke 與 minor stroke 合併 LVO 仍應個別評估（摘要沒有分層，待全文確認）。
- Cilostazol：台灣常用於高出血風險或 lacunar／SVD 病人；本週 SR 支持長期使用。副作用導致的停藥應納入衛教；健保給付條件待確認。
- AF 合併 ICH：ENRICH-AF 中性加上 lobar ICH 的安全性疑慮，台灣 CAA 相關 lobar ICH 病人重啟抗凝要更謹慎；LAAO 的可近性與給付待確認。
- 高齡 IVT：HFRS 能用健保或 HIS 診斷碼自動計算，可用於出院照護規劃，但不能作為拒絕 IVT 的依據。
- 2050 負擔：AHA 是美國模型；台灣的高齡化速度更快，類似推估要以本土資料（例如台灣中風登錄、健保資料庫）另做，本次未查證。

## 十一、本週 Key Takeaways

1. Minor stroke：IVT 沒有比 DAPT 好（OR 0.89），sICH 約 5.5 倍、死亡約 1.7 倍。
2. Cilostazol 長期次級預防：ischemic stroke OR 0.75、hemorrhagic stroke OR 0.46。
3. 降壓的相對效益在低風險族群也一樣（每 5 mmHg HR 0.90），絕對效益看基線風險。
4. ICH 使用 ACE-I 的關聯（OR 0.69）只是假說，不應據此改藥。
5. AF 合併 ICH 是否抗凝仍未定，ENRICH-AF 全文是下一個關鍵。

## 十二、蜥蜴LLM 點評（分類；研究設計不等於證據確定性）

| 項目 | 分類 | 一句話 |
|---|---|---|
| Minor stroke NMA（JAMA Neurol） | 可能影響實務（強化現行做法） | DAPT 為預設 |
| Cilostazol SR（IJS） | 依情境而定 | lacunar／SVD、出血風險顧慮 |
| BPLTTC（NEJM） | 可能影響實務（一般預防） | 低風險也有相對效益 |
| ACE-I vs ARB in ICH（ESJ） | 假說生成 | 干擾因子大 |
| AHA 2050 statement | 依情境而定 | 衛生政策 |
| HFRS 與 IVT 後死亡 | 依情境而定 | 預後用，不用於分流 |
| AF-ICH 抗凝 MA（Neurocrit Care） | 假說生成 | 沒有納入 ENRICH-AF |
| BGC in DMVO（JNIS） | 假說生成 | 不支持常規使用 |
| 兩點 BP 下降（SVIN） | 假說生成 | 稀疏的血壓紀錄不夠 |
| MSU VLSM（SVIN） | 假說生成 | 到院前辨識 |
| AVM 手術 vs 血管內、PSCI、TGD | 依情境而定／假說生成 | — |

本節分類是作者依摘要判斷，沒有呼叫 OpenEvidence。

## 十三、媒體動態

| 來源 | 標題 | 日期 | 處理 |
|---|---|---|---|
| NeurologyLive | Lesion-Symptom Patterns Differ Between Mobile Stroke Unit, EMS Cases | 2026-11-25 | 第七節（SVIN 1083） |
| NeurologyLive | DISTALS: First Positive Device Trial for Distal Vessel Occlusion Stroke | 2026-11-25（W48 已列） | 短片，無新資料 |
| NeurologyLive | Clinical Forum Examines Role of Factor XI Inhibition in Stroke Care | 2026-11-27 | 論壇紀要，剔除（W47 已分析核准） |
| NeurologyLive | 2-Point Blood Pressure Decline Fails to Predict Thrombectomy Outcomes | 2026-11-23 | 第二節（SVIN 1115） |
| Medscape | Frailty Score Before Thrombolysis Linked to 1-Year Mortality | 2026-11-27 | 第一節（BMC Neurol） |
| Medscape | Migraine Plus Smoking Tied to Higher Risk for Premature Stroke and Death in Women | 2026-11-23 | W48 已分析（PMID 43050638），剔除 |
| AHA | Number of U.S. adults living with stroke projected to double…／Forecasting…（含 Hub 頁） | 2026-11-23 | 第八節 |
| AHA | Pioneer Valley Stroke & Aphasia Support Group | 2026-11-29 | 支持團體，剔除 |
| ESO | Anticoagulation After ICH in Atrial Fibrillation | 2026-11-27 | 教育部落格，第四節背景（已核對原始數字） |
| Healio | — | — | repo 本週未取得 |

---

## 文獻速報 — 按期刊分組（星等＝臨床閱讀優先度，不是證據確定性）

### JAMA Neurology

★★★ **Comparative Efficacy of Antiplatelet and Thrombolytic Therapies for Acute Minor Ischemic Stroke: A Network Meta-Analysis（Abdelmalak S, van der Ende NAM, Kennedy J, Lorenzetti D, Bath PM, Dippel DWJ, Coutts SB, Hill MD）**。理由：直接回答急診最常見的「minor stroke 要不要打 IVT」。

【摘要譯文，取自 PubMed 摘要，非全文】重要性：minor ischemic stroke 的最佳治療策略仍不確定，特別是近期靜脈血栓溶解藥的 RCT 並未發現優於 dual antiplatelet therapy 的證據。目的：比較靜脈血栓溶解藥、DAPT 與 single antiplatelet therapy 在 minor ischemic stroke 病人的療效與安全性。資料來源：檢索 MEDLINE、Embase 與 CENTRAL，期間 1966 年至 2026 年 4 月 1 日；資料分析期間為 2026 年 4 月 1 日至 4 月 25 日。研究選擇：由 2 位獨立審查者篩選至少有一組為 SAPT、DAPT 或靜脈血栓溶解藥的急性缺血性中風或 TIA 隨機臨床試驗。NIHSS ≤5 的試驗直接納入；收案族群較廣的試驗則取亞組資料。2 位審查者獨立完成標題與摘要篩選，全文審查以共識決定。資料萃取與綜合：進行 fixed-effects bayesian network meta-analysis，接著以 fixed-effects reference prediction model 納入單臂資料，以整合雙臂試驗之外的證據。主要結果與測量：主要療效終點為 90 天優良功能結果（mRS 0–1）；次要療效終點為復發中風；安全性終點包括 sICH 與全因死亡。研究假說與結果在資料萃取與分析前預先設定。結果：1,092 篇研究中有 108 篇（9.9%）初步符合，最終納入 20 個試驗、49,400 位病人。靜脈血栓溶解藥與 DAPT 在優良功能結果上沒有差異（reference prediction：OR 0.89；95% CrI 0.75–1.04）。靜脈血栓溶解藥與 sICH 風險增加（OR 5.48；95% CrI 1.93–13.38）及死亡增加（OR 1.74；95% CrI 1.08–2.68）相關。所有結果中，DAPT 的 SUCRA 排名都最高。結論與意義：依此 network meta-analysis，對急性 minor ischemic stroke 病人，DAPT 在優良臨床結果與傷害之間提供最佳平衡。

https://doi.org/10.1001/jamaneurol.2026.4573 · PMID 43111812

### International Journal of Stroke

★★★ **Cilostazol for Secondary Prevention of Stroke and Cognitive Decline: An Updated Systematic Review（Shi Y, Eskandaripour M, Bath PM, Wardlaw J）**。理由：亞洲常用藥物的最新綜整，hemorrhagic stroke 降低的訊號一致，和台灣處方實務直接相關。

【摘要譯文，取自 PubMed 摘要，非全文】背景：cilostazol 可能有益於中風次級預防與腦小血管疾病（SVD）。它在預防復發中風與認知退化（特別是 lacunar stroke 後）的證據仍有限，但持續累積中。目的：更新先前的系統性回顧，評估 cilostazol 對中風後長期結果或認知退化的影響。回顧摘要：計畫書登錄於 PROSPERO，依 PRISMA 進行。檢索 MEDLINE 與 EMBASE（2019 年 1 月至 2026 年 8 月），找出在中風、SVD 或認知障礙成人中使用 cilostazol（單用或併用其他抗血小板藥）的 RCT；並交叉核對先前的檢索（1990–2019）及人工查核其他來源。在可行時合併先前回顧的資料進行 meta-analysis 與敏感度分析。2019 年後找到 21 篇文獻，包括 14 個新 RCT，與先前 20 個試驗合併，共 34 個 RCT（n=16,740）。Cilostazol 降低 recurrent ischemic stroke（OR 0.75［95% CI 0.65–0.87］）、hemorrhagic stroke（OR 0.46［0.33–0.66］）、all stroke（OR 0.68［0.59–0.77］）、major cardiovascular event（OR 0.71［0.61–0.82］）、dependency（OR 0.86［0.73–0.99］）與 depression（OR 0.33［0.20–0.53］），情緒分數有不顯著的改善趨勢。缺血性中風的降低在慢性期長期試驗與 lacunar stroke ≥40% 的試驗中最一致，但 meta-regression 中的關聯弱，校正對照組抗血小板方案後進一步減弱。報告認知功能的試驗少且方法不一致，對認知分數沒有明確效果。Cilostazol 增加頭痛、心悸、腹瀉、頭暈及心搏過速或心律不整。結論：cilostazol 用於長期中風次級預防（包括 lacunar stroke 後）看來有效且安全；它對認知與情緒的效果需要更多隨機試驗確認。

https://doi.org/10.1177/17474930261513878 · PMID 43099291

### New England Journal of Medicine［PubMed 補充］

★★ **Blood-Pressure–Lowering Treatment across the Cardiovascular Risk Spectrum（Bidel Z, Nazarzadeh M, …, Rahimi K；BPLTTC）**。理由：中風預防門診最常見的「低風險者要不要積極降壓」問題，IPD 層級證據。中風專屬結果待全文確認，所以給 2 星。

【摘要譯文，取自 NEJM 網頁摘要，非全文】背景：降壓治療可降低高風險者的心血管事件風險，但此效益是否延伸到風險較低者仍不清楚。方法：我們對比較降壓治療（介入）與 placebo、活性對照或常規照護（對照）的隨機試驗進行個別參與者資料 meta-analysis。主要結果為首次發生的 major cardiovascular event（致死或非致死中風、致死或非致死缺血性心臟病，或導致死亡或住院的心衰竭；複合結果）。安全性在比較降壓治療與 placebo 或常規照護的試驗中評估，依三個預設複合結果：心血管或血流動力學事件（心悸、心搏過緩或低血壓）、腎臟不良事件，以及神經前庭或跌倒相關事件。參與者依預測 5 年 major cardiovascular event 風險分為十分位（median 12.3%；最低十分位 <4%；最高十分位 >27%）。結果：納入 51 個試驗、357,440 位參與者（介入組 169,042、對照組 188,398）。median 追蹤 4.2 年，介入組 19,202 人（11.4%）、對照組 24,398 人（13.0%）發生 major cardiovascular event。收縮壓每降 5 mmHg，major cardiovascular event 的整體估計 HR 為 0.90（95% CI 0.88–0.92），各十分位之間沒有變異的證據。5 年累積風險的絕對降幅，最高十分位大於最低十分位（2.6 vs 0.4 個百分點）；5 年內預防 1 次事件的 NNT，最高十分位低於最低十分位（38 vs 255）。心血管或血流動力學事件發生率為介入組 12.0／1000 人年、對照組 6.5／1000 人年；腎臟不良事件分別為 3.3 與 2.2；神經前庭或跌倒相關事件分別為 19.1 與 16.6。與 placebo 或常規照護相比，各安全性事件風險的相對增加不隨十分位而改變。結論：降壓與整個風險光譜（包括預測 5 年風險 <4%）的 major cardiovascular event 風險下降相關。（British Heart Foundation 資助；PROSPERO CRD42018099283）

https://doi.org/10.1056/NEJMoa2607848 · PMID 43084787

### Stroke

★★ **Forecasting the Burden and Cost of Stroke in the United States: Projections by Sociodemographic Groups Through 2050: A Scientific Statement From the AHA（Aparicio HJ 等）**。理由：衛生政策與資源規劃的參考，對台灣高齡化有類比價值。

【摘要譯文，取自 PubMed 摘要，非全文】背景：預期美國中風負擔到 2050 年將增加，因此需要依年齡、性別、種族、族裔、教育程度、收入與健康保險狀態預測負擔。方法：我們以 NHANES（2015 年 1 月至 2020 年 3 月）與 MEPS（2015–2019）資料估計近年中風盛行率與成本趨勢，再考量人口社會人口學變化，推估到 2050 年的盛行率與成本；也依年齡、性別、種族與族裔分層推估盛行率。結果：我們估計到 2050 年，約 1.48 億男性中將有 >900 萬人（6.1%）、約 1.54 億女性中將有 >1,040 萬人（6.7%）受中風影響。盛行率在 Black、American Indian/Alaska Native 與多種族成人最高，>80 歲者達 25% 至 30%，同齡 White 成人為 16%。最大的相對增加將發生在 Hispanic 與 Asian Americans，依年齡不同，絕對人數增加 2 至 6 倍。教育或收入較低及無健康保險者的盛行率仍會偏高；但高中與大學畢業者、中高收入者的絕對人數約增加一倍，成本增加 5 至 8 倍。經通膨調整後，45 至 64 歲者的年度中風照護成本將增加 5 倍，達 1,420 億美元。20 至 44 歲年輕成人，以及 Hispanic、American Indian/Alaska Native 與多種族族群的成本增幅將 >1000%。結論：預估到 2050 年中風負擔的驚人上升，將不均等地影響各社會人口群體。迫切需要跨年齡層預防與治療中風、減緩擴大中的醫療差距並降低成本的計畫與政策。

https://doi.org/10.1161/STR.0000000000000539 · PMID 43070175

★★ **Predictors of Recovery From Aphasia After Stroke（Wilson SM, Price CJ, Billot A, Bonilha L 等）**。理由：復健與醫病溝通實用的整合架構。

【摘要譯文，取自 PubMed 摘要（綜述摘要），非全文】預測中風後失語症的恢復很困難，卻不可或缺。準確的預後能讓中風存活者與家屬建立合理期待並做出知情決定，讓臨床人員規劃復健，也能引導介入方式的開發與實施。本綜述整合失語恢復預測因子的現有證據，把多樣的生物、行為、環境與時間決定因素整合成一個統一的概念架構，圍繞 3 個基本決定因素：語言網絡的完整性、其餘腦區的神經可塑性，以及時間的推移。病灶位置與範圍是強力預測因子，可解釋超過一半的失語結果變異；但其他交互作用因素也造成恢復軌跡的異質性，包括語言網絡組織的個體差異與 diaschisis 的影響。神經可塑性的潛能取決於殘存組織的腦健康與功能，而能否實現則關鍵地取決於語言的實際使用；密集語言治療、社會參與與支持性的溝通環境可以促進語言使用。恢復遵循可預測的減速時間進程：早期快速進步主要來自再灌流及支持語言的腦區功能障礙緩解，長期則來自神經可塑性變化帶來的小幅但有意義的進步。此架構提供理解失語恢復、開發臨床預測工具與找出可改變因素以優化結果的實用啟發。

https://doi.org/10.1161/STROKEAHA.126.055602 · PMID 43075751

★★ **Controversies in Stroke: Should We Thrombolyze Patients With Hemorrhagic Brain Imaging Markers of CAA?（Sellimi A, Puy L, Lebeau R, Greenberg SM, Werring DJ）**。理由：IVT 前 MRI 發現 CMB 或 cSS 時的實際兩難。摘要與內文本次**取不到**（PubMed 沒有摘要），不提供譯文。https://doi.org/10.1161/STROKEAHA.126.053517 · PMID 43071789

★ Molecular Architecture of Noncoding RNA Networks in Stroke（Vemuganti R, Mehta SL）：基礎機轉綜述，沒有臨床數據。10.1161/STROKEAHA.126.055626 · PMID 43071793

★ Scientific Statements in Action: Clinical Application of Brain Health Over the Lifespan（Haslett JJ 等）：沒有摘要。10.1161/STROKEAHA.126.056590 · PMID 43071792

★ Choose Right for Left Hemispheric ICH…（Stockbridge MD, Keser Z）：社論，沒有數據。10.1161/STROKEAHA.126.057872 · PMID 43071786

★ What We Prescribe and What Our Patients Receive: ITT and Real-World Effectiveness（Kumar S）：評論，沒有數據。10.1161/STROKEAHA.126.058013 · PMID 43071791

★ 影像病例三篇（沒有摘要）：Disappearing Ruptured Aneurysm（10.1161/STROKEAHA.126.057718，PMID 43071787）；Bilateral Extracranial ICA Duplication（10.1161/STROKEAHA.126.057756，PMID 43071788）；MCA Dissection on Photon-Counting CTA（10.1161/STROKEAHA.126.057099，PMID 43071785）。

### European Stroke Journal

★★ **ACE-Is, but not ARBs, are associated with improved outcomes after acute ICH（Paterson A, Ren X, Hedley F, Allan SM, Wang X, Anderson CS, Kasher PR, Parry-Jones AR）**。理由：ICH 降壓藥選擇是常見問題；但只屬假說生成。

【摘要譯文，取自 PubMed 摘要，非全文】前言：我們先前在斑馬魚 ICH 模型中發現 ACE-I 可能有神經保護作用，並在 INTERACT2 的次分析中證實 ACE-I 使用與較佳結果相關。Scandinavian Candesartan Acute Stroke Trial 則發現 ARB candesartan 與不利的 mRS 偏移相關。我們以合併的試驗資料檢視 ARB 與 ACE-I 使用和功能結果的關聯。病人與方法：對合併的 INTERACT1 與 INTERACT2 資料做次分析，依口服降壓藥使用將參與者分類。主要結果為 90 天死亡或依賴（mRS 3–6）。multiple logistic regression 納入降壓藥類別與試驗治療組（intensive vs guideline 血壓目標）的交互作用。結果：2,896 位病人中，304 人用 ARB、1,332 人用 ACE-I、676 人用其他降壓藥、584 人未用降壓藥。與未用降壓藥相比，ACE-I 使用與較低的死亡或依賴 odds 相關（OR 0.69；95% CI 0.51–0.94；P=.018）。ARB 使用沒有相同的關聯。降壓策略與降壓藥之間有顯著交互作用。討論：ACE-I 可能有超越血流動力學控制的類別特異作用，例如調節次發性腦損傷；推測機轉包括粒線體功能與 angiotensin-II 表現，需要進一步研究。結論：在全體世代中，ICH 後使用 ACE-I 與 90 天死亡或依賴的 odds 較低相關；ARB 使用與此結果沒有顯著關聯。降壓藥與血壓目標治療組之間有交互作用，但屬探索性，應謹慎解讀。這些發現需要進一步的機轉研究，以及比較 ICH 降壓藥類別的前瞻性試驗。

https://doi.org/10.1093/esj/aakag146 · PMID 43097528

★★ **Death and stroke after neurosurgery or endovascular treatment of ruptured brain AVMs: a multicentre cohort study（Konya B, Wendrich AC, …）**［PubMed 補充］。理由：破裂 AVM 治療選擇的當代風險數據，可用於知情同意。

【摘要譯文，取自 PubMed 摘要，非全文】前言：指引建議多數破裂腦 AVM 病人接受治療，但大型世代中治療風險與結果的當代資料有限。病人與方法：在荷蘭 5 家大學醫學中心進行多中心回溯性世代研究，納入 2012–2021 年接受神經外科或血管內治療的破裂腦 AVM 成人。共同主要結果為：(1) 治療後 7 天內 periprocedural 死亡或中風的複合；(2) 從首次治療到最後一次治療後 90 天的死亡或中風複合。次要結果為 AVM 完全閉塞。結果：264 位病人中，147 人接受神經外科、117 人接受血管內治療。神經外科後 periprocedural 死亡或中風 17 人（11.6%），血管內治療 35 人（29.9%）。90 天時死亡或中風分別為 18 人（12.2%）與 37 人（31.6%），含 periprocedural 事件。完全閉塞在神經外科為 131 人（89.1%），血管內治療為 87 人（74.4%）。討論：多數併發症發生在 periprocedural 期間。血管內治療較高的事件率應謹慎解讀，因為治療分派非隨機，且此組 AVM 特徵較不利。這些發現支持權衡手術風險、閉塞成功率與再出血風險的個別化治療決策。結論：神經外科治療的 periprocedural 死亡或中風率為 11.6%、完全閉塞 89.1%；血管內治療分別為 29.9% 與 74.4%。

https://doi.org/10.1093/esj/aakag152 · PMID 43111239

★★ **Pre-existing and new-onset cognitive impairment after stroke（Cova I, Mele F, Scopelliti G 等）**［PubMed 補充］。理由：區分中風前已有與新發的認知障礙，影響出院衛教與失智評估。

【摘要譯文，取自 PubMed 摘要，非全文】前言：中風後認知障礙（PSCI）常見，但部分病人在中風發作時已有認知障礙（pre-SCI）。我們希望把新發 PSCI 與 pre-SCI 區分開來，並探討急性期與這兩種狀況相關的臨床與神經影像因素。病人與方法：缺血性或出血性中風或 TIA 病人在住院後 6 個月接受完整神經心理評估。依急性期 IQCODE 分數，將認知障礙病人分為 pre-SCI（IQCODE >3.3）與新發 PSCI（IQCODE ≤3.3），以單變項與多變項模型分析組間差異。結果：基線收案 966 人中，638 人（66%）失訪或無法評估（148 人在追蹤前死亡、91 人入住機構、399 人因其他原因未接受追蹤評估）。6 個月時評估的 328 人（平均 73.6±11.5 歲；女性 39.9%）中，107 人（32.6%）認知正常、221 人（67.4%）認知障礙；80 人（24.4%）為 pre-SCI，141 人（43.0%）為新發 PSCI。較低的校正 MoCA 分數（OR 0.770；95% CI 0.692–0.858）與較大年齡（OR 1.039；95% CI 1.008–1.070）與新發 PSCI 獨立相關。與新發 PSCI 相比，pre-SCI 病人的全腦皮質萎縮較重（global cortical atrophy scale；OR 1.150；95% CI 1.081–1.234），中風前 IADL 較差（OR 2.132；95% CI 1.339–3.395）。討論：中風存活者常有認知障礙，其中三分之二為新發 PSCI。急性期認知篩檢可找出新發 PSCI 的高風險病人，而 pre-SCI 的特徵是較多病前失能與皮質萎縮。選擇性失訪可能使有認知或功能障礙的病人代表性不足。結論：區分 pre-SCI 與新發 PSCI 可能改善中風病人照護，並有助於設計以認知結果為目標的試驗。

https://doi.org/10.1093/esj/aakag154 · PMID 43111238

★ ASTIM 試驗計畫書（aSAH ICP 監測引導，n=372，主要終點 3 個月 mRS 0–2），沒有結果。10.1093/esj/aakag153 · PMID 43111237 · NCT06288659

★ ESO SAH 指引與 ISAT 資料爭議（通訊、評論與回應三篇，沒有數據）。10.1093/esj/aakag148（PMID 43111234）、10.1093/esj/aakag150（PMID 43111235）、10.1093/esj/aakag151（PMID 43111236）

### Journal of NeuroInterventional Surgery

★★ **Angiographic and clinical outcomes of EVT of distal vessel occlusion using a balloon guide catheter（Gautam D, …, Grandhi R）**。理由：DMVO 取栓技術選擇，和 DISTALS 時代的器材策略相關。

【摘要譯文，取自 JNIS 期刊頁摘要，非全文】背景：EVT 中使用 balloon guide catheter（BGC）在近端大血管閉塞中風已有確立地位，但在 distal medium-vessel occlusion（DMVO）的角色仍不確定。我們比較 DMVO 使用與不使用 BGC 的 EVT 結果。方法：從多機構回溯性世代（2018–2024）找出 245 位接受前循環 DMVO（M2、M3 或 ACA 閉塞）EVT 的病人，依是否使用 BGC 分層（BGC n=58 vs 非 BGC n=187）。主要結果為 90 天良好結果（mRS 0–2）；次要結果包括 first-pass effect（FPE）、modified FPE、successful reperfusion（mTICI ≥2B 與 ≥2C），以及出院與 30 天 mRS 0–2。因基線有差異，進行 1:1 nearest-neighbor propensity score 配對的敏感度分析（每組 58 人），配對變項為入院 NIHSS、年齡、全身麻醉、LKW 到穿刺時間、高血壓與 IVT。結果：使用 BGC 的病人入院 NIHSS 較低（P=0.027）、全身麻醉較少（P=0.005）、LKW 到穿刺時間較長（P=0.001）。BGC 與非 BGC 組的血管攝影與臨床結果相近：FPE（P=0.739）、successful reperfusion（P=0.401）、90 天良好結果（P=0.609）。多變項分析中 BGC 使用不是任何結果的獨立預測因子；入院 NIHSS 是功能結果的主要獨立預測因子。敏感度分析證實這些發現（每組 58 人；C-statistic 0.70；配對後標準化平均差均 <0.11）。結論：BGC 使用與較佳的血管攝影或臨床結果沒有獨立關聯。前瞻性隨機資料或可釐清 BGC 在 DMVO 取栓中的角色。

https://doi.org/10.1136/jnis-2026-026389 · PMID 43073052

### Neurology［PubMed 補充］

★★ **Cerebrovascular Disease and Risk Factors Among Transgender and Gender-Diverse Individuals（Balshi A, Thompson HR, …, Montgomery M）**。理由：較少被研究的族群，風險因子管理有實務意義。

【摘要譯文，取自 PubMed 摘要，非全文】目的：跨性別與性別多元（TGD）者面臨不成比例的負面健康結果，但此族群的腦血管疾病風險不清楚。我們評估 TGD 者與 cisgender 者相比，是否有較高的腦血管疾病及相應風險因子風險。方法：使用 2010–2026 年資料，依年齡、出生指定性別、種族與族裔，將 TGD 與 cisgender 個體做 1:1 propensity score 配對。以 RR 與 95% CI 比較配對世代，並評估性別肯定荷爾蒙治療（GAHT）的效果修飾。結果：與 cisgender 個體相比，TGD 個體（每組 n=35,585）的任何腦血管疾病風險較高（RR 1.28，95% CI 1.15–1.42），ischemic stroke（RR 1.40，1.18–1.65）、hemorrhagic stroke（RR 1.42，1.06–1.89）、TIA（RR 1.25，1.00–1.55）與頸動脈狹窄（RR 1.52，1.26–1.83）亦然。TGD 個體的相應風險因子風險也顯著較高（包括高血壓、血脂異常、菸草與物質使用、第二型糖尿病、過重或肥胖及感染）。所有結果都未觀察到 GAHT 的效果修飾（皆 p>0.05）。討論：TGD 個體有較高的腦血管疾病及相關風險因子風險，且無法以 GAHT 解釋。需要更多縱向研究進一步評估這些差異風險。

https://doi.org/10.1212/WNL.0000000000218812 · PMID 43112527

★ Amyloid × WMH 與認知退化的階段依賴關聯（Li Y 等）：認知正常者交互作用 β=-0.042（-0.068 至 -0.016）。10.1212/WNL.0000000000218823 · PMID 43077653

### 其他期刊

★★ **Hospital frailty risk score and one-year mortality after IVT in older patients with AIS（Schnieder M, Gabriel V, Hesse A, Bähr M, Liman J, von Arnim CAF；BMC Neurology）**。理由：高齡 IVT 病人的預後溝通；online 2026-11-21，略早於涵蓋期間。

【摘要譯文，取自 PubMed 摘要，非全文】背景：frailty 是一種多器官系統功能下降的臨床症候群，也與缺血性中風後較高的短期死亡率相關。但 frailty 對急性缺血性中風功能結果的影響仍不確定。本研究探討接受靜脈血栓溶解的中風病人中，frailty 與一年死亡率的關聯。方法：在這項單中心回溯性世代研究中，我們為 2014 至 2019 年所有接受靜脈血栓溶解、年齡超過 65 歲的缺血性中風病人計算 Hospital Frailty Risk Score（HFRS）。以 Kaplan-Meier 分析與 Cox regression 評估 frailty 對一年死亡率的影響。結果：共納入 423 位病人，其中 360 人（85.2%）frailty 風險低（HFRS <5），63 人（14.9%）frailty 風險增加（HFRS ≥5）。有 frailty 風險者的出院 NIHSS 較高（3［IQR 1–6］vs 4［IQR 2–9］）。一年死亡率分別為 20.6% 與 34.9%（log-rank p=0.016）。在校正年齡、性別、Charlson Comorbidity Index、入院 NIHSS 與 ASPECTS 的多變項 Cox regression 中，HFRS 每增加 1 分與一年死亡風險較高相關（HR 1.085［95% CI 1.015–1.160］，p=0.017）。把 HFRS 加入基線臨床模型可改善模型適配（likelihood ratio test，p=0.028）。結論：在接受靜脈血栓溶解的 ≥65 歲急性缺血性中風病人中，以行政資料衍生的 HFRS 較高，與一年死亡風險較高獨立相關。這些發現支持進一步評估 HFRS 作為實用的預後指標，但不應被解讀為拒絕再灌流治療的證據。

https://doi.org/10.1186/s12883-026-05617-7 · PMID 43067664

★★ **Efficacy and Safety of OAC for AF after ICH: Systematic Review and Frequentist-Bayesian Meta-Analysis（Cheng X, Zhang Y, Wang P, He J 等；Neurocritical Care）**［PubMed 補充］。理由：AF 合併 ICH 的熱門問題，但沒有納入 ENRICH-AF。

【摘要譯文，取自 PubMed 摘要，非全文】背景：心房顫動是缺血性中風的主要原因，常以口服抗凝預防中風。但自發性 ICH 後的 AF 病人使用口服抗凝，因復發出血風險增加而成為治療兩難。本研究旨在更新此高風險族群口服抗凝療效與安全性的證據。方法：檢索 Cochrane CENTRAL、MEDLINE 與 Embase（自建庫至 2026 年 4 月 30 日），找出比較自發性 ICH 後 AF 成人開始口服抗凝與不抗凝的隨機對照試驗。使用 frequentist、bayesian 與 trial sequential 分析。主要結果為 major adverse cardiovascular events。結果：共納入 5 個 RCT、733 位參與者。frequentist meta-analysis 顯示，與不抗凝相比，口服抗凝與較低的 MACE 風險相關（RR 0.59；95% CI 0.37–0.94；I²=24%）。bayesian meta-analysis 在不同先驗分布與異質性假設下大致偏向口服抗凝，10 種情境中有 6 種 RR<0.8 的機率超過 90%。結論：AF 病人在 ICH 後開始口服抗凝，與不抗凝相比，MACE 風險較低。

https://doi.org/10.1007/s12028-026-02717-7 · PMID 43073627

★ ANGEL-ACT：EVT 後 24 小時內抗栓治療的模式與干擾（Clin Neuroradiol），90 天死亡 RR 0.69（0.54–0.91），作者認為可能完全被干擾因子解釋。10.1007/s00062-026-01741-6 · PMID 43076935

★ CATIS-2 依嚴重度的次分析：主要終點 minor stroke OR 1.32（0.95–1.82）、中重度 OR 1.24（0.97–1.58），交互作用 p=0.74。10.1002/cns.71274 · PMID 43079758 · NCT03479554

★ INSPIRES 事後分析：stress hyperglycemia 與 recurrent stroke 相關（HR 1.50，1.09–2.08）。10.1002/cns.71292 · PMID 43104832

★ The CAMS–Lancet Commission on reducing the burden of stroke in China（Xu W, Wang G 等；Lancet，2026-11-27 入 PubMed）：PubMed 沒有摘要；第三方索引標為 Comment，性質與內容**待確認**。10.1016/S0140-6736(26)02258-0 · PMID 43103412

### 會議摘要（SVIN 2026，Stroke: Vascular and Interventional Neurology 增刊）

★★ **Post-Thrombectomy Lesion Symptom Mapping Differs Between MSU and EMS Activation（Boghra N, Deng N, McKinnon E, Blumen HM, Matthew J, Nadkarni NA；Abstract 1083）**。理由：到院前辨識與 MSU 調度的新角度；屬會議摘要。

【摘要譯文，取自 AHA Journals 會議摘要頁（完整摘要），非全文】背景：Stony Brook University 營運 mobile stroke unit（MSU）系統，當目擊者或 EMS 辨識出類中風症狀時，能快速評估 Suffolk County 各地的病人。目前不清楚經 MSU 與 EMS 啟動的病人，其症狀背後的解剖模式是否不同。病灶－症狀對應可找出與缺血性中風後特定神經缺損相關的腦區。我們假設 BE FAST 中風症狀辨識模型中的症狀，對 MSU 啟動比對 EMS 更容易辨識。方法：回溯分析 2019–2020 年在 MSU 營運時段內、經 MSU（n=50）或 EMS（n=49）送達並接受 EVT 的 99 位 LVO 成人病人。取栓後 DWI 以人工分割並經神經科醫師確認，病灶標準化到 MNI 空間，以 VLSM 與初始 NIHSS 子項做關聯分析。facial palsy、arm weakness 與 aphasia 是 BE FAST 模型中預設的主要症狀。結果已校正人口學與共病特徵。結果：兩組在人口學、共病、中風病因、中風體積或功能結果上沒有顯著差異。MSU 病人只有 aphasia 的 VLSM 找到顯著 cluster，最大 cluster 有 12,375 voxels，位於左大腦白質（peak t=4.84）。EMS 病人只有初始對側上肢無力的 VLSM 找到顯著 cluster，最大有 16,909 voxels，位於右大腦白質（peak t=4.45）。其他 NIHSS 子項在 VLSM 上沒有因送醫方式而不同。結論：VLSM 顯示不同送醫途徑有不同的解剖模式，提示失語表現可能較容易被辨識並觸發 MSU 啟動，而上肢無力可能較廣泛地經 EMS 途徑被辨識，突顯到院前辨識適合取栓中風時的症狀特異差異。

https://doi.org/10.1161/svi270000_1083

★★ **Two-Point Blood Pressure Decline in Mechanical Thrombectomy（Bartkevitch Rodrigues P, Wahood W, Rodriguez-Calienes A 等，Yavagal DR 團隊；Abstract 1115）**。理由：術中血壓管理是每天會遇到的問題。原始會議摘要本次**取不到**（AHA 頁面擷取逾時），不提供摘要譯文；數據見第二節，取自 NeurologyLive 報導。[NeurologyLive](https://www.neurologylive.com/view/2-point-blood-pressure-decline-fails-predict-thrombectomy-outcomes)

## 剔除與未納入

- AHA「Pioneer Valley Stroke & Aphasia Support Group」：支持團體資訊，沒有研究結果。
- IJS「Author Index」（10.1177/17474930261505183）：索引頁。
- IJS「Abstracts from the 21st UK Stroke Forum Conference, 2-4 December 2026」（10.1177/17474930261489418，PMID 43069599）：會議摘要合集，沒有逐篇評估（會議 12/2–4 才舉行）。
- Stroke「December 2026 Stroke Highlights」（10.1161/strokeaha.126.058755）：期刊導讀，PubMed 未收錄，沒有研究結果。
- AHA「Hub – Forecasting the Burden…」：與 AHA 2050 科學聲明重複。
- NeurologyLive「Clinical Forum Examines Role of Factor XI Inhibition」：論壇紀要；asundexian 核准與 OCEANIC-STROKE 已於 W47 分析（10.1056/NEJMoa2513880，PMID 41985132，NCT05686070）。
- Medscape「Migraine Plus Smoking…」：W48 已分析（10.1212/WNL.0000000000218752，PMID 43050638），沒有新數據。
- NeurologyLive DISTALS 短片：W48 已列背景，本週沒有新資料。
- PROTECT-MT HRQoL 次分析（J Patient Rep Outcomes，10.1186/s41687-026-01191-1，PMID 43077183）：online 2026-08-31，不在涵蓋期間（只是 PubMed Entrez 日期落在本週）。
- PubMed 同期其他非腦血管主題（MS、Tourette DBS、FSHD、PD 等）不納入。PubMed 補搜出的大量低影響力復健、針灸、VR 小型 RCT 與 MA 沒有逐篇評估。
- 和 W45–W48 去重：本週收錄的 DOI 都沒有在前幾週分析檔出現過；W48 的 ITT 綜述（PMID 43055107）與身體活動研究（PMID 43055118）在本週 PubMed 結果中再次出現（Entrez 日期 11-19），已剔除。

## 查證限制與失敗

- JAMA Neurology、AHA Journals（Stroke 全文與 SVIN Abstract 1115）、Lancet 原頁：curl 遇到 Cloudflare 驗證，WebFetch 逾時。JAMA Neurol 與 Stroke 文章只讀 PubMed 摘要；SVIN 1115 只讀 NeurologyLive 報導；Lancet CAMS Commission 沒有讀到任何內文。
- JNIS BGC 文章：讀到期刊頁摘要（全文需訂閱）。
- Stroke 的 CAA 溶栓辯論、左側 ICH 社論、ITT 評論、brain health 文章，以及 ESJ SAH 指引通訊：都沒有摘要，內文未讀。
- ENRICH-AF：只讀 ESC 新聞稿與 ESO 部落格，沒有期刊全文。
- 所有台灣健保給付條件本次都沒有查證（標為待確認）。

## 來源與版本

- Repo：t0mst0ne/stroke-uptodate（main）
- 週報路徑：reports/2026-W49.md
- Blob SHA：937cfbb4716fcda00de3f9282c7c251e8983c2e5
- 生成日期：2026-11-30｜涵蓋期間：2026-11-23 至 2026-11-30
- 去重依據：reports/2026-W48-analysis-zh.md、2026-W47-analysis-zh.md、2026-W46-analysis-zh.md、2026-W45-analysis-zh.md
- 驗證方式：PubMed E-utilities（esearch、esummary、efetch；DOI 查詢與 2026/11/23–11/30 Entrez 日期補搜）、CrossRef API（online 日期）、Europe PMC、ClinicalTrials.gov API v2（NCT06288659）、JNIS 期刊頁、NEJM 網頁摘要、AHA Journals SVIN 會議摘要頁（1083）、AHA 新聞室、ESC 新聞稿、ESO 官網、NeurologyLive、Medscape
- 查核時間：2026-12-01 08:50–09:10（台北時間）

**免責聲明**：本文只供文獻閱讀與教育參考，不是個別病人處方，也不是急性決策工具。臨床決策請依最新指引、院內流程與病人個別狀況判斷。
