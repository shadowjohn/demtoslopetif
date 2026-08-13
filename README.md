# demtoslopetif

將臺灣 20 公尺 DEM（數值高程模型）轉為坡度百分比與彩色坡度 GeoTIFF 的小工具。

## 適合做什麼

- 在 Cesium、QGIS 或網站地圖上疊加地形坡度視覺圖。
- 事前判讀地勢較平緩、較陡峭的區域，作為登山、地圖呈現或概念展示的輔助資料。
- 產出透明背景的坡度圖，方便與影像、行政界線或其他地圖圖層疊加。

## 不適合做什麼

- 不可單獨作為淹水範圍、水流模擬或倒水效果的高程依據；這些用途應使用原始 DEM／Cesium Terrain 的高程值。
- 不可作為工程設計、建築安全、坡地開發、災害判定或法律決策依據。輸入解析度為 20 公尺，且成果沒有現地驗證。
- 不可在未確認原始 DEM 授權前重散布或商業使用資料與衍生成果。

## 資料與版本控制

本機資料集使用 TWD97 / TM2 zone 121（EPSG:3826）與 20 公尺網格；NoData 值為 `-32767`。

DEM 原檔與產出 raster 合計約 2.7 GB，超過一般 GitHub repository 適用範圍，而且本目錄沒有保留原始資料的授權資訊。因此 Git 只追蹤轉檔程式和色表，不追蹤下列檔案：

- `不分幅_全台及澎湖DEM/` 下的 DEM、world file 與 metadata
- `slope_20m_color*.png`

使用前請自行取得有合法使用權的 DEM，並保留來源、授權條款與取得日期。

## 需求

- PHP CLI，且啟用 GD extension
- GDAL：`gdaldem`、`gdalinfo`、`gdal_translate`
- 足夠的暫存空間與記憶體；完整全台資料處理會產生多個數百 MB 的中間檔

## 使用方式

1. 將具授權的來源 DEM 放到：

   ```text
   不分幅_全台及澎湖DEM/dem_20m.tif
   ```

2. 在本目錄執行：

   ```bash
   php dem_to_slope_tif.php
   ```

3. 產出：

   - `不分幅_全台及澎湖DEM/dem_20m_percent.tif`：坡度百分比中間檔
   - `slope_20m_color.png`：套色後的原始 PNG
   - `slope_20m_color_clean.png`：海域透明化後 PNG
   - `不分幅_全台及澎湖DEM/dem_20m_finial.tif`：最終 RGBA GeoTIFF

> 注意：執行會覆寫同名中間檔與成果檔。

## 色階

| 坡度百分比 | 顏色 |
| --- | --- |
| 0–5 | 綠色 |
| 5–15 | 淺綠 |
| 15–30 | 黃綠 |
| 30–40 | 淡黃 |
| 40–55 | 橙色 |
| 55–100 | 紅色 |

色表由 [`slope_colors.txt`](slope_colors.txt) 定義；程式執行時也會以同一組規則覆寫它。
