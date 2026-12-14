# Energy, Transportation & Societal Systems Track — 深度導讀與課程索引

**MIT Civil and Environmental Engineering (CEE) | Track 3 | Systems Engineering**
**能源、交通與社會系統（Energy, Transportation and Societal Systems）**

> 本頁不是課程名稱清單的複述，而是一張「如何思考系統」的地圖。
> 讀完之後，你應該能夠回答：為甚麼擴建道路有時反而更塞車？
> 為甚麼電網、交通網與城市土地利用不能分開設計？
> 為甚麼一個在數學上最優的方案，在社會上可能完全推行不了？
> 這三條問題，正是本 track 五門課共同圍繞的核心。
>
> This page is not a restatement of a list of course names, but a map of how to think about systems. After reading it, you should be able to answer: why does expanding roads sometimes make congestion worse? Why can the power grid, the transport network, and urban land use not be designed separately? Why might a scheme that is mathematically optimal be completely unimplementable in society? These three questions are precisely the core around which the five courses in this track revolve.

---

## 1. 課程地圖 Course Map（保留原索引清單）

| File | Course | Title | Units | Type |
|---|---|---|---|---|
| [01_1.041_Transportation_Systems.md](01_1.041_Transportation_Systems.md) | 1.041[J] | Transportation: Foundations and Methods | 12 | Core |
| [02_15.053_Optimization_Methods.md](02_15.053_Optimization_Methods.md) | 15.053 | Optimization Methods in Business Analytics | 12 | Core |
| [03_1.024_ML_Sustainable_Systems.md](03_1.024_ML_Sustainable_Systems.md) | 1.024 | Machine Learning for Sustainable Systems | 6 | Elective |
| [04_1.275_Business_Operations_Analytics.md](04_1.275_Business_Operations_Analytics.md) | 1.275[J] | Business and Operations Analytics | 6 | Elective |
| [05_1.C51_ML_Sustainable_Systems_Grad.md](05_1.C51_ML_Sustainable_Systems_Grad.md) | 1.C51 | Machine Learning for Sustainable Systems (Grad) | 6 | Elective |

### 1.1 每門課在系統中的位置

- **1.041 Transportation: Foundations and Methods（交通運輸：基礎與方法）**
  建立需求、供給、網絡、均衡與政策評估的語言。
  它問的是：人為甚麼出行、選哪條路、坐哪種交通工具，
  以及政府改變價格或容量之後，整個系統如何重新平衡。

  It establishes the language of demand, supply, networks, equilibrium, and policy evaluation. It asks: why do people travel, which route do they choose, and which mode of transport do they take, and after the government changes prices or capacity, how does the whole system rebalance?

- **15.053 Optimization Methods in Business Analytics（優化方法）**
  提供「在限制之下作最好決定」的數學工具：線性規劃、整數規劃、
  網絡流、非線性優化。它問的是：目標函數寫甚麼、限制寫甚麼、
  以及最優解對參數變化有多敏感。

  It provides the mathematical tools for making the best decision under constraints: linear programming, integer programming, network flows, and nonlinear optimization. It asks: what should the objective function be, what should the constraints be, and how sensitive is the optimal solution to changes in parameters?

- **1.024 / 1.C51 Machine Learning for Sustainable Systems（可持續系統機器學習）**
  用數據學習預測模型：需求預測、能源負荷、排放估算、異常偵測。
  本科版（1.024）重應用，研究生版（1.C51）重方法深度與不確定性量化。
  它問的是：模型在訓練數據以外還成立嗎？

  It uses data to learn predictive models: demand forecasting, energy load, emissions estimation, and anomaly detection. The undergraduate version (1.024) emphasises applications, while the graduate version (1.C51) emphasises methodological depth and uncertainty quantification. It asks: does the model still hold outside the training data?

- **1.275 Business and Operations Analytics（商業與營運分析）**
  把優化與統計放回真實組織：排班、庫存、定價、服務網絡設計。
  它問的是：一個模型要怎樣才能被營運者真正使用，而不是只在論文中漂亮。

  It puts optimization and statistics back into real organisations: scheduling, inventory, pricing, and service network design. It asks: how can a model be genuinely used by operators, rather than merely looking elegant in a paper?

### 1.2 為甚麼這五門課屬於同一條 track？

因為能源、交通與城市本質上是同一個耦合系統（coupled system）：

Because energy, transport, and cities are essentially one and the same coupled system:

1. 交通需求決定能源需求：出行距離、車輛類型與充電時間決定電網負荷曲線。

   Transport demand determines energy demand: travel distance, vehicle type, and charging time determine the power grid load curve.

2. 能源價格改變交通行為：油價、電價與碳價改變出行模式選擇（mode choice）。

   Energy prices change transport behaviour: fuel prices, electricity prices, and carbon prices change mode choice.

3. 土地利用同時決定兩者：密度與混合用途縮短出行距離，
   也改變建築供暖、製冷與配電網絡的經濟性。

   Land use determines both at once: density and mixed use shorten travel distances, and also change the economics of building heating, cooling, and distribution networks.

4. 政策在三者之間傳遞衝擊：擁擠收費改變出行時間分布，
   進而改變充電高峰，進而改變發電組合與排放。

   Policy transmits shocks among all three: congestion charging changes the distribution of travel times, which in turn changes charging peaks, which in turn changes the generation mix and emissions.

只懂結構力學的工程師設計一座橋；懂系統的工程師還要問：
這座橋通車之後，兩岸的房價、出行量、排放與巴士班次會怎樣變？
後者正是 Track 3 訓練的能力。

An engineer who understands only structural mechanics designs a bridge; an engineer who understands systems also asks: after this bridge opens to traffic, how will house prices, travel volumes, emissions, and bus frequencies on the two banks change? The latter is precisely the capability that Track 3 trains.

```mermaid
mindmap
  root((Track 3 系統工程))
    交通 Transportation
      需求 Demand
      網絡均衡 Equilibrium
      模式選擇 Mode choice
    能源 Energy
      電網負荷 Load
      充電 Charging
      碳排放 Emissions
    決策方法 Methods
      優化 Optimization
      機器學習 ML
      營運分析 Operations
    社會 Societal
      公平 Equity
      政策 Policy
      行為 Behaviour
```

---

## 2. 先修鏈 Prerequisite Chain

原文的先修鏈如下，本導讀保留並逐段解釋其邏輯：

The original prerequisite chain is as follows; this guide retains it and explains its logic step by step:

```text
18.03 Differential Equations（微分方程）
     ↓
1.041 Transportation Systems (Core)
     ↓
1.022 Network Models（網絡模型）(Core)
     ↓
15.053 Optimization Methods
     ↓
1.024 / 1.C51 ML for Sustainable Systems
```

- **18.03 Differential Equations**：系統隨時間演化需要微分方程。
  車流守恆、排隊長度、電池荷電狀態（state of charge），
  全部是「存量 = 流入 − 流出」的動態方程。

  The evolution of a system over time requires differential equations. Traffic flow conservation, queue length, and battery state of charge are all dynamic equations of the form 'stock = inflow − outflow'.

- **1.041**：先理解被建模的對象——交通需求與網絡均衡，
  否則優化只會把錯誤的問題解得非常精確。

  First understand the object being modelled — transport demand and network equilibrium — otherwise optimization will only solve the wrong problem very precisely.

- **1.022 Network Models**：圖論（graph theory）、最短路徑、
  最大流、網絡均衡，是交通與能源網絡的共同數學骨架。

  Graph theory, shortest paths, maximum flow, and network equilibrium form the shared mathematical skeleton of transport and energy networks.

- **15.053**：在網絡與需求之上作資源分配與設計決策。

  On top of networks and demand, make resource allocation and design decisions.

- **1.024 / 1.C51**：最後才用機器學習處理數據驅動的預測與控制，
  因為沒有前面的結構理解，ML 模型很容易學到相關性而非因果性。

  Only at the end use machine learning for data-driven prediction and control, because without the preceding structural understanding, ML models easily learn correlation rather than causality.

```mermaid
flowchart TD
    A[18.03 微分方程<br/>動態與守恆] --> B[1.041 交通系統<br/>需求與均衡]
    B --> C[1.022 網絡模型<br/>圖論與流]
    C --> D[15.053 優化方法<br/>受限決策]
    D --> E[1.024 / 1.C51 機器學習<br/>數據驅動預測]
    E --> F[1.275 營運分析<br/>落地到組織]
    F --> G[綜合設計<br/>能源-交通-城市]
```

### 2.1 自學路徑 Self-Study Paths（保留原索引）

- **Bachelor（本科）**：Systems core → Transportation / Optimization electives。
  建議順序：1.041 → 15.053 → 1.024，先建立均衡與優化直覺，再碰 ML。

  Systems core → Transportation / Optimization electives. Suggested order: 1.041 → 15.053 → 1.024 — first build intuition about equilibrium and optimization, then tackle ML.

- **MEng DSES**：ML + Data Science + Operations Analytics。
  建議順序：15.053 → 1.C51 → 1.275，重點在可部署的決策系統。

  ML + Data Science + Operations Analytics. Suggested order: 15.053 → 1.C51 → 1.275, with the emphasis on deployable decision systems.

- **MEng SMD**：Not in this track; use MEng SMD directory。
  結構力學與設計（Structural Mechanics and Design）是另一條 track，
  與本 track 的交集在基礎設施全生命週期與韌性（resilience）。

  Not in this track; use the MEng SMD directory. Structural Mechanics and Design is a different track, and its intersection with this track lies in infrastructure life cycle and resilience.

- **Professional（專業進修）**：Transportation Planning / Operations Research /
  Smart Cities。建議以一個真實城市問題貫穿五門課，例如
  「為某區設計電動巴士充電排程，同時控制電網高峰與班次可靠性」。

  Transportation Planning / Operations Research / Smart Cities. It is recommended to thread one real urban problem through all five courses, for example 'design an electric bus charging schedule for a district while simultaneously controlling grid peaks and service reliability'.

---

## 3. 關鍵概念雙語對照表 Bilingual Glossary

| English | 中文 | 一句話定義 | 在本 track 的用法 |
|---|---|---|---|
| Demand | 需求 | 人想完成活動而產生的出行或用能意願 | 四階段模型起點 |
| Supply / Capacity | 供給／容量 | 系統在單位時間可服務的最大流量 | 道路、電網、班次 |
| Equilibrium | 均衡 | 無人想單方面改變選擇的狀態 | Wardrop 用戶均衡 |
| User equilibrium | 用戶均衡 | 每位使用者選對自己最快的路 | 交通分配基準 |
| System optimum | 系統最優 | 總成本最低的流量分布 | 擁擠收費的理論目標 |
| Congestion | 擁擠 | 流量接近容量時延誤急升 | BPR 函數描述 |
| Induced demand | 誘發需求 | 擴容降低成本後新增的出行 | 解釋擴路失效 |
| Mode choice | 模式選擇 | 在私家車、巴士、步行等之間選擇 | Logit 模型 |
| Generalized cost | 廣義成本 | 時間、金錢、舒適度合併的成本 | 需求模型核心變量 |
| Optimization | 優化 | 在限制下最大化或最小化目標 | 15.053 主線 |
| Objective function | 目標函數 | 決策者真正想改善的量 | 寫錯則全盤皆錯 |
| Constraint | 約束／限制 | 不可違反的物理或制度邊界 | 容量、預算、安全 |
| Dual variable / Shadow price | 對偶變量／影子價格 | 放寬一單位限制的邊際價值 | 定價與投資排序 |
| Externality | 外部性 | 決策者不承擔的成本或收益 | 排放、擁擠、噪音 |
| Marginal cost | 邊際成本 | 多服務一單位的增量成本 | 擁擠定價基礎 |
| Stochastic | 隨機的 | 含不可完全預測的波動 | 需求、風光出力 |
| Robustness | 穩健性 | 參數偏離時方案仍可接受 | 情景規劃 |
| Resilience | 韌性 | 受衝擊後恢復服務的能力 | 颱風、故障、疫情 |
| Life-cycle assessment | 全生命週期評估 | 從製造到報廢的總影響 | 車輛與基建比較 |
| Carbon intensity | 碳強度 | 每單位能源或服務的排放 | Kaya 恆等式 |
| Rebound effect | 回彈效應 | 效率提升被用量增加抵消 | Jevons 悖論 |
| Equity | 公平性 | 成本與收益在人群間的分布 | 收費政策成敗關鍵 |
| Feedback loop | 反饋迴路 | 輸出反過來影響輸入 | 系統動力學 |
| Digital twin | 數字孿生 | 與實體系統同步的仿真模型 | 營運與預測維護 |

---

## 4. 五個核心心智模型 Core Mental Models

### 模型一：均衡而非靜態——系統會自己重新平衡

專家從不問「這條新路能分擔多少車」，而是問
「所有人重新選路之後，新的均衡是甚麼」。
John Wardrop 1952 提出用戶均衡原則：均衡時，
所有被使用的路徑旅行時間相等，且不大於未被使用路徑的時間；
沒有任何一位駕駛者能靠單方面改道而更快到達。
這與 John Nash 1950 的均衡概念同源：個體理性不等於集體最優。

Experts never ask 'how many vehicles can this new road absorb', but rather 'after everyone re-chooses their route, what is the new equilibrium?' John Wardrop proposed the user equilibrium principle in 1952: at equilibrium, all used routes have equal travel times, no greater than the time on unused routes; no driver can arrive faster by unilaterally changing route. This shares its roots with John Nash's 1950 equilibrium concept: individual rationality does not equal collective optimality.

工程含義：評估任何擴容、收費或新線方案，
都必須解新的均衡，而不是把現有流量機械地搬過去。
忽略這一步，是交通預測最常見、也最昂貴的錯誤。

The engineering implication: evaluating any capacity expansion, charging, or new-line scheme requires solving for the new equilibrium, rather than mechanically transferring existing flows across. Ignoring this step is the most common, and most expensive, error in transport forecasting.

### 模型二：邊際思維——決定由邊際成本而非平均成本驅動

第 1,000 輛車加入一條接近飽和的道路，
它自己承受的延誤，遠小於它加給其他 999 輛車的延誤總和。
社會邊際成本（marginal social cost）高於私人邊際成本的差額，
就是擁擠外部性，也是擁擠收費的理論依據。
同理，電網在高峰多一度電的邊際排放，
取決於當時被調度的邊際機組，而不是全天平均排放因子。

When the 1,000th vehicle joins a road that is close to saturation, the delay it itself bears is far smaller than the sum of the delays it imposes on the other 999 vehicles. The amount by which marginal social cost exceeds private marginal cost is the congestion externality, and also the theoretical basis for congestion charging. Likewise, the marginal emissions of one extra unit of electricity at peak times depend on the marginal generating unit dispatched at that moment, not on the all-day average emission factor.

### 模型三：受限優化——先寫對問題，再求解

George Dantzig 1947 發展的單純形法（simplex method）讓線性規劃可解，
Richard Bellman 1957 的動態規劃（dynamic programming）處理序貫決策。
但專家都知道：求解器（solver）從不犯錯，建模者經常犯錯。
目標函數漏掉公平性，最優解就會系統性地犧牲弱勢群體；
限制漏掉充電樁功率上限，排程在紙上可行、在現場跳閘。

The simplex method developed by George Dantzig in 1947 made linear programming solvable, and Richard Bellman's dynamic programming of 1957 handles sequential decisions. But experts all know: the solver never makes mistakes; the modeller often does. If the objective function omits equity, the optimal solution will systematically sacrifice disadvantaged groups; if the constraints omit the charger power limit, the schedule is feasible on paper and trips the breaker on site.

### 模型四：反饋與存量流量——今天的決定改變明天的需求

Jay Forrester 1971 與 Donella Meadows 1972 的系統動力學傳統提醒我們：
道路容量、車輛保有量、土地利用、出行習慣都是存量（stock），
以年甚至十年為時間常數緩慢變化。
短期評估看見擴路紓緩擁擠；長期反饋卻是誘發需求、
郊區蔓延與更高的人均出行距離。William Stanley Jevons 1865
在《煤炭問題》中已指出效率提升可增加總消耗，
即後世所稱的 Jevons 悖論／回彈效應。

The systems dynamics tradition of Jay Forrester in 1971 and Donella Meadows in 1972 reminds us: road capacity, vehicle ownership, land use, and travel habits are all stocks, changing slowly with time constants of years or even decades. Short-term evaluation sees road expansion relieving congestion; the long-term feedback is induced demand, suburban sprawl, and higher per-capita travel distance. William Stanley Jevons already pointed out in The Coal Question in 1865 that efficiency gains can increase total consumption, namely what later generations call the Jevons paradox / rebound effect.

### 模型五：不確定性下決策——預測是分布，不是數字

需求、油價、電池成本、風光出力都不是定值。
專家用情景（scenario）、隨機規劃（stochastic programming）
與穩健優化（robust optimization）表達「我們不知道甚麼」，
並偏好在多數情景下都不差的方案，
而非在單一預測下最優、預測一錯就崩潰的方案。
Elinor Ostrom 1990 對公共資源治理的研究進一步指出：
制度規則與監測機制本身，就是不確定性管理的一部分。

Demand, fuel prices, battery costs, and wind and solar output are none of them fixed values. Experts use scenarios, stochastic programming, and robust optimization to express 'what we do not know', and prefer schemes that are not bad under most scenarios over schemes that are optimal under a single forecast and collapse when the forecast is wrong. Elinor Ostrom's 1990 research on common-pool resource governance further points out: institutional rules and monitoring mechanisms are themselves part of uncertainty management.

```mermaid
graph LR
    A[均衡 Equilibrium] --> B[邊際成本 Marginal cost]
    B --> C[受限優化 Optimization]
    C --> D[反饋 Feedback]
    D --> E[不確定性 Uncertainty]
    E --> A
```

---

## 5. 三個根本分歧 Fundamental Disagreements

### 分歧一：應該擴建供給，還是管理需求？

- **擴建派最強論點**：容量不足是真實瓶頸；貨運、緊急服務與
  無替代交通的居民不能靠「少出行」解決問題。
  在增長中的城市，凍結供給等於把擁擠成本轉嫁給時間最不值錢的人，
  本身就不公平。工程上，關鍵節點擴容配合智能信號，
  確實能在多年內維持效益。

  The strongest argument of the expansion camp: insufficient capacity is a real bottleneck; freight, emergency services, and residents with no alternative transport cannot solve the problem by 'travelling less'. In a growing city, freezing supply amounts to shifting congestion costs onto those whose time is worth least, which is itself inequitable. In engineering terms, expanding capacity at key nodes combined with smart signals can indeed sustain benefits for many years.

- **需求管理派最強論點**：誘發需求的實證反覆顯示，
  城市道路擴容的長期擁擠紓緩效果常被新增出行侵蝕；
  同一筆資金投入公共交通、擁擠收費與土地混合利用，
  每單位減排與每單位可達性（accessibility）提升通常更划算。
  擴建還鎖定數十年的碳排放與維護負債。

  The strongest argument of the demand-management camp: the empirical evidence on induced demand repeatedly shows that the long-term congestion relief from urban road expansion is often eroded by additional travel; the same funds invested in public transport, congestion charging, and mixed land use usually give better value per unit of emissions reduction and per unit of accessibility improvement. Expansion also locks in decades of carbon emissions and maintenance liabilities.

- **專家共識的邊界**：分歧不在「要不要建設」，而在邊際排序——
  下一元錢投向哪裡。成熟做法是先定價與管理，再以收費收入
  資助真正稀缺的容量與替代出行方式。

  The boundary of expert consensus: the disagreement is not about 'whether to build', but about marginal ordering — where the next dollar should be invested. Mature practice is to price and manage first, then use charging revenue to fund genuinely scarce capacity and alternative ways of travelling.

### 分歧二：系統最優可以凌駕用戶選擇嗎？

- **系統最優派最強論點**：用戶均衡與系統最優之間的差距
  （price of anarchy，無政府代價）是真實的效率損失。
  擁擠收費、動態電價、充電排程把外部性內部化，
  理論上能讓所有人經收入再分配後都變好。

  The strongest argument of the system-optimum camp: the gap between user equilibrium and system optimum (the price of anarchy) is a real efficiency loss. Congestion charging, dynamic electricity pricing, and charging scheduling internalise externalities, and in theory can make everyone better off after revenue redistribution.

- **用戶自主派最強論點**：模型中的「總成本」掩蓋了分布問題。
  收費對高收入者是小錢，對低收入通勤者是工資的顯著比例；
  演算法排程若不透明，會侵蝕公眾對制度的信任，
  而信任一旦崩塌，任何最優方案都推行不了。

  The strongest argument of the user-autonomy camp: the 'total cost' in a model conceals distributional problems. A charge is small change for high-income people but a significant share of wages for low-income commuters; if algorithmic scheduling is not transparent, it erodes public trust in institutions, and once trust collapses, no optimal scheme can be implemented.

- **專家共識的邊界**：效率工具必須與補償機制綁定——
  收入回饋、公共交通改善、低收入豁免或折扣，
  不是政治裝飾，而是方案可行性的一部分。

  The boundary of expert consensus: efficiency tools must be bound to compensation mechanisms — revenue feedback, public transport improvements, low-income exemptions or discounts — which are not political decoration but part of a scheme's feasibility.

### 分歧三：機器學習預測能否取代結構模型？

- **ML 派最強論點**：現代感測數據（智能卡、GPS、智能電錶）
  的規模與即時性遠超傳統調查；梯度提升與深度學習在
  短期需求、負荷與到站時間預測上精度更高，
  且能捕捉非線性交互作用，無需人工指定函數形式。

  The strongest argument of the ML camp: modern sensor data (smart cards, GPS, smart meters) far exceeds traditional surveys in scale and timeliness; gradient boosting and deep learning achieve higher accuracy in short-term demand, load, and arrival-time prediction, and can capture nonlinear interactions without manually specifying functional forms.

- **結構模型派最強論點**：政策評估需要反事實（counterfactual）——
  「若票價加兩成，需求變多少」在歷史數據中從未發生過。
  純 ML 模型學到相關性，在政策改變數據生成過程時會系統性失效，
  這正是 1.024 / 1.C51 強調因果推斷與分布外泛化的原因。

  The strongest argument of the structural-model camp: policy evaluation requires counterfactuals — 'if fares rise by twenty per cent, how much does demand change' has never occurred in the historical data. Pure ML models learn correlation and fail systematically when policy changes the data-generating process, which is exactly why 1.024 / 1.C51 emphasise causal inference and out-of-distribution generalisation.

- **專家共識的邊界**：混合建模（hybrid modelling）——
  用結構模型保證因果與守恆律，用 ML 學習殘差與異質性，
  並以不確定性量化標示模型不知道的範圍。

  The boundary of expert consensus: hybrid modelling — use structural models to guarantee causality and conservation laws, use ML to learn residuals and heterogeneity, and use uncertainty quantification to mark out the range the model does not know.

---

## 6. 深度理解問題 Ten Questions That Expose Real Understanding

1. 為甚麼新增一條道路可能使所有人的旅行時間都變長？
   請用均衡而非「車太多」來解釋。

   Why can adding a road make everyone's travel time longer? Please explain using equilibrium rather than 'too many cars'.

2. 擁擠收費的最優費率為甚麼等於邊際外部成本，
   而不是平均延誤成本？若需求彈性為零，結論還成立嗎？

   Why is the optimal congestion charge equal to the marginal external cost, rather than the average delay cost? If demand elasticity is zero, does the conclusion still hold?

3. 電動車在「平均電網排放」下減排，
   為甚麼在邊際排放口徑下結論可能相反？哪個口徑適合哪種決策？

   Electric vehicles reduce emissions under 'average grid emissions'; why might the conclusion be reversed under a marginal-emissions accounting basis? Which basis suits which kind of decision?

4. 一個優化模型給出「最優」巴士班次表，
   你會檢查哪三類限制來判斷它在現場是否可行？

   An optimization model produces an 'optimal' bus timetable; which three kinds of constraints would you check to judge whether it is feasible on site?

5. 誘發需求與回彈效應有何異同？
   兩者分別在哪個時間尺度上主導？

   What are the similarities and differences between induced demand and the rebound effect? On what time scale does each dominate?

6. Logit 模式選擇模型中，效用函數漏掉「可靠性」會造成甚麼偏差？
   為甚麼這比係數估計不精確更危險？

   In a logit mode-choice model, what bias arises if the utility function omits 'reliability'? Why is this more dangerous than imprecise coefficient estimation?

7. 若 ML 模型預測某區出行需求的 R² 高達 0.95，
   為甚麼它仍可能不適合評估新地鐵線的效益？

   If an ML model predicts travel demand in a district with an R² as high as 0.95, why might it still be unsuitable for evaluating the benefits of a new metro line?

8. 影子價格（shadow price）如何幫助排序投資：
   擴建充電樁、升級變壓器、增加巴士班次，何者優先？

   How does the shadow price help rank investments: expanding chargers, upgrading transformers, or adding bus services — which comes first?

9. 系統最優與用戶均衡的差距在甚麼網絡結構下最大？
   這對智能交通系統的設計有何啟示？

   Under what network structure is the gap between system optimum and user equilibrium largest? What does this imply for the design of intelligent transport systems?

10. 一個方案同時降低總排放、提高總效率，
    卻使低收入群體通勤成本上升 15%，你如何設計補償使它可推行，
    並量化補償成本？

    A scheme simultaneously reduces total emissions and raises total efficiency, yet raises low-income groups' commuting costs by 15%; how would you design compensation to make it implementable, and quantify the cost of compensation?

---

## 7. Deep Dive 1 — 網絡均衡與 Braess 悖論

Dietrich Braess 1968 指出：在某些網絡中，新增一條路段
可以使均衡旅行時間上升。機制不是神秘的——新路段對個體有吸引力，
所有人湧入後，其擁擠成本由全體承擔，
而原有分流路徑被荒廢。個體理性與集體理性的衝突，
在交通、電網潮流與互聯網路由中反覆出現。

Dietrich Braess pointed out in 1968: in some networks, adding a link can raise the equilibrium travel time. The mechanism is not mysterious — the new link is attractive to individuals, and after everyone floods into it, its congestion cost is borne by all, while the original diversion routes fall into disuse. The conflict between individual rationality and collective rationality recurs in transport, power grid flows, and internet routing.

道路旅行時間常用 BPR 函數（Bureau of Public Roads function）描述：

Road travel time is commonly described by the BPR function (Bureau of Public Roads function):

$$
t = t_0 \left[ 1 + \alpha \left( \frac{v}{c} \right)^{\beta} \right]
$$

其中 $t_0$ 為自由流時間，$v$ 為流量，$c$ 為容量，
常用參數 $\alpha = 0.15$、$\beta = 4$。
代入數字感受非線性：$v/c = 0.8$ 時 $t \approx 1.06\,t_0$；
$v/c = 1.0$ 時 $t = 1.15\,t_0$；$v/c = 1.2$ 時 $t \approx 1.31\,t_0$。
流量只超容量兩成，時間已多三成——這就是擁擠的「懸崖」，
也是為甚麼高峰削峰一成，體驗改善遠超一成。

Here $t_0$ is the free-flow time, $v$ is the flow, and $c$ is the capacity, with common parameters $\alpha = 0.15$ and $\beta = 4$. Substituting numbers to feel the nonlinearity: at $v/c = 0.8$, $t \approx 1.06\,t_0$; at $v/c = 1.0$, $t = 1.15\,t_0$; at $v/c = 1.2$, $t \approx 1.31\,t_0$. Flow only twenty per cent over capacity already means thirty per cent more time — this is the 'cliff' of congestion, and also why shaving ten per cent off the peak improves the experience by far more than ten per cent.

用戶均衡可寫成變分不等式或等價的優化問題
（Beckmann 等人 1956 的經典表述）：

User equilibrium can be written as a variational inequality or as an equivalent optimization problem (the classic formulation of Beckmann and others, 1956):

$$
\min_{x} \sum_a \int_0^{x_a} t_a(s)\, ds
\quad \text{s.t. 路徑流量守恆與非負}
$$

注意這個目標函數是數學工具，不是社會福利；
系統最優的目標則是 $\min \sum_a x_a t_a(x_a)$。
兩者之差，正是擁擠收費要填補的外部性缺口。

Note that this objective function is a mathematical tool, not social welfare; the system optimum's objective is instead $\min \sum_a x_a t_a(x_a)$. The difference between the two is precisely the externality gap that congestion charging is meant to fill.

```mermaid
sequenceDiagram
    participant D as 駕駛者 Driver
    participant N as 網絡 Network
    participant P as 政策 Policy
    D->>N: 選擇最快路徑
    N-->>D: 流量上升，時間增加
    D->>N: 改道至替代路徑
    N-->>D: 兩路時間趨於相等（均衡）
    P->>N: 實施擁擠收費
    N-->>D: 廣義成本改變，重新均衡
```

## 8. Deep Dive 2 — 模式選擇與廣義成本

出行者比較的不是票價，而是廣義成本：
金錢 + 時間價值 × 時間 + 不適與不可靠性的貨幣等值。
離散選擇理論以隨機效用（random utility）建模，
Daniel McFadden 1974 的條件 Logit 模型給出選擇概率：

What travellers compare is not the fare, but generalised cost: money + value of time × time + the monetary equivalent of discomfort and unreliability. Discrete choice theory models this with random utility, and Daniel McFadden's conditional logit model of 1974 gives the choice probabilities:

$$
P_i = \frac{\exp(\theta V_i)}{\sum_j \exp(\theta V_j)}
$$

其中 $V_i$ 為模式 $i$ 的系統效用，$\theta$ 反映選擇的確定性。
實務要點有三：第一，時間價值（value of time）因收入與出行目的而異，
用單一平均值會扭曲公平分析；第二，可靠性（reliability）
——班次準點的方差——對通勤者的價值常被低估；
第三，Logit 的 IIA 性質（無關替代方案獨立性）
在模式高度相似時失效，需要巢式 Logit（nested logit）等擴展。

Here $V_i$ is the systematic utility of mode $i$, and $\theta$ reflects the determinacy of choice. There are three practical points: first, the value of time varies with income and trip purpose, and using a single average distorts equity analysis; second, reliability — the variance of service punctuality — is often undervalued for commuters; third, logit's IIA property (independence of irrelevant alternatives) fails when modes are highly similar, requiring extensions such as nested logit.

示意計算：若私家車與巴士效用差使 $\exp(\theta V_{car}) = 2$、
$\exp(\theta V_{bus}) = 1$，則選車概率為 $2/3$。
巴士提速使效用上升至兩者相等，概率變為 $1/2$——
模式份額對服務質量的敏感度，正是投資評估的輸入。

An illustrative calculation: if the utility difference between car and bus makes $\exp(\theta V_{car}) = 2$ and $\exp(\theta V_{bus}) = 1$, the probability of choosing the car is $2/3$. Speeding up the bus raises its utility until the two are equal, and the probability becomes $1/2$ — the sensitivity of mode share to service quality is precisely an input to investment appraisal.

## 9. Deep Dive 3 — 優化：從線性規劃到充電排程

線性規劃（linear programming）的標準形：

The standard form of linear programming:

$$
\min_{x} \; c^{\top} x
\quad \text{s.t.} \quad A x \ge b, \; x \ge 0
$$

它的對偶問題給出影子價格：每條限制的邊際價值。
在電動巴士充電排程中，變量是每輛車每時段的充電功率，
限制包括電池荷電狀態上下限、出車前必須充滿、
變壓器容量與電價時段；目標是電費加電池衰減成本最小。
整數變量（充電樁開關、車輛指派）使問題變成混合整數規劃，
求解難度陡增，15.053 教的分支定界（branch and bound）
與鬆弛（relaxation）技巧在此派上用場。

Its dual problem gives the shadow prices: the marginal value of each constraint. In electric bus charging scheduling, the variables are each vehicle's charging power in each time period, and the constraints include upper and lower bounds on battery state of charge, the requirement to be fully charged before departure, transformer capacity, and electricity price periods; the objective is to minimise electricity cost plus battery degradation cost. Integer variables (charger on/off, vehicle assignment) turn the problem into mixed-integer programming, sharply increasing the difficulty of solving it, and the branch and bound and relaxation techniques taught in 15.053 come into play here.

排隊與存量的基本關係由 Little 定律給出（John Little 1961）：

The basic relationship between queues and stocks is given by Little's law (John Little, 1961):

$$
L = \lambda W
$$

平均在系統中的數量 $L$ 等於到達率 $\lambda$ 乘平均停留時間 $W$。
例：某充電站每小時到達 12 輛車、平均停留 0.5 小時，
則平均有 6 輛車在站內——泊位與充電樁數量的第一估算，
不需任何分佈假設。這種「守恆律優先」的估算，
是專家與新手的分水嶺。

The average number in the system, $L$, equals the arrival rate $\lambda$ multiplied by the average time spent, $W$. Example: if a charging station receives 12 vehicles per hour with an average stay of 0.5 hours, then on average 6 vehicles are in the station — a first estimate of the number of bays and chargers, requiring no distributional assumptions at all. This kind of 'conservation law first' estimation is the watershed between experts and novices.

```mermaid
stateDiagram-v2
    [*] --> 行駛中
    行駛中 --> 待充電: 電量低於門檻
    待充電 --> 充電中: 有空樁且電價合適
    待充電 --> 等待: 充電樁全滿
    等待 --> 充電中: 有車離開
    充電中 --> 待命: 充至目標電量
    待命 --> 行駛中: 派車
```

## 10. Deep Dive 4 — 能源—交通耦合與碳核算

Kaya 恆等式把排放分解為可政策干預的因子：

The Kaya identity decomposes emissions into factors that policy can intervene on:

$$
\mathrm{CO_2} = P \times \frac{\mathrm{GDP}}{P} \times
\frac{E}{\mathrm{GDP}} \times \frac{\mathrm{CO_2}}{E}
$$

人口、人均產出、能源強度、碳強度——四個因子對應四類政策：
城市規劃、經濟結構、能效、能源轉型。
交通部門可再分解為出行距離 × 模式份額 × 車輛能耗 × 燃料碳強度，
每一項都有對應的工程與政策槓桿。

Population, output per capita, energy intensity, and carbon intensity — four factors corresponding to four kinds of policy: urban planning, economic structure, energy efficiency, and energy transition. The transport sector can be decomposed further into travel distance × mode share × vehicle energy consumption × fuel carbon intensity, each term having a corresponding engineering and policy lever.

耦合的關鍵在時間：若所有電動車在傍晚回家即插即充，
充電高峰與居民用電高峰疊加，配電網需要昂貴擴容，
邊際發電也更可能來自化石機組。智能充電（smart charging）
把負荷移至深夜或光伏出力高峰，同一批車、同一總電量，
系統成本與排放卻顯著不同。這正是優化（15.053）
與預測（1.C51）在能源系統中的交匯點。

The key to the coupling is timing: if every electric vehicle plugs in and charges immediately on arriving home in the evening, the charging peak overlaps with the residential electricity peak, the distribution grid needs expensive expansion, and marginal generation is more likely to come from fossil units. Smart charging shifts load to the small hours or to peaks of photovoltaic output; the same fleet and the same total electricity then have markedly different system costs and emissions. This is precisely where optimization (15.053) and prediction (1.C51) meet in energy systems.

```mermaid
gantt
    title 一天內的負荷與充電窗口（示意）
    dateFormat HH:mm
    axisFormat %H:%M
    section 居民用電
    晚高峰           :18:00, 4h
    section 光伏出力
    日間高峰         :10:00, 6h
    section 智能充電
    深夜低谷充電     :23:00, 5h
    日間光伏消納     :11:00, 4h
```

## 11. Deep Dive 5 — 從模型到制度：公平、信任與可推行性

歷史上失敗的交通與能源方案，很少死於數學錯誤，
多數死於分布後果與公眾信任。擁擠收費在多個城市的命運差異，
關鍵變量是收入用途是否透明、替代交通是否先行改善、
低收入群體是否有明確補償。Ostrom 1990 的公共池塘資源研究
給出可遷移的設計原則：邊界清晰、規則與本地條件匹配、
受影響者參與制定、監測與分級制裁、衝突解決機制。

Historically, failed transport and energy schemes rarely died of mathematical errors; most died of distributional consequences and public trust. The differing fates of congestion charging in various cities hinge on key variables: whether the use of revenue is transparent, whether alternative transport is improved first, and whether low-income groups receive clear compensation. Ostrom's 1990 research on common-pool resources gives transferable design principles: clear boundaries, rules matched to local conditions, participation by those affected in making the rules, monitoring and graduated sanctions, and conflict-resolution mechanisms.

對工程師的含義是具體的：模型輸出不應只有「總效益」一個數字，
而應包括分收入組別、分地區的成本收益表，
以及方案對關鍵假設（時間價值、需求彈性、電池價格）的敏感度。
能把不確定性誠實呈現的工程師，比給出虛假精確數字的工程師，
更能贏得決策者與公眾的長期信任。

The implication for engineers is concrete: model output should not be a single number for 'total benefit', but should include cost–benefit tables broken down by income group and by district, together with the scheme's sensitivity to key assumptions (value of time, demand elasticity, battery prices). An engineer who can present uncertainty honestly wins the long-term trust of decision-makers and the public better than one who gives falsely precise numbers.

```mermaid
pie title 方案評估的五個維度（示意權重）
    "效率 Efficiency" : 30
    "公平 Equity" : 25
    "排放 Emissions" : 20
    "韌性 Resilience" : 15
    "可推行性 Feasibility" : 10
```

---

## 12. 深度問題詳解 Solutions（中英對照）

### 詳解 1：新增道路為何可能使所有人更慢？

Braess 悖論的機制是均衡移動：新路段降低個體感知成本，
吸引流量集中，其擁擠外部性由全體承擔，
同時原有分流路徑利用率下降。判斷方法不是看新路本身多快，
而是解新網絡的用戶均衡並與舊均衡比較總旅行時間。
對策包括對關鍵路段收費、或在設計階段用均衡模型篩選方案。

The mechanism of the Braess paradox is equilibrium shifting: the new link lowers the cost perceived by individuals and attracts concentrated flow, whose congestion externality is borne by everyone, while utilisation of the original diversion routes falls. The way to judge is not to look at how fast the new road itself is, but to solve the new network's user equilibrium and compare total travel time with the old equilibrium. Countermeasures include charging on key links, or screening schemes with equilibrium models at the design stage.

### 詳解 2：最優擁擠費為何等於邊際外部成本？

社會最優要求私人邊際成本加外部成本等於邊際收益；
收費填補的正是駕駛者加給他人的延誤價值：
$\text{toll} = v \cdot dt/dv \times \text{時間價值}$。
若需求彈性為零，收費不改變流量，只起收入轉移作用——
此時它的正當性來自收入用途而非效率，論證方式必須改變。

Social optimality requires private marginal cost plus external cost to equal marginal benefit; the charge fills exactly the value of the delay a driver imposes on others: $\text{toll} = v \cdot dt/dv \times \text{value of time}$. If demand elasticity is zero, the charge does not change flow and acts only as a revenue transfer — its justification then comes from the use of revenue rather than efficiency, and the way it is argued must change.

### 詳解 3：平均排放與邊際排放的口徑之爭

平均排放因子適合碳清單（inventory）與年度報告；
邊際排放適合決策：新增充電負荷實際調度哪台機組，
其排放才是決策的增量後果。深夜充電若邊際機組是煤電，
減排效益打折；配合可再生能源消納時段充電則相反。
混用口徑是能源—交通研究中最常見的結論翻轉來源。

The average emission factor suits carbon inventories and annual reporting; marginal emissions suit decisions: whichever unit is actually dispatched for the additional charging load, its emissions are the incremental consequence of the decision. If the marginal unit for overnight charging is coal power, the emissions-reduction benefit is discounted; charging during periods of renewable energy absorption reverses this. Mixing up the two accounting bases is the most common source of flipped conclusions in energy–transport research.

### 詳解 4：檢查優化班次表的現場可行性

三類限制：物理限制（車輛數、司機工時法規、充電功率）、
服務限制（最大候車時間、末班車覆蓋）、
穩健性限制（延誤傳播下的緩衝時間）。
再加一問：目標函數是否懲罰了取消班次對乘客的影響，
還是只最小化營運成本？漏寫的目標，就是被犧牲的群體。

Three kinds of constraints: physical constraints (number of vehicles, driver-hours regulations, charging power), service constraints (maximum waiting time, last-service coverage), and robustness constraints (buffer time under delay propagation). Add one more question: does the objective function penalise the impact of cancelled services on passengers, or does it only minimise operating cost? An objective left unwritten is a group being sacrificed.

### 詳解 5：誘發需求與回彈效應的區別

誘發需求是容量擴張降低廣義成本後的新增出行，
時間尺度為月到年；回彈效應是能效提升降低單位服務成本後
的用量增加，如更省油的車被開得更遠，時間尺度為年到十年，
且含收入效應（省下的錢花在其他耗能消費）。
兩者共同教訓：效率政策需配合價格或總量政策，
否則節省被行為吸收。

Induced demand is the additional travel that follows when capacity expansion lowers generalised cost, on a time scale of months to years; the rebound effect is the increase in usage after energy-efficiency gains lower the cost per unit of service — for example, a more fuel-efficient car being driven further — on a time scale of years to decades, and it includes the income effect (money saved being spent on other energy-consuming consumption). The shared lesson of both: efficiency policy must be paired with price or quantity policy, otherwise the savings are absorbed by behaviour.

### 詳解 6：效用函數漏掉可靠性的偏差

若巴士的不可靠性未被建模，模型會把乘客不選巴士
歸因於票價或平均時間，從而高估降價、提速的模式轉移效果，
低估準點率投資的價值。遺漏變量偏差（omitted variable bias）
的方向可預測、量級可觀，比係數標準誤大一個數量級——
這是「模型設定錯誤比估計噪音更危險」的典型例子。

If bus unreliability is not modelled, the model attributes passengers' not choosing the bus to fares or average time, thereby overestimating the mode-shift effect of fare cuts and speed-ups and underestimating the value of punctuality investment. The direction of omitted variable bias is predictable and its magnitude considerable, an order of magnitude larger than coefficient standard errors — a textbook example of 'model specification error is more dangerous than estimation noise'.

### 詳解 7：高 R² 的 ML 模型為何不能評估新地鐵線？

R² 衡量歷史分布內的擬合；新線開通改變了選擇集與土地利用，
屬於分布外（out-of-distribution）反事實。
模型從未見過「有地鐵」狀態下的行為，
其外推沒有因果保證。正確做法是以離散選擇等結構模型
為骨架，用 ML 改善輸入預測（如人口與就業分布），
並對關鍵彈性參數做敏感度分析。

R² measures fit within the historical distribution; a new line opening changes the choice set and land use, which is an out-of-distribution counterfactual. The model has never seen behaviour in the 'with metro' state, so its extrapolation carries no causal guarantee. The correct approach is to use a structural model such as discrete choice as the skeleton, use ML to improve input forecasts (such as population and employment distribution), and run sensitivity analysis on the key elasticity parameters.

### 詳解 8：用影子價格排序投資

影子價格告訴你放寬每條限制一單位值多少錢：
變壓器容量限制的影子價格高，說明升級變壓器的邊際回報高；
充電樁數量限制的影子價格接近零，說明再加樁也無人使用。
把各投資的「影子價格 × 放寬量」與投資成本比較，
即得邊際排序——這正是對偶理論在工程預算中的直接用途。

The shadow price tells you how much relaxing each constraint by one unit is worth: a high shadow price on the transformer capacity constraint means upgrading the transformer has a high marginal return; a shadow price near zero on the number-of-chargers constraint means adding more chargers would go unused. Comparing each investment's 'shadow price × amount of relaxation' with its investment cost gives the marginal ranking — this is the direct use of duality theory in engineering budgets.

### 詳解 9：無政府代價何時最大？

當網絡含高度擁擠的瓶頸、且替代路徑成本差異大時，
個體選擇與系統最優的差距最大；線性延誤函數下
理論上界為 4/3，更陡的擁擠函數（如 BPR 的四次方）
使差距更大。智能交通的含義：導航平台若只優化個體時間，
會把車流推向系統次優；平台級協調或收費信號
能回收這部分損失，但需處理公平與競爭議題。

When the network contains highly congested bottlenecks and the cost differences among alternative routes are large, the gap between individual choice and system optimum is greatest; under linear delay functions the theoretical upper bound is 4/3, and steeper congestion functions (such as the BPR quartic) make the gap larger. The implication for intelligent transport: if navigation platforms optimise only individual time, they push traffic flows toward a system-suboptimal outcome; platform-level coordination or pricing signals can recover this loss, but equity and competition issues must be addressed.

### 詳解 10：設計可推行的補償機制

先量化分布影響：按收入組別計算通勤成本變化，
找出受損群體與總受損額。再設計補償組合：
收費收入專款改善受影響走廊的公共交通、
低收入通勤者月票補貼、非高峰折扣。
最後驗證財政平衡：補償總額不超過收入的一定比例，
且行政成本可控。把補償寫進方案而非事後承諾，
是可推行性的分水嶺。

First quantify the distributional impact: compute commuting cost changes by income group, and identify the groups harmed and the total amount of harm. Then design a compensation package: earmark charging revenue to improve public transport on the affected corridors, subsidise monthly passes for low-income commuters, and offer off-peak discounts. Finally verify fiscal balance: total compensation should not exceed a certain proportion of revenue, and administrative costs must be controllable. Writing compensation into the scheme rather than promising it afterwards is the watershed of implementability.

---

## 13. 學習路線圖與自我檢查 Study Roadmap

### 13.1 建議的十二週自學節奏（示意）

| 週 | 主題 | 對應課程 | 產出 |
|---|---|---|---|
| 1–2 | 需求、廣義成本、模式選擇 | 1.041 | 用 Logit 估算一條走廊的模式份額 |
| 3–4 | 網絡均衡、擁擠函數 | 1.041 / 1.022 | 解一個三路徑均衡並驗證 Wardrop 條件 |
| 5–6 | 線性與整數規劃、對偶 | 15.053 | 建模充電排程並解讀影子價格 |
| 7–8 | 隨機與穩健優化 | 15.053 | 為需求不確定性設計情景方案 |
| 9–10 | ML 預測與因果推斷 | 1.024 / 1.C51 | 比較純 ML 與混合模型的政策外推 |
| 11 | 營運分析與落地 | 1.275 | 把模型改寫成營運者可用的決策表 |
| 12 | 綜合設計 | 全部 | 能源—交通耦合方案與公平分析 |

### 13.2 自我檢查清單

- [ ] 能否不用公式，向非工程師解釋 Braess 悖論？

      Can you explain the Braess paradox to a non-engineer without formulas?

- [ ] 能否由 BPR 函數估算流量超容量兩成時的時間增幅？

      Can you use the BPR function to estimate the increase in travel time when flow exceeds capacity by twenty per cent?

- [ ] 能否區分平均與邊際排放，並說明各自適用決策？

      Can you distinguish average from marginal emissions, and explain which decisions each suits?

- [ ] 能否寫出一個優化問題的目標、變量與三類限制？

      Can you write down an optimization problem's objective, variables, and three kinds of constraints?

- [ ] 能否解釋影子價格並用它排序兩項投資？

      Can you explain the shadow price and use it to rank two investments?

- [ ] 能否指出一個 ML 預測模型在政策評估中的失效方式？

      Can you point out one way an ML prediction model can fail in policy evaluation?

- [ ] 能否為擁擠收費設計含補償的完整方案？

      Can you design a complete congestion-charging scheme that includes compensation?

```mermaid
flowchart LR
    A[讀懂均衡] --> B[寫對優化]
    B --> C[用好數據]
    C --> D[設計制度]
    D --> E[綜合判斷]
    E -.->|反饋修正| A
```

---

## 14. 總結 Summary

Track 3 的五門課構成一條完整的推理鏈：
1.041 描述系統如何均衡，1.022 給出網絡語言，
15.053 在限制下作決策，1.024 / 1.C51 用數據學習規律，
1.275 把決策落回真實組織。能源、交通與社會系統的共同點是：
個體理性與集體結果之間永遠存在張力，
而工程師的工作，是用模型看清張力、用設計緩解張力、
用制度使緩解方案可持續。掌握均衡、邊際、優化、反饋與不確定性
這五個心智模型，你便擁有了閱讀本 track 全部課程的鑰匙。

The five courses of Track 3 form a complete chain of reasoning: 1.041 describes how the system equilibrates, 1.022 provides the language of networks, 15.053 makes decisions under constraints, 1.024 / 1.C51 learn patterns from data, and 1.275 brings decisions back into real organisations. What energy, transport, and societal systems have in common is this: there is always tension between individual rationality and collective outcomes, and the engineer's job is to use models to see the tension clearly, use design to relieve it, and use institutions to make the relieving scheme sustainable. Master the five mental models of equilibrium, margins, optimization, feedback, and uncertainty, and you hold the key to reading every course in this track.
