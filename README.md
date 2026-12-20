# 大腦零件參考座標 JSON｜Brain parts reference coordinates

第4版（2026-12-21）・王程遠 Cheng Yuan

給 3D 動畫、說動畫與 Gemini 技能讀取的輕量座標檔。所有資料檔共用同一個座標系，可以直接疊在一起用；每個零件只出現在一個檔案中，全部載入也不會重複。

## 檔案（固定檔名）

| 檔案 | 內容 |
|---|---|
| `data/tracts.json` | 18 條纖維束（9 種 × 左右），每條 12 個地標點，附管徑半徑與所屬段落 |
| `data/ventricles.json` | 腦室系統 14 部分：三角網格 mesh、重心、外框、體積、表面取樣點；另附 42 個參考點 |
| `data/hypothalamus.json` | 28 個下視丘核：三角網格 mesh、重心、外框、雷射筆指向點、男女體積、功能說明 |
| `data/thalamus.json` | 47 個零件：視丘各核群（前、內側、板內、外側背層與腹層、膝狀體、網狀核）、上視丘（韁核、松果體）、底視丘（未定帶四段、Forel H1/H2） |
| `data/basal_ganglia.json` | 22 個零件：尾核（頭體尾）、殼核、依核、蒼白球內外節、視丘下核、黑質，另附屏狀核 |
| `data/limbic.json` | 61 個零件：杏仁核各核、海馬（頭體尾）、穹窿、乳頭視丘束、中隔、基底前腦、終紋床核、扣帶回與海馬旁回等邊緣皮質、島葉 |
| `data/brainstem.json` | 30 個零件（中腦、橋腦、延腦、小腦腳、小腦深部核與小腦皮質）＋ 25 個單點小核（藍斑核、縫核、孤束核、迷走神經背核、RVLM 等） |
| `template.html` | 範本頁：正確的載入方式與畫法 |
| `CHANGELOG.md` | 每一版改了什麼 |
| `index.json` | 檔案清單 |

## 兩種網址：最新版與固定版

檔名永遠不變；版本由 GitHub 的標籤（tag）保存。

| 用途 | 網址開頭 |
|---|---|
| 最新版（製作中的頁面、Gemini 技能） | `https://raw.githubusercontent.com/ayuan1973/brain-atlas-json/main/` |
| 固定版（已完成的教學動畫，永遠不變） | `https://raw.githubusercontent.com/ayuan1973/brain-atlas-json/v4/` |

例：`.../main/data/ventricles.json` 會隨更新改變；`.../v4/data/ventricles.json` 永遠是第4版。

舊版（v1、v2、v3）也可以用對應標籤的網址讀到。

## 新檔案的共同格式（thalamus、basal_ganglia、limbic、brainstem）

`groups[]` 列出分群；`parts[]` 每個零件有 `id`、`abbr`、`side`、`group`、`zh`、`en`、`color`、`centroid`、`bbox_min`、`bbox_max`、`pointer_xyz`（雷射筆指向點）、`volume_mm3`、`inferred`（true＝邊界為推估）、`source`、`function_zh`／`function_en`（功能）、部分有 `clinical_zh`／`clinical_en`（臨床與藥物），以及 `mesh`。

`brainstem.json` 另有 `points[]`：圖譜沒有形狀的腦幹小核，只給位置 `xyz`；`evidence` 標「文獻座標」或「示意」，`mirrored: true` 表示由對側鏡射而來。

## 座標系（所有資料檔相同）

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
- 第4版的視丘、基底核、邊緣系統、腦幹：取自「我在第三腦室：大腦零件組裝」第47版的零件（Allen 2020；黑質、紅核、視丘下核、未定帶、終紋床核為 Neudorfer 2020）。

## 引用與授權

使用時請註明：Allen Human Reference Atlas 3D 2020（Ding et al., 2016）、Neudorfer et al. 2020（皆 CC BY 4.0）；纖維束走向參考 HCP-1065（Yeh 2022）。
