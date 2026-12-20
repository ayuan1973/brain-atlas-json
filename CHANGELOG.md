# 更新紀錄

每一版都有對應的 GitHub 標籤（tag），可用 `https://raw.githubusercontent.com/ayuan1973/brain-atlas-json/<標籤>/<檔名>` 讀到當時的檔案。

## v4｜2026-12-21

- 新增 `data/thalamus.json`（視丘各核、上視丘、底視丘，47 個零件）。
- 新增 `data/basal_ganglia.json`（紋狀體、蒼白球、視丘下核、黑質、屏狀核，22 個零件）。
- 新增 `data/limbic.json`（杏仁核、海馬、穹窿、中隔、基底前腦、終紋床核、邊緣皮質、島葉，61 個零件）。
- 新增 `data/brainstem.json`（中腦、橋腦、延腦、小腦腳、小腦，30 個零件；另 25 個單點小核）。
- 範本頁 `template.html` 改為載入全部 7 個資料檔，各有顯示開關。
- 原有三個檔（tracts、ventricles、hypothalamus）內容不變。

## v3｜2026-12-21

- 改為固定檔名：`data/tracts.json`、`data/ventricles.json`、`data/hypothalamus.json`、`template.html`。
- 新增本更新紀錄。
- 資料內容與 v2 相同。

## v2｜2026-12-21

- 腦室與下視丘核加入簡化三角網格 `mesh`，可畫成實體表面。
- 新增範本頁 `template_brain_atlas_2026-12-21_v2.html`。
- 檔名：`ventricles_reference_2026-12-21_v2.json`、`hypothalamus_nuclei_2026-12-21_v2.json`；纖維束沿用 v1。

## v1｜2026-12-21

- 首版：纖維束 18 條（每條 12 地標點）、腦室 14 部分（重心、外框、表面點）、下視丘核 28 個（重心、外框、功能說明）。
- 檔名：`tracts_landmarks_2026-12-21_v1.json`、`ventricles_reference_2026-12-21_v1.json`、`hypothalamus_nuclei_2026-12-21_v1.json`。
