請幫我為 ENPM673 Project 3 實作一個 **以單一 Jupyter Notebook 為主** 的 panorama stitching 作業。

最終交付形式請以：
- `project3_panorama.ipynb`
為唯一主要檔案。

我的要求不是做成工程化 Python 專案，也不是拆很多 .py 模組。  
我希望 **幾乎所有程式碼都直接寫在 notebook 裡面**，最多只是把一些 reusable function 放在前面幾個 code cells 裡，後面主流程直接呼叫這些 function。

====================
1. 作業目標
====================

我要用我自己拍的 4 張影像做 panorama stitching。  
需要完成兩條 pipeline：

A. OpenCV-based stitching pipeline
- 可以使用 OpenCV 內建 stitching 功能

B. Custom stitching pipeline
- 不可使用 cv2.Stitcher
- 不可使用任何直接完成 stitching 的黑箱函式
- 必須自己完成：
  - feature extraction
  - feature matching
  - RANSAC filtering
  - homography estimation
  - image warping
  - panorama composition
  - feathering blending

最後還要比較兩條 pipeline 的：
- visual quality
- alignment accuracy
- artifacts
- computational efficiency
- strengths and limitations

====================
2. Notebook 形式要求
====================

請把整份作業設計成一個可以直接 Run All 的 notebook：
- `project3_panorama.ipynb`

不要把主要邏輯拆去外部 `src/` 檔案。  
不要做成大型 class-based 專案。  
不要過度工程化。

我希望 notebook 結構像這樣：

1. Title / brief overview
2. Imports
3. Environment / path setup
4. Configuration
5. Load and preview images
6. Optional preprocessing / crop preview
7. Pipeline 1: OpenCV stitching
8. Pipeline 2: Custom stitching
   - helper functions
   - feature extraction
   - pairwise matching
   - RANSAC homography
   - global transform construction
   - warping
   - feathering blending
9. Final comparison
10. Save outputs

Notebook 中：
- 每個大段落都要有 markdown 說明
- 重要圖像結果要直接顯示在 notebook 裡
- 中間結果也要能顯示，方便我截圖寫報告
- code cell 可以分段清楚，但不要碎到太誇張
- function blocks 可以集中放在前面或每個段落前面

====================
3. 環境管理要求
====================

我用 `uv` 管理環境。

請交付：
- `project3_panorama.ipynb`
- `pyproject.toml`
- `uv.lock`
- `README.md`

不要只給 requirements.txt。

README 中請寫清楚：
- `uv sync`
- `uv run jupyter lab`
或
- `uv run jupyter notebook`

並讓 notebook 可以在 uv 管理的環境中直接執行。

====================
4. 影像條件與設計考量
====================

我的照片特性如下：
- 戶外遠景
- 遠方有辦公大樓、樹線、天空
- 上方有大片深色屋簷
- 下方有欄杆、花圃、灌木、燈柱
- 疑似隔著玻璃拍攝，有反光
- 最後一張右側有較近的建築

因此請在 notebook 中考慮：
- 可選 preprocessing crop
- 可選 resize
- consecutive image matching
- 使用中間影像作為 reference frame
- 清楚的 debug 輸出

====================
5. Pipeline 1: OpenCV stitching
====================

請在 notebook 中做一段 OpenCV pipeline：
- 讀取影像
- 可先做 resize / crop
- 使用 OpenCV 內建 stitching
- 顯示 panorama
- 儲存到 output 資料夾
- 若失敗，顯示清楚訊息

====================
6. Pipeline 2: Custom stitching
====================

請在 notebook 中完整實作 custom pipeline。

6.1 Preprocessing
- 讀取影像
- 保持輸入順序
- resize 到合理大小，例如 max dimension = 1600
- 支援 crop top / crop bottom ratio
- 顯示 crop 前後對照

6.2 Feature extraction
- 預設使用 SIFT
- 也可以保留 ORB 作為備選
- 顯示每張圖的 keypoints
- 印出 keypoint 數量

請在 markdown 中簡短說明為何預設選 SIFT：
- 建築線條 + 樹木紋理
- 亮度差異較大
- 對這類場景通常比 ORB 更穩

6.3 Pairwise feature matching
- 只做 consecutive pairs：
  - img1-img2
  - img2-img3
  - img3-img4
- 使用 KNN matching
- 使用 Lowe ratio test
- 顯示每對 match visualization
- 印出 raw matches 與 filtered matches 數量

6.4 RANSAC homography
- 使用 cv2.findHomography with RANSAC
- 顯示 / 印出：
  - homography matrix
  - inlier count
  - inlier ratio
- 若 inliers 太少，給 warning

6.5 Global transforms
- 不要全部往第一張疊
- 請選中間影像當 reference
- 將左右影像透過 homography chain 映射到 reference
- 請在 notebook markdown 中清楚解釋 homography 方向，避免混亂

6.6 Canvas estimation
- 先投影每張圖的四角
- 決定 panorama canvas 邊界
- 若有負座標，加入 translation matrix

6.7 Warping
- 用 cv2.warpPerspective warp 每張影像
- 同時 warp binary mask
- 顯示部分 warped 結果

6.8 Feathering blending
- 不能只 overwrite
- 對每張 warped mask 做 distance transform
- 用 distance transform 當 blending weights
- 重疊區域做 normalized weighted averaging
- 顯示最終 blended panorama

6.9 Auto-crop
- 對最後 panorama 做簡單去黑邊
- 保留 uncropped 和 cropped 結果都可以

====================
7. 輸出要求
====================

請讓 notebook 執行後可以輸出：
- `data/output/opencv_panorama.jpg`
- `data/output/custom_panorama.jpg`

也請輸出中間結果：
- `data/output/matches/`
- `data/output/warped/`
- `data/output/debug/`

Notebook 內也要直接顯示：
- input images
- cropped images
- keypoints
- matches
- warped images
- final panoramas

====================
8. 程式風格要求
====================

- 以 notebook 為中心
- 不要拆很多外部檔案
- 可以在 notebook 中用幾個 function cells 幫助整理
- 保持簡單、清楚、像學生作業
- 不要過度抽象化
- 不要做很多 class
- 每一段都要容易讀懂
- 重要步驟加註解
- debug 訊息要清楚

====================
9. README 要求
====================

README 請簡單清楚說明：
- 專案目的
- 如何用 uv 建環境
- 如何啟動 notebook
- notebook 結構
- OpenCV pipeline 與 custom pipeline 的差異
- 為何選 SIFT
- 已知限制：
  - 近景可能造成 parallax
  - 玻璃反光可能影響 matching
  - 天空特徵不足
  - 屋簷與欄杆可能干擾

====================
10. 最重要提醒
====================

請不要把這份作業做成「像正式軟體專案」那樣。
我要的是：
- 一份乾淨、可直接展示、可直接交作業的 notebook
- 所有主要程式碼都在 `project3_panorama.ipynb`
- 最多只是在 notebook 內分幾個 function blocks
- 助教打開 notebook 就可以直接理解整個流程