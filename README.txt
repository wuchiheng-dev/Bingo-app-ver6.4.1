Bingo Bingo ver6.4.1（瀏覽器抓資料＋開獎後快速更新版，可繼續用 Render）
========================================================

為什麼改版
----------
台灣彩券 API 會擋海外主機 IP：Render 主機連
https://api.taiwanlottery.com/TLCAPIWeB/Lottery/LatestBingoResult
會回 HTTP 403，所以 ver6.3.0 在 Render 上拿不到資料（本機在台灣正常）。

但實測確認台彩 API 允許瀏覽器跨來源讀取（CORS）：在 Render 網站的
Console 直接 fetch 上面網址，可拿到 {"rtCode":0,...} 的 JSON。
所以 ver6.4.0 起改成：
1. 訪客瀏覽器（台灣 IP）直接向台彩 API 抓 LatestBingoResult 與
   BingoResult（通常抓 1 天歷史，清晨自動多抓前一天，最多 4 天）。
2. 瀏覽器把原始 JSON POST 到後端新增的 /api/analyze。
3. 後端用原本的驗證、近10期整理、頻率＋線型分析邏輯計算後回傳。
分析邏輯與 ver6.3.0 相同，沒有改預測公式。
若瀏覽器直連失敗（例如訪客人在海外），會自動改試舊的伺服器端
/api/data（本機在台灣跑 python app.py 時這條路是通的）。

ver6.4.1 更新速度
------------------
舊版每 60 秒檢查一次，且檢查時點未對齊開獎時間，台彩 API 公布後
畫面最多還會晚約 1 分鐘。ver6.4.1 改為：開獎時間（每 5 分鐘）後
約 2 秒開始檢查，之後每 5 秒只抓較小的 LatestBingoResult，直到
期別改變才抓歷史資料並重新分析；抓最新資料時加時間戳參數避免
CDN 快取（API 若拒絕會自動改用原網址）。因此程式自身的延遲由
最多約 60 秒降為約 5 秒；但台彩 API 本身在開獎後多久公布新一期，
仍由台彩決定，程式無法比官方公布更早取得號碼。

限制
----
訪客必須用台灣網路開啟網站；海外 IP 一樣會被台彩擋（HTTP 403）。

部署（和以前一樣，不用換平台、不用綁信用卡）
--------------------------------------------
把本資料夾檔案推到 GitHub repo，Render 會自動重新部署。
Build Command: pip install -r requirements.txt
Start Command: gunicorn app:app
（Procfile 已設定，Render 設定不用改。）

部署後驗證
----------
1. 開 https://你的Render網址/api/health
   應回傳 ok=true、version=6.4.1。
2. 用台灣網路開首頁，應顯示取得 10 / 10 期與候選 20 號碼。
3. /api/data 在 Render 上仍會 502（伺服器在海外），這是正常的，
   首頁已改走瀏覽器抓資料，不依賴它。

本機啟動
--------
pip install -r requirements.txt
python app.py
開啟 http://127.0.0.1:10000

測試
----
pip install -r requirements.txt
pytest -q
（含 /api/analyze 瀏覽器送回官方 JSON 的測試）

資料說明
--------
台彩官方 API 是台彩官網使用的資料介面，並非有版本承諾的公開開發者 API。
官方可能調整回應格式或存取方式（例如日後關閉 CORS）；本程式若發現
回應異常會顯示錯誤，不會自行補號。
開獎結果與遊戲規則仍以台灣彩券官方公告為準。
每期開獎獨立隨機，線型趨勢不會提高單一號碼的客觀中獎機率。
