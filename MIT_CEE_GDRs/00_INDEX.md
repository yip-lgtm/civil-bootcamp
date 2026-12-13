# MIT CEE GDRs 深度導讀 — General Department Requirements（系內共同必修）

**MIT Course 1-ENG | 54 Units（54 學分）| Civil and Environmental Engineering（土木及環境工程）**

> 本頁唔係一份「邊科要讀」嘅清單咁簡單。佢係成個 MIT 土木及環境工程學士課程嘅地圖：點解六科表面上互不相干嘅課——微分方程、程式與數值方法、機率、多變量數據分析、設計入門、畢業設計——會被綁埋一齊，成為所有專修方向（結構、環境、交通、岩土、水資源）共同嘅地基。讀完本頁，你應該能夠回答三條問題：每一科喺工程師嘅思維入面負責邊一格、六科之間嘅先後依賴係點、以及自學時點樣用最少嘅返工行完成條路。

---

## 1. GDR 係乜：先搞清楚三層課程結構

MIT 學士課程由三層組成，唔搞清楚呢三層，就會誤以為 GDR 係「額外加嘅負擔」。

第一層係 **GIRs（General Institute Requirements，學院共同必修）**：所有 MIT 本科生都要讀嘅數學、物理、化學、生物、寫作同人文社科。佢嘅功能係保證任何 MIT 畢業生都有共同嘅科學素養。

第二層就係本頁主角 **GDRs（General Department Requirements，系內共同必修）**：所有 CEE（Course 1）本科生、無論揀邊個專修方向都要完成嘅 54 學分。佢嘅功能係保證「土木及環境工程師」呢個身份有共同嘅技術語言：識得寫出控制方程、識得用電腦數值求解、識得量化不確定性、識得從多維數據入面抽出結構、識得做設計決策、最後識得把全部嘢整合喺一個真實項目入面。

第三層係 **Core Track（專修核心）**：學生揀嘅方向，例如結構力學與設計（Structural Mechanics and Design）、環境工程科學、交通等，入面先至有鋼筋混凝土、鋼結構、流體力學、水文、交通流理論呢啲專科課。

換句話講，GDR 唔教「點樣設計一條樑」或者「點樣設計一個污水廠」；佢教嘅係所有呢啲設計背後共用嘅四種能力：**建模（modelling）、計算（computation）、不確定性量化（uncertainty quantification）、設計整合（design synthesis）**。專科課假設你已經有呢四種能力，唔會再由零教起。所以 GDR 讀得唔扎實，後面每一科專科都會以「聽得明但跟唔上」嘅方式收費——呢個就係點解本導讀要花咁多篇幅講六科之間嘅關係，而唔係逐科羅列大綱。

學分算術先驗證一次，呢個係工程師嘅基本紀律——任何總數都要能夠逐項加返出嚟：

$$U_{\text{GDR}} = 12 + 12 + 6 + 6 + 6 + 12 = 54\ \text{units}$$

其中 18.03 微分方程 12 學分、1.000 程式與數值方法 12 學分、1.010A 機率 6 學分、1.073 或 1.074 多變量數據分析 6 學分、1.101 設計入門 6 學分、1.013 畢業設計 12 學分。留意結構：兩科 12 學分嘅「重課」喺頭（數學與計算），兩科 6 學分嘅統計喺中間，設計課一頭一尾（6 + 12）包住成個學位。呢個形狀本身就係一個訊息：MIT 認為 CEE 工程師嘅地基係數學與計算，統計係中段嘅工具升級，而設計唔係最後一年先出現嘅嘢，係由第二年開始、到畢業收尾嘅一條主線。

**資料來源 Sources:** [MIT CEE Brochure (2023)](https://cee.mit.edu/wp-content/uploads/2021/05/CEE_Brochure_July2023.pdf)；[MIT CEE Undergraduate](https://cee.mit.edu/education/undergraduate/)。課程編號、學分與「二選一」規則以呢兩個來源為準；本頁其餘內容係對呢個結構嘅教學詮釋，唔係 MIT 官方文件。

## 2. 必修科目總表（保留原課程連結）

| Course 課程編號 | Title 課程名稱 | Units 學分 | File 本庫文件 |
|---|---|---|---|
| 18.03 | Differential Equations（微分方程） | 12 | [18.03_Differential_Equations.md](./18.03_Differential_Equations.md) |
| 1.000 | Computer Programming & Numerical Methods for Engineering Applications（工程應用程式設計與數值方法） | 12 | [1.000_Introduction_to_Computer_Programming_and_Numerical_Methods.md](./1.000_Introduction_to_Computer_Programming_and_Numerical_Methods.md) |
| 1.010A | Probability: Concepts and Applications（機率：概念與應用） | 6 | [1.010A_Probability_Concepts_and_Applications.md](./1.010A_Probability_Concepts_and_Applications.md) |
| 1.073 *or* 1.074 | Multivariate Data Analysis（多變量數據分析） | 6 | [1.073_Introduction_to_Environmental_Data_Analysis.md](./1.073_Introduction_to_Environmental_Data_Analysis.md) / [1.074_Multivariate_Data_Analysis.md](./1.074_Multivariate_Data_Analysis.md) |
| 1.101 | Introduction to CEE Design I（CEE 設計入門 I） | 6 | [1.101_Introduction_to_CEE_Design.md](./1.101_Introduction_to_CEE_Design.md) |
| 1.013 | Senior CEE Design (Capstone)（畢業設計） | 12 | [1.013_Senior_CEE_Design_Capstone.md](./1.013_Senior_CEE_Design_Capstone.md) |

### 2.1 兩個編號陷阱，唔好讀錯科

**1.010 與 1.010A 之分。** 現行 GDR 係 6 學分嘅 **1.010A**「Probability: Concepts and Applications」；舊制 12 學分嘅 1.010「Uncertainty in Engineering」喺部分學位表入面仍被列為可接受替代。本庫追蹤現代版 1.010A。自學者要留意：坊間流傳嘅 1.010 講義範圍明顯大過 1.010A（多咗可靠性分析、決策理論等），攞嚟當 1.010A 讀會多讀一倍；反過嚟，如果你嘅目標係結構可靠性或者風險分析，舊 1.010 嘅額外內容反而係寶。先定目標，再揀版本。

**1.073 與 1.074 之分。** 兩科任何一科都滿足 GDR。1.073 係「Introduction to Environmental Data Analysis」（環境數據分析入門），例子偏向環境監測、時間序列、水質與空氣數據；1.074 係「Multivariate Data Analysis」（多變量數據分析），係通用統計取向，主成分分析、迴歸、多變量分佈。本庫追蹤 1.074，因為佢嘅方法覆蓋面較闊，之後轉去邊個專修都用得着；但如果一早知自己走環境方向，1.073 嘅領域例子會令抽象方法更快落地。呢個二選一唔係「邊科容易啲」，係「你想用邊個領域嘅數據嚟學同一套統計思維」。

## 3. 本資料夾課程文件清單

| File 文件 | Course | Description 內容簡介 |
|---|---|---|
| [18.03_Differential_Equations.md](./18.03_Differential_Equations.md) | 18.03 | ODEs（常微分方程）、Laplace transforms（拉普拉斯變換）、Fourier series（傅里葉級數） |
| [1.000_Introduction_to_Computer_Programming_and_Numerical_Methods.md](./1.000_Introduction_to_Computer_Programming_and_Numerical_Methods.md) | 1.000 | Python、numerical methods（數值方法）、FEA（有限元分析） |
| [1.010A_Probability_Concepts_and_Applications.md](./1.010A_Probability_Concepts_and_Applications.md) | 1.010A | Probability（機率）、random variables（隨機變量）、statistics（統計） |
| [1.073_Introduction_to_Environmental_Data_Analysis.md](./1.073_Introduction_to_Environmental_Data_Analysis.md) | 1.073 | Environmental data（環境數據）、time series（時間序列） |
| [1.074_Multivariate_Data_Analysis.md](./1.074_Multivariate_Data_Analysis.md) | 1.074 | PCA（主成分分析）、regression（迴歸）、multivariate stats（多變量統計） |
| [1.101_Introduction_to_CEE_Design.md](./1.101_Introduction_to_CEE_Design.md) | 1.101 | CEE design process（設計流程）、sustainability（可持續性） |
| [1.013_Senior_CEE_Design_Capstone.md](./1.013_Senior_CEE_Design_Capstone.md) | 1.013 | Capstone design project（畢業設計項目） |

## 4. 中英對照術語表 Bilingual Glossary

下表係成個 GDR 會反覆出現嘅核心詞彙。建議唔好死背譯名，而係記住「英文術語 → 中文 → 佢喺邊科出現 → 物理或工程意義」呢條鏈；考試同實務入面，術語永遠連住一個機制出現，孤立背誦嘅詞彙喺壓力下第一個消失。

| English | 中文 | 出現科目 | 意義 / 工程應用 |
|---|---|---|---|
| General Department Requirements (GDRs) | 系內共同必修 | 全部 | 所有 CEE 本科生共同地基，共 54 學分 |
| General Institute Requirements (GIRs) | 學院共同必修 | — | 全 MIT 本科生共同科學與人文基礎 |
| Core Track | 專修核心 | — | 結構、環境、交通等方向專科課 |
| Capstone | 畢業整合設計 | 1.013 | 把建模、計算、統計、設計整合於真實項目 |
| Ordinary differential equation (ODE) | 常微分方程 | 18.03 | 描述單一自變量（通常時間）下狀態如何演化 |
| Partial differential equation (PDE) | 偏微分方程 | 18.03 之後 | 描述場量隨空間與時間同時變化，如熱傳導、地下水流 |
| Initial condition | 初始條件 | 18.03 | 決定微分方程通解中常數嘅起點狀態 |
| Boundary condition | 邊界條件 | 18.03、1.000 | 系統邊界上已知嘅約束，如支座位移為零 |
| Characteristic equation | 特徵方程 | 18.03 | 決定線性 ODE 解嘅指數率與振盪頻率 |
| Damping ratio | 阻尼比 | 18.03 | 實際阻尼與臨界阻尼之比，決定振動衰減形態 |
| Natural frequency | 固有頻率 | 18.03 | 系統自由振動嘅頻率，單位 rad/s 或 Hz |
| Laplace transform | 拉普拉斯變換 | 18.03 | 把微分方程變成代數方程嘅變換工具 |
| Fourier series | 傅里葉級數 | 18.03 | 把週期函數分解為正弦與餘弦分量之和 |
| Numerical method | 數值方法 | 1.000 | 用離散近似求解無解析解問題嘅算法 |
| Discretisation | 離散化 | 1.000 | 把連續域切成有限個節點或單元 |
| Truncation error | 截斷誤差 | 1.000 | 用有限項近似無限過程所引入嘅誤差 |
| Round-off error | 捨入誤差 | 1.000 | 有限精度浮點運算累積嘅誤差 |
| Convergence | 收斂 | 1.000 | 步長或網格加密時數值解趨向真解 |
| Finite element analysis (FEA) | 有限元分析 | 1.000 | 把結構離散為單元、組裝剛度矩陣求解 |
| Stiffness matrix | 剛度矩陣 | 1.000 | 節點力與節點位移之間嘅線性映射，單位 N/m |
| Random variable | 隨機變量 | 1.010A | 結果不確定但分佈可描述嘅量 |
| Probability density function (PDF) | 機率密度函數 | 1.010A | 連續隨機變量落在某區間機率嘅密度，單位為變量單位嘅倒數 |
| Cumulative distribution function (CDF) | 累積分佈函數 | 1.010A | P(X ≤ x)，無因次，介乎 0 與 1 |
| Expected value / mean | 期望值 / 均值 | 1.010A | 分佈嘅重心，單位同隨機變量 |
| Variance / standard deviation | 方差 / 標準差 | 1.010A | 離散程度；標準差單位同隨機變量，方差係其平方 |
| Coefficient of variation | 變異係數 | 1.010A | 標準差除以均值，無因次，比較不同量綱嘅不確定性 |
| Conditional probability | 條件機率 | 1.010A | 已知某事件發生後另一事件嘅機率 |
| Bayes' theorem | 貝葉斯定理 | 1.010A | 用新證據更新先驗信念嘅規則 |
| Regression | 迴歸 | 1.074 | 用一組變量預測另一變量並量化殘差 |
| Residual | 殘差 | 1.074 | 觀測值減模型預測值，單位同因變量 |
| Principal component analysis (PCA) | 主成分分析 | 1.074 | 把相關變量旋轉成互不相關嘅主成分軸 |
| Eigenvalue / eigenvector | 特徵值 / 特徵向量 | 1.074、18.03 | 線性變換下只縮放不轉向嘅方向與其縮放倍數 |
| Covariance matrix | 協方差矩陣 | 1.074 | 多變量離散與相關結構嘅矩陣表示 |
| Time series | 時間序列 | 1.073 | 按時間排序嘅觀測，自相關係其核心特徵 |
| Design criteria | 設計準則 | 1.101、1.013 | 安全、使用性能、耐久、可持續等驗收條件 |
| Serviceability | 使用性能（正常使用極限狀態） | 1.101 | 撓度、振動、裂縫等唔倒塌但影響使用嘅限制 |
| Reliability index β | 可靠性指標 | 1.010A 之後 | 失效機率嘅標準正態等價距離，無因次 |
| Life-cycle assessment (LCA) | 生命週期評估 | 1.101 | 由原材料到拆除嘅環境影響盤點 |
| Embodied carbon | 蘊含碳 | 1.101 | 建材生產與施工階段排放，單位 kgCO₂e |
| Resilience | 韌性 | 1.101、1.013 | 系統受擾後恢復功能嘅能力與速度 |
| Stakeholder | 持份者 | 1.101、1.013 | 受設計影響或能影響設計嘅各方 |

## 5. 六科點樣咬合：一張依賴地圖

把六科睇成一條生產線，每一科嘅輸出係下一科嘅輸入，咁就唔會再問「點解土木工程要讀咁多數學」。

18.03 產出嘅係「寫得出控制方程」嘅能力：任何工程系統——振動嘅橋、排水嘅水箱、傳熱嘅牆、衰減嘅污染物濃度——第一步都係把守恆律或平衡律寫成微分方程。1.000 產出嘅係「解得郁方程」嘅能力：真實問題幾乎冇解析解，要靠離散化加算法，而算法寫錯或步長揀錯，答案可以錯得離譜而表面完全正常。1.010A 產出嘅係「知道答案有幾唔確定」嘅能力：荷載、材料強度、降雨量全部係隨機變量，設計本質上係喺不確定性下做決策。1.074／1.073 產出嘅係「從數據入面學返模型」嘅能力：真實世界唔會畀你方程，佢畀你一堆量測值，你要判斷邊啲變量重要、模型有冇過擬合、相關係咪因果。1.101 把前面四種能力第一次放進設計語境：有客戶、有預算、有規範、有可持續目標，答案唔再係一個數，而係一個要向人交代嘅方案。1.013 則係總驗收：一個學期嘅團隊項目，冇標準答案，評分睇嘅係你能否把建模、計算、統計、設計、溝通全部同時做對。

```mermaid
flowchart TD
    A["18.03 微分方程<br/>寫出控制方程"] --> B["1.000 程式與數值方法<br/>離散化並求解"]
    A --> C["1.010A 機率<br/>量化不確定性"]
    C --> D["1.074 / 1.073 多變量數據分析<br/>由數據學模型"]
    B --> E["1.101 CEE 設計入門<br/>準則、方案、取捨"]
    D --> E
    E --> F["1.013 畢業設計 Capstone<br/>整合交付"]
    B --> F
    D --> F
    G["GIRs 學院共同必修"] --> A
    F --> H["Core Track 專修<br/>結構 / 環境 / 交通"]
```

留意圖入面 1.013 有三條入邊：計算（1.000）、數據（1.074）、設計流程（1.101）。呢個唔係裝飾，係真實依賴——畢業設計入面任何一條腿斷咗，成個項目就會以某種典型方式失敗：模型寫得出但算唔郁、算得出但唔知可信度、或者技術全對但方案冇人用得着。自學規劃嘅含義好直接：唔好把六科當六個獨立任務逐個「打卡」，要當一條鏈咁讀，每讀完一科就問自己「呢科嘅輸出，下一科點用」。


## 6. 五個核心心智模型 Five Core Mental Models

六科唔係六堆知識，而係五種反覆出現嘅思考姿勢。記住模型，陌生題目先有入口；只記公式，換個工程場景就會斷線。

### 模型一：守恆與平衡 Conservation and Balance——先問「乜嘢入、乜嘢出、乜嘢儲起」

18.03 嘅起點唔係解方程技巧，而係把物理世界翻譯成變化率。質量、動量、能量、污染物、車流、地下水，全部先寫一條賬：儲存量變化率等於流入減流出加源項減匯項。結構靜力平衡係同一思想嘅零變化率版本：外力總和為零，唔係冇物理，而係儲存動量唔再變。

$$ \frac{dS}{dt}=Q_{\text{in}}-Q_{\text{out}}+G-L $$

其中 $S$ 係儲存量（storage），$Q$ 係通量（flux），$G$ 係生成（generation），$L$ 係損失（loss）。單位檢查係第一道防線：左邊若係 kg/s，右邊每一項都必須係 kg/s；若一項係 kg/m³，佢一定未乘體積或流量。呢個模型之後會喺水文（水庫演算）、環境（反應器）、交通（車輛守恆）、結構動力（動量平衡）重複出現，換名唔換骨。

### 模型二：狀態與演化 State and Evolution——今日嘅狀態加規則，決定明日

微分方程嘅深層意思係：系統可以用一組狀態變量（state variables）完整描述，例如位移與速度、濃度與溫度、水位與流量；演化規則（evolution law）再話你知狀態點樣隨時間行。單自由度振動係最值得背熟嘅原型，因為橋樑、建築、機械、地震反應最後都化約成佢嘅多自由度版本：

$$ m\ddot{x}+c\dot{x}+kx=F(t),\qquad \omega_n=\sqrt{\frac{k}{m}},\qquad \zeta=\frac{c}{2\sqrt{km}} $$

$m$ 質量（kg）、$c$ 阻尼係數（N·s/m）、$k$ 剛度（N/m）、$\omega_n$ 固有圓頻率（rad/s）、$\zeta$ 阻尼比（無因次）。直覺先行：$k$ 大即係硬，振得快；$m$ 大即係重，振得慢；$\zeta$ 決定振幅衰減快慢。18.03 教你解析解，1.000 教你當 $F(t)$ 係真實地震紀錄、$k$ 隨位移變（非線性）時點樣數值積分；兩科其實係同一模型嘅兩種求解姿勢。

### 模型三：離散化與誤差預算 Discretisation and Error Budget——近似唔係罪，唔知誤差先係

1.000 嘅核心唔係 Python 語法，而係承認：連續世界入電腦之前必須切碎，切碎必然引入誤差，工程師嘅工作係量化並控制佢。總誤差至少分三層：模型誤差（model error，方程本身簡化咗現實）、離散化誤差（discretisation error，網格／步長有限）、捨入誤差（round-off error，浮點精度有限）。三者唔可以互相抵銷嚟扮準確。

$$ E_{\text{total}}\approx E_{\text{model}}+E_{\text{disc}}(h)+E_{\text{round}},\qquad E_{\text{disc}}\sim C h^{p} $$

$h$ 係步長或單元尺寸，$p$ 係收斂階（order of convergence）。實務含義：加密一倍網格，若 $p=2$，離散誤差約變四分之一；但運算量同捨入累積會上升，所以「最密」唔等於「最好」。畢業設計同專科有限元分析入面，網格收斂研究（mesh convergence study）就係呢個模型嘅正式儀式：至少三個網格密度，畫出關注量隨 $h$ 嘅變化，證明你報告嘅數字唔係網格嘅產物。

### 模型四：不確定性傳播 Uncertainty Propagation——輸入唔準，輸出有幾唔準

1.010A 同 1.074 共同教一件事：工程量唔係一個數，係一個分佈。荷載、強度、降雨、土壤參數、量測值全部帶隨機性；模型把輸入分佈映射成輸出分佈，設計要喺輸出分佈嘅尾巴（tail）做決定，而唔係喺平均值做決定。一階近似（first-order approximation）係最常用嘅傳播工具：

$$ \operatorname{Var}(Y)\approx\sum_i\left(\frac{\partial g}{\partial X_i}\right)^2\operatorname{Var}(X_i)+2\sum_{i<j}\frac{\partial g}{\partial X_i}\frac{\partial g}{\partial X_j}\operatorname{Cov}(X_i,X_j),\quad Y=g(\mathbf{X}) $$

偏導數係敏感度（sensitivity）：邊個輸入嘅不確定性最影響輸出，就應該優先去量測、試驗或保守取值。呢條式解釋咗點解地質勘察、材料試驗、荷載調查唔係「行政程序」，而係直接買緊輸出方差嘅下降。亦解釋咗相關性（correlation）點解危險：正相關會令方差項相加，成排樁同時弱、成區同時落大雨，尾巴風險遠大過獨立假設。

### 模型五：約束下取捨 Constrained Trade-off——設計係喺可行域入面揀，唔係搵唯一答案

1.101 同 1.013 把前四個模型收進一個決策框架：設計變量 $\mathbf{x}$（尺寸、材料、佈局、施工方法）要滿足安全、使用性能、預算、碳排、工期等約束，同時優化成本、韌性或全生命週期價值。形式化寫法係：

$$ \min_{\mathbf{x}}\;J(\mathbf{x})\quad\text{subject to}\quad g_i(\mathbf{x})\le 0\;(i=1,\dots,m),\quad h_j(\mathbf{x})=0\;(j=1,\dots,n) $$

$J$ 係目標函數（objective），$g_i$ 係不等式約束（inequality constraints），$h_j$ 係等式約束（equality constraints，通常係平衡或守恆方程）。呢個寫法嘅價值唔係要你真係用優化器解晒所有設計，而係逼你分清楚：邊啲係唔可以違反嘅硬約束（規範安全、法規），邊啲係可以取捨嘅目標（成本對碳排、工期對擾民）。畢業設計評分最常見嘅失敗，唔係計錯數，而係把硬約束當目標嚟「平衡」，或者把個人偏好扮成規範要求。

```mermaid
flowchart LR
    M1["守恆與平衡<br/>Conservation"] --> M2["狀態與演化<br/>State evolution"]
    M2 --> M3["離散化與誤差<br/>Discretisation"]
    M3 --> M4["不確定性傳播<br/>Uncertainty"]
    M4 --> M5["約束下取捨<br/>Constrained design"]
    M5 -.->|"設計改咗系統<br/>feedback"| M1
```

五個模型係一個閉環：設計決定改變系統，系統守恆律再產生新狀態，數值模型近似佢，不確定性評估可信度，最後再回到取捨。邊一格斷咗，工程判斷就喺嗰度漏氣。

## 7. 三個根本分歧 Three Fundamental Tensions

讀 GDR 時會感到「點解唔同科講法唔同」，多數唔係邊科錯，而係工程本身有三組拉鋸。認清分歧，先唔會用錯工具。

### 分歧一：解析理解 vs 數值求解 Analytical Insight vs Numerical Solution

18.03 追求閉式解（closed-form solution）：一條式睇晒參數影響，$k$ 加倍頻率點變，一眼可見。1.000 面對嘅現實係：幾何不規則、材料非線性、荷載係實測時程，閉式解唔存在，只能離散求解，答案係一堆數字而唔係一條式。分歧嘅正確處理唔係二選一，而係分工：用解析解驗證數值模型（benchmark），用數值模型處理真實複雜度，再用解析直覺檢查數值結果是否合理（量級、趨勢、極限情況）。只識解析會喺真實項目寸步難行；只識數值會喺軟件出錯時毫無察覺——有限元軟件永遠會畀你一個數，啱唔啱係你嘅責任。

### 分歧二：頻率派 vs 貝葉斯派 Frequentist vs Bayesian

1.010A 會同時埋下兩種機率觀。頻率派（frequentist）把機率理解為長期重複試驗嘅頻率，參數係固定未知常數，信心區間（confidence interval）講嘅係程序嘅覆蓋率。貝葉斯派（Bayesian）把機率理解為信念程度，參數本身有分佈，新數據透過貝葉斯定理更新先驗（prior）成後驗（posterior）：

$$ p(\theta\mid D)=\frac{p(D\mid\theta)\,p(\theta)}{p(D)} $$

工程上兩者都有地盤：規範校準、大量試驗數據適合頻率派；地質參數、既有結構評估、監測數據更新（structural health monitoring）天然適合貝葉斯，因為你永遠有先驗知識又永遠數據不足。歷史錨點要記準：Thomas Bayes 嘅論文係 1763 年身後由 Richard Price 整理發表；Pierre-Simon Laplace 喺 1812 年《Théorie analytique des probabilités》把機率論系統化。唔好把貝葉斯講成「新潮 AI 方法」——佢比現代統計學仲早，爭議亦持續咗兩個半世紀。

### 分歧三：預測準確 vs 決策穩健 Predictive Accuracy vs Robust Decision

1.074 教你追求模型擬合與預測準確（$R^2$、交叉驗證、殘差診斷），但 1.101／1.013 提醒你：設計決策面對嘅係未見過嘅未來荷載、氣候、用途改變，過度擬合歷史數據嘅模型反而脆弱。穩健設計（robust design）寧願喺已知場景略為次優，都要喺未知擾動下唔崩潰。呢個分歧喺氣候適應最尖銳：用過去五十年降雨紀錄擬合嘅排水設計，喺氣候變化下可能系統性偏細；工程師要決定幾時尊重數據、幾時超越數據加安全邊際。冇公式可以自動答呢條問題，呢個正係設計課存在嘅理由。

```mermaid
flowchart TD
    T1["解析 vs 數值"] --> R1["解析驗證數值<br/>數值處理複雜"]
    T2["頻率 vs 貝葉斯"] --> R2["大數據用頻率<br/>先驗+監測用貝葉斯"]
    T3["預測 vs 穩健"] --> R3["擬合歷史<br/>但為未來留邊際"]
    R1 --> D["工程判斷<br/>Engineering judgement"]
    R2 --> D
    R3 --> D
```

## 8. 十條深度問題 Ten Deep Questions

以下問題唔係考試題，係讀完六科應該能夠自己辯論嘅問題。每條附「點諗」提示，唔附標準答案——有標準答案嘅就唔叫深度問題。

1. **點解土木工程嘅安全係用機率講，而唔係用「絕對唔會倒」講？** 提示：荷載與強度分佈重疊嘅尾巴面積就係失效機率；絕對安全需要無限材料。延伸去可靠性指標 $\beta$ 同目標失效機率點樣由社會風險容忍度決定。
2. **微分方程嘅「解」喺工程入面究竟係乜？** 提示：解析解係函數，數值解係一串數字加誤差界；邊個先算「知道答案」？諗下驗證（verification，方程解啱未）同確認（validation，方程啱唔啱）嘅分別。
3. **點解相關性比方差更危險？** 提示：用模型四條式，比較獨立與完全正相關時輸出方差；再諗共同原因失效（common-cause failure）喺冗餘設計入面點樣令「雙保險」失效。
4. **PCA 搵到嘅主成分係真實物理機制，定只係數學旋轉？** 提示：Karl Pearson 1901 年提出主成分思想，Harold Hotelling 1933 年發展成而家嘅形式；成分可解釋性要靠領域知識，唔係特徵值大小自動保證。
5. **迴歸係因果定相關？設計可唔可以建基於迴歸？** 提示：混雜變量（confounding）、外推風險（extrapolation）；經驗公式喺規範入面嘅地位——佢哋係被試驗範圍同安全係數包住嘅迴歸。
6. **步長／網格揀幾密先算夠？邊個決定「夠」？** 提示：收斂研究、關注量嘅敏感度、決策是否會因加密而改變；誤差預算要同安全邊際比較，唔係同零比較。
7. **先驗分佈係知識定偏見？** 提示：貝葉斯更新入面先驗點樣被數據沖淡；數據少時先驗主導係優點定危險；點樣向審查者交代先驗來源。
8. **設計準則之間衝突時，邊個話事？** 提示：安全係硬約束，成本、碳排、美學係目標；但「安全邊際加幾多」本身已經係價值判斷。諗持份者、法規、專業責任三者嘅次序。
9. **模型簡化到咩程度先算唔負責任？** 提示：簡化假設清單（assumptions register）、敏感度分析、極限情況檢查；邊啲簡化係保守、邊啲係唔保守，必須逐項講明。
10. **畢業設計嘅「好」點樣量度，如果冇標準答案？** 提示：準則滿足程度、取捨理據、風險識別、溝通清晰度、可施工性；呢套評分邏輯其實就係真實工程投標同設計審查嘅邏輯。

```mermaid
mindmap
  root((GDR 深度問題))
    安全與機率
      失效尾巴
      可靠性指標
    模型與現實
      驗證與確認
      簡化責任
    數據與因果
      PCA 解釋
      迴歸外推
    決策與價值
      硬約束
      持份者次序
```

## 9. 五個 Deep Dive Five Deep Dives

### Deep Dive 1：由 ODE 到有限元——同一條方程，三種面貌

一條樑嘅撓曲方程 $EI\,w''''(x)=q(x)$ 係四階 ODE；18.03 教你對簡單荷載求解析解同邊界條件處理。1.000 把樑切成單元，每個單元用形函數（shape functions）近似位移，組裝成線性系統 $\mathbf{K}\mathbf{u}=\mathbf{F}$。去到專科結構分析，同一系統加上幾何非線性、材料屈服、動力項 $\mathbf{M}\ddot{\mathbf{u}}+\mathbf{C}\dot{\mathbf{u}}+\mathbf{K}\mathbf{u}=\mathbf{F}(t)$，就係地震時程分析。睇通呢條線，就唔會覺得有限元係「軟件操作」：佢係微分方程嘅離散化，剛度矩陣係微分算子嘅矩陣化身，邊界條件處理錯，成個解都係廢嘅——同 ODE 漏咗初始條件一模一樣。

```mermaid
flowchart LR
    A["ODE<br/>EI w'''' = q"] --> B["弱形式<br/>Weak form"]
    B --> C["單元離散<br/>Element discretisation"]
    C --> D["組裝<br/>K u = F"]
    D --> E["動力擴展<br/>M,C,K 系統"]
    E --> F["非線性 / 地震<br/>Nonlinear analysis"]
```

### Deep Dive 2：可靠性——由機率課直達規範條文

1.010A 嘅隨機變量去到設計規範，變成部分係數（partial factors）同荷載組合。背後嘅形式模型係極限狀態函數（limit state function）$g(\mathbf{X})=R-S$，$R$ 抗力、$S$ 荷載效應，失效即 $g<0$。Alfred Freudenthal 1947 年把機率方法系統引入結構安全討論；C. Allin Cornell 1969 年提出以可靠性指標 $\beta$ 量度安全邊際；Hasofer 與 Lind 1974 年給出幾何上一致嘅 $\beta$ 定義（標準正態空間入面原點到失效面嘅最短距離）。近似關係係：

$$ P_f=P(g(\mathbf{X})<0)\approx\Phi(-\beta) $$

$\Phi$ 係標準正態 CDF。$\beta=3.8$ 約對應 $P_f\approx7\times10^{-5}$（50 年參考期量級，實際目標值視規範與後果等級而定，唔好死記一個數套落所有情況）。理解呢條線，先明白規範係數唔係「拍腦袋保守」，而係把目標失效機率翻譯成工程師日常可用嘅確定性格式；亦明白點解新材料、新荷載型式唔可以隨便套用舊係數——校準基礎唔同。

### Deep Dive 3：迴歸與 PCA——數據課嘅兩把刀

1.074 嘅核心工具其實只有兩把。第一把係迴歸：用最小二乘（least squares）揀參數令殘差平方和最小，正規方程（normal equations）係佢嘅代數面貌：

$$ \hat{\boldsymbol{\beta}}=(\mathbf{X}^{\mathsf T}\mathbf{X})^{-1}\mathbf{X}^{\mathsf T}\mathbf{y},\qquad \mathbf{e}=\mathbf{y}-\mathbf{X}\hat{\boldsymbol{\beta}} $$

第二把係 PCA：對協方差矩陣 $\boldsymbol{\Sigma}$ 做特徵分解，最大特徵值方向就係數據變化最大嘅方向：

$$ \boldsymbol{\Sigma}\mathbf{v}_k=\lambda_k\mathbf{v}_k,\qquad \text{explained variance ratio}=\frac{\lambda_k}{\sum_j\lambda_j} $$

兩把刀嘅共同紀律係診斷：迴歸要睇殘差圖、槓桿值、多重共線性；PCA 要睇解釋方差、成分載荷、標準化與否。Ronald Fisher 1925 年《Statistical Methods for Research Workers》奠定咗現代統計推斷嘅好多習慣（顯著性、方差分析）；今日用 Python 一行做完嘅分析，判斷責任仍然喺人身上——軟件唔會警告你外推、混雜或者數據洩漏。

### Deep Dive 4：設計入門點解要咁早——1.101 嘅隱藏課程

好多人以為設計係「學晒理論先做」，MIT 把 1.101 放喺前段係刻意嘅：設計思維（design thinking）——定義問題、生成方案、按準則篩選、原型與測試、迭代——需要同技術課並行生長，唔係畢業先補。早期設計課嘅真正產出唔係方案本身，而係三種習慣：第一，把模糊需求翻譯成可量度準則；第二，保留多個方案到有證據先淘汰，而唔係第一日鎖死；第三，寫低假設同取捨理由，令別人可以審查。呢三種習慣去到 1.013 就係評分核心，去到職場就係設計審查同投標嘅生存技能。可持續性（sustainability）同蘊含碳喺呢科出現亦唔係裝飾：碳排係約束定目標、邊界劃喺邊、數據質素點交代，全部係模型五嘅實戰。

### Deep Dive 5：畢業設計點解係 12 學分——整合本身係一門技術

1.013 佔 GDR 超過五分一學分，因為整合（integration）唔係把各科作業釘埋一齊。真實項目入面，模型選擇影響計算量，計算結果影響方案取捨，數據質素影響安全邊際，持份者意見影響準則權重，工期預算反過來限制分析深度。團隊協作、版本管理、圖紙與報告一致性、口頭答辯，全部係工程交付嘅一部分。歷史上工程教育長期偏重分析（analysis）輕設計（design），MIT 呢個結構——設計入門喺前、畢業設計收尾、中間數學統計計算——係對嗰種偏向嘅刻意修正。自學者冇團隊項目，都應該自己製造一個整合練習：揀一個細結構或環境系統，由守恆方程寫起，數值求解，加不確定性分析，最後寫一頁設計建議同取捨理據；做唔到呢一步，六科只係六堆分開嘅知識。

```mermaid
flowchart TD
    P["問題定義<br/>Problem framing"] --> C1["準則與約束<br/>Criteria"]
    C1 --> S["方案生成<br/>Alternatives"]
    S --> A["分析：方程+數值+統計<br/>Analysis"]
    A --> E["按準則評估<br/>Evaluation"]
    E -->|"唔合格 / 有更好"| S
    E -->|"合格"| D["交付：圖紙+報告+答辯<br/>Delivery"]
```

## 10. 十個詳解：六科點咬合、點排自學次序 Ten Detailed Notes

### 詳解 1：18.03 係邊界條件嘅學校，唔只係解題技巧

自學 18.03 最易浪費時間嘅地方，係沉迷特殊解法而忽略建模：寫方程、定初始／邊界條件、檢查單位、解釋解嘅物理意義。之後每一科都重用呢套：1.000 嘅邊界條件、專科嘅支座與荷載、環境課嘅入流濃度。建議每條題都寫四行：系統係乜、狀態變量係乜、方程邊度嚟、條件邊度嚟；解法反而係最後一步。

### 詳解 2：1.000 要同 18.03 並行，唔好等「數學學完先學程式」

數值方法係微分方程嘅另一半：Euler 法、Runge–Kutta、有限差分，全部係把導數定義離散化。並行學嘅好處係即刻有驗證對象——數值解同解析解畫埋同一張圖，步長影響一目了然。等數學「學完」先寫程式，通常等到忘記晒。程式紀律（版本管理、函數拆分、測試、單位註解）要由第一個作業開始，唔好等畢業設計先補。

### 詳解 3：1.010A 嘅次序係分佈先於推斷，唔好跳步

隨機變量、PDF／CDF、期望方差、條件機率、常見分佈（正態、對數正態、Poisson、指數），係之後所有統計嘅地基。工程例子要即刻掛鈎：材料強度常用對數正態（唔可以負值）、極端風速／降雨涉及極值分佈、事件發生次數用 Poisson。分佈揀錯，尾巴機率可以差幾個數量級，平均值啱都冇用。

### 詳解 4：1.074／1.073 揀邊科，用「數據從邊度嚟」決定

走環境、水文、空氣質素方向，1.073 嘅時間序列同監測數據例子會直接對口；走結構、交通、通用數據方向，1.074 嘅多變量方法覆蓋較闊。兩科共同底線係迴歸診斷同不確定性表達；邊科都好，要識講信賴／預測區間嘅分別，唔好只報點估計。

### 詳解 5：統計課同設計課之間隔住一條「決策」橋

數據分析畀你估計同區間，設計要你喺區間入面揀一個值嚟起嘢。橋樑就係特徵值（characteristic value）、分位數（quantile）同安全邊際嘅概念：例如強度取低分位、荷載取高分位。讀統計時每學一個估計量，就問一句「設計入面我會用邊個分位、點解」，統計就唔會停留喺考試層面。

### 詳解 6：1.101 唔好當「軟課」跳過

自學者最易跳過設計入門，覺得冇公式就冇內容。恰恰相反，準則制定、方案比較矩陣、生命週期思維，係畢業設計同職場最先被考嘅嘢。最低限度要做一次完整練習：一個小設計問題、至少三個方案、量化準則表、取捨理據一頁。冇呢個練習，之後技術再強都只係「識計唔識揀」。

### 詳解 7：自學次序建議（全職自學約兩至三個學期量級）

次序原則係依賴關係行先、並行互驗、設計早入場：

| 階段 Stage | 科目 Courses | 理由 Rationale | 產出 Output |
|---|---|---|---|
| 1 | 18.03 + 1.000 並行 | 方程與數值互驗 | 一個 ODE 模型加數值求解同收斂檢查 |
| 2 | 1.010A | 不確定性語言 | 一份荷載／強度分佈分析 |
| 3 | 1.074 或 1.073 | 由數據學模型 | 一份迴歸／PCA 報告連診斷 |
| 4 | 1.101 | 準則與取捨 | 三方案比較同決策理據 |
| 5 | 1.013 式整合項目 | 總驗收 | 完整小項目：建模、計算、統計、設計、報告 |

時間唔夠時嘅壓縮法：18.03 只取一階、二階線性、Laplace、Fourier 核心；1.000 只取 Python 基礎、求根、積分、ODE 數值解、線性系統；統計唔好壓縮概念，只壓縮題量。壓縮設計課最唔划算，因為佢學分少但整合價值高。

```mermaid
gantt
    title 自學次序 Self-study sequence
    dateFormat  YYYY-MM-DD
    section 地基
    18.03 微分方程      :a1, 2027-01-01, 90d
    1.000 程式與數值    :a2, 2027-01-15, 90d
    section 統計
    1.010A 機率         :b1, after a1, 60d
    1.074 多變量分析    :b2, after b1, 60d
    section 設計
    1.101 設計入門      :c1, after b1, 45d
    1.013 整合項目      :c2, after b2, 75d
```

### 詳解 8：每科嘅「合格線」點樣自測

唔好用「睇完片」做完成標準，用產出做標準。18.03：唔睇筆記寫出振動方程並解釋 $\omega_n$、$\zeta$。1.000：寫程式解一個 ODE，畫步長收斂圖並解釋誤差階。1.010A：畀一組強度數據，揀分佈、估參數、計低分位值並講明假設。1.074：做一次迴歸加殘差診斷，講得出邊個變量唔應該入模型同點解。1.101：交到三方案準則比較表。1.013：交到一份陌生人睇得明、查得到假設嘅整合報告。六項都做到，先算 GDR 真正過關。

### 詳解 9：常見斷裂點同補救

斷裂一：數學同程式分家——補救係每個解析題都用程式驗證一次。斷裂二：統計只識套公式——補救係每個方法都用自己嘅工程數據行一次。斷裂三：設計同分析分家——補救係每個分析練習最後加一段「所以設計上我會點揀」。斷裂四：只報點值唔報區間——補救係所有結果強制附單位、不確定性、假設三件套。呢四個斷裂正係畢業設計同初入職場最常見嘅扣分位。

### 詳解 10：GDR 之後點接專修——唔好學完就封存

入結構方向，18.03 振動同 1.000 有限元會變成結構動力學同進階分析；入環境方向，守恆模型同 1.073 時間序列會變成水質與空氣模型；入交通方向，機率同迴歸會變成交通流與需求預測；入岩土方向，不確定性傳播會變成邊坡與基礎可靠性。建議每入一科專修，寫低佢用咗 GDR 邊個模型、邊條方程、邊個統計工具；呢張個人地圖累積落去，就係你自己嘅工程思維索引，亦係面試同專業評審（Professional Review）最有說服力嘅素材。

## 11. 學者與年份速查 Scholars and Years

| Scholar 學者 | Year 年份 | Contribution 貢獻 | 對應科目 |
|---|---|---|---|
| Thomas Bayes | 1763（身後發表） | 條件機率與信念更新嘅基礎論文 | 1.010A |
| Pierre-Simon Laplace | 1812 | 《Théorie analytique des probabilités》系統化機率論 | 1.010A |
| Karl Pearson | 1901 | 主成分分析嘅思想源頭 | 1.074 |
| Ronald A. Fisher | 1925 | 《Statistical Methods for Research Workers》，現代統計推斷 | 1.074 |
| Harold Hotelling | 1933 | 主成分分析嘅現代形式 | 1.074 |
| Alfred M. Freudenthal | 1947 | 機率方法引入結構安全 | 1.010A 之後 |
| C. Allin Cornell | 1969 | 可靠性指標 $\beta$ 嘅提出 | 1.010A 之後 |
| Hasofer & Lind | 1974 | $\beta$ 嘅幾何一致定義 | 1.010A 之後 |

引用紀律：年份同貢獻以上表呢類公認里程碑為限；唔肯定嘅「某人某年講過」唔好寫入報告，工程文件入面捏造出處同計錯數一樣係誠信問題。

## 12. 一頁總結 One-page Summary

- GDR 六科係一條鏈：寫方程（18.03）→ 解方程（1.000）→ 量化不確定（1.010A）→ 由數據學模型（1.074／1.073）→ 做取捨（1.101）→ 整合交付（1.013）。
- 五個心智模型：守恆、狀態演化、離散誤差、不確定性傳播、約束取捨；陌生問題先問屬於邊個模型。
- 三個分歧要識分工：解析驗證數值、頻率與貝葉斯各有地盤、預測準確唔等於決策穩健。
- 自學次序跟依賴走，數學程式並行，設計早入場，整合項目收尾；用產出而唔係用「睇完」做合格線。
- 所有結果附單位、不確定性、假設；所有引用查得出處。呢兩句就係 GDR 想訓練嘅工程師紀律。
