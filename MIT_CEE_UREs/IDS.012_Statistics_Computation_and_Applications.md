# IDS.012 Statistics, Computation and Applications 統計、計算與應用

**MIT IDSS (cross-listed) | CEE Restricted Elective (Systems, data analytics focus) | 12 units**

## 課程定位 Course Positioning

這門課的核心不是背誦一堆檢定名稱，而是學會在資料不完整、量測有噪音、模型只是近似的情況下，仍然作出可辯護的推論與決策。對土木與環境工程學生而言，感測器讀數、交通流量、橋梁應變、降雨紀錄與臨床或產品實驗看似相距甚遠，卻共享同一個問題：我們觀察到的只是隨機實現的一次結果，真正想知道的卻是背後機制、未來表現或干預效果。統計思維要求把估計值、標準誤、假設、資料生成過程與決策損失放在同一張桌上討論，而不是把軟體輸出的一顆星號當成結論。計算則擴大了可用方法的邊界，使重抽樣、貝氏階層模型、狀態空間模型與大規模最佳化從紙上公式變成日常工具。

The core of this course is not memorizing the names of tests; it is learning to make defensible inferences and decisions when data are incomplete, measurements are noisy, and models are only approximations. For civil and environmental engineering students, sensor readings, traffic counts, bridge strains, rainfall records, and clinical or product experiments look far apart, yet they share one problem: what we observe is a single random realization, while what we want to know is the underlying mechanism, future performance, or the effect of an intervention. Statistical thinking puts the estimate, its standard error, the assumptions, the data-generating process, and the decision loss on the same table, instead of treating a star printed by software as a conclusion. Computation widens the frontier of usable methods, turning resampling, Bayesian hierarchical models, state-space models, and large-scale optimization from paper formulas into everyday tools.

自學路徑可以由機率與線性代數出發，經探索性資料分析、迴歸與廣義線性模型，再進入重抽樣、貝氏推論、因果推論、時間序列與機器學習的交叉地帶。原課程建議與 1.074、1.010A、1.024 等科目配對，並使用 R 的 tidyverse 與 brms、Python 的 statsmodels、PyMC 與 scikit-learn，以及 Stan 作為機率程式語言。工具選擇本身不是學習目標；真正重要的是能說明每個工具背後的模型、能檢查收斂與診斷、能用模擬驗證自己的程式，並能把結果寫成非統計專家也能正確理解的報告。換言之，程式碼是實驗室，圖表是證據，文字則是把證據轉成決策的橋梁。

A self-study path can start from probability and linear algebra, pass through exploratory data analysis, regression, and generalized linear models, and then enter the intersection of resampling, Bayesian inference, causal inference, time series, and machine learning. The original course notes suggest pairing it with subjects such as 1.074, 1.010A, and 1.024, and using R with tidyverse and brms, Python with statsmodels, PyMC, and scikit-learn, and Stan as a probabilistic programming language. Tool choice itself is not the learning goal; what matters is being able to state the model behind each tool, check convergence and diagnostics, validate your own code by simulation, and write results so that non-statisticians can understand them correctly. In other words, code is the laboratory, graphics are the evidence, and prose is the bridge that turns evidence into decisions.

## 雙語關鍵概念表 Bilingual Key Concepts

| English | 中文 | Definition / 定義 | Civil / data application 應用 |
|---|---|---|---|
| Estimand | 估計目標量 | The precisely defined quantity to be learned | 平均延誤、失效機率、處理效果 |
| Sampling distribution | 抽樣分布 | Distribution of an estimator over repeated samples | 標準誤與信賴區間的基礎 |
| Confidence interval | 信賴區間 | Interval procedure with stated long-run coverage | 橋梁載重效應的不確定範圍 |
| Prediction interval | 預測區間 | Interval for a future observation | 明日流量或下一次洪峰 |
| p-value | p 值 | Tail probability under a null model | 檢定相容性而非效果大小 |
| Likelihood | 似然函數 | Probability of data as a function of parameters | 參數估計與模型比較 |
| Prior / posterior | 先驗／後驗 | Belief before / after observing data | 階層模型與部分匯聚 |
| Bootstrap | 自助重抽樣 | Resampling observations with replacement | 中位數與複雜統計量的區間 |
| MCMC | 馬可夫鏈蒙地卡羅 | Sampling from a posterior via a Markov chain | 高維貝氏推論 |
| EM algorithm | 期望最大化演算法 | Alternating expectation and maximization steps | 混合模型與缺失資料 |
| Confounding | 混雜 | A common cause distorting an association | 觀測性因果研究的主要威脅 |
| Propensity score | 傾向分數 | Probability of treatment given covariates | 匹配、加權與分層 |
| False discovery rate | 錯誤發現率 | Expected proportion of false rejections | 基因體學與大規模篩選 |
| State-space model | 狀態空間模型 | Latent state plus observation equation | 感測器融合與即時估計 |
| Kalman filter | 卡爾曼濾波器 | Recursive linear-Gaussian state estimator | 定位、流量與結構健康監測 |
| Cross-validation | 交叉驗證 | Estimating out-of-sample performance by folds | 模型選擇與調參 |
| Calibration | 校準 | Agreement between predicted and observed frequencies | 風險預測的可信度 |
| Partial pooling | 部分匯聚 | Sharing information across groups with shrinkage | 多橋梁、多城市、多站點分析 |
| Simpson's paradox | 辛普森悖論 | Association reverses after stratification | 分組結構造成的誤讀 |
| Sensitivity analysis | 敏感度分析 | Checking conclusions under changed assumptions | 未量測混雜與先驗選擇 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：量化不確定性 Mental Model 1: Quantify Uncertainty

第一個心智模型是把每個數字都看成帶有誤差棒的估計，而不是事實本身。樣本平均數 $\bar{X}$ 估計母體平均數 $\mu$ 時，其抽樣變異約為 $\sigma^2/n$，因此樣本量增加四倍，標準誤才約減半；這個平方根律是所有樣本量規劃的起點。信賴區間、後驗區間、預測區間與容忍區間回答不同問題，混用它們會在工程決策中造成系統性錯誤：估計平均沉陷量需要的是參數區間，預測下一場暴雨的逕流量需要的是預測區間，而保證絕大多數構件強度高於門檻則需要容忍區間。專家會先問「不確定的是什麼、對誰而言、在什麼重複抽樣或後驗意義下」，然後才選公式。

The first mental model treats every number as an estimate with an error bar, not as a fact itself. When a sample mean $\bar{X}$ estimates a population mean $\mu$, its sampling variance is about $\sigma^2/n$, so quadrupling the sample size only halves the standard error; this square-root law is the starting point of all sample-size planning. Confidence intervals, posterior intervals, prediction intervals, and tolerance intervals answer different questions, and mixing them up creates systematic errors in engineering decisions: estimating mean settlement needs a parameter interval, predicting runoff from the next storm needs a prediction interval, and guaranteeing that most component strengths exceed a threshold needs a tolerance interval. Experts first ask what is uncertain, for whom, and under what repeated-sampling or posterior meaning, and only then choose a formula.

量化不確定性也包含區分隨機誤差與系統偏差。增加樣本量能壓低變異，卻不能修正量測儀器校準錯誤、抽樣框遺漏或混雜造成的偏差；一個非常精確但有偏的估計比一個較不精確但近似無偏的估計更危險，因為它給人虛假的信心。均方誤差分解 $\mathrm{MSE}=\mathrm{Bias}^2+\mathrm{Var}$ 正是把這件事寫成公式：最佳方法不一定無偏，適度收縮往往能以小偏差換取大幅變異下降。工程上的安全係數、統計上的收縮估計與機器學習的正則化，表面語言不同，底層都在做偏差與變異的交換。

Quantifying uncertainty also means distinguishing random error from systematic bias. Larger samples reduce variance but cannot fix miscalibrated instruments, sampling-frame omissions, or confounding bias; a very precise but biased estimate is more dangerous than a less precise but nearly unbiased one, because it creates false confidence. The mean-squared-error decomposition $\mathrm{MSE}=\mathrm{Bias}^2+\mathrm{Var}$ writes this as a formula: the best method need not be unbiased, and modest shrinkage often trades a small bias for a large variance reduction. Safety factors in engineering, shrinkage estimators in statistics, and regularization in machine learning use different surface language, but underneath they all trade bias against variance.

### 心智模型二：先探索、後確認 Mental Model 2: Explore, Then Confirm

第二個心智模型把分析分成探索與確認兩個階段，並嚴格管理兩者之間的界線。探索性資料分析（EDA）用圖形、摘要與殘差檢查來發現資料的形狀、異常值、缺失模式與可能的非線性關係，Tukey (1977) 正是這一傳統的奠基者。探索的價值在於讓資料說話，危險則在於研究者看過資料後再挑選假設，卻用同一批資料做確認性檢定，於是名義上的 p 值失去校準。成熟的做法是預先註冊主要假設、保留測試集、或把探索發現標示為假設生成而非證據，並在新資料上驗證。

The second mental model divides analysis into exploration and confirmation and strictly manages the boundary between them. Exploratory data analysis (EDA) uses graphics, summaries, and residual checks to discover the shape of the data, outliers, missingness patterns, and possible nonlinear relationships, a tradition founded by Tukey (1977). The value of exploration is letting the data speak; its danger is that researchers peek at the data, choose hypotheses, and then test them on the same data, so nominal p-values lose their calibration. Mature practice pre-registers primary hypotheses, holds out a test set, or labels exploratory findings as hypothesis-generating rather than evidence, to be validated on new data.

探索與確認的張力在現代大資料中更尖銳，因為變數數量龐大、研究者自由度極高，任何資料集都能被挖出「顯著」結果。這不是禁止探索的理由，而是要求透明記錄分析路徑、使用多重檢定校正、報告所有嘗試過的規格，並以交叉驗證或外部複製來衡量可重現性。對工程監測而言，先用圖形發現感測器漂移或異常模式，再用預先定義的警報規則在未來資料上確認，遠比事後挑選門檻來解釋已知事件更可信。紀律不是創造力的敵人，而是讓發現能被別人相信的條件。

The tension between exploration and confirmation is sharper with modern big data, because with many variables and high researcher degrees of freedom, any dataset can be mined for "significant" results. This is not a reason to ban exploration; it is a reason to record the analysis path transparently, use multiple-testing corrections, report all specifications tried, and measure reproducibility with cross-validation or external replication. In engineering monitoring, using graphics to discover sensor drift or anomalous patterns and then confirming with pre-defined alarm rules on future data is far more credible than choosing thresholds after the fact to explain known events. Discipline is not the enemy of creativity; it is the condition that lets discoveries be believed by others.

### 心智模型三：計算即方法 Mental Model 3: Computation Is a Method

第三個心智模型是承認計算不只是把公式算得更快，而是創造了全新的統計方法。自助法用重抽樣近似抽樣分布，馬可夫鏈蒙地卡羅（MCMC）讓高維後驗分布可被抽樣，期望最大化（EM）演算法把含潛在變數的似然最佳化拆成可處理的步驟，變分推論則把推論改寫成最佳化問題。這些方法共同的哲學是：當解析解不存在時，用受控的隨機模擬或迭代近似取代它，並量化近似本身的誤差。Efron 與 Tibshirani (1993) 對自助法的系統化，正是計算改變統計學面貌的代表作。

The third mental model recognizes that computation does not merely evaluate formulas faster; it creates entirely new statistical methods. The bootstrap approximates sampling distributions by resampling, Markov chain Monte Carlo (MCMC) makes high-dimensional posteriors samplable, the expectation-maximization (EM) algorithm decomposes likelihood optimization with latent variables into tractable steps, and variational inference rewrites inference as optimization. Their shared philosophy is: when no analytic solution exists, replace it with controlled random simulation or iterative approximation, and quantify the error of the approximation itself. The systematization of the bootstrap by Efron and Tibshirani (1993) is a landmark of how computation changed the face of statistics.

計算方法帶來新的責任：必須檢查蒙地卡羅誤差、鏈的混合與收斂、隨機種子的可重現性，以及程式是否真的實作了宣稱的模型。一個常見而有力的驗證習慣是模擬校準：先從已知參數生成假資料，確認估計程序能回收真值且區間覆蓋率正確，再把同一程序套用到真實資料。若程序在自己生成的資料上都失敗，它在真實資料上的輸出就沒有解釋資格。計算能力越強，越需要這種自我懷疑，因為錯誤的模型也能被算得非常精確。

Computational methods bring new responsibilities: checking Monte Carlo error, chain mixing and convergence, reproducibility of random seeds, and whether the code actually implements the claimed model. A common and powerful validation habit is simulation calibration: generate fake data from known parameters, verify that the estimation procedure recovers the truth with correct interval coverage, and only then apply the same procedure to real data. If a procedure fails on data you generated yourself, its output on real data has no claim to interpretation. The stronger the computation, the more this self-skepticism is needed, because a wrong model can also be computed very precisely.

```mermaid
flowchart TD
    A[Define estimand 定義目標量] --> B[Explore data 探索資料]
    B --> C{Model assumptions hold? 假設成立嗎}
    C -->|Yes 是| D[Fit model 擬合模型]
    C -->|No 否| E[Revise model 修訂模型]
    E --> B
    D --> F[Diagnose residuals and convergence 診斷]
    F --> G{Diagnostics pass? 診斷通過嗎}
    G -->|No 否| E
    G -->|Yes 是| H[Report estimate with uncertainty 報告估計與不確定性]
    H --> I[Decide under loss 在損失下決策]
```


### 心智模型四：預測不等於因果 Mental Model 4: Prediction Is Not Causation

第四個心智模型區分「預測 $Y$」與「改變 $X$ 會如何影響 $Y$」這兩個完全不同的任務。預測模型利用任何與結果相關的訊號，包括結果的代理變數甚至後果本身，只要在相同分布下準確即可；因果模型則必須回答干預問題，例如加寬道路是否真的減少壅塞、某種維修策略是否真的延長橋梁壽命。Pearl (2009) 的因果圖語言把混雜、中介與碰撞變數的區別形式化，提醒我們調整錯誤的變數不但不能消除偏差，反而可能製造偏差。隨機實驗之所以珍貴，是因為隨機化在期望上切斷了處理與所有混雜因素的連結。

The fourth mental model distinguishes "predicting $Y$" from "how changing $X$ would affect $Y$," two completely different tasks. A prediction model may use any signal correlated with the outcome, including proxies or even consequences of the outcome, as long as it is accurate under the same distribution; a causal model must answer an intervention question, such as whether widening a road truly reduces congestion or whether a maintenance strategy truly extends bridge life. The causal-graph language of Pearl (2009) formalizes the distinction among confounders, mediators, and colliders, reminding us that adjusting for the wrong variables can create bias instead of removing it. Randomized experiments are precious because randomization severs, in expectation, the link between treatment and all confounders.

在無法隨機化的場景，專家會明確寫下識別假設：無未量測混雜、正值性（每個個體都有接受各處理的非零機率）、一致性與無干擾等，並用敏感度分析追問結論對假設違反有多脆弱。傾向分數、工具變數、斷點迴歸與雙重差分都是在不同假設下購買因果識別的工具，沒有哪一個能免費得到因果結論。工程政策評估尤其容易混淆兩者：預測哪座橋最可能損壞有助於排定檢查順序，但要宣稱某種補強工法有效，則需要能排除「本來就比較危險的橋才被補強」這類選擇偏差的設計。

Where randomization is impossible, experts state identification assumptions explicitly: no unmeasured confounding, positivity (every unit has a nonzero chance of each treatment), consistency, and no interference, and then use sensitivity analysis to ask how fragile conclusions are to violations. Propensity scores, instrumental variables, regression discontinuity, and difference-in-differences are tools that purchase causal identification under different assumptions; none delivers causal conclusions for free. Engineering policy evaluation confuses the two especially easily: predicting which bridge is most likely to deteriorate helps schedule inspections, but claiming a retrofit method works requires a design that rules out selection bias such as "the most dangerous bridges were the ones retrofitted."

### 心智模型五：溝通是統計的一部分 Mental Model 5: Communication Is Part of Statistics

第五個心智模型把溝通視為統計工作本身，而非最後的包裝。圖表選擇決定讀者能看見什麼：截斷的縱軸誇大差異、雙軸圖製造虛假同步、只報告平均數掩蓋分布形狀與尾部風險。好的統計溝通同時呈現點估計、不確定性、樣本量、資料來源與關鍵假設，並用決策者能行動的單位表達效果，例如「每千輛車延誤減少幾分鐘」而非只有迴歸係數與 p 值。Gelman 等人 (2013) 強調圖形化後驗檢查與模型批判，正是把溝通與推論綁在一起的典範。

The fifth mental model treats communication as part of statistical work itself, not as final packaging. Graphical choices decide what readers can see: truncated vertical axes exaggerate differences, dual-axis plots manufacture false synchrony, and reporting only means hides distributional shape and tail risk. Good statistical communication presents the point estimate, uncertainty, sample size, data provenance, and key assumptions together, and expresses effects in units decision-makers can act on, such as "minutes of delay saved per thousand vehicles," rather than only a regression coefficient and a p-value. The emphasis of Gelman et al. (2013) on graphical posterior checks and model criticism exemplifies tying communication to inference.

溝通也包含誠實報告負面結果與不確定結論。「證據不足以區分兩個方案」是有效資訊，它指向需要更多資料或不同設計，而不是失敗；把不顯著結果藏起來會扭曲整個文獻，造成發表偏差與後續研究的資源浪費。對公共工程而言，透明報告假設與敏感度更是信任的基礎，因為決策影響的是納稅人的錢與公眾安全。統計學家的專業倫理，一半在計算正確，另一半在讓別人正確理解計算的含義與界限。

Communication also includes honestly reporting negative results and inconclusive conclusions. "The evidence cannot distinguish the two options" is valid information pointing to a need for more data or a different design, not a failure; hiding nonsignificant results distorts the whole literature, creating publication bias and wasting later research resources. For public works, transparent reporting of assumptions and sensitivities is the basis of trust, because decisions affect taxpayers' money and public safety. Half of a statistician's professional ethics lies in computing correctly, and the other half in letting others understand correctly what the computation means and where its limits lie.

```mermaid
mindmap
  root((Statistics 統計))
    Uncertainty 不確定性
      Intervals 區間
      Bias-variance 偏差變異
    Exploration 探索
      EDA 圖形探索
      Confirmation 確認
    Computation 計算
      Bootstrap 重抽樣
      MCMC 抽樣
      EM 演算法
    Causation 因果
      Experiments 實驗
      Confounding 混雜
    Communication 溝通
      Graphics 圖表
      Decisions 決策
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：頻率學派與貝氏學派 Fundamental Disagreement 1: Frequentist vs Bayesian

頻率學派最強的論點是校準與客觀性：信賴區間與檢定在重複抽樣下有可驗證的錯誤率保證，不依賴分析者的主觀先驗，因此適合監管、藥物核准與公共標準這類需要程序正義的場景。p 值與信賴區間的頻率性質可以在不引入先驗的情況下被審計，任何人用同一程序處理同一資料都得到同一結論。頻率學派也會指出，先驗選擇在資料稀少時能主導後驗，若先驗來自方便而非證據，貝氏結論只是把主觀意見包裝成機率語言。Wasserman (2004) 對兩派的並陳顯示，許多爭論其實是關於問題定義而非數學正確性。

The strongest frequentist argument is calibration and objectivity: confidence intervals and tests carry verifiable error-rate guarantees under repeated sampling and do not depend on the analyst's subjective prior, suiting regulation, drug approval, and public standards where procedural fairness matters. The frequentist properties of p-values and confidence intervals can be audited without introducing priors, and anyone applying the same procedure to the same data reaches the same conclusion. Frequentists also note that prior choice can dominate the posterior when data are scarce, and if the prior comes from convenience rather than evidence, a Bayesian conclusion merely dresses subjective opinion in probability language. The side-by-side treatment in Wasserman (2004) shows that much of the dispute concerns problem definition rather than mathematical correctness.

貝氏學派最強的論點是連貫性與直接性：後驗分布 $p(\theta\mid y)\propto p(y\mid\theta)p(\theta)$ 直接回答「給定資料，參數落在某範圍的機率是多少」，這正是決策者真正想問的問題，而頻率學派的信賴區間在嚴格意義下不能這樣解讀。貝氏框架自然處理階層結構、部分匯聚、缺失資料與不確定性傳播，並把決策寫成後驗期望損失最小化，與工程風險決策的語言完全吻合。弱資訊先驗與先驗敏感度檢查也能緩解主觀性批評：先驗不是秘密武器，而是必須公開申報的假設。實務上兩派常趨同，差異最大處在小樣本、複雜結構與需要機率陳述的決策問題。

The strongest Bayesian argument is coherence and directness: the posterior $p(\theta\mid y)\propto p(y\mid\theta)p(\theta)$ directly answers "given the data, what is the probability that the parameter lies in this range," which is exactly what decision-makers ask, while a frequentist confidence interval strictly cannot be read that way. The Bayesian framework naturally handles hierarchical structure, partial pooling, missing data, and uncertainty propagation, and writes decisions as minimizing posterior expected loss, matching the language of engineering risk decisions. Weakly informative priors and prior sensitivity checks also answer the subjectivity critique: the prior is not a secret weapon but an assumption that must be declared publicly. In practice the schools often converge; they differ most with small samples, complex structure, and decisions requiring probability statements.

### 根本分歧二：古典解析與計算重抽樣 Fundamental Disagreement 2: Classical vs Computational

古典方法最強的論點是透明與效率：閉合形式估計量、充分統計量與漸近理論讓人看清每個假設的作用，計算瞬間完成，且在模型正確時達到效率界限。解析結果還提供量綱與極限檢查，例如樣本量趨近無窮時標準誤如何縮小，這種理解是黑箱模擬難以給予的。古典派會警告，重抽樣與 MCMC 的輸出看似精確，卻可能掩蓋模型誤設、鏈未收斂或重抽樣單位錯誤等問題；算得出來不等於算得對。Casella 與 Berger (2002) 的理論基礎正是這種嚴謹性的代表。

The strongest argument for classical methods is transparency and efficiency: closed-form estimators, sufficient statistics, and asymptotic theory reveal the role of every assumption, compute instantly, and attain efficiency bounds when the model is correct. Analytic results also provide dimensional and limiting checks, such as how the standard error shrinks as sample size grows, an understanding black-box simulation rarely gives. Classical statisticians warn that resampling and MCMC output can look precise while hiding model misspecification, non-converged chains, or wrong resampling units; being computable is not the same as being correct. The theoretical foundations of Casella and Berger (2002) represent this rigor.

計算方法最強的論點是適用範圍：真實問題的中位數區間、階層模型後驗、複雜函數的標準誤往往沒有解析解，堅持閉合形式等於放棄問題或扭曲問題去遷就公式。自助法、置換檢定與 MCMC 把「假設分布形狀」換成「假設重抽樣單位與模型結構」，在許多場景更貼近資料生成過程。計算派也強調模擬本身是理解工具：親手生成資料、觀察估計量行為，比背誦漸近定理更能建立直覺。成熟的實務不是選邊站，而是用解析結果驗證模擬、用模擬探索解析假設失效的後果。

The strongest argument for computational methods is scope: median intervals, hierarchical posteriors, and standard errors of complex functionals in real problems often have no analytic solution, and insisting on closed forms means abandoning the problem or distorting it to fit formulas. The bootstrap, permutation tests, and MCMC replace "assume a distributional shape" with "assume resampling units and model structure," which in many settings matches the data-generating process better. Computational statisticians also stress that simulation is itself a tool for understanding: generating data by hand and watching estimator behavior builds intuition better than reciting asymptotic theorems. Mature practice does not pick a side; it validates simulation with analytic results and uses simulation to explore what happens when analytic assumptions fail.

### 根本分歧三：推論與預測 Fundamental Disagreement 3: Inference vs Prediction

推論導向最強的論點是可解釋性與機制理解：科學與政策需要知道哪個因素造成結果、效果有多大、換一個環境是否仍成立，這些問題要求參數有實質含義且模型結構對應機制。只追求預測準確的模型可能依賴在部署環境中會消失的代理訊號，一旦分布改變便崩潰，且無法指導干預。推論派也會指出，預測競賽的排行榜鼓勵過度調參與資料洩漏，表面的準確率提升可能只是記住了測試集的偶然模式。Hastie、Tibshirani 與 Friedman (2009) 雖以預測學習為主軸，仍不斷提醒偏差、變異與模型複雜度的權衡。

The strongest inference-oriented argument is interpretability and mechanistic understanding: science and policy need to know which factor causes an outcome, how large the effect is, and whether it survives a change of environment, which requires parameters with substantive meaning and model structure matching the mechanism. A model pursuing only predictive accuracy may rely on proxy signals that vanish in the deployment environment, collapse under distribution shift, and cannot guide intervention. Inference advocates also note that prediction leaderboards encourage over-tuning and data leakage, so apparent accuracy gains may merely memorize accidental patterns in the test set. Although Hastie, Tibshirani, and Friedman (2009) center on predictive learning, they continually emphasize the trade-offs among bias, variance, and model complexity.

預測導向最強的論點是務實與可驗證：許多真實任務只需要準確的未來數值，例如流量預報、需求預測與異常偵測，模型是否「真」不如在未見資料上的表現重要。交叉驗證與保留測試集提供了誠實的績效量測，不依賴難以驗證的識別假設；靈活的機器學習方法還能捕捉線性模型遺漏的交互作用與非線性。預測派會反問：一個係數可解釋但預測很差的模型，對需要明天數字的人有什麼用？兩派真正的分界在於任務定義，先講清楚要回答干預問題還是預報問題，方法選擇往往隨之確定。

The strongest prediction-oriented argument is pragmatism and verifiability: many real tasks need only accurate future values, such as traffic forecasting, demand prediction, and anomaly detection, where whether the model is "true" matters less than performance on unseen data. Cross-validation and held-out test sets provide honest performance measurement without relying on hard-to-verify identification assumptions, and flexible machine-learning methods capture interactions and nonlinearities that linear models miss. Prediction advocates ask in return: what use is an interpretable coefficient in a model that predicts badly, to someone who needs tomorrow's number? The real dividing line is task definition; once it is clear whether the question is intervention or forecasting, method choice usually follows.

```mermaid
sequenceDiagram
    participant D as Data 資料
    participant A as Analyst 分析者
    participant M as Model 模型
    participant C as Checker 檢查者
    A->>D: Explore and clean 探索與清理
    A->>M: Specify assumptions 設定假設
    M-->>A: Estimates and uncertainty 估計與不確定性
    A->>C: Diagnostics and simulation checks 診斷與模擬檢查
    C-->>A: Pass or revise 通過或修訂
    A->>D: Validate on held-out data 以保留資料驗證
```


## 深度探討 Deep Dives

### Deep Dive 1 深度探討一：似然、估計與區間的邏輯

似然函數 $L(\theta)=p(y\mid\theta)$ 把資料固定、讓參數變動，問的是「哪個參數值最能生成我們看到的資料」。最大似然估計在正則條件下具一致性與漸近效率，Fisher 資訊量 $I(\theta)=-\mathbb{E}[\partial^2\log L/\partial\theta^2]$ 則量化資料對參數的資訊含量，其倒數給出估計變異的下界。理解這條鏈能解釋為什麼某些參數天生難以估計：不是方法不夠努力，而是資料本身對該方向幾乎沒有資訊，例如高度共線的迴歸係數或罕見事件的機率。此時誠實的寬區間比虛假的精確點估計更有價值。

The likelihood function $L(\theta)=p(y\mid\theta)$ fixes the data and varies the parameter, asking "which parameter value most plausibly generated what we saw." Maximum likelihood estimation is consistent and asymptotically efficient under regularity conditions, and Fisher information $I(\theta)=-\mathbb{E}[\partial^2\log L/\partial\theta^2]$ quantifies how much information the data carry about the parameter, its inverse bounding estimator variance from below. Understanding this chain explains why some parameters are inherently hard to estimate: not because the method lacks effort, but because the data contain almost no information in that direction, as with highly collinear regression coefficients or rare-event probabilities. Then an honest wide interval is worth more than a falsely precise point estimate.

區間估計的方法選擇反映假設強弱。Wald 區間用常態近似與估計標準誤，簡單但在小樣本或邊界參數（如接近零的比例）時表現差；剖面似然區間用似然比檢定反演，形狀可不對稱，通常更可靠；自助區間與貝氏可信區間則分別用重抽樣與後驗分布刻畫不確定性。專家不會只報一個區間就結束，而會檢查不同方法是否大致一致，不一致本身就是模型或近似有問題的訊號。把區間畫在效果量尺度上、並標出實質重要門檻，能讓讀者同時判斷統計顯著與實務重要性。

The choice of interval method reflects the strength of assumptions. Wald intervals use a normal approximation with an estimated standard error; they are simple but perform poorly with small samples or boundary parameters such as proportions near zero. Profile-likelihood intervals invert likelihood-ratio tests, can be asymmetric, and are usually more reliable; bootstrap intervals and Bayesian credible intervals characterize uncertainty through resampling and the posterior respectively. Experts do not report one interval and stop; they check whether different methods roughly agree, since disagreement itself signals a problem with the model or approximation. Plotting intervals on the effect-size scale with a marker for practical importance lets readers judge statistical significance and practical importance together.

$$ \hat{\theta} \pm z_{1-\alpha/2}\,\widehat{\mathrm{SE}}(\hat{\theta}), \qquad \mathrm{SE}(\bar{X})=\frac{s}{\sqrt{n}} $$

### Deep Dive 2 深度探討二：重抽樣與置換的邏輯

自助法的核心洞見是把經驗分布當作母體的替身：從原始樣本有放回地重抽同樣大小的樣本、重算統計量，重複數千次後，統計量的重抽樣分布近似其抽樣分布。這個想法看似簡單，卻把「推導標準誤」轉化為「模擬標準誤」，使中位數、相關係數、迴歸係數的複雜函數等都能得到區間。關鍵在於重抽樣單位必須對應獨立單位：群集資料要重抽群集、時間序列要用區塊自助法保留相依結構，否則區間會系統性過窄。Efron 與 Tibshirani (1993) 詳細討論了百分位、BCa 等區間修正，提醒使用者自助法不是免假設魔法。

The core insight of the bootstrap is treating the empirical distribution as a stand-in for the population: resample with replacement at the original sample size, recompute the statistic, repeat thousands of times, and the resampling distribution approximates the sampling distribution. This seemingly simple idea converts "derive a standard error" into "simulate a standard error," giving intervals for medians, correlations, and complex functions of regression coefficients alike. The key is that the resampling unit must match the independent unit: clustered data require resampling clusters, and time series require block bootstrap to preserve dependence, otherwise intervals are systematically too narrow. Efron and Tibshirani (1993) discuss percentile and BCa interval corrections in detail, reminding users that the bootstrap is not assumption-free magic.

置換檢定則利用可交換性：在虛無假設下標籤可任意交換，於是把處理標籤隨機重排、重算檢定統計量，就得到精確的虛無分布，不需要常態假設。它特別適合小樣本與非常態資料，也是理解 p 值定義的最佳教學工具——p 值就是在虛無世界中，看到至少同樣極端結果的比例。兩種重抽樣回答不同問題：自助法估計抽樣變異與區間，置換法檢定虛無假設；混用兩者或用自助分布直接算 p 值時，必須清楚說明構造方式。計算便宜之後，紀律來自概念清楚而非公式繁複。

Permutation tests exploit exchangeability: under the null hypothesis labels can be shuffled freely, so randomly reassigning treatment labels and recomputing the test statistic yields an exact null distribution with no normality assumption. They suit small samples and non-normal data especially well and are the best teaching device for the definition of a p-value: the proportion of the null world at least as extreme as what was observed. The two resampling schemes answer different questions: the bootstrap estimates sampling variability and intervals, while permutation tests a null hypothesis; when mixing them or computing p-values from bootstrap distributions, the construction must be stated clearly. Once computation is cheap, discipline comes from conceptual clarity rather than formula complexity.

```mermaid
stateDiagram-v2
    [*] --> OriginalSample: 原始樣本
    OriginalSample --> Resample: 有放回重抽
    Resample --> Statistic: 計算統計量
    Statistic --> Resample: 重複 B 次
    Statistic --> Distribution: 匯集分布
    Distribution --> Interval: 百分位區間
    Interval --> [*]
```

### Deep Dive 3 深度探討三：階層模型與部分匯聚

階層模型處理「多個相關群體」的結構，例如多座橋梁的劣化率、多個城市的事故率、多個站點的降雨參數。完全匯聚假設所有群體相同，忽略真實差異；完全不匯聚則各自估計，小群體估計噪音極大。部分匯聚在兩者之間取得平衡：群體參數被視為來自共同分布，資料多的群體主要由自身資料決定，資料少的群體被溫和地拉向整體平均，拉力大小由群體間變異與群體內變異的相對大小自動決定。這種收縮在均方誤差意義下通常優於兩種極端，是 James-Stein 現象的實務化身。

Hierarchical models handle structures of many related groups, such as deterioration rates of many bridges, accident rates of many cities, or rainfall parameters of many stations. Complete pooling assumes all groups are identical and ignores real differences; no pooling estimates each group separately, leaving small groups with extremely noisy estimates. Partial pooling balances the two: group parameters are treated as drawn from a common distribution, data-rich groups are governed mainly by their own data, and data-poor groups are gently pulled toward the overall mean, with the pull determined automatically by between-group versus within-group variance. This shrinkage usually beats both extremes in mean-squared error and is the practical embodiment of the James-Stein phenomenon.

階層模型也改變了多重比較的面貌：同時估計許多群體效果時，部分匯聚自動對極端值收縮，緩解了「贏家詛咒」與多重檢定的假陽性問題，但不完全取代錯誤發現率等校正。實作上，階層後驗通常需要 MCMC，參數化方式（如非中心化）會大幅影響抽樣效率，這是計算與建模不可分割的例子。檢查群體層級殘差、比較匯聚程度的敏感度、以及報告未收縮與收縮後估計的對照，都是負責任的報告習慣。Gelman 與 Hill (2007) 的迴歸與多層次模型教材把這些思想落實為可操作的分析流程。

Hierarchical models also change the face of multiple comparisons: when many group effects are estimated together, partial pooling automatically shrinks extremes, easing the winner's curse and multiple-testing false positives, though it does not fully replace corrections such as false discovery rate control. In implementation, hierarchical posteriors usually need MCMC, and parameterization choices such as non-centering strongly affect sampling efficiency, an example of computation and modeling being inseparable. Checking group-level residuals, sensitivity to pooling strength, and reporting unshrunk alongside shrunk estimates are responsible reporting habits. The regression and multilevel modeling text by Gelman and Hill (2007) turns these ideas into an operational analysis workflow.

$$ y_{ij}\sim \mathcal{N}(\theta_j,\sigma^2), \qquad \theta_j\sim \mathcal{N}(\mu,\tau^2), \qquad \hat{\theta}_j^{\text{shrink}}=w_j\bar{y}_j+(1-w_j)\mu $$

### Deep Dive 4 深度探討四：因果識別與觀測資料

觀測資料的因果分析始於把問題寫成潛在結果：每個單位有接受處理的結果 $Y(1)$ 與未接受的結果 $Y(0)$，但只能觀察到其中一個，缺失的反事實正是因果推論的根本困難。平均處理效果 $\mathbb{E}[Y(1)-Y(0)]$ 的識別需要假設，例如給定共變量後處理分配如同隨機（可忽略性）。Rosenbaum 與 Rubin (1983) 證明傾向分數 $e(x)=P(T=1\mid X=x)$ 是平衡分數：給定傾向分數，處理與共變量獨立，於是高維共變量調整被壓縮成一維問題。這個結果優雅，但它平衡的只是已量測共變量，未量測混雜仍然致命。

Causal analysis of observational data begins by writing the problem in potential outcomes: each unit has an outcome under treatment $Y(1)$ and without $Y(0)$, but only one is observed, and the missing counterfactual is the fundamental difficulty of causal inference. Identifying the average treatment effect $\mathbb{E}[Y(1)-Y(0)]$ requires assumptions, such as treatment assignment being as-if random given covariates (ignorability). Rosenbaum and Rubin (1983) proved that the propensity score $e(x)=P(T=1\mid X=x)$ is a balancing score: given the propensity score, treatment is independent of covariates, compressing high-dimensional adjustment into one dimension. The result is elegant, but it balances only measured covariates; unmeasured confounding remains fatal.

實務流程因此強調設計與診斷先於估計：先畫因果圖決定調整集，檢查傾向分數重疊（正值性）、匹配或加權後的共變量平衡，再用雙重穩健方法結合結果模型與傾向模型，最後做未量測混雜的敏感度分析。負向對照結果、安慰劑檢定與不同識別策略的三角驗證，能提高結論可信度。對土木政策而言，評估某種安全改善措施時，若實施地點本來就是事故熱點，簡單的前後比較會把均值回歸誤認為措施效果；專家會用對照組與事前趨勢來拆解這種假象。

Practical workflow therefore puts design and diagnostics before estimation: draw a causal graph to choose the adjustment set, check propensity overlap (positivity) and covariate balance after matching or weighting, combine outcome and propensity models with doubly robust methods, and finish with sensitivity analysis for unmeasured confounding. Negative-control outcomes, placebo tests, and triangulation across identification strategies raise credibility. For civil policy, when a safety improvement is installed at locations that were already accident hot spots, a simple before-after comparison mistakes regression to the mean for program effect; experts use comparison groups and pre-trends to dismantle that illusion.

```mermaid
graph LR
    X[Confounders 混雜因素] --> T[Treatment 處理]
    X --> Y[Outcome 結果]
    T --> Y
    T --> M[Mediator 中介]
    M --> Y
    U[Unmeasured 未量測因素] -.-> T
    U -.-> Y
```

### Deep Dive 5 深度探討五：時間序列、狀態空間與即時估計

時間序列資料的相依性使「獨立同分布」的預設失效：今天的流量與昨天的流量相關，感測器誤差可能自相關，趨勢與季節性會讓迴歸出現虛假顯著。狀態空間模型把系統拆成潛在狀態演化與觀測方程兩部分，$x_t=F x_{t-1}+w_t$ 描述真實狀態如何推進，$y_t=H x_t+v_t$ 描述我們如何帶噪音地看見它。Kalman (1960) 的濾波器在線性高斯條件下遞迴地給出狀態的最小均方誤差估計，每一步都在預測與更新之間平衡模型信任與新資料信任，權重由相對不確定性決定。

Dependence in time-series data invalidates the independent-and-identically-distributed default: today's traffic correlates with yesterday's, sensor errors may be autocorrelated, and trends with seasonality produce spurious regression significance. State-space models split a system into latent state evolution and an observation equation: $x_t=F x_{t-1}+w_t$ describes how the true state advances, and $y_t=H x_t+v_t$ describes how we see it with noise. The filter of Kalman (1960) recursively gives the minimum mean-squared-error state estimate under linear-Gaussian conditions, each step balancing trust in the model against trust in new data, with weights set by relative uncertainty.

狀態空間框架的威力在於統一性：隨機漫步加噪音、局部線性趨勢、季節成分、ARIMA 的許多形式都能寫成狀態空間，缺失觀測與不規則間隔也自然處理。非線性或非高斯情形則用擴展或無跡卡爾曼濾波、粒子濾波近似。對結構健康監測與交通即時估計而言，濾波給出「現在的狀態」，平滑給出「回顧修正後的歷史」，預測給出「未來的分布」，三者不可混淆。模型檢查要看一步預測殘差是否近似白噪音；殘差仍有結構，代表狀態方程漏掉了系統的記憶。

The power of the state-space framework is unification: random walk plus noise, local linear trends, seasonal components, and many ARIMA forms can all be written as state-space models, and missing observations with irregular spacing are handled naturally. Nonlinear or non-Gaussian cases use extended or unscented Kalman filters and particle filters as approximations. For structural health monitoring and real-time traffic estimation, filtering gives the current state, smoothing gives the retrospectively revised history, and forecasting gives the future distribution; the three must not be confused. Model checking examines whether one-step prediction residuals look like white noise; structure left in residuals means the state equation missed part of the system's memory.

$$ \hat{x}_{t\mid t}=\hat{x}_{t\mid t-1}+K_t\bigl(y_t-H\hat{x}_{t\mid t-1}\bigr), \qquad K_t=P_{t\mid t-1}H^\top\bigl(HP_{t\mid t-1}H^\top+R\bigr)^{-1} $$

```mermaid
flowchart LR
    S0[State x0 狀態] --> S1[State x1]
    S1 --> S2[State x2]
    S0 --> O0[Obs y0 觀測]
    S1 --> O1[Obs y1]
    S2 --> O2[Obs y2]
    O0 --> F[Filter 濾波更新]
    O1 --> F
    O2 --> F
    F --> P[Forecast 預測分布]
```


## 十個深度問題 Ten Deep Questions

**深度問題一：** 為什麼單一假設的 p 值不等於「支持對立假設的證據」，它實際上量測的是什麼？
**Deep Question 1:** Why is a p-value for a single hypothesis not "evidence for the alternative," and what does it actually measure?

**深度問題二：** 給定一個小樣本資料集，如何用自助法估計中位數的信賴區間，哪些情況下這個區間會誤導？
**Deep Question 2:** Given a small dataset, how do you bootstrap a confidence interval for the median, and when would that interval mislead?

**深度問題三：** 為什麼 MCMC 對階層貝氏模型幾乎不可或缺，解析或拉普拉斯近似在哪裡失效？
**Deep Question 3:** Why is MCMC nearly indispensable for hierarchical Bayesian models, and where do analytic or Laplace approximations break down?

**深度問題四：** 辛普森悖論如何影響觀測性研究，什麼時候應該分層、什麼時候分層反而製造偏差？
**Deep Question 4:** How does Simpson's paradox affect observational studies, and when should you stratify versus when does stratification create bias?

**深度問題五：** 在 A/B 測試中，樣本量、基線率與最小可偵測效果之間有什麼定量關係？
**Deep Question 5:** In an A/B test, what is the quantitative relationship among sample size, baseline rate, and minimum detectable effect?

**深度問題六：** 為什麼多重檢定校正對基因體學至關重要，Bonferroni 與錯誤發現率控制回答的問題有何不同？
**Deep Question 6:** Why is multiple-testing correction essential in genomics, and how do Bonferroni and false-discovery-rate control answer different questions?

**深度問題七：** 傾向分數匹配在觀測資料的因果推論中扮演什麼角色，它不能解決什麼問題？
**Deep Question 7:** What role does propensity score matching play in causal inference from observational data, and what can it not solve?

**深度問題八：** 如何為一條時間序列設計狀態空間模型並用卡爾曼濾波做狀態估計？
**Deep Question 8:** How do you design a state-space model for a time series and estimate states with the Kalman filter?

**深度問題九：** 為什麼預測區間不等於信賴區間，兩者寬度隨樣本量增加的行為有何不同？
**Deep Question 9:** Why is a prediction interval not a confidence interval, and how do their widths behave differently as sample size grows?

**深度問題十：** 如何設計一個從問題定義到報告的端到端統計分析，涵蓋探索、建模、診斷與溝通？
**Deep Question 10:** How do you design an end-to-end statistical analysis from problem definition to reporting, covering exploration, modeling, diagnostics, and communication?

## 詳解 Detailed Solutions

### 詳解 1 Solution 1：p 值的正確解讀

p 值的定義是：在虛無模型與全部輔助假設成立的前提下，得到至少與觀察值同樣極端之檢定統計量的機率，寫成 $p=P(T\ge t_{\text{obs}}\mid H_0)$。它是一個條件機率，條件在虛無假設上，因此不能反過來讀成「虛無假設為真的機率」，也不能直接量測對立假設的證據強度，因為對立假設的證據需要似然比或貝氏因子來比較兩個模型對資料的預測。一個極小的 p 值可能來自巨大樣本下微不足道的效果，也可能來自模型誤設、資料相依性被忽略或多重檢定未校正，而非真實效果。

The p-value is defined as the probability, assuming the null model and all auxiliary assumptions hold, of obtaining a test statistic at least as extreme as the one observed, written $p=P(T\ge t_{\text{obs}}\mid H_0)$. It is a conditional probability conditioned on the null hypothesis, so it cannot be read backwards as "the probability the null is true," nor does it directly measure evidence for the alternative, because evidence for an alternative requires a likelihood ratio or Bayes factor comparing how well two models predicted the data. A tiny p-value can arise from a trivial effect with a huge sample, or from model misspecification, ignored dependence, or uncorrected multiple testing, rather than from a real effect.

正確的報告方式是把 p 值與效果量、信賴區間、樣本量與設計一起呈現，並說明檢定的假設。舉例來說，某新鋪面材料讓平均車轍深度減少 0.2 毫米、p 值為 0.001、區間為 0.08 至 0.32 毫米：統計上與零不相容，但工程上是否值得更換材料取決於成本與壽命，而非 p 值本身。反過來，不顯著也不等於沒有效果，可能是檢定力不足；區間寬度會告訴你資料與多大的效果仍相容。把 p 值當成相容性量測而非真理裁決，是深度理解與死背的分界。

Correct reporting presents the p-value together with effect size, confidence interval, sample size, and design, and states the test's assumptions. For example, a new pavement material reduces mean rut depth by 0.2 millimeters with p-value 0.001 and interval 0.08 to 0.32 millimeters: statistically incompatible with zero, but whether switching materials is worthwhile depends on cost and service life, not on the p-value itself. Conversely, nonsignificance does not mean no effect; power may be insufficient, and interval width tells you how large an effect remains compatible with the data. Treating the p-value as a compatibility measure rather than a verdict on truth is the boundary between deep understanding and memorization.

### 詳解 2 Solution 2：自助法估計中位數區間

給定小樣本，例如十二座橋梁的檢測評分，先算出樣本中位數作為點估計，再從這十二個觀測有放回地重抽十二個、算出重抽樣中位數，重複至少兩千次，取重抽樣中位數分布的 2.5 與 97.5 百分位數作為百分位區間。實作時要固定隨機種子以便重現，並檢查重抽樣次數增加時區間端點是否穩定，蒙地卡羅誤差本身也要小到不影響結論。BCa 區間進一步修正偏差與偏態，在分布不對稱時通常比基本百分位區間更準確。

Given a small sample, say inspection scores for twelve bridges, first compute the sample median as the point estimate, then resample twelve observations with replacement from those twelve, compute the resample median, repeat at least two thousand times, and take the 2.5th and 97.5th percentiles of the resample-median distribution as the percentile interval. In implementation, fix the random seed for reproducibility and check that interval endpoints stabilize as the number of resamples grows, so Monte Carlo error itself is too small to affect conclusions. The BCa interval further corrects for bias and skewness and is usually more accurate than the basic percentile interval when the distribution is asymmetric.

小樣本中位數自助法有已知陷阱：重抽樣中位數只能取原始觀測值中的少數幾個，分布呈離散跳躍，區間端點粗糙；若樣本本身不代表母體（例如只檢測了容易到達的橋梁），自助法只會精確地重現偏差。相依資料直接重抽個體也會低估變異。替代或互補方法包括符號檢定的精確中位數區間（用二項分布反演）、平滑自助法、或對分位數做貝氏建模。報告時應同時給出樣本量、原始資料的分布圖與區間方法，讓讀者判斷區間的可信程度。

The small-sample median bootstrap has known traps: resample medians can take only a few of the original observed values, so the distribution jumps discretely and interval endpoints are coarse; if the sample itself does not represent the population, for example only easily accessible bridges were inspected, the bootstrap precisely reproduces the bias. Resampling individuals directly from dependent data also underestimates variability. Alternatives or complements include the exact median interval from the sign test inverted through the binomial distribution, the smoothed bootstrap, or Bayesian modeling of quantiles. Reports should give the sample size, a plot of the raw data distribution, and the interval method together, so readers can judge how much to trust the interval.

```python
import numpy as np
rng = np.random.default_rng(20261215)
x = np.array([62, 65, 67, 70, 71, 73, 74, 76, 78, 80, 83, 88], dtype=float)
B = 10000
meds = np.median(rng.choice(x, size=(B, len(x)), replace=True), axis=1)
lo, hi = np.percentile(meds, [2.5, 97.5])
print(np.median(x), lo, hi)
```

### 詳解 3 Solution 3：MCMC 與階層模型

階層模型的後驗分布涉及群體參數、超參數與變異成分的高維積分，除了少數共軛特例，沒有閉合形式；數值積分在維度增加時指數爆炸，拉普拉斯近似又假設後驗近似高斯，對變異成分這類偏態、貼近邊界的參數誤差很大。MCMC 用一條以目標後驗為平穩分布的馬可夫鏈產生相依樣本，把積分問題轉成平均問題：後驗期望用樣本平均近似，區間用樣本分位數近似。現代實作如 Stan 的哈密頓蒙地卡羅利用梯度在高維空間有效移動，遠勝隨機漫步式的 Metropolis 提案。

The posterior of a hierarchical model involves high-dimensional integrals over group parameters, hyperparameters, and variance components; apart from a few conjugate special cases there is no closed form, numerical integration explodes exponentially with dimension, and Laplace approximations assume a near-Gaussian posterior, erring badly for skewed, boundary-hugging parameters such as variance components. MCMC generates dependent samples from a Markov chain whose stationary distribution is the target posterior, converting integration into averaging: posterior expectations become sample means and intervals become sample quantiles. Modern implementations such as Stan's Hamiltonian Monte Carlo use gradients to move efficiently in high dimensions, far outperforming random-walk Metropolis proposals.

使用 MCMC 的責任包括診斷：多條鏈從分散起點出發、檢查 $\hat{R}$ 是否接近一、有效樣本量是否足夠、發散轉移是否出現，以及後驗預測檢查是否能重現資料的關鍵特徵。參數化是成敗關鍵，非中心化參數化常把階層模型的漏斗形後驗變得容易抽樣。也要記得 MCMC 只解決「給定模型與先驗，如何計算後驗」，不保證模型正確；先驗敏感度與模型比較仍是分析者的工作。算得準確的錯誤後驗，依然是錯誤的。

Responsibilities when using MCMC include diagnostics: running multiple chains from dispersed starting points, checking that $\hat{R}$ is near one, that effective sample size is adequate, that no divergent transitions appear, and that posterior predictive checks reproduce key features of the data. Parameterization is decisive, and non-centered parameterization often makes the funnel-shaped posterior of hierarchical models easy to sample. Remember also that MCMC only solves "given the model and prior, how to compute the posterior"; it does not guarantee the model is right, and prior sensitivity with model comparison remain the analyst's job. An accurately computed wrong posterior is still wrong.

### 詳解 4 Solution 4：辛普森悖論與分層決策

辛普森悖論指整體資料中的關聯方向在分層後反轉，經典成因是分層變數同時影響處理分配與結果，也就是混雜。例如整體看某種維修工法後的橋梁評分較差，但分開看輕微損壞與嚴重損壞兩組，該工法在每組都較好，因為它被優先用在嚴重損壞的橋上。此時整體比較把工法效果與初始嚴重度混在一起，分層或迴歸調整才是正確比較。這正是觀測研究不能只看粗關聯的原因：組別組成差異可以完全翻轉結論方向。

Simpson's paradox is the reversal of an association's direction after stratification, classically caused by the stratifying variable affecting both treatment assignment and outcome, that is, confounding. For example, bridges receiving a certain repair method may look worse overall, yet within both mildly damaged and severely damaged groups the method looks better, because it was preferentially applied to severely damaged bridges. The overall comparison then mixes the method's effect with initial severity, and stratification or regression adjustment gives the correct comparison. This is why observational studies cannot rely on crude associations: differences in group composition can completely flip the direction of a conclusion.

但分層不是越多越好。調整中介變數會阻斷處理效果的一部分路徑，低估總效果；調整碰撞變數（處理與結果的共同後果）反而打開虛假路徑，製造原本不存在的關聯；調整處理後變數更會引入選擇偏差。決定調整集的工具是因果圖而非逐步迴歸的顯著性：先畫出假設的因果結構，找出阻斷後門路徑所需的變數，再檢查這些變數是否可量測。悖論教訓的精髓是「比較必須在可比的單位之間進行」，而可比性的定義來自實質知識，不來自軟體預設。

Stratification is not automatically better the more you do, however. Adjusting for a mediator blocks part of the treatment effect's path and underestimates the total effect; adjusting for a collider, a common consequence of treatment and outcome, opens a spurious path and manufactures an association that did not exist; adjusting for post-treatment variables introduces selection bias. The tool for choosing an adjustment set is the causal graph, not stepwise-regression significance: draw the assumed causal structure, find the variables needed to block back-door paths, then check whether they are measurable. The essence of the paradox's lesson is that comparisons must be made among comparable units, and comparability is defined by substantive knowledge, not software defaults.

### 詳解 5 Solution 5：A/B 測試樣本量與可偵測效果

兩比例 A/B 測試的每組樣本量近似為 $n\approx (z_{1-\alpha/2}+z_{1-\beta})^2[p_1(1-p_1)+p_2(1-p_2)]/(p_2-p_1)^2$，其中 $\alpha$ 是第一型錯誤率、$1-\beta$ 是檢定力。公式揭示三個定量事實：可偵測效果減半，樣本量約變四倍；基線率接近 0.5 時變異最大、所需樣本最多；提高檢定力或降低 $\alpha$ 都要付出樣本代價。例如基線轉換率 10%、想偵測提升到 11%（絕對一個百分點），在 $\alpha=0.05$、檢定力 80% 下每組約需一萬五千個樣本量級，精確數字應以公式或軟體計算為準。

The per-group sample size for a two-proportion A/B test is approximately $n\approx (z_{1-\alpha/2}+z_{1-\beta})^2[p_1(1-p_1)+p_2(1-p_2)]/(p_2-p_1)^2$, where $\alpha$ is the Type I error rate and $1-\beta$ is power. The formula reveals three quantitative facts: halving the detectable effect roughly quadruples the sample size; variance is largest when the baseline rate is near 0.5, requiring the most samples; and raising power or lowering $\alpha$ both cost samples. For example, with a baseline conversion rate of 10% and a target improvement to 11%, an absolute one percentage point, at $\alpha=0.05$ and 80% power each group needs on the order of fifteen thousand samples, with exact numbers to be computed from the formula or software.

設計階段還要處理實務問題：隨機化單位是使用者、裝置還是時段，群集隨機化需要以設計效應膨脹樣本量；中途偷看結果並提前停止會膨脹第一型錯誤，需要序貫檢定方法；多個主要指標需要多重性校正。效果的實質意義也要先定義：統計上可偵測的效果若小於實施成本對應的門檻，實驗即使成功也沒有決策價值。把最小實務重要效果寫進設計文件，並預先承諾分析方法，是區分嚴謹實驗與資料挖掘的關鍵習慣。

The design stage must also handle practical issues: whether the randomization unit is the user, device, or time period, with cluster randomization inflating sample size by the design effect; peeking at results and stopping early inflates Type I error and needs sequential testing methods; and multiple primary metrics need multiplicity correction. Practical significance must also be defined first: if the statistically detectable effect is smaller than the threshold implied by implementation cost, even a successful experiment has no decision value. Writing the minimum practically important effect into the design document and pre-committing to the analysis method are key habits separating rigorous experiments from data mining.

$$ n \approx \frac{(1.96+0.84)^2\,[0.10(0.90)+0.11(0.89)]}{(0.01)^2} \approx 14{,}700 \text{ per group} $$


### 詳解 6 Solution 6：多重檢定、Bonferroni 與 FDR

當同時檢定兩萬個基因與疾病的關聯，即使所有虛無假設都成立，用 $\alpha=0.05$ 也預期出現約一千個假陽性，遠多於真訊號；不校正的「發現」清單大部分是噪音。Bonferroni 校正把每個檢定的門檻降為 $\alpha/m$，控制族系錯誤率（至少一個假陽性的機率），保證強但在檢定相關或訊號眾多時過於保守，檢定力損失嚴重。它回答的問題是「我能否保證整份清單幾乎沒有假陽性」，適合後續驗證昂貴、假陽性代價高的場景。

When testing twenty thousand genes for association with a disease simultaneously, even if every null hypothesis is true, using $\alpha=0.05$ expects about one thousand false positives, far more than true signals; an uncorrected list of "discoveries" is mostly noise. The Bonferroni correction lowers each test's threshold to $\alpha/m$, controlling the family-wise error rate, the probability of at least one false positive; the guarantee is strong but overly conservative when tests are correlated or signals are many, with severe power loss. It answers the question "can I guarantee the whole list has almost no false positives," suiting settings where follow-up validation is expensive and false positives are costly.

Benjamini 與 Hochberg (1995) 提出的錯誤發現率（FDR）控制改問「被宣告為發現的項目中，假陽性的期望比例是多少」，允許清單中有一小部分錯誤，換取大幅檢定力提升，特別適合基因體學這類篩選階段、後續還有驗證的場景。選擇哪種校正取決於決策結構而非習慣：篩選用 FDR、確認性宣稱用族系錯誤率控制，並報告 q 值與效應量讓讀者自行判斷。還要注意校正只能處理已申報的檢定集合，事後挑選子集報告會使任何校正失效，透明記錄全部檢定是前提。

The false discovery rate (FDR) control proposed by Benjamini and Hochberg (1995) instead asks "among items declared discoveries, what is the expected proportion of false positives," allowing a small fraction of errors in the list in exchange for large power gains, suiting screening stages such as genomics where validation follows. Which correction to choose depends on decision structure, not habit: FDR for screening, family-wise error control for confirmatory claims, with q-values and effect sizes reported so readers can judge. Note that correction only handles the declared set of tests; reporting a cherry-picked subset afterwards invalidates any correction, so transparently recording all tests is a prerequisite.

```mermaid
flowchart TD
    A[m tests m 個檢定] --> B{Goal 目標}
    B -->|No false positives 幾乎零假陽性| C[Bonferroni alpha over m]
    B -->|Screening list 篩選清單| D[FDR control 錯誤發現率]
    C --> E[High confidence, low power 高信心低檢定力]
    D --> F[More discoveries, some false 較多發現含部分錯誤]
    E --> G[Confirmatory claim 確認性宣稱]
    F --> H[Follow-up validation 後續驗證]
```

### 詳解 7 Solution 7：傾向分數匹配的角色與極限

傾向分數匹配的想法是模仿隨機實驗的設計階段：在不看結果變數的情況下，用共變量估計每個單位接受處理的機率，再把處理組與對照組中傾向分數相近的單位配對，使兩組在已量測共變量上近似平衡，之後的結果比較才有因果解釋的資格。它的優點是把高維調整壓縮成一維、平衡診斷直觀、且設計與分析分離避免了依結果挑模型的誘惑。Rosenbaum 與 Rubin (1983) 的平衡性質是其理論根基，現代實務也常用逆機率加權與雙重穩健估計作為替代或互補。

The idea of propensity score matching is to imitate the design stage of a randomized experiment: without looking at the outcome, estimate each unit's probability of treatment from covariates, then pair treated and control units with similar propensity scores so the two groups are approximately balanced on measured covariates, after which outcome comparisons qualify for causal interpretation. Its strengths are compressing high-dimensional adjustment into one dimension, intuitive balance diagnostics, and separating design from analysis to avoid choosing models based on results. The balancing property of Rosenbaum and Rubin (1983) is its theoretical foundation, and modern practice also uses inverse probability weighting and doubly robust estimation as alternatives or complements.

它的極限同樣清楚：只能平衡已量測且正確建模的共變量，未量測混雜完全不受影響；重疊不足時（某些單位幾乎必然接受或不接受處理）匹配會丟棄大量樣本，估計目標也隨之改變，必須重新申報在估計誰的效果；傾向模型誤設會讓平衡只是表面。負責任的流程包括報告匹配前後平衡表、重疊圖、被丟棄樣本的特徵，以及對未量測混雜的敏感度分析（例如 Rosenbaum 界限）。匹配是設計工具，不是因果保證書。

Its limits are equally clear: it balances only measured and correctly modeled covariates, leaving unmeasured confounding untouched; with poor overlap, where some units almost surely do or do not receive treatment, matching discards many samples and the estimand changes with it, so whose effect is being estimated must be re-declared; and a misspecified propensity model makes balance superficial. A responsible workflow reports balance tables before and after matching, overlap plots, characteristics of discarded samples, and sensitivity analysis for unmeasured confounding such as Rosenbaum bounds. Matching is a design tool, not a causal guarantee.

### 詳解 8 Solution 8：狀態空間模型與卡爾曼濾波設計

設計狀態空間模型先定義潛在狀態的含義，例如路段的真實平均速度、橋梁的真實應變水平或水庫的真實蓄水量，再寫狀態方程描述它如何隨時間演化（隨機漫步、含趨勢、含季節成分），最後寫觀測方程連結狀態與帶噪音的量測。參數如過程噪音變異與觀測噪音變異通常用最大似然透過卡爾曼濾波的預測誤差分解估計。卡爾曼增益自動權衡模型預測與新觀測：觀測噪音大時更相信模型，過程噪音大時更相信新資料，這正是 Kalman (1960) 遞迴的核心直覺。

Designing a state-space model starts by defining the latent state's meaning, such as a road segment's true mean speed, a bridge's true strain level, or a reservoir's true storage, then writes a state equation for how it evolves over time (random walk, with trend, with seasonal components), and finally an observation equation linking the state to noisy measurements. Parameters such as process-noise and observation-noise variances are usually estimated by maximum likelihood through the Kalman filter's prediction-error decomposition. The Kalman gain automatically balances model prediction against new observations: when observation noise is large it trusts the model more, and when process noise is large it trusts new data more, which is the core intuition of the recursion of Kalman (1960).

驗證步驟包括檢查標準化一步預測殘差是否近似獨立常態、比較不同狀態規格的資訊準則、用保留的未來資料評估預測區間覆蓋率。常見錯誤是把濾波估計（只用過去與現在）與平滑估計（用全部資料）混為一談，前者適合即時警報，後者適合事後重建；用平滑結果評估即時系統效能會高估表現。非線性動態或非高斯噪音時改用擴展、無跡或粒子濾波，並以模擬驗證近似品質。模型的可識別性也要檢查：過程噪音與觀測噪音在某些規格下難以區分，估計會貼在邊界上，此時應簡化狀態結構而非硬撐複雜模型。

Validation steps include checking whether standardized one-step prediction residuals are approximately independent and normal, comparing information criteria across state specifications, and evaluating forecast interval coverage on held-out future data. A common error is confusing filtered estimates, using only past and present, with smoothed estimates using all data; the former suit real-time alarms and the latter retrospective reconstruction, and evaluating a real-time system with smoothed results overstates performance. Nonlinear dynamics or non-Gaussian noise call for extended, unscented, or particle filters, with approximation quality verified by simulation. Identifiability also needs checking: process and observation noise are hard to distinguish in some specifications and estimates pile up on boundaries, in which case the state structure should be simplified rather than forcing a complex model.

### 詳解 9 Solution 9：預測區間與信賴區間

信賴區間估計的是固定但未知的參數，例如某路段的長期平均延誤；其寬度隨樣本量增加以 $1/\sqrt{n}$ 縮小，樣本無限大時寬度趨近零，因為參數被完全學會。預測區間估計的是未來的一次觀測，例如明天同一時段的實際延誤；即使參數完全已知，明天的隨機波動仍然存在，所以預測區間寬度有不可消除的下限，約為 $\pm1.96\sigma$。迴歸中預測區間公式多出的「1」正是這個不可約噪音：$\hat{y}\pm t\, s\sqrt{1+x_0^\top(X^\top X)^{-1}x_0}$。

A confidence interval estimates a fixed but unknown parameter, such as a road segment's long-run mean delay; its width shrinks like $1/\sqrt{n}$ as sample size grows and tends to zero with infinite data, because the parameter becomes fully learned. A prediction interval estimates one future observation, such as tomorrow's actual delay in the same period; even with parameters known exactly, tomorrow's random fluctuation remains, so prediction interval width has an irreducible floor of about $\pm1.96\sigma$. The extra "1" in the regression prediction interval formula is exactly this irreducible noise: $\hat{y}\pm t\, s\sqrt{1+x_0^\top(X^\top X)^{-1}x_0}$.

混淆兩者的工程後果很實際：用平均洪峰的信賴區間設計防洪標準，會嚴重低估單一洪水事件可能達到的高度；用預測區間報告平均效果，又會讓方案比較顯得毫無分辨力。正確選擇取決於決策對象是長期平均還是下一次實現。還要注意預測區間對分布假設更敏感，因為它依賴誤差分布的尾部形狀，而信賴區間靠中央極限定理較為穩健；分位數迴歸與共形預測是近年在弱假設下構造預測區間的熱門工具。報告時明寫區間類型，是統計溝通的基本紀律。

Confusing the two has practical engineering consequences: designing flood defenses from a confidence interval for mean peak flow severely underestimates how high a single flood event can reach, while reporting average effects with prediction intervals makes options look indistinguishable. The right choice depends on whether the decision concerns a long-run average or the next realization. Prediction intervals are also more sensitive to distributional assumptions because they depend on the tail shape of the error distribution, whereas confidence intervals are more robust thanks to the central limit theorem; quantile regression and conformal prediction are popular recent tools for prediction intervals under weak assumptions. Explicitly labeling the interval type in reports is basic discipline in statistical communication.

### 詳解 10 Solution 10：端到端統計分析設計

端到端分析始於把決策問題翻譯成估計目標量：要估計什麼母體、什麼對比、什麼時間範圍，成功標準是什麼；這一步寫不清楚，後面所有技術都會漂移。接著是資料稽核與探索：來源、量測方式、缺失模式、異常值與分布形狀用圖形呈現，並記錄所有清理決策。建模階段依問題性質選擇推論或預測框架，預先申報主要模型與敏感度分析，再用診斷（殘差、後驗預測檢查、交叉驗證）批判模型，必要時迭代修訂，但把探索性修訂與確認性結論分開標示。

End-to-end analysis begins by translating the decision problem into an estimand: what population, what contrast, what time frame, and what success criterion; if this step is unclear, all later technique drifts. Next comes data auditing and exploration: provenance, measurement methods, missingness patterns, outliers, and distributional shapes presented graphically, with all cleaning decisions recorded. In the modeling stage, choose an inference or prediction framework according to the question, pre-declare the primary model and sensitivity analyses, then criticize the model with diagnostics (residuals, posterior predictive checks, cross-validation), iterating when necessary while labeling exploratory revisions separately from confirmatory conclusions.

最後是溝通與可重現性：報告同時給出效果量、不確定性、假設、限制與資料來源，圖表讓非專家能正確讀出結論，程式碼與隨機種子完整保存使他人能重跑。以臨床試驗或 A/B 測試為例，流程還包括預註冊、隨機化完整性檢查、意向治療分析與多重性控制；以橋梁監測為例，則包括感測器校準紀錄、狀態空間模型的即時與回顧估計區分、以及警報門檻的誤報率評估。完整分析的產出不是一個 p 值，而是一條從問題到決策、每一步都可審計的證據鏈。原課程建議以一個真實資料集完成完整分析、視覺化與報告，正是把這條鏈親手走完的訓練。

Finally come communication and reproducibility: the report gives effect sizes, uncertainty, assumptions, limitations, and data provenance together, graphics let non-experts read conclusions correctly, and code with random seeds is preserved so others can rerun everything. For a clinical trial or A/B test, the workflow also includes pre-registration, randomization integrity checks, intention-to-treat analysis, and multiplicity control; for bridge monitoring, it includes sensor calibration records, distinguishing real-time from retrospective state-space estimates, and evaluating alarm thresholds' false-alarm rates. The output of a complete analysis is not a p-value but an auditable evidence chain from question to decision. The original course advice to complete a full analysis, visualization, and report on a real dataset is exactly training in walking that chain yourself.

```mermaid
graph TD
    Q[Decision question 決策問題] --> E[Estimand 目標量]
    E --> A[Audit and explore 稽核與探索]
    A --> M[Model 建模]
    M --> D[Diagnose 診斷]
    D -->|Revise 修訂| M
    D -->|Pass 通過| R[Report with uncertainty 報告與不確定性]
    R --> C[Reproducible code 可重現程式]
    C --> Q
```

## 總結與自學建議 Summary and Study Advice

這門課的五個心智模型——量化不確定性、先探索後確認、計算即方法、預測不等於因果、溝通是統計的一部分——構成一套可遷移的思考作業系統，適用於從橋梁監測到產品實驗的任何資料問題。三個根本分歧提醒學習者：頻率與貝氏、解析與計算、推論與預測之間沒有永恆贏家，只有與問題定義相符的選擇。自學時建議以 Gelman 與 Hill (2007) 的多層次模型為主線，配合 Efron 與 Tibshirani (1993) 的重抽樣、Tukey (1977) 的探索精神，並用 R 或 Python 對真實資料集完成至少一個端到端專案。

The course's five mental models — quantify uncertainty, explore then confirm, computation as method, prediction is not causation, and communication as part of statistics — form a transferable operating system for thinking, applicable to any data problem from bridge monitoring to product experiments. The three fundamental disagreements remind learners that between frequentist and Bayesian, analytic and computational, inference and prediction, there is no eternal winner, only choices matching the problem definition. For self-study, use the multilevel modeling of Gelman and Hill (2007) as the main thread, together with the resampling of Efron and Tibshirani (1993) and the exploratory spirit of Tukey (1977), and complete at least one end-to-end project on a real dataset in R or Python.

工具方面，R 的 tidyverse 與 brms、Python 的 statsmodels、PyMC 與 scikit-learn、以及 Stan 構成互補的工具箱，選擇標準是模型表達力、診斷支援與團隊熟悉度，而非流行程度。每次分析都應留下可重現的程式、隨機種子與決策紀錄，並用模擬驗證自己的程序。長期而言，統計素養的複利來自反覆把真實問題翻譯成估計目標量、誠實量化不確定性、並把結論寫到決策者能行動的程度；這正是 IDS.012 對土木與系統工程學生的核心價值。

For tools, R with tidyverse and brms, Python with statsmodels, PyMC, and scikit-learn, and Stan form a complementary toolbox, chosen by model expressiveness, diagnostic support, and team familiarity rather than fashion. Every analysis should leave reproducible code, random seeds, and a decision log, with procedures validated by simulation. In the long run, statistical literacy compounds from repeatedly translating real problems into estimands, honestly quantifying uncertainty, and writing conclusions to the point where decision-makers can act; that is the core value of IDS.012 for civil and systems engineering students.

## 參考文獻 References

- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society: Series B*, 57(1), 289–300.
- Casella, G., & Berger, R. L. (2002). *Statistical Inference* (2nd ed.). Duxbury.
- Efron, B., & Tibshirani, R. J. (1993). *An Introduction to the Bootstrap*. Chapman & Hall.
- Gelman, A., & Hill, J. (2007). *Data Analysis Using Regression and Multilevel/Hierarchical Models*. Cambridge University Press.
- Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian Data Analysis* (3rd ed.). CRC Press.
- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning* (2nd ed.). Springer.
- Kalman, R. E. (1960). A new approach to linear filtering and prediction problems. *Journal of Basic Engineering*, 82(1), 35–45.
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.
- Rosenbaum, P. R., & Rubin, D. B. (1983). The central role of the propensity score in observational studies for causal effects. *Biometrika*, 70(1), 41–55.
- Tukey, J. W. (1977). *Exploratory Data Analysis*. Addison-Wesley.
- Wasserman, L. (2004). *All of Statistics: A Concise Course in Statistical Inference*. Springer.
