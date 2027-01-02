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

## Selected open source contributions · 精選開源貢獻

### BopoMola · 善解輸入法
**Rust** · [#669](https://github.com/Nanako0129/BopoMola/pull/669) · [#706](https://github.com/Nanako0129/BopoMola/pull/706) · [Shipped in v1.4.1 · 已發布](https://github.com/Nanako0129/BopoMola/pull/669#issuecomment-8303485285)

Typing `bearer` and pressing Space in mixed input mode could leave just `ㄐ`. I fixed how the engine recovers English words while keeping the Zhuyin candidate available. I also fixed a dropped 32nd keystroke and made Backspace work across chunk boundaries.

中英混打時，輸入 `bearer` 再按空白鍵，原本可能只剩「ㄐ」。我修正了核心的判斷，讓完整英文保留下來，也能按 ↓ 選回注音。接著修復第 32 鍵遺失的問題，並讓退格鍵能跨段刪除。

### GoogleChromeLabs/jsvu
**JavaScript** · [Windows installation #192](https://github.com/GoogleChromeLabs/jsvu/pull/192) · [CLI shorthand #185](https://github.com/GoogleChromeLabs/jsvu/pull/185)

I fixed JavaScriptCore installation on 64-bit Windows after WebKit changed its build and archive layout. Offline tests cover both archive formats and check that a missing executable leaves the existing installation intact.

WebKit 更換建置來源與壓縮檔結構後，我修復了 64 位元 Windows 上的 JavaScriptCore 安裝流程。離線測試涵蓋新舊兩種格式，也確認找不到執行檔時會保留既有安裝。

### mulle-sde/mulle-semver
**Bash · Zsh** · [Range tests #2](https://github.com/mulle-sde/mulle-semver/pull/2) · [Search fix #3](https://github.com/mulle-sde/mulle-semver/pull/3) · [Maintainer verification · 維護者驗證](https://github.com/mulle-sde/mulle-semver/pull/3#pullrequestreview-6590343599)

I fixed version selection across disjoint ranges. For `1.2.7 || >=1.2.9 <2.0.0`, the search now finds `1.2.9` even when `1.2.8` falls in the gap and `2.0.0` exceeds the allowed range.

我修正了不連續版本範圍的搜尋邏輯。現在會先拆開 `||` 的各段條件，再由高到低找出第一個符合的版本，避免漏掉較高的有效版本。

### googlefonts/nam-files
**Python** · [Subset cache fix #35](https://github.com/googlefonts/nam-files/pull/35)

Expanding the Duployan font subset changed its cached set from 162 to 389 code points. I isolated the returned sets from the cache and added four regression tests.

查詢擴充後的 Duployan 字型子集，原本會讓快取中的碼位從 162 個變成 389 個。我讓查詢結果與快取各自獨立，並補上四個回歸測試。

<details>
<summary>More merged contributions · 其他已合併貢獻</summary>

- **Rememorize** · [#60](https://github.com/silverbucket/rememorize/pull/60) · Preserve synced reviews and deletions during Anki re-imports. 重新匯入 Anki 時保留已同步的複習與刪除紀錄。
- **UniversalConverter** · [#27](https://github.com/ClaudiuHBann/UniversalConverter/pull/27) · Keep rows aligned when separators change during a pending conversion. 轉換途中更改分隔符，結果仍依最新排版對齊。
- **ShelfSlide** · [#5](https://github.com/bitSheriff/ShelfSlide/pull/5) · [#6](https://github.com/bitSheriff/ShelfSlide/pull/6) · Filter books by reading date and check cover downloads. 依閱讀日期篩選書籍，並提供書封下載檢查。
- **lojban-toolkit** · [#6](https://github.com/BamBalaam/lojban-toolkit/pull/6) · Fix sentence boundaries in a PEG grammar. 修正 `.i` 的分句判斷，保留 `.ian.` 等人名。
- **google/budoux** · [#1633](https://github.com/google/budoux/pull/1633) · Make Python documentation examples runnable independently. 修正 Python 文件範例對執行順序的依賴。

</details>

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
