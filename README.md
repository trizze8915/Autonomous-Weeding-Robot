# ROS 自動除草機器人

基於 **ROS** 與 **深度學習** 的自動除草機器人。機器人用光達建立地圖並自動導航，同時用前方鏡頭辨識雜草與玉米；最終目標是辨識到雜草後，自動移動到雜草旁將其去除。

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![ROS](https://img.shields.io/badge/ROS-22314E?logo=ros&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)

- 使用語言：C++ / Python
- 開發環境：Ubuntu 18.04、ROS、TensorFlow、OpenVINO
- 硬體：ROSKY 自走車（Neuron Pi 主控板）、YDLIDAR X4 光達、USB 鏡頭

<p align="center">
  <img src="fig/Rosky.png" height="220">
</p>
<p align="center"><em>ROSKY 自走車　</em></p>

---

## 專案介紹

台灣農業就業人口有八成以上是中高齡，年輕勞動力流失。除草是簡單、重複性高的工作，很適合交給機器處理，也能減少除草劑對環境的影響。

本專題的目標是做出一台可以在農地自主運作的除草機器人，主要分成兩大部分：

| 部分 | 內容 |
|---|---|
| ROS 導航系統 | 用 LIDAR 掃描環境建立地圖，讓機器人自動導航到指定地點 |
| 雜草辨識模型 | 用自建資料集訓練深度學習模型，辨識畫面中的雜草與玉米 |

## 系統架構

```
            ┌───────────────┐
            │  YDLIDAR X4   │
            └──────┬────────┘
                   │ LaserScan
     ┌─────────────┼──────────────┐
     ▼             ▼              ▼
┌──────────┐ ┌───────────┐ ┌──────────────┐
│ Gmapping │ │   AMCL    │ │  Navigation  │
│  建立地圖 │ │  車體定位  │ │ 路徑規劃／避障 │
└──────────┘ └───────────┘ └──────┬───────┘
                                  │ cmd_vel
┌──────────┐   ┌──────────────┐   ▼
│  Camera  │──▶│ SSD_ResNet50 │  ROSKY 自走車
└──────────┘   │ 雜草／玉米辨識 │
               └──────────────┘
```

各功能拆成獨立的 ROS node，彼此透過 Topic 交換資料。

---

## 1. ROS 地圖建置與自動導航

### 地圖建置（Gmapping）

- 使用 **Gmapping（SLAM）** 搭配 YDLIDAR X4 掃描環境，產生 2D 地圖，地圖存成 `.pgm` 和 `.yaml` 檔
- LIDAR 資料經過 **rf2o_odometry** 計算車體在地圖上的位置
- 用鍵盤操控 ROSKY 移動，同時在 **Rviz** 上確認掃描狀況
- 實作時調整了 YDLIDAR X4 驅動的參數：Baudrate 改為 128000，並修正 `time_increment` 與 `scan_increment` 的時間單位，LaserScan 資料才能正確傳出

<p align="center">
  <img src="fig/gmapping.png" height="220">
  <img src="fig/gmapping_2.png" height="220">
</p>
<p align="center"><em>左：Gmapping的即時資訊	   右：Gmapping的掃描地圖(Rviz)　</em></p>


### 自動導航（Navigation）

- **global_planner**：依照建好的地圖（global costmap）規劃從起點到終點的整體路徑
- **local_planner**：依照 LIDAR 即時掃描的資訊（local costmap）微調路徑、閃避臨時障礙物，測試了 **TEB** 和 **DWA** 兩種演算法
- **AMCL**：用粒子濾波定位車體目前的位置

<p align="center">
  <img src="fig/Navagation.png" height="440">
</p>
<p align="center"><em>Rviz 顯示Navigation 的路徑規劃( 淡綠色的線 )</em></p>


## 2. 雜草與玉米辨識模型

### 資料集製作

網路上沒有適合的資料集，所以我們在**桃園龍崗的玉米田**實地拍攝，自建資料集：

- 從 2 月到 8 月，大約每個月拍攝一次，記錄玉米從幼苗到成熟的不同生長階段
- 依照辨識結果反覆調整拍攝方式：區分單株和多株、平視和俯視，拍攝高度配合車體不超過 15 公分
- 使用 **LabelImg** 標記，只框選畫面中最明顯的植株，方便模型收斂
- 圖片從 3024×4032 縮小到 378×504，再用水平翻轉擴充資料
- 最終資料集：**8 類雜草 + 2 類玉米，共約 16,000 張**，轉成 TFRecord 格式訓練

### 模型訓練

- 使用 **SSD_ResNet50**：以 ResNet50 提取特徵，再用 SSD 的多尺度特徵圖偵測不同大小的物件
- 在本地 GPU 訓練超過 80 個 epoch

| 指標 | 結果 |
|---|---|
| Loss | < 0.2 |
| mAP（IoU = 0.5） | > 0.95 |
| mAP（大型物件） | 約 0.7 |
| 各類別辨識率（混淆矩陣） | > 0.8 |

<p align="center">
  <img src="fig/detect.jpg" height="330">
  <img src="fig/detect2.jpg" height="330">
</p>
<p align="center"><em>左：作物(玉米)辨識結果	   右：雜草辨識結果　</em></p>

## 3. 邊緣裝置部署

- 把模型移植到 ROSKY 的 **Neuron Pi** 主控板，搭配鏡頭進行辨識
- Neuron Pi 運算能力有限，辨識一張約 30 秒，CPU 使用率滿載
- 使用 **OpenVINO Model Optimizer** 把 TensorFlow 模型轉成 IR 格式（`.xml` + `.bin`），進行壓縮與加速

---

## 目前限制與未來方向

- **避障**：TEB 和 DWA 目前還沒辦法即時閃避臨時出現的障礙物，需要再針對 ROSKY 的硬體調整參數
- **即時辨識**：Neuron Pi 上還沒達到即時辨識，需要持續最佳化模型
- **除草裝置**：規劃在車體兩側加裝 3V–6V 直流馬達，辨識到雜草後記錄位置，透過自動導航移動過去再啟動除草
- **資料集**：持續增加不同角度與新的雜草品種，提升實地辨識能力

## 詳細報告

完整的實作過程、資料集製作與實驗結果請參考 [專題報告.pdf](專題報告.pdf)。

---

<sub>大學專題｜指導老師：朱守禮 教授｜組員：李聿晨、游子諭、劉宇廷</sub>
