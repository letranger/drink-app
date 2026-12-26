# 專案簡介
班級飲料團購 App，用 Python 的 Streamlit 寫，一次一團、一家店。
同學用手機點飲料，團主看這次團購的總杯數與總金額。
菜單有紅茶 30 元、珍奶 50 元，放在 menu.json。

# 工作守則
- 一律用繁體中文回答，用高中生聽得懂的話
- 動手前先讀 SPEC.md，只做 TASKS.md 裡「狀態：這輪做」的那一條
- 一次只改一件事，改完告訴我改了哪些檔案、要怎麼試
- SPEC.md「不做清單」列的功能，就算你覺得有用也不要做；想加功能先問我
- 主程式放在 app.py；菜單和價格從 menu.json 讀，不要寫死在程式裡
- 用到的套件一律寫進 requirements.txt；圖表要顯示中文時，packages.txt 要有 fonts-noto-cjk
- 每次推上去之前，先更新畫面最下方的版本：T1 第一次推是 T1-1，之後每推一次加 1（T1-2、T1-3）；換任務就從 T2-1 開始
- 本機試跑用 streamlit run app.py
- 建立 .gitignore，排除 .idea/、.venv/、__pycache__/、.DS_Store
- 我說「推上去」「傳上 GitHub」「上傳」，就是要你把這次改的檔案 commit 再 push；commit 訊息用繁體中文，寫清楚改了什麼。我沒說就不要動
- 不要修改 SPEC.md、TASKS.md、BUGS.md（那是 PM 和 QA 的檔案）
