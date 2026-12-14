# MIT CEE Core — 核心課程深度導讀（Course 1-ENG）

> **定位**：這不是一張選課清單，而是一張「如何用兩至三年，把自己訓練成哪一種工程師」的決策地圖。
> MIT 土木與環境工程（Civil and Environmental Engineering, CEE）本科的核心階段要求每位學生在三條
> Core Subject Areas（核心學科方向）之中**只選一條**深入，同時用 Restricted Electives（限制選修，
> 下稱 REs）在該方向內再專精。原文給出的體量是：**54–66 Units CORE + 48–60 Units REs**。
> 本導讀保留原文的全部課程連結與事實，刪去空泛模板，補上選軌的機制、算例、學術脈絡與自學路徑，
> 讓讀者在點開任何一條 Track 之前，先知道自己在用什麼換什麼。

> **Positioning**: This is not a course-selection list, but a decision map for "how to use two to three years to train yourself into a particular kind of engineer." The core stage of MIT's undergraduate Civil and Environmental Engineering (CEE) programme requires every student to choose **only one** of three Core Subject Areas to pursue in depth, and then to specialise further within that area using Restricted Electives (REs). The volume given in the original text is **54–66 Units of CORE + 48–60 Units of REs**. This guide preserves all of the original course links and facts, removes empty boilerplate, and adds the mechanics of track choice, worked examples, academic context, and a self-study path, so that before opening any Track, readers first know what they are trading for what.

---

## 0. 先讀這一節：三條軌道到底在分什麼？

很多新生以為三條軌道的分別是「喜歡水、喜歡樓、喜歡車」。這是表層。真正的分別是三種不同的
**被問責方式（accountability）**與三種不同的**失敗形態（failure mode）**：

Many new students think the difference between the three tracks is "liking water, liking buildings, liking cars." That is the surface. The real difference is three different forms of **accountability** and three different **failure modes**:

- **Track 1 — Environment（環境）**：你對一個開放系統負責。污染物、病原體、營養鹽與熱量在水、土、
  空氣與生物之間流動，邊界畫在哪裡本身就是一個科學與政治決定。失敗往往是慢的、分散的、累積的：
  一條河的溶氧在十年間悄悄跌破魚類存活線，沒有一刻「倒塌」，但損害不可逆。

  **Track 1 — Environment**: You are responsible for an open system. Pollutants, pathogens, nutrients, and heat flow among water, soil, air, and living organisms, and where the boundary is drawn is itself a scientific and political decision. Failure is often slow, dispersed, and cumulative: a river's dissolved oxygen quietly falls below the survival threshold for fish over a decade, with no single moment of "collapse," yet the damage is irreversible.

- **Track 2 — Mechanics & Materials（力學與材料）**：你對一個可界定的承載系統負責。荷載路徑
  （load path）必須連續，材料本構（constitutive behaviour）必須可預測，安全係數必須對得起人命。
  失敗往往是快的、集中的、可歸因的：一根柱屈曲、一條焊縫脆斷，責任鏈可以追到計算書某一頁。

  **Track 2 — Mechanics & Materials**: You are responsible for a definable load-bearing system. The load path must be continuous, the constitutive behaviour of materials must be predictable, and the factor of safety must answer to human life. Failure is often fast, concentrated, and attributable: a column buckles, a weld fractures brittlely, and the chain of responsibility can be traced back to a particular page of the calculations.

- **Track 3 — Energy, Transportation & Societal Systems（能源、交通與社會系統）**：你對一個由人
  的行為反饋塑造的系統負責。你修一條路，交通量會自己長出來；你補貼一種能源，市場與電網會重新
  定價。失敗往往是「工程上成功、系統上失敗」：每段路都暢通，整個城市卻更塞、更排碳、更不公平。

  **Track 3 — Energy, Transportation & Societal Systems**: You are responsible for a system shaped by feedback from human behaviour. You build a road and the traffic grows by itself; you subsidise a form of energy and the market and the grid reprice it. Failure is often "an engineering success but a system failure": every road segment flows smoothly, yet the whole city becomes more congested, emits more carbon, and grows less equitable.

理解這一點，選軌就不再是選科目，而是選你願意長期面對哪一種不確定性：環境軌面對**過程不確定性**
（反應速率、氣候、微生物群落），力學軌面對**抗力不確定性**（材料離散、施工缺陷、極端荷載），
系統軌面對**行為不確定性**（需求彈性、政策反應、人的適應）。三者都要建模，但模型錯了之後，
誰來埋單、多久才知道錯，完全不同。這也是為什麼 MIT 要把 Core 設計成「選一條」而不是「三條都
淺嘗」：工程判斷力來自在同一種失敗形態裡反覆被現實糾正，而不是來自知識面的廣度本身。

Once this is understood, choosing a track is no longer choosing subjects, but choosing which kind of uncertainty you are willing to face over the long term: the environment track faces **process uncertainty** (reaction rates, climate, microbial communities), the mechanics track faces **resistance uncertainty** (material scatter, construction defects, extreme loads), and the systems track faces **behavioural uncertainty** (demand elasticity, policy responses, human adaptation). All three require modelling, but after the model turns out to be wrong, who pays and how long it takes to find out are completely different. This is also why MIT designs the Core as "choose one" rather than "sample all three shallowly": engineering judgement comes from being repeatedly corrected by reality within the same failure mode, not from the breadth of one's knowledge itself.

### 0.1 體量算術：102–126 Units 是什麼概念？

先把原文數字算清楚。CORE 54–66 Units 加 REs 48–60 Units，合計 **102–126 Units**。MIT 的
Unit 大致對應一學期內每週約一小時的總投入（上課、實驗與自習合計，屬約數，各科實際負荷差異
很大）。若以常見的 12-Unit 一科粗算，CORE 約等於 4.5–5.5 科，REs 約等於 4–5 科，整個 Core
階段約 8.5–10.5 科的深度投入。換句話說，這不是「修幾門興趣課」，而是把本科後半段的大部分
可支配學分押在一個方向上。

First, let us work through the original figures. CORE 54–66 Units plus REs 48–60 Units gives a total of **102–126 Units**. An MIT Unit roughly corresponds to about one hour per week of total effort within a semester (classes, laboratories, and self-study combined; this is an approximation, and the actual load varies greatly by subject). At the common rough rate of 12 Units per subject, the CORE is about 4.5–5.5 subjects and the REs about 4–5 subjects, so the whole Core stage is a depth investment of about 8.5–10.5 subjects. In other words, this is not "taking a few subjects of interest," but staking most of the disposable credits of the second half of the undergraduate degree on one direction.

$$
U_{\text{total}} = U_{\text{CORE}} + U_{\text{RE}} \in [54+48,\; 66+60] = [102,\; 126]\ \text{Units}
$$

單位：Units（MIT 學分單位）。這個區間的寬度（24 Units，約兩科）本身有資訊：下限是「達標的
專精」，上限是「把 REs 全部用來加深同一子領域」。自學者應把下限當作及格線，把多出的約兩科
當作策略儲備——要麼補數學／計算短板，要麼提前修研究所先修科，要麼跨軌修一科「對照組」課程，
用來檢驗自己是否選錯。後文詳解 1 會用加權評分把這個取捨算給你看。

Units: Units (MIT credit units). The width of this interval (24 Units, about two subjects) itself carries information: the lower bound is "specialisation that meets the requirement," while the upper bound is "using all of the REs to deepen the same sub-area." Self-learners should treat the lower bound as the passing line and the extra two subjects or so as a strategic reserve — either to shore up weaknesses in mathematics or computing, to take graduate prerequisites early, or to take one "control-group" subject from another track to test whether they have chosen wrongly. Solution 1 below uses weighted scoring to calculate this trade-off for you.

### 0.2 課程連結清單（保留原文）

| # | Track（軌道） | Sub-areas（子領域） | 連結 |
|---|---|---|---|
| 1 | Environment（環境） | Environmental life sciences（環境生命科學）· Fluids and transport engineering（流體與輸運工程） | [Track 1 INDEX](./Track_1_Environment/00_INDEX.md) |
| 2 | Mechanics & Materials（力學與材料） | Structural Design（結構設計）· Materials（材料） | [Track 2 INDEX](./Track_2_Mechanics_Materials/00_INDEX.md) |
| 3 | Energy, Transportation & Societal Systems（能源、交通與社會系統） | Transportation and Urban Systems（交通與城市系統）· Energy Systems（能源系統） | [Track 3 INDEX](./Track_3_Energy_Transportation_Societal_Systems/00_INDEX.md) |

延伸與來源（原文連結，一併保留）：

Extensions and sources (original links, retained together):

- 研究生延續（力學軌的自然下一步）：[MEng SMD](../MIT_CEE_MEng_SMD/00_INDEX.md)
  （Structural Mechanics and Design，結構力學與設計碩士）

  Graduate continuation (the natural next step for the mechanics track): [MEng SMD](../MIT_CEE_MEng_SMD/00_INDEX.md) (Structural Mechanics and Design, the master's programme in structural mechanics and design)

- 官方來源：[MIT CEE Undergraduate Program](https://cee.mit.edu/education/undergraduate/)

  Official source: [MIT CEE Undergraduate Program](https://cee.mit.edu/education/undergraduate/)

- 官方來源：[SMD Track](https://cee.mit.edu/structural-mechanics-and-design-smd-track/)

  Official source: [SMD Track](https://cee.mit.edu/structural-mechanics-and-design-smd-track/)

> 提醒：學分要求與軌道名稱以 MIT CEE 官方頁面當年公布為準；本導讀的數字來自原文索引，
> 自學規劃時應再核對官方頁，避免用舊學年的要求安排新學年的課表。

> Reminder: Credit requirements and track names are as published by the official MIT CEE pages for the relevant year; the figures in this guide come from the original index, and when planning self-study you should check the official pages again, so as not to arrange a new academic year's timetable around an old year's requirements.

### 0.3 原文自學路徑（保留並加註）

1. **Year 2（二年級）**：每條軌道各試一科，感受差別。——加註：試的不是「好不好玩」，而是
   「這科的作業在懲罰哪一種粗心」。環境科懲罰單位與邊界條件，力學科懲罰符號與荷載路徑，
   系統科懲罰把人當常數的假設。你最受得了哪種懲罰，往往比你最喜歡哪個題目更能預測適配度。

   **Year 2**: Try one subject from each track and feel the difference. — Note: what you are testing is not "whether it is fun," but "which kind of carelessness this subject's assignments punish." Environment subjects punish units and boundary conditions, mechanics subjects punish signs and load paths, and systems subjects punish the assumption that people are constants. Which punishment you can best tolerate often predicts fit better than which topic you like most.

2. **End of Year 2（二年級末）**：宣告軌道。——加註：宣告不是終身判決，而是先修鏈的起點；
   越晚宣告，CORE 的先修序列越容易在三年級擠成一團。

   **End of Year 2**: Declare your track. — Note: declaring is not a lifelong verdict, but the starting point of a prerequisite chain; the later you declare, the more easily the CORE prerequisite sequence bunches up in the third year.

3. **Year 3+（三年級起）**：完成所選軌道的 CORE + REs。——加註：先修鏈長的科目（例如需要
   流體力學打底的輸運課、需要材料力學打底的結構課）要排在前面，REs 填縫，不要倒過來。

   **Year 3+**: Complete the CORE + REs of your chosen track. — Note: subjects with long prerequisite chains (for example, transport subjects that need a foundation in fluid mechanics, or structural subjects that need a foundation in mechanics of materials) should be scheduled first, with REs filling the gaps, not the other way round.

4. **Year 4（四年級）**：Capstone design / thesis（畢業設計／論文）。——加註：Capstone 是
   三條軌道共同的「整合考試」：它考的不是單科知識，而是你能否在成本、法規、安全與溝通之間
   做可辯護的取捨。

   **Year 4**: Capstone design / thesis. — Note: the Capstone is the three tracks' shared "integrative examination": it tests not single-subject knowledge, but whether you can make defensible trade-offs among cost, regulations, safety, and communication.

5. **Post-grad（畢業後）**：MEng SMD 是 Mechanics & Materials 軌的自然延續。——加註：環境與
   系統軌的同學則多走向環境工程、交通、能源政策等研究所方向；選軌時若已心儀某個研究所，
   應倒推其先修要求，而不是畢業前才發現缺一科。

   **Post-grad**: The MEng SMD is the natural continuation of the Mechanics & Materials track. — Note: students in the environment and systems tracks more often move on to graduate directions such as environmental engineering, transportation, and energy policy; if you already have a particular graduate programme in mind when choosing a track, you should work backwards from its prerequisites rather than discovering a missing subject just before graduation.

```mermaid
mindmap
  root((MIT CEE Core))
    Track 1 Environment
      環境生命科學
      流體與輸運
      慢而分散的失敗
    Track 2 Mechanics and Materials
      結構設計
      材料
      快而集中的失敗
    Track 3 Energy Transportation Societal
      交通與城市系統
      能源系統
      系統層面的失敗
    共同底座
      數學與計算
      不確定性與可靠性
      設計與溝通
```

---

## 1. 中英對照雙語表（Bilingual Glossary）

下表不是翻譯練習：右欄「判讀要點」指出每個詞在三條軌道裡的用法差異。讀任何一條 Track 的
INDEX 前先掃一遍，能省下大量「同一個詞、不同意思」的誤會。

The table below is not a translation exercise: the right-hand column, "reading points," indicates how each term is used differently across the three tracks. Skim it once before reading any Track's INDEX, and you will save yourself a great deal of "same word, different meaning" confusion.

| English | 中文 | Definition（定義） | 判讀要點 / 三軌差異 |
|---|---|---|---|
| Core Subject Area | 核心學科方向 | 本科專精階段三選一的方向 | 選的是失敗形態與問責方式，不只是題材 |
| Restricted Elective (RE) | 限制選修 | 須在指定清單內選的進階課 | 用來加深子領域或補短板，不要隨機填滿 |
| Load path | 荷載路徑 | 力從作用點傳到地基的連續路線 | 力學軌核心；環境／系統軌的對應物是質量／資金流路徑 |
| Constitutive model | 本構模型 | 材料應力—應變（或通量—梯度）關係 | 鋼、混凝土、土壤、膜材料各有其適用域 |
| Transport phenomena | 輸運現象 | 動量、熱量、質量的傳遞 | 環境軌的流體與污染物擴散共用同一套方程骨架 |
| Residence time | 停留時間 | 流體／物質在反應器或水體中的平均逗留時間 | 環境軌設計反應池體積的第一把尺 |
| Reliability index β | 可靠度指標 | 抗力與荷載效應均值差除以合成標準差 | 三軌通用；β 每差 1，失效概率差約一個數量級 |
| Limit state | 極限狀態 | 結構／系統不再滿足某功能要求的臨界狀態 | 分承載能力極限與正常使用極限，勿混為一談 |
| Serviceability | 正常使用性 | 撓度、裂縫、振動等不倒塌但影響使用的指標 | 力學軌常被新手忽略，實務糾紛卻多源於此 |
| Induced demand | 誘發需求 | 供給增加引來的新增需求 | 系統軌核心；修路治塞的反直覺機制 |
| Capacity factor | 容量因子 | 實際發電量與滿載發電量之比 | 能源系統比較風、光、核、氣的第一個數字 |
| Life-cycle assessment (LCA) | 生命週期評估 | 從搖籃到墳墓的環境影響盤查 | 三軌都要會；邊界劃定決定結論，須申報 |
| Embodied carbon | 蘊含碳 | 建材生產與施工階段的碳排放 | 與運行碳（operational carbon）分開報告 |
| Resilience | 韌性 | 受擾後恢復功能的速度與完整程度 | 不等於強度；強而脆的系統韌性可以很差 |
| Externality | 外部性 | 未反映在價格中的第三方成本／收益 | 系統軌與環境軌的共同語言：污染、擁堵、噪音 |
| Factor of safety | 安全係數 | 抗力與需求之比的保守裕度 | 現代規範多拆成分項係數（partial factors） |
| Calibration | 校準／標定 | 用數據調整模型參數至吻合觀測 | 校準過的模型不等於驗證過的模型，須分開報告 |
| Sensitivity analysis | 敏感度分析 | 逐一擾動輸入，看輸出變化排序 | 決定「下一步該量測什麼」，三軌通用 |
| Capstone | 畢業綜合設計 | 整合多科知識的期末設計／論文 | 考取捨與辯護，不考背誦 |
| Prerequisite chain | 先修鏈 | 科目之間的先後依賴序列 | 選軌時機的真正約束；鏈越長越要早宣告 |

---

## 2. 核心心智模型（5 個）

以下五個模型是讀懂三條軌道的共同底座。每個模型都給出：它主張什麼、機制是什麼、一個可算的
例子、以及它在哪裡會失效。把五個模型裝進腦子，再去讀各 Track 的科目清單，你看到的就不再是
一串課名，而是一串「用哪個模型處理哪種不確定性」的安排。

The following five mental models are the shared foundation for understanding the three tracks. Each mental model gives: what it claims, what its mechanism is, a calculable example, and where it breaks down. Load the five mental models into your mind and then read each Track's subject list, and what you see will no longer be a string of subject names, but a string of arrangements for "which model handles which kind of uncertainty."

### 模型一：守恆 + 本構 + 邊界條件（Conservation, Constitution, Boundaries）

**主張**：幾乎所有 CEE 問題都能拆成三件事——什麼量守恆（質量、動量、能量、電荷、車輛數），
材料／介質如何回應（本構關係），以及邊界上發生什麼（邊界與初始條件）。方程的骨架由守恆律
給出，血肉由本構給出，命運常由邊界條件決定。

**Claim**: Almost every CEE problem can be decomposed into three things — what quantity is conserved (mass, momentum, energy, charge, number of vehicles), how the material or medium responds (the constitutive relation), and what happens at the boundary (boundary and initial conditions). The skeleton of the equations is given by the conservation laws, the flesh by the constitutive relations, and the fate is often decided by the boundary conditions.

**機制**：以一維污染物輸運為例，守恆律說「濃度變化 = 流入 − 流出 + 反應生成」；本構關係說
「擴散通量正比於濃度梯度」（Fick 定律）且「對流速度由流場給定」；邊界條件說「上游排放口濃度
是多少、下游是否反射」。三者缺一，模型就不可解或解錯。結構力學同理：平衡（守恆）+ 應力應變
關係（本構）+ 支座與荷載（邊界）。交通流同理：車輛守恆 + 速度—密度關係（本構的類比）+
匝道匯入（邊界）。

**Mechanism**: Take one-dimensional pollutant transport as an example. The conservation law says "change in concentration = inflow − outflow + generation by reaction"; the constitutive relations say "the diffusive flux is proportional to the concentration gradient" (Fick's law) and "the advective velocity is given by the flow field"; the boundary conditions say "what the concentration is at the upstream discharge point, and whether the downstream end reflects." Missing any one of the three, the model is unsolvable or solved wrongly. Structural mechanics is analogous: equilibrium (conservation) + the stress–strain relation (constitution) + supports and loads (boundaries). Traffic flow is analogous too: vehicle conservation + the speed–density relation (the constitutive analogue) + ramp merging (boundaries).

$$
\frac{\partial C}{\partial t} + u\frac{\partial C}{\partial x}
= D\frac{\partial^2 C}{\partial x^2} - kC
$$

單位：C 為濃度（mg/L 或 kg/m³），u 為流速（m/s），D 為擴散／彌散係數（m²/s），
k 為一階衰減速率（1/s），x 為距離（m），t 為時間（s）。左邊是「跟著水走的變化」，
右邊第一項是擴散抹平梯度，第二項是反應消耗。

Units: C is concentration (mg/L or kg/m³), u is flow velocity (m/s), D is the diffusion/dispersion coefficient (m²/s), k is the first-order decay rate (1/s), x is distance (m), and t is time (s). The left-hand side is "the change as you move with the water"; the first term on the right is diffusion smoothing out gradients, and the second is consumption by reaction.

**算例直覺**：若 u = 0.5 m/s、k = 0.1 /day（換算約 1.16×10⁻⁶ /s），污染團走 10 km 需
20,000 s（約 5.6 小時），衰減因子 exp(−kt) = exp(−0.023) ≈ 0.977——幾乎沒衰減。結論：
在這條河的尺度上，靠自然衰減救不了下游取水口，必須在源頭削減或在中途攔截。這個判斷不需要
跑數值模型，守恆加數量級就夠了。

**Worked-example intuition**: If u = 0.5 m/s and k = 0.1 /day (about 1.16×10⁻⁶ /s when converted), a pollutant plume takes 20,000 s (about 5.6 hours) to travel 10 km, and the decay factor is exp(−kt) = exp(−0.023) ≈ 0.977 — almost no decay at all. Conclusion: at the scale of this river, natural decay cannot save the downstream water intake; the pollutant must be reduced at the source or intercepted en route. This judgement needs no numerical model; conservation plus orders of magnitude are enough.

**失效處**：當本構關係本身隨狀態改變（土壤液化、混凝土開裂後剛度驟降、駕駛人改道），線性
疊加失效，必須用非線性或耦合模型。此時「先算哪個」不再無關緊要，迭代與收斂性成為新問題。

**Where it breaks down**: When the constitutive relation itself changes with state (soil liquefaction, the abrupt drop in stiffness after concrete cracks, drivers rerouting), linear superposition fails and a nonlinear or coupled model is required. At that point "which to calculate first" is no longer irrelevant, and iteration and convergence become the new problems.

### 模型二：荷載路徑與最弱環節（Load Path and the Weakest Link）

**主張**：系統的強度由最弱環節決定，系統的行為由路徑的連續性決定。力學軌最直觀：樓板把荷載
給樑，樑給柱，柱給基礎，基礎給地層；任何一環斷了，整條路徑改道或崩潰。環境軌的對應物是
「污染路徑」：源頭 → 介質 → 受體，治理可以在任一環節下手，成本差異巨大。系統軌的對應物是
「資金與責任路徑」：誰付錢、誰維護、誰在出事時負責，路徑斷裂處就是公共設施年久失修的起點。

**Claim**: A system's strength is determined by its weakest link, and its behaviour by the continuity of its paths. The mechanics track is the most intuitive: the floor slab gives its load to the beams, the beams to the columns, the columns to the foundations, and the foundations to the ground; if any link breaks, the whole path reroutes or collapses. The environment track's counterpart is the "pollution path": source → medium → receptor, and treatment can intervene at any link, at vastly different costs. The systems track's counterpart is the "money and responsibility path": who pays, who maintains, and who is responsible when something goes wrong; where the path breaks is where public facilities begin their long decay.

**機制**：串聯系統的可靠度是各環節可靠度的乘積，因此環節越多、越平均，系統越脆弱；並聯
（冗餘）則相反。Karl Terzaghi 1925 年出版《Erdbaumechanik》（土力學）奠定有效應力概念時，
本質上就是在指出：地基這條路徑的最後一環不是「土的總重量」，而是「顆粒骨架承受的有效應力」，
水壓分擔的那部分不提供抗剪強度。認錯路徑，安全係數算得再精確也是假的。

**Mechanism**: The reliability of a series system is the product of the reliabilities of its links, so the more links there are, and the more even they are, the more fragile the system; parallel arrangement (redundancy) works the other way. When Karl Terzaghi published *Erdbaumechanik* (Soil Mechanics) in 1925 and established the concept of effective stress, he was essentially pointing out that the last link in the foundation path is not "the total weight of the soil" but "the effective stress borne by the particle skeleton"; the portion carried by water pressure provides no shear strength. Misidentify the path, and no matter how precisely the factor of safety is calculated, it is false.

$$
\sigma' = \sigma - u
$$

單位：σ′ 為有效應力（kPa），σ 為總應力（kPa），u 為孔隙水壓力（kPa）。
例：地下 5 m 處總應力約 5 m × 18 kN/m³ = 90 kPa，若水位在地表，孔壓約 5 × 9.81 ≈ 49 kPa，
有效應力只剩約 41 kPa——不到總應力一半。這解釋了為什麼抽水、降雨入滲能讓原本穩定的邊坡滑動：
總重量沒變，路徑裡「真正承力」的那部分被水壓偷走了。

Units: σ′ is effective stress (kPa), σ is total stress (kPa), and u is pore water pressure (kPa). Example: at 5 m underground the total stress is about 5 m × 18 kN/m³ = 90 kPa; if the water table is at the surface, the pore pressure is about 5 × 9.81 ≈ 49 kPa, leaving an effective stress of only about 41 kPa — less than half the total stress. This explains why pumping and rainfall infiltration can make a previously stable slope slide: the total weight has not changed, but the part of the path that "actually carries load" has been stolen by water pressure.

**失效處**：冗餘設計可以讓最弱環節不再致命（超靜定結構、雙迴路供水、多路徑路網），但冗餘
本身有成本，且共同原因失效（同一場地震、同一批劣質材料）會讓「並聯」同時斷裂，乘積公式
過於樂觀。

**Where it breaks down**: Redundant design can stop the weakest link from being fatal (statically indeterminate structures, dual-loop water supply, multi-path road networks), but redundancy itself has a cost, and common-cause failures (the same earthquake, the same batch of inferior materials) can break the "parallel" paths simultaneously, making the product formula overly optimistic.

### 模型三：不確定性要定價，不要假裝不存在（Price the Uncertainty）

**主張**：工程設計不是求「正確答案」，而是在不確定性下做可辯護的決策。現代規範把不確定性
拆開定價：荷載係數放大需求，抗力係數折減能力，可靠度指標 β 把兩者合成一個可比較的數字。
三條軌道只是不確定性的來源不同：材料離散、氣候變異、行為彈性。

**Claim**: Engineering design is not about finding the "correct answer," but about making defensible decisions under uncertainty. Modern codes price uncertainty in pieces: load factors amplify demand, resistance factors reduce capacity, and the reliability index β combines the two into a single comparable number. The three tracks differ only in the source of the uncertainty: material scatter, climate variability, and behavioural elasticity.

**機制**：以最簡化的正態近似為例，抗力 R 與荷載效應 S 各有均值與標準差，安全裕度
M = R − S，β = μ_M / σ_M，失效概率 P_f ≈ Φ(−β)。β 從 2.0 升到 3.0，P_f 從約 2.3%
降到約 0.13%，差了約 17 倍；這就是為什麼規範對「倒塌會死很多人」的結構要求更高的 β。

**Mechanism**: Take the simplest normal approximation as an example. Resistance R and load effect S each have a mean and a standard deviation; the safety margin is M = R − S, β = μ_M / σ_M, and the failure probability is P_f ≈ Φ(−β). As β rises from 2.0 to 3.0, P_f falls from about 2.3% to about 0.13%, a difference of roughly 17 times; this is why codes require a higher β for structures whose collapse would kill many people.

$$
\beta = \frac{\mu_R - \mu_S}{\sqrt{\sigma_R^2 + \sigma_S^2}}, \qquad
P_f \approx \Phi(-\beta)
$$

單位：μ、σ 與 R、S 同單位（例如 kN 或 kN·m），β 與 P_f 無量綱。
算例：μ_R = 500 kN、σ_R = 50 kN、μ_S = 300 kN、σ_S = 60 kN，則
β = 200 / √(2500+3600) = 200 / 78.1 ≈ 2.56，P_f ≈ 0.52%。若把施工品質管好、σ_R 降到
25 kN，β = 200 / √(625+3600) = 200 / 65 ≈ 3.08，P_f ≈ 0.10%。注意：均值沒變，只靠
「減少離散」就把失效概率降到約五分之一——品質管制的價值可以用這條式子直接向業主解釋。

Units: μ and σ have the same units as R and S (for example kN or kN·m); β and P_f are dimensionless. Worked example: with μ_R = 500 kN, σ_R = 50 kN, μ_S = 300 kN, and σ_S = 60 kN, β = 200 / √(2500+3600) = 200 / 78.1 ≈ 2.56, and P_f ≈ 0.52%. If construction quality is well controlled and σ_R falls to 25 kN, β = 200 / √(625+3600) = 200 / 65 ≈ 3.08, and P_f ≈ 0.10%. Note that the means have not changed; merely "reducing scatter" cuts the failure probability to about one fifth — the value of quality control can be explained directly to a client with this equation.

**失效處**：β 只處理「已知的未知」（參數離散），處理不了「未知的未知」（沒想到的失效模式、
荷載型態改變、氣候非平穩）。因此規範之外還需要構造細節、冗餘與監測，這些是對模型邊界的
保險，而不是模型的裝飾。

**Where it breaks down**: β handles only "known unknowns" (parameter scatter), not "unknown unknowns" (unforeseen failure modes, changes in load patterns, a non-stationary climate). Beyond the codes, therefore, structural detailing, redundancy, and monitoring are still needed; these are insurance against the boundaries of the model, not decoration on it.

### 模型四：反饋與誘發效應（Feedback and Induced Effects）

**主張**：你介入的系統會回應你的介入。修路誘發車流，堤防誘發 floodplain 開發（堤防效應，
levee effect），節能燈具省下的電費可能被用來開更久的冷氣（反彈效應，rebound effect）。
忽略反饋的設計在圖紙上最優，在現實中系統性落空。

**Claim**: The system you intervene in responds to your intervention. Building roads induces traffic; levees induce floodplain development (the levee effect); the electricity money saved by energy-efficient lighting may be spent on running air conditioning for longer (the rebound effect). Designs that ignore feedback are optimal on the drawing and systematically fall short in reality.

**機制**：交通工程用 BPR（Bureau of Public Roads）函數描述行程時間隨流量上升而惡化；
但若需求本身是行程時間的函數，均衡點會移動。Jane Jacobs 1961 年在《The Death and Life of
Great American Cities》中批評以車流暢通為唯一目標的都市更新，Elinor Ostrom 1990 年在
《Governing the Commons》中證明公共資源的治理規則本身會改變使用者的行為——兩者從不同學科
指向同一機制：規則與基礎設施不是中性的背景，而是行為的塑造者。

**Mechanism**: Traffic engineering uses the BPR (Bureau of Public Roads) function to describe how travel time deteriorates as flow rises; but if demand itself is a function of travel time, the equilibrium point moves. In *The Death and Life of Great American Cities* (1961), Jane Jacobs criticised urban renewal that took smooth traffic flow as its sole goal; in *Governing the Commons* (1990), Elinor Ostrom proved that the governance rules for common resources themselves change users' behaviour. From different disciplines, both point to the same mechanism: rules and infrastructure are not a neutral background, but shapers of behaviour.

$$
t = t_0\left[1 + \alpha\left(\frac{v}{c}\right)^{\beta}\right],
\qquad \alpha = 0.15,\ \beta = 4\ \text{（BPR 常用參數）}
$$

單位：t、t₀ 為行程時間（min），v 為流量（veh/h），c 為容量（veh/h），v/c 無量綱。
算例：v/c = 1.0 時 t = 1.15 t₀；v/c = 1.2 時 t = t₀[1 + 0.15 × 2.074] ≈ 1.31 t₀。
若擴容使 c 提高 20%，短期 v/c 從 1.2 降回 1.0，時間省約 12%；但若誘發需求在數年內把 v
也推高 20%，v/c 回到 1.2，時間回到原點，剩下的只有更高的總排放與維護費。這不是說不該擴容，
而是說擴容的效益評估必須把需求彈性寫進模型，並與收費、公交等需求側手段比較。

Units: t and t₀ are travel times (min), v is flow (veh/h), c is capacity (veh/h), and v/c is dimensionless. Worked example: at v/c = 1.0, t = 1.15 t₀; at v/c = 1.2, t = t₀[1 + 0.15 × 2.074] ≈ 1.31 t₀. If widening raises c by 20%, v/c falls back from 1.2 to 1.0 in the short term and about 12% of the time is saved; but if induced demand pushes v up by 20% as well over a few years, v/c returns to 1.2 and travel time returns to where it started, leaving only higher total emissions and maintenance costs. This is not an argument against widening, but a reminder that the benefit assessment for widening must write demand elasticity into the model and compare it against demand-side measures such as charging and public transport.

**失效處**：反饋的強度與時滯因地而異；在需求剛性（例如唯一跨海通道的貨運）或反饋被定價
機制截斷（擁堵費）時，靜態模型反而夠用。把反饋當萬能解釋、拒絕量化彈性，同樣是偷懶。

**Where it breaks down**: The strength and time lag of feedback vary by place; where demand is rigid (for example, freight on the only cross-sea link) or feedback is cut off by a pricing mechanism (congestion charging), a static model is actually sufficient. Treating feedback as a universal explanation and refusing to quantify elasticity is equally lazy.

### 模型五：全生命週期與邊界申報（Life Cycle and Boundary Declaration）

**主張**：任何「環保／便宜／安全」的宣稱都依賴邊界劃在哪裡、時間算到哪一年。蘊含碳只算建材，
運行碳算使用階段，兩者比例隨電網脫碳而翻轉；造價只算施工，維護與拆除才是公共財政的長期
負擔。專業的做法不是選一個邊界藏起來，而是申報邊界並做敏感度分析。

**Claim**: Any claim of being "green / cheap / safe" depends on where the boundary is drawn and to which year the accounting runs. Embodied carbon counts only building materials, while operational carbon counts the use phase, and their ratio flips as the grid decarbonises; construction cost counts only building, while maintenance and demolition are the long-term burden on public finances. Professional practice is not to choose a boundary and hide it, but to declare the boundary and run a sensitivity analysis.

**機制**：Donella Meadows 1972 年參與的《The Limits to Growth》把資源、人口與污染放進同一
個存量—流量（stock-and-flow）框架，示範了「邊界擴大後結論翻轉」的經典案例：單看工廠產出
是增長，加上資源存量與污染存量就出現過衝（overshoot）。Rachel Carson 1962 年的
《Silent Spring》則示範了化學物質跨越「農田邊界」進入食物鏈的後果。兩者的方法論遺產相同：
先問邊界，再談最優。

**Mechanism**: *The Limits to Growth* (1972), in which Donella Meadows took part, placed resources, population, and pollution in a single stock-and-flow framework and demonstrated the classic case of "conclusions flipping when the boundary expands": looking only at factory output shows growth, but adding resource stocks and pollution stocks produces overshoot. Rachel Carson's *Silent Spring* (1962) demonstrated the consequences of chemicals crossing the "farm boundary" into the food chain. Their methodological legacy is the same: ask about the boundary first, then talk about the optimum.

$$
E_{\text{total}} = E_{\text{embodied}} + \sum_{y=1}^{N} E_{\text{operational},y}
+ E_{\text{end-of-life}}
$$

單位：E 為碳排放（kg CO₂e 或 t CO₂e），N 為使用年限（年）。
算例（假設數字，僅示範算法）：某建築用混凝土 300 m³、假設排放因子 280 kg CO₂e/m³，
蘊含碳約 84 t；鋼材 50 t、假設因子 1.8 t CO₂e/t，約 90 t；兩項合計約 174 t。
若運行階段年排放 20 t、使用 50 年，運行碳合計 1,000 t，遠大於蘊含碳；但若電網在 20 年內
深度脫碳、年排放降至 5 t 並維持，運行碳約為前段與後段之和、數量級降至數百噸，
蘊含碳的相對重要性立刻上升。結論不是哪個數字「對」，而是：設計取捨（多用鋼換取低運行能耗
是否值得）取決於你對未來電網的假設，必須把假設寫在計算書第一頁。

Units: E is carbon emissions (kg CO₂e or t CO₂e), and N is the service life (years). Worked example (assumed figures, illustrating the method only): a building uses 300 m³ of concrete with an assumed emission factor of 280 kg CO₂e/m³, giving embodied carbon of about 84 t; 50 t of steel with an assumed factor of 1.8 t CO₂e/t gives about 90 t; the two together total about 174 t. If operational emissions are 20 t per year over a 50-year life, operational carbon totals 1,000 t, far exceeding the embodied carbon; but if the grid decarbonises deeply within 20 years and annual emissions fall to 5 t and stay there, operational carbon is the sum of the earlier and later periods and drops to the order of a few hundred tonnes, and the relative importance of embodied carbon rises immediately. The conclusion is not that one figure is "right," but that design trade-offs (whether using more steel to buy lower operational energy is worthwhile) depend on your assumptions about the future grid, and those assumptions must be written on the first page of the calculations.

**失效處**：邊界無限擴大會導致分析癱瘓（算到礦工的早餐）。實務上用「截斷準則」與重要性
篩選控制範圍，並公開截斷點，讓審查者能挑戰——可挑戰性本身就是專業性的一部分。

**Where it breaks down**: Expanding the boundary without limit leads to analytical paralysis (accounting all the way down to the miner's breakfast). In practice, cut-off criteria and materiality screening control the scope, and the cut-off points are published so that reviewers can challenge them — challengeability itself is part of professionalism.

```mermaid
flowchart TD
  A[工程問題] --> B{守恆量是什麼}
  B --> C[質量與濃度: 環境軌]
  B --> D[力與能量: 力學軌]
  B --> E[車輛與資金: 系統軌]
  C --> F[本構關係: 擴散與反應]
  D --> G[本構關係: 應力應變]
  E --> H[本構類比: 速度密度與需求彈性]
  F --> I[邊界條件與不確定性定價]
  G --> I
  H --> I
  I --> J[全生命週期檢核與邊界申報]
```

---

## 3. 根本分歧（3 場，附各方最強論點）

選軌背後藏著三場沒有標準答案、但必須表態的分歧。以下每場都給出雙方最強版本（steelman），
而不是稻草人。讀的時候請注意：你的立場會影響你選哪條軌、以及你在那條軌裡成為哪一種工程師。

Behind track choice hide three fundamental disagreements that have no standard answer but on which one must take a position. Each is given below in its strongest form for both sides (a steelman), not as a straw man. As you read, note that your position will affect which track you choose, and what kind of engineer you become within that track.

### 分歧一：專精先行，還是通識先行？（Specialise Early vs. Breadth First）

**專精先行的最強論點**：工程判斷力是「在同一類問題上被現實糾正多次」的產物。先修鏈的長度
決定了深度上限：想在四年級做像樣的結構設計，材料力學、結構分析、混凝土與鋼結構必須依序
完成，任何一年「探索」都直接吃掉鏈的尾端。MIT 把 Core 設為三選一、且 REs 也綁在軌道內，
正是承認「深度需要制度保護，否則學分會被有趣但淺的課稀釋」。僱主與研究所招生看的也是可驗證
的深度訊號：一條完整的先修鏈加一個 Capstone，比十門入門課更能證明你能交付。

**The strongest argument for specialising first**: Engineering judgement is the product of "being corrected by reality many times on the same class of problem." The length of the prerequisite chain sets the ceiling on depth: to do respectable structural design in the fourth year, mechanics of materials, structural analysis, and concrete and steel structures must be completed in sequence, and any year spent "exploring" eats directly into the tail of the chain. MIT's setting of the Core as a choice of one in three, with REs also bound within the track, is precisely an admission that "depth needs institutional protection, or credits will be diluted by interesting but shallow subjects." Employers and graduate admissions also look for verifiable signals of depth: a complete prerequisite chain plus a Capstone proves you can deliver far better than ten introductory subjects.

**通識先行的最強論點**：真實問題不按軌道切分。氣候適應同時需要水文、結構、能源與城市規劃；
只懂一軌的工程師會把問題修剪成自己工具的形狀（拿著錘子看什麼都像釘子）。二年級學生對三個
領域的認識都來自入門課的「廣告面」，在此時鎖定方向，鎖定的往往是教學魅力而非職業適配。
更何況職業生涯長達四十年，產業邊界會移動，通識底座（數學、計算、經濟、寫作）才是可遷移的
資產，專精知識的半衰期反而最短。

**The strongest argument for breadth first**: Real problems are not divided by track. Climate adaptation simultaneously needs hydrology, structures, energy, and urban planning; an engineer who knows only one track will trim the problem into the shape of their own tools (to a person holding a hammer, everything looks like a nail). A second-year student's knowledge of all three fields comes from the "advertising face" of introductory subjects, and locking in a direction at that point often locks in teaching charisma rather than occupational fit. Moreover, a career lasts forty years and industry boundaries will move; a broad foundation (mathematics, computing, economics, writing) is the transferable asset, while specialised knowledge has the shortest half-life of all.

**如何裁決（給自學者）**：看先修鏈長度與轉換成本。力學軌的鏈最長、最剛性，晚入場代價最高；
系統軌的科目跨度大、鏈較鬆，晚轉入相對可行。因此「先通識、後專精」對有意系統軌的人成本低，
對有意力學軌的人成本高。理性策略不是二選一，而是：二年級用試讀課做**有紀錄的實驗**（見
詳解 2 的決策日誌），同時把三軌共同的數學與計算底座修滿——底座是唯一「選錯軌也不浪費」的
投資。

**How to adjudicate (for self-learners)**: Look at prerequisite-chain length and switching costs. The mechanics track's chain is the longest and most rigid, so the cost of late entry is highest; the systems track's subjects span widely and its chain is looser, so transferring in late is relatively feasible. "Breadth first, specialisation later" is therefore cheap for someone intending the systems track and expensive for someone intending the mechanics track. The rational strategy is not either/or, but this: in the second year, use trial subjects as **recorded experiments** (see the decision log in Solution 2), while completing in full the mathematics and computing foundation shared by all three tracks — the foundation is the only investment that "is not wasted even if you choose the wrong track."

### 分歧二：模型可信到什麼程度？（Trust the Model vs. Distrust the Model）

**信任模型的最強論點**：沒有模型就沒有設計。Hardy Cross 1930 年發表彎矩分配法
（moment distribution），讓工程師在沒有電腦的年代也能手算超靜定框架；Stephen Timoshenko
1934 年與 Goodier 合著《Theory of Elasticity》，把彈性力學整理成可教、可算的體系。現代
有限元、計算流體力學與交通仿真延續同一信念：把假設寫成方程，方程至少是可檢查、可重現、
可改進的，而直覺不可。規範中的分項係數更是用大量試驗與失效數據校準出來的集體模型，
個人經驗無法替代其統計基礎。

**The strongest argument for trusting models**: Without models there is no design. In 1930 Hardy Cross published the moment distribution method, letting engineers calculate statically indeterminate frames by hand in an age without computers; in 1934 Stephen Timoshenko, with Goodier, wrote *Theory of Elasticity*, organising elasticity into a teachable, calculable system. Modern finite elements, computational fluid dynamics, and traffic simulation continue the same belief: write the assumptions as equations, and the equations are at least checkable, reproducible, and improvable, whereas intuition is not. The partial factors in codes, moreover, are collective models calibrated against large bodies of test and failure data, and individual experience cannot substitute for their statistical basis.

**懷疑模型的最強論點**：模型錯的方式恰恰是它沒寫出來的部分。Nathan Newmark 1959 年提出
結構動力學的數值積分方法（Newmark-β 法），推進了地震工程的計算能力；但地震災害的歷史
反覆顯示，倒塌多源於模型外的因素——施工偷工、節點細節、土壤液化、維護缺失。環境模型同理：
參數校準得再好，氣候非平穩會讓歷史數據失去代表性。懷疑派主張：模型輸出必須附帶「它沒算
什麼」的清單，且關鍵決策要有獨立的手算數量級檢核與監測回饋，否則精度只是裝飾。

**The strongest argument for distrusting models**: The way a model goes wrong is precisely in the parts it did not write down. In 1959 Nathan Newmark proposed a numerical integration method for structural dynamics (the Newmark-β method), advancing the computational power of earthquake engineering; yet the history of earthquake disasters repeatedly shows that collapses mostly arise from factors outside the model — shoddy construction, connection details, soil liquefaction, absent maintenance. Environmental models are the same: however well the parameters are calibrated, a non-stationary climate strips historical data of representativeness. The sceptics argue that model output must be accompanied by a list of "what it did not calculate," and that key decisions need independent order-of-magnitude hand checks and monitoring feedback, or the precision is mere decoration.

**如何裁決**：兩派其實同意「用模型」，分歧在「用什麼態度讀輸出」。可操作的折衷是三件套：
（1）每個模型結果附單位與數量級手算；（2）敏感度分析指出結論最依賴哪個假設；
（3）為模型外失效預留冗餘與監測。能做到三件套的人，信任與懷疑就從立場之爭變成工作流程。

**How to adjudicate**: The two camps actually agree on "using models"; they differ on "with what attitude to read the output." A workable compromise is a trio: (1) every model result is accompanied by units and an order-of-magnitude hand calculation; (2) a sensitivity analysis identifies which assumption the conclusion depends on most; (3) redundancy and monitoring are reserved for failures outside the model. For someone who can do all three, trust and distrust cease to be a clash of positions and become a workflow.

### 分歧三：工程師是技術專家，還是社會行動者？（Technician vs. Civic Actor）

**技術專家論的最強論點**：工程師的社會契約是「在給定目標下安全、經濟地交付」。目標由業主、
法規與民主程序決定，工程師若把個人價值觀塞進設計，既越權又降低可問責性——出了事，責任
邊界模糊。專業倫理守則強調能力範圍、誠實報告與公眾安全優先，這些都是技術性的美德，
不需要工程師兼任社會改革者。把政治留給政治，工程的公信力恰恰來自中立與可驗證。

**The strongest argument for the technical-expert view**: The engineer's social contract is to "deliver safely and economically against given objectives." Objectives are set by clients, regulations, and democratic processes, and if engineers insert their personal values into designs, they both exceed their authority and reduce accountability — when something goes wrong, the boundary of responsibility is blurred. Professional codes of ethics emphasise working within one's competence, honest reporting, and the priority of public safety; these are technical virtues, and engineers need not double as social reformers. Leave politics to politics; engineering's credibility comes precisely from neutrality and verifiability.

**社會行動者論的最強論點**：目標從來不是「給定」的。修哪條路、保哪個社區、防洪標準定在
多少年一遇，每個參數都分配了風險與資源，假裝中立只是把價值選擇藏進預設值。Jacobs 1961
年批評的都市更新、Carson 1962 年揭露的農藥治理，傷害都發生在「技術上合規」的框架內。
Ostrom 1990 年的研究更顯示，制度設計本身就是工程問題的一部分。既然選擇不可避免，
工程師有責任把取捨攤開、讓受影響者參與，而不是用「業主要求」封口。

**The strongest argument for the civic-actor view**: Objectives are never "given." Which road to build, which community to protect, what return period to set the flood standard at — every parameter allocates risk and resources, and pretending to be neutral merely hides value choices inside default values. The urban renewal Jacobs criticised in 1961 and the pesticide governance Carson exposed in 1962 both caused harm within frameworks that were "technically compliant." Ostrom's 1990 research further shows that institutional design is itself part of the engineering problem. Since choices are unavoidable, engineers have a responsibility to lay the trade-offs open and let those affected participate, rather than silencing discussion with "the client asked for it."

**如何裁決**：看決策的可逆性與分配效應。純技術參數（樑的配筋量）歸專家；涉及風險分配
（防洪標準、路權分配、排放邊界）的參數，工程師的專業義務是呈現選項與後果、記錄假設、
邀請審查——這不是越權，而是把技術專家論最珍視的「可問責性」真正落實。系統軌與環境軌的
課程會反覆逼你面對這條線，力學軌則常在 Capstone 與倫理課才正面相遇；選軌前先想清楚你
願意在哪種場合被質疑。

**How to adjudicate**: Look at the reversibility of the decision and its distributional effects. Purely technical parameters (the reinforcement in a beam) belong to the expert; for parameters involving the allocation of risk (flood standards, road-space allocation, emission boundaries), the engineer's professional duty is to present options and consequences, record assumptions, and invite review — this is not exceeding authority, but genuinely implementing the "accountability" the technical-expert view most cherishes. The systems and environment tracks' subjects will repeatedly force you to face this line, while the mechanics track often meets it head-on only in the Capstone and ethics subjects; before choosing a track, think clearly about in what settings you are willing to be challenged.

```mermaid
sequenceDiagram
  participant S as 學生 Student
  participant T as 試讀課 Trial courses
  participant D as 決策日誌 Decision log
  participant C as CORE 先修鏈
  participant R as REs 限制選修
  participant K as Capstone
  S->>T: 二年級三軌各試一科
  T-->>D: 記錄被懲罰的粗心類型與興趣衰減
  S->>D: 二年級末加權評分宣告軌道
  D-->>C: 鎖定先修鏈順序
  C->>R: CORE 打底後用 REs 加深或補短板
  R->>K: 四年級整合設計與辯護
  K-->>S: 帶著可驗證深度畢業或升學
```

---

## 4. 五個 Deep Dive：把三條軌道拆開看

### Deep Dive 1：Track 1 Environment — 從濃度到生態的尺度跳躍

環境軌的兩個子領域看似一軟一硬：環境生命科學研究微生物、藻類與食物鏈，流體與輸運工程
研究水流、擴散與反應器。把它們綁在一起的，是**尺度跳躍**的能力：同一個氮原子，可以在
細菌的酶裡（微米、秒）、在污水處理廠的曝氣池裡（十米、小時）、在河口的缺氧區裡（公里、
季節）被追蹤。環境工程師的日常，就是在這些尺度之間搬運守恆方程，並承認每一層的本構關係
都帶有生物學的不確定性——微生物群落會演化，速率常數不是常數。

The environment track's two sub-areas look like one soft and one hard: environmental life sciences study microorganisms, algae, and food chains, while fluids and transport engineering studies water flow, diffusion, and reactors. What binds them together is the ability to make **scale jumps**: the same nitrogen atom can be tracked inside a bacterium's enzyme (micrometres, seconds), in the aeration tank of a wastewater treatment plant (tens of metres, hours), and in the hypoxic zone of an estuary (kilometres, seasons). The environmental engineer's daily work is carrying the conservation equations between these scales while admitting that the constitutive relation at every level carries biological uncertainty — microbial communities evolve, and rate constants are not constant.

核心工具是停留時間與反應動力學的配對。反應池體積 V、流量 Q，平均停留時間 θ = V/Q；
一階衰減下出水濃度隨 θ 指數下降。設計的第一步永遠是這條數量級關係，而不是先開軟體。

The core tool is the pairing of residence time with reaction kinetics. For a reactor volume V and flow Q, the mean residence time is θ = V/Q; under first-order decay, the effluent concentration falls exponentially with θ. The first step of design is always this order-of-magnitude relation, not opening the software first.

$$
\theta = \frac{V}{Q}, \qquad C_{\text{out}} = C_{\text{in}}\, e^{-k\theta}
\ \text{（推流式反應器、一階衰減的理想化）}
$$

單位：V 為體積（m³），Q 為流量（m³/s 或 m³/day，須與 k 的時間單位一致），θ 為時間，
C 為濃度（mg/L），k 為衰減速率（1/時間）。
算例：Q = 1,000 m³/day、目標把某污染物從 100 mg/L 降到 10 mg/L、k = 0.5 /day，
則需 θ = ln(10)/0.5 ≈ 4.61 day，V = Qθ ≈ 4,610 m³。若改用完全混合反應器（CSTR），
同一目標需 θ = (C_in/C_out − 1)/k = 9/0.5 = 18 day，體積約 18,000 m³——近四倍。
這個差距就是「流態假設值多少錢」的教科書例子：推流與全混的選擇，先於任何細部設計，
就已決定工程造價的數量級。真實反應池介於兩者之間，用示蹤試驗測停留時間分佈（RTD）
來定位，正是環境軌實驗課要教的手藝。

Units: V is volume (m³), Q is flow (m³/s or m³/day, which must be consistent with the time unit of k), θ is time, C is concentration (mg/L), and k is the decay rate (1/time). Worked example: with Q = 1,000 m³/day, a target of reducing a pollutant from 100 mg/L to 10 mg/L, and k = 0.5 /day, the required θ = ln(10)/0.5 ≈ 4.61 days, so V = Qθ ≈ 4,610 m³. If a completely mixed reactor (CSTR) is used instead, the same target requires θ = (C_in/C_out − 1)/k = 9/0.5 = 18 days, a volume of about 18,000 m³ — nearly four times as much. This gap is the textbook example of "how much a flow-pattern assumption is worth": the choice between plug flow and complete mixing determines the order of magnitude of the construction cost before any detailed design. Real reactors lie between the two, and locating them by measuring the residence time distribution (RTD) with tracer tests is exactly the craft the environment track's laboratory subjects teach.

適合誰：能接受「答案是一條帶信賴區間的曲線」的人；喜歡化學、生物與戶外數據；對法規
（排放標準、飲用水標準）有耐心。不適合誰：需要每個問題都有唯一正確答案、對野外採樣的
髒與慢零容忍的人。出路訊號：水處理、環境修復、氣候適應、公共衛生工程。

Who it suits: people who can accept that "the answer is a curve with a confidence interval"; who like chemistry, biology, and outdoor data; and who have patience for regulations (discharge standards, drinking-water standards). Who it does not suit: people who need every problem to have a unique correct answer and have zero tolerance for the dirt and slowness of field sampling. Career signals: water treatment, environmental remediation, climate adaptation, and public-health engineering.

### Deep Dive 2：Track 2 Mechanics & Materials — 荷載路徑的紀律

力學軌的兩個子領域是同一枚硬幣的兩面：結構設計決定「力往哪裡走」，材料科學決定
「路徑上的每一環能承受多少、如何變形、何時斷裂」。這條軌的紀律感最強，因為物理不談判：
平衡方程不成立，結構就動給你看；應變協調不成立，裂縫就開給你看。

The mechanics track's two sub-areas are two sides of the same coin: structural design decides "where the force goes," and materials science decides "how much each link on the path can bear, how it deforms, and when it fractures." This track has the strongest sense of discipline, because physics does not negotiate: if the equilibrium equations do not hold, the structure moves to show you; if strain compatibility does not hold, cracks open to show you.

入門的第一課通常是樑的撓度，因為它同時考驗荷載、跨度、剛度與使用性四件事：

The first lesson of the introduction is usually beam deflection, because it tests load, span, stiffness, and serviceability all at once:

$$
\delta_{\max} = \frac{5\, w L^4}{384\, E I}
\ \text{（簡支樑、均布荷載、線彈性小撓度）}
$$

單位：δ 為跨中撓度（m），w 為均布荷載（N/m），L 為跨度（m），E 為彈性模量（Pa），
I 為截面慣性矩（m⁴）。
算例：w = 10 kN/m = 10,000 N/m，L = 6 m，鋼材 E = 200 GPa = 2×10¹¹ Pa，
取 I = 8×10⁻⁵ m⁴，則 EI = 1.6×10⁷ N·m²，
δ = 5 × 10,000 × 1,296 / (384 × 1.6×10⁷) = 6.48×10⁷ / 6.144×10⁹ ≈ 0.0105 m，
即約 10.5 mm，約為跨度的 1/570。若使用性限值取 L/360 ≈ 16.7 mm，此樑合格；
但注意 L 的四次方：跨度加倍、其他不變，撓度變 16 倍——這就是為什麼大跨度結構的
控制因素常是剛度而非強度，也是為什麼「把樑做深一點」（I 隨高度三次方增長）
比「換更高強度的鋼」（E 幾乎不變）有效得多。這個直覺值一整個學期的學費。

Units: δ is midspan deflection (m), w is uniformly distributed load (N/m), L is span (m), E is the elastic modulus (Pa), and I is the second moment of area of the section (m⁴). Worked example: w = 10 kN/m = 10,000 N/m, L = 6 m, steel E = 200 GPa = 2×10¹¹ Pa, and taking I = 8×10⁻⁵ m⁴ gives EI = 1.6×10⁷ N·m², so δ = 5 × 10,000 × 1,296 / (384 × 1.6×10⁷) = 6.48×10⁷ / 6.144×10⁹ ≈ 0.0105 m, that is, about 10.5 mm, roughly 1/570 of the span. If the serviceability limit is taken as L/360 ≈ 16.7 mm, this beam passes; but note the fourth power of L: double the span with everything else unchanged and the deflection grows 16-fold — which is why the controlling factor for long-span structures is often stiffness rather than strength, and why "making the beam deeper" (I grows with the cube of the depth) is far more effective than "switching to higher-strength steel" (E barely changes). This intuition is worth a whole semester's tuition.

材料子領域則追問 E 與強度背後的微觀機制：晶體缺陷、位錯運動、混凝土的水化與徐變、
鋼材的脆性轉變溫度。設計規範裡的每個係數，背後都站著一批試驗與幾次事故。
畢業後接 MEng SMD（原文指出的延續路徑）的人，會在這裡把彈性、塑性、穩定與動力學
推到研究深度。

The materials sub-area then interrogates the microscopic mechanisms behind E and strength: crystal defects, dislocation motion, the hydration and creep of concrete, and the brittle transition temperature of steel. Behind every coefficient in the design codes stand a batch of tests and a few accidents. Those who go on to the MEng SMD after graduating (the continuation path the original text identifies) will push elasticity, plasticity, stability, and dynamics to research depth here.

適合誰：喜歡幾何與代數的確定性、願意為符號錯誤付出代價、對「親手算出安全裕度」
有滿足感的人。不適合誰：對細節核對極度不耐煩、只想談概念不想算數字的人——
這條軌的作業會精確地懲罰這種偏好。出路訊號：結構設計、橋梁、岩土、材料研發、
檢測與加固。

Who it suits: people who like the determinacy of geometry and algebra, are willing to pay the price for sign errors, and take satisfaction in "calculating a safety margin with their own hands." Who it does not suit: people extremely impatient with detail-checking who only want to talk concepts and not calculate numbers — this track's assignments will punish that preference precisely. Career signals: structural design, bridges, geotechnics, materials research and development, inspection, and strengthening.

### Deep Dive 3：Track 3 Energy, Transportation & Societal Systems — 與人的行為建模

系統軌的兩個子領域共享一個難題：被建模的對象會讀你的模型並改變行為。交通與城市系統
研究出行選擇、路網均衡與土地使用反饋；能源系統研究發電組合、電網調度與需求響應。
兩者的數學工具高度重疊：最佳化、隨機過程、博弈與均衡、統計推斷。

The systems track's two sub-areas share one difficulty: the thing being modelled reads your model and changes its behaviour. Transportation and urban systems study travel choice, network equilibrium, and land-use feedback; energy systems study generation mix, grid dispatch, and demand response. Their mathematical tools overlap heavily: optimisation, stochastic processes, games and equilibrium, and statistical inference.

能源側的第一個數字是容量因子，它決定「裝機容量」與「實際電量」之間的鴻溝：

The first number on the energy side is the capacity factor, which determines the gulf between "installed capacity" and "actual electricity generated":

$$
E_{\text{annual}} = P_{\text{rated}} \times 8760\ \text{h/yr} \times \text{CF}
$$

單位：E 為年發電量（MWh/yr，若 P 以 MW 計），P_rated 為額定功率，CF 為容量因子（無量綱，
0–1）。算例：100 MW 太陽能電站、CF = 0.15，年發電量 = 100 × 8,760 × 0.15 =
131,400 MWh，約 131 GWh；同容量、CF = 0.9 的電站年發電約 788 GWh，六倍之差。
比較能源方案時只比「每 MW 造價」而不比「每 MWh 成本與時序價值」，是系統軌要根治的
第一種業餘錯誤。第二種錯誤是忽略時序：光伏在正午的電與傍晚尖峰的電價值不同，
儲能與需求響應的價格正來自這個差。

Units: E is annual generation (MWh/yr, if P is in MW), P_rated is rated power, and CF is the capacity factor (dimensionless, 0–1). Worked example: a 100 MW solar plant with CF = 0.15 generates 100 × 8,760 × 0.15 = 131,400 MWh per year, about 131 GWh; a plant of the same capacity with CF = 0.9 generates about 788 GWh per year, a sixfold difference. Comparing energy options only by "cost per MW" and not by "cost per MWh and time-of-delivery value" is the first amateur error the systems track exists to eradicate. The second error is ignoring timing: photovoltaic electricity at noon and electricity at the evening peak have different values, and the price of storage and demand response comes precisely from that difference.

交通側的對應紀律是均衡思維：每個用路者選自己的最短路徑，集體結果是 Wardrop 均衡
（無人能靠單方面改道縮短時間）。政策評估因此不能只算「新路省了幾分鐘」，還要算
誘發需求、土地使用遷移與分配效應（誰的通勤變短、誰的社區被切開）。這正是分歧三
在系統軌每天上演的原因。

The corresponding discipline on the transport side is equilibrium thinking: every road user chooses their own shortest path, and the collective result is the Wardrop equilibrium (no one can shorten their time by unilaterally rerouting). Policy appraisal therefore cannot merely calculate "how many minutes the new road saves"; it must also calculate induced demand, land-use shifts, and distributional effects (whose commute shortens, whose community is cut in two). This is exactly why Disagreement 3 plays out every day in the systems track.

適合誰：對數據、程式與政策介面有興趣、能接受「最優解依賴價值權重」的人。
不適合誰：希望工程問題與政治完全切割的人。出路訊號：交通規劃、能源系統分析、
城市數據、基礎設施投資與政策評估。

Who it suits: people interested in the interface of data, programming, and policy, who can accept that "the optimal solution depends on value weights." Who it does not suit: people who hope engineering problems can be completely severed from politics. Career signals: transport planning, energy systems analysis, urban data, infrastructure investment, and policy appraisal.

### Deep Dive 4：三軌共同的計算底座 — 從手算到數值方法的階梯

無論選哪一軌，現代 CEE 的工作流都是同一條階梯：手算數量級 → 解析模型 → 數值模型 →
數據同化與監測回饋。跳過第一級直接開軟體，是三軌共同的頭號事故原因：軟體不會告訴你
輸入的單位錯了三個數量級，它只會精確地算出錯誤答案。

Whichever track you choose, the modern CEE workflow is the same staircase: order-of-magnitude hand calculation → analytical model → numerical model → data assimilation and monitoring feedback. Skipping the first step and opening the software directly is the number-one cause of accidents shared by all three tracks: the software will not tell you that an input unit is wrong by three orders of magnitude; it will only calculate the wrong answer precisely.

以明渠流速的 Manning 公式為例，手算一分鐘就能建立「這條渠大概多快」的感覺，
之後任何數值模型若給出十倍偏差，立刻可疑：

Take the Manning formula for open-channel flow velocity as an example: one minute of hand calculation builds a feel for "roughly how fast this channel is," after which any numerical model that gives a tenfold deviation is immediately suspect:

$$
V = \frac{1}{n} R^{2/3} S^{1/2}
$$

單位：V 為平均流速（m/s），n 為糙率係數（s/m^(1/3)，工程上常作無量綱使用），
R 為水力半徑（m），S 為能坡（無量綱，m/m）。
算例：混凝土襯砌渠道 n = 0.013，R = 0.5 m，S = 0.001，
V = (1/0.013) × 0.5^(2/3) × √0.001 ≈ 76.9 × 0.63 × 0.0316 ≈ 1.53 m/s。
若斷面面積 2 m²，流量 Q = VA ≈ 3.1 m³/s。這個數字可以立刻拿去對照上游來水量：
若設計洪水是 30 m³/s，這條渠差一個數量級，圖紙或單位必有一錯。手算的價值不在精度，
在於它便宜、透明、且錯誤模式與軟體不同——兩種獨立方法互相核對，是工程品質的基本功。

Units: V is mean velocity (m/s), n is the roughness coefficient (s/m^(1/3), often treated as dimensionless in engineering), R is hydraulic radius (m), and S is energy slope (dimensionless, m/m). Worked example: for a concrete-lined channel with n = 0.013, R = 0.5 m, and S = 0.001, V = (1/0.013) × 0.5^(2/3) × √0.001 ≈ 76.9 × 0.63 × 0.0316 ≈ 1.53 m/s. If the cross-sectional area is 2 m², the flow is Q = VA ≈ 3.1 m³/s. This figure can immediately be checked against the upstream inflow: if the design flood is 30 m³/s, this channel is an order of magnitude short, and either the drawing or the units must be wrong. The value of hand calculation lies not in precision but in being cheap and transparent, with error modes different from the software's — two independent methods checking each other is a basic skill of engineering quality.

數值方法（有限元、有限體積、離散事件仿真、最佳化求解器）的進階紀律是驗證與確認
（verification and validation）：驗證問「方程解對了嗎」（網格收斂、守恆檢查），
確認問「方程選對了嗎」（與實驗／觀測對照）。把兩者混為一談，是研究生階段最常見的
方法論錯誤，三軌皆然。

The advanced discipline of numerical methods (finite elements, finite volumes, discrete-event simulation, optimisation solvers) is verification and validation: verification asks "were the equations solved correctly?" (mesh convergence, conservation checks), while validation asks "were the right equations chosen?" (comparison with experiments and observations). Confusing the two is the most common methodological error at graduate level, in all three tracks alike.

### Deep Dive 5：Capstone 與畢業之後 — 整合、辯護與職業路徑

原文路徑的終點是 Year 4 的 Capstone design / thesis，以及力學軌通往 MEng SMD 的延續。
Capstone 的設計刻意模擬真實工程的「無唯一解」狀態：給定場地、預算、法規與利益相關者，
團隊必須提出方案、算出關鍵數字、申報假設、並在質詢下辯護取捨。評分重心通常不在
「方案是否最優」，而在「取捨是否可辯護、數字是否自洽、風險是否被點名」。

The endpoint of the original path is the Year 4 Capstone design / thesis, and the mechanics track's continuation into the MEng SMD. The Capstone is deliberately designed to simulate real engineering's "no unique solution" state: given a site, a budget, regulations, and stakeholders, the team must propose a scheme, calculate the key numbers, declare its assumptions, and defend its trade-offs under questioning. The grading emphasis is usually not on "whether the scheme is optimal," but on "whether the trade-offs are defensible, the numbers self-consistent, and the risks named."

這裡給自學者一個可遷移的訓練法：每學完一條軌道的一個子領域，就做一次「迷你 Capstone」——
選一個真實場景（你家附近的河段、一座橋、一個路口、一棟樓的能源帳單），用該子領域的工具
做一頁紙的分析：問題定義、守恆量、本構假設、邊界條件、數量級算例、不確定性清單、
以及「如果我是審查者，我會先挑戰哪個假設」。一頁紙的限制強迫你分清主次，這正是
Capstone 與職場溝通共同的核心技能。

Here is a transferable training method for self-learners: each time you finish one sub-area of a track, do a "mini Capstone" — choose a real scene (a river reach near your home, a bridge, an intersection, a building's energy bill) and use that sub-area's tools to produce a one-page analysis: problem definition, conserved quantities, constitutive assumptions, boundary conditions, an order-of-magnitude worked example, a list of uncertainties, and "if I were the reviewer, which assumption would I challenge first." The one-page limit forces you to distinguish the essential from the incidental, which is exactly the core skill shared by the Capstone and workplace communication.

職業路徑上，三軌的畢業生分布在設計院、政府部門、公用事業、科技公司與研究所。
需要提醒的是執照制度：許多司法管轄區要求結構、岩土等涉及公眾安全的設計由註冊工程師
簽署，學位只是入場券，畢業後數年的受監督實務經驗與考試才是執照的門檻。選軌時若目標
是簽署權，應查清目標地區的學歷認可與經驗要求，倒推課程選擇——這是詳解 9 的主題。

On career paths, graduates of the three tracks are spread across design institutes, government departments, utilities, technology companies, and graduate schools. Note the licensing system: many jurisdictions require designs involving public safety, such as structures and geotechnics, to be signed by a registered engineer; the degree is only the admission ticket, and several years of supervised practical experience plus examinations after graduation are the threshold for licensure. If your goal in choosing a track is signing authority, you should check the target region's degree-recognition and experience requirements and work backwards to your subject choices — this is the subject of Solution 9.

```mermaid
stateDiagram-v2
  [*] --> 探索期: Year 2 試讀三軌
  探索期 --> 已宣告: 二年級末決策
  已宣告 --> 深化期: Year 3 CORE 先修鏈
  深化期 --> 專精期: REs 加深或補短板
  專精期 --> 整合期: Year 4 Capstone
  整合期 --> 升學: MEng SMD 或其他研究所
  整合期 --> 執業: 受監督實務與執照考試
  探索期 --> 探索期: 記錄決策日誌再試一科
```

---

## 5. 深度問題（10 條）

以下問題沒有標準答案，但每條都能用本導讀的模型推進到「可辯護的立場」。建議在宣告軌道前
逐條寫下你的初步答案，畢業前再讀一次，看自己的答案如何移動——移動的軌跡就是你的工程教育。

The following questions have no standard answers, but each can be advanced with this guide's mental models to a "defensible position." It is recommended that you write down your preliminary answers one by one before declaring a track, then read them again before graduating to see how your answers have moved — the trajectory of that movement is your engineering education.

1. 若三條軌道只能保留兩條，社會損失最小的是刪哪條？你的判準是人命、經濟、還是不可逆性？

   If only two of the three tracks could be kept, which deletion would cause society the least loss? Is your criterion human life, economics, or irreversibility?

2. 安全係數應該由誰定：工程師、立法者、保險市場、還是受風險影響的社區？為什麼？

   Who should set the factor of safety: engineers, legislators, insurance markets, or the communities exposed to the risk? Why?

3. 一個模型在歷史數據上校準得極好，但在氣候非平穩下失效——責任在建模者、使用者、還是數據？

   A model is calibrated extremely well on historical data but fails under a non-stationary climate — does responsibility lie with the modeller, the user, or the data?

4. 誘發需求使擴容效益歸零時，工程師有義務在報告中點名嗎？即使業主不喜歡聽？

   When induced demand reduces the benefit of widening to zero, do engineers have a duty to name this in their report? Even if the client does not like hearing it?

5. 蘊含碳與運行碳的邊界應該由規範統一，還是由設計者申報並接受挑戰？兩者代價各是什麼？

   Should the boundary between embodied and operational carbon be unified by codes, or declared by the designer and opened to challenge? What does each cost?

6. 冗餘設計花的是業主的錢、救的是陌生人的命——冗餘程度的倫理判準是什麼？

   Redundant design spends the client's money to save strangers' lives — what is the ethical criterion for the degree of redundancy?

7. 若 AI 能自動完成結構計算與交通仿真，工程師不可替代的部分剩下什麼？你的選軌如何對沖？

   If AI can automate structural calculation and traffic simulation, what part of the engineer remains irreplaceable? How does your track choice hedge against this?

8. 環境標準以「濃度」還是「總量」管制更公平？對上下游社區的分配效應有何不同？

   Is it fairer to regulate environmental standards by "concentration" or by "total load"? How do the distributional effects on upstream and downstream communities differ?

9. 執照制度保護公眾，還是保護行業？它對跨軌、跨國執業的阻礙如何權衡？

   Does the licensing system protect the public, or protect the profession? How should its obstruction of cross-track and cross-border practice be weighed?

10. 你願意為哪一種失敗負責到底：慢而分散的、快而集中的、還是系統層面的？這如何決定選軌？

   Which kind of failure are you willing to answer for to the end: the slow and dispersed, the fast and concentrated, or the system-level? How does this determine your track choice?

---

## 6. 詳解 Solutions（10 條，附機制與算例）

### 詳解 1：用加權評分宣告軌道 — 把感覺變成可審計的數字

**機制**：選軌是多準則決策。先列準則（興趣持久度、先修鏈可行性、數學適配、職業目標、
失敗形態耐受度），給權重，再對三軌逐項打分（1–5）。評分不是真理機器，它的價值在於
強迫你把「我好像比較喜歡環境」拆成可爭辯的部件，並暴露權重才是真正的分歧所在。

**Mechanism**: Track choice is a multi-criteria decision. First list the criteria (persistence of interest, prerequisite-chain feasibility, mathematical fit, career goals, tolerance for the failure mode), assign weights, then score each of the three tracks item by item (1–5). Scoring is not a truth machine; its value lies in forcing you to decompose "I seem to like the environment more" into arguable components, and in exposing that the weights are where the real disagreement lies.

**算例**：某學生權重為興趣 0.3、鏈可行性 0.2、數學適配 0.2、職業目標 0.3。
環境軌得分（5,4,3,4）→ 1.5+0.8+0.6+1.2 = 4.1；力學軌（3,3,5,3）→ 0.9+0.6+1.0+0.9 = 3.4；
系統軌（4,4,4,5）→ 1.2+0.8+0.8+1.5 = 4.3。系統軌勝出，但與環境軌只差 0.2——這提示
真正的決策點是「職業目標」權重是否該這麼高。做敏感度分析：若興趣權重升至 0.5、
職業降至 0.1（其餘不變，總和須重新歸一），排名可能翻轉。能指出「我的選擇對哪個權重
敏感」，比選擇本身更重要，因為它告訴你下一步該去收集什麼資訊（例如去實習驗證職業想像）。

**Worked example**: A student's weights are interest 0.3, chain feasibility 0.2, mathematical fit 0.2, and career goals 0.3. The environment track scores (5,4,3,4) → 1.5+0.8+0.6+1.2 = 4.1; the mechanics track (3,3,5,3) → 0.9+0.6+1.0+0.9 = 3.4; the systems track (4,4,4,5) → 1.2+0.8+0.8+1.5 = 4.3. The systems track wins, but leads the environment track by only 0.2 — which suggests the real decision point is whether the "career goals" weight should be this high. Run a sensitivity analysis: if the interest weight rises to 0.5 and career falls to 0.1 (the rest unchanged, with the total renormalised), the ranking may flip. Being able to point to "which weight my choice is sensitive to" matters more than the choice itself, because it tells you what information to collect next (for example, taking an internship to test your career imagination).

**工程含義**：同樣的加權評分法用於方案比選（橋型、水處理工藝、路網方案）。規範與招標
文件常要求評分表公開，理由相同：讓價值判斷可審計，而不是藏在「綜合考慮」四個字裡。

**Engineering implication**: The same weighted-scoring method is used for option appraisal (bridge types, water-treatment processes, road-network schemes). Codes and tender documents often require scoring tables to be published, for the same reason: to make value judgements auditable rather than hiding them inside the four words "comprehensive consideration."

### 詳解 2：決策日誌 — 二年級試讀課如何真正產出資訊

**機制**：試讀課的資訊價值取決於記錄方式。人對「我喜歡這科」的記憶會被期末成績與教師
魅力污染（暈輪效應）。決策日誌要求每週記錄三件事：本週作業懲罰了哪種粗心、我是否自願
多讀了課外材料、這科的問題型態（封閉解／開放設計／數據探索）讓我精力上升還是耗竭。

**Mechanism**: The information value of trial subjects depends on how they are recorded. Human memory of "I like this subject" is contaminated by final grades and teacher charisma (the halo effect). The decision log requires recording three things each week: which kind of carelessness this week's assignments punished, whether I voluntarily read material beyond the syllabus, and whether this subject's problem type (closed-form solution / open-ended design / data exploration) raised or drained my energy.

**算例式判讀**：假設三科期末成績相同，但日誌顯示：環境科你自願追了兩篇河口缺氧的論文，
力學科你只在考試前突擊、且對符號錯誤的挫敗感持續數天，系統科你享受數據作業但討厭
小組政策辯論。那麼「興趣持久度」應給環境最高分，儘管成績打平——因為職業生涯獎勵的是
自願投入的複利，而不是考試爆發力。反之，若日誌顯示你對環境科的野外採樣週週抱怨，
那是「失敗形態耐受度」的負訊號，權重再高也要扣分。

**Worked-example reading**: Suppose the three subjects' final grades are identical, but the log shows that in the environment subject you voluntarily chased down two papers on estuary hypoxia, in the mechanics subject you only crammed before the exam and your frustration at sign errors lasted for days, and in the systems subject you enjoyed the data assignments but hated the group policy debates. Then "persistence of interest" should score highest for the environment, despite the tied grades — because a career rewards the compound interest of voluntary investment, not examination explosiveness. Conversely, if the log shows you complaining every week about the environment subject's field sampling, that is a negative signal for "tolerance of the failure mode," and marks must be deducted however high its weight.

**工程含義**：這與工程監測同理：沒有事前定義的量測計劃，事後數據只能講故事。
先定義指標，再收集證據，是三軌共同的研究紀律。

**Engineering implication**: This is the same principle as engineering monitoring: without a measurement plan defined in advance, after-the-fact data can only tell stories. Defining indicators first and then collecting evidence is a research discipline shared by all three tracks.

### 詳解 3：先修鏈排程 — 為什麼宣告時機是數學問題

**機制**：CORE 科目之間有先修依賴，構成有向無環圖（DAG）。完成時間的下限由最長路徑
（關鍵路徑）決定，與你多努力無關，只與鏈長與開課學期有關。晚宣告的代價不是「少修一科」，
而是關鍵路徑被推遲，尾端科目擠進畢業學期甚至延畢。

**Mechanism**: CORE subjects have prerequisite dependencies among them, forming a directed acyclic graph (DAG). The lower bound on completion time is set by the longest path (the critical path), which has nothing to do with how hard you work and everything to do with chain length and the semesters in which subjects are offered. The cost of declaring late is not "missing one subject," but the critical path being pushed back, so that tail subjects crowd into the graduation semester or even delay graduation.

**算例**：假設力學軌關鍵鏈為：材料力學（秋）→ 結構分析（春）→ 鋼結構（秋）→
結構設計專題（春），共 4 學期且每科只在指定學期開。若二年級春季才修材料力學，
鏈尾落在四年級春季，剛好壓線；若三年級秋季才開始，鏈尾推到畢業後一年。
REs 再多也補不回來，因為它們不在關鍵路徑上。這解釋了原文路徑把「宣告」放在
二年級末：那是讓最長鏈在畢業前走完的最後舒適時點。自學者應把目標軌道的先修圖畫出來，
標出只在單一學期開的科目，那些是排程的「窄門」。

**Worked example**: Suppose the mechanics track's critical chain is: mechanics of materials (autumn) → structural analysis (spring) → steel structures (autumn) → structural design project (spring), four semesters in all, with each subject offered only in its designated semester. If you take mechanics of materials only in the spring of the second year, the tail of the chain lands in the spring of the fourth year, exactly on the line; if you start only in the autumn of the third year, the tail is pushed to a year after graduation. No number of REs can make this up, because they are not on the critical path. This explains why the original path places "declaring" at the end of the second year: that is the last comfortable moment for the longest chain to finish before graduation. Self-learners should draw the prerequisite graph of their target track and mark the subjects offered in only a single semester; those are the "narrow gates" of scheduling.

**工程含義**：專案排程的關鍵路徑法（CPM）是同一數學。學會讀先修圖，等於提前學會
讀施工進度圖——CEE 的課程設計本身就是教材。

**Engineering implication**: The critical path method (CPM) for project scheduling is the same mathematics. Learning to read a prerequisite graph is learning in advance to read a construction programme — the design of the CEE curriculum is itself teaching material.

### 詳解 4：可靠度指標的敏感度 — 品質管制值多少錢

**機制**：承模型三，β 對均值差與標準差的敏感度不同。當 σ_S（荷載離散）主導分母時，
改善施工品質（降 σ_R）收益遞減；反之亦然。先算敏感度，再決定把錢花在「做得更強」
還是「做得更一致」。

**Mechanism**: Continuing from Model 3, β has different sensitivities to the difference of means and to the standard deviations. When σ_S (load scatter) dominates the denominator, improving construction quality (reducing σ_R) yields diminishing returns, and vice versa. Calculate the sensitivities first, then decide whether to spend money on "making it stronger" or "making it more consistent."

**算例**：沿用 μ_R = 500、σ_R = 50、μ_S = 300、σ_S = 60（單位 kN），β ≈ 2.56。
方案 A：加大截面使 μ_R 升至 550，β = 250/78.1 ≈ 3.20，P_f ≈ 0.069%。
方案 B：品質管制使 σ_R 降至 25，β ≈ 3.08（模型三已算），P_f ≈ 0.10%。
方案 C：荷載調查使 σ_S 降至 30（例如實測樓面活載而非套規範值），
β = 200/√(2500+900) = 200/58.3 ≈ 3.43，P_f ≈ 0.030%——最便宜的方案（量測）
反而最有效。結論：不確定性定價之後，「先量測、再加料」常常是理性順序。

**Worked example**: Continuing with μ_R = 500, σ_R = 50, μ_S = 300, and σ_S = 60 (units kN), β ≈ 2.56. Option A: enlarge the section so μ_R rises to 550, giving β = 250/78.1 ≈ 3.20 and P_f ≈ 0.069%. Option B: quality control reduces σ_R to 25, giving β ≈ 3.08 (calculated in Model 3) and P_f ≈ 0.10%. Option C: a load survey reduces σ_S to 30 (for example, measuring actual floor live loads rather than adopting code values), giving β = 200/√(2500+900) = 200/58.3 ≈ 3.43 and P_f ≈ 0.030% — the cheapest option (measurement) turns out most effective. Conclusion: once uncertainty is priced, "measure first, add material later" is often the rational order.

**工程含義**：既有結構評估、橋梁檢測、環境基線調查的價值都可用這條邏輯向業主解釋：
資訊本身能買到安全裕度，而且通常比材料便宜。

**Engineering implication**: The value of existing-structure assessment, bridge inspection, and environmental baseline surveys can all be explained to clients with this logic: information itself can buy safety margin, and it is usually cheaper than material.

### 詳解 5：推流與全混之間 — 停留時間分佈如何修正設計

**機制**：Deep Dive 1 算出理想推流需 4,610 m³、理想全混需 18,000 m³。真實反應池
有死區與短流，實際表現介於兩者之間。用示蹤試驗測出口濃度隨時間的曲線，得到停留時間
分佈，可估計「有效體積比」與短流程度，再決定是加導流牆（改善流態）還是加體積（硬擴容）。

**Mechanism**: Deep Dive 1 calculated that ideal plug flow needs 4,610 m³ and ideal complete mixing needs 18,000 m³. Real reactors have dead zones and short-circuiting, so actual performance lies between the two. Using a tracer test to measure the outlet concentration curve over time gives the residence time distribution, from which the "effective volume ratio" and the degree of short-circuiting can be estimated, and then one decides whether to add guide walls (improving the flow pattern) or add volume (hard expansion).

**算例**：若示蹤結果顯示有效體積只有名義體積的 60%，名義 4,610 m³ 的池實際只相當於
2,766 m³ 推流，出水濃度 C = 100 × exp(−0.5 × 2.766) ≈ 100 × 0.251 ≈ 25 mg/L，
達不到 10 mg/L 目標。此時加導流牆把有效比提升至 85%（有效體積約 3,919 m³），
C ≈ 100 × exp(−1.96) ≈ 14 mg/L，仍差一點；再配合小幅擴容或提高 k（例如改善曝氣、
溫度管理）即可達標。重點是診斷順序：先量流態，再決定花錢方式，避免把錢倒進死區。

**Worked example**: If tracer results show the effective volume is only 60% of the nominal volume, a nominally 4,610 m³ tank is effectively equivalent to only 2,766 m³ of plug flow, and the effluent concentration is C = 100 × exp(−0.5 × 2.766) ≈ 100 × 0.251 ≈ 25 mg/L, failing the 10 mg/L target. Adding guide walls to raise the effective ratio to 85% (effective volume about 3,919 m³) gives C ≈ 100 × exp(−1.96) ≈ 14 mg/L, still slightly short; combined with a small expansion or a higher k (for example, improved aeration or temperature management), the target can be met. The point is the diagnostic order: measure the flow pattern first, then decide how to spend money, rather than pouring money into dead zones.

**工程含義**：同一邏輯適用於室內通風（換氣效率）、水庫沉降、交通瓶頸：名義容量與
有效容量之間的差距，往往是改善的槓桿點。

**Engineering implication**: The same logic applies to indoor ventilation (air-change efficiency), reservoir sedimentation, and traffic bottlenecks: the gap between nominal and effective capacity is often the lever point for improvement.

### 詳解 6：撓度控制與強度控制的分野 — 為什麼大跨度先輸給剛度

**機制**：承 Deep Dive 2，撓度隨 L⁴ 增長，彎矩只隨 L² 增長（均布荷載下 M = wL²/8）。
跨度放大時，撓度（使用性）比彎矩（強度）惡化得快。因此短跨構件常由強度控制，
長跨構件常由剛度控制，設計策略隨之翻轉：前者換高強材料有效，後者必須改幾何（加深、
預拱、改結構體系）。

**Mechanism**: Continuing from Deep Dive 2, deflection grows with L⁴ while bending moment grows only with L² (under uniform load, M = wL²/8). As span increases, deflection (serviceability) deteriorates faster than bending moment (strength). Short-span members are therefore often controlled by strength and long-span members by stiffness, and the design strategy flips accordingly: for the former, switching to high-strength material works; for the latter, the geometry must change (deepening, camber, or a different structural system).

**算例**：原例 L = 6 m、δ ≈ 10.5 mm（L/570）、M_max = 10 × 36/8 = 45 kN·m。
若跨度加倍至 12 m、w 與截面不變，M 變 4 倍至 180 kN·m，δ 變 16 倍至約 168 mm
（L/71），遠超 L/360 ≈ 33 mm 的限值。即使換用兩倍強度的鋼材解決強度，E 不變、
δ 仍是 168 mm，使用性依然不合格；把樑高加倍（I 約變 8 倍，粗略估計）則 δ 降至
約 21 mm，合格。這就是為什麼橋梁與大跨屋蓋的圖紙上，幾何形態本身就是結構設計，
材料牌號只是配角。

**Worked example**: In the original example, L = 6 m, δ ≈ 10.5 mm (L/570), and M_max = 10 × 36/8 = 45 kN·m. If the span doubles to 12 m with w and the section unchanged, M grows fourfold to 180 kN·m and δ grows sixteenfold to about 168 mm (L/71), far exceeding the L/360 ≈ 33 mm limit. Even using steel of twice the strength to solve the strength problem leaves E unchanged and δ still 168 mm, so serviceability still fails; doubling the beam depth (I grows roughly eightfold, as a rough estimate) reduces δ to about 21 mm, which passes. This is why, on drawings of bridges and long-span roofs, the geometry itself is the structural design and the material grade is only a supporting actor.

**工程含義**：選軌的隱喻也成立：決定成敗的常是「結構」（先修鏈、習慣、環境），
而不是「材料強度」（單次考試的爆發力）。

**Engineering implication**: The metaphor for track choice also holds: what decides success or failure is often the "structure" (prerequisite chains, habits, environment), not the "material strength" (explosive performance in a single examination).

### 詳解 7：誘發需求的均衡計算 — 擴容效益何時歸零

**機制**：承模型四，需求是行程時間的函數。設需求彈性使流量隨時間下降而上升，
均衡點由 BPR 曲線與需求曲線交點決定。評估擴容必須解聯立，而不是固定流量算省時。

**Mechanism**: Continuing from Model 4, demand is a function of travel time. If demand elasticity makes flow rise as time falls, the equilibrium point is determined by the intersection of the BPR curve and the demand curve. Appraising widening requires solving them simultaneously, not calculating time savings at fixed flow.

**算例（簡化）**：t₀ = 30 min，初始 v/c = 1.2，t ≈ 39.3 min。擴容使 c 提高 25%，
若 v 不變，v/c = 0.96，t = 30 × [1 + 0.15 × 0.849] ≈ 33.8 min，省 5.5 min。
但若需求對時間的彈性使 v 上升 15%，新 v/c = 1.2 × 1.15 / 1.25 = 1.104，
t = 30 × [1 + 0.15 × 1.485] ≈ 36.7 min，只省 2.6 min——一半效益被誘發需求吃掉，
且總車公里與排放上升。若同時實施擁堵費把 v 壓回原水平，則省時效益保全，
收費收入還可補貼公交。結論不是「不要擴容」，而是「擴容必須與需求管理打包評估」，
單獨評估擴容在方法上就是錯的。

**Worked example (simplified)**: t₀ = 30 min, initial v/c = 1.2, so t ≈ 39.3 min. Widening raises c by 25%; if v is unchanged, v/c = 0.96 and t = 30 × [1 + 0.15 × 0.849] ≈ 33.8 min, saving 5.5 min. But if the elasticity of demand with respect to time makes v rise by 15%, the new v/c = 1.2 × 1.15 / 1.25 = 1.104 and t = 30 × [1 + 0.15 × 1.485] ≈ 36.7 min, saving only 2.6 min — half the benefit is eaten by induced demand, while total vehicle-kilometres and emissions rise. If congestion charging is implemented at the same time to press v back to its original level, the time-saving benefit is preserved and the charging revenue can subsidise public transport. The conclusion is not "do not widen," but "widening must be appraised as a package with demand management"; appraising widening alone is methodologically wrong.

**工程含義**：能源側的反彈效應、水資源側的「節水後擴大灌溉面積」是同一機制。
凡是供給側介入，都要問需求側如何回應。

**Engineering implication**: The rebound effect on the energy side and "expanding irrigated area after saving water" on the water-resources side are the same mechanism. For every supply-side intervention, ask how the demand side will respond.

### 詳解 8：生命週期邊界的敏感度 — 電網假設如何翻轉設計結論

**機制**：承模型五，蘊含碳是當下確定的排放，運行碳是未來數十年的流量，取決於電網
脫碳速度。比較「高蘊含、低運行」與「低蘊含、高運行」兩方案時，結論隨電網假設翻轉，
必須做情境分析而非單點結論。

**Mechanism**: Continuing from Model 5, embodied carbon is emissions determined in the present, while operational carbon is a flow over future decades that depends on the speed of grid decarbonisation. When comparing a "high embodied, low operational" option with a "low embodied, high operational" one, the conclusion flips with the grid assumption, so scenario analysis is required rather than a single-point conclusion.

**算例（假設數字）**：方案甲蘊含碳 300 t、年運行碳初始 10 t；方案乙蘊含碳 150 t、
年運行碳初始 16 t。若電網不脫碳，50 年總量：甲 = 300 + 500 = 800 t，
乙 = 150 + 800 = 950 t，甲勝。若電網線性脫碳、20 年後運行碳降為零（簡化），
運行碳總量約為三角形面積：甲 ≈ 0.5 × 10 × 20 = 100 t，總量 400 t；
乙 ≈ 0.5 × 16 × 20 = 160 t，總量 310 t，乙勝。同一對方案，結論完全翻轉。
專業報告應同時呈現兩種情境，並指出「若相信快速脫碳，選乙；若不信，選甲」，
把判斷交還給決策者，而不是用單一假設偷渡結論。

**Worked example (assumed figures)**: Option A has embodied carbon of 300 t and initial operational carbon of 10 t per year; Option B has embodied carbon of 150 t and initial operational carbon of 16 t per year. If the grid does not decarbonise, the 50-year totals are: A = 300 + 500 = 800 t and B = 150 + 800 = 950 t, so A wins. If the grid decarbonises linearly and operational carbon falls to zero after 20 years (simplified), total operational carbon is approximately the area of a triangle: A ≈ 0.5 × 10 × 20 = 100 t, for a total of 400 t; B ≈ 0.5 × 16 × 20 = 160 t, for a total of 310 t, so B wins. For the same pair of options, the conclusion flips completely. A professional report should present both scenarios and state plainly, "if you believe in rapid decarbonisation, choose B; if not, choose A," returning the judgement to the decision-maker rather than smuggling the conclusion in through a single assumption.

**工程含義**：折現率對成本效益分析的作用相同：參數即價值判斷。申報參數、
呈現敏感度，是工程師對抗「假設偷渡」的唯一武器。

**Engineering implication**: The discount rate plays the same role in cost–benefit analysis: parameters are value judgements. Declaring parameters and presenting sensitivities is the engineer's only weapon against "assumption smuggling."

### 詳解 9：執照與學歷認可 — 倒推課程選擇

**機制**：執業資格通常由三段組成：認可學位、受監督實務經驗、專業考試。
三軌中力學軌（尤其結構、岩土）與公眾安全的簽署責任綁得最緊，學歷認可的細節
（例如是否修滿指定的結構設計學分）直接影響畢業後能否進入執照通道。
環境與系統軌的執照需求因地區與職位而異，許多崗位以研究所學位或專業認證為門檻。

**Mechanism**: Professional qualification usually consists of three parts: a recognised degree, supervised practical experience, and professional examinations. Of the three tracks, the mechanics track (especially structures and geotechnics) is bound most tightly to signing responsibility for public safety, and the details of degree recognition (for example, whether the designated structural design credits have been completed) directly affect whether one can enter the licensing channel after graduation. Licensing requirements for the environment and systems tracks vary by region and position, with many posts taking a graduate degree or professional certification as the threshold.

**算例式規劃**：假設目標地區要求認可學位中包含若干設計學分，而你的 REs 恰好可以
用來補齊——那麼 REs 的選擇就不是自由選修，而是執照倒推的結果：102–126 Units 中
約 8–12 Units（約一科）應預留給認可要求。反之，若目標是研究所，REs 應倒推
目標實驗室的先修（例如進階力學、統計、程式）。兩種倒推都比「哪科時間表比較好」
更值得決定 REs 的去向。原文指出 MEng SMD 是力學軌的延續，正是這種倒推的範例：
先定終點，再排路徑。

**Worked-example planning**: Suppose the target region requires the recognised degree to include a certain number of design credits, and your REs happen to be usable to fill them — then the choice of REs is not free electives but the result of working backwards from licensing: about 8–12 Units (roughly one subject) of the 102–126 Units should be reserved for recognition requirements. Conversely, if the goal is graduate school, REs should be worked backwards from the target laboratory's prerequisites (for example, advanced mechanics, statistics, programming). Both kinds of backward planning deserve to decide where REs go far more than "which subject has a nicer timetable." The original text's identification of the MEng SMD as the mechanics track's continuation is exactly an example of this backward planning: fix the endpoint first, then arrange the path.

**工程含義**：基礎設施規劃同理：先定服務標準與法規邊界，再談方案。順序顛倒，
是新手與資深者最穩定的區別。

**Engineering implication**: Infrastructure planning works the same way: fix the service standard and regulatory boundary first, then discuss options. Reversing the order is the most stable difference between novices and experienced practitioners.

### 詳解 10：把三軌裝回同一個專案 — 氣候適應的整合演練

**機制**：真實專案同時動用三軌。以沿海社區防洪為例：環境軌算降雨—逕流與水質
（暴雨把污染物沖入海灣），力學軌算堤防與泵站的結構與地基（有效應力、滲流、抗震），
系統軌算疏散路網、保險定價與土地使用管制（堤防效應下 floodplain 開發是否被誘發）。
任何一軌缺席，專案都會以該軌的失敗形態出事。

**Mechanism**: Real projects use all three tracks at once. Take coastal community flood protection as an example: the environment track calculates rainfall–runoff and water quality (storms washing pollutants into the bay), the mechanics track calculates the structures and foundations of levees and pumping stations (effective stress, seepage, seismic resistance), and the systems track calculates evacuation road networks, insurance pricing, and land-use control (whether floodplain development is induced under the levee effect). If any one track is absent, the project will fail in that track's failure mode.

**算例（數量級）**：設計暴雨 100 mm/hr、匯水面積 2 km²、逕流係數 0.8，
洪峰流量用合理化公式 Q = CiA：i = 100 mm/hr ≈ 2.78×10⁻⁵ m/s，
A = 2×10⁶ m²，Q ≈ 0.8 × 2.78×10⁻⁵ × 2×10⁶ ≈ 44.4 m³/s。
這個流量決定泵站與渠道規模（環境＋流體）；堤防高度還要加海平面上升與波浪爬高，
地基承載與滲流穩定決定斷面（力學）；而「保護標準定為多少年一遇、保護誰、
保費如何分攤」決定專案能否通過審批與融資（系統）。一頁紙寫完這三段，
你就完成了迷你 Capstone 的骨架。

**Worked example (order of magnitude)**: For a design storm of 100 mm/hr, a catchment area of 2 km², and a runoff coefficient of 0.8, the peak flow by the rational formula Q = CiA is: i = 100 mm/hr ≈ 2.78×10⁻⁵ m/s and A = 2×10⁶ m², so Q ≈ 0.8 × 2.78×10⁻⁵ × 2×10⁶ ≈ 44.4 m³/s. This flow determines the scale of pumping stations and channels (environment + fluids); levee height must also add sea-level rise and wave run-up, while foundation bearing capacity and seepage stability determine the cross-section (mechanics); and "what return period to set the protection standard at, whom to protect, and how to share the insurance premiums" determines whether the project can pass approval and financing (systems). Write these three paragraphs on one page and you have completed the skeleton of a mini Capstone.

$$
Q = C\, i\, A
$$

單位：Q 為洪峰流量（m³/s），C 為逕流係數（無量綱），i 為降雨強度（m/s），
A 為匯水面積（m²）。合理化公式適用於小流域與初步估算，大流域須用水文模型
並申報其假設——這正是模型二與模型五的共同提醒：公式的適用域就是它的邊界申報。

Units: Q is peak flow (m³/s), C is the runoff coefficient (dimensionless), i is rainfall intensity (m/s), and A is catchment area (m²). The rational formula suits small catchments and preliminary estimates; large catchments require hydrological models with their assumptions declared — this is exactly the shared reminder of Models 2 and 5: a formula's domain of applicability is its boundary declaration.

**工程含義**：選軌是選主修，不是選眼罩。畢業後最有價值的工程師，往往是能在自己
軌道深耕、同時聽得懂另外兩軌語言的人。本導讀的三軌對照表，就是為這種雙語能力
打的底。

**Engineering implication**: Choosing a track is choosing a major, not choosing blinkers. The most valuable engineers after graduation are often those who can cultivate depth in their own track while understanding the language of the other two. This guide's three-track comparison table is the foundation laid for exactly that bilingual ability.

```mermaid
gantt
  title 四年自學與選軌時程 Four-year plan
  dateFormat YYYY-MM
  section 探索
  三軌試讀與決策日誌 :a1, 2026-09, 9M
  宣告軌道 :milestone, 2027-05, 0d
  section 深化
  CORE 先修鏈 :a2, 2027-09, 18M
  REs 加深與補短板 :a3, 2028-09, 12M
  section 整合
  Capstone 設計與辯護 :a4, 2029-09, 9M
  升學或執業申請 :a5, 2030-01, 5M
```

```mermaid
pie title Core 學分結構示意 Units composition
  "CORE 核心下限 54" : 54
  "REs 限制選修下限 48" : 48
  "策略儲備空間約 24" : 24
```
