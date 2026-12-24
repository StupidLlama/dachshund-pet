# AGENTS.md

給在這個 repo 工作的 AI 助手看的規則（Claude Code 透過 `CLAUDE.md` 讀到這份）。
目前進度、下一步和細節在 `HANDOFF.md`，檔案很長：先讀最上面的現況、最下面的「新對話開始時」，再讀目前版本那一節。

## 這個專案

Windows 桌寵臘腸狗（Python＋PySide6），手機端是 PWA，用 Firebase 傳訊息。

- `pet/`：主程式，`pet_window.py` 是主體；`poop_rules.py`、`todo.py` 這類規則不依賴 Qt
- `docs/`：GitHub Pages 首頁和手機 App；`firebase/`：安全規則；`tools/`：切圖、字型
- `assets/`：Evan 畫的正式圖；`.github/workflows/release.yml`：打包 exe

## 指令

```
py -m pip install PySide6-Essentials pillow
py main.py                       # 執行；要先把舊的狗右鍵 Quit
python tests/test_v03.py         # 測試用假的 PySide6，不用安裝
python tests/test_v04_pet.py
python tests/test_v04_cloud.py
python tests/test_updater.py
python tests/test_v05.py
```

## 溝通

- 用**繁體中文**回覆 Evan（資工系大一，有 Python 基礎、還在學 CS），說明用白話。
- 指令放在可以直接複製貼上的程式碼區塊，照 VS Code 終端機寫。
- 要他做選擇時給可以填的答案表。要用任何圖片之前先問。

## 工作方法

- 小事直接做。比較大的改動先列計畫（大分類＋細項、怎樣算完成、怎麼驗證），**等確認再動手**。
- 確認之後一路做完，只有這些要停下來問：發布新版本（打 `v*` 標籤會打包，使用者會收到更新通知）、改 Firebase 安全規則、刪除資料或檔案、會花錢的事；或發現計畫有錯、要大改範圍。其他小狀況自己處理，最後一起回報。
- 別的 AI 或舊筆記的警告要查證，不要直接照做；本檔的規則例外，一定要遵守。
- 測試：先跑跟改動有關的那個測試檔，全部五個在最後跑一次。
- 修 bug：先重現、說出原因，再用最小的改動修。同一種修法失敗兩次就換思路或問。不可以用放寬或刪除測試的方式讓測試通過。
- 只做被要求的事；看到其他問題記下來回報。
- 先講結果，再列改了什麼、怎麼驗證、還有什麼沒做。沒跑過的檢查不能說跑過。
- 助手不能切換自己的模型；工作適合別的模型時先提醒 Evan 切換。思考強度從 Medium 開始，容易檢查的小事用 Low。
- 完成小版本或大改動後更新 `HANDOFF.md`，請 Evan 開新對話；小修不用。

## 這個專案要注意

- Evan 要助手改完就幫他 commit＋push，不用每次問；做法在 `HANDOFF.md` 的「GitHub」。commit 訊息用英文。
- 助手看不到透明視窗，也不能在雲端跑真的 PySide6：畫面和手感一律列成清單請 Evan 在 Windows 上確認，不要說「已確認」。
- 桌寵介面文字用英文（才能用他的手寫字型）。
- Evan 的圖不要重畫或覆蓋；原圖留在 `assets_original/`。稀有度的圖放 `assets/items/`，不要放 `assets/poop/`。
- 不要 commit `firebase/oauth_desktop.json`；repo 是公開的。
