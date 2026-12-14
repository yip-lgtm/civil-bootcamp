# Track 2 — 力學與材料 Mechanics & Materials

**MIT CEE Core | 54–66 Units (CORE) + 48–60 Units (REs)**

## 導論 Introduction

力學與材料軌道研究固體、結構與材料在荷載下的行為，它回答土木與環境工程中最根本的一組問題：一個物體受力後會如何變形，何時屈服、開裂、屈曲或倒塌，以及工程師如何以可量測、可計算、可驗證的方式保證安全與耐久。這個軌道並非把若干課程並列在一起，而是形成一條由微觀材料機制通往宏觀結構設計的推理鏈：原子與微結構決定本構關係，本構關係進入平衡與相容方程，方程的解給出應力與位移場，設計規範再把不確定性、施工誤差與後果嚴重性轉化為可執行的安全裕度。理解這條鏈，學生才能分辨一個計算結果究竟是物理預測、數值近似，還是規範意義上的設計值。

The Mechanics & Materials Track studies the behaviour of solids, structures, and materials under load, and it answers a foundational set of questions in civil and environmental engineering: how a body deforms when loaded, when it yields, cracks, buckles, or collapses, and how engineers can assure safety and durability in ways that are measurable, computable, and verifiable. The track is not a mere juxtaposition of courses; it forms a chain of reasoning from microscopic material mechanisms to macroscopic structural design. Atomic structure and microstructure determine constitutive relations, constitutive relations enter equilibrium and compatibility equations, solutions of those equations give stress and displacement fields, and design codes then convert uncertainty, construction imperfection, and consequence severity into executable safety margins. Understanding this chain lets a student distinguish whether a computed result is a physical prediction, a numerical approximation, or a code-defined design value.

本索引保留原始課程清單的事實，並把它擴展為一章完整的課程地圖。軌道分為兩個子領域：結構設計聚焦固體力學、結構設計與動力學，共五門課；材料聚焦多尺度表徵、土壤與遺產科學，共三門課。這種劃分表面上是行政分類，實質上反映兩種互補的觀看方式：結構設計由外而內，先問整體結構如何傳力、如何失效；材料科學由內而外，先問物質本身的組成與缺陷如何限制或賦予性能。兩者在土壤、混凝土、鋼材與歷史砌體等真實材料上相遇，因為這些材料既是承載構件的一部分，又有複雜的微觀結構與時間依賴行為。

This index preserves the facts of the original course list and expands it into a full chapter that maps the curriculum. The track has two sub-areas: Structural Design, focusing on solid mechanics, structural design, and dynamics, with five courses; and Materials, focusing on multiscale characterization, soil, and heritage, with three courses. Superficially this is an administrative division, but substantively it reflects two complementary ways of seeing. Structural design works from the outside in, asking first how a whole structure transmits force and how it fails; materials science works from the inside out, asking first how composition and defects limit or confer performance. The two meet in real materials such as soil, concrete, steel, and historic masonry, because those materials are simultaneously parts of load-bearing members and substances with complex microstructure and time-dependent behaviour.

需要先澄清通用學位要求與軌道專屬課程的邊界。1.101 CEE Design I、1.013 Senior Capstone、1.010A Probability、1.074 Data Analysis、18.03 Differential Equations 與 1.000 Numerical Methods 是所有 CEE 學生都要修的 GDRs，現置於 `MIT_CEE_GDRs/`，不在本軌道資料夾內。1.060 Fluid Mechanics 與 Track 1 共享，但保留在此，因為力學與材料版本被視為其正典歸屬。這個安排提醒讀者：流體力學不是結構力學的附屬品，它同樣建立在守恆律、本構模型與邊界條件之上，只是應力由壓力與黏性剪切主導，變形則以流動而非彈性恢復為核心。

The boundary between general degree requirements and track-specific courses must be clarified first. 1.101 CEE Design I, 1.013 Senior Capstone, 1.010A Probability, 1.074 Data Analysis, 18.03 Differential Equations, and 1.000 Numerical Methods are GDRs taken by every CEE student and now live in `MIT_CEE_GDRs/`, not in this track folder. 1.060 Fluid Mechanics is shared with Track 1 and is kept here because the Mechanics & Materials version is its canonical home. This arrangement reminds the reader that fluid mechanics is not an appendage of structural mechanics: it likewise rests on conservation laws, constitutive models, and boundary conditions, except that stress is dominated by pressure and viscous shear and deformation takes the form of flow rather than elastic recovery.

## 課程事實 Course Facts

### 子領域 Sub-areas

| Sub-area 子領域 | Focus 焦點 | Courses 課程數 |
|---|---|---|
| Structural Design 結構設計 | Solid mechanics, structural design, dynamics 固體力學、結構設計、動力學 | 5 courses 五門課 |
| Materials 材料 | Multiscale characterization, soil, heritage 多尺度表徵、土壤、遺產 | 3 courses 三門課 |

### 必修核心 Required CORE (per MIT CEE Catalog 2025-26)

| Course 課程 | Title 標題 | Units 學分 | File 檔案 |
|---|---|---|---|
| 1.050 | Solid Mechanics 固體力學 | 12 | Structural_Design/01_1.050_Solid_Mechanics.md |
| 1.035 | Mechanics of Materials 材料力學 | 12 | Structural_Design/02_1.035_Mechanics_of_Materials.md |
| 1.036 | Structural Mechanics and Design 結構力學與設計 | 12 | Structural_Design/03_1.036_Structural_Mechanics_and_Design.md |
| 1.056[J] | Introduction to Structural Design 結構設計導論 | 12 | Structural_Design/08_1.056_Introduction_to_Structural_Design.md |
| 1.060 | Fluid Mechanics 流體力學 | 12 | Structural_Design/04_1.060_Fluid_Mechanics.md |

五門必修核心各十二學分，合計六十學分，落在軌道標示的五十四至六十六學分核心範圍之內；另有四十八至六十學分的 REs。學分數字看似行政細節，卻透露課程設計的重量分配：每一門核心課都被期待同時承擔概念、數學、實驗或設計實踐，而非只傳授公式。固體力學建立三維應力與應變的語言，材料力學把語言落實到梁、柱、軸與壓力容器等構件，結構力學與設計再把構件組裝成體系並引入規範，結構設計導論強調形式、傳力路徑與建築語境，流體力學則把連續介質思維延伸到可流動的物質。

The five required core courses carry twelve units each, sixty units in total, within the track's stated range of fifty-four to sixty-six core units, with a further forty-eight to sixty units of REs. Unit counts look like administrative detail, yet they reveal the intended weight of each course: every core course is expected to carry concepts, mathematics, and experimental or design practice together, not merely to transmit formulae. Solid mechanics establishes the language of three-dimensional stress and strain, mechanics of materials applies that language to members such as beams, columns, shafts, and pressure vessels, structural mechanics and design assembles members into systems and introduces codes, introduction to structural design emphasises form, load paths, and architectural context, and fluid mechanics extends continuum thinking to substances that flow.

### 倉庫現況 Course List (Current Repo Status)

| Area 領域 | File 檔案 | Status 狀態 |
|---|---|---|
| Structural Design | 01_1.050_Solid_Mechanics.md | stub |
| Structural Design | 02_1.035_Mechanics_of_Materials.md | stub |
| Structural Design | 03_1.036_Structural_Mechanics_and_Design.md | expanded (492 lines; AISC/ACI design; plastic analysis; LRFD) |
| Structural Design | 04_1.060_Fluid_Mechanics.md | stub |
| Structural Design | 08_1.056_Introduction_to_Structural_Design.md | stub |
| Structural Design | 09_1.004_Startup_Sustainable_Tech.md | expanded |
| Structural Design | 10_1.021_Introduction_to_Modeling_and_Simulation.md | expanded |
| Structural Design | 11_1.104_Sensing_and_Intelligent_Systems.md | expanded |
| Structural Design | 12_1.058_Structural_Dynamics_Undergraduate.md | expanded |
| Materials | 01_1.035_Multiscale_Characterization.md | stub |
| Materials | 02_1.037_Soil_Mechanics_and_Geotechnical_Design.md | stub (renamed) |
| Materials | 03_1.057_Heritage_Science.md | expanded (31832 bytes; Admir Masic; Roman concrete; NDT; lime clasts) |
| Materials | 04_1.579_Materials_in_Agriculture.md | expanded |

上表如實保留倉庫狀態標籤，包括 stub 與 expanded 的區別，因為索引的功能之一是讓讀者知道哪些筆記已經展開、哪些仍是骨架。值得注意的是，1.035 這個編號同時出現在材料力學與多尺度表徵兩個檔案名中，讀者應以完整路徑而非單一編號辨識檔案。已展開的 1.036 涵蓋 AISC 與 ACI 設計、塑性分析與 LRFD，顯示軌道後段如何從彈性分析走向規範化設計；已展開的 1.057 則以 Admir Masic 的遺產科學、羅馬混凝土、非破壞檢測與石灰團塊為主軸，顯示材料史如何成為現代耐久設計的證據來源。

The table above faithfully preserves the repository status labels, including the distinction between stub and expanded, because one function of an index is to tell readers which notes are developed and which remain skeletons. Note that the number 1.035 appears in both the mechanics of materials filename and the multiscale characterization filename, so files should be identified by full path rather than by number alone. The expanded 1.036 covers AISC and ACI design, plastic analysis, and LRFD, showing how the later part of the track moves from elastic analysis toward codified design; the expanded 1.057 centres on Admir Masic's heritage science, Roman concrete, non-destructive testing, and lime clasts, showing how materials history becomes a source of evidence for modern durability design.

### 依賴的 GDRs GDRs This Track Depends On

| GDR | File 檔案 |
|---|---|
| 18.03 Differential Equations | MIT_CEE_GDRs/18.03_Differential_Equations.md |
| 1.000 Numerical Methods | MIT_CEE_GDRs/1.000_Introduction_to_Computer_Programming_and_Numerical_Methods.md |
| 1.010A Probability | MIT_CEE_GDRs/1.010A_Probability_Concepts_and_Applications.md |
| 1.074 Multivariate Data Analysis | MIT_CEE_GDRs/1.074_Multivariate_Data_Analysis.md |
| 1.101 Introduction to CEE Design | MIT_CEE_GDRs/1.101_Introduction_to_CEE_Design.md |
| 1.013 Senior CEE Design Capstone | MIT_CEE_GDRs/1.013_Senior_CEE_Design_Capstone.md |

六門 GDRs 不是背景知識的裝飾，而是軌道運作的基礎設施。微分方程提供動力學與變形問題的求解語言，數值方法讓有限元素與有限差分成為可能，機率與多變量數據分析支撐可靠度、荷載統計與感測數據判讀，設計課與畢業專題則迫使學生把分析放回真實約束之中：預算、場地、施工、法規與使用者需求。缺少任何一環，力學就會退化為孤立的習題技巧；齊備這些環節，力學才成為工程判斷的一部分。

The six GDRs are not decorative background but the infrastructure on which the track runs. Differential equations supply the solution language for dynamics and deformation problems, numerical methods make finite elements and finite differences possible, probability and multivariate data analysis support reliability, load statistics, and interpretation of sensing data, and the design course and capstone force students to place analysis back inside real constraints: budget, site, construction, regulation, and user needs. Without any one link, mechanics degenerates into isolated exercise technique; with all links present, mechanics becomes part of engineering judgement.

### 自學路徑 Self-Study Path

| Stage 階段 | Courses 課程 | Rationale 理由 |
|---|---|---|
| Year 2 | 1.050 + 1.035 | foundational core 基礎核心 |
| Year 3 | 1.036 + 1.060 | build on Year 2 承接第二年 |
| Year 3 | 1.056[J] | applied design perspective 應用設計視角 |
| Year 4 | 1.013 + 1.101 + 1.102 (Track 3) | capstone 畢業專題 |
| Year 4 | 1.035 Multiscale or 1.037 Soil | materials depth 材料深度 |
| Post-grad | MEng SMD | natural continuation 自然延續 |

自學路徑的順序蘊含一個教學主張：先建立連續介質與構件層次的直覺，再進入體系設計與流體，最後才在專題中整合。這個順序並非唯一可能，卻有其認知理由。學生若未先理解應力是單位面積上的內力、應變是位移梯度的對稱部分，就很容易把有限元素軟體的彩色雲圖誤認為真理本身；反之，先經歷手算梁的彎曲、柱的屈曲與軸的扭轉，再使用軟體，學生便能以數量級與傳力路徑檢查數值結果。畢業後通往 MEng SMD（Structural Mechanics and Design）則是這條路徑的自然延續。

The ordering of the self-study path embodies a pedagogical claim: build continuum and member-level intuition first, then enter system design and fluids, and only finally integrate in the capstone. This order is not the only possibility, but it has a cognitive rationale. A student who has not first understood stress as internal force per unit area and strain as the symmetric part of the displacement gradient will easily mistake a finite element program's coloured contour plot for truth itself; conversely, a student who has hand-calculated beam bending, column buckling, and shaft torsion before using software can check numerical results by order of magnitude and load path. The post-graduate route to the MEng SMD (Structural Mechanics and Design) is the natural continuation of this path.

### 核心師資 Core Faculty (Track 2)

| Professor 教授 | Research area 研究領域 | Key courses 主要課程 |
|---|---|---|
| Prof. Andrew Whittle | Geotechnical engineering, soil mechanics 岩土工程、土壤力學 | 1.036, 1.037 |
| Prof. Oral Buyukozturk | NDT, structural mechanics, heritage 非破壞檢測、結構力學、遺產 | 1.036, 1.057 |
| Prof. Markus Buehler | Mechanics of materials, protein materials 材料力學、蛋白質材料 | 1.035, 1.021 |
| Prof. John Ochsendorf | Structural mechanics, historical structures 結構力學、歷史結構 | 1.056, 1.057 |
| Prof. Admir Masic | Heritage science, Roman concrete, materials 遺產科學、羅馬混凝土、材料 | 1.057 |

師資表同樣是一張知識地圖。Whittle 代表土壤作為材料的嚴謹本構建模，Buyukozturk 連接非破壞檢測與結構健康，Buehler 把材料力學推向蛋白質等生物材料與多尺度模擬，Ochsendorf 以歷史結構追問形式與力學的關係，Masic 則以羅馬混凝土等遺產材料研究耐久性的化學與微結構根源。五位教授的組合說明，本軌道並不把「材料」理解為設計手冊中查表得到的參數，而理解為需要表徵、建模與歷史證據共同支撐的研究對象。

The faculty table is likewise a map of knowledge. Whittle represents rigorous constitutive modelling of soil as a material, Buyukozturk connects non-destructive testing with structural health, Buehler pushes mechanics of materials toward protein and other biological materials and multiscale simulation, Ochsendorf interrogates the relation between form and mechanics through historical structures, and Masic investigates the chemical and microstructural roots of durability through heritage materials such as Roman concrete. Together the five professors show that this track does not understand "material" as a parameter looked up in a design manual, but as an object of study requiring characterization, modelling, and historical evidence in combination.

```mermaid
flowchart TD
    A[GDRs: 18.03 / 1.000 / 1.010A / 1.074] --> B[1.050 Solid Mechanics]
    A --> C[1.035 Mechanics of Materials]
    B --> D[1.036 Structural Mechanics and Design]
    C --> D
    D --> E[1.056J Introduction to Structural Design]
    B --> F[1.060 Fluid Mechanics]
    D --> G[1.013 Capstone]
    E --> G
    C --> H[Multiscale Characterization]
    D --> I[1.037 Soil Mechanics]
    H --> J[1.057 Heritage Science]
    G --> K[MEng SMD]
```

上圖把先修關係畫成有向圖，但讀者應記住箭頭表示教學依賴而非知識的單向流動。實際學習中，設計專題遇到的挫折常迫使學生回頭重學固體力學，土壤本構模型的困難也會反過來照亮彈性理論的假設邊界。課程地圖的價值不在於規定一條不可偏離的路線，而在於讓學生在迷路時知道自己身在何處、缺了哪一塊拼圖、應該向哪一門課求援。

The diagram above draws prerequisites as a directed graph, but readers should remember that arrows denote pedagogical dependence, not one-way flow of knowledge. In actual learning, frustrations encountered in a design project often force a student back to solid mechanics, and difficulties with soil constitutive models in turn illuminate the boundaries of elasticity's assumptions. The value of a curriculum map lies not in prescribing an inviolable route but in letting students who feel lost know where they are, which puzzle piece is missing, and which course to turn to for help.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English Concept | 定義要點 Definition | 軌道位置 Where It Lives |
|---|---|---|---|
| 應力 | Stress | 單位面積內力，張量 Internal force per unit area, a tensor | 1.050, 1.035 |
| 應變 | Strain | 位移梯度的對稱部分 Symmetric part of displacement gradient | 1.050 |
| 本構關係 | Constitutive relation | 應力與應變或應變率的物質定律 Material law linking stress to strain or strain rate | 1.050, Materials |
| 平衡方程 | Equilibrium equation | 內力散度與體力相平衡 Divergence of stress balances body force | 1.050, 1.060 |
| 相容條件 | Compatibility | 應變場須來自單值位移 Strain field must derive from single-valued displacement | 1.050 |
| 邊界條件 | Boundary conditions | 邊界上給定位移或牽引 Prescribed displacement or traction on boundary | All courses |
| 屈服 | Yielding | 不可逆塑性變形的開始 Onset of irreversible plastic deformation | 1.035, 1.036 |
| 屈曲 | Buckling | 壓縮下穩定性的喪失 Loss of stability under compression | 1.035, 1.036 |
| 斷裂韌性 | Fracture toughness | 抵抗裂紋擴展的能力 Resistance to crack propagation | Materials |
| 疲勞 | Fatigue | 循環荷載下損傷累積 Damage accumulation under cyclic load | 1.036, Dynamics |
| 徐變 | Creep | 恆定應力下應變隨時間增長 Strain growth over time under constant stress | Concrete, Soil |
| 有效力 | Effective stress | 總應力減孔隙水壓 Total stress minus pore water pressure | 1.037 Soil |
| 孔隙水壓 | Pore water pressure | 土孔隙中水承擔的壓力 Pressure carried by water in soil pores | 1.037 |
| 黏度 | Viscosity | 流體抵抗剪切流動的性質 Resistance of fluid to shear flow | 1.060 |
| 雷諾數 | Reynolds number | 慣性力與黏性力之比 Ratio of inertial to viscous forces | 1.060 |
| 勁度矩陣 | Stiffness matrix | 節點力與位移的線性映射 Linear map from nodal displacement to force | 1.036, 1.021 |
| 振型 | Mode shape | 自由振動的空間形態 Spatial pattern of free vibration | 1.058 Dynamics |
| 阻尼 | Damping | 振動能量耗散機制 Mechanism of vibrational energy dissipation | 1.058 |
| 延性 | Ductility | 失效前大變形的能力 Capacity for large deformation before failure | 1.036 Design |
| 冗餘度 | Redundancy | 局部失效後替代傳力路徑 Alternative load paths after local failure | 1.056, 1.036 |
| LRFD | Load and Resistance Factor Design | 以分項係數處理不確定性的設計法 Design method using partial factors for uncertainty | 1.036 |
| 非破壞檢測 | Non-destructive testing (NDT) | 不損傷構件的檢測方法 Inspection without damaging the member | 1.057, 1.104 |
| 多尺度表徵 | Multiscale characterization | 跨尺度量測材料結構 Measuring material structure across scales | Materials |
| 石灰團塊 | Lime clasts | 羅馬混凝土中未完全反應的石灰 Inclusion of incompletely reacted lime in Roman concrete | 1.057 |
| 自癒合 | Self-healing | 材料自行封閉裂紋的能力 Ability of material to seal its own cracks | 1.057 |
| 傳力路徑 | Load path | 荷載傳至基礎的路線 Route by which load reaches foundation | 1.056 |
| 安全係數 | Factor of safety | 抗力與需求之比 Ratio of resistance to demand | Design courses |
| 可靠度 | Reliability | 結構滿足性能要求的機率 Probability that structure meets performance requirement | 1.010A, 1.036 |

關鍵概念表不是詞彙表，而是軌道的壓縮地圖。每一行都標示一個概念在何處被正式引入、又將在何處被再次使用：應力與應變在固體力學中定義，在材料力學中用於構件，在結構設計中被規範的抗力公式吸收，在土壤力學中被孔隙水壓修正，在流體力學中被壓力與黏性應力重新詮釋。學生若能沿著任一概念追蹤它跨課程的變形，便已掌握軌道最核心的學習方法，因為工程力學的進步往往不是發明全新概念，而是發現舊概念在新材料、新尺度或新荷載下需要修正。

The key concepts table is not a glossary but a compressed map of the track. Each row marks where a concept is formally introduced and where it will be used again: stress and strain are defined in solid mechanics, used for members in mechanics of materials, absorbed into code resistance formulae in structural design, corrected by pore water pressure in soil mechanics, and reinterpreted through pressure and viscous stress in fluid mechanics. A student who can trace any one concept through its transformations across courses has grasped the track's core learning method, because progress in engineering mechanics is often not the invention of wholly new concepts but the discovery that an old concept needs correction for a new material, a new scale, or a new kind of load.

連續介質力學的三根支柱可以用一組方程概括。平衡方程要求應力張量的散度與體力相抵，相容條件保證應變場能積分回位移場，本構關係則把材料特性寫進方程組；三者加上邊界條件，才構成可解的問題。這個結構在固體、土壤與流體中反覆出現，差別只在於本構關係與運動學描述：彈性固體用應變，黏性流體用應變率，土壤用有效應力與排水條件。認出這個共同骨架，學生便不會把每門課誤認為互不相干的公式集合。

The three pillars of continuum mechanics can be summarised in one set of equations. The equilibrium equation requires the divergence of the stress tensor to balance body force, compatibility guarantees that the strain field can be integrated back to a displacement field, and the constitutive relation writes material character into the system; together with boundary conditions, these form a solvable problem. This structure recurs in solids, soils, and fluids, differing only in constitutive relation and kinematic description: elastic solids use strain, viscous fluids use strain rate, and soils use effective stress and drainage conditions. Recognising this common skeleton prevents a student from mistaking each course for an unrelated collection of formulae.

$$
\nabla \cdot \boldsymbol{\sigma} + \mathbf{b} = \rho \ddot{\mathbf{u}}, \qquad \boldsymbol{\varepsilon} = \tfrac{1}{2}\left(\nabla \mathbf{u} + \nabla \mathbf{u}^{\mathsf{T}}\right), \qquad \boldsymbol{\sigma} = \mathbb{C} : \boldsymbol{\varepsilon}
$$

上式中第一式是動量平衡，第二式是小應變運動學，第三式是線性彈性本構關係。它們看似抽象，卻是整個軌道的文法：梁理論是把三維方程在細長幾何下化約，板殼理論是另一種化約，有限元素法是把弱形式離散化，土壤與流體則是更換本構關係與運動學。學生在任何一門課遇到新方程時，都應先問它對應三根支柱中的哪一根、做了什麼化約、犧牲了什麼物理。

In the equations above, the first is momentum balance, the second small-strain kinematics, and the third the linear elastic constitutive relation. They look abstract, yet they are the grammar of the whole track: beam theory reduces the three-dimensional equations under slender geometry, plate and shell theory is another reduction, the finite element method discretises the weak form, and soil and fluid mechanics replace the constitutive relation and kinematics. Whenever a student meets a new equation in any course, the first questions should be which of the three pillars it corresponds to, what reduction it makes, and what physics it sacrifices.

```mermaid
graph LR
    subgraph Pillars
        EQ[Equilibrium 平衡]
        COMP[Compatibility 相容]
        CONST[Constitutive 本構]
    end
    EQ --> SOL[Stress and displacement fields 應力與位移場]
    COMP --> SOL
    CONST --> SOL
    BC[Boundary conditions 邊界條件] --> SOL
    SOL --> DESIGN[Design check 設計檢核]
    UNC[Uncertainty 不確定性] --> DESIGN
```

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：傳力路徑 Mental Model 1: The Load Path

第一個心智模型是傳力路徑：任何荷載都必須沿著一條連續、可辨識的路線傳到基礎與地基，路線中每一個環節都要有足夠的強度、勁度與延性。這個模型在 1.056 結構設計導論中最為鮮明，橋樑的橋面把車輪荷載交給縱樑，縱樑交給橫樑與支座，支座交給橋墩，橋墩交給基礎；任何一環缺失或過弱，整體便告失效。傳力路徑思維的紀律在於拒絕含糊：說不出荷載如何傳遞的設計，就是尚未完成的設計，無論渲染圖多麼漂亮。

The first mental model is the load path: every load must travel along a continuous, identifiable route to the foundation and the ground, and every link in that route needs adequate strength, stiffness, and ductility. This model is sharpest in 1.056 Introduction to Structural Design: a bridge deck hands wheel loads to stringers, stringers to floor beams and bearings, bearings to piers, and piers to foundations; if any link is missing or too weak, the whole fails. The discipline of load-path thinking lies in refusing vagueness: a design that cannot say how load is transmitted is an unfinished design, however beautiful its rendering.

傳力路徑還揭示冗餘度的價值。靜定結構只有一條傳力路線，任一構件失效即成機構；超靜定結構有多條路線，局部損傷後荷載可以重分配。冗餘度不是浪費材料，而是以材料換取容錯能力，這在地震、撞擊與施工誤差等難以精確預測的情境中尤其重要。當然，冗餘度也有代價：超靜定結構對支座沉降、溫度變形與施工順序更敏感，設計者必須同時計算這些次應力，而不能只享受冗餘帶來的安全感。

The load path also reveals the value of redundancy. A statically determinate structure has only one route for force, and failure of any member creates a mechanism; a statically indeterminate structure has several routes, and load can redistribute after local damage. Redundancy is not wasted material but material exchanged for fault tolerance, especially valuable under earthquakes, impact, and construction error, which are hard to predict precisely. Redundancy has a price, of course: indeterminate structures are more sensitive to support settlement, thermal deformation, and construction sequence, so the designer must compute those secondary stresses rather than merely enjoying the sense of safety redundancy brings.

```mermaid
flowchart LR
    W[Wheel load 車輪荷載] --> DECK[Deck 橋面]
    DECK --> STR[Stringers 縱樑]
    STR --> FB[Floor beams 橫樑]
    FB --> BRG[Bearings 支座]
    BRG --> PIER[Piers 橋墩]
    PIER --> FDN[Foundation 基礎]
    FDN --> SOIL[Soil 土壤]
```

### 心智模型二：尺度分離與多尺度 Mental Model 2: Scale Separation and Multiscale Thinking

第二個心智模型是尺度分離：材料在不同長度尺度上呈現不同行為，工程師需要在尺度之間建立可辯護的橋樑。鋼材的屈服源於差排運動，混凝土的強度源於水泥水化產物與骨材界面，土壤的剪切強度源於顆粒接觸與孔隙水，蛋白質材料的韌性源於分子結構的犧牲鍵。宏觀本構參數如彈性模量與屈服強度，是微觀機制在代表性體積上的平均結果；當裂紋、界面或局部化出現時，平均化假設失效，必須回到更細的尺度重新檢視。

The second mental model is scale separation: materials behave differently at different length scales, and engineers must build defensible bridges between scales. Yielding of steel originates in dislocation motion, concrete strength in cement hydration products and aggregate interfaces, soil shear strength in particle contacts and pore water, and toughness of protein materials in sacrificial bonds within molecular structure. Macroscopic constitutive parameters such as elastic modulus and yield strength are averages of microscopic mechanisms over a representative volume; when cracks, interfaces, or localisation appear, the averaging assumption fails and one must return to a finer scale for re-examination.

多尺度思維同時警告兩種相反的錯誤。一種是只看宏觀、把材料當作手冊參數，於是無法解釋為何同一批混凝土在不同養護條件下強度迥異；另一種是只看微觀、沉迷於分子模擬的精美圖像，卻忘記結構尺度的荷載、邊界與不確定性才是設計的最終判準。Buehler 的蛋白質材料研究與 Masic 的羅馬混凝土研究之所以屬於同一軌道，正是因為兩者都示範如何把微觀證據轉化為宏觀性能的解釋與設計啟示。

Multiscale thinking warns against two opposite errors at once. One is to look only at the macroscopic scale and treat material as a handbook parameter, leaving one unable to explain why the same concrete batch shows very different strength under different curing conditions; the other is to look only at the microscopic scale and become absorbed in beautiful molecular simulation images while forgetting that structural-scale loads, boundaries, and uncertainty are the final criteria of design. Buehler's protein materials research and Masic's Roman concrete research belong to the same track precisely because both demonstrate how microscopic evidence is converted into explanations of macroscopic performance and implications for design.

```mermaid
flowchart TB
    ATOM[Atoms and molecules 原子與分子] --> MICRO[Microstructure 微結構]
    MICRO --> MESO[Mesoscale: cracks, interfaces 介觀: 裂紋與界面]
    MESO --> MEMBER[Member behaviour 構件行為]
    MEMBER --> STRUCT[Structural system 結構體系]
    STRUCT -.->|damage feedback 損傷回饋| MESO
```

### 心智模型三：穩定性先於強度 Mental Model 3: Stability Before Strength

第三個心智模型是穩定性先於強度：許多結構不是因為材料被壓碎而倒塌，而是因為幾何形態在荷載下失去穩定。細長柱在應力遠低於屈服強度時便屈曲，薄殼在均勻外壓下突然凹陷，梁的受壓翼緣側向扭轉屈曲，擋土牆後土體沿滑動面整體滑移。Euler (1744) 柱公式給出臨界荷載與長細比平方成反比的關係，提醒設計者長度本身就是一種弱點，增加截面強度而不縮短無支撐長度往往事倍功半。

The third mental model is stability before strength: many structures collapse not because material is crushed but because geometric form loses stability under load. A slender column buckles at stress far below yield, a thin shell suddenly dimples under uniform external pressure, a beam's compression flange undergoes lateral-torsional buckling, and soil behind a retaining wall slides bodily along a slip surface. Euler (1744) column formula, giving critical load inversely proportional to the square of slenderness, reminds designers that length itself is a weakness, and that adding section strength without shortening unbraced length is often inefficient.

$$
P_{cr} = \frac{\pi^2 E I}{(K L)^2}, \qquad \sigma_{cr} = \frac{\pi^2 E}{(K L / r)^2}
$$

穩定性思維還要求區分分岔屈曲與極限點失穩，並正視初始缺陷的敏感性。理想殼的理論臨界荷載可以是實際倒塌荷載的數倍，因為微小的幾何不完美會被放大。這個教訓貫穿軌道：土壤的漸進破壞、混凝土柱的二階效應、動力學中的參數共振，都是穩定性概念在不同材料與荷載下的化身。只檢核應力不檢核穩定，是初學者最危險的盲點之一。

Stability thinking also requires distinguishing bifurcation buckling from limit-point instability and facing sensitivity to initial imperfections. The theoretical critical load of an ideal shell can be several times the actual collapse load because small geometric imperfections are amplified. This lesson runs through the track: progressive failure of soil, second-order effects in concrete columns, and parametric resonance in dynamics are all incarnations of the stability concept under different materials and loads. Checking stress but not stability is one of the most dangerous blind spots for beginners.

### 心智模型四：不確定性必須被定價 Mental Model 4: Uncertainty Must Be Priced

第四個心智模型是把不確定性定價：荷載、材料強度、幾何尺寸與模型誤差都是隨機的，設計的任務不是假裝它們確定，而是以透明的方式分配安全裕度。傳統容許應力法用單一安全係數概括一切，LRFD 則把荷載係數與抗力係數分開，讓恆載與活載、鋼材與混凝土各按其變異性承擔相應裕度。1.010A 機率與 1.074 數據分析在此與 1.036 結構設計相接，說明統計不是外加的修飾，而是設計哲學的核心。

The fourth mental model prices uncertainty: loads, material strengths, geometric dimensions, and model error are all random, and the task of design is not to pretend they are certain but to allocate safety margins transparently. The traditional allowable stress method lumps everything into a single factor of safety, whereas LRFD separates load factors from resistance factors so that dead and live loads, steel and concrete, each carry margins matching their variability. Here 1.010A Probability and 1.074 Data Analysis connect with 1.036 Structural Mechanics and Design, showing that statistics is not an added ornament but the core of design philosophy.

$$
\sum_i \gamma_i Q_i \;\le\; \phi R_n, \qquad \beta = \frac{\mu_R - \mu_Q}{\sqrt{\sigma_R^2 + \sigma_Q^2}}
$$

定價不確定性也意味著承認失效機率永遠不為零，工程師能做的是把機率降到社會可接受的水準，並讓失效模式盡量延性、可預警、可修復。脆性失效如剪切破壞與沖切破壞之所以在規範中受到更嚴格的懲罰，正是因為它們不給使用者逃生與維修的機會。理解這一點，學生便能讀懂規範條文背後的價值判斷，而不只是背誦係數。

Pricing uncertainty also means admitting that failure probability is never zero; what engineers can do is reduce it to a socially acceptable level and make failure modes as ductile, forewarning, and repairable as possible. Brittle failures such as shear failure and punching shear are penalised more severely in codes precisely because they give users no chance to escape or repair. Understanding this lets students read the value judgements behind code clauses rather than merely memorising coefficients.

### 心智模型五：時間是荷載 Mental Model 5: Time Is a Load

第五個心智模型是把時間視為荷載：材料與結構的行為隨時間演化，設計必須指定它所保證的時間尺度。混凝土徐變與收縮使預力損失、撓度增長，土壤固結使沉降延續數年，鋼材疲勞使裂紋在循環荷載下緩慢擴展，腐蝕使截面逐年減薄，羅馬混凝土的石灰團塊則在千年尺度上提供自癒合的化學儲備。只計算竣工當天狀態的設計，只完成了任務的一半。

The fifth mental model treats time as a load: material and structural behaviour evolves with time, and design must specify the timescale over which it guarantees performance. Concrete creep and shrinkage cause prestress loss and growing deflection, soil consolidation prolongs settlement for years, steel fatigue extends cracks slowly under cyclic load, corrosion thins sections year by year, and lime clasts in Roman concrete provide a chemical reserve for self-healing on a millennial timescale. A design that computes only the state on the day of completion has done only half the task.

時間思維把感測與維護帶進軌道。1.104 Sensing and Intelligent Systems 與 Buyukozturk 的非破壞檢測工作說明，結構不是建成後便被遺忘的靜物，而是可以被持續量測、診斷與干預的系統。當感測數據顯示振動頻率下降或裂紋增長時，力學模型便從設計工具轉變為診斷工具，工程師的責任也從一次性計算延伸為全生命週期管理。

Time thinking brings sensing and maintenance into the track. 1.104 Sensing and Intelligent Systems and Buyukozturk's non-destructive testing work show that a structure is not a still life forgotten after construction but a system that can be continuously measured, diagnosed, and intervened upon. When sensing data show falling vibration frequency or growing cracks, the mechanics model turns from a design tool into a diagnostic tool, and the engineer's responsibility extends from one-off calculation to whole-life management.

```mermaid
timeline
    title Time as a load 時間即荷載
    Construction 施工 : Formwork and curing 模板與養護
    Early life 早期 : Creep and shrinkage 徐變與收縮
    Service 使用期 : Fatigue and corrosion 疲勞與腐蝕
    Long term 長期 : Consolidation and ageing 固結與老化
    Heritage 遺產尺度 : Self-healing 自癒合
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：彈性分析還是塑性設計 Fundamental Disagreement 1: Elastic Analysis or Plastic Design

第一個根本分歧關於設計應建立在彈性應力分布之上，還是允許材料屈服並重分配內力。彈性派的最強論證是可預測性與使用性能：彈性分析給出唯一的應力場，撓度、裂縫寬度與振動都可控制，且在荷載卸除後結構回復原狀，這對橋樑、精密設施與疲勞敏感構件至關重要。彈性派還指出，塑性重分配依賴轉角能力與施工品質，焊接缺陷或低溫脆化都可能使假設的塑性鉸提前斷裂，因此保守並非怯懦，而是對模型邊界的尊重。

The first fundamental disagreement concerns whether design should rest on elastic stress distributions or permit material yielding and internal force redistribution. The strongest argument of the elastic camp is predictability and serviceability: elastic analysis gives a unique stress field, deflection, crack width, and vibration are all controllable, and the structure recovers its shape when load is removed, which matters greatly for bridges, precision facilities, and fatigue-sensitive members. The elastic camp also notes that plastic redistribution depends on rotation capacity and construction quality, and that weld defects or low-temperature embrittlement can fracture an assumed plastic hinge prematurely, so conservatism is not timidity but respect for model boundaries.

塑性派的最強論證是經濟性與真實性：鋼材屈服後並未失效，超靜定結構在第一個塑性鉸形成後仍有大量承載儲備，彈性設計把這部分儲備完全浪費，且對支座沉降等自平衡應力過度懲罰。塑性分析給出倒塌荷載的上下限定理，讓工程師直接設計失效機構而非間接控制應力。1.036 已展開筆記涵蓋塑性分析，正是讓學生親手比較兩種哲學在同一框架上的材料用量與安全含義。成熟的立場不是選邊，而是分清極限狀態：使用極限狀態用彈性思維，承載能力極限狀態可用塑性思維，疲勞與脆斷則必須回到彈性與斷裂力學。

The strongest argument of the plastic camp is economy and realism: steel does not fail when it yields, an indeterminate structure retains large load reserve after the first plastic hinge forms, and elastic design wastes that reserve entirely while over-penalising self-equilibrating stresses such as those from support settlement. Plastic analysis supplies upper and lower bound theorems for collapse load, letting engineers design the failure mechanism directly rather than controlling stress indirectly. The expanded 1.036 notes cover plastic analysis precisely so students can compare the two philosophies on the same frame in material use and safety meaning. The mature position is not to pick a side but to separate limit states: serviceability limit states use elastic thinking, ultimate limit states may use plastic thinking, and fatigue and brittle fracture must return to elasticity and fracture mechanics.

### 根本分歧二：規範設計還是性能化設計 Fundamental Disagreement 2: Prescriptive Codes or Performance-Based Design

第二個根本分歧關於安全應由規範條文保證，還是由專案專屬的性能目標與分析保證。規範派的最強論證是社會契約與可審查性：規範凝聚了失敗教訓、試驗數據與專家共識，讓普通建築由普通工程師以可預期的方式設計，審批者、保險者與法院都有共同語言。AISC 與 ACI 規範的存在，使設計品質不完全依賴個人天才，這對大規模建設的公共安全不可或缺。規範派警告，性能化設計在能力不足者手中會變成以複雜模型包裝的任意假設。

The second fundamental disagreement concerns whether safety should be assured by code clauses or by project-specific performance objectives and analysis. The strongest argument of the code camp is social contract and reviewability: codes condense lessons from failures, test data, and expert consensus, allowing ordinary buildings to be designed by ordinary engineers in predictable ways, with a common language for reviewers, insurers, and courts. The existence of AISC and ACI codes means design quality does not depend entirely on individual genius, which is indispensable for public safety at the scale of mass construction. The code camp warns that performance-based design in incapable hands becomes arbitrary assumptions wrapped in complex models.

性能派的最強論證是創新與比例原則：規範為常規結構而寫，對超高層、新型材料、歷史建築修復與極端荷載情境往往過度保守或根本不適用；性能化設計要求工程師明言目標，如地震後可修復、火災中疏散時間足夠，再以非線性分析與試驗證明之。Ochsendorf 處理歷史結構、Masic 處理遺產材料時，面對的正是規範未曾預見的對象。成熟的立場是把規範視為預設路徑與最低門檻，把性能化設計視為需要額外證據與同行審查的例外路徑，兩者互相制衡而非互相取代。

The strongest argument of the performance camp is innovation and proportionality: codes are written for conventional structures and are often over-conservative or simply inapplicable to supertall buildings, novel materials, historic building repair, and extreme load scenarios; performance-based design requires engineers to state objectives explicitly, such as repairability after an earthquake or adequate evacuation time in fire, and then prove them by nonlinear analysis and testing. When Ochsendorf deals with historical structures and Masic with heritage materials, they face exactly the objects codes never anticipated. The mature position treats codes as the default path and minimum threshold, and performance-based design as an exceptional path requiring extra evidence and peer review, the two checking each other rather than replacing each other.

### 根本分歧三：連續介質還是離散顆粒 Fundamental Disagreement 3: Continuum or Discrete Particles

第三個根本分歧關於土壤、混凝土與砌體等材料應被建模為連續介質，還是離散顆粒與塊體的集合。連續派的最強論證是可計算性與工程實績：有效應力原理、彈塑性本構模型與有限元素法已成功設計無數基礎、隧道與邊坡，參數可由常規試驗標定，結果可被審查。Whittle 的土壤本構工作代表這條路線的嚴謹形態，它承認土壤的非線性、應力路徑依賴與各向異性，卻仍在連續框架內處理。連續派指出，離散模型參數更多、標定更難，精美動畫不等於可靠預測。

The third fundamental disagreement concerns whether materials such as soil, concrete, and masonry should be modelled as continua or as assemblies of discrete particles and blocks. The strongest argument of the continuum camp is computability and engineering track record: the effective stress principle, elastoplastic constitutive models, and the finite element method have successfully designed countless foundations, tunnels, and slopes, parameters can be calibrated by routine tests, and results can be reviewed. Whittle's soil constitutive work represents the rigorous form of this route, acknowledging soil nonlinearity, stress-path dependence, and anisotropy while still handling them within a continuum frame. The continuum camp notes that discrete models have more parameters and harder calibration, and that beautiful animations do not equal reliable prediction.

離散派的最強論證是機制真實性：土壤的剪脹、應變局部化與顆粒破碎，砌體的灰縫滑移與塊體轉動，混凝土骨材的咬合作用，本質上都是離散事件，連續平均化會抹去決定失效模式的細節。當問題涉及大變形、倒塌過程或歷史砌體的機構分析時，離散元與塊體模型能揭示連續模型結構上無法呈現的行為。成熟的立場按問題選擇：小應變、常規設計用連續模型，大變形、倒塌與機制探索用離散模型，並以試驗與現場監測裁決兩者的預測。

The strongest argument of the discrete camp is mechanistic realism: soil dilatancy, strain localisation, and particle crushing, masonry joint sliding and block rotation, and aggregate interlock in concrete are essentially discrete events, and continuum averaging erases the details that decide failure modes. When the problem involves large deformation, collapse processes, or mechanism analysis of historic masonry, discrete element and block models reveal behaviour that continuum models structurally cannot represent. The mature position chooses by problem: continuum models for small strain and routine design, discrete models for large deformation, collapse, and mechanism exploration, with tests and field monitoring adjudicating between their predictions.

```mermaid
flowchart TD
    Q{Problem type 問題類型}
    Q -->|Small strain, routine 小應變常規| CONT[Continuum model 連續模型]
    Q -->|Large deformation, collapse 大變形倒塌| DISC[Discrete model 離散模型]
    CONT --> VAL[Validate by test and monitoring 試驗與監測驗證]
    DISC --> VAL
    VAL --> DEC[Design decision 設計決策]
```

## 十個深度問題 Ten Deep Questions

深度問題的作用是把課程清單轉化為思考清單。以下十個問題沒有唯一答案，每一個都要求學生跨越至少兩門課的邊界，並以數量級估算、極限情況或反例來支撐論點。教師與自學者應把這些問題當作學期中的回訪點：學完固體力學時答一次，學完設計課後再答一次，比較兩次答案的差異，本身就是學習進展的證據。

The function of deep questions is to convert a course list into a thinking list. The ten questions below have no unique answer; each requires crossing the boundary of at least two courses and supporting an argument with order-of-magnitude estimates, limiting cases, or counterexamples. Teachers and self-learners should treat them as points to revisit during the term: answer once after solid mechanics, again after the design courses, and compare the two answers, since the difference itself is evidence of learning progress.

1. 為何應力必須是張量而非向量，剪應力互等定理在微觀尺度上何時失效？ Why must stress be a tensor rather than a vector, and when does symmetry of shear stress fail at microscopic scales?
2. 梁理論的平面截面假設在深梁、開孔梁與複合梁中如何逐漸失效？ How does the plane-sections assumption of beam theory gradually fail in deep beams, beams with openings, and composite beams?
3. 有效應力原理為何能把土壤的強度與變形統一在一個變量之下，其邊界在哪裡？ Why can the effective stress principle unify soil strength and deformation under one variable, and where are its boundaries?
4. 延性與強度之間是否存在不可避免的權衡，蛋白質材料與羅馬混凝土如何繞開它？ Is there an unavoidable trade-off between ductility and strength, and how do protein materials and Roman concrete circumvent it?
5. LRFD 的分項係數如何從可靠度理論校準而來，目標可靠指標應由誰決定？ How are LRFD partial factors calibrated from reliability theory, and who should decide the target reliability index?
6. 有限元素模型的網格加密何時停止帶來真理，奇異點與局部化如何污染結果？ When does mesh refinement in a finite element model stop bringing truth, and how do singularities and localisation contaminate results?
7. 流體力學與固體力學共享哪些守恆律，又在何處分道揚鑣？ Which conservation laws do fluid and solid mechanics share, and where do they part ways?
8. 結構動力學中阻尼為何如此難以由第一原理預測，感測數據能改變什麼？ Why is damping in structural dynamics so hard to predict from first principles, and what can sensing data change?
9. 歷史結構的存活是強度證據還是倖存者偏差，遺產科學如何區分兩者？ Is the survival of historical structures evidence of strength or survivorship bias, and how does heritage science distinguish the two?
10. 當設計壽命從五十年延伸到五百年，材料選擇、冗餘度與維護策略應如何改變？ When design life extends from fifty years to five hundred, how should material choice, redundancy, and maintenance strategy change?

這十個問題共同指向一個元問題：工程師如何在不完全知識下做出可辯護的決定。力學提供方程，材料科學提供機制，機率提供不確定性的語言，規範提供社會共識，歷史提供長期證據，感測提供即時回饋。軌道的畢業生應能在這六種證據之間自如移動，並清楚說明自己的結論依賴哪一種證據、對哪一種證據最敏感。

These ten questions jointly point to a meta-question: how engineers make defensible decisions under incomplete knowledge. Mechanics supplies equations, materials science supplies mechanisms, probability supplies the language of uncertainty, codes supply social consensus, history supplies long-term evidence, and sensing supplies real-time feedback. A graduate of this track should move fluently among these six kinds of evidence and state clearly which kind a conclusion depends on and to which kind it is most sensitive.

## 五個深度探討 Five Deep Dives

### Deep Dive 1 深度探討一：從應力張量到梁公式 From Stress Tensor to Beam Formulae

第一個深度探討追蹤三維彈性理論如何化約為工程師日常使用的梁公式。Euler-Bernoulli 梁理論假設截面保持平面且垂直於中性軸，於是軸向應變沿梁高線性分布，應力再由胡克定律給出，積分後得到彎矩與曲率的關係。這個化約的威力在於把偏微分方程降為常微分方程，代價是忽略剪切變形、截面翹曲與局部應力集中。Timoshenko 梁理論放寬垂直假設以納入剪切變形，適用於短深梁與夾層結構；再往前一步，殼理論與三維有限元素則處理梁理論完全失效的幾何。

The first deep dive traces how three-dimensional elasticity reduces to the beam formulae engineers use daily. Euler-Bernoulli beam theory assumes sections remain plane and perpendicular to the neutral axis, so axial strain varies linearly through the depth, stress follows from Hooke's law, and integration yields the moment-curvature relation. The power of this reduction is turning partial differential equations into ordinary differential equations; the price is ignoring shear deformation, section warping, and local stress concentration. Timoshenko beam theory relaxes the perpendicularity assumption to include shear deformation, suiting short deep beams and sandwich structures; one step further, shell theory and three-dimensional finite elements handle geometries where beam theory fails completely.

$$
\sigma_x = -\frac{M y}{I}, \qquad \frac{d^2 v}{dx^2} = \frac{M(x)}{E I}, \qquad \tau_{xy} = \frac{V Q}{I b}
$$

理解化約階梯的學生，面對新公式時會先問假設而非先套數字。例如開孔梁的孔邊應力集中、深梁的拱作用、複合梁的界面滑移，都是平面截面假設被違反的不同方式，各自需要不同的修正模型。1.050 與 1.035 的先後安排正是為了建立這個階梯：先學完整的三維語言，再學工程化約，學生才知道每個公式是從哪裡來的、到哪裡為止有效。

A student who understands the reduction ladder asks about assumptions before plugging in numbers when facing a new formula. Stress concentration at openings in beams, arch action in deep beams, and interface slip in composite beams are different ways the plane-sections assumption is violated, each needing a different corrected model. The sequencing of 1.050 before 1.035 exists to build this ladder: learn the complete three-dimensional language first, then the engineering reductions, so students know where each formula comes from and where it stops being valid.

```mermaid
flowchart TD
    D3[3D elasticity 三維彈性] --> SHELL[Plate and shell theory 板殼理論]
    SHELL --> TIM[Timoshenko beam 蒂莫申科梁]
    TIM --> EB[Euler-Bernoulli beam 歐拉梁]
    EB --> TRUSS[Truss idealisation 桁架理想化]
    D3 --> FEM[Finite elements 有限元素]
```

### Deep Dive 2 深度探討二：有效應力與土壤的雙重性格 Effective Stress and the Dual Character of Soil

第二個深度探討聚焦土壤力學的核心洞見：土壤是顆粒骨架與孔隙水的兩相體，強度與變形由骨架承擔的有效應力控制，而非總應力。Terzaghi (1943) 系統化了這一原理，解釋了為何快速加載的黏土看似堅硬卻在數年後沉降、為何抽水會引起地面下陷、為何地震中飽和砂土會液化。排水條件決定問題類型：不排水分析把水視為不可壓縮的約束，排水分析則允許孔壓消散，兩者的強度參數與變形預測截然不同，混淆兩者是岩土工程最常見的錯誤來源之一。

The second deep dive focuses on the core insight of soil mechanics: soil is a two-phase body of particle skeleton and pore water, and strength and deformation are controlled by the effective stress carried by the skeleton, not by total stress. Terzaghi (1943) systematised this principle, explaining why rapidly loaded clay appears stiff yet settles years later, why groundwater pumping causes land subsidence, and why saturated sand liquefies in earthquakes. Drainage conditions decide the problem type: undrained analysis treats water as an incompressible constraint, drained analysis allows pore pressure dissipation, and their strength parameters and deformation predictions differ sharply; confusing the two is one of the most common sources of error in geotechnical engineering.

$$
\sigma' = \sigma - u, \qquad \tau_f = c' + \sigma' \tan \varphi'
$$

Whittle 在 1.036 與 1.037 的工作把有效應力原理推進為完整的本構模型，納入應力路徑、超固結比與各向異性。這個進展說明軌道如何對待經典原理：不是背誦，而是追問它在何種條件下需要擴充。當土壤部分飽和、含氣或受化學作用時，單一有效應力變量不再足夠，研究前沿便在此展開。學生應把土壤視為材料而非地質背景，這正是材料子領域包含土壤課程的原因。

Whittle's work in 1.036 and 1.037 advances the effective stress principle into complete constitutive models incorporating stress path, overconsolidation ratio, and anisotropy. This progression shows how the track treats classical principles: not by memorisation but by asking under what conditions they need extension. When soil is partially saturated, gas-bearing, or chemically affected, a single effective stress variable no longer suffices, and the research frontier opens there. Students should regard soil as a material rather than geological background, which is exactly why the Materials sub-area includes the soil course.

### Deep Dive 3 深度探討三：羅馬混凝土與耐久性的化學 Roman Concrete and the Chemistry of Durability

第三個深度探討進入遺產科學。羅馬混凝土結構歷經近兩千年仍屹立，其耐久性長期被歸因於火山灰反應；Masic 團隊的研究指出，混凝土中富含石灰的團塊並非施工缺陷，而是熱拌工藝的產物，能在裂紋出現時提供鈣源、促進碳酸鈣沉澱，從而自癒合。Seymour et al. (2023) 報告了支持熱拌與自癒合機制的證據。這個發現顛覆了把石灰團塊視為劣質標誌的舊觀點，也示範了表徵技術如何改寫材料史的解釋。

The third deep dive enters heritage science. Roman concrete structures have stood for nearly two thousand years, and their durability was long attributed to pozzolanic reaction; research by Masic's team indicates that lime-rich clasts in the concrete are not construction defects but products of hot-mixing technology that can supply calcium when cracks appear, promoting calcium carbonate precipitation and thus self-healing. Seymour et al. (2023) reported evidence supporting the hot-mixing and self-healing mechanism. This finding overturns the old view of lime clasts as a mark of poor quality and demonstrates how characterization techniques can rewrite the interpretation of materials history.

遺產科學的方法論價值超出混凝土本身。它要求研究者同時是歷史學家、化學家與力學家：從文獻與考古脈絡理解工藝，從電子顯微鏡與光譜學讀取微結構，從力學試驗評估性能。Buyukozturk 的非破壞檢測與 Ochsendorf 的歷史結構力學在此匯合，因為對待不可再生的遺產，檢測不能以破壞為代價，分析也不能假設材料參數已知。1.057 把這套方法教給工程學生，培養的是證據整合能力，而非獵奇知識。

The methodological value of heritage science extends beyond concrete itself. It requires the researcher to be simultaneously historian, chemist, and mechanician: understanding craft from texts and archaeological context, reading microstructure from electron microscopy and spectroscopy, and assessing performance from mechanical tests. Buyukozturk's non-destructive testing and Ochsendorf's historical structural mechanics converge here, because with irreplaceable heritage, inspection cannot proceed by destruction and analysis cannot assume material parameters are known. 1.057 teaches this method to engineering students, cultivating evidence-integration ability rather than curiosity knowledge.

### Deep Dive 4 深度探討四：動力學、共振與感測 Dynamics, Resonance, and Sensing

第四個深度探討處理隨時間變化的荷載。結構動力學把質量、勁度與阻尼組裝成運動方程，固有頻率與振型決定結構對地震、風與交通荷載的響應。共振不是抽象名詞：當激勵頻率接近固有頻率且阻尼很小時，響應被放大一個數量級，行人橋的橫向擺動與高層建築的風振舒適度問題都源於此。1.058 結構動力學與 1.104 感測系統共同回答兩個問題：結構將如何振動，以及我們如何知道它正在如何振動。

The fourth deep dive treats time-varying loads. Structural dynamics assembles mass, stiffness, and damping into equations of motion, and natural frequencies and mode shapes determine response to earthquake, wind, and traffic loads. Resonance is not an abstract noun: when excitation frequency approaches a natural frequency and damping is small, response is amplified by an order of magnitude, which is the origin of lateral sway in pedestrian bridges and wind-induced comfort problems in tall buildings. 1.058 Structural Dynamics and 1.104 Sensing and Intelligent Systems jointly answer two questions: how will the structure vibrate, and how do we know how it is vibrating.

$$
\mathbf{M}\ddot{\mathbf{u}} + \mathbf{C}\dot{\mathbf{u}} + \mathbf{K}\mathbf{u} = \mathbf{p}(t), \qquad \omega_n = \sqrt{\frac{k}{m}}, \qquad \zeta = \frac{c}{2\sqrt{km}}
$$

感測把動力學從預測轉向診斷。加速度計陣列量測到的頻率下降可能意味勁度損失，應變計的異常讀數可能定位損傷，數據分析課程提供的統計方法則負責在噪聲中分辨真實變化。這條鏈說明軌道為何把感測與建模課程放在結構設計子領域：現代結構工程師的工作對象不只是圖紙上的結構，也是服役中被數據持續描述的結構。

Sensing turns dynamics from prediction toward diagnosis. A frequency drop measured by an accelerometer array may signify stiffness loss, anomalous strain gauge readings may localise damage, and statistical methods from the data analysis course separate real change from noise. This chain explains why the track places sensing and modelling courses in the Structural Design sub-area: the modern structural engineer's object of work is not only the structure on drawings but also the in-service structure continuously described by data.

```mermaid
sequenceDiagram
    participant S as Structure 結構
    participant A as Sensors 感測器
    participant M as Model 模型
    participant E as Engineer 工程師
    S->>A: vibration response 振動響應
    A->>M: measured frequencies 量測頻率
    M->>M: update stiffness 更新勁度
    M->>E: damage indication 損傷指示
    E->>S: inspection and repair 檢查與修復
```

### Deep Dive 5 深度探討五：蛋白質材料與韌性的生物學 Protein Materials and the Biology of Toughness

第五個深度探討看向生物材料。蜘蛛絲、骨骼與貝殼以弱鍵與階層結構實現強度與韌性的罕見組合，Buehler 的研究以分子模擬與實驗揭示蛋白質材料如何透過犧牲鍵、隱藏長度與奈米晶體分工耗散能量。這些機制對土木材料的啟示不是直接模仿形狀，而是學習設計原則：讓損傷分散而非集中，讓失效漸進而非突然，讓微結構在多個尺度上同時承擔力學功能。

The fifth deep dive looks to biological materials. Spider silk, bone, and nacre achieve rare combinations of strength and toughness through weak bonds and hierarchical structure, and Buehler's research uses molecular simulation and experiment to reveal how protein materials dissipate energy through sacrificial bonds, hidden length, and division of labour among nanocrystals. The lesson for civil materials is not direct imitation of form but learning design principles: let damage distribute rather than concentrate, let failure be gradual rather than sudden, and let microstructure carry mechanical function at several scales simultaneously.

1.021 建模與模擬在此扮演橋樑角色：分子尺度的洞見必須經由多尺度模型傳遞到構件尺度，才能影響工程設計，而每一次尺度跨越都伴隨資訊損失與假設增加。這個深度探討與羅馬混凝土一節形成對照：一個向古代工藝學習耐久性，一個向演化學習韌性，兩者都說明材料創新往往來自對既有智慧的重新理解，而非憑空發明。

1.021 Modeling and Simulation plays the bridging role here: molecular-scale insight must pass through multiscale models to the member scale before it can influence engineering design, and every scale crossing brings information loss and added assumptions. This deep dive contrasts with the Roman concrete section: one learns durability from ancient craft, the other learns toughness from evolution, and both show that materials innovation often comes from re-understanding existing wisdom rather than inventing from nothing.

```mermaid
mindmap
  root((Toughness 韌性))
    Sacrificial bonds 犧牲鍵
    Hidden length 隱藏長度
    Hierarchy 階層結構
    Distributed damage 分散損傷
    Gradual failure 漸進失效
```

## 十個詳解 Ten Detailed Solutions

### 詳解 1 Solution 1: 應力為何是張量 Why Stress Is a Tensor

詳解一從截面方向的依賴性出發。同一點上，取不同法線方向的截面，牽引向量的大小與方向都不同，因此單一向量不足以描述內力狀態；Cauchy (1823) 應力定理指出牽引向量與法線向量之間是線性映射，這個映射正是二階張量。九個分量中因角動量平衡而對稱，獨立分量減為六個。主應力是使剪應力為零的特殊方向，Mohr 圓則是二維情況下這個張量變換的圖像化。

Solution 1 starts from dependence on section orientation. At the same point, sections with different normal directions carry traction vectors of different magnitude and direction, so a single vector cannot describe the internal force state; Cauchy's stress theorem states that traction depends linearly on the normal vector, and that linear map is exactly a second-order tensor. Of the nine components, angular momentum balance imposes symmetry, reducing independent components to six. Principal stresses are the special directions where shear stress vanishes, and Mohr's circle is the graphical form of this tensor transformation in two dimensions.

剪應力互等在連續介質尺度上成立，但當材料具有微轉動自由度，如顆粒介質或 Cosserat 介質時，應力張量可以不對稱。這說明張量描述本身也是一種建模選擇，其適用性取決於尺度與材料。學生應記住：方程的對稱性來自物理守恆律，而非數學美感。

Symmetry of shear stress holds at the continuum scale, but when a material possesses microrotation degrees of freedom, as in granular or Cosserat media, the stress tensor can be asymmetric. This shows that the tensor description itself is a modelling choice whose validity depends on scale and material. Students should remember that symmetry in equations comes from physical conservation laws, not mathematical aesthetics.

$$
\mathbf{t}^{(\mathbf{n})} = \boldsymbol{\sigma}^{\mathsf{T}} \mathbf{n}, \qquad \sigma_{ij} = \sigma_{ji}
$$

### 詳解 2 Solution 2: 平面截面假設的失效 Failure of the Plane-Sections Assumption

詳解二分三種情形討論。深梁的跨高比小，剪切變形與拱作用主導，應變沿梁高明顯非線性，設計應改用拉壓桿模型或有限元素。開孔梁在孔邊產生應力集中與局部彎曲，整體彎曲公式低估孔邊應力，必須局部補強。複合梁的界面滑移使鋼與混凝土應變不連續，完全複合假設高估勁度，需要部分複合設計與剪力連接件計算。

Solution 2 treats three cases. In deep beams the span-to-depth ratio is small, shear deformation and arch action dominate, strain through the depth is markedly nonlinear, and design should switch to strut-and-tie models or finite elements. Beams with openings develop stress concentration and local bending at the opening, so global bending formulae underestimate local stress and local reinforcement is required. Interface slip in composite beams makes steel and concrete strains discontinuous, so the full-composite assumption overestimates stiffness and partial-composite design with shear connector calculation is needed.

三種情形的共同教訓是：假設失效的方式決定修正的方法。工程師的技能不在於背誦更多公式，而在於診斷當前問題違反了哪一條假設、違反的程度是否重要、以及哪一種進階模型恰好修復這條假設而不引入不必要的複雜性。

The common lesson of the three cases is that the manner in which an assumption fails determines the method of correction. The engineer's skill lies not in memorising more formulae but in diagnosing which assumption the current problem violates, whether the violation matters, and which advanced model repairs exactly that assumption without introducing unnecessary complexity.

### 詳解 3 Solution 3: 有效應力的邊界 Boundaries of Effective Stress

詳解三說明有效應力原理的成功與邊界。它成功是因為顆粒接觸力決定摩擦強度，而孔隙水壓近乎各向同性地作用於顆粒表面，兩者相減恰好分離骨架行為。邊界出現在非飽和土的吸力、膠結土的化學鍵結、以及高速剪切下顆粒破碎等情形，此時需要額外狀態變量。判準是實驗的：若不同總應力與孔壓組合在相同有效應力下給出相同強度，原理成立；否則必須擴充。

Solution 3 explains the success and boundaries of the effective stress principle. It succeeds because particle contact forces govern frictional strength while pore water pressure acts nearly isotropically on particle surfaces, so subtracting the two cleanly separates skeleton behaviour. Boundaries appear with suction in unsaturated soil, chemical bonding in cemented soil, and particle crushing under high-speed shear, where extra state variables are needed. The criterion is experimental: if different combinations of total stress and pore pressure at the same effective stress give the same strength, the principle holds; otherwise it must be extended.

工程含義直接而嚴峻：基礎設計若誤判排水條件，強度參數整組用錯，安全係數再大也救不回來。因此岩土報告必須明言分析假設的排水條件與施工速率的關係，這是 Whittle 等人強調應力路徑的原因。

The engineering implication is direct and severe: if a foundation design misjudges drainage conditions, the entire set of strength parameters is wrong and no factor of safety can rescue it. Geotechnical reports must therefore state explicitly how assumed drainage conditions relate to construction rate, which is why Whittle and others emphasise stress path.

### 詳解 4 Solution 4: 強度與韌性的權衡 The Strength-Toughness Trade-Off

詳解四指出權衡的物理根源：提高強度通常靠阻礙差排或裂紋運動，而韌性需要能量耗散機制，兩者常互相排斥。蛋白質材料以階層結構繞開權衡，奈米晶體提供強度，無定形基質與犧牲鍵提供耗散；羅馬混凝土以石灰團塊提供化學自癒合，把耐久性從強度問題轉化為反應儲備問題。土木工程的對應策略是延性設計與可修復損傷：允許指定部位屈服耗能，保護脆性部位不失效。

Solution 4 identifies the physical root of the trade-off: raising strength usually works by obstructing dislocation or crack motion, while toughness needs energy dissipation mechanisms, and the two often exclude each other. Protein materials circumvent the trade-off with hierarchy, nanocrystals providing strength and amorphous matrix with sacrificial bonds providing dissipation; Roman concrete uses lime clasts as chemical self-healing reserve, converting durability from a strength problem into a reaction-reserve problem. The corresponding civil engineering strategy is ductile design with repairable damage: allow designated regions to yield and dissipate energy while protecting brittle regions from failure.

### 詳解 5 Solution 5: LRFD 校準與目標可靠度 LRFD Calibration and Target Reliability

詳解五追蹤分項係數的來源。校準過程先選定目標可靠指標，再以荷載與抗力的統計分布求解使各類構件可靠度趨於一致的係數組合。目標指標本身不是科學常數，而是社會對失效後果、造價與風險承受的價值判斷，橋樑、醫院與倉庫的目標因此不同。工程師的責任是理解係數背後的校準邏輯，在規範未涵蓋的情境中能以可靠度分析自行辯護設計。

Solution 5 traces the origin of partial factors. Calibration first selects a target reliability index, then uses statistical distributions of load and resistance to solve for factor combinations that make reliability roughly uniform across member types. The target index itself is not a scientific constant but a social value judgement about failure consequence, cost, and risk tolerance, so targets differ for bridges, hospitals, and warehouses. The engineer's responsibility is to understand the calibration logic behind the factors so that, in situations codes do not cover, a design can be defended by reliability analysis directly.

### 詳解 6 Solution 6: 網格加密與奇異點 Mesh Refinement and Singularities

詳解六區分收斂與真理。有限元素解在能量範數下隨網格加密收斂，但點應力在裂紋尖端、集中荷載與凹角處存在奇異性，加密只會讓峰值不斷增長。正確做法是改看積分量如應變能、裂紋能量釋放率，或以子模型與斷裂力學處理局部。應變局部化問題更棘手：軟化本構使解依賴網格尺寸，需要非局部或梯度正則化，否則加密反而使結果更任意。

Solution 6 distinguishes convergence from truth. Finite element solutions converge in energy norm under mesh refinement, but point stress is singular at crack tips, concentrated loads, and re-entrant corners, where refinement only makes the peak grow without bound. The correct approach is to examine integral quantities such as strain energy or crack energy release rate, or to treat the local region with submodelling and fracture mechanics. Strain localisation is trickier still: softening constitutive laws make solutions mesh-dependent and require nonlocal or gradient regularisation, without which refinement makes results more arbitrary, not less.

```mermaid
flowchart LR
    COARSE[Coarse mesh 粗網格] --> FINE[Fine mesh 細網格]
    FINE --> CHECK{Integral quantities stable? 積分量穩定?}
    CHECK -->|Yes 是| ACCEPT[Accept solution 接受解]
    CHECK -->|No 否| SING[Check singularity or localisation 檢查奇異或局部化]
    SING --> REG[Regularise or submodel 正則化或子模型]
```

### 詳解 7 Solution 7: 流體與固體的共同骨架 The Shared Skeleton of Fluids and Solids

詳解七列出共同點與分歧。兩者共享質量守恆、動量守恆與能量守恆，差別在本構關係與參考構形：固體力學以參考構形描述應變，流體力學以空間描述速度場，牛頓流體的應力正比於應變率而非應變。這個分歧解釋了為何流體不能承受靜剪應力、為何黏度單位不同於彈性模量，也解釋了 1.060 與 1.050 共享數學工具卻發展出不同直覺的原因。

Solution 7 lists common ground and divergence. Both share conservation of mass, momentum, and energy; they differ in constitutive relation and reference configuration: solid mechanics describes strain from a reference configuration, fluid mechanics describes the velocity field in space, and Newtonian fluid stress is proportional to strain rate rather than strain. This divergence explains why fluids cannot sustain static shear stress, why viscosity units differ from elastic modulus, and why 1.060 and 1.050 share mathematical tools yet develop different intuitions.

$$
\boldsymbol{\sigma} = -p \mathbf{I} + 2\mu \mathbf{D}, \qquad \mathbf{D} = \tfrac{1}{2}\left(\nabla \mathbf{v} + \nabla \mathbf{v}^{\mathsf{T}}\right)
$$

### 詳解 8 Solution 8: 阻尼的不可預測性 The Unpredictability of Damping

詳解八解釋阻尼的特殊地位。質量與勁度可由圖紙與材料試驗推算，阻尼卻來自材料內耗、接頭摩擦、非結構構件、土壤輻射與空氣動力等多重機制，各自隨振幅與頻率變化，無法由第一原理可靠預測。因此規範採用經驗阻尼比，設計對其敏感性必須檢核。感測數據的價值在於以實測頻率與衰減修正模型，使既有結構的評估從假設轉向證據，這正是 1.104 與 1.074 的交會點。

Solution 8 explains the special status of damping. Mass and stiffness can be computed from drawings and material tests, but damping arises from material hysteresis, joint friction, non-structural components, soil radiation, and aerodynamics, each varying with amplitude and frequency, and cannot be predicted reliably from first principles. Codes therefore adopt empirical damping ratios, and design sensitivity to them must be checked. The value of sensing data lies in correcting models with measured frequencies and decay, moving assessment of existing structures from assumption toward evidence, exactly where 1.104 meets 1.074.

### 詳解 9 Solution 9: 存活證據與倖存者偏差 Survival Evidence and Survivorship Bias

詳解九處理歷史證據的邏輯。存活下來的羅馬結構是經過兩千年篩選的樣本，倒塌的同類結構多已消失，直接以存活者推斷平均品質會系統性高估。遺產科學的對策是三重的：考古學重建原始總體與倒塌記錄，材料表徵在微觀層次驗證機制而非只看存活結果，力學分析檢驗存活結構的安全裕度是否真的異常。Seymour et al. (2023) 的石灰團塊機制證據屬於第二重，它不依賴存活本身，而依賴可重現的化學與微結構觀察。

Solution 9 treats the logic of historical evidence. Surviving Roman structures are a sample filtered by two thousand years, and collapsed counterparts have mostly vanished, so inferring average quality directly from survivors systematically overestimates it. Heritage science responds threefold: archaeology reconstructs the original population and collapse records, materials characterization verifies mechanisms at the microscopic level rather than looking only at survival outcomes, and mechanical analysis tests whether survivors' safety margins are truly exceptional. The lime-clast mechanism evidence of Seymour et al. (2023) belongs to the second line: it does not rely on survival itself but on reproducible chemical and microstructural observation.

### 詳解 10 Solution 10: 五百年設計壽命 Five-Hundred-Year Design Life

詳解十把時間尺度推到極端。若設計壽命為五百年，腐蝕與徐變從維護問題變成材料選擇的決定因素，冗餘度必須考慮多次局部失效與修復，可更換性成為設計原則，文件與監測的連續性本身成為基礎設施。羅馬混凝土的啟示在此最為直接：自癒合化學儲備是為無人維護的世紀尺度而設計的冗餘。現代對應做法包括耐久材料、犧牲層、可檢測細部與全生命週期成本分析，而非只比初始造價。

Solution 10 pushes the timescale to an extreme. With a five-hundred-year design life, corrosion and creep turn from maintenance issues into decisive factors in material choice, redundancy must contemplate repeated local failure and repair, replaceability becomes a design principle, and continuity of documentation and monitoring itself becomes infrastructure. The Roman concrete lesson is most direct here: self-healing chemical reserve is redundancy designed for centuries without maintenance. Modern counterparts include durable materials, sacrificial layers, inspectable details, and whole-life cost analysis rather than comparison of initial price alone.

十個詳解共同示範軌道的論證風格：先建立機制，再給數量級或方程，最後指出邊界與工程含義。學生若能在自己的設計報告中複製這個風格，便已從習題解答者轉變為工程判斷者，這也是 1.101 設計課與 1.013 畢業專題最終要評估的能力。

The ten solutions jointly demonstrate the track's argumentative style: establish the mechanism first, then give orders of magnitude or equations, and finally state boundaries and engineering implications. A student who can reproduce this style in a design report has changed from an exercise solver into an engineering judge, which is ultimately the ability that 1.101 and the 1.013 capstone exist to assess.

## 結語 Conclusion

力學與材料軌道的統一性不在於主題表面的一致，而在於一套反覆出現的推理紀律：寫出平衡，檢查相容，質疑本構，標明邊界，定價不確定性，尊重時間。五門核心課、兩個子領域、五位核心教授與六門依賴的 GDRs，都是這套紀律在不同材料與尺度上的展開。學生離開軌道時應帶走的不只是公式表，而是一種在證據不完整時仍能做出可辯護決定的能力。

The unity of the Mechanics & Materials Track lies not in superficial sameness of topic but in a recurring discipline of reasoning: write equilibrium, check compatibility, question the constitutive law, state the boundaries, price the uncertainty, and respect time. The five core courses, two sub-areas, five core faculty, and six supporting GDRs are all unfoldings of this discipline across different materials and scales. What a student should carry away from the track is not merely a formula sheet but the ability to make defensible decisions when evidence is incomplete.

索引因此既是地圖也是邀請。地圖標示課程、檔案與先修關係，邀請則指向尚未展開的 stub 檔案與尚未回答的深度問題。無論讀者是按自學路徑前進的學生、準備畢業專題的團隊，還是通往 MEng SMD 的申請者，都應把本章當作回訪的基準點：每學完一門課，回到這裡重讀心智模型與分歧，檢驗自己的理解是否已經改變。

An index is therefore both map and invitation. The map marks courses, files, and prerequisite relations; the invitation points to stub files not yet expanded and deep questions not yet answered. Whether the reader is a student advancing along the self-study path, a team preparing the capstone, or an applicant heading toward the MEng SMD, this chapter should serve as a baseline to revisit: after each course, return here and reread the mental models and disagreements, testing whether one's understanding has changed.

## 參考文獻 References

- Cauchy, A.-L. (1823). Recherches sur l'équilibre et le mouvement intérieur des corps solides ou fluides, élastiques ou non élastiques. *Bulletin des Sciences par la Société Philomathique de Paris*.
- Euler, L. (1744). *Methodus inveniendi lineas curvas maximi minimive proprietate gaudentes*. Lausanne: Bousquet.
- Timoshenko, S. P. (1921). On the correction for shear of the differential equation for transverse vibrations of prismatic bars. *Philosophical Magazine*, 41, 744–746.
- Terzaghi, K. (1943). *Theoretical Soil Mechanics*. New York: Wiley.
- Seymour, L. M., et al. (2023). Hot mixing: Mechanistic insights into the durability of ancient Roman concrete. *Science Advances*, 9, eadd1602.
- Buehler, M. J. (2021). *Biomechanics of Cells and Molecules* and related work on protein materials and multiscale mechanics. MIT research programme.
- Ochsendorf, J. A. (2010). *Guastavino Vaulting: The Art of Structural Tile*. New York: Princeton Architectural Press.
- Buyukozturk, O. (1998). Imaging of concrete structures. *NDT & E International*, 31, 233–243.
- Whittle, A. J. (1993). Evaluation of a constitutive model for overconsolidated clays. *Géotechnique*, 43, 289–313.
