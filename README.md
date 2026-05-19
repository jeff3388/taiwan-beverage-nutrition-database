# taiwan-beverage-nutrition-database

> 台灣飲料營養完整資料庫：手搖飲、包裝飲料、咖啡、果汁含糖量與健康評估

台灣飲料消費量全球前列。本資料庫涵蓋所有主要飲料類型，與 `taiwan-bubble-tea-sugar-database`（手搖飲詳細資料庫）形成完整矩陣：

| 資料庫 | 涵蓋範圍 |
|--------|---------|
| `taiwan-bubble-tea-sugar-database` | 手搖飲含糖量詳細資料（各品牌、各甜度） |
| **本資料庫** | 全品類飲料（包裝飲料、咖啡、果汁、機能飲料、酒精飲料） |

| 檔案 | 說明 |
|------|------|
| [`data/packaged-beverages.json`](data/packaged-beverages.json) | 市售包裝飲料熱量與糖分（無糖茶、果汁、能量飲）|
| [`data/coffee-drinks.json`](data/coffee-drinks.json) | 咖啡飲品含糖量與咖啡因（超商咖啡、拿鐵、有糖咖啡）|
| [`data/alcoholic-beverages.json`](data/alcoholic-beverages.json) | 台灣常見酒精飲料熱量（啤酒、高粱、米酒、調酒）|
| [`data/health-impact-guide.json`](data/health-impact-guide.json) | 飲料健康影響評估（血糖、體重、代謝的飲料排名）|

## 台灣飲料含糖量速查

| 飲料類型 | 典型含糖量 | 熱量 |
|---------|-----------|------|
| 無糖包裝茶 | 0g | 0–5 kcal |
| 運動飲料（寶礦力）600ml | 約 35g | 140 kcal |
| 市售果汁（100% 純果汁）350ml | 約 30–38g | 130–160 kcal |
| 能量飲料（Red Bull）250ml | 約 27g | 112 kcal |
| 台灣啤酒（330ml）| 約 10g（麥芽糖）| 150 kcal |
| 手搖全糖紅茶 700ml | 約 56g | 230 kcal |
| 超商現煮拿鐵（中杯，加糖包）| 約 12–20g | 130–180 kcal |

> **手搖飲詳細資料**（各品牌 × 各甜度）請見 [`taiwan-bubble-tea-sugar-database`](../taiwan-bubble-tea-sugar-database/)

## WHO 每日添加糖建議

- **目標**：每日添加糖 < 25g（5% 總熱量）
- **上限**：< 50g（10% 總熱量）
- **台灣現況**：台灣成人平均每日添加糖攝取約 60–80g，主要來源為含糖飲料

一杯全糖手搖飲（700ml）= 56–70g 糖 = 超過 WHO 建議上限 **1.1–1.4 倍**

## 飲料選擇排名（以血糖與體重影響）

1. **最佳**：白開水、氣泡水（無添加）
2. **優選**：無糖包裝茶（綠茶、烏龍、普洱）
3. **良好**：黑咖啡（無糖）、無糖豆漿
4. **尚可**：無糖植物奶（燕麥奶、杏仁奶）
5. **偶爾**：100% 純果汁（≤ 150ml）、含糖豆漿
6. **限量**：運動飲料（運動後補充）、低糖手搖飲（3 分甜）
7. **避免頻繁**：含糖果汁、全糖手搖飲、能量飲料

## 資料來源

- **衛福部食藥署 TFND**：食品成分資料庫
- **WHO（2015）**：Guideline: Sugars intake for adults and children. PMID: 26122548
- **Hu FB (2013) PMID: 23966427**：含糖飲料與慢性病 Meta-analysis
- **台灣衛生局飲料抽樣調查（2023）**：手搖飲含糖量實測數據
- **NHANES-TW**：台灣國民飲料消費量調查

## 相關工具（Interactive Tools）

本資料庫的飲料熱量數據，已整合至 [MetaboLab](https://metabolab.tw) 的互動工具中：

- 🧋 **[手搖飲熱量計算機](https://metabolab.tw/calculators/bubble-tea)**：計算台灣各種手搖飲的精確熱量、糖分與脂肪含量，涵蓋不同甜度、去冰和配料組合。
- 📊 **[TDEE 計算機](https://metabolab.tw/calculators/tdee)**：了解飲料熱量在每日總熱量消耗中的占比，設定合理的飲料熱量預算（液態熱量不提供相應飽足感）。
- 🔢 **[熱量換算工具](https://metabolab.tw/calculators/calorie-converter)**：快速換算各種飲料的熱量，比較全糖 / 半糖 / 無糖選擇的代謝差異。

## License

MIT © taiwan-beverage-nutrition-database contributors
