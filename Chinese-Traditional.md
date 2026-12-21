# 如何拒絕直接促銷、停止行銷及移除個人資料

[简体中文](https://github.com/gary23w/f-ck_data_brokers/wiki/Chinese-Simplified) · [English](https://github.com/gary23w/f-ck_data_brokers/blob/main/docs/regional-opt-outs.md) · [Português](https://github.com/gary23w/f-ck_data_brokers/wiki/Portuguese) · [其他語言](https://github.com/gary23w/f-ck_data_brokers/wiki/Language-guides)

先從你收到的推銷訊息或找到的個人檔案著手。記下公司名稱、來源和日期。請勿在公開討論區貼出個人資料、驗證碼、專屬連結或未遮蓋的截圖。

## 只需要一封信

[下載離線工具及 69 份範本](https://raw.githubusercontent.com/wiki/gary23w/f-ck_data_brokers/guides/regional-opt-outs.zip)。解壓縮後，以瀏覽器開啟 **Start here.html**。不需要安裝 Python 或登入帳戶。

1. 在右上角選擇 **繁體中文**，再分別選擇適用地區及信件語言。介面語言不會改變適用地區。若你住在海外，請按實際情況選擇。無法確定適用法律時可使用通用範本。
2. 只想拒收推銷，可以選擇停止行銷並保留帳戶。若想移除職業檔案，請對方分別確認公開網頁和客戶可查詢的資料庫如何處理。
3. 複製主旨和內文，用對方已有且核對所需的最少資料替換方括號內的提示。先核實官方聯絡方式，再自行提交。離線工具不會代寄。開啟外部連結才會連線到相關網站。

**簡短範例**

> 請停止使用我的個人資料作直接促銷或行銷，也請停止為此向其他機構提供我的資料。請以貴機構已有的 [工作電郵地址或個人檔案連結] 查找相關紀錄。請保留我的帳戶並回覆處理結果。

## 選擇適用的範本

| 地區 | 列印空白範本 | 可查閱的資料 |
| --- | --- | --- |
| 香港 | `python fuck_data_brokers.py optout hk` | [私隱專員公署的拒收直接促銷通知範本](https://www.pcpd.org.hk/tc_chi/news_events/media_statements/files/opt_out_c.pdf)。英文信可加 `--lang en`。 |
| 澳門 | `python fuck_data_brokers.py optout mo` | [第 8/2005 號法律](https://images.bo.dsaj.gov.mo/bo/i/2005/34/LEI-8-2005.pdf)及[個人資料保護局](https://www.dspdp.gov.mo/en/complaints.html)。葡文信可加 `--lang pt`。 |
| 臺灣 | `python fuck_data_brokers.py optout tw` | [個人資料保護法](https://law.pdpc.gov.tw/LawContent.aspx?id=FL010627&media=print)第 20 條規範行銷。涉及刪除的申請另請參閱第 11、13 條。 |
| 其他或未確定 | `python fuck_data_brokers.py optout general --lang zh-Hant` | 依收件機構的隱私政策提出要求。 |

在命令後加 `--kind removal` 可同時提出符合條件時刪除資料的要求。加 `--kind verify` 可詢問其他核實身分的方法。請勿以一般電子郵件傳送身分證件影本或一次性驗證碼。這些命令只會顯示文字。

## 在電腦上管理進度

[下載主分支原始碼](https://github.com/gary23w/f-ck_data_brokers/archive/refs/heads/main.zip)，解壓縮後在 `fuck_data_brokers.py` 所在的資料夾開啟終端機。需要 Python 3.8 或更新版本。系統使用 `python3` 時，請替換下列命令開頭的 `python`。

### 一次向所在地區所有適用的服務商提出申請

在主選單按 **A**，或執行以下指令。

```
python fuck_data_brokers.py optout-all
```

1. 核對收件人名單，包括出售工作聯絡資料的公司。系統會沿用已儲存的資料。首次使用時先選擇實際居住地，確認後再輸入姓名及電郵地址。加上 `--preview` 可只看名單，不會儲存或寄出。對方可能原本沒有你的姓名或電郵地址。如要排除某家公司，請在設定後執行 `skip 名稱`。
2. 按 **S** 一次寄出所列電郵並準備表單，按 **D** 只儲存草稿和表單，直接按 Enter 則取消。只有寄件時才需要連接信箱。中斷後重試，已記錄寄出的申請不會重寄。
3. 只有新申請香港 HKJunkCall 或臺灣 Whoscall 號碼覆核時，才會要求輸入本人的 `+852` 或 `+886` 號碼。按 Enter 可略過這一家。號碼會儲存在該申請及草稿中。請勿輸入驗證碼。
4. 開啟本機的 `forms.html`，自行核實身分、提交表單並完成瀏覽器或電話操作。提交表單後才執行 `sent REF`，把 `REF` 換成該表單的編號。

這次操作不會啟用 `business`，也不會同時寄出其他回覆或提醒。排程不會寄出這批尚未發出的首封電郵。如要繼續寄件，請再次執行 `optout-all`。

### 查閱依據或只選一家

```
python fuck_data_brokers.py setup
python fuck_data_brokers.py find
```

輸入自己的姓名和電郵地址。選填的地址欄位可以留空。依居住地選擇 **Hong Kong**、**Macao**、**Taiwan** 或 **Mainland China**，也可輸入 `香港`、`澳門`、`臺灣` 或 `中國大陸`。以前使用 **Anywhere else** 的人請重新設定並檢查已下載的舊草稿。居住在其他地區的人請保留實際居住地。

以上四個地區只會列出有公開資料證明當地業務範圍的經紀商。`find` 顯示資料來源、核對日期和移除頁面。即使經紀商在當地提供服務，也未必持有你的資料。預設不會向出售工作聯絡資料的公司提出要求。只選你有理由相信持有你資料的公司。

[查閱各地的涵蓋範圍及申請途徑](https://github.com/gary23w/f-ck_data_brokers/blob/main/docs/regional-coverage.md)。執行 `python fuck_data_brokers.py find` 即可查看當地服務和指令。用 `letters` 個別建立的電郵草稿可能由排程寄出，請及早核對。

| 居住地 | 電郵草稿 | 表單指引 | 瀏覽器或電話操作 |
| --- | ---: | ---: | ---: |
| 中國大陸 | 12 | 10 | 1 |
| 香港 | 4 | 7 | 1 |
| 澳門 | 3 | 4 | 1 |
| 臺灣 | 5 | 6 | 2 |

中國大陸使用者可透過 Coresignal 表格申請移除本人的職業檔案。香港和臺灣使用者可使用 The Trade Desk 的隱私申請表。請在服務商的官方網站完成驗證。

* 在香港，可執行 `python fuck_data_brokers.py forms --match 鄧白氏` 申請退出行銷名單。在臺灣，可執行 `python fuck_data_brokers.py letters --match 鄧白氏`，依照[臺灣隱私權聲明](https://www.dnb.com.tw/Privacy-Policy)申請移除個人商業聯繫資料。
* 如需覆核本人號碼，香港用戶可執行 `python fuck_data_brokers.py letters --match HKJunkCall --my-number`，臺灣用戶可執行 `python fuck_data_brokers.py letters --match Whoscall --my-number`。按提示輸入本人的 +852 或 +886 號碼。草稿和本機申請紀錄會保留該號碼。請勿輸入驗證碼或以電郵傳送證件。
* 香港、澳門及臺灣用戶可以執行 `python fuck_data_brokers.py control Vpon`。臺灣也可使用 `control Bridgewell`。開啟連結可能會變更預設瀏覽器的 Cookie，請在使用該服務的瀏覽器中確認結果。
* 四地皆可使用 `python fuck_data_brokers.py forms --match InfobelPRO` 準備表單。請先核對公開連結和證明要求，再決定是否自行提交。

* **[Lusha](https://www.lusha.com/data/)** 可用 `python fuck_data_brokers.py letters --match "Lusha Systems, Inc"` 準備中英文草稿。在本機寄件頁核對收件人和內容後自行寄出。另有[官方移除頁](https://www.lusha.com/privacy-center/request-removal/)。
* **[AroundDeal](https://www.arounddeal.com/blog/unlocking-sales-and-marketing-success-in-the-asia-pacific-region)** 可用 `python fuck_data_brokers.py forms --match AroundDeal` 查看本機表單頁。[官方表單](https://www.arounddeal.com/remove-profile)可能要求工作電郵、公司及個人檔案連結。若欠缺資料，請先詢問其他核實方式，毋須為了移除資料而建立公開檔案。請自行決定是否提交。

只選一家公司時，請保持 `business` 關閉。執行 `business on` 後，排程只會使用當次啟用的工作聯絡資料經紀商名單。舊版本未儲存名單的用戶，請重新核對並啟用。自行寄出或提交後，執行 `python fuck_data_brokers.py sent REF`，把 `REF` 換成草稿編號。以 `python fuck_data_brokers.py status` 查看進度。

保留回條，分開記錄停止行銷、隱藏檔案和刪除資料的結果。工具設定的 30 天提醒只供跟進。各地法定期限及適用條件有別。

這些範本供個人參考，未經當地律師或獨立譯者審核。歡迎在[專案討論區](https://github.com/gary23w/f-ck_data_brokers/issues)提供公開來源、失效連結或翻譯建議，請勿附上個人資料。
