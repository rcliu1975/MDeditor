# MDeditor 與 Markdown-Viewer 比較

比較對象：

- 本機 `MDeditor` repository
- [ThisIs-Developer/Markdown-Viewer](https://github.com/ThisIs-Developer/Markdown-Viewer/)

## 結論

- `MDeditor` 是輕量、單機、偏個人使用的 Markdown PWA。
- `Markdown-Viewer` 是功能完整、可部署、偏產品化與多人協作的 Markdown 工作區。

## 右上角工具列比較

以下比較的是兩者 Header 右上角工具列，不包含編輯區下方的 Markdown 格式工具列。

| 功能 | MDeditor | Markdown-Viewer |
|---|---|---|
| 編輯／分割／預覽 | ✅ Edit、Split、Preview | ✅ Edit、Split、Preview |
| 重新載入檔案 | ❌ 已移除；需重新開啟檔案 | 沒有相同的獨立按鈕 |
| 主題切換 | ✅ Dark、Light、E-Ink | ✅ Appearance，另外可進 Preview Styling |
| 字體大小 | ✅ A-、A、A+、A++ | 主要整合在預覽樣式設定 |
| 字數統計 | ✅ 顯示字數 | ✅ 文件統計與閱讀時間 |
| 建立新文件 | 在左側欄 | ✅ 右上角 `+` 選單 |
| 開啟本機檔案 | 在左側欄 | ✅ 右上角 `+` → From files |
| 從 GitHub 匯入 | ❌ | ✅ `+` → From GitHub |
| 複製完整 Markdown | ✅ 右上角工具列 | ✅ Copy Markdown |
| 匯出 Markdown | 主要靠 Save | ✅ Export → Markdown |
| 匯出 HTML | ❌ | ✅ |
| 匯出 PDF | 主要靠瀏覽器列印 | ✅ |
| 匯出 PNG | ❌ | ✅ |
| 同步捲動 | ✅ 右上角工具列可開關 | ✅ 可開關 Sync scrolling |
| 文件捲動記憶 | ✅ 每個檔案以 Preview 位置為主，Editor 依比例對齊 | 支援同步捲動；文件捲動記憶依其 workspace 行為處理 |
| 分享 | ✅ 產生分享連結 | ✅ Share Snapshot |
| 即時協作 | ❌ | ✅ Live Share |
| 文件評論 | ❌ | ✅ Comments |
| 回報問題 | ❌ | ✅ Report issue |
| 關於 | ❌ | ✅ About |
| 設定 | 只有主題與字體選單 | ✅ Appearance、語言、Private mode、備份、Trash、Preview Styling 等 |

### 工具列定位差異

MDeditor 目前的右上角工具列比較像「閱讀與檢視控制列」：

```text
Edit/Split/Preview | Theme | Font Size | Word Count | Copy | Share
```

Markdown-Viewer 的右上角則是完整的「文件與工作區操作列」：

```text
Edit/Split/Preview | Sync | New/Import | Copy | Export |
Share | Live Share | Comments | Report | About | Settings
```

Markdown-Viewer 的右上角工具列原始碼可參考其 [`index.html`](https://github.com/ThisIs-Developer/Markdown-Viewer/blob/main/index.html)。官方 README 也列出 GitHub 匯入、PDF／PNG／HTML 匯出、Share Snapshot、Live Share 與 workspace 管理等功能。[Markdown-Viewer repository](https://github.com/ThisIs-Developer/Markdown-Viewer/)

### 捲動位置行為

MDeditor 以每個檔案的 Preview 捲動位置作為主要記憶來源：

- 切換檔案前保存目前 Preview 位置。
- 切換檔案後先還原 Preview 位置。
- Editor 依 Preview 的相對捲動比例對齊。
- 切換 `Edit / Split / Preview` 模式時，也以 Preview 位置為準。

### MDeditor 的擴充優先順序

如果要讓 MDeditor 的右上角工具列接近 Markdown-Viewer，建議依序增加：

1. `+` 新建／開啟檔案選單
2. Copy Markdown
3. Export Markdown／HTML／PDF
4. Settings 選單
5. GitHub 匯入

Live Share、Comments、Private mode 和完整 Workspace Backup 屬於較大型功能，可以後續再做。

## Markdown-Viewer 的 Rich Markdown 支援

Markdown-Viewer 不只支援一般 Markdown 和程式碼高亮，也會依照 fenced code 的語言名稱，將內容渲染成數學公式、圖表、地圖或 3D 模型。完整語法可參考 [Markdown Reference](https://github.com/ThisIs-Developer/Markdown-Viewer/blob/main/wiki/Markdown-Reference.md)。

### GFM

支援 GitHub-Flavored Markdown，包括表格、Task List、刪除線、Footnote、Alert 等：

````markdown
## GFM 範例

| 項目 | 狀態 |
|---|---|
| Markdown | ✅ |
| PDF | ⬜ |

- [x] 完成文件
- [ ] 發布文件

~~刪除線~~

> [!NOTE]
> 這是一個提示。
````

也支援自訂的行內語法：

```markdown
==highlight==
^superscript^
~subscript~
```

### 數學公式

使用 MathJax 渲染 LaTeX：

````markdown
行內公式：$E = mc^2$

$$
\int_a^b f(x)\,dx = F(b) - F(a)
$$
````

也可以使用 `math` fenced code：

````markdown
```math
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
```
````

### Mermaid

適合流程圖、循序圖與狀態圖：

````markdown
```mermaid
flowchart TD
  A[開始] --> B{準備好了嗎？}
  B -- 是 --> C[發布]
  B -- 否 --> D[修正]
```
````

Mermaid 主要在瀏覽器端渲染，支援放大、複製及下載 PNG／SVG。

### PlantUML

適合 UML sequence diagram 或 class diagram：

````markdown
```plantuml
@startuml
Alice -> Bob: Hello
Bob --> Alice: Hi
@enduml
```
````

PlantUML 使用遠端 PlantUML Server，失敗時使用 Kroki fallback，因此圖表原始碼會傳送到外部 renderer。

### Graphviz／DOT

適合節點關係圖與依賴圖：

````markdown
```graphviz
digraph G {
  A -> B;
  B -> C;
  A -> C;
}
```
````

也可以使用 `dot` fence；Markdown-Viewer 透過 Kroki 渲染。

### D2

D2 是另一種簡潔的圖表描述語言：

````markdown
```d2
app -> api -> db

api.shape: hexagon
db.shape: cylinder
```
````

D2 也透過 Kroki 渲染。

### Vega-Lite

適合使用 JSON 描述統計圖表：

````markdown
```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "data": {
    "values": [
      {"name": "A", "value": 28},
      {"name": "B", "value": 55},
      {"name": "C", "value": 43}
    ]
  },
  "mark": "bar",
  "encoding": {
    "x": {"field": "name", "type": "nominal"},
    "y": {"field": "value", "type": "quantitative"}
  }
}
```
````

也接受 `vegalite`；目前透過 Kroki 產生圖表。

### GeoJSON

適合地圖與地理資料：

````markdown
```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [121.5654, 25.0330]
      },
      "properties": {"name": "Taipei"}
    }
  ]
}
```
````

會使用 Leaflet 顯示互動式地圖；地圖圖磚可能需要網路。

### 3D STL

可以直接嵌入 ASCII STL：

````markdown
```stl
solid triangle
  facet normal 0 0 1
    outer loop
      vertex 0 0 0
      vertex 10 0 0
      vertex 0 10 0
    endloop
  endfacet
endsolid triangle
```
````

會使用 Three.js 顯示 3D 模型，支援旋轉、縮放、wireframe 與圖片匯出。大型 STL 會受到檔案大小、頂點數與瀏覽器 WebGL 能力限制。

### Rich Markdown 渲染方式

| 語法 | 功能 | 渲染方式 | 是否需要網路 |
|---|---|---|---|
| GFM | 表格、Task、Alert、Footnote | 瀏覽器本地 | 通常不需要 |
| `$...$`、`$$...$$` | LaTeX 數學 | MathJax | 首次載入可能需要 |
| `mermaid` | 流程圖 | Mermaid.js，本地 | 通常不需要 |
| `plantuml` | UML | PlantUML／Kroki | 需要 |
| `graphviz`／`dot` | 關係圖 | Kroki | 需要 |
| `d2` | D2 圖表 | Kroki | 需要 |
| `vega-lite` | 統計圖表 | Kroki | 需要 |
| `geojson` | 互動地圖 | Leaflet | 圖磚通常需要 |
| `stl` | 3D 模型 | Three.js，本地 | 通常不需要 |

因此，Markdown-Viewer 的「支援」不代表所有內容都完全離線：Mermaid、MathJax、STL 等主要在瀏覽器處理；PlantUML、Graphviz、D2、Vega-Lite 等會使用遠端服務，圖表原始碼可能離開本機。詳見 [Markdown-Viewer Features](https://github.com/ThisIs-Developer/Markdown-Viewer/blob/main/wiki/Features.md)。

## 功能比較

| 比較項目 | MDeditor | Markdown-Viewer |
|---|---|---|
| 定位 | 個人 Markdown 編輯器／預覽器 | 完整 Markdown workspace |
| 架構 | 靜態 HTML + JavaScript，主程式集中在 `index.html` | 多模組 JavaScript 專案，另有 Docker、桌面版、Cloudflare 部署 |
| 儲存 | `localStorage`、`sessionStorage`，可透過 File System Access API 回寫檔案 | IndexedDB workspace、Vault、Trash、歷史版本與備份 |
| 編輯功能 | 編輯／分割／預覽、多檔、工具列、拖曳開檔 | 多分頁、搜尋取代、文件大綱、評論、批次操作、Secret Workspace |
| Markdown | marked.js、highlight.js、MathJax | GFM、數學、Mermaid、PlantUML、Graphviz、D2、Vega-Lite、3D STL、GeoJSON 等 |
| 匯出 | 列印、基本檔案儲存 | Markdown、HTML、PNG、PDF、Rendered PDF |
| PWA | 支援離線、檔案關聯、Web Share Target | 支援 PWA，也提供 Windows／macOS／Linux 桌面版、Docker 與 Cloudflare 部署 |
| 協作 | 沒有內建線上協作 | Share Snapshot、Live Share、留言與即時游標 |
| GitHub | 沒有 GitHub 匯入功能 | 可從 GitHub branch、tag、commit，甚至 private repository 匯入 |
| 複雜度 | 低，容易自行修改 | 高，功能完整但維護與部署較複雜 |
| 授權 | Apache-2.0 | Apache-2.0 |

## MDeditor 的特點

本機 `MDeditor` 是一個可離線使用的 Markdown Editor／Viewer，功能集中在 [`index.html`](./index.html)，並透過瀏覽器儲存與 PWA 機制運作。

目前具備：

- 左側編輯、右側即時預覽
- 編輯／分割／預覽三種模式
- 多檔管理與拖曳開檔
- Markdown 工具列
- 程式碼高亮與複製按鈕
- MathJax 數學式
- LocalStorage／SessionStorage 自動保存
- 列印模式
- PWA 安裝與離線使用
- `.md`、`.markdown`、`.txt` 檔案關聯
- Web Share Target
- systemd user mode 本機服務管理

詳細功能可參考 [`README.md`](./README.md)。

## Markdown-Viewer 的特點

`Markdown-Viewer` 更接近完整產品，官方 README 列出的功能包括：

- Workspace 與多文件管理
- IndexedDB 儲存、Vault、Trash、備份與還原
- 多分頁、搜尋取代、文件大綱
- 文件留言與 threaded replies
- GitHub-Flavored Markdown、表格、任務清單、腳註與定義清單
- Mermaid、PlantUML、Graphviz、D2、Vega-Lite、WaveDrom、Markmap、GeoJSON、STL 與 ABC notation
- MathJax 數學式
- Markdown、HTML、PNG 與 PDF 匯出
- GitHub 公開或私人 repository 匯入
- Share Snapshot 與 Live Share
- PWA、Docker、Cloudflare 與 Windows／macOS／Linux 桌面版

詳細功能請參考 [Markdown-Viewer GitHub repository](https://github.com/ThisIs-Developer/Markdown-Viewer/)。

## 適用情境

### 選擇 MDeditor

- 主要是自己使用
- 想快速編輯本機 Markdown 檔案
- 需要離線使用
- 偏好簡單、容易修改的程式碼
- 不需要線上協作或複雜文件管理

### 選擇 Markdown-Viewer

- 需要大量文件與 workspace 管理
- 需要文件大綱、留言或協作
- 需要 Mermaid、PlantUML、Graphviz 等圖表
- 需要 PDF／PNG／HTML 匯出
- 需要從 GitHub 直接匯入文件
- 需要 Docker、Cloudflare 或桌面版部署

## 建議

如果目標是個人 Markdown 工作流，建議保留 `MDeditor` 的簡潔架構。

如果想擴充功能，可以優先參考或加入以下項目：

1. 文件大綱
2. IndexedDB workspace
3. PDF／PNG 匯出
4. GitHub repository 匯入
5. Mermaid 圖表支援

不建議一開始就完整複製 `Markdown-Viewer` 的所有功能，因為它的產品範圍、部署方式與維護成本都大很多。
