# 如何要求数据经纪商停止营销、移除个人资料

[繁體中文](https://github.com/gary23w/f-ck_data_brokers/wiki/Chinese-Traditional) · [English](https://github.com/gary23w/f-ck_data_brokers/blob/main/docs/regional-opt-outs.md) · [Português](https://github.com/gary23w/f-ck_data_brokers/wiki/Portuguese) · [更多语言](https://github.com/gary23w/f-ck_data_brokers/wiki/Language-guides)

如果你收到过陌生的推销邮件，或在网上找到了自己的职业档案，先记下发件公司的名称或档案网址。不要把姓名、邮箱、手机号、证件照片或验证码发到公开讨论区。

## 只想写一封信

1. [下载离线工具和 69 份模板](https://raw.githubusercontent.com/wiki/gary23w/f-ck_data_brokers/guides/regional-opt-outs.zip)，解压后用浏览器打开 **Start here.html**。无需安装 Python、注册或登录。
2. 在右上角选择 **简体中文**。先根据实际情况选择适用地区，再选收件人能看懂的语言。住在海外的中文使用者可以选通用版本，不必选择中国大陆。
3. 选择你想做的事。例如，只想拒绝推销，可以保留账号。若想移除职业档案，选对应的请求，并分别核对公开页面和付费数据库的处理结果。
4. 复制主题和正文，把方括号里的提示换成对方已有的最少信息。核实官网上的隐私联系方式后自行提交。离线工具不会代发。点击外部链接才会访问有关网站。

**简短示例**

> 请停止使用我的个人信息进行营销，也请停止为此向他人提供我的个人信息。请用贵方已有的 [工作邮箱或个人档案链接] 查找相关记录。请保留我的账号，并回复确认处理结果。

## 用命令行跟踪请求

[下载项目主分支](https://github.com/gary23w/f-ck_data_brokers/archive/refs/heads/main.zip)，解压，在含有 `fuck_data_brokers.py` 的目录打开终端。需要 Python 3.8 或更高版本。系统使用 `python3` 时，请替换命令开头的 `python`。

### 一次申请退出本地区的所有适用服务

在主菜单按 **A**，或运行以下命令。

```
python fuck_data_brokers.py optout-all
```

1. 核对收件人名单，包括销售工作联系方式的公司。已有资料会自动沿用。首次使用时先选择实际居住地，确认办理后再填写姓名和邮箱。加上 `--preview` 可只看名单，不保存或发送。对方可能原本没有你的姓名或邮箱。若要排除某一家，请在设置后运行 `skip 名称`。
2. 按 **S** 一次发送所列邮件并准备表单，按 **D** 只保存草稿和表单，直接回车则取消。仅在发送时才需要邮箱连接信息。之前已发出的申请不会因重试而重复发送。
3. 只有新申请香港 HKJunkCall 或台湾 Whoscall 号码复核时，才会要求输入本人的 `+852` 或 `+886` 号码。回车可跳过这一家。号码会保存在该申请和草稿中。请勿输入验证码。
4. 打开本地 `forms.html`，自行核验、提交表单并完成浏览器或电话操作。提交表单后才运行 `sent REF`，把 `REF` 换成该表单的编号。

本次操作不启用 `business`，也不会一起发送其他回复或提醒。定时任务不会发送这批尚未发出的首封邮件。要继续发送，请再次运行 `optout-all`。

### 查看依据或只选一家

```
python fuck_data_brokers.py setup
python fuck_data_brokers.py find
```

设置时填写自己的姓名和邮箱，地址等可选信息可以留空。按实际居住地选择地区。可输入 `中国大陆`、`香港`、`澳门`、`台湾`，也可以使用菜单中的英文名称。以前选了 **Anywhere else** 的用户，请重新设置并检查旧的草稿。居住在加拿大、美国或其他地方时，请保留真正的居住地。

这四个地区只显示有公开覆盖依据的数据经纪商。`find` 会列出依据、核查日期和移除入口。地区覆盖并不能证明对方有你的信息。默认不联系销售工作联系方式的公司。请先看[各地区的覆盖依据和申请入口](https://github.com/gary23w/f-ck_data_brokers/blob/main/docs/regional-coverage.md)，再决定联系哪一家。

| 居住地 | 邮件草稿 | 表单指引 | 浏览器或电话操作 |
| --- | ---: | ---: | ---: |
| 中国大陆 | 12 | 10 | 1 |
| 香港 | 4 | 7 | 1 |
| 澳门 | 3 | 4 | 1 |
| 台湾 | 5 | 6 | 2 |

中国大陆用户可用 Coresignal 表格申请移除本人的职业档案。香港和台湾用户可使用 The Trade Desk 的隐私申请表。请在服务商的官方网站完成核验。

运行 `python fuck_data_brokers.py find` 查看本地服务、依据和各自的命令。用 `letters` 单独建立的邮件草稿可能由定时任务发出，请及时核对。

* 在中国大陆，如无法在企查查自行核验企业身份，可用 `python fuck_data_brokers.py letters --match 企查查` 请客服移除本人的联系方式。天眼查也可以通过客服申请。请勿要求修改企业登记。
* 如应用使用极光、友盟+ 或 TalkingData，可指定该服务发信撤回授权。核验设备时，只在官方安全页面输入设备标识符。
* 运行 `python fuck_data_brokers.py forms --match 水滴信用` 获取本地表单指引和申请文字。百度号码、电话邦、腾讯手机管家的错误标记也可这样处理。请自行核验和提交。运行 `python fuck_data_brokers.py control 360` 查看如何用被标记的号码致电。
* 香港用户可运行 `python fuck_data_brokers.py letters --match HKJunkCall --my-number`，台湾用户可运行 `python fuck_data_brokers.py letters --match Whoscall --my-number`。按提示输入本人的 +852 或 +886 号码。号码将保存在这次申请的草稿和本地记录中。请勿输入验证码或通过邮件发送证件。
* 香港、澳门和台湾可运行 `python fuck_data_brokers.py control Vpon`。台湾也可用 `control Bridgewell`。链接可能改变默认浏览器的 Cookie，请在实际使用的浏览器中确认结果。

| 如果你找到了 | 运行这条命令 | 下一步 |
| --- | --- | --- |
| [Lusha 的记录](https://www.lusha.com/data/) | `python fuck_data_brokers.py letters --match "Lusha Systems, Inc"` | 在本地发送页核对中英文草稿和收件地址。确认后自行发送。也可查阅[官方移除页](https://www.lusha.com/privacy-center/request-removal/)。 |
| [AroundDeal 的记录](https://www.arounddeal.com/blog/unlocking-sales-and-marketing-success-in-the-asia-pacific-region) | `python fuck_data_brokers.py forms --match AroundDeal` | 查看本地表单页，核对[官方表单](https://www.arounddeal.com/remove-profile)要求的资料。由你决定是否提交。 |

AroundDeal 可能要求工作邮箱、公司、个人档案和 LinkedIn 链接。缺少资料时，请先询问是否有其他验证方式。请勿为了移除资料而新建公开档案。只想联系一家时，请保持 `business` 关闭。运行 `business on` 后，自动任务只会使用本次启用的工作联系人数据商名单。旧版本未保存名单的用户需要重新核对并启用。在中国大陆和香港，邓白氏申请仅限于退出营销名单。台湾用户可运行 `python fuck_data_brokers.py letters --match 鄧白氏`，根据[当地隐私声明](https://www.dnb.com.tw/Privacy-Policy)申请从商业联系数据库中移除本人的联系方式。

手动发送或提交成功后，运行 `python fuck_data_brokers.py sent REF`，把 `REF` 换成草稿上的编号。保存回执，使用 `python fuck_data_brokers.py status` 查看进度。请分别记录停止营销、隐藏页面和删除数据的结果。

## 无需设置即可打印空白模板

```
python fuck_data_brokers.py optout cn --kind removal
python fuck_data_brokers.py optout cn --kind listing
python fuck_data_brokers.py optout cn --kind device
python fuck_data_brokers.py optout general --lang zh-Hans
```

依次适用于要求停止营销并在符合条件时删除信息、移除企业名录中的私人联系方式、询问如何关闭应用画像，以及未确定适用法律时的通用请求。这些命令只输出文字。请勿把设备标识符写进普通邮件。

## 如果对方没有处理

保留原始申请、提交日期和回复，使用 `optout cn --kind followup` 起草跟进邮件。工具设置的 30 天提醒只是方便跟进。删除须符合法律规定的条件。请查阅[《个人信息保护法》原文](https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm)，尤其是第十五、二十四、二十七、四十四、四十七、五十和六十五条。涉及应用违规收集个人信息时，可查阅 [12321 的受理范围](https://12321.cn/user)。

这些模板供个人参考，未经当地律师或独立译者审核。欢迎在[项目问题区](https://github.com/gary23w/f-ck_data_brokers/issues)提供公开的地区覆盖证据、失效链接或译文建议。请删去截图中的个人信息、验证码和专属链接。
