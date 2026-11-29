# Multi-Stage Phishing Attack Chain Investigation Using Splunk

使用 Splunk 進行多階段釣魚攻擊鏈調查

<br/>

---------

<h2>Outline｜調查簡介</h2>

This project demonstrates a structured Security Operations Center (SOC) investigation of a multi-stage phishing attack using the TryHackMe SOC Simulator scenario "Phishing Unfolding", Splunk, an Analyst VM, and the TryDetectThis threat intelligence tool.

本專題透過 TryHackMe SOC Simulator 的「Phishing Unfolding」情境，結合 Splunk、Analyst VM 與 TryDetectThis 威脅情報工具，展示一套針對多階段釣魚攻擊的結構化安全營運中心 (SOC) 調查流程。

The scenario generated 36 alerts, most of which were low-severity process and external email detections caused by routine activity. Initial triage was performed to separate background noise from related suspicious activity, and the alerts linked to the CEO's workstation were grouped into four investigation cases according to attack stage: initial access, execution and discovery, collection, and exfiltration.

本次情境共產生 36 筆警報，其中大多數是由日常活動觸發的低嚴重度程序與外部郵件警報。調查首先區分背景雜訊與彼此關聯的可疑活動，並將與 CEO 工作站相關的警報依攻擊階段整理為四個調查案例：初始存取、執行與偵察、資料收集，以及資料外洩。

The investigation correlated email, Sysmon, and PowerShell logs in Splunk by host, process ID, and timestamp, and supplemented the SIEM evidence with static analysis of the phishing attachment and threat intelligence lookups in the Analyst VM. This made it possible to reconstruct the full attack chain, from a spear-phishing email with a disguised LNK file, through a reverse shell over an ngrok tunnel, host and domain reconnaissance with PowerView, and the collection of files from a financial records share, to the exfiltration of the archived data over DNS.

調查過程在 Splunk 中依主機、程序 ID 與時間戳記關聯電子郵件、Sysmon 與 PowerShell 日誌，並在 Analyst VM 中對釣魚附件進行靜態分析與威脅情報查詢，以補充 SIEM 證據。藉此重建完整的攻擊鏈：從夾帶偽裝 LNK 檔案的魚叉式釣魚郵件開始，經由 ngrok 通道建立反向 Shell，使用 PowerView 進行主機與網域偵察，從財務紀錄共用資料夾收集檔案，最後將壓縮後的資料透過 DNS 外洩。

Beyond identifying malicious activity, the project focuses on evidence-based correlation across multiple data sources, recognising evidence limitations and data quality issues, identifying detection gaps, distinguishing threat intelligence reputation from observed behaviour, and producing SOC case reports that support escalation to incident response.

除了識別惡意活動之外，本專題也著重於跨資料來源的證據關聯、辨識證據限制與資料品質問題、找出偵測缺口、區分威脅情報信譽與實際觀察到的行為，以及撰寫能支援升級至事件應變團隊的 SOC 案例報告。

<br/>

---------

<h2>👥 Employee Asset Inventory｜員工資產清單</h2>


| Name | Role | Email | Logged-in Host |
|------|------|-------|----------------|
| Michael Ascot | CEO <br/>執行長| michael.ascot@tryhatme.com | win-3450 |
| Sophie J | HR <br/>人力資源部| sophie.j@tryhatme.com | win-3461 |
| Michelle Smith | Legal <br/>法務部| michelle.smith@tryhatme.com | win-3459 |
| Roger Fedora | Marketing <br/>行銷部| roger.fedora@tryhatme.com | win-3460 |
| Yani Zubair | IT <br/>資訊部| yani.zubair@tryhatme.com | win-3449 |
| Miguel O'Donnell | Sales <br/>業務部| miguel.odonnell@tryhatme.com | win-3451 |
| Cain Omoore | Sales <br/>業務部| cain.omoore@tryhatme.com | win-3452 |
| Kyra Flores | Sales <br/>業務部| kyra.flores@tryhatme.com | win-3453 |
| Amna Espinoza | Sales <br/>業務部| amna.espinoza@tryhatme.com | win-3454 |
| Ashwin Johnston | Sales <br/>業務部| ashwin.johnston@tryhatme.com | win-3455 |
| Safa Prince | Sales <br/>業務部| safa.prince@tryhatme.com | win-3456 |
| Diego Summers | Sales <br/>業務部| diego.summers@tryhatme.com | win-3457 |
| Armaan Terry | Sales <br/>業務部| armaan.terry@tryhatme.com | win-3458 |

<br/>

---------
<h2>Investigation Workflow｜調查工作流程</h2>

[Alert Intake & Triage (警報接收與初判)]
* Review the alert queue, alert details, and detection logic<br/>
  檢視警報佇列、警報詳情與偵測邏輯<br/>
* Separate background noise from related suspicious alerts<br/>
  區分背景雜訊與彼此相關的可疑警報<br/>
* Group related alerts into cases by attack stage<br/>
  依攻擊階段將相關警報整理為調查案例<br/>
<br/>
<br/>

[Context Enrichment via SIEM (SIEM 擴展調查)]
* Define the log time range and available data sources<br/>
  確認日誌時間範圍與可用資料來源<br/>
* Correlate email, Sysmon, and PowerShell logs by host, process ID, and timestamp<br/>
  依主機、程序 ID 與時間戳記關聯郵件、Sysmon 與 PowerShell 日誌<br/>
* Trace parent-child process relationships and build the attack timeline<br/>
  追蹤父子程序關係並建立攻擊時間軸<br/>
<br/>
<br/>

[Artifact Analysis & Threat Intelligence (檔案分析與威脅情報)]
* Perform static analysis of the phishing attachment in the Analyst VM<br/>
  在 Analyst VM 中對釣魚附件進行靜態分析<br/>
* Decode and reconstruct exfiltrated data<br/>
  解碼並重建外洩資料<br/>
* Check indicators with TryDetectThis<br/>
  使用 TryDetectThis 查詢入侵指標<br/>
<br/>
<br/>

[Classification, Escalation & Reporting (分類、升級與報告)]
* Classify each case as True Positive or False Positive<br/>
  將各案例分類為真陽性或誤報<br/>
* Determine escalation and remediation requirements<br/>
  判斷升級與補救需求<br/>
* Document evidence, limitations, and indicators in case reports<br/>
  在案例報告中記錄證據、限制與入侵指標<br/>

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>


| Category (分類) | Tools / Concepts (工具 / 概念) |
| --- | --- |
| SOC Operations <br/>SOC 安全營運 | Alert triage, alert ownership, case investigation <br/>警報分類、警報接手、案例調查 |
| SIEM Investigation <br/>SIEM 調查 | Splunk Enterprise, SPL (stats, table, sort, eval, time-bounded searches) <br/>Splunk Enterprise、SPL (stats、table、sort、eval、限定時間範圍的查詢) |
| Security Telemetry <br/>安全遙測資料 | Email logs, Sysmon, PowerShell Module Logging and Script Block Logging <br/>電子郵件日誌、Sysmon、PowerShell 模組日誌與腳本區塊日誌 |
| Alert Prioritization <br/>警報優先排序 | Severity filtering, rule-name context, noise identification <br/>嚴重度篩選、規則名稱情境、雜訊辨識 |
| Event Correlation <br/>事件關聯 | Host, process ID, and parent-child process correlation, attack timeline reconstruction <br/>主機、程序 ID 與父子程序關聯、攻擊時間軸重建 |
| Endpoint Analysis <br/>端點分析 | Sysmon Event ID 1, 11, 15, process tree analysis <br/>Sysmon 事件 ID 1、11、15、程序樹分析 |
| Static File Analysis <br/>靜態檔案分析 | Get-FileHash, Expand-Archive, Format-Hex, file signature (magic bytes) verification <br/>Get-FileHash、Expand-Archive、Format-Hex、檔案標頭 (magic bytes) 驗證 |
| Data Decoding <br/>資料解碼 | Base64 decoding, ZIP archive reconstruction from DNS query chunks <br/>Base64 解碼、從 DNS 查詢片段重建 ZIP 壓縮檔 |
| Threat Intelligence <br/>威脅情報 | TryDetectThis URL, domain, and file reputation analysis <br/>TryDetectThis URL、網域與檔案信譽分析 |
| Attack Techniques <br/>攻擊手法 | Spear-phishing, LNK double extension, reverse shell (powercat, ngrok), PowerView, SMB share collection, DNS exfiltration <br/>魚叉式釣魚、LNK 雙重副檔名、反向 Shell (powercat、ngrok)、PowerView、SMB 共用資料收集、DNS 資料外洩 |
| Indicators of Compromise <br/>入侵指標 | Domains, URLs, file names, file hashes, command lines, file paths <br/>網域、URL、檔案名稱、檔案雜湊值、命令列、檔案路徑 |
| Threat Framework <br/>威脅框架 | MITRE ATT&CK technique mapping <br/>MITRE ATT&CK 技術對應 |
| Incident Classification <br/>事件分類 | True Positive, False Positive <br/>真陽性、誤報 |
| Incident Escalation <br/>事件升級 | Attack chain correlation, escalation decision, remediation planning <br/>攻擊鏈關聯、升級判斷、補救規劃 |
| Case Reporting <br/>案例報告 | 5Ws, affected entities, attack indicators, evidence limitations, attacker objectives <br/>5W 分析、受影響實體、攻擊指標、證據限制、攻擊者目的 |


<br/>



---------


<h2>Materials and Methods｜材料與方法</h2>

[Environment (環境)]
* TryHackMe SOC Simulator - Phishing Unfolding<br/>
  SOC 模擬調查平台<br/>
* Splunk Enterprise<br/>
  安全事件與日誌調查平台<br/>
* Analyst VM - Windows<br/>
  SOC 分析師虛擬機<br/>
* TryDetectThis<br/>
  URL、網域與檔案威脅情報工具<br/>
* Employee and Asset Inventory<br/>
  員工與資產清單<br/>
* Corporate Domain: tryhatme.com<br/>
  公司網域<br/>
* Alert Queue and Case Reporting Interface<br/>
  警報佇列與案例報告介面<br/>
<br/>
<br/>

[Available Data Sources (可用資料來源)]
* Email Logs - 104 events<br/>
  電子郵件日誌 - 104 筆<br/>
* Sysmon Logs - 147 events<br/>
  Sysmon 端點日誌 - 147 筆<br/>
* PowerShell Logs - 62 events<br/>
  PowerShell 日誌 - 62 筆<br/>
* Log Time Range: 2026-11-12 11:05:53 - 11:46:02 UTC<br/>
  日誌時間範圍：2026-11-12 11:05:53 - 11:46:02 UTC<br/>
* No firewall, DNS, or file server logs were available<br/>
  無防火牆、DNS 或檔案伺服器日誌<br/>
<br/>
<br/>

[Investigation Activities (調查活動)]
* Review SOC documentation, handover notes, and the alert triage playbook<br/>
  檢視 SOC 文件、交接紀錄與警報分類手冊<br/>
* Review the alert queue and separate background noise from related alerts<br/>
  檢視警報佇列並區分背景雜訊與相關警報<br/>
* Group related alerts into investigation cases by attack stage<br/>
  依攻擊階段將相關警報整理為調查案例<br/>
* Define the log time range and available data sources in Splunk<br/>
  在 Splunk 中確認日誌時間範圍與可用資料來源<br/>
* Trace the phishing email to attachment execution on the endpoint<br/>
  追蹤釣魚郵件至端點上的附件執行<br/>
* Reconstruct parent-child process relationships of the attacker sessions<br/>
  重建攻擊者工作階段的父子程序關係<br/>
* Correlate Sysmon events with PowerShell module and script block logs<br/>
  關聯 Sysmon 事件與 PowerShell 模組及腳本區塊日誌<br/>
* Identify and correct missed events caused by inconsistent field formats<br/>
  辨識並修正因欄位格式不一致而遺漏的事件<br/>
* Perform static analysis of the phishing attachment in the Analyst VM<br/>
  在 Analyst VM 中對釣魚附件進行靜態分析<br/>
* Decode DNS query chunks and reconstruct the exfiltrated archive<br/>
  解碼 DNS 查詢片段並重建外洩的壓縮檔<br/>
* Validate indicators with TryDetectThis<br/>
  使用 TryDetectThis 驗證入侵指標<br/>
* Classify alerts and assess escalation and remediation requirements<br/>
  分類警報並評估升級與補救需求<br/>
* Document affected entities, timeline, indicators, and evidence limitations<br/>
  記錄受影響實體、時間軸、入侵指標與證據限制<br/>
* Submit case reports and close investigated alerts<br/>
  提交案例報告並關閉已完成調查的警報<br/>

<br/>

---------

<h2>Initial Triage & Prioritization｜初步警報分類與優先排序</h2>

<p align="center">
<b>Initial SOC Alert Queue<br/> (初始 SOC 警報佇列)</b><br/>
<img src="https://i.imgur.com/6LQPemK.jpeg" height="80%" width="80%" alt="Initial SOC Alert Queue 1035-1018"/>
<img src="https://i.imgur.com/noSlYpe.jpeg" height="80%" width="80%" alt="Initial SOC Alert Queue 1017-1000"/>
<br />
* 36 alerts, mostly Low-severity noise from broad rules.<br/>36 筆警報，多數為涵蓋範圍較廣的規則所產生的 Low 嚴重度雜訊<br/>
* All High and Medium alerts came from win-3450 (CEO); Low alerts 1005 and 1020 were also included for their specific rule names.<br/>所有 High 與 Medium 警報皆來自 win-3450 (CEO)；Low 嚴重度的 1005 與 1020 因規則名稱具體而一併納入<br/>
<br />
<br />
<b>Case A: Alert 1005 - Invoice-Themed Phishing Attachment<br/> (Case A：發票主題釣魚附件)</b><br/>
<img src="https://i.imgur.com/HDds4pS.jpeg" height="80%" width="80%" alt="Alert 1005"/>
<br />
* The only external email with an attachment, using urgency and legal threats against the CEO.<br/>唯一夾帶附件的外部郵件，以急迫性與法律威脅施壓 CEO<br/>
<br />
<br />
<b>Case B: Alert 1020 - PowerShell Script in Downloads Folder<br/> (Case B：Downloads 資料夾中的 PowerShell 腳本)</b><br/>
<img src="https://i.imgur.com/5YcjOWS.jpeg" height="80%" width="80%" alt="Alert 1020"/>
<br />
* An AD reconnaissance tool appeared on the same host as the phishing recipient.<br/>AD 偵察工具出現在釣魚郵件收件者的同一台主機上<br/>
<br />
<br />
<b>Case C: Alerts 1022, 1023, 1024 - File Share Access and Data Staging<br/> (Case C：檔案共用存取與資料暫存)</b><br/>
<img src="https://i.imgur.com/0xiDZZ3.jpeg" height="80%" width="80%" alt="Alerts 1022, 1023 and 1024"/>
<br />
* All three were started by the same PowerShell process (PID 3728) within one minute, copying a financial share to a folder named "exfiltration".<br/>三筆皆在 1 分鐘內由同一個 PowerShell 程序 (PID 3728) 啟動，將財務共用資料夾複製到名為「exfiltration」的資料夾<br/>
<br />
<br />
<b>Case D: Alerts 1025-1034 - DNS Exfiltration<br/> (Case D：DNS 資料外洩)</b><br/>
<img src="https://i.imgur.com/c5SbxAV.jpeg" height="80%" width="80%" alt="Alerts 1025-1034"/>
<br />
* The only High alerts, all within one minute and using Base64-like subdomains, consistent with DNS exfiltration.<br/>唯一的 High 警報，全部在 1 分鐘內觸發且子網域類似 Base64，符合 DNS 外洩特徵<br/>
<br />
<br />
<b>Noise Example: Alert 1019 - Benign taskhostw Process<br/> (雜訊範例：良性 taskhostw 程序)</b><br/>
<img src="https://i.imgur.com/M0Hb8k2.jpeg" height="80%" width="80%" alt="Alert 1019"/>
<br />
* A routine Windows key roaming task on an unrelated host, shown as a representative noise example.<br/>無關主機上的 Windows 例行金鑰漫遊排程工作，作為雜訊的代表範例<br/>
<br />
<br />
* All four cases shared the same host and user, so they were investigated as one attack chain starting from Case A.<br/>四個案例都屬於同一台主機與使用者，因此從 Case A 開始，以單一攻擊鏈進行調查<br/>
<br />
<br />

---------

<h2>Case Investigation｜案例調查</h2>

<p align="center">
<b>Case A1-Phishing Email Scope Review<br/> (釣魚郵件影響範圍檢視)</b><br/>
<img src="https://i.imgur.com/izLkU0s.jpeg" height="80%" width="80%" alt="Phishing Email Scope Review"/>
<br />
* Single recipient and no reply, indicating a targeted email to the CEO.<br/>僅有單一收件者且無回覆，顯示為鎖定 CEO 的目標式釣魚郵件<br/>
<br />
<br />
<b>Case A2-Malicious Attachment Opened on Endpoint<br/> (惡意附件於端點上開啟)</b><br/>
<img src="https://i.imgur.com/E5JuMNs.jpeg" height="80%" width="80%" alt="Malicious Attachment Opened on Endpoint"/>
<br />
* Outlook saved the ZIP about 20 minutes after delivery, confirming the CEO opened the attachment.<br/>Outlook 於郵件送達約 20 分鐘後存下 ZIP，確認 CEO 開啟了附件<br/>
* invioce.pdf.lnk was extracted via the Windows ZIP viewer, using a double extension to pose as a PDF.<br/>invioce.pdf.lnk 經由 Windows ZIP 檢視器取出，以雙重副檔名偽裝成 PDF<br/>
<br />
<br />
<b>Case A3-Malicious LNK Execution and Reverse Shell<br/> (惡意捷徑執行與反向 Shell 連線)</b><br/>
<img src="https://i.imgur.com/aE1XZzT.jpeg" height="80%" width="80%" alt="Malicious LNK Execution and Reverse Shell"/>
<br />
* The same Explorer process (PID 3180) launched PowerShell one second after extraction, linking the LNK to execution.<br/>同一個 Explorer 程序 (PID 3180) 在取出檔案 1 秒後啟動 PowerShell，連結 LNK 與執行行為<br/>
* powercat was loaded in memory to open a reverse shell through an ngrok tunnel.<br/>powercat 在記憶體中載入，透過 ngrok 通道建立反向 Shell<br/>
<br />
<br />
<b>Case A4-Reverse Shell Connection Confirmed in PowerShell Logs<br/> (PowerShell 日誌確認反向 Shell 連線成功)</b><br/>
<img src="https://i.imgur.com/19vqyzS.jpeg" height="80%" width="80%" alt="Reverse Shell Connection Confirmed in PowerShell Logs"/>
<br />
* With no network logs available, powercat's own output confirmed the connection succeeded.<br/>在缺少網路日誌的情況下，由 powercat 本身的輸出確認連線成功<br/>
* Identical timestamps mean the displayed order is not the execution order.<br/>時間戳記相同，顯示順序不代表實際執行順序<br/>
<br />
<br />
<b>Case A5-Static Analysis of Malicious LNK Attachment<br/> (惡意捷徑附件之靜態分析)</b><br/>
<img src="https://i.imgur.com/oY9z3dw.jpeg" height="80%" width="80%" alt="Static Analysis of Malicious LNK Attachment"/>
<br />
* The file lacked the LNK signature (4C 00 00 00) and was plain text in this simulation.<br/>檔案缺少 LNK 標頭 (4C 00 00 00)，在此模擬環境中為純文字檔<br/>
* Its content matched the command in Case A3, confirming the attachment as the reverse shell source.<br/>內容與 Case A3 的指令一致，確認附件即為反向 Shell 的來源<br/>
<br />
<br />
<b>Case B1-Host Discovery via Attacker PowerShell Session<br/> (攻擊者 PowerShell 工作階段之主機偵察)</b><br/>
<img src="https://i.imgur.com/MWblfS8.jpeg" height="80%" width="80%" alt="Host Discovery via Attacker PowerShell Session"/>
<br />
* PID 9060 appeared 3 seconds after the reverse shell and ran a hands-on-keyboard discovery sequence before dropping PowerView.<br/>PID 9060 於反向 Shell 建立 3 秒後出現，執行人工偵察指令後放置 PowerView<br/>
* No process creation event exists for PID 9060, so its origin is inferred from timing.<br/>日誌中沒有 PID 9060 的程序建立事件，其來源係依時間關係推論<br/>
<br />
<br />
<b>Case B2-PowerView Loaded for Domain Discovery<br/> (載入 PowerView 進行網域偵察)</b><br/>
<img src="https://i.imgur.com/U4ppyCN.jpeg" height="80%" width="80%" alt="PowerView Loaded for Domain Discovery"/>
<br />
* The ExecutionPolicy Bypass session matches the first appearance of PID 3728 one second later.<br/>繞過執行原則的工作階段，與 1 秒後首次出現的 PID 3728 相符<br/>
* PowerView's LDAP computer enumeration ran about one minute before FILESRV-01 was accessed.<br/>PowerView 的 LDAP 電腦列舉在存取 FILESRV-01 約 1 分鐘前執行<br/>
<br />
<br />
<b>Case C1-Initial File Share Activity Query<br/> (檔案共用活動初步查詢)</b><br/>
<img src="https://i.imgur.com/vmulFEb.jpeg" height="80%" width="80%" alt="Initial File Share Activity Query"/>
<br />
* Robocopy from Alert 1023 was missing, showing the query was incomplete.<br/>Alert 1023 的 Robocopy 未出現，顯示查詢結果不完整<br/>
<br />
<br />
<b>Case C2-Corrected Query for Inconsistent PID Format<br/> (PID 格式不一致之修正查詢)</b><br/>
<img src="https://i.imgur.com/3iUpwbb.jpeg" height="80%" width="80%" alt="Corrected Query for Inconsistent PID Format"/>
<br />
* The parent PID was stored as "3,728" for Robocopy; querying both formats recovered the missing event.<br/>Robocopy 的父程序 PID 被存為「3,728」，同時查詢兩種格式後找回遺漏的事件<br/>
* Map, copy from Z:\, and disconnect completed within 58 seconds.<br/>掛載、從 Z:\ 複製、卸載在 58 秒內完成<br/>
<br />
<br />
<b>Case C3-Staged Sensitive Files and Archive Creation<br/> (暫存之敏感檔案與壓縮檔建立)</b><br/>
<img src="https://i.imgur.com/AXjk06V.jpeg" height="80%" width="80%" alt="Staged Sensitive Files and Archive Creation"/>
<br />
* The staging folder was created 7 seconds before the share was mapped, indicating planned collection.<br/>暫存資料夾比掛載共用資料夾早 7 秒建立，顯示為有計畫的資料收集<br/>
<br />
<br />
<b>Case D1-DNS Exfiltration via nslookup<br/> (透過 nslookup 進行 DNS 資料外洩)</b><br/>
<img src="https://i.imgur.com/dO8EMR5.jpeg" height="80%" width="80%" alt="DNS Exfiltration via nslookup"/>
<br />
* The "UEsDB" chunk decodes to the ZIP signature "PK\x03\x04", linking the queries to exfilt8me.zip.<br/>「UEsDB」片段解碼為 ZIP 標頭「PK\x03\x04」，將查詢與 exfilt8me.zip 連結<br/>
* Shared timestamps prevented recovering the chunk order from Sysmon alone.<br/>時間戳記相同，僅憑 Sysmon 無法還原片段順序<br/>
* Redacted chunks contain the simulator flag.<br/>遮蔽的片段為模擬器 flag<br/>
<br />
<br />
<b>Case D2-Full Exfiltration Sequence in PowerShell Logs<br/> (PowerShell 日誌中的完整外洩序列)</b><br/>
<img src="https://i.imgur.com/VeUzeG9.jpeg" height="80%" width="80%" alt="Full Exfiltration Sequence in PowerShell Logs"/>
<br />
* 18 lookups were logged, but Sysmon captured only 10, leaving 8 undetected.<br/>共記錄 18 次查詢，但 Sysmon 僅捕捉到 10 次，有 8 次未被偵測<br/>
* Reassembling the first 16 chunks in loop order produced a valid ZIP containing the two files from Case C3.<br/>依迴圈順序重組前 16 個片段，得到內含 Case C3 兩個檔案的有效 ZIP<br/>
<br />
<br />
<b>Case E1-URL and Domain Reputation Check<br/> (URL 與網域信譽查詢)</b><br/>
<img src="https://i.imgur.com/fHe7cos.jpeg" height="80%" width="80%" alt="URL and Domain Reputation Check"/>
<br />
* All indicators were CLEAN despite confirmed malicious behaviour; legitimate services (GitHub, ngrok) were abused.<br/>儘管已確認惡意行為，所有指標仍為 CLEAN；攻擊者濫用了 GitHub、ngrok 等合法服務<br/>
<br />
<br />
<b>Case E2-File Reputation Check of LNK Attachment<br/> (捷徑附件之檔案信譽查詢)</b><br/>
<img src="https://i.imgur.com/8ZVAmgt.jpeg" height="80%" width="80%" alt="File Reputation Check of LNK Attachment"/>
<br />
* Classified as MALICIOUS; the octet-stream file type is consistent with Case A5.<br/>判定為 MALICIOUS，octet-stream 檔案類型與 Case A5 結果一致<br/>
<br />
<br />

---------

<h2>Results｜調查結果與專題結論</h2>

This project reconstructed a complete phishing-to-exfiltration attack chain on a single host by correlating email, Sysmon, and PowerShell logs in Splunk, supported by static analysis and threat intelligence in the Analyst VM.

本專題透過 Splunk 關聯電子郵件、Sysmon 與 PowerShell 日誌，並以 Analyst VM 的靜態分析與威脅情報作為佐證，重建了單一主機上從釣魚郵件到資料外洩的完整攻擊鏈。

From 36 alerts, 16 were linked to the CEO's workstation and grouped into four cases by attack stage. All four were classified as True Positive and escalated as a single incident.

在 36 筆警報中，有 16 筆與 CEO 工作站相關，並依攻擊階段整理為四個案例。四個案例均判定為真陽性，並作為單一事件升級處理。
<br/>
<br/>

| Case | Related Alerts | Classification | Escalation | Investigation Result |
| --- | --- | --- | --- | --- |
| A | 1005 | True Positive | Yes | The phishing email was delivered without quarantine. The CEO opened the LNK attachment, which launched a powercat reverse shell over ngrok.<br/>釣魚郵件未被隔離即送達。CEO 開啟 LNK 附件，啟動了經由 ngrok 連線的 powercat 反向 Shell。 |
| B | 1020 | True Positive | Yes | The attacker session performed host discovery and loaded PowerView for LDAP domain enumeration.<br/>攻擊者工作階段執行主機偵察，並載入 PowerView 進行 LDAP 網域列舉。 |
| C | 1022, 1023, 1024 | True Positive | Yes | The FILESRV-01 financial records share was mapped, copied to a local staging folder, disconnected, and archived.<br/>FILESRV-01 的財務紀錄共用資料夾遭掛載、複製至本機暫存資料夾、卸載並壓縮。 |
| D | 1025-1034 | True Positive | Yes | The archive was exfiltrated through 18 Base64-encoded DNS queries to haz4rdw4re.io, of which only 10 were detected by Sysmon.<br/>壓縮檔經由 18 次 Base64 編碼的 DNS 查詢外洩至 haz4rdw4re.io，其中僅 10 次被 Sysmon 偵測。 |

<br/>

<b>Attack Timeline (攻擊時間軸, 2026-11-12 UTC)</b>

| Time | Tactic (MITRE ATT&CK) | Technique (MITRE ATT&CK) | Activity |
| --- | --- | --- | --- |
| 11:16:33 | Initial Access | Phishing: Spearphishing Attachment<br/>[[T1566.001](https://attack.mitre.org/techniques/T1566/001/)] <br/>網路釣魚：魚叉式釣魚附件 | Phishing email delivered to the CEO<br/>釣魚郵件送達 CEO |
| 11:36:40 | Execution | User Execution: Malicious File<br/>[[T1204.002](https://attack.mitre.org/techniques/T1204/002/)] <br/>使用者執行：惡意檔案<br/>Masquerading: Double File Extension<br/>[[T1036.007](https://attack.mitre.org/techniques/T1036/007/)] <br/>偽裝：雙重副檔名 | Attachment opened in Outlook<br/>於 Outlook 開啟附件 |
| 11:36:52 | Execution | Command and Scripting Interpreter: PowerShell<br/>[[T1059.001](https://attack.mitre.org/techniques/T1059/001/)] <br/>命令與腳本直譯器：PowerShell<br/>Ingress Tool Transfer<br/>[[T1105](https://attack.mitre.org/techniques/T1105/)] <br/>輸入工具傳輸 | LNK launched PowerShell and powercat reverse shell<br/>LNK 啟動 PowerShell 與 powercat 反向 Shell |
| 11:36:55 | Command and Control | Protocol Tunneling<br/>[[T1572](https://attack.mitre.org/techniques/T1572/)] <br/>協定通道 | Reverse shell connected to 2.tcp.ngrok.io:19282<br/>反向 Shell 連線至 2.tcp.ngrok.io:19282 |
| 11:37:08 | Discovery | System Information Discovery<br/>[[T1082](https://attack.mitre.org/techniques/T1082/)] <br/>系統資訊探索<br/>System Owner/User Discovery<br/>[[T1033](https://attack.mitre.org/techniques/T1033/)] <br/>系統擁有者/使用者探索<br/>Account Discovery: Local Account<br/>[[T1087.001](https://attack.mitre.org/techniques/T1087/001/)] <br/>帳號探索：本機帳號<br/>Permission Groups Discovery: Local Groups<br/>[[T1069.001](https://attack.mitre.org/techniques/T1069/001/)] <br/>權限群組探索：本機群組 | Host discovery commands (PID 9060)<br/>主機偵察指令 (PID 9060) |
| 11:38:03 | Command and Control | Ingress Tool Transfer<br/>[[T1105](https://attack.mitre.org/techniques/T1105/)] <br/>輸入工具傳輸 | PowerView.ps1 dropped<br/>放置 PowerView.ps1 |
| 11:38:16 | Execution | Command and Scripting Interpreter: PowerShell<br/>[[T1059.001](https://attack.mitre.org/techniques/T1059/001/)] <br/>命令與腳本直譯器：PowerShell | ExecutionPolicy Bypass session started (PID 3728)<br/>啟動繞過執行原則的工作階段 (PID 3728) |
| 11:38:52 | Discovery | Remote System Discovery<br/>[[T1018](https://attack.mitre.org/techniques/T1018/)] <br/>遠端系統探索 | LDAP domain computer enumeration<br/>LDAP 網域電腦列舉 |
| 11:39:58 | Collection | Data from Network Shared Drive<br/>[[T1039](https://attack.mitre.org/techniques/T1039/)] <br/>從網路共用磁碟收集資料 | FILESRV-01 financial records share mapped<br/>掛載 FILESRV-01 財務紀錄共用資料夾 |
| 11:40:45 | Collection | Data Staged: Local Data Staging<br/>[[T1074.001](https://attack.mitre.org/techniques/T1074/001/)] <br/>資料暫存：本機資料暫存 | Files copied to the staging folder<br/>檔案複製至暫存資料夾 |
| 11:40:56 | Defense Evasion | Indicator Removal: Network Share Connection Removal<br/>[[T1070.005](https://attack.mitre.org/techniques/T1070/005/)] <br/>移除指標：移除網路共用連線 | Share connection removed<br/>移除共用資料夾連線 |
| 11:41:14 | Collection | Archive Collected Data<br/>[[T1560](https://attack.mitre.org/techniques/T1560/)] <br/>封存收集的資料 | exfilt8me.zip created<br/>建立 exfilt8me.zip |
| 11:41:43 | Exfiltration | Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol<br/>[[T1048.003](https://attack.mitre.org/techniques/T1048/003/)] <br/>透過替代協定外洩：透過未加密的非 C2 協定外洩<br/>Data Encoding: Standard Encoding<br/>[[T1132.001](https://attack.mitre.org/techniques/T1132/001/)] <br/>資料編碼：標準編碼<br/>Data Transfer Size Limits<br/>[[T1030](https://attack.mitre.org/techniques/T1030/)] <br/>資料傳輸大小限制 | DNS exfiltration to haz4rdw4re.io<br/>透過 DNS 外洩至 haz4rdw4re.io |
| 11:42:08 | - | - | PowerShell process terminated via Stop-Process<br/>以 Stop-Process 終止 PowerShell 程序 |

<br/>

The attacker moved from opening the attachment to completing the exfiltration in under six minutes. Alert severity was not a reliable guide, as the initial access and execution alerts were both Low severity, while the endpoint evidence showed the full extent of the compromise.

攻擊者從使用者開啟附件到完成外洩，只花了不到 6 分鐘。警報嚴重度並不是可靠的判斷依據，初始存取與執行階段的警報都只是 Low，而端點證據則呈現了完整的入侵範圍。

Overall, this project strengthened practical skills in alert triage, multi-source log correlation, process tree analysis, static file analysis, data decoding, threat intelligence validation, and SOC case reporting.

整體而言，本專題強化了警報分類、多來源日誌關聯、程序樹分析、靜態檔案分析、資料解碼、威脅情報驗證，以及 SOC 案例報告等實務能力。

<br/>
<br/>

---------

<h2>Recommended Actions｜建議措施</h2>

The following actions were recommended in the case reports and were not executed within the simulator. Each row starts from the attacker technique or gap observed, maps it to the relevant ISO/IEC 27001:2022 Annex A control, and then states the recommended action. The scenario did not provide the organisation's ISMS or Statement of Applicability, so the mapping identifies relevant controls rather than conformity findings.

以下措施為案例報告中提出的建議，並未在模擬環境中實際執行。每一列從觀察到的攻擊技術或缺口出發，對照相關的 ISO/IEC 27001:2022 附錄 A 控制措施，再列出建議採取的行動。由於本情境未提供組織的資訊安全管理系統 (ISMS) 或適用性聲明 (SoA)，此對照僅指出相關控制措施，而非符合性稽核結論。

<br/>

| Phase | Addresses | ISO/IEC 27001:2022 Annex A | Action |
| --- | --- | --- | --- |
| Containment<br/>遏制 | Protocol Tunneling<br/>[[T1572](https://attack.mitre.org/techniques/T1572/)] <br/>協定通道 | Response to information security incidents<br/>[A.5.26] <br/>資訊安全事故之回應 | Isolate win-3450 from the network<br/>將 win-3450 隔離於網路之外 |
| Containment<br/>遏制 | Phishing: Spearphishing Attachment<br/>[[T1566.001](https://attack.mitre.org/techniques/T1566/001/)] <br/>網路釣魚：魚叉式釣魚附件 | Response to information security incidents<br/>[A.5.26] <br/>資訊安全事故之回應 | Purge the phishing email from the CEO's mailbox and search for other recipients<br/>從 CEO 信箱清除釣魚郵件，並搜尋是否有其他收件者 |
| Containment<br/>遏制 | Exfiltration Over Unencrypted Non-C2 Protocol<br/>[[T1048.003](https://attack.mitre.org/techniques/T1048/003/)] <br/>透過未加密的非 C2 協定外洩 | Networks security<br/>[A.8.20] <br/>網路安全 | Block haz4rdw4re.io and the ngrok endpoint at DNS and firewall<br/>於 DNS 與防火牆封鎖 haz4rdw4re.io 與 ngrok 端點 |
| Containment<br/>遏制 | Attacker sessions ran in the CEO's user context<br/>攻擊者工作階段以 CEO 的使用者身分執行 | Authentication information<br/>[A.5.17] <br/>鑑別資訊 | Reset the CEO's credentials and revoke active sessions<br/>重設 CEO 帳號憑證並撤銷有效的登入工作階段 |
| Containment<br/>遏制 | No process creation events for attacker sessions and no network logs<br/>攻擊者工作階段無程序建立事件，且無網路日誌 | Collection of evidence<br/>[A.5.28] <br/>證據之蒐集 | Preserve memory and disk evidence before cleanup<br/>清除前先保全記憶體與磁碟證據 |
| Eradication<br/>根除 | Data Staged: Local Data Staging<br/>[[T1074.001](https://attack.mitre.org/techniques/T1074/001/)] <br/>資料暫存：本機資料暫存 | Response to information security incidents<br/>[A.5.26] <br/>資訊安全事故之回應 | Remove PowerView.ps1, the staging folder, and exfilt8me.zip<br/>移除 PowerView.ps1、暫存資料夾與 exfilt8me.zip |
| Eradication<br/>根除 | Ingress Tool Transfer<br/>[[T1105](https://attack.mitre.org/techniques/T1105/)] <br/>輸入工具傳輸 | Monitoring activities<br/>[A.8.16] <br/>監視活動 | Hunt for the attachment hash, powercat download, and ngrok connections on other hosts<br/>於其他主機搜尋相同附件雜湊值、powercat 下載與 ngrok 連線 |
| Recovery<br/>復原 | Full interactive attacker control of the host<br/>攻擊者取得主機的完整互動控制 | Configuration management<br/>[A.8.9] <br/>組態管理 | Rebuild win-3450 from a known-good image<br/>以已知安全的映像檔重建 win-3450 |
| Recovery<br/>復原 | Data from Network Shared Drive<br/>[[T1039](https://attack.mitre.org/techniques/T1039/)] <br/>從網路共用磁碟收集資料 | Privacy and protection of PII<br/>[A.5.34] <br/>隱私及個人可識別資訊之保護 | Assess the exposed financial records with finance and legal teams, including breach notification obligations<br/>與財務及法務團隊評估外洩的財務紀錄，包括資料外洩通報義務 |
| Hardening<br/>強化 | Masquerading: Double File Extension<br/>[[T1036.007](https://attack.mitre.org/techniques/T1036/007/)] <br/>偽裝：雙重副檔名 | Protection against malware<br/>[A.8.7] <br/>防範惡意軟體 | Block LNK files in email attachments, including inside archives<br/>封鎖郵件附件中的 LNK 檔案，包括壓縮檔內的檔案 |
| Hardening<br/>強化 | Command and Scripting Interpreter: PowerShell<br/>[[T1059.001](https://attack.mitre.org/techniques/T1059/001/)] <br/>命令與腳本直譯器：PowerShell | Use of privileged utility programs<br/>[A.8.18] <br/>特權公用程式之使用 | Restrict PowerShell for non-administrative users through application control and Constrained Language Mode<br/>透過應用程式控制與受限語言模式，限制非管理者使用 PowerShell |
| Hardening<br/>強化 | Command and Scripting Interpreter: PowerShell<br/>[[T1059.001](https://attack.mitre.org/techniques/T1059/001/)] <br/>命令與腳本直譯器：PowerShell | Monitoring activities<br/>[A.8.16] <br/>監視活動 | Alert on interactive PowerShell launched in user context on executive endpoints<br/>針對高階主管端點上以使用者身分啟動的互動式 PowerShell 發出警報 |
| Hardening<br/>強化 | Data from Network Shared Drive<br/>[[T1039](https://attack.mitre.org/techniques/T1039/)] <br/>從網路共用磁碟收集資料 | Information access restriction<br/>[A.8.3] <br/>資訊存取限制 | Review access to the financial records share and alert on bulk copying<br/>檢視財務紀錄共用資料夾的存取權限，並針對大量複製發出警報 |
| Hardening<br/>強化 | Data Encoding: Standard Encoding<br/>[[T1132.001](https://attack.mitre.org/techniques/T1132/001/)] <br/>資料編碼：標準編碼 | Data leakage prevention<br/>[A.8.12] <br/>資料洩露預防 | Restrict outbound DNS to internal resolvers and detect encoded subdomains<br/>將對外 DNS 限制為內部解析器，並偵測經編碼的子網域 |
| Logging Gap<br/>日誌缺口 | Connection, DNS, and share access not observable<br/>無法觀察連線、DNS 與共用資料夾存取 | Logging<br/>[A.8.15] <br/>日誌記錄 | Collect firewall, DNS, and file server logs in the SIEM<br/>將防火牆、DNS 與檔案伺服器日誌納入 SIEM |
| Logging Gap<br/>日誌缺口 | Sysmon captured 10 of 18 DNS queries; PID stored in two formats<br/>Sysmon 僅捕捉 18 次 DNS 查詢中的 10 次；PID 以兩種格式儲存 | Logging<br/>[A.8.15] <br/>日誌記錄 | Review Sysmon DNS coverage and normalise process ID fields<br/>檢視 Sysmon 的 DNS 記錄範圍，並統一程序 ID 欄位格式 |
| Lessons Learned<br/>事後檢討 | Phishing email delivered without quarantine<br/>釣魚郵件未經隔離即送達 | Learning from information security incidents<br/>[A.5.27] <br/>由資訊安全事故中學習 | Review why the email gateway did not quarantine the attachment<br/>檢討郵件閘道未隔離該附件的原因 |

<br/>
<br/>

---------

<h2>Security Insight｜安全洞察</h2>

A complete attack chain can unfold within minutes behind a queue of low-severity alerts. Effective investigation depends on correlating multiple data sources, recognising the limits of each source, and turning findings into improvements in detection and response.

完整的攻擊鏈可能在數分鐘內發生，並隱藏在大量低嚴重度警報之中。有效的調查取決於關聯多種資料來源、辨識各來源的限制，並將調查發現轉化為偵測與應變上的改進。

<br/>

<b>Alert Severity Should Reflect Context (警報嚴重度應反映情境)</b>

Alert 1005 was rated Low, the same as the spam alerts around it, even though it was the only external email with an attachment and was sent to the CEO. Raising severity for attachments sent to executives would have moved it to the top of the queue.

Alert 1005 與周圍的垃圾郵件警報同樣被評為 Low，但它是唯一夾帶附件的外部郵件，且收件者是 CEO。若規則能針對寄給高階主管的附件提高嚴重度，這筆警報就會被排到佇列最前面。

<br/>

<b>Legitimate Business Practices Can Aid Phishing (正常業務習慣可能助長釣魚)</b>

In my previous role, I learned that many banks send statements and invoices as compressed attachments, often protected with a password. This habit makes invoice-themed ZIP files like the one in this scenario look routine to recipients. Some email security tools can open protected archives using a password found in the message body, but passwords agreed in advance, such as those based on personal information, are not included in the email, leaving the contents uninspected. Flagging or quarantining password-protected archives from external senders, and encouraging secure portals for sensitive documents, can reduce this risk.

在先前的工作中，我了解到許多銀行會以壓縮附件寄送對帳單與單據，且經常設定密碼。這種習慣讓本情境中這類發票主題的 ZIP 檔案，在收件者眼中顯得稀鬆平常。部分郵件安全工具能使用郵件內文中的密碼開啟加密壓縮檔，但事先約定的密碼 (例如以個人資料設定的密碼) 並不會出現在郵件中，使內容無法被檢查。針對外部寄件者的加密壓縮檔進行標記或隔離，並鼓勵以安全入口網站傳送敏感文件，可以降低此類風險。

<br/>

<b>Post-Delivery Remediation and Users as a Line of Defence (投遞後清除與使用者防線)</b>

The phishing email reached the mailbox without being quarantined, and Alert 1005 was raised about 20 minutes before the attachment was opened. This reminded me of a time I had practised deploying Proofpoint CLEAR (Closed-Loop Email Analysis and Response) in a non-production environment. CLEAR allows employees to report suspicious emails through PhishAlarm, and once Proofpoint analyses and confirms the threat, it automatically retracts the phishing email. I did not fully understand its value at the time, but this scenario made it clear. If this had not been a whaling attack against a single recipient, but a phishing email sent to many employees, a report from any one recipient could have removed the threat from every mailbox, potentially stopping it before it was ever executed and turning users from a human risk into part of the defence.

釣魚郵件未經隔離即送達信箱，而 Alert 1005 比附件被開啟早了約 20 分鐘。這讓我想起過去曾在非正式環境中練習部署 Proofpoint CLEAR (Closed-Loop Email Analysis and Response，閉環式郵件分析與應變)。這套解決方案讓企業員工能透過 PhishAlarm 回報可疑郵件，經 Proofpoint 分析確認為威脅後，自動撤回該釣魚郵件。當時我尚未完全理解其價值，而這次情境讓我清楚看見它的意義。如果這次不是針對單一收件者的捕鯨式攻擊，而是將釣魚郵件寄給多名員工，那麼只要任一收件者回報，就能將該威脅從所有信箱中移除，甚至可能在被執行之前就完全阻止，讓使用者從人為風險轉變為防線的一部分。

<br/>

<b>A Single Data Source Underestimates the Impact (單一資料來源會低估影響範圍)</b>

Sysmon and the alerts showed 10 DNS queries, while PowerShell logs showed 18. PowerShell logs also confirmed the reverse shell connection, revealed the origin of the attacker's second session, and preserved the chunk order needed to rebuild the exfiltrated archive.

Sysmon 與警報顯示 10 次 DNS 查詢，PowerShell 日誌則顯示 18 次。PowerShell 日誌同時確認了反向 Shell 連線成功、揭示攻擊者第二個工作階段的來源，並保留了重建外洩壓縮檔所需的片段順序。

<br/>

<b>Clean Reputation Does Not Mean Benign (信譽良好不代表無害)</b>

Every network indicator returned CLEAN in TryDetectThis, yet each was tied to confirmed malicious behaviour. In contrast to the previous project, where observed telemetry revealed a malicious IP behind a clean one, here the attacker relied on legitimate services such as GitHub and ngrok to avoid reputation-based detection.

所有網路指標在 TryDetectThis 中都是 CLEAN，但每一個都對應到已確認的惡意行為。與前一個專題中由實際遙測發現 CLEAN IP 背後的惡意 IP 不同，這次攻擊者利用 GitHub、ngrok 等合法服務來規避以信譽為基礎的偵測。

<br/>

<b>Data Quality Can Hide Evidence (資料品質可能隱藏證據)</b>

The same parent PID appeared as both "3728" and "3,728", and an exact-match query silently missed the Robocopy event. Identical timestamps also prevented ordering events from Sysmon alone. Validating results against the alerts helped expose both issues.

同一個父程序 PID 同時以「3728」與「3,728」兩種格式出現，精確比對的查詢因此遺漏了 Robocopy 事件，且沒有任何錯誤提示。相同的時間戳記也使事件無法僅憑 Sysmon 排序。將查詢結果與警報內容交叉比對，才發現了這兩個問題。

<br/>

<b>Evidence Boundaries (證據邊界)</b>

No firewall, DNS, or file server logs were available, and the attacker's PowerShell sessions had no process creation events. Conclusions about these points were based on timing and PowerShell logs and are stated as inferences rather than confirmed facts.

本次沒有防火牆、DNS 或檔案伺服器日誌，攻擊者的 PowerShell 工作階段也沒有程序建立事件。關於這些部分的結論，是依據時間關係與 PowerShell 日誌推論而來，並以推論而非確認事實的方式呈現。

<br/>
<br/>


---------

<h2>Reference｜參考</h2>

- <b>[TryHackMe] [SOC Simulator](https://tryhackme.com/soc-sim)<br/>
- <b>[MITRE] [MITRE ATT&CK](https://attack.mitre.org/)<br/>
- <b>[Microsoft] [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)<br/>
- <b>[GitHub] [powercat](https://github.com/besimorhino/powercat)<br/>
- <b>[GitHub] [PowerSploit (PowerView)](https://github.com/PowerShellMafia/PowerSploit)<br/>
- <b>[Proofpoint] [Threat Response Auto-Pull and CLEAR](https://www.proofpoint.com/au/products/email-protection/threat-response-auto-pull)<br/>
- <b>[ISO] [ISO/IEC 27001:2022 Information security management systems](https://www.iso.org/standard/27001)<br/>
- <b>[Previous Project] [SOC101 - SOC Alert Triage & Phishing Investigation Using Elastic SIEM](https://github.com/AlmostNeverDone/SOC101)<br/>
<br/>
