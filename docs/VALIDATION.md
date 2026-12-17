# 驗證範圍

本文件集中記錄目前功能的證據與限制，不含患者、帳號、金額或原始私有回應。版本變更歷程見 [CHANGELOG](../CHANGELOG.md)，操作方式見 [LIVE_TEST](LIVE_TEST.md)。

歷史段落記錄當時的驗證與保存狀態，不保證原始檔案永遠留存。本輪已獲授權在完成分析後清除已解決的院內回傳；保留 HAR、安全結論及本機 hash／清理紀錄。刪除後，相應私有回歸須重新提供樣本才能重跑，不能把歷史通過當成此次重新執行。

## 2026-12-18　0.24.5 單眼 VAcC 表頭判定

- 合成 HTML 在日期跨兩列、VAcC 宣告跨四欄、實際只有 OD 或 OS 一欄時，均重現舊版誤判 `PARTIAL`。新版核對逐欄路徑和每列兩格後，單次與歷年報告均保留原值、空白格和來源問題碼，`acquire` 回傳 `OK`，警告一筆、解析錯誤零筆。
- 合成反例涵蓋空表、缺格、欄位過多、眼別錯置、表題衝突、中途換眼及混合問題。可恢復警告與真正錯誤在同份報告並存時，報告仍為 `PARTIAL`。雙眼順序與不相關檢查維持既有判定。
- 公開回歸測試僅使用合成資料。本輪未執行院內查詢或新版 EXE。

## 2026-11-14：0.24.4 來源限定的姓名造字顯示

- 新增公開純函式 `patient_name_profile` 與 `display_patient_name`，已確認字表只定義於 SDK 顯示模組；目前只包含使用者確認的 `vghks` 來源四筆對照：`U+E3A4 → U+51C3`（凃）、`U+EA81 → U+771E`（眞）、`U+E03E → U+7D89`（綉）、`U+E897 → U+6052`（恒）。保留確切字形，不正規化成真、繡或恆。此為來源字形對照，不代表已取得完整院方字表。
- 合成測試覆蓋 UTF-8／CP950 解碼與模型原姓名保持不變、保留姓名尾字、未知來源／私用碼位不猜測、重複呼叫與 profile 副本修改隔離。不變更身分核對及既有 Service 回傳型別，不對內網發請求。
- 本輪只驗證來源版純顯示 API；未執行院內查詢或新版 EXE 字形驗收。

## 2026-11-10 0.24.3 CP950 回應解碼

- 合成回應驗證 SDK 傳輸層保留 CP950 造字和相鄰文字，已宣告 Big5 的回應仍會標記損壞位元組。逐一比對 Windows CP950 解碼器，5,968 組新增對應一致。院方字義對照仍待確認。
- 傳輸、HAR 原始位元組及診斷共用自動解碼。新增測試核對 UTF-8 與 Big5 相容順序、HAR 造字保留，以及診斷只回傳不同的私用區碼位和可往返的 CP950 對應。
- 完整 suite 執行 973 項，959 項通過，13 項私有條件略過。SmartIris 程序路徑測試在 Windows 虛擬環境的平行程序中判成 `OTHER_PROCESS`，原固定版本也可重現。以實際 Python 執行檔單程序驗證通過。

## 2026-11-07：0.24.2 PACS 架構與離線支援（未發布）

- 合併主分支的 SOAP 慢性處方、64 MiB 附件串流與批次掛號修正後，完整 suite 969 項：956 通過、13 項私有條件略過。保留掛號與 PACS 各自的操作／來源配對，PACS 禁止重送與既有下載串流共存；合併後重新產生 59 項 API 文件。
- 原生核心維持 Model／純 Parser／院方 Adapter／可選工作站整合的分層；測試器的原始證據 writer 拆至 `live/pacs_launch_capture.py`，舊匯入保留。JPEG 名稱、query ID、兩階段 API 與 HTTP 次序不變。
- 修正注入的專用 Session 若已有較長 URL prefix adapter，可能繞過一般 prefix 零重試設定的缺口；舊 adapter 自 mount 表移除並在 client 關閉時釋放，建構仍無 I/O。這是合成重現的邊界問題，兩份院內回傳沒有顯示重試。
- 通用離線入口只對明確 PACS profile 接受 schema 1，交由專項核對。原始實測、存檔完整性、預檢快照、HTTP 交接與人工觀察分開；缺檔、摘要矛盾及格式損壞不因總結果成功而忽略。重測輸出只供人工檢閱，登入及本機指令預算均為零。
- 來源版與重建 PACS EXE 各 21 種 localhost 情境通過。下列院內成功屬原 0.24.1；本輪新離線分析與 Session 修正屬本機驗證，沒有重送內網或真實 `15516` 請求。
- 34 項專項離線合成測試涵蓋探索、取消、只準備、部分交接、缺檔、摘要／綁定矛盾、格式損壞與封裝失敗。正式 CLI 在禁止 socket 下重讀四份原 ZIP：0.24.1 兩份均為 OK；0.24.0 登入拒絕維持 NEEDS_ATTENTION，成功交接保留未掃描、未錄選號索引及未錄預檢三種缺口。舊選取只能由完全相同的存檔候選唯一配對，不能猜第一筆。四份原檔 hash 不變。
- 本功能分支整合主分支前的完整 suite 949 項：936 通過、13 項私有條件略過；Ruff、59 項 API 同步與公開內容檢查通過。當時獨立 wheel 安裝在禁止網路下通過新舊 API／建構／三種 CLI 自我檢查，兩份新 ZIP 的完整分析、Markdown 及人工重測描述與來源版一致。

## 2026-11-07：0.24.1 院內預檢與兩筆不同檢查

- 兩份原始 ZIP 完成 70 項只讀核對，沒有失敗；兩份為同一病人／帳號、兩個不同所選檢查及 Study UID，個別識別值不寫入公開文件。
- 每份 `*`／`OR` 歷年清單合計 14 來源列、7 筆不同醫囑；7 筆全部掃描、7 個 PACS 候選，pending、查詢錯誤及解析缺漏均為零，停止原因為 `ALL_ORDERS_SCANNED`。兩次合計重解析 4 份清單與 14 份明細，候選來源、所選索引及病人／檢查綁定均與存檔一致。
- 兩次 DownloadApp 預檢均為 `AVAILABLE`：`PRESENT`／`RUNNING`／`LISTENING`／`MATCH_EXPECTED_PATH`，issues 為空。此為當次工作站程序及監聽持有者的證據，不等於協定健康或其他安裝位置皆支援。
- 各自一次準備、一次交接；4 份準備頁重解析成功。8 個本機回應均為 HTTP 200、完整 ASCII `ok`，命令次序、參數、長度及 hash 相符。兩次原始結果均為 `OK`、`HANDOFF_SENT`，人工觀察 `MATCHED`；SDK 的 `viewer_loaded` 仍保留未知。
- 通用 BundleReader 原先拒絕此專項 schema 1，屬離線工具相容缺口，沒有影響上述院內開啟；0.24.2 另補專項分析，不能僅放寬 schema 後套用一般測試報告。HAR、合成／localhost 與院內回傳證據仍分開。

## 2026-11-07：0.24.1 DownloadApp 可用性與測試提示（未發布）

- 完整 suite 913 項：900 通過、13 項私有條件略過；Ruff、59 項 API 同步及公開內容檢查通過。來源版與重建 EXE 各 21 種 localhost 情境通過，包含設定檔案缺少與連接埠由其他程序持有時，在準備啟動資訊前停止、原生指令數為零。
- 16 項可用性測試涵蓋固定寬度 Win32 結構、表格界限、程序與監聽快照、持有者不符／未知、非 Windows、檔案位置與權限，以及自行建立的 Windows 臨時埠。工具沙箱內讀 TCP 表遭拒時回 UNKNOWN；允許唯讀系統資訊後，真正 Windows API 對自建臨時埠的測試成功。沒有探測實際 `15516` 或呼叫院內。
- 21 項 runner 合成測試保留原有流程，新增預檢阻擋、已檢查 client 的使用次序與掃描停止原因；19 項原生交接回歸仍通過。`open_study` 不暗加新檢查，預檢是可選公開整合 API，院內測試器明確使用。
- 建置當時預檢與新提示尚未院內執行；後續兩筆 0.24.1 院內成功另列於上方。下列 0.24.0 原始成功回傳及人工確認維持原狀。

## 2026-11-07：0.24.0 院內原生 PACS 回傳

- 兩份不同原始 ZIP 均完成 CRC／檔案及結果核對。首份在 `PORTAL_LOGIN_REJECTED` 後停止，沒有醫囑、啟動資訊或本機交接；原登入拒絕頁依錄製政策未保存，不能回推密碼是否正確或更具體的拒絕原因。
- 第二份以 SDK 自身 Session 登入並查 `*`／`OR` 歷年清單，保存 144 來源列，合併為 112 筆不同醫囑。首批 30 份醫囑明細均有真 PACS 按鈕，形成 30 個候選；所選物件完整屬於該清單，病人及醫囑來源一致。
- 兩份清單及 30 份明細原頁在禁止 socket 下用正式 Parser 重解析，與保存模型完全相同。兩份 SmartWonder 原頁可正式解析，病人、檢查、帳號、client IP、Study UID 與本機命令逐項一致。
- 本機只交接一次、四步均 HTTP 200，完整 body 都為 ASCII 小寫 `ok`，雜湊與安全結果相符。操作者另記錄 `MATCHED`；`viewer_loaded` 保留未知，沒有把 HTTP ACK 自動改成影像完成。SDK 沒有建立瀏覽器視窗。
- `COMPLETED_WITH_GAPS` 的唯一原因是操作者選定後，仍有 82 筆醫囑未掃描；沒有查詢／解析錯誤。共 38 項一致性檢查通過，未發現此回傳的參照或交接缺陷。這是單一帳號／工作站／所選檢查的成功證據，不是其他候選或新版預檢的實測。

## 2026-11-07：0.24.0 原生 PACS 可選整合（未發布）

- 最終完整 suite 894 項：881 通過、13 項私有條件略過；Ruff、59 項 API 同步及公開內容檢查通過。source／frozen 各十九種 localhost 情境通過；wheel／sdist 內容掃描與獨立 wheel 安裝、禁止 socket 的 import／建構／新舊 API 及 CLI 入口驗證通過。
- 同一 SDK 分開提供 `orders.prepare_pacs_launch` 與 `integrations.smartiris.SmartIrisClient.open_study`。前者靜態解析並綁定病人／檢查／帳號，後者只在 Windows 工作站明確交接既有 DownloadApp。JPEG 新名稱與舊 API／query ID 保持相容。
- 院內專項改為雙擊互動：病歷號查近 4000 天 `*`／`OR` 清單，分批 30 筆確認真 PACS 按鈕，選號才準備及交接，無需輸入 reqno。十二項 discovery 與十八項 runner 合成測試涵蓋來源去重、同病人不同醫囑拒絕、未執行、跨批續查、認證／中斷停止、輸入選擇及持續存檔失敗；封裝失敗仍保留獨立執行結果與已知本機交接狀態。十九種 source／frozen 情境包含原九種及選單成功、取消、無候選、非法輸入、查詢缺漏、跨病人、只準備資訊、分批續查、未掃完選取及非互動缺少參照。皆未請求院內或真實本機 `15516`。
- 合成案例涵蓋未知／缺失／多 UID、身分不符、非頂層或動態 JavaScript、WADO 來源與參數、禁止轉址／重試、跨執行緒與跨程序鎖、逾時／中斷、raw 與安全摘要分離。離線配對按 capture operation 或 HAR page 隔離，新的 bootstrap 即使 query 無法識別也會清除舊 context。
- HAR 層級：指定三份補錄各一組初始頁與 viewer，在禁止 socket 下以正式 Parser 重解析通過；三筆檢查的 UID 與綁定各自保留。原錄製八次本機交接與 DownloadApp log 對應，屬院方原網頁行為證據，不是 SDK 執行證據。
- localhost 層級：獨立測試程式的 source／frozen 驗證涵蓋取得資訊、完整交接、登入失敗、病人不符、缺 UID、上游轉址、本機轉址、HTTP 失敗及回應中斷。使用合成資料與臨時埠，不連真實 `15516`，檢查一次密碼 POST、零重試、原始回應保存及 ZIP 無密碼。
- 建置當時尚待 SDK 自身 Session 與四步交接的院內證據；後續單筆成功結果另列於上方「0.24.0 院內原生 PACS 回傳」。缺 UID／多 UID／其他院區及模式仍沒有 SDK 院內證據。`HANDOFF_SENT` 不等於影像已載入，人工觀察另存。

使用方法見 [PACS_LAUNCH](PACS_LAUNCH.md) 與 [PACS_LAUNCH_TEST](PACS_LAUNCH_TEST.md)。

## 2026-11-07 批次掛號檢查點與復原

- 105 位合成輸入驗證完整快照在第 100 位及結束時更新。回歸另涵蓋 Ctrl+C、同步失敗、落後的快照、截斷尾列及重複序號。舊格式合成結果沿用既有讀取路徑，離線核對結果一致。
- 1,000 位合成病人的三輪實際批次流程中，步驟快照、摘要和日誌的存檔中位數由 15.224 秒降至 0.540 秒，含序列化、寫檔與同步。[效能量測](OPTIMIZATION.md#大批次步驟存檔)
- Windows Python 3.10 完整測試 829 項通過、13 項私有條件略過。掛號原始碼 CLI 與 Windows 單檔 EXE 各通過 10 個 localhost HTTPS 情境。另以合成程序直接退出，Windows EXE 補封裝後核對兩筆已提交結果、一筆待執行與截斷尾列，原始日誌位元組保留。本輪為本機合成證據。

## 2026-11-07 PACS 離線核對與批次存檔量測

- 合成 ZIP 內的 imgUrl 與 uid 存檔，各在一次分析中只讀取及計算一次 SHA-256。用同一 Reader 再分析會重新核對。缺檔、大小、格式及雜湊不符均保留原錯誤碼。完整分析、重測設定及原 ZIP 雜湊一致。
- Windows 本機以三輪實測比較每步全量快照與逐筆同步的追加日誌。每 100 步快照的原型在 1,000 步由 12.881 秒降至 0.422 秒，預編碼檔案 I/O 由 1.571 秒降至 0.271 秒。最終快照一致，量測與復原驗收條件見 [效能檢視](OPTIMIZATION.md#大批次步驟存檔)。
- Windows Python 3.10 完整測試 825 項通過、13 項私有條件略過。PACS 原始碼 CLI 通過 19 個 localhost HTTPS 與合成 ZIP 分析情境。

## 2026-11-07 附件有界串流

- 合成串流在無 `Content-Length` 時，讀到 64 MiB 加第一個超限區塊就關閉連線。診斷與錄製保留 HTTP 狀態及超限標記，離線重解析回報 `BINARY_ASSET_TOO_LARGE`。另覆蓋恰好達上限、已知／未知轉址、逾時重試與掃描器結尾。
- DBR 原始碼與 Windows 單檔 EXE 各通過 12 個 localhost HTTPS 情境。80 MiB 的合成 chunked 回應在兩輪均於伺服器傳出 64 MiB 加 64 KiB 後中止，其他附件繼續下載並核對原始位元組與 ZIP。PACS 原始碼另通過 19 個情境。院內證據沿用歷史版本的個別回傳。
- Windows Python 3.10 完整 suite 選取 836 項，823 項通過、13 項私有條件略過。PDF 額外配置量與後續優化見 [效能檢視](OPTIMIZATION.md)。

## 2026-11-07 架構檢視與本機驗證

- 同步基準為 0.23.6（`cfdf041`）。SOAP 一般／慢性處方分組、明示計數和估計週期已有合成測試，歷史院內證據涵蓋既有 SOAP 欄位及明示服藥期限。[SOAP 欄位](SOAP.md)
- 本輪工作樹的 Windows Python 3.10 完整 suite 選取 831 項，818 項通過、13 項私有條件測試略過。回歸涵蓋附件轉址、掛號 POST 逾時／503、無病歷號的後續頁、跨來源與錄製次序。
- 原始碼 CLI 通過掛號 10 種及 DBR 11 種 localhost HTTPS 情境。DBR 驗證包含保留登入 302 的離線證據，以及拒絕未知轉址並確認未請求目的頁。
- 合成掛號 ZIP 在禁止 socket 下比較完整 JSON／Markdown、重測設定及來源 SHA-256，與同步基準一致。分頁解析與批次核對的合成量測及後續優化見 [OPTIMIZATION](OPTIMIZATION.md)。
- Ruff、59 項 API 同步、公開內容與 wheel／sdist 封包檢查通過。從原始碼目錄外安裝 wheel，在禁止 socket 下通過匯入、SDK 建構、SOAP 文字 Parser 與唯讀 CLI 目錄。

## 2026-10-15：離線解析與測試加速（未發布）

- 預建操作簽章及當次 ZIP 的請求形狀快取，重用導覽／登入檢查的 DOM；各份回應仍獨立驗證。保留最具體匹配、同分次序、分頁特例、原匯入、未知 schema 與登入錯誤。
- 完整 suite 822 項：809 項通過、13 項私有條件略過，含 11 項新回歸。單程序 155.8 秒、兩程序 85.6 秒；完整案例 ID、skip 與結果一致。空選取、匯入失敗、unexpected success、模組級 skip 及程序隔離均以實際 CLI 驗證。
- 禁止 socket 下比較 478 種操作輸入及 594 種密碼通知／隱藏內容／script 組合，與改前結果一致；同一份 12 筆與 600 筆合成 ZIP 的完整 JSON／Markdown 報告、重測設定及原始 hash 亦一致。
- 同一 600 筆合成 ZIP 各五輪：分析中位數 0.366 → 0.054 秒；此案例的請求參數解析 1,800 → 1 次。峰值追蹤記憶體 5.13 → 7.64 MiB，快取仍共用 32 MiB 總預算；詳見 [OPTIMIZATION](OPTIMIZATION.md)。
- 步驟存檔移除重複序列化，500 步合成案例 6.47 → 4.99 秒；每步仍保存完整原子快照，既有錯誤續跑、登入停止及中斷存檔回歸通過。
- 最終隔離建置的 source／frozen 各通過 login 七種、password 十五種、session 十二種、failures 23 種及 DBR 十種 localhost HTTPS 情境；comprehensive frozen 兩種亦通過。兩份原合成 ZIP 的 frozen CLI 完整報告／重測設定一致；保留原失敗退出碼。
- wheel／sdist 實際內容、Ruff、59 項 API 同步與公開內容檢查通過；獨立安裝在禁止 socket 下通過 150 項回歸、59 項綁定、import／建構／CLI 及兩份原 ZIP 的完整比對。
- GitHub Actions 的 `c227a70`：Ubuntu 3.12 通過；Windows 3.10 僅原子存檔的新測試失敗，原因為 8.3 短路徑與正式 writer 回傳的解析後路徑直接比較。本輪測試預期改用 `resolve()`，正式 writer 維持既有路徑契約；CI 兩平台改跑完整兩程序 suite。本機以 CI 指令重跑 822 項：809 通過、13 略過，耗時 87.1 秒，案例範圍與原單程序一致。

以上為本機合成證據，未新增院內查詢、自然 TTL 或強制改密碼證據；原始院內回傳與 EXE 保留。

## 2026-10-15：P2／P3 剩餘優化（未發布）

- 登入拆分為 Portal／應用 SSO／WebMAAS／共用傳輸，原 33 個方法的邏輯與簽名一致。新增可選 JSON TypedDict／純轉換及單次 ZIP 有界快取；既有 Service dict、Session、請求次序、錯誤及恢復規則保留。
- 完整 suite 811 項：798 項通過、13 項私有條件跳過；新增 21 項回歸。Ruff、59 項 API 同步、公開內容及 wheel／sdist 檢查通過；獨立安裝另在禁止 socket 下通過 112 項回歸、輸入綁定、import／建構／CLI。
- 同一份 12 筆及放大為 600 筆的合成 ZIP，原始碼與獨立安裝均在禁止 socket 下比對完整 JSON／Markdown 報告及重測設定（排除 analyzer build）；frozen CLI 亦完全一致。原 ZIP hash 與原失敗狀態保留。
- 合成 benchmark 各五輪：JSON 解碼 2,407 → 1,203 次，峰值追蹤記憶體 8.16 → 5.13 MiB，耗時中位數 0.371 → 0.372 秒；總耗時相近。快取只限當次 ZIP 分析，目錄／自訂 Reader／二進位不快取；詳見 [OPTIMIZATION](OPTIMIZATION.md)。
- 最終隔離建置的 source／frozen 各通過 login 七種、password 十五種、session 十二種、failures 23 種及 DBR 十種 localhost HTTPS 情境；failures 每輪另含 68 個無 socket 模擬，comprehensive frozen 兩種情境通過。保留密碼／異動送出次數、原始失敗與重測範圍。
- 測試重現 Windows 原子換檔拒絕，已補同一暫存檔最多四次／140 ms 的有限重試；永久失敗、原檔完整性與入口錯誤碼均有回歸。

以上均為本機合成證據，未新增院內查詢、自然 TTL 或強制改密碼證據；既有院內 EXE、建置紀錄與原始回傳保留。

## 2026-10-15：P2 模組責任拆分（未發布）

- offline 拆分組裝／證據摘要／呈現，live 拆分編排／共用步驟／病人流程，PRQ 拆分 context／就診／清單／報告附件；保留原入口與方法簽名。
- 完整 suite 790 項：777 項通過、13 項私有條件跳過；七項新增回歸涵蓋跨操作 context 隔離、審查後不重播、相容匯入、按需載入、錯誤續跑、登入停止及中斷存檔。Ruff、59 項 API 同步與公開內容檢查通過。
- 同一份 12 筆合成回應 ZIP 禁止 socket 比較，完整 JSON／Markdown 報告及重測設定一致，原 ZIP hash 不變。core／full／SOAP 解析失敗／查詢登入錯誤四種流程的呼叫次序與 JSON／JSONL 存檔一致（排除執行時間與耗時）。
- 隔離建置的 DBR source／frozen 各十種 localhost HTTPS 情境與離線 CLI 通過；visits EXE 三種情境及直接 SDK 對照、comprehensive EXE 兩種情境亦通過。共用驗證工具改按現行目錄核對，啟動前檢查全部目標均為 localhost。
- wheel／sdist 內容檢查與獨立安裝通過；128 項回歸、59 項輸入綁定、import／建構／CLI 及四種 live 流程在禁止 socket 下通過。同一合成 ZIP 的 frozen CLI 報告與重測設定也一致。
- 以上為本機合成驗證，未新增院內功能或自然 TTL 證據；原有院內 EXE、建置紀錄與回傳保留。後續型別與效能結果見上節。

## 2026-10-14：P1 架構整理（未發布）

- PRQ 旗標／歷年清單與手術回覆判定移至純 Parser，Adapter 與 offline 共用；舊匯入、Service 回傳及錯誤碼保留。
- 補齊 Service Protocol、QuerySpec 輸入綁定檢查及全目錄合成 discovery／replay 回歸；保留位置參數別名，未知 discovery scope 明確報錯。
- 完整 suite 783 項：770 項通過、13 項私有條件跳過；16 項新增回歸均通過。Ruff、59 項 API 同步及公開內容檢查通過。
- 同一份 12 筆合成回應 ZIP 在禁止 socket 下，比較完整 JSON／Markdown 分析及重測設定完全一致，原 ZIP SHA-256 不變。這是本機合成證據，未新增院內查詢或改寫既有院內結論。
- 隔離建置的 DBR source／frozen 各十種 localhost HTTPS 情境及離線 ZIP 分析通過；另以預設 scans 的 EXE 驗證零參數啟動、單次／歷年參照與 PDF。原有院內 EXE、建置紀錄及回傳保留。
- wheel／sdist 實際內容檢查通過；從獨立目錄安裝 wheel，禁止 socket 下通過 16 項新增回歸、59 項輸入綁定、import／建構／CLI，以及同一合成 ZIP 的完整報告與重測設定比較。

## 主要功能的既有證據

| 項目 | 已有證據 | 尚未由目前版本院內驗證 |
| --- | --- | --- |
| SDK／單檔 EXE | 0.23.4 院內批次掛號 13 人／91 筆成功，0.23.5 補強離線完整性核對；0.23.2 雙院下載證據保留 | 0.23.6 及本輪修正的院內執行、強制改密碼與自然 TTL |
| 簽到退／打卡查詢 | 兩份瀏覽器 HAR：狀態、一次成功通知及兩種日期查詢；0.23.0 Parser 與錄製 SSO 次序已禁止 socket 重解析 | 新版 SDK 的實際院內登入、查詢及送出；位置對照規則、真實空結果及其他查詢模式回應形式 |
| 雙院 PACS 圖片 | 0.23.2 聯合醫院 66 張 imgUrl（59＋7）、高榮 25 張 uid（6＋7＋6＋6）；raw／存檔／metadata hash 一致，91 張 JPEG 完整解碼；十個空結果均正常 | 兩院各一名病人、最多八筆醫囑以外的歷史／格式／帳號；圖片內醫療數據未做 OCR |
| DBR PDF 下載 | 0.22.8 院內兩種歷年清單成功，四份 PDF 逐檔與 raw 及 metadata 一致；兩份與原 debug 失敗樣本 SHA-256 相同 | 本輪沒有 JPG、HTML 正文或其他病人樣本；0.22.9 優化尚未院內重跑 |
| WebMAAS 閒置後失敗 | 0.22.3 院內 Cookie 遺失已取得 timeout 原頁；0.22.4 直接 API 自行 SSO 恢復且三份基本資料一致 | 舊平台自然閒置未保存失敗 HTML；自然 TTL 仍未院內證實 |
| 失敗分類與密碼狀態 | 0.22.1 三日倒數、未登入／錯誤密碼拒絕及 Cookie 恢復；0.22.3 兩日倒數與 WebMAAS timeout | 自然 TTL、強制變更、帳號鎖定及未自然出現的網路失敗沒有院內樣本 |
| 高榮與聯合醫院掛號 | 0.20.11 的兩組帳號均完成直接掛號、先查 `CHECK_PAT` 後掛號；同帳號兩次結果一致 | WebMAAS 缺表單備援未自然觸發；舊應用失敗頁缺原始回應，根因仍未證實 |
| 掛號未到診標記 | 0.23.4 院內 91 筆中 9 筆已知圖示、82 筆未知，逐人 JSON 與原頁一致；三份 HAR 另有 7 筆已知圖示 | 來源代碼仍無自行掛號／醫師代掛對照；無圖示不等於已到診 |
| 批次掛號整合測試 | 0.23.4 院內 13 個明確輸入全數完成；105 筆合成輸入、錯誤續跑、登入停止及中斷存檔另有本機證據 | 本輪沒有實際分頁、空結果或恢復樣本；0.23.5 完整性驗證為本機分析 |
| PRQ 調閱審查 | 0.20.11 無手動原因設定時，自動送出一次 `1A`，接著取得就診清單及 SOAP | SOAP／明細／歷年掃描頁各自觸發審查、身分證查詢遇審查 |
| 掃描病歷 | 0.20.5 院內抽樣驗證兩條來源及 4 份 PDF；0.20.7 分類邏輯有原始頁只讀重解析與 localhost 測試 | 0.20.7 完整分類及組合流程仍無院內執行結果；0.20.11 本輪沒有掃描 PDF 樣本 |
| 數值與手術排程 | 0.20.11 兩份數值報告各有 3 個已對齊的來源警示、解析錯誤 0；排程清單 48 筆 | 排程不代表已完成手術，PDF 及醫療內容擷取不在此輪範圍 |

## 既有版本與證據層級

- 0.23.5 新增離線 `registration_batch` 核對完整清單、逐筆 journal、存檔及原始分頁。未到診只有已知圖示為 True，沒有圖示維持 None；掛號人員保留原始代碼。
- 0.23.5 `registrations` EXE 的 build_id 為 `20261014T114635Z`，使用 Python 3.10.6 x64／PyInstaller 6.14.2／truststore 0.10.4。啟動與輸入方式集中於 [LIVE_TEST](LIVE_TEST.md)。
- 先前 0.23.3 的 `pacs` EXE build_id=`20261012T000309Z` 為雙院圖片計畫；其十九種 localhost 與原頁重解析證據保持不變，此證據與 0.23.4 批次院內回傳分開判讀。
- 0.23.5 完整 suite 767 項：754 項通過、13 項私有條件跳過；七項新增完整性測試包含多頁去重、缺檔／漏頁、病人／原始代碼／摘要不符、未知樣本、失敗及中斷。三份既有 HAR 的兩項私有回歸另在禁止 socket 下通過。原始院內 ZIP 的 13 人／91 筆再次核對一致，SHA-256 保持不變；source／frozen 各十種 localhost 情境、實際 CLI 離線分析及既有 frozen 病人查詢三種情境通過。wheel／sdist 內容檢查及獨立 wheel 安裝的 22 項禁止 socket 回歸通過；Ruff、API 與公開內容／本輪敏感值 denylist 檢查通過。
- 0.23.4 完整 suite 760 項：747 項通過、13 項私有條件跳過，包含十五項新批次輸入／範圍／續跑／中斷／重測／CLI 計畫測試。Ruff、59 項 API 文件與公開內容檢查通過；source／frozen 批次 localhost 及既有 frozen 病人查詢回歸另列於下。
- 0.23.3 完整 suite 737 項：725 項通過、12 項私有條件跳過。Ruff、API 文件 59 項目錄、Git index 的 277 份公開檔案與實際 wheel／sdist 內容檢查通過；提交及封包另以本機 denylist 核對。獨立目錄安裝後在禁止 socket 下通過 58 項 PACS／報告／離線回歸及兩份原 ZIP 分析。source／frozen 各 19 種 localhost HTTPS 情境與實際 CLI 離線分析通過，新增已知 resVal 模板的完整文字與未知動態模板的 PARTIAL／COMPLETED_WITH_GAPS；圖片模式、下載位元組與原 UID 參數維持正確。這些本機證據不等於 0.23.3 已完成院內執行。
- 0.23.2 完整 suite 718 項：706 項通過、12 項私有條件跳過；相關 unittest 76 項通過。Ruff、API 文件 59 項目錄與公開內容檢查通過；wheel／sdist 實際封包檢查、獨立目錄安裝及禁止 socket 的 31 項 PACS 回歸通過。source／frozen 各 17 種 localhost HTTPS 情境與實際 CLI 離線 ZIP 分析通過，包含零參數雙院啟動與原 UID 參數檢查。原六份院內空頁的只讀重解析另列於下；這些本機證據不代表新版雙院已完成院內驗證。
- 0.23.1 完整 suite 708 項：696 項通過、12 項私有條件跳過，包含 13 項 PACS 模型／Parser／Service 測試、8 項新專項抽樣／部分失敗／模式摘要測試及既有 localhost TLS 回歸。Ruff、API 文件與公開內容檢查通過；wheel／sdist 已建置並核對實際封包，獨立安裝在禁止 socket 下確認 import／建構、59 項目錄、CLI 及全部 21 項新 PACS 測試。原 debug 兩份檢視頁的 Parser／replay 另做只讀驗證；沒有新的院內 HTTP 請求。
- 0.23.0 完整 suite 687 項：675 項通過、12 項私有條件跳過，包含 24 項新簽到退合成測試及既有 localhost TLS 回歸。Ruff、API 文件與公開內容檢查通過；wheel／sdist 已建置並核對實際封包，獨立安裝在禁止 socket 下確認 import／建構、59 項目錄及本人打卡唯讀 CLI 計畫。兩份使用者提供的 HAR 另做只讀 Parser／SSO 次序驗證；沒有新的院內 HTTP 或打卡異動。
- 0.22.9 完整 suite 663 項：651 項通過、12 項私有條件跳過；相關 unittest 77 項通過，包含一般 SDK import 不載入 live／offline／錄製契約及離線分析不載入測試執行流程。新增共用附件僅下載一次、runner 已存檔不重寫、自訂 runner 的存檔備援、單份附件寫入失敗仍續跑，以及缺檔／缺 outcome／錯誤大小／hash／格式／metadata／路徑回歸。source 與 frozen EXE 各十種 localhost DBR 情境及實際 CLI 離線分析通過；共享眼科流程的既有 frozen 工具亦確認正文／多份 PDF／JPG／附件失敗續跑。現行 EXE 分析同一院內 ZIP 的完整報告（排除 analyzer build）及重測設定與原始碼完全一致，四份 PDF 核對通過，原 ZIP 不變。這些本機存檔證據不替代另列的 0.22.8 院內執行結果。
- 0.22.8 完整 suite 653 項：641 項通過、12 項私有條件測試跳過。`dbr` source 與 frozen EXE 各十種 localhost HTTPS 情境通過，包含真正零參數啟動、舊 sidecar／profile 不擴大計畫、跨年份參照、PDF／JPG 原始位元組、MIME 缺失／錯標、損壞檔案、登入頁／HTTP 拒絕與有限恢復、缺樣本及實際 CLI 離線分析。共享眼科流程亦以 frozen EXE 的既有 localhost 工具確認文字／PDF／JPG 分支；二進位合成回歸保留強制改密碼、登入轉址、截斷及大小限制。這些 localhost 與禁止 socket 重解析屬本機證據；0.22.8 的院內 DBR 下載結果另列於下。
- 0.22.7 完整 suite 643 項：631 項通過、12 項私有條件測試跳過；新增可信導覽／拒絕 callback、單次 GET 不改原重試政策、專項範圍、不可信摘要與原 SDK 通知不被額外頁面覆寫的測試。`password` source 與 frozen EXE 各十五種 HTTPS localhost 情境通過，核對文字／表單／轉址強制變更、倒數、未知／HTTP／密碼拒絕、匿名及既有 Cookie 目錄可讀、查詢過期仍不重送密碼，並以實際 CLI 分析 ZIP。0.22.7 先前建置另以 `session` 的十二種及 `failures` 的 23 種 localhost 情境（每輪 68 個無 socket 模擬）亦通過；Ruff、API 文件、公開內容與實際 wheel／sdist 檢查，以及獨立 wheel 禁止 socket 的 import／建構／CLI 計畫驗證通過。這些是合成證據；本次真實強制頁及舊密碼可否讀取資料仍待院內回傳，不測自然 TTL。
- 0.22.6 完整 suite 637 項：625 項通過、12 項私有條件測試跳過。新增獨立程序驗證離線分析不載入測試執行模組，舊公開匯出保持相容，禁止 import／建構／計畫發 socket。相同 0.22.4 院內 ZIP 的完整分析報告（排除 analyzer build）及重測設定與 0.22.5 完全一致。`session` 原始碼與 frozen EXE 各十二種 HTTPS localhost 情境、`failures` 各 23 種情境及每輪 68 個無 socket 模擬通過；Ruff、API、公開內容、實際 wheel／sdist 及獨立安裝檢查通過。這些架構與封裝回歸不新增院內或自然 TTL 證據。
- 0.22.5 完整 suite 636 項：624 項通過、12 項私有條件測試跳過。新增合成證據核對不同 recorder 計數器、舊版唯一請求匹配、缺少完成／表單／結果、錯誤角色／來源及範圍外成功不能掩蓋 timeout。`session` 原始碼與 frozen EXE 各十二種 HTTPS localhost 情境通過，且實際 CLI 的離線分析驗證直接 API 的 VERIFIED、結構化資料比較及原錯誤保留。0.22.4 晚間原 ZIP 禁止 socket 重解析確認只將 000034 標為恢復，000022 的原 ERROR 保留；不宣稱自然 TTL。
- 0.22.4 完整 suite 628 項：616 項通過、12 項私有條件測試跳過。`session` 原始碼與 frozen EXE 各十二種 HTTPS localhost 情境通過，包括固定 timeout 轉址、GET／唯讀 POST 的 SSO 自動恢復、原角色及新 token、持續 timeout 停止，明確情境只有一次初始密碼 POST。`failures` 原始碼與同一 EXE（明確指定 profile）各 23 種情境及每輪 68 個模擬通過；Ruff、API、公開內容、實際 wheel／sdist 與獨立安裝的禁止 socket 匯入／CLI 檢查通過。合成 TLS 伺服器先讀完 POST 再回 501，避免 Windows 未讀 body 關閉造成連線重設；不修改 SDK 的 TLS 政策。這些本機測試與下列院內回傳分開。
- 0.22.3 完整 suite 617 項：605 項通過、12 項私有條件測試跳過。`session` 原始碼及 frozen EXE 各九種 HTTPS localhost 情境通過，核對表單／token、隔離 Cookie、原失敗 HTML、有限恢復、持續失敗及登入拒絕停止。舊 `failures` 原始碼與同一 frozen EXE（明確指定 profile）各 23 種情境及每輪 68 個模擬亦通過；以下另列其後的院內 Session 回傳，不能混用版本。
- 0.22.2 用原 0.22.1 院內 ZIP 做禁止 socket 的只讀比較：除了 analyzer_build 版本，完整分析報告及 retest 設定完全一致。新增合成檢查確認範圍外的登入錯誤、先前／不同操作／範圍外的成功與後續解析錯誤不會被 Cookie 恢復掩蓋；原始 ZIP 保留不動。
- 0.22.2 完整 suite 602 項：590 項通過、12 項私有條件測試跳過。原始碼與 frozen EXE（build_id=`20261004T091257Z`）各 23 種 HTTPS localhost 情境通過，每輪 68 個模擬通過；沒有將預期拒絕或刻意失敗情境宣稱為真實成功讀取。新版尚無院內執行結果。
- 本機 0.22.0 的既有驗證：完整 suite 595 項，583 項通過、12 項私有條件測試跳過；build_id=`20261004T021459Z` 的 22 種 localhost 情境及每輪 67 個模擬通過。此建置即本次 2026-10-04 院內 ZIP 的來源。
- 0.22.1 的原頁私有回歸全程禁止 socket：SDK 以記憶體 adapter 完成登入並保留 EXPIRING／4，五張數值表的十二列、表頭、逐欄路徑及三個來源問題碼完全不變；兩份報告的原欄位、正文狀態及一／兩個 PDF 參照維持一致，僅移除可靜態辨識按鈕造成的錯誤 extraction note。新版重解析零份 PARTIAL，一份數值回應保留警示；原 ZIP 位元組與執行結果未改寫。
- 0.22.1 完整 suite 執行 600 項：588 項通過、12 項私有條件測試跳過；23 種原始碼與 frozen EXE（build_id=`20261004T031550Z`）HTTPS localhost 情境全部通過，每輪 68 個模擬通過。新增情境核對四日倒數在登入與 readiness 中一致、已對齊數值完整且保留 warnings、正常 PDF 按鈕維持 ATTACHMENT_ONLY 並無解析缺漏；實際 EXE 的結果仍不能取代內網重跑。
- 2026-10-04 下午同一 0.22.1 建置的院內回傳已確認三日倒數與數值警示修正；全輪沒有執行或解析錯誤。PDF 按鈕未出現在本輪樣本，原始 ZIP 與新版重解析結果分開保留，見下節。

## 2026-10-14：0.23.4 批次掛號院內回傳與 0.23.5 離線核對

院內 `registrations` ZIP 為 OK／exit code 0，build_id=`20261013T161719Z`；29 個步驟全數 OK，13 個明確提供且不同的病歷號全部完成，沒有 ERROR、BLOCKED 或待執行病人。取得 91 筆掛號，9 筆依原頁的「未到診」提示及圖示回傳 True，其餘 82 筆為 None。24 種掛號來源代碼保持原值，沒有自行掛號／醫師代掛分類。

55 個原始 HTTP exchanges 包含三個匿名連線探測、一次正常密碼 POST、必要 SSO 與 13 組掛號表單／CHECK_PAT／查詢；查詢共用 Session、依輸入順序執行並保留預設節流。三個 readiness 目標 Portal／SectOrd／WebMAAS 均通過，原錯誤 journal 為空。探測 404 與正常轉址不算業務失敗；沒有未恢復的 HTTP、登入或 Parser 問題，也沒有查就診、SOAP、附件或異動。

0.23.5 在禁止 socket 下，以相同原始 ZIP 核對完整設定清單、病人索引、逐筆 journal、步驟、摘要與存檔。13 份逐人 JSON 與原始 HTML 重解析逐欄完全相同，原頁恰有 9 個已知未到診圖示；病人識別、筆數及來源代碼完全一致，離線分析仍為 OK。原 ZIP 位元組及實測狀態保持不變，重測設定仍含完整 13 人清單。

本輪各病人結果均在一頁內，沒有空清單、失敗續跑、登入恢復或實際就診對照樣本；分頁去重、空值、缺圖示、缺檔、漏頁、病人與摘要不符及中斷仍以合成／localhost 回歸驗證。0.23.5 的完整性分析與 SDK 新版執行須分開，不能據此宣稱新版已再次連線院內。

## 2026-10-14：0.23.4 批次掛號 EXE 本機驗證

`registrations` 專項只對明確輸入的全部不同病歷號查掛號，必要 CHECK_PAT／SSO 由 SDK 管理。合成案例以 105 個不同病歷號確認沒有套用既有 max_cases 的一百筆上限或預設抽樣；空清單不連線、前導零及輸入順序保留。單筆 ParseError 續跑，登入失敗停止後續病人；KeyboardInterrupt 保留已完成 JSON、逐筆 journal、checkpoint 與待執行數。原始掛號代碼只進本機結果，不進一般診斷步驟。

`tools/verify_registration_exe.py` 的 source／frozen 各十種 localhost HTTPS 情境核對成功、全部空結果、單筆未知版型、病人不符、明確登入拒絕、登入 HTTP 失敗、只有未知到診狀態、零參數檔案輸入、零參數貼上及缺清單。清單含重複病歷號，確認只依序查三個不同病人；分頁中相同文字而不同未到診標記保留兩列。每輪正常或失敗登入最多一次初始密碼 POST，缺清單則零次；沒有對醫院送負向登入。沒有未到診樣本維持 NO_SAMPLE／COMPLETED_WITH_GAPS，錯誤不被空值或其他成功掩蓋。

原始碼與實際 EXE 都核對完整掛號 JSON、同一份 ZIP、逐筆狀態與離線重測 JSON 的完整病歷號清單；中文與含空白的清單路徑另經互動驗證。既有 `tools/verify_patient_exe.py` 的三種 frozen 情境也確認基本資料、SSO 角色、fresh token、分頁與錯誤續跑相容。建置 metadata 決定零參數的 registrations 範圍，沒有 private defaults。這些本機合成證據不等於新版 SDK 已在院內執行。

## 2026-10-13：掛號未到診圖示只讀重解析

既有三份掛號 HAR 分別有 7／12／18 筆掛號，其中 1／1／5 筆的「註記」欄含相同 `<label title="未到診"><img src="../images/icon/Rsdefyrc.png"/></label>`。新增 `RegistrationRecord.no_show` 只對此明確圖示回傳 `True`；其餘 30 筆為 `None`，不以缺少圖示推論已到診。原始 `status`、`notes`、`columns` 文字與 `registered_by` 來源代碼維持一致，不新增自行掛號／醫師代掛分類。

合成測試包含已知圖示、沒有圖示、未知／隱藏標記、script／template、欄位與逐列範圍、JSON 的 true／null、原始代碼及分頁去重。離線 replay 沿用相同純 Parser。私有 HAR 驗證全程禁止 socket，原始檔不改寫；這些本機證據不代表新版 SDK 已在院內執行。本次未建置新 EXE，既有 EXE 不包含此欄位。

本機完整 suite 執行 745 項：732 項通過、13 項私有條件跳過；另以明確啟用的兩項掛號 HAR 測試確認三份原始錄製。Ruff、59 項 API 文件同步及公開內容檢查通過。Windows 沙箱阻擋 localhost 的 TLS 連線，完整 suite 改在允許 localhost 的環境執行後通過；沒有連線醫院內網。

## 2026-10-12：雙院院內回傳與 0.23.3 完整性補強

兩份回傳均使用 0.23.2、build_id=`20261011T225114Z`，院區標示依使用者輸入及 ZIP metadata，沒有從院方姓名或病歷內容推論。聯合醫院原狀態為 COMPLETED_WITH_GAPS、exit code 0，共 105 步（94 OK、10 EMPTY、1 NO_SAMPLE）；高榮同為 COMPLETED_WITH_GAPS、exit code 0，共 68 步（59 OK、8 EMPTY、1 NO_SAMPLE）。原始 capture 分別 120／83 個 HTTP exchanges、errors.jsonl 皆零筆，各有一次正常密碼 POST。兩院唯一的 NO_SAMPLE 分別是 uid 與 imgUrl，原狀態保留；聯合醫院 imgUrl 與高榮 uid 兩個目標均通過。

聯合醫院兩個檢查共 66 張 imgUrl（59＋7）、4,831,374 bytes；高榮四個檢查共 25 張 uid（6＋7＋6＋6）、7,383,684 bytes，另有四份 PDF、10,953,467 bytes。全部圖片請求核對病歷號、檢查單號、當前 HID、Accept／Referer 與對應參照，皆走固定 PRQ 代理、HTTP 200、沒有轉址或直接 WADO 請求。91 張 JPEG 的原始 body、實際存檔、metadata 與 outcome 逐一核對位元組、大小及 SHA-256，一致且全部完整解碼；四份 PDF 原始 body／存檔／metadata 亦一致並通過既有格式邊界驗證。這些是實際院內下載證據，完整 JPEG 解碼是另做的本機驗證，不是 SDK 內建 OCR。

聯合醫院六份「查無資料!!」、高榮四份「查無資料!」PACS 檢視器均已在原執行正確回傳 EMPTY／NO_IMAGES，沒有重現先前的解析錯誤，也保留原高榮單驚嘆號的空結果相容性。每院最多選八筆醫囑；聯合醫院發現 238 筆，其中 213 筆受抽樣上限、17 筆依選樣規則略過；高榮發現 50 筆，其中 36 筆受上限、六筆依規則略過。這不證實兩位病人的全部歷年醫囑或其他病人、帳號及來源格式。

文字報告方面，聯合醫院原執行有兩份 TEXT_AVAILABLE、兩份 METADATA_ONLY（JS_DOCUMENT_WRITE_UNSUPPORTED）、四份 EMPTY；高榮有一份 TEXT_AVAILABLE、三份 ATTACHMENT_ONLY、四份 EMPTY。0.23.3 只擴充已錄製的完整 `resVal` literal／固定換行模板，未執行任何 JavaScript；聯合醫院兩份原頁重解析後的正文與原 literal 正規化結果逐行一致，共 184／480 字元，沒有剩餘 extraction note。這是原頁離線修正，聯合醫院重解析共四份 TEXT_AVAILABLE，不能改寫原 0.23.2 實測的兩份 METADATA_ONLY，也不能宣稱已抽取 PDF／JPG 內醫療資料。

新版離線 `pacs_test` 從唯一參照、outcome 與實際檔案重算各模式，保留本院目標、原判定、實際核對數、漏下載與下載錯誤；不再將模式缺樣本只顯示為泛用 prq.pacs_image。缺檔、不同病人參照、院區標籤衝突、重複／非預期參照、metadata／hash／摘要不一致均產生明確問題；原結果、單院重測範圍及成功附件不被改寫。未知文字模板仍保留 PARTIAL，live／offline 與雙院摘要均保留其未完成範圍。兩份原 ZIP 全程只讀、禁止 socket，SHA-256 未變。

## 2026-10-12：0.23.2 PACS 空結果與雙院測試

針對下節 0.23.1 原 ZIP 的六份相同 PACS HTML，在禁止 socket 下以 0.23.2 Parser 與 offline replay 重解析，均得到 EMPTY／NO_IMAGES、零圖片；原 ZIP SHA-256 不變。修正僅接受可見的完整「查無資料」文字及已知結尾標點，包含雙驚嘆號；只有 script 字串、登入／額外錯誤文字、空白與未知版面仍失敗。這是舊回應的離線修正證據，原 COMPLETED_WITH_ERRORS 不改寫為成功。

新版 `pacs` Console 先收齊兩組資料，再依聯合醫院／高榮順序執行，各院建立獨立 SDK Session、Cookie、病人 context、RawCaptureRecorder 與 ZIP。雙院摘要分別評估 union.imgUrl／vghks.uid；目標模式缺樣本與單院未取得另一種格式分開，實際錯誤不被另一院成功掩蓋。使用者中斷後不登入下一院。兩院帳密均不進 config、一般診斷或雙院摘要；raw capture 仍依原契約保留本院完整請求。

公開合成回歸涵蓋雙驚嘆號與其他已知標點、拒絕未知／登入內容、原 UID 流程、全輸入先於執行、不同病歷號與 SDK 隔離、首院失敗續跑、缺 uid 樣本、中斷及單院離線重測。

source／frozen 各 17 種 localhost HTTPS 情境通過：原十種 PACS 相容／下載／解析情境改用雙驚嘆號空頁，另加雙院成功、聯合醫院／高榮各自圖片失敗、缺 uid、兩院各自登入 HTTP 失敗及缺第二組輸入。正常雙院情境以不同病歷號、Cookie 與 HID 分別下載 59 張 imgUrl、兩張 uid，確認兩次登入次序、原 UID 參數、固定 PRQ 代理、Accept／Referer、每院原始位元組及另一院資料不混入。每份 ZIP 都經實際 CLI 分析並核對附件完整性與單院重測設定；一般診斷、config 及雙院摘要不含兩組密碼。

frozen 真正零參數啟動確認舊 sidecar／profile 不擴大範圍，測試輸入透過環境變數提供。Windows getpass 的互動欄位先後由 mock 輸入回歸驗證，非互動工具不以管線模擬隱藏密碼輸入。以上均不取代新版雙院院內執行或高榮 uid 實際下載回傳。

## 2026-10-12：0.23.1 PACS 院內回傳

回傳使用 build_id=`20261011T163642Z` 的 `pacs` EXE，原狀態為 COMPLETED_WITH_ERRORS、exit code 1。105 個步驟中 93 個 OK、4 個 EMPTY、7 個 ERROR、1 個 BLOCKED；120 個原始 HTTP exchanges，errors.jsonl 六筆均為 PACS 檢視頁解析錯誤。Portal／PRQ readiness 與憑證驗證通過，一次正常密碼 POST，沒有刻意錯誤密碼或 Cookie 挑戰。本次分析禁止 socket，只讀 ZIP，原檔 SHA-256 未變。

單一病人的全部／各科歷年醫囑清單分別 238／17 列，去重後 238 筆，依計畫選八筆。兩個檢查各有 59／7 個 imgUrl 參照，共 66 張、4,831,374 bytes，所有圖片下載均 HTTP 200、無轉址，圖片下載錯誤零。逐筆核對當前請求的病歷號、檢查單號與 imgUrl 參照，全部走固定 PRQ 圖片代理、保留 Accept／Referer，沒有直接請求內嵌 WADO URL。66 份原始 HTTP body、存檔、metadata／outcome 的大小及 SHA-256 完全一致；JPEG 邊界檢查與另外的完整解碼均通過。這是本次抽樣範圍內的院內成功證據，不只是 localhost 或舊頁重解析。

另外六個 PACS 檢視器都回 HTTP 200、無轉址，原始回應完全相同，`pacsContent` 可見文字明確為「查無資料!!」，沒有圖片或登入表單。0.23.1 Parser 的 `查無資料[!！。.]?` 只接受最多一個結尾標點，因此將合法空結果誤報為 `PACS_STRUCTURE_UNRECOGNIZED`。六筆解析錯誤與總結步驟 ERROR 造成全輪 COMPLETED_WITH_ERRORS，並非已取得的 66 張圖片下載失敗。0.23.2 的修正及只讀重解析證據另列於上節，原實測狀態保留。

本包 uid 參照與下載請求都是零；模式摘要的 BLOCKED 來自上述上游解析錯誤，不能解讀為 uid 圖片下載失敗，也不能宣稱高榮院內回歸通過。仍需以高榮帳號及有 uid 圖片的授權病人補測。八筆中兩份 HTML 正文有內容、四份報告操作為 EMPTY；沒有 PDF 參照或下載，不包含 OCR／影像醫療內容擷取。其餘未選取的醫囑及其他病人不在本次驗證範圍。

## 2026-10-12：0.23.1 聯合院區 PACS imgUrl 相容修正

整合系統 6.6.51／SDK 0.22.9 的 debug 保留兩次 `orders.get_pacs_study` 失敗：固定 PRQ 檢視端點均回 HTTP 200、沒有轉址，回應各含 59 個 `imgUrl` 圖片參照。原 Parser 只接受 `uid`，因此拋出 `PACS_REF_INVALID`，尚未發送 JPG 下載。此前的文字報告操作有成功摘要，但本包沒有其完整正文。

0.23.1 在禁止 socket 下只讀重解析同兩份保存的院內 HTML，現行 Parser 與 offline replay 均各取得 59 個獨立參照。原頁已由整合系統遮罩且未截斷；原 ZIP 不修改，參照及院內識別值不複製到公開 fixtures。這是既有院內回應的離線修正驗證，不能視為新版 SDK 已完成院內下載。

公開合成測試涵蓋 59 張圖片及重複參照、UID 與 imgUrl 並存清單、病歷號／檢查單號核對、已錄製 WADO 來源與查詢形狀、非法／混用參照、JSON 往返、兩種請求契約及 replay。記憶體 mock transport 經現行 Service／Runtime 確認：兩種格式均只請求固定 PRQ 檢視及圖片端點，使用當前 HID、相同 Referer，巢狀 imgUrl 完整編碼傳遞，原 UID 參數不變；缺失／錯標 MIME、截斷 JPEG 與登入 HTML 的既有檢查保留。

原整合 debug 沒有圖片二進位回應；當時下載驗證為合成 mock 與下述 localhost EXE 證據。其後新版院內 66 張圖片成功與空結果辨識缺陷已另列於上節，不改寫原 debug 的證據範圍。

同日依使用者要求建置 0.23.1 `pacs` 單檔 EXE。原始碼 CLI 與 frozen EXE 各通過十種 localhost HTTPS 情境：兩種模式並存、只有 uid、只有 imgUrl、合法查無圖片、兩種模式各自的截斷 JPEG、非法 imgUrl、偽裝成圖片的登入頁、缺失 MIME、醫囑清單 schema 失敗。正常情境各下載 59 張 imgUrl 及兩張 uid，核對 PRQ 固定代理、當前 HID、原 UID 參數、Accept／Referer、圖片原始位元組與大小／SHA-256。部分失敗後其他圖片及模式仍完成；未取得模式不列為通過，上游錯誤不以 NO_SAMPLE 掩蓋。

frozen EXE 的正常情境實際零參數啟動，確認舊 sidecar／profile 環境設定不擴大預設範圍。兩種執行方式均用實際 CLI 分析各次 ZIP，核對附件完整性與 `pacs` 重測設定；結果同時保留正文、全部圖片參照、抽樣理由及每種模式摘要。這些合成 HTTPS 測試沒有使用院內帳密、病人資料或真實 JPG，也不替代兩院各自的實際回傳。

## 2026-10-09：簽到退與打卡查詢 HAR

兩份瀏覽器 HAR 分別有 227 及 64 個 HTTP 項目。針對 PSPDPortal 的業務回應，只讀新版 Parser 可取得一份狀態、一份錄製成功回覆（含兩筆事件）及兩份日期查詢（各三筆事件）。離線 replay 對第一份列出 PARSED 1／RECORDED_ACK 1，第二份列出 PARSED 2；沒有重送任何請求。原 HAR SHA-256 均未變，原始頁及個人資訊不加入公開 fixtures。

第一份另以 SDK 的 AuthenticationAdapter 搭配記憶體 mock transport 驗證六個錄製步驟：Portal log／tree／SSO 表單、WPSAutoLogon POST、等待頁 GET 及固定狀態 GET。當次八個 SSO 欄位與錄製 payload 相符，狀態帳號核對成功；全程禁止 socket。Portal 密碼登入不在此錄製範圍，這是既有回應及次序的離線驗證，不能視為 SDK 新的院內連線成功。

打卡 POST 只有 `reqCode=setPCClockInLog`，沒有位置、序號、時間或方向參數。位置來自回應；是否依來源 IP、工作站或 Session 對照仍未知。新 HAR 的 `qryProcess`／`qryFinMachine` 回應 HTML 完全相同，表單都沒有 checked 模式；SDK 保存送出模式並讓 `reported_mode=None`，不宣稱已取得完整出勤結算或不同模式分類。

公開合成案例涵蓋 Big5、重複 row ID、合法零筆／未知表格、日期及身分不符、成功通知對應事件、有限 SSO 等待頁、readiness 不異動及打卡回覆不明不重播。院內測試器只查本人狀態及兩種模式，所有計畫排除打卡；本次未建置新 EXE，既有 0.22.9 EXE 不會自動取得此功能。完整欄位及限制見 [ATTENDANCE](ATTENDANCE.md)。

## 2026-10-08：0.22.8 DBR 院內回傳與 0.22.9 存檔優化

本輪 `dbr` ZIP 為 OK、exit code 0：23 個步驟中 21 個 OK、2 個 EMPTY，34 個原始 HTTP exchanges，沒有 ERROR／BLOCKED／MISSING／NO_SAMPLE，errors.jsonl 為空。Portal／PRQ readiness 通過；Portal TLSv1.3、PRQ TLSv1.2 相容模式，兩者憑證均有驗證。僅一次正常登入，沒有刻意錯誤密碼、Cookie 挑戰或自動重新登入。

兩種歷年醫囑清單分別 219 列、56 列，共 275 個來源列，找到並處理兩筆 DBR；清單列數不是去重後醫囑數。兩份報告各有兩份 PDF，四份共 11,355,511 bytes，存檔、下載 metadata 與原始 HTTP 回應逐檔大小／SHA-256 相同，格式邊界檢查通過。兩份較小 PDF 正是原整合 debug 的失敗檔案，SHA-256 相同；因此原 SDK 二進位誤送 HTML 密碼解析器的缺陷已有新版院內修正證據。

兩份報告頁均為 ATTACHMENT_ONLY、正文長度零；兩個 PACS 檢視器明示 NO_IMAGES，為有效空結果，沒有 JPG 可下載。PDF 是原始附件，沒有 OCR 或數值擷取。本輪只證明該病人與回傳範圍的 DBR 流程，不推論其他年份、病人或所有報告形式。

0.22.9 在禁止 socket 下重新分析原 ZIP，四份附件存檔核對及現行 Service／replay 均通過，原 ZIP SHA-256 未變。新增的存檔與統計優化只有合成及 localhost 證據，尚未以 0.22.9 EXE 院內重跑。

附件契約共用及查詢／存檔責任拆分前後，同一原 ZIP 的完整離線分析（排除 analyzer build）與重測設定完全一致。契約在 workflow 執行時才載入，維持一般 SDK import 的分層界線；此架構驗證未新增院內 HTTP 請求。

## 2026-10-08：整合專案 DBR debug 與修正

SDK 0.22.6 的整合 debug 保存兩次 `orders.download_pdf` 失敗及其完整原始回應。兩次 `/PRQWeb/Page/JSP/showPDF.jsp` 均收到 HTTP 200，PDF 格式驗證成功；Runtime 在回傳附件前一律解碼並呼叫 `parse_password_status`，在二進位內容觸發 `ParserRejectedMarkup`。0.22.7 原始碼仍可重現，離線 replay 也有同樣問題。

0.22.8 以 PDF／JPEG 檔頭隔離二進位與 HTML 檢查，原始回應在禁止 socket 下透過現行 Service 及 replay 均成功，下載位元組與 SHA-256 一致，原 ZIP 不改寫。這是對原始院內回應的離線修正驗證，不等同新版 EXE 已完成院內查詢。缺少或錯標 MIME 仍需以檔頭及完整性驗證；實際回傳登入／強制改密碼 HTML、HTTP 拒絕及登入目的 URL 仍保留原分類與有限恢復。

`dbr` 專項從兩份歷年清單發現參照並去重，預設最多八筆；沒有 DBR／PDF 樣本、未執行與上游錯誤分開，單筆錯誤仍保存其他報告及附件。原始 PDF／JPG 只保留為檔案，不包含 OCR。此修正後的 0.22.8 院內回傳已另列於上一節。

## 2026-10-05 晚間：0.22.4 院內直接 API 恢復

原 ZIP build_id=`20261005T104253Z`，107 個 ZIP 項目，其中 103 個檔案完整可讀、39 筆 capture；十步中九步 OK、一個 ERROR，exit code 1／COMPLETED_WITH_ERRORS，所有計畫步驟已執行。ERROR 是第一次刻意移除可隔離 WebMAAS JSESSIONID 後的 readiness，SDK 已分類 `WEBMAAS_SESSION_TIMEOUT`／AUTHENTICATION／HTTP 200；Portal、SectOrd 仍正常，獨立 SSO 複查及後續病人查詢成功。`errors.jsonl` 仍為空，原 issue 在 AuthCheckReport 及步驟中保留。

第二次隔離 Cookie 遺失後，EXE 直接呼叫 `sdk.patients.get_basic_info`，沒有 readiness 或 EXE 補重試。相同 SDK 操作的 capture 000033–000039 顯示：固定 GET 302，000034 為明確 timeout；接著 SectOrd 新金鑰橋接、原 `maas_QRY15` 角色 SSO、000037 新表單／token、CHECK_PAT，最後 000039 基本資料成功。診斷只有一次 `application_session_recovery_started`，同一操作以 OK 完成，整輪只在初始登入送出一次 Portal 密碼 POST。

基準、獨立 SSO 恢復後與直接 API 恢復後三份基本資料的全部結構化欄位一致；兩份 CHECK_PAT 資料亦一致。整份 raw HTML 的動態內容排除於比較，不能宣稱 HTML 完全相同。密碼通知為 EXPIRING／2／SCRIPT_LITERAL，提醒未阻止查詢。自然 TTL、強制改密碼、錯誤密碼與附件不在本輪測試。

這輪已確認 **0.22.4 在 Cookie 遺失後由公開基本資料 API 自行恢復一次 WebMAAS SSO**，同一情境不需再帶 EXE 補測。0.22.5 只讀分析修正把 000034 誤列為未解故障的問題，保留其原 timeout 與已恢復狀態，000022 的原 readiness ERROR 不變；`session_test.direct_api_recovery.status` 為 VERIFIED，另列第三份結構化資料比較。不能把此結果當成自然閒置 TTL、所有查詢或未觀察到的失敗形態均已驗證。

## 2026-10-05：0.22.3 院內 Session 回傳

原 ZIP build_id=`20261004T193223Z`，91 個檔案完整可讀，32 筆 capture；八步中七步 OK、一個 ERROR，exit code 1／COMPLETED_WITH_ERRORS。流程已跑完，錯誤為刻意移除一個可隔離 WebMAAS JSESSIONID 後的原 readiness，恢復成功仍保留。`errors.jsonl` 為空，因為這次錯誤存於回傳的 AuthCheckReport 與步驟 issue；不能只用錯誤日誌是否為空判斷測試成功。

捕獲的固定基本資料 GET 先回 302，再導向 `/webmaas/comm/pageTimeOut.do` 的 HTTP 200；原頁無查詢表單，明確顯示 `Page time out` 與重新登入提示。Portal、SectOrd 維持 OK，沒有 HTTP／網路或 TLS 失敗。原 0.22.3 記為 `WEBMAAS_QUERY_FORM_MISSING`／PARSE；0.22.4 的禁止 socket 只讀重解析將 capture 000022 辨識為 `WEBMAAS_SESSION_TIMEOUT`／AUTHENTICATION，原 ZIP 位元組及實測結果不改寫。

下一個獨立 SSO 複查成功，隨後 CHECK_PAT 與完整基本資料成功；恢復前後的全部結構化病人欄位一致，只有 raw HTML 的動態內容不同。整輪只在正常初始登入送出一次密碼 POST；恢復為 SectOrd 金鑰橋接與 WebMAAS SSO，沒有強制 Portal 重登入。原與恢復後登入報告均保存 EXPIRING／2 日，提醒未阻止查詢。沒有錯誤密碼、強制改密碼或附件測試。

這輪證實 **Cookie 遺失、明確 WebMAAS timeout 與獨立 SSO 恢復**，不證實自然閒置 TTL，也不能回溯證明舊 67 分鐘 debug 的失敗原頁相同。0.22.4 增加的是正常唯讀 API 自行有限恢復；其後的晚間院內回傳已另行完成直接 API 複驗，見上節。

## 2026-10-05：整合平台閒置後的 WebMAAS debug

平台 6.6.42／SDK 0.22.2 的 debug 包含 129 筆時序事件、19 個 SDK 操作與 45 組 HTTP；18 個操作 OK，最後 `patient_session_check` 回報 `WEBMAAS_QUERY_FORM_MISSING`。WebMAAS 最後一次成功 CHECK_PAT 到失敗約隔 67 分鐘，期間 PRQ 仍有活動。最後先通過 `auth.check`，接著固定掛號頁 GET 302 轉址，最終 HTTP 200 的 HTML 沒有任何 form，未嘗試重新登入；此時尚未發送下一個病人查詢。

這證明快取 readiness 不足以驗證閒置後的 WebMAAS 頁面。轉址目的部分遮罩，ZIP 沒有失敗 HTML 或重連後成功的原始對照；使用者回報重新連線可以查到資料，但來源 TTL、子系統失效、權限或其他錯誤頁仍無法由這份 ZIP 排除。原始檔留本機，不能將頁面缺表單直接改成 AuthExpiredError 或病人不存在。

0.22.3 與 `session` EXE 補上當次表單驗證、快取失效、有限 SSO 複查及完整原始對照；前述九種 localhost 情境只驗證機制，仍待院內回傳。

## 2026-10-04 下午：0.22.1 失敗分類院內回傳

`failures` ZIP 為 COMPLETED_WITH_GAPS、exit code 0，build_id=`20261004T031550Z`。89 步中 85 個 OK、2 個 EMPTY、2 個 NO_SAMPLE；68 個合成模擬全數通過。76 個原始 capture 經只讀重解析，沒有未恢復的 HTTP／登入／解析錯誤，原錯誤 journal 為空；預期匿名挑戰、一次錯誤密碼拒絕及已恢復的 Cookie 挑戰均依通過步驟及 capture 範圍分開。

密碼通知已直接由 EXE 分類為 EXPIRING／3／SCRIPT_LITERAL，登入、readiness、Cookie 恢復後的觀察與兩份原始登入回應一致。Portal／PRQ／SectOrd／WebMAAS 全數通過；清 Cookie 後回 HTTPS Portal 恢復一次，generation 1→2 並取得六筆目錄。自然 Session TTL 依使用者選擇未等待；本輪沒有強制改密碼頁。

正常讀取取得基本資料、二十筆掛號、二百七十八筆完整就診清單及抽樣兩份 SOAP。兩份數值各有四張表、十三列，逐欄路徑與所有資料列完全對齊；各兩個來源 NUMERIC_HEADER_SPAN_MISMATCH 保留在原表格，DataAssessment 另列 warnings，status=OK、complete=True。沒有 PARTIAL。掛號與就診筆數依樣本及條件而定，不由不同輪次的筆數差異推論功能變化。

兩個 EMPTY 分別為第二次就診的醫囑清單與唯一取回的醫囑報告；報告明示無資料、report_data_status=EMPTY，沒有 PDF／JPG 參照。兩個 NO_SAMPLE 是沒有醫囑明細參照及沒有 JPG／PACS 參照。因此密碼與數值兩項修正已有新版院內證據，PDF 按鈕修正仍僅有先前原頁只讀重解析與 localhost 證據；不將合法空報告當作該按鈕已驗證。未執行、查無病人、自然網路失敗、帳號鎖定與強制變更仍沒有本輪樣本。

## 2026-10-04：0.22.0 失敗分類院內回傳

本輪 `failures` ZIP 為 COMPLETED_WITH_GAPS、exit code 0：90 個步驟中 84 個 OK、4 個 EMPTY、2 個 NO_SAMPLE，沒有 ERROR／BLOCKED／MISSING。67 個模擬全數通過；80 個原始 HTTP exchanges 與實際資料觀察分開保存，離線沒有未恢復的執行錯誤。

匿名 PRQ 目錄請求在沒有登入、零密碼 POST 下收到院方入口轉址，SDK 分類為 AUTH_NOT_AUTHENTICATED。另一次獨立 Session 的錯誤密碼先於正確登入，只送一個密碼 POST；院方回 HTTP 200 文字拒絕頁，包含「登入失敗／帳號或密碼錯誤」，分類 PORTAL_LOGIN_REJECTED。這是該次明確拒絕，不能由此推論未知帳號、鎖定或其他登入限制。隨後 Portal／PRQ／SectOrd／WebMAAS 均通過。最後清 Cookie 的目錄查詢收到入口 302，Runtime 回 HTTPS Portal 重新登入一次，generation 1→2 並取得原目錄。此證據只證實 Cookie 遺失恢復，沒有等待自然 Session TTL。

正常查詢取得基本資料、六筆掛號、二十三筆完整就診清單及抽樣兩次門診 SOAP。第一份數值有五張表、十二列；第二份數值與醫囑合法空值，兩份 JPG 清單也明示無資料。兩份醫囑報告只有附件參照（共三個 PDF），沒有下載或 OCR。醫囑明細沒有候選參照，為 NO_SAMPLE，並非登入或資料讀取失敗。

另一個 NO_SAMPLE 為密碼通知：0.22.0 漏讀成功登入與 Cookie 恢復登入兩份原始回應的頂層「【4】日後到期」alert。0.22.1 已用同份保存頁重解析，兩份均為 EXPIRING／4／SCRIPT_LITERAL；原步驟狀態仍保留 NO_SAMPLE。原三筆 PARTIAL 分別為一份已對齊數值表的來源 colspan 警示、兩份正常 PDF 按鈕的靜態變數解析缺漏，均已由 0.22.1 修正且保留附件／原表格。未執行、查無病人、自然網路失敗、帳號鎖定及強制改密碼均沒有本輪院內樣本；不能拿模擬取代證據。

## 先前本機驗證

- 本機 0.21.0：完整 suite 執行 587 項，575 項通過、12 項私有條件測試跳過；Ruff、API 文件、公開檔案、wheel／sdist 實際封包及獨立目錄 wheel 匯入／CLI 檢查通過。測試確認合法 NotFoundError 與 HTTP 404 不混用、未知 schema 不判空、原資料及部分解析問題保留、重登入 DNS 原因可序列化、明確 SDK 因果不混入 Python 隱含 context，以及整段登入失敗於 GET 時不提示重送密碼。
- 先前 0.21.0 frozen EXE build_id=`20261003T181938Z`：七種 HTTPS localhost 情境、每輪 51 個模擬通過；原範圍沒有實際負向密碼測試。這些只代表當時的合成檢查，不能視為院內或自然 TTL 證據。
- 本機 0.20.11：完整 suite 執行 569 項，557 項通過、12 項私有條件測試跳過；Ruff、API 文件、公開檔案、wheel／sdist 實際封包與獨立目錄 wheel 匯入／CLI 檢查通過。合成測試涵蓋預設 `1A` 自動提交、SOAP／就診明細讀取續跑、歷年掃描與醫囑歷史病人狀態、不符表單及寫入後禁止整段重播。單檔 EXE 的 regression、patient、visits、soap、scans 專項 HTTPS localhost 測試通過；其中 regression 的審查情境未提供原因參數，確認自動送出一次。這些均不能取代院內回傳。
- 本機 0.20.10：完整 suite 執行 563 項，551 項通過、12 項私有條件測試跳過；Ruff、API 文件、公開內容、wheel／sdist 實際封包與獨立目錄 wheel 匯入均通過。單檔 EXE 的 HTTPS localhost 測試涵蓋有效 SSO 表單、SSO 頁缺表單後固定 GET、先 `CHECK_PAT` 再查掛號、雙帳號隔離，以及第二帳號合成登入失敗後阻斷該帳號相依步驟；原有病歷調閱審查與其他回歸情境保留。這些頁面形態是合成案例，高榮實際 SSO 是否缺表單尚無同輪 HAR 證據。
- 本機 0.20.9：完整 suite 執行 559 項，547 項通過、12 項私有條件測試跳過；Ruff、API 文件同步、公開檔案檢查、wheel／sdist 實際封包檢查及獨立目錄 wheel 匯入通過。單檔 EXE 的 HTTPS localhost 合成驗證涵蓋先獨立查 `CHECK_PAT`、再查掛號且第二次 GET 無表單的情境，結果為 `OK`；回歸 EXE 既有四種情境亦通過。院內新版結果仍待確認。
- 本機 0.20.8：完整 suite 執行 558 項，546 項通過、12 項私有條件測試跳過；Ruff、API 文件同步、公開檔案檢查、wheel／sdist 實際封包檢查及獨立目錄 wheel 匯入通過。聯合醫院掛號與調閱審查 HAR 各只讀重解析，不重送請求；`regression` 及病人查詢 EXE 通過 HTTPS localhost 合成驗證。這些均不等於新版已在院內完成查詢。
- 先前 `regression` EXE：0.20.4，查指定病歷號的基本資料、完整就診清單、最多兩份眼科 SOAP／單次數值報告、跨期間數值報告及登入醫師手術排程。有舊號眼科門診時，兩份樣本中抽一筆舊號。HTTPS localhost 已驗證舊號查詢及手填文字／空白格的眼科表格警示情境；2026-09-25 第三份院內回傳為 `OK`，實際範圍見下文。
- 本機 0.20.7：549 項合成／一般測試通過（未啟用私有資料時跳過 12 項）；啟用私有 HAR／回傳只讀回歸後 549 項全數通過。0.20.5 掃描 ZIP 原始頁重新解析為 9 筆、2 類、8 筆眼科紀錄，9 筆均有顯示日期；未重送任何醫院請求。單檔 `scans` EXE 已以 HTTPS localhost 模擬回應驗證完整分類清單、眼科樣本與 PDF 下載。Ruff、API 文件、公開內容、wheel／sdist 封存及獨立安裝後的 import／CLI 檢查通過。新版分類及組合流程的院內操作尚未驗證。
- 先前 0.20.4 的 535 項測試在啟用本機私有 HAR／回傳只讀回歸後全部通過；SOAP 專項曾另啟用私有 HAR 回歸，當時 21 項通過。先前從實際 ZIP 的原始 SOAP 離線重解析確認漏列藥囑補回，並取得一筆明示的慢性處方服藥期限；其他三筆藥囑及各筆 S／O／A+P 不變。
- 0.19.3 登入 EXE 曾通過七個 HTTPS localhost 情境，並有以下內網回傳；不得以原始碼測試宣稱新版 EXE 的所有情境已通過。

合成測試、HAR／ZIP 只讀重解析、localhost EXE、真實內網回傳是不同層級。HTTP 成功、解析成功、取得正文、下載二進位及完整擷取醫療數值也必須分開。

## 2026-09-28 掛號與病歷調閱審查修正

### 0.20.11 院內 EXE 回傳

本輪 ZIP 的 build metadata 為 SDK 0.20.11、`regression`；封包 258 個檔案完整可讀。原始執行 `OK`、exit code 0，16 個步驟全數 `OK`，`errors.jsonl` 為空；只讀重解析為 `OK`，110 個 capture 中沒有未解的 HTTP 或解析錯誤。Portal、PRQ、SectOrd、WebMAAS、OPPL 的登入目標均為 OK；其他登入目標未測。沒有套用略過憑證驗證的 TLS 模式。

PRQ 的病歷號就診查詢確實收到調閱審查頁；`run_config.json` 未提供 `access_review_reason`，SDK 在同一操作中只向固定 `EMRProcess.do` POST 一次 `saveAccessCause`／`1A`。送出的病歷號與 HID 均符合前一步病人查詢，HTTP 回應 200 且離線重解析為 `RECORDED_ACK`；之後就診清單與一份 SOAP 均成功。此證據驗證了**病人就診清單遇到審查後自動續跑**。它未自然觸發 SOAP 頁、就診明細頁或歷年掃描頁各自的審查分支，也未驗證身分證查詢遇審查。

兩組帳號的直接掛號、先查 `CHECK_PAT` 後掛號均 OK；高榮帳號各得 1 筆，聯合醫院帳號各得 17 筆。同帳號兩條流程的完整結構化結果相同，後一流程不再額外 GET 掛號表單，且各只送出一次掛號查詢 POST。兩組回應中的病歷號不同，因此筆數不能用來比較帳號權限。就診清單有 1 筆、只含一個來源病歷號；這輪未驗證舊號關係。一份 SOAP 有 S／O／A+P，沒有解析問題及掃描 PDF 參照。單次與跨期間數值報告各 5 張表、5 列，各有 3 個來源 `NUMERIC_HEADER_SPAN_MISMATCH` 警示；受警示的欄位路徑與資料列等寬，解析錯誤為 0。手術排程查詢得 48 筆，不能視為已完成手術數。

0.20.10 的前一份院內 ZIP 也為 `OK`，兩組帳號的直接與先查病人資料後掛號均成功，但沒有觸發 PRQ 調閱審查。兩份 ZIP 查詢樣本不同，不能用筆數變化判斷功能退化。兩輪均未證實舊應用的 `WEBMAAS_QUERY_FORM_MISSING` 根因，也未自然觸發 WebMAAS 缺表單備援。

### 功能設計與 HAR 證據

- 0.20.11 依使用者需求將 HAR 錄製的 `1A` 設為 PRQ 審查頁預設原因；這是應用程式遇到相同頁面的自動流程，不代表所有病歷查詢皆會出現審查。送出前需當頁仍提供 `1A` 且病歷號、HID、表單位置均一致；提交後需取得病人頁框，結果不明則停止。Runtime 在任何已嘗試的寫入後禁止同一操作因認證錯誤整段重播。新版院內 EXE 已驗證一次病歷號就診查詢遇審查後成功續跑；其他觸發位置仍待樣本。

- 0.20.10 增加 SSO 頁缺表單或 token 的一次固定 GET 備援，並用獨立 SDK Session 比較高榮與聯合醫院帳號各自的直接掛號及先 `CHECK_PAT` 再掛號。EXE 的 `registration_comparison.json` 僅記錄階段狀態、筆數與請求種類；原始 HTTP 仍保存在同輪私有 ZIP。聯合醫院 HAR 證實有效 SSO 表單路徑，原應用 debug 沒有失敗頁正文；0.20.10 與 0.20.11 的院內 ZIP 均未自然觸發缺表單備援。
- 聯合醫院帳號的應用 debug 僅顯示 `WEBMAAS_QUERY_FORM_MISSING`，沒有失敗頁原始回應。新 HAR 錄到瀏覽器 WebMAAS SSO 轉址後第一頁即有 `RSV11WForm` 與 token；其後 AJAX 病人核對與掛號 POST 均成功，掛號結果離線重解析為 12 筆。SDK 原先在 SSO 已取得該頁後又 GET 一次，現改為首次直接使用 SSO 頁並一次性消耗 token。0.20.10 與 0.20.11 院內回傳證實新版可成功查詢，但「多餘 GET 是舊失敗原因」仍只是流程差異推論，沒有舊失敗頁原始證據。
- PRQ HAR 顯示 `QueryPatientRecord.do` 回傳病歷調閱表單，選擇頁面提供的 `1A` 後，`EMRProcess.do` 回可辨識病人 context，接著取得就診清單與 SOAP。私有 HAR 只讀重解析為 23 筆就診與 8 筆 SOAP 回應；它是錄製結果，並非新版 SDK 的院內請求。0.20.8 原設計要求明確原因；0.20.11 已改為在核對病歷號、HID、表單位置及可選原因後預設自動提交一次，送出後仍需確認病人 context。合成測試覆蓋不符、選項缺少與結果不明不重送。
- 0.20.8 單檔 EXE 的 HTTPS localhost 驗證通過四種回歸情境，包含「第二次 WebMAAS GET 無表單」與「PRQ 審查後繼續 SOAP」同時出現的情境；病人查詢 EXE 的 SSO、token、分頁與錯誤續跑亦通過。所有 localhost 回應與帳號均為合成資料，院內結果仍待測。
- 0.20.9 再核對同份聯合醫院 HAR：首次 SSO 掛號表單後僅呼叫 AJAX `CHECK_PAT`，其後掛號 POST 仍使用首次 token。SDK 因此保留獨立 `get_demographics` 後的首次表單；合成與 frozen EXE 的 HTTPS localhost 測試均確認此順序沒有多餘 GET。HAR 不能證明原失敗頁內容或新版院內查詢結果。

## 2026-09-27 0.20.5 掃描 EXE 院內回傳

原始 ZIP 自我檢查通過，錄製狀態與離線分析均為 `OK`，沒有未解的登入、HTTP、Parser 錯誤或 `NO_SAMPLE`。四個掃描相關唯讀操作均有成功證據：完整就診清單 48 筆，其中 8 筆為眼科門診；EXE 預設上限抽查 6 筆眼科 SOAP，每筆各有 1 個掃描 PDF 參照。歷年掃描頁有 9 筆參照：8 筆 `RECORD` 位於「門診-記錄-眼科紀錄-空白紀錄單」類別，1 筆 `OPG` 位於「同意書-手術/麻醉-術前標示(OPH)」類別。六筆 SOAP 參照都與眼科 `RECORD` 項目相同。四份抽樣 PDF 均有有效的檔頭及結尾標記，其中一份來自術前標示 `OPG`，其餘三份由眼科就診連結發現。

上述結果證實兩條讀取路徑及抽樣 PDF 下載在此輪院內可用。重新只讀解析原始頁的可見病歷類別後，可辨識 8 筆眼科紀錄及 1 筆術前標示；因此 `OPG` 不能當作眼科類別。尚有 2 筆眼科門診未由此 EXE 查 SOAP，不能宣稱已比對每筆就診或下載歷年所有 PDF。0.20.7 的類別解析與組合流程已通過合成及原始頁只讀重解析，但原 ZIP 沒有執行新版邏輯。原始 ZIP、PDF 與分析檔僅留本機。

`OutpatientPatient.sequence_no` 已依既有門診 HAR 的 `KSCase` 顯示欄位做本機只讀核對：兩份回應分別解析出 74 與 60 筆門診列，全部取得三位數序號。合成案例另檢查前導零、畫面標記及同診間不同序號的保留。此新增欄位尚未以新版 EXE 在內網重新執行。

## 指定病歷號 SOAP 異常的診斷範圍

另一個應用回傳的 debug JSON（應用 6.6.1，SDK 0.20.0）含七筆失敗記錄、六個不同病人。每筆均在 `get_visit_cases` 的就診索引階段得到 `PRQ_CASE_PATIENT_MISMATCH`，尚未執行 SOAP 下載或結構化解析。每筆回應的病人標頭與要求病歷號一致，但解析到的連結另外含異病歷號；同一病人的兩次嘗試結果相同。該 JSON 未保存原始 HTTP 頁面，這六名病人的舊號關係並未逐一確認。新版只在可辨識的病人查詢狀態下接受正式啟用的就診列，不能把那些舊失敗當成當時完成的 SOAP。

0.20.1 增量 EXE 已在 localhost 驗證：異號連結當時會阻擋 SOAP／單次數值報告，獨立的數值歷史與手術排程仍完成。2026-09-25 的真實內網 ZIP 證實原始就診頁面有 38 個靜態啟用的 `KSCase`：22 個連結使用指定病歷號，16 個較早期連結使用另一病歷號，且不是註解、字串或未啟用分支。`QueryCaseList.do` HTTP 查詢本身成功；使用者之後確認兩個號碼屬同一人、較早紀錄使用舊號。0.20.3 在先確認 `QueryPatientRecord.do` 建立可辨識 context 後，只接受清單啟用列的歷史號碼；該 ZIP 的離線重解析取得完整 38 筆，原始號碼與就診連結均保留。原 ZIP 未發出 SOAP，因此不能宣稱舊號 SOAP 已在內網成功。

## 2026-09-25 增量 EXE 院內回傳

0.20.1 `regression` 計畫回報 `COMPLETED_WITH_ERRORS`，7 個步驟中登入、病人基本資料和手術排程為 OK；就診清單為 `PRQ_CASE_PATIENT_MISMATCH`，相依的 SOAP 及單次數值報告均標 BLOCKED。跨期間數值報告獨立完成 HTTP 查詢並取回 23 張表、131 列，但其中 4 張因單位表頭比資料欄短而標 `NUMERIC_TABLE_PARSING_ISSUES`。這 4 張原始表格的第一列表頭及資料列欄數一致，只有第二列「單位」省略尾端空白儲存格；0.20.2 的限定格式修正重新解析同一原始 HTML 後，23 張表均有與資料列等寬的 `column_paths`，原本標題、表頭和資料列完全一致。原 ZIP 的結果狀態不因此改寫，0.20.2 尚待院內複驗。

同輪手術排程查詢取得 71 筆，常用欄位及 125 種來源鍵有保留；12 筆麻醉來源空白、50 筆 `TF` 類型為 `UNCONFIRMED` 且開始時間空白，另 21 筆為 `CLOCK_TIME`。網路與 TLS 沒有阻擋這三個獨立查詢；這只證明該範圍的登入、查詢和解析，未驗證每筆畫面或來源代碼含義。

## 2026-09-25 0.20.3 增量 EXE 院內回傳

第二份 `regression` ZIP 為 `COMPLETED_WITH_ERRORS`，但登入、病人基本資料、就診清單、兩筆 SOAP、跨期間數值報告及手術排程均完成。就診清單共 38 筆，其中 22 筆使用查詢號碼、16 筆使用同一病人已確認的舊號。兩筆門診 SOAP 分別使用各自來源病歷號發出請求，均取得正文並解析 S／O／A+P 與診斷，無 SOAP 解析問題；舊號那筆含四筆診斷。這驗證了此人的舊號門診 SOAP 路徑，不代表其他人的多號關係或所有舊號端點皆已驗證。

唯一 ERROR 是目前號碼就診的單次數值報告 `NUMERIC_TABLE_PARSING_ISSUES`。三張眼科表共六列，IOP-pneumo、Va、驗光／散瞳前的 `column_paths` 均為日期、OD、OS 且與資料列等寬；其中兩張來源 HTML 將跨 OD／OS 的 `colspan` 分別標成 3、7，實際只有兩欄，Parser 保留 `NUMERIC_HEADER_SPAN_MISMATCH` 因而讓該步驟標 ERROR。這是來源合併欄宣告與實際欄數不一致，現有證據未顯示數值列遺失或眼別錯位。舊號就診的單次數值頁面未包含資料表，該步驟為 `EMPTY`，不能由此推論所有舊號報告皆無資料。跨期間數值報告另取回 23 張表、131 列，沒有解析問題；手術排程取回 71 筆。本測試啟用的登入／SSO 目標均通過，沒有 TLS 或憑證備援記錄。原始 ZIP 保留，分析檔僅存本機。

0.20.4 對同份原始 HTML 的只讀重解析確認：三張表的六列原始值、日期／OD／OS 順序和兩個來源 `NUMERIC_HEADER_SPAN_MISMATCH` 問題碼均與 0.20.3 儲存的結果相同；其中手填的 `error` 是來源儲存格內容，不由 SDK 產生。兩張眼科表符合明確的日期加 OD／OS 三欄形狀，故新版測試判定為 `numeric_warning_count=2`、`numeric_error_count=0`，不再因來源合併欄標示錯誤而宣稱無法解析。原始 ZIP 仍是當時的 `COMPLETED_WITH_ERRORS`，不能當作 0.20.4 已在院內重跑。

## 2026-09-25 0.20.4 增量 EXE 院內回傳

第三份 `regression` ZIP 為 `OK`、exit code 0，離線分析亦為 `OK`，`errors.jsonl` 為空。啟用的 Portal、PRQ、SectOrd、WebMAAS、OPPL 登入／SSO 目標均為 OK；未啟用的子系統不列為本輪驗證。38 筆就診仍為兩個來源病歷號（22 筆查詢號、16 筆舊號），兩筆門診 SOAP 均 OK。單次眼科報告三張表、六列，來源仍有兩個 `NUMERIC_HEADER_SPAN_MISMATCH`，新版摘要為 `numeric_warning_count=2`、`numeric_error_count=0`，步驟為 OK；舊號那筆單次數值頁面仍是空清單，獨立標 `EMPTY`。跨期間數值報告 23 張表、131 列，沒有解析問題；手術排程 71 筆。沒有 TLS 憑證略過或重試恢復紀錄。

同一測試病人的兩份 ZIP 逐一比對後，儲存的完整就診清單、兩筆 SOAP、兩筆單次數值結果及跨期間數值結果均完全相同；新版本沒有靠刪除手填 `error`、空白或醫療數值來取得 OK。這證明 0.20.4 對該病人及上述操作的實際院內流程，未涵蓋全部 57 個登錄查詢、其他病人的舊號關係或所有眼科表格樣式。原始 ZIP、分析檔及手動報告值僅存本機，不進公開 repo。

## 9/21 多病人 SOAP 第一份內網回傳

2026-09-23 回傳狀態 `COMPLETED_WITH_ERRORS`。9/21 門診清單 106 筆，其中回傳醫師欄可核對為專屬 34 筆、共用 72 筆；測試選 8 個不同病歷號。6 份就診清單完成，2 份因原始清單含異病歷號連結而回 `PRQ_CASE_PATIENT_MISMATCH`，SDK 因此沒有跟隨那些連結。另有 2 名掛號病人無匹配的當日門診就診，保留 `NO_SAMPLE`。4 名病人各取得 1 份 SOAP。

這 4 份 SOAP 都辨識到 S、O、A+P 與診斷，且原始 ZIP 沒有 `parsing_issues`；3 份有檢查醫囑摘要。原 ZIP 僅列 3 份有藥囑摘要，但第 4 份其實在原始回應中有藥囑表，前面多一行連續處方說明，舊解析器只檢查文字區塊第一行而漏列。修正後直接重解析原始 HTTP 回應，該份藥囑由 0 筆補為 1 筆，並取得該行明示的一筆慢性處方服藥期限；四份均辨識到藥囑摘要，S／O／A+P 及其餘三份藥囑未變。**原 ZIP 的 `OK` SOAP 步驟不能單獨證明每個摘要都已完整辨識；新版實測見下節。**

## 9/21 多病人 SOAP 第二份內網回傳

2026-09-23 22:38 的修正後 EXE 回傳 `COMPLETED_WITH_ERRORS`：32 個步驟中 28 個 OK、2 個 ERROR、2 個 NO_SAMPLE。Portal 與 PRQ 登入、TLS 連線均成功，兩個來源均維持 HTTPS 與憑證驗證。門診清單仍為 106 筆，專屬 34 筆、共用 72 筆，抽樣 8 名不同病人。4 份 SOAP 均取得 S、O、A+P、診斷與藥囑，3 份有頁面列印的醫囑摘要；其中 1 份正確取得慢性處方的服藥期限。四份原始 HTTP 回應在本機重解析後與 EXE 保存的結構化 JSON 一致，均無 `parsing_issues`。分開的 A／P 欄位空白是來源使用合併 A+P，並非漏抓；沒有醫囑摘要的那筆也不能推論沒有其他醫囑。

兩個 ERROR 都是 `PRQ_CASE_PATIENT_MISMATCH`：原始就診清單的啟用資料列分別含 2 筆及 1 筆異病歷號連結；當時 SDK 拒絕整份清單，沒有對那些連結繼續查詢。兩個 NO_SAMPLE 是掛號清單與實際同日同科別門診就診不相符：一名當日有其他科別門診，一名沒有當日就診。當時離線僅以同病歷號連結診斷時，其中一個受阻樣本可能有 1 筆符合條件的就診；這不是已完成的 SOAP 查詢。0.20.3 新規則不改寫該輪結果。

## 最近的登入與人事實測

0.19.3 回傳為 COMPLETED_WITH_GAPS：40 個步驟通過（20 個內建模擬、20 個實際步驟），1 個 NO_SAMPLE，沒有未恢復的執行錯誤。

| 路徑 | 內網證據 | 限制 |
| --- | --- | --- |
| 正常登入／SSO | Portal、PRQ、SectOrd、WebMAAS、OPPL、AUDIT、手術紀錄、審查、人事共九個目標 OK | SSO 成功不等於各服務全部資料查詢通過 |
| Session 重用／恢復 | 重複登入沒有增加請求；清 Cookie 後偵測入口轉址，登入世代由 1 變成 2，原 PRQ 文件目錄查詢再次取得六筆 | 受控 Cookie 遺失已有證據；自然 TTL、其他子系統與病人 context 的恢復未在本輪逐一測試 |
| 錯誤帳密辨識 | 明確登入與按需查詢兩條路徑，各一次錯誤密碼 POST，均回報 PORTAL_LOGIN_REJECTED，無額外密碼重送 | 未取得實際帳號鎖定、密碼到期或其他拒絕頁面的樣本 |
| 人事查詢 | 取得八個職稱、73 個單位；精確卡號、員工編號、姓名及「職稱加員工編號」各取得本人資料 | 全目錄另有 HAR 的 323 筆解析證據；人員明細未錄製 |
| 單位／包含下層單位 | 表單與人事資料均有單位，但 0.19.3 測試器未對應含代碼的標籤，因此沒有送出查詢 | 0.19.4 已離線確認能唯一對應；兩種條件仍未內網驗證，不把舊 NO_SAMPLE 改成實測成功 |
| TLS 自動相容 | 兩次匿名探測 TLS EOF 均恢復；所有套用模式保留 HTTPS 與憑證驗證 | 協定切換、限定來源的憑證備援與嚴格模式另有 localhost 真實 TLS 握手測試 |

原始錯誤回應仍保留：只將已完成且 capture 範圍相符的負向登入列為預期拒絕；網路重試只在同一 request_group_id 有後續 HTTP 時標為恢復。後續 Parser／HTTP 錯誤不能被覆蓋。

## 其他功能既有證據

最近登入專項僅對三個原子查詢取得非空資料，其他 54 個未在該輪重跑；下表保留各自已有的證據。

| 路徑 | 已有證據 | 限制 |
| --- | --- | --- |
| 病人基本資料、掛號、門診、SOAP、醫囑 | 多次內網回傳取得資料 | 空結果不代表已取得非空樣本；掛號不等於當日就診 |
| 結構化 SOAP | 歷史 HAR 可辨識 S／O／跨列 A+P；9/23 第二份修正後 EXE 回傳的 4 筆 SOAP 均有 S／O／A+P、診斷及藥囑，其中 1 筆正確結構化慢性處方期限；0.20.3 另有一筆舊號門診 SOAP 取得 S／O／A+P 與診斷。 | 另兩名病人的異號清單在舊版當時阻擋後續 SOAP，未以新版逐一複驗。摘要不是完整醫囑，ICD 版本與主次不推論，詳見 [SOAP](SOAP.md) |
| 病歷號／病人身分證 → 就診清單 | 0.17.2／0.18.0 兩條輸入清單一致，身分證來源成功串接門診 SOAP／醫囑；0.20.3 院內回傳取得 38 筆同病人新舊號就診並沿舊號取得一筆門診 SOAP | 舊號醫囑及其他端點尚待抽樣；其他病人的舊號關係不由姓名或日期推斷 |
| 就診日期、類別、科別、醫師姓名篩選 | 0.17.1／0.17.2／0.18.0 內網欄位及組合篩選一致 | 就診清單有 O／A／E，不代表住院／急診 SOAP 或醫囑端點已支援 |
| 就診醫師卡號 | 0.18.1 用原回應修正互斥分支，離線取回住院／急診的實際 vsNo | 門診來源仍空白；以人事卡號轉姓名再篩選是另一路徑，同名仍需核對 |
| 眼科醫囑 PDF／JPG | 0.12.0 內網取得 DBR PDF 與 JPG | 未實作 OCR／PDF 數值擷取 |
| 門診掃描病歷 PDF | HAR 離線重解析找到單次 SOAP 與歷年掃描兩條參照；0.20.5 院內 EXE 取得 6 筆眼科 SOAP 掃描連結、9 筆歷年參照及 4 份完整 PDF。新版只讀解析可由頁面病歷類別辨識 8 筆眼科 `RECORD` 與 1 筆術前標示 `OPG` | 兩份 PDF 專項 HAR 無 network entry；EXE 只抽 6／8 筆眼科就診及 4 份 PDF。0.20.7 分類及全數組合流程尚未內網實測，見 [SCANNED_RECORDS](SCANNED_RECORDS.md) |
| 數值表格與眼科檢查 | 0.20.4 院內單次眼科報告取得 IOP、Va、驗光／散瞳前三張表、六列；日期／OD／OS 逐欄路徑均對齊，手填 `error` 仍在原欄。跨期間報告另有 23 張、131 列，無解析問題 | 兩張眼科表的原始 `colspan` 超過實際 OD／OS 欄數，來源問題碼保留並計為可恢復警示；舊號單次報告為空；不轉換為臨床數值型別，見 [NUMERIC_REPORTS](NUMERIC_REPORTS.md) |
| 手術碼案例、手術紀錄 PDF | 0.15.1 內網取得清單、紀錄與 PDF | 特定醫師、代碼與期間的抽樣，不代表全部條件 |
| 病人歷史手術、紀錄 PDF | 0.15.1 內網列出參照並抽測 PDF | 不是已下載所有歷史檔案；未知按鈕保留解析問題 |
| 審查 OAuth、案件、四種明細 | 0.15.1 內網沿用 Portal Session 取得案件與抽樣明細 | 附件／PACS 為清單，未實作本體下載；未逐案抓完全部明細 |
| MIS 績點／專勤工作獎金 | 0.15.1 取得 HTML／文字；0.16.0 以同一回傳修正巢狀主表解析 | 新解析為離線驗證；MIS 獨立密碼不套用主系統自動重登入 |
| 手術排程表單 | 合成／HAR 流程驗證 | 最近測試病人沒有既有排程樣本 |
| 手術排程清單 | 兩份錄製 HAR 共 70 筆資料只讀重解析；0.20.1 院內另取回 71 筆，網頁常用欄位及完整來源列均保留，50 筆 `TF` 未定時間均不回傳假開始時間 | 12 筆麻醉來源空白；來源狀態代碼尚無業務對照；原始列含個資及院內識別資訊，見 [SURGERY_SCHEDULE](SURGERY_SCHEDULE.md) |
| 最近七天門診 → 實際就診 → SOAP | 組合流程與合成測試存在 | 未由最近內網回傳完成整個組合流程 |
| 新增／編輯／取消排程、同意書提交 | HAR 與合成回應識別 | EXE 排除異動，未宣稱正式寫入全面驗證 |

NO_SAMPLE 只表示該項缺少可用測試輸入或樣本，不是錯誤根因。只有缺口時分析器回傳 COMPLETED_WITH_GAPS、exit code 0；實際 HTTP、登入或解析錯誤仍回報錯誤。原件位於本機 data，較早的失敗不會被新解析覆寫。
