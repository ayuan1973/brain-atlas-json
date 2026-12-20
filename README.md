# 大腦零件參考座標 JSON｜Brain parts reference coordinates

第3版（2026-12-21）・王程遠 Cheng Yuan

給 3D 動畫、說動畫與 Gemini 技能讀取的輕量座標檔。三個資料檔共用同一個座標系，可以直接疊在一起用。

## 檔案（固定檔名）

| 檔案 | 內容 |
|---|---|
| `data/tracts.json` | 18 條纖維束（9 種 × 左右），每條 12 個地標點，附管徑半徑與所屬段落 |
| `data/ventricles.json` | 腦室系統 14 部分：三角網格 mesh、重心、外框、體積、表面取樣點；另附 42 個參考點 |
| `data/hypothalamus.json` | 28 個下視丘核：三角網格 mesh、重心、外框、雷射筆指向點、男女體積、功能說明 |
| `template.html` | 範本頁：正確的載入方式與畫法 |
| `CHANGELOG.md` | 每一版改了什麼 |
| `index.json` | 檔案清單 |

## 兩種網址：最新版與固定版

檔名永遠不變；版本由 GitHub 的標籤（tag）保存。

| 用途 | 網址開頭 |
|---|---|
| 最新版（製作中的頁面、Gemini 技能） | `https://raw.githubusercontent.com/ayuan1973/brain-atlas-json/main/` |
| 固定版（已完成的教學動畫，永遠不變） | `https://raw.githubusercontent.com/ayuan1973/brain-atlas-json/v3/` |

例：`.../main/data/ventricles.json` 會隨更新改變；`.../v3/data/ventricles.json` 永遠是第3版。

舊版（v1、v2）的帶日期檔名，也可以用對應標籤的網址讀到。

## 座標系（三個資料檔相同）

- 單位：mm
- x：正值 = 病人右側
- y：正值 = 上
- z：正值 = 後（前方是負 z）
- 頭位：自然頭位（法蘭克福平面水平）
- 參考點：視丘間黏合（第三腦室「鳥眼」），座標在每個檔案的 `frame.reference_point`

three.js 預設 y 向上，可直接放進場景；正面視角時相機放在 -z 方向，病人右側在畫面左邊。

## mesh 怎麼用

`mesh.v` 與 `mesh.f` 都是攤平的一維陣列。`mesh.v` 每 3 個整數一組，乘上 `mesh.scale`（0.1）就是 mm 座標；`mesh.f` 每 3 個一組是三角形的頂點索引。

```js
function meshGeo(m){const g=new THREE.BufferGeometry();
 g.setAttribute('position',new THREE.Float32BufferAttribute(m.v.map(x=>x*m.scale),3));
 g.setIndex(m.f);g.computeVertexNormals();return g}
```

完整的載入與畫法見 `template.html`。

## 怎麼做出來的

- 纖維束：取自示意重繪曲線，依弧長等距取 12 點；走向參考 HCP-1065 族群平均纖維束圖譜（Yeh 2022），不含原始 `.trk`／`.nii` 資料。已用 9 個 Allen 腦幹構造配準到腦室座標系（繞左右軸約 12°，平均誤差約 0.3 mm）。
- 腦室：Allen Human Reference Atlas 3D 2020（Ding et al., 2016, CC BY 4.0），網格已簡化。
- 下視丘核：Neudorfer et al. 2020 下視丘圖譜（CC BY 4.0）；`inferred: true` 表示邊界含推估。

## 引用與授權

使用時請註明：Allen Human Reference Atlas 3D 2020（Ding et al., 2016）、Neudorfer et al. 2020（皆 CC BY 4.0）；纖維束走向參考 HCP-1065（Yeh 2022）。
