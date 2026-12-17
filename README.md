# 周濟雲｜個人主頁

國立臺灣大學 生物產業傳播暨發展學系／創新領域學士學位學程（雙主修）。

純靜態網站，直接以 GitHub Pages 部署（Settings → Pages → Deploy from a branch → `main` / `(root)`）。

- 內容：`index.html`
- 配色與字型：`assets/css/theme-luka.css`
- 頭像：`assets/img/avatar.jpg`

## 研究與專案：放封面圖和簡報

每個專案一個資料夾，例如 `assets/projects/jingju/`：

- 封面：`cover.jpg`（建議 16:10）。在 `index.html` 對應專案裡，把
  `<div class="work-ph">…</div>` 換成 `<img src="assets/projects/jingju/cover.jpg" alt="京劇研究封面">`
- 簡報／報告：PPT 請先另存成 PDF（例如 `slides.pdf`），再在該專案的 `work-body` 最後加上：

```html
<div class="work-links">
  <a href="assets/projects/jingju/slides.pdf" target="_blank" rel="noopener"><i class="fa-solid fa-file-powerpoint"></i>簡報</a>
  <span class="sep">·</span>
  <a href="https://..." target="_blank" rel="noopener"><i class="fa-solid fa-play"></i>影片</a>
</div>
```

基於 [Luka Homepage Template](https://github.com/wzsyyh/luka-homepage-template)（MIT）by Yuheng Yang。
