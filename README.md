## [Sidestep, Shogun! · 將軍，借過！](https://github.com/yuanli19960805/sidestep-shogun)

**CUDA combat planner for Shogun Showdown · 《將軍對決》戰鬥求解器**  
CUDA C++ · Python · C#  |  [Release v10.1.3](https://github.com/yuanli19960805/sidestep-shogun/releases/tag/v10.1.3) · [Search kernel](https://github.com/yuanli19960805/sidestep-shogun/blob/bfe955989ad76e8b5c63506cb41b3b225ca03061/solver/cuda_search.cu#L5269-L5308) · [Tests](https://github.com/yuanli19960805/sidestep-shogun/tree/main/tests) · [Research papers · 研究論文](https://github.com/yuanli19960805/sidestep-shogun/tree/main/paper)

I built a CUDA planner that evaluates combat routes in parallel up to **12 turns** ahead. Free actions do not count toward the horizon. When a simulated route predicts a hit, the solver tries changing one or two earlier actions before considering consumables.

The solver issues one command at a time and [reuses the remaining plan](https://github.com/yuanli19960805/sidestep-shogun/blob/bfe955989ad76e8b5c63506cb41b3b225ca03061/solver/cuda_search.cu#L4619) only while the observed state matches the prediction and the next action passes safety checks. Full-run mode also handles routing, rewards, upgrades and shops using separate priority rules.

我開發的求解器每次最多向前搜尋 **12 個消耗回合**，由 GPU 平行評估多條戰鬥路線。預測會挨打時，求解器先回到受擊前的盤面，嘗試改一手或兩手，再評估是否值得使用消耗品。

求解器每次只送出一條指令。只有實際盤面符合預測、下一步也通過安全檢查，才沿用剩餘路線。整局模式另以優先規則處理選路、獎勵、升級與購物。

### Research papers · 研究論文

#### v10.1.3 · 2026-12-29

**[GPU-Accelerated Combat Strategy Optimization in Stochastic Turn-Based Games](https://github.com/yuanli19960805/sidestep-shogun/blob/main/paper/sidestep-shogun-gpu-combat-optimization-v10.1.3-en.pdf)**  
*A Mathematical Framework for Conditional Planning and Multi-Objective Parallel Search*

**[基於 GPU 加速的隨機回合制遊戲戰鬥策略最佳化](https://github.com/yuanli19960805/sidestep-shogun/blob/main/paper/sidestep-shogun-gpu-combat-optimization-v10.1.3-zh-TW.pdf)**  
從條件規劃到多目標平行搜尋的數學架構

When a damage-free win cannot be guaranteed, how does the timing of an observation change the best opening move? I analyzed this question using conditional plans and checked the theoretical results on **729 decision tables** and **443,556 finite graphs**.

當無法保證無傷時，何時得知敵人的下一步，會如何改變最佳起手？我用條件規劃分析這個問題，並以 **729 張決策表**與 **443,556 張有限圖**驗算理論結果。

#### v10.0.1 · 2026-12-25

**[GPU-Accelerated Conditional Planning for Damage-Free Combat in Stochastic Turn-Based Games](https://github.com/yuanli19960805/sidestep-shogun/blob/main/paper/sidestep-shogun-paper-en.pdf)**  
*From CPU Search to CUDA Parallelism Through Mathematical Reformulation*

**[基於 GPU 加速的隨機回合制遊戲無傷戰鬥條件規劃](https://github.com/yuanli19960805/sidestep-shogun/blob/main/paper/sidestep-shogun-paper-zh-TW.pdf)**  
從 CPU 搜尋到 CUDA 平行求解的數學重構

[Proofs](https://github.com/yuanli19960805/sidestep-shogun/blob/main/paper/sidestep-shogun-math-supplement-en.pdf) · [數學附錄](https://github.com/yuanli19960805/sidestep-shogun/blob/main/paper/sidestep-shogun-math-supplement-zh-TW.pdf) · [Data & verification script · 資料與驗證程式](https://github.com/yuanli19960805/sidestep-shogun/releases/download/v10.0.1/sidestep-shogun-research-v10.0.1.zip)

The CPU was faster on a single small graph. At **4,096 graphs per batch**, CUDA achieved a **13.54× median paired speedup** over the CPU for the same backward update. This benchmark isolates the graph computation and excludes end-to-end gameplay.

單張小圖由 CPU 算得更快。批次擴大到 **4,096 張小圖**時，CUDA 執行相同回推運算的配對加速比中位數達 **13.54 倍**。這項測試只量測圖回推，未涵蓋整局遊戲的執行時間。

---

## Open source contributions · 開源貢獻

### [BamBalaam/lojban-toolkit](https://github.com/BamBalaam/lojban-toolkit) · Lojban parser · 邏輯語解析器

[Issue #1](https://github.com/BamBalaam/lojban-toolkit/issues/1) · [PR #6](https://github.com/BamBalaam/lojban-toolkit/pull/6) · [Diff](https://github.com/BamBalaam/lojban-toolkit/pull/6/files) · [Merged into `main` · 已合併](https://github.com/BamBalaam/lojban-toolkit/commit/6eacc070d25c8729632589b73f70b899388fd9ec)

**Fixing sentence boundaries in a PEG grammar**

The parser treated the standalone separator `.i` as a name. I added a negative lookahead to the PEG name rule and updated the Python visitor to return one entry per sentence. The parser now splits `mi klama .i do stali` into `mi klama` and `do stali` while still recognizing names such as `.ian.`.

**Validation** · All 203 tests passed on Python 3.12. I also checked 76 passages with varied whitespace. All 215 sentence entries retained their original order, text and word annotations.

**修正 PEG 語法中的斷句錯誤**

解析器原本會把獨立的分句符號 `.i` 誤認為名稱。我在 PEG 的名稱規則加入負向前瞻（negative lookahead），並修改 Python 語法樹走訪器，讓每個句子各自成為清單中的一筆資料。現在 `mi klama .i do stali` 會正確拆成 `mi klama` 和 `do stali`，也能保留 `.ian.` 這類完整人名。

**驗證結果** · Python 3.12 下的 203 項測試全數通過。我另以 76 段採用不同空白格式的文字驗證斷句，確認 215 筆句子的順序、原文與逐詞標註都保持一致。

### [google/budoux](https://github.com/google/budoux) · Python documentation · Python 文件

[PR #1633](https://github.com/google/budoux/pull/1633) · [Diff](https://github.com/google/budoux/pull/1633/files) · [Merged into `main` · 已合併](https://github.com/google/budoux/commit/1d19ac395272c2ed1cca70b7f5ecda2d4eadac56)

**Removing execution-order dependencies in Python examples**

The Japanese HTML example raised `NameError` in isolation but silently reused the Thai parser when run in sequence. I initialized the Japanese parser explicitly and added the missing imports to both examples so the HTML and custom model snippets can run independently.

**Validation** · Ran the examples independently and in sequence on Python 3.11–3.15 against both `main` and the 0.11.0 wheel. All 120 runs passed, including 40 that previously failed.

**消除 Python 範例對執行順序的依賴**

單獨執行日文 HTML 範例時，因為未定義 `parser`，程式會拋出 `NameError`。更難察覺的是，依照文件順序執行時，程式雖然不會報錯，卻會沿用上一個範例的泰文解析器來處理日文。我在 HTML 範例中明確載入日文解析器，並補上兩個範例缺少的 `import`，讓 HTML 與自訂模型範例都能獨立執行。

**驗證結果** · 在 Python 3.11–3.15 上，分別使用 `main` 分支與 0.11.0 版 wheel 套件，測試單獨執行及依序執行兩種情境。修改後 120 次執行全數通過，其中 40 次在修改前會失敗。

<!--
**yuanli19960805/yuanli19960805** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
