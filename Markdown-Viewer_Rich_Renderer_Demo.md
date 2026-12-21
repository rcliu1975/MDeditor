# Markdown-Viewer Rich Renderer Demo

請使用 Markdown-Viewer 開啟本文件，以查看各種 Markdown renderer 的實際效果。

## GFM

| 項目 | 狀態 |
|---|---|
| Markdown | ✅ |
| PDF | ⬜ |

- [x] GFM 表格
- [ ] 匯出 PDF

> [!NOTE]
> 這是一個 GitHub Alert 範例。

## 數學公式

行內公式：$E = mc^2$

$$
\int_a^b f(x)\,dx = F(b) - F(a)
$$

```math
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
```

## Mermaid

```mermaid
flowchart TD
  A[開始] --> B{準備好了嗎？}
  B -- 是 --> C[發布]
  B -- 否 --> D[修正]
```

## PlantUML

```plantuml
@startuml
Alice -> Bob: Hello
Bob --> Alice: Hi
@enduml
```

## Graphviz / DOT

```graphviz
digraph G {
  A -> B;
  B -> C;
  A -> C;
}
```

## D2

```d2
app -> api -> db

api.shape: hexagon
db.shape: cylinder
```

## Vega-Lite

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

## GeoJSON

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
      "properties": {
        "name": "Taipei"
      }
    }
  ]
}
```

## 3D STL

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

## 注意事項

- Mermaid、MathJax、GeoJSON 與 STL 主要在瀏覽器端處理。
- PlantUML、Graphviz、D2 與 Vega-Lite 可能使用 PlantUML 或 Kroki 等遠端 renderer。
- 遠端 renderer 需要網路，且圖表原始碼可能會傳送到第三方服務。
- GeoJSON 地圖的底圖圖磚也可能需要網路。
