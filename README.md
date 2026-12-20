# 大腦零件參考座標 JSON｜Brain parts reference coordinates

第2版（2026-12-21）・王程遠 Cheng Yuan

給 3D 動畫、說動畫與 Gemini「動畫師」讀取的輕量座標檔。三個檔案共用同一個座標系，可以直接疊在一起使用。

## 檔案

| 檔案 | 內容 |
|---|---|
| `tracts_landmarks_2026-12-21_v1.json` | 18 條纖維束（9 種 × 左右），每條 12 個地標點，附管徑半徑與所屬段落（放射冠、內囊、大腦腳……） |
| `ventricles_reference_2026-12-21_v2.json` | 腦室系統 14 個部分（第三腦室、側腦室各角、導水管、第四腦室、中央管）：重心、外框、體積、約 160 個表面點、**三角網格 mesh（畫實體表面用）**；另附 42 個參考點（視交叉、漏斗、室間孔、藍斑核等） |
| `hypothalamus_nuclei_2026-12-21_v2.json` | 28 個下視丘核（14 種 × 左右）：**三角網格 mesh**、重心、外框、雷射筆指向點、男女體積、功能說明（中英） |
| `template_brain_atlas_2026-12-21_v2.html` | 範本頁：示範正確載入與好看的畫法 |
| `index.json` | 檔案清單（latest＝最新版） |

第1版的腦室與下視丘檔沒有 mesh，保留但不建議再用。

## 座標系（三個檔案相同）

- 單位：mm
- x：正值 = 病人右側
- y：正值 = 上
- z：正值 = 後（前方是負 z）
- 頭位：自然頭位（法蘭克福平面水平）
- 參考點：視丘間黏合（第三腦室「鳥眼」），座標寫在每個檔案的 `frame.reference_point`

three.js 預設 y 向上，可直接放進場景。

## 怎麼做出來的

- 纖維束：取自已發佈的示意重繪曲線，依弧長等距重取 12 點。走向參考 HCP-1065 族群平均纖維束圖譜（Yeh 2022），但這裡不含原始 `.trk`／`.nii` 資料，也不是原始纖維線。纖維束原本在 MNI 方向的座標，已用 9 個 Allen 腦幹構造配準到腦室座標系（繞左右軸約 12°，平均誤差約 0.3 mm）。
- 腦室：Allen Human Reference Atlas 3D 2020（Ding et al., 2016, CC BY 4.0）。
- 下視丘核：Neudorfer et al. 2020 下視丘圖譜（CC BY 4.0）；`inferred: true` 表示邊界含推估。

## 引用與授權

使用時請註明：Allen Human Reference Atlas 3D 2020（Ding et al., 2016）、Neudorfer et al. 2020（皆 CC BY 4.0）；纖維束走向參考 HCP-1065（Yeh 2022）。

## mesh 怎麼用

`mesh.v` 是整數，乘上 `mesh.scale`（0.1）就是 mm 座標，每 3 個一組；`mesh.f` 每 3 個一組是三角形的頂點索引。

```js
function meshGeo(m){const g=new THREE.BufferGeometry();
 g.setAttribute('position',new THREE.Float32BufferAttribute(m.v.map(x=>x*m.scale),3));
 g.setIndex(m.f);g.computeVertexNormals();return g}
```

## 讀取範例

```js
const BASE = 'https://raw.githubusercontent.com/<你的帳號>/brain-atlas-json/main/';
const tracts = await (await fetch(BASE + 'tracts_landmarks_2026-12-21_v1.json')).json();
for (const t of tracts.tracts) {
  const pts = t.landmarks.map(l => new THREE.Vector3(...l.xyz));
  const curve = new THREE.CatmullRomCurve3(pts);
  scene.add(new THREE.Mesh(new THREE.TubeGeometry(curve, 64, 1.5, 8),
    new THREE.MeshPhongMaterial({ color: t.color })));
}
```
