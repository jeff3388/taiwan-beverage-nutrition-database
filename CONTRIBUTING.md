# Contributing to taiwan-beverage-nutrition-database

## 本資料庫與 taiwan-bubble-tea-sugar-database 的分工

| 資料庫 | 範圍 |
|--------|------|
| `taiwan-bubble-tea-sugar-database` | 手搖飲詳細資料（各品牌 × 各甜度 × 各規格） |
| **本資料庫** | 全品類飲料（包裝飲料、咖啡、酒精、機能飲料） |

請確認貢獻的內容不重複覆蓋 `taiwan-bubble-tea-sugar-database` 已涵蓋的手搖飲細節。

## 接受的貢獻

- 台灣市售飲料類別的營養範圍更新（需附 TFND 或官方來源）
- 飲料健康影響的新 Meta-analysis（需附 PMID）
- 台灣特有飲料類型（如米漿、杏仁茶）的補充
- 酒精代謝機制的研究更新

## 不接受的貢獻

- 特定飲料品牌的精確數值（商品頻繁更新，且有廣告嫌疑）
- 特定品牌的排名或推薦
- 宣稱某飲料可「排毒」、「燃脂」的未驗證聲明
- 商業推廣內容

## 資料格式

飲料類別資料需包含：
- 含糖量（g/份）
- 熱量（kcal/份）
- 適用人群與注意事項
- `taiwan_context`（台灣在地說明）

---

本資料庫以公共衛生教育為目的，不構成醫療建議。
