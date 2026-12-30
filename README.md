## Open source contributions · 開源貢獻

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
