# 3DExhibit

Yijia GLB 模型展廳／獨立模型庫。

## 使用

- 線上：GitHub Pages（數字鍵 `1`–`9` 切換槽位；「開啟體驗」啟用人臉環繞，體驗同 Homepage）
- 本機開發：`APP/3DExhibit/261208_3DExhibit.html`

## 上傳模型

1. 把 `.glb` 放到 `GLB/`（建議 `01.glb` … `09.glb`）
2. 編輯 `manifest.json` 對應槽位：

```json
"1": { "file": "GLB/01.glb", "name": "展品 01" }
```

3. commit／push 後，展廳會從本庫讀取。

## 遠端覆寫

展廳可用 `?lib=https://cdn.jsdelivr.net/gh/YijiaMango/3DExhibit@main/` 指定庫根路徑。
