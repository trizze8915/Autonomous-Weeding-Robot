# ROS 自動除草機器人

基於 **ROS** 與 **深度學習** 的自動除草機器人。機器人用光達建立地圖並自動導航，再用前方鏡頭辨識雜草與玉米，找到雜草後移動到旁邊進行去除。

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![ROS](https://img.shields.io/badge/ROS-22314E?logo=ros&logoColor=white)

- 使用語言：C++ / Python
- 開發環境：Ubuntu 18.04、ROS、TensorFlow
- 硬體：ROSKY 自走車（Neuron Pi 主控板）、YDLIDAR X4 光達、USB 鏡頭

<p align="center">
  <img src="fig/Rosky.png" height="220">
  <img src="images/detection.jpeg" height="220">
  <img src="images/navigation.png" height="220">
</p>

---

## 專案介紹

台灣農業人口高齡化，除草又是簡單、重複性高的工作，很適合交給機器處理。本專題希望做出一台可以在農地自主運作的除草機器人，主要分成兩大部分：

| 部分 | 內容 |
|---|---|
| ROS 導航系統 | 用 LIDAR 掃描環境建立地圖，讓機器人自動導航到指定地點 |
| 雜草辨識模型 | 用深度學習模型辨識畫面中的雜草與玉米 |

## 功能

- **地圖建置**：使用 Gmapping（SLAM）搭配 YDLIDAR X4 掃描環境，產生 2D 地圖。
- **自動導航**：使用 ROS Navigation stack。global_planner 規劃整體路徑，local_planner（TEB / DWA）處理臨時障礙物，AMCL 負責定位。
- **雜草與玉米辨識**
  - 在桃園龍潭的玉米田實地拍攝，自行標記資料集，共 8 類雜草加 2 類玉米、約 16,000 張圖片。
  - 使用 **SSD_ResNet50** 模型訓練，IoU 0.5 時 mAP 達 **0.95 以上**。
- **邊緣裝置部署**：把模型移植到 Neuron Pi，並用 **OpenVINO** 進行模型最佳化。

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

## 成果

| 項目 | 結果 |
|---|---|
| 辨識模型 | Loss < 0.2，mAP@0.5 > 0.95，各類別辨識率 > 0.8 |
| 地圖建置 | 完成室內環境的 2D 地圖建置 |
| 自動導航 | 可以從起點自動導航到指定終點 |

## 目前限制與未來方向

- **避障**：TEB 和 DWA 目前還沒辦法即時閃避臨時出現的障礙物，需要再針對 ROSKY 的硬體調整參數。
- **即時辨識**：Neuron Pi 運算能力有限，辨識一張圖約需 30 秒，還沒達到即時。
- **除草裝置**：規劃在車體兩側加裝直流馬達，辨識到雜草後記錄位置，導航過去再啟動除草。

## 詳細報告

完整的實作過程、資料集製作與實驗結果請參考 [專題報告.pdf](專題報告.pdf)。
