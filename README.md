# 暖暖包氧化反應實驗模擬系統 (Hand-Warmer-Simulator)

> **探索食鹽水濃度對鐵粉氧化放熱反應的影響**

## 1. 研究動機 (Research Motivation)
本計畫旨在透過數位模擬實驗，觀察食鹽水（NaCl）作為電解質在鐵粉氧化反應中的催化作用。我們希望量化分析不同濃度的食鹽水對升溫速率、峰值溫度及持溫時間的影響，進而找出製作自製暖暖包的最佳配方比例。

## 2. 實驗流程圖 (Experimental Flowchart)
```mermaid
graph TD
    A[開始實驗] --> B[設定控制變因]
    B --> C{調整操縱變因: NaCl 濃度}
    C --> D[啟動模擬反應]
    D --> E[監測溫度變化]
    E --> F{反應是否結束?}
    F -- 否 --> E
    F -- 是 --> G[數據分析與記錄]
    G --> H[結論: 找出最佳濃度]
```

## 3. 核心技術 (Core Technologies)
*   **前端架構**: HTML5, Vanilla CSS (採用現代化 Glow 效果與 Grid 佈局)。
*   **動態邏輯**: JavaScript 負責模擬氧化反應的數學模型。
*   **數據視覺化**: 結合 Canvas API 與 Chart.js 繪製即時溫度曲線。
*   **字體設計**: 使用 Google Fonts (Orbitron, Noto Sans TC) 提升視覺質感。

## 4. 程式碼亮點 (Key Code Snippets)
### 模擬反應核心邏輯
透過經驗公式預測不同濃度下的最高升溫幅度與達峰值時間：

```javascript
// 預測最高溫度 (基於 NaCl 濃度的經驗模型)
function predictMaxTemp(conc, ironMass, initTemp, areaRatio) {
  const ironFactor = ironMass / 10;
  const areaFactor = areaRatio / 50;
  let rise;
  if (conc === 0)       rise = 3;
  else if (conc <= 15)  rise = 3 + (conc/15) * 32; // 15% 為接近最佳點
  else                  rise = 35 - (conc-15) * 0.5; // 過高濃度反而抑制
  
  rise = rise * ironFactor * Math.sqrt(areaFactor);
  return initTemp + Math.max(1, rise);
}
```

## 5. 成果展示 (Results Showcase)
### 系統介面預覽
![系統截圖](螢幕擷取畫面%202026-04-28%20210721.png)

### 實驗數據圖表
![溫度折線圖](暖暖包溫度折線圖.jpg)

## 6. 專案資源與原始碼
*   **模擬系統**: [handwarmer_simulation.html](handwarmer_simulation.html)
*   **學習歷程**: [暖暖包_學習歷程.docx](暖暖包_學習歷程.docx)
*   **GitHub 儲存庫**: [Hand-Warmer-Simulator](https://github.com/jaysu9600-cloud/Hand-Warmer-Simulator)
