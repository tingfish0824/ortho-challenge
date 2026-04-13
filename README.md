# 🦷 矯正知識挑戰測驗

一個純前端的互動式測驗網頁，涵蓋成人矯正、兒童矯正、正顎手術與矯正工具等主題。

## 功能特色

- **18 題知識挑戰** — 涵蓋 5 大矯正主題
- **30 秒計時器** — 環形倒數計時，顏色隨時間變化（綠→橙→紅）
- **超時自動跳題** — 時間到自動揭示正解並記錄
- **即時解析** — 每題作答後顯示詳細解說
- **結果頁面** — 統計答對、答錯、超時題數
- **錯題複習** — 列出所有錯誤與超時題目的完整解析
- **分享功能** — 產生可複製的成績文字，方便分享或自存
- **深色模式** — 自動跟隨系統設定
- **無外部依賴** — 純 HTML + CSS + JS，零套件

## 使用方式

直接用瀏覽器開啟 `index.html` 即可，無需伺服器或任何安裝。

```bash
# Clone 後直接開啟
git clone https://github.com/your-username/orthodontic-quiz.git
cd orthodontic-quiz
open index.html   # macOS
# 或直接雙擊 index.html
```

## GitHub Pages 部署

1. Push 到 GitHub repository
2. 進入 Settings → Pages
3. Source 選擇 `main` branch，資料夾選 `/ (root)`
4. 儲存後即可透過 `https://your-username.github.io/orthodontic-quiz` 存取

## 題目主題

| 主題 | 題數 |
|------|------|
| 成人矯正（缺牙、深咬、開咬、錯咬） | 6 題 |
| 牙齦牙周手術（PAOO、Surgical Exposure、補骨） | 2 題 |
| 正顎手術（適應症、代償性矯正） | 2 題 |
| 維持器 | 1 題 |
| 兒童矯正與口呼吸 | 3 題 |
| 矯正工具（隱適美、牙套臉、骨釘） | 3 題 |
| 成人矯正注意事項 | 1 題 |

## 計時規則

| 時間剩餘 | 顏色 |
|----------|------|
| 21–30 秒 | 綠色 |
| 11–20 秒 | 橙色 |
| 0–10 秒 | 紅色 |

超時未作答會標記為「超時」，並在結果頁面單獨統計。

## 檔案結構

```
orthodontic-quiz/
└── index.html   # 完整應用（單一檔案）
└── README.md
```

## License

MIT
