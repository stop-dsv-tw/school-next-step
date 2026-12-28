# 先停住，再處理

學生的性影像在校園流傳時，給學校輔導室老師看的行動指引。

## 🔗 網址

開啟網址：https://stop-dsv-tw.github.io/school-next-step/

<p align="center"><a href="https://stop-dsv-tw.github.io/school-next-step/"><img src="qrcode.png" width="240" alt="school-next-step QR code"></a></p>
<p align="center">用手機掃描 QR code 即可開啟</p>

## 適用對象

國小、國中、高中職的輔導室老師。導師與任課老師可以使用頁面裡給導師的那段話。

## 使用方式

用手機掃描 QR code 或直接開啟網址即可，不需要安裝任何程式。也可以下載 index.html 離線使用（撥號與外部連結需要網路）。點 3 下就會看到清單：

1. 選學段：國小、國中、高中職
2. 選時間：今天剛知道、已經過了幾天
3. 選情境：真實影像在傳、AI 合成影像在傳、有人拿影像威脅學生

每一頁可以列印成 1 張 A4，話術可以一鍵複製。

### 這個工具的原則

- 疑似就通報，不等查清楚
- 老師不看、不截、不存影像，也不翻學生手機
- 可以問安全和需要，不問經過；查證交給性平會和警方
- 輔導室要做的事越少越好，其他的標明交給誰

### 隱私

- 不收集、不儲存、不傳送任何資料（僅匿名統計瀏覽次數）
- 使用 GoatCounter 匿名統計瀏覽次數，不使用 cookie、不蒐集可識別個人的資料

### 技術說明

單一 HTML 檔案，沒有外部相依套件。文字集中在 index.html 的 `<script>` 前半段：`RES` 是求助資源，`LV` 是學段差異，`SIT` 是情境差異，`day1()` 是第一天，`later()` 是隔幾天，`FAQ` 是常遇到的狀況，`LAW` 是依據。每一頁有固定網址，例如 `#jh/d1/ai`。

## 內容來源

法規與資源查核日期為 2026 年 12 月。

| 內容 | 依據 |
| --- | --- |
| 24 小時內通報、不另設調查機制、不得湮滅證據、未通報罰則 | [性別平等教育法](https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=H0080067)第 22 條、第 43 條 |
| 性剝削責任通報、散布與持有刑責 | [兒童及少年性剝削防制條例](https://law.moj.gov.tw/LawClass/LawAll.aspx?PCode=D0050023)第 7 條、第 38 條、第 39 條 |
| 不得要求自述或切結、輔導人員迴避調查、受教權處置、道歉須經同意 | [校園性別事件防治準則](https://law.moj.gov.tw/LawClass/LawAll.aspx?PCode=H0080069)第 22 條、第 24 條、第 26 條、第 31 條 |
| 不自行調查、不以關心為名約談 | [校園性別事件防治與處理 QA 手冊](https://www.tcavs.tc.edu.tw/newsfile/1150307161258.pdf)，115 年 2 月 26 日 |
| 少年事件的年齡範圍 | [少年事件處理法](https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=C0010011)第 2 條 |
| 班級輔導、避免告誡式全校宣導 | 台灣展翅協會《數位網路兒少性剝削工作手冊》2024 年修訂版 |

「老師不看、不截、不存影像」是作者參考持有刑責與[英國學校指引](https://www.gov.uk/government/publications/sharing-nudes-and-semi-nudes-advice-for-education-settings-working-with-children-and-young-people/sharing-nudes-and-semi-nudes-how-to-respond-to-an-incident-overview)後的建議。113 年 3 月 14 日的[學校處理數位／網路性別暴力事件指引](https://genderequity.ntnu.edu.tw/uploads/news/ed532719-0346-91dc-5678-62d77833c4e1.pdf)請學校協助保存被散布的影像內容，本工具建議這部分交給警方。

各學段的說法、修復的時間點、兩邊由不同老師輔導，屬實務建議，沒有法條規定。

## 聲明

本工具為個人製作，不代表任何機關立場。內容屬一般性資訊，不取代學校的性平程序與專業人員的個別評估。

## 授權

製作：張博鈞

© 2026 張博鈞，採 CC BY-NC 4.0 授權：可自由分享與改作，需標示作者、不得商業使用。

法律條款全文：[LICENSE](LICENSE)
