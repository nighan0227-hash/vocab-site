# 單字與片語網站

## 上傳到 GitHub Pages
1. 在 github.com 建立 repo（名稱 `vocab-site`，設為 Public）。
2. 解壓縮 zip，把所有檔案拖進 repo 的 Upload files，按 Commit changes。
3. Settings → Pages → Source 選 Deploy from a branch，Branch 選 main、/(root)，Save。
4. 幾分鐘後會出現網址，手機與電腦都用同一個網址開啟。

## 新增單元
1. 在 `data/` 新增一個 JSON 檔，例如 `l02.json`，格式如下：

```json
{
  "title": "第二課 ……",
  "items": [
    { "kind": "word", "en": "abundant", "pos": "adj.", "ipa": "/əˈbʌndənt/", "zh": "豐富的；充裕的" },
    { "kind": "phrase", "en": "make up one's mind", "zh": "下定決心" }
  ]
}
```

2. 在 `data/units.json` 加上一行，`type` 填 `課本` 或 `雜誌`：

```json
{ "title": "第二課 ……", "type": "課本", "file": "l02.json" }
```

`kind` 為 `word` 的會顯示在「單字」，`phrase` 的顯示在「片語」。`pos`、`ipa` 沒有的話可以省略。

## 設定快譯通連結
打開 `index.html`，找到 `dictUrl`，把快譯通查詢網址填入，單字位置用 `{word}` 代替。例如：

`dictUrl: "https://快譯通網址/search?q={word}"`

## 注意
- 發音使用 Google 翻譯的音檔，屬非官方端點，可能失效。
- 直接用瀏覽器打開 `index.html` 無法讀取單元，必須放到網路上（GitHub Pages）才能運作。
