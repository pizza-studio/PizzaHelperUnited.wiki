# 披萨小助手常见问题解答（FAQ）

本文仅解答那些无法由《披萨小助手隐私政策》与《披萨小助手用户许可协议与免责声明（EULA）》回答的问题。

## // 安全疑虑与软件可靠性答疑

#### Q: 该怎么使用小工具（小组件）？有没有 watchOS 小工具？

披萨小助手从 v5.0.3 版开始对 watchOS 提供小工具。有关如何在 Apple 设备上使用小工具的资讯，请咨询 Apple 支持。请注意：小工具的功能可能会因不同的操作系统及其年度更新而有所不同。

#### Q: 披萨小助手有没有 Android 版本？

暂无开发 Android 版本之计划。

#### Q: 使用该工具是否会导致游戏账号被停权？

根据到目前为止的反馈来看，迄今为止尚无先例。根据热心玩家向米哈游专属客服的求证，得到的答覆是游戏账号不会被停权。（《披萨小助手用户许可协议与免责声明（EULA）》有提及：**开发者对于因用户行为所导致之任何损害不承担任何责任**。）

#### Q: 我通过披萨小助手登入米游社 / HoYoLAB 账号的过程是安全的吗？

披萨小助手**对米游社账号是采取 QRCode 扫码登入的、不会牵涉到账号盗取的嫌疑**；对 HoYoLAB 账号虽然需要密码登入，但用户对自己账号的密码输入是**直接由 iOS 系统的安全键盘接管（macOS 平台则是 SecureEventInput 模式从硬件层面接管所有的键盘输入讯号）、然后直接被 iOS / macOS 内建的 WKWebView 转交给 HoYoLAB 完成登入**、才产生了可以由披萨小助手在所处设备赖以使用的 Cookie。**整个登入过程当中，披萨小助手始终无权截获用户对密码的键盘输入**。感谢 Apple 一直以来致力于对资讯安全环境的营造。

#### Q: 披萨小助手会怎么处理用户的抽卡记录？

在《披萨小助手隐私政策》有提及：玩家的抽卡记录只会被披萨小助手存放在这三个位置：

- 阁下使用披萨小助手时之 Apple 数字设备。
- 以及该数字设备当时所已经登入使用 iCloud Drive 的 Apple ID 之自身的 iCloud 私有云空间。
- 以及任何被登入该 Apple ID 使用 iCloud Drive 且有安装披萨小助手之数字设备。

虽然披萨小助手允许用户导入、导出抽卡记录，但开发团队不建议您将这些资料上交给任何可能会擅自公开统计结果的第三方网站。

#### Q: 披萨小助手的哪些网络服务会受到外界不可抗力之影响？

至少有这几类服务会受到影响：

1. HoYoLAB 或米游社：实时便笺、个人战报、账簿、游戏统计、抽卡记录获取、角色库存清单。
2. Enka Networks：角色展柜。
3. Yatta.moe：原神每日材料。
4. Ennead.cc：星穹铁道每日 HoYoLAB 纯文字新闻。

所受支持的每款游戏在各自的大版本更新时，往往伴随着上述服务的暂时不可用。特别是 Enka Networks，每次版本维护大概需要一至两天的时间。

## // App 与开发团队

#### Q: 我是星铁披萨小助手的用户，请问在迁移过来时需要注意什么？

一是资料同步：虽然基于统一披萨引擎的全新的披萨小助手可以通过 iCloud 读取到同一 Apple ID 下的星铁披萨小助手的云端资料，但同步读取资料是需要时间的、且可能受到包括网络连接状态等多方因素之影响。如希望能有更稳妥的迁移手段的话，您可以通过星铁披萨小助手将其本地账号全部导出为一个 JSON、再导入到目前的新版披萨小助手内。抽卡记录也可以用类似的手段迁移（使用 UIGF v4 格式）。

二是小工具（小组件）：全新的披萨小助手的所有看似给原神设计的小工具都是可以显示星穹铁道的内容的（洞天宝钱等原神专属小工具除外），直接在小工具设定里面选择您创建的星穹铁道专用的本地账号即可。依赖 iOS 内建的实时活动（Live Activity）功能实作的玩家体力计时器也可以用来显示星穹铁道的开拓力回满状态。对于小工具的自订背景的功能支持会欠奉一段时间，待诸多条件允许之后可能会再行实作。

#### Q: 披萨小助手的工作原理是什么？

米游社 / HoYoLAB 客户端应用（client app）会通过向米哈游 / Cognosphere 的服务器的后端请求游戏内的一些资讯。这个手段可以查询到一些与此有关的游戏状态资讯（比如玩家体力的回满进度，等）。披萨小助手使用您的 UID 与 Cookie 资讯可以重复这个查询过程、代替您使用这两款 App 向对应的服务器的后端请求游戏内的这些资讯、并展示于披萨小助手的主界面与小工具当中。《披萨小助手隐私政策》已经解释了与这些 Cookies 的使用有关的内容。

#### Q: 未来会收费吗？

米哈游不允许收费或植入收费广告，所以披萨小助手的所有功能都是免费提供开放使用的。

披萨小助手曾经接受过来自用户的自发捐赠（目前不再接受捐赠），且敝团队不会因此对捐赠者产生任何义务。这类捐赠内容会用于 App 开发、及其连带网络设施的维护。当然，通过 Apple App Store 发行软件所必须的 Apple Developer Program 会员身分的年费也会从这笔捐赠金报销。如有收到大宗捐赠的话，敝团队可能会公示他们的贡献。敝团队也可能会考虑在适当的时间点将用不完的经费捐赠给社会公益之用途。

#### Q: 小工具（小组件）是怎样自动更新玩家的账号的原粹树脂 / 开拓力 / 绝区电量状态的？

这些在披萨小助手被统称为「玩家体力（Stamina）」。从 5.0.4 版开始，披萨小助手的小工具每过一个玩家体力点恢复时间就会尝试向米游社 / HoYoLAB 服务器请求一次最新的实时便笺资料（里面包括了对应 UID 的原粹树脂 / 开拓力 / 绝区电量状态等资讯）。桌面小工具额外会有用于重载内容专用的刷新按钮。开启披萨小助手本体 App 时，所有小工具都会自动重新请求一次实时便笺资料。如果您未曾登入游戏消耗过玩家体力的话，理论上通过小工具显示的玩家体力的误差不会超过 1。

然而，对于3年以上的旧款iPhone机种来讲，哪怕有更换过新的电池，上述的小工具运作规律也会增加电力的消耗。因此，请在使用这类机种时尽量控制小工具的数量。

#### Q: 开发团队的自我介绍呢？如何解决其他疑问和讨论其他话题？

各位可以在披萨小助手的「关于」画面找到披萨小助手的 QQ 频道和 Discord 频道。从 2023 年四月开始，开发团队变成了三个人（Lava; Bill Haku; Shiki Suen）。各位可以在「关于」画面的右上角点一下「开发组」就能看到他们的联络资料。

#### Q: 请问何时会实作与绝区零有关的进阶功能？比如抽卡记录管理之类的。

至少一年内不会实作。原因有很多，但开发团队分身乏术也是重要原因之一。

## // 技术故障

> 本章节内容以披萨小助手 5.0 版开始的版本为讨论情形。

#### Q: iOS 锁屏小工具（小组件）无法加载出内容，怎么解决？

这有很大概率是小工具卡在资料获取状态了。可以进入锁屏小工具编辑状态，编辑对应的小工具的内容，重新选择本地账号（哪怕选择的还是之前的本地账号），这样可以触发锁屏小工具的内容更新流程。

#### Q: Apple Watch 无法从 iCloud 同步账号？

以 iOS 18 为例：先关闭披萨小助手的 iCloud 同步功能、再重新打开，并进入披萨小助手的本体应用、再静置一分钟，随后打开 Apple Watch App 尝试同步即可。具体操作方法为：在 iPhone 上点按「设定」-「你的 Apple 账号」-「iCloud」-「储存至 iCloud」，然后把页面往下翻，找到披萨小助手的开关，关掉之后再重新点开就可以了。

#### Q: 尝试添加小工具（小组件）时，找不到小工具。

请尝试重新启动系统后静置十分钟、不行的话再试试关闭再打开披萨小助手的通知，有较大概率解决。如果您在用 macOS 的且这样做之后该问题仍旧存在的话，请洽 Apple Support 让他们的专员引导您确认 App 是否被安装到了正确的位置、或者在不同的位置有重复安装。

#### Q: 错误码 -1（未获取到数据）或 错误码 10102、10103、10104（Cookie 与 UID 不对应）

检查是否开启米游社的实时便笺（或 HoYoLAB 的实时便笺）功能，并重新获取 Cookie。另请注意登入的账号本身是否正确。

#### Q: 错误码 10001 （Cookie 有误或 Cookie 失效）

建议将对应的本地账号重新登入。这个过程会重新获取 Cookie。

#### Q: 错误码 1008（UID 有误）

检查 UID 是否与您选择的服务器彼此对应（注意：是原神/星穹铁道/绝区零的UID，不是米游社通行证账号的 ID 数字）。如无法解决，请向我们反馈。另：披萨小助手自从 v5.0 版本开始，会在通过本地账号管理画面输入 UID 时自动尝试判定所属的服务器。

#### Q: 受米游社管辖的绝区零 UID 该如何自备设备指纹？

该功能需要对 iOS 版米游社 App 与米哈游服务器之间的通讯进行流量监听、获取 `x-rpc-device_fp` 字段。这种工具会为系统新增本地虚拟专用网络、来完成流量监听。

目前的唯一解决方案是由用户自己使用专门的流量监听工具来完成抓包工作。这里推荐 Stream Lab Inc. 开发的「Stream」这款专门用来抓包的 iOS 应用。

因为抓到的内容属于个人资讯，所以需要用户亲自完成。抓到的自己的设备的指纹也请仅供自己使用。

#### Q: 该怎样处理 Paimon.moe 的抽卡记录格式？

由于该网站提供的 Excel 抽卡记录格式缺失了太多关键资讯栏位（都是 UIGFv4 规定的），我们在此前针对原神披萨小助手实装 UIGFv4 支持的时候就已经彻底放弃了对 Paimon.moe 的私有 Excel 格式的支持。如果您有将资料读入披萨小助手等 UIGFv4 标准的应用内的需求，请向 Paimon.moe 提出建议。

#### Q: 该怎样针对「星穹铁道 UID」以及「受 HoYoLAB 管辖的原神 UID」获取抽卡记录？

该功能需要对这些游戏客户端（包括米哈游的云游戏）与米哈游服务器之间的通讯进行流量监听、筛选任何包含特定字段与域名的网址。这种工具会为系统新增本地虚拟专用网络、来完成流量监听。

目前的唯一解决方案是由用户亲自使用专门的流量监听工具来完成抓包工作。

- 如果您用的是 iOS 的话，这里推荐 Stream Lab Inc. 开发的「Stream」这款专门用来抓包的 iOS 应用。
- Windows 与 macOS 系统的抓包工具太多，不作赘述。

抓包规则就是筛选所有包含「`/api/getGachaLog`」路径内容的 URL。不同游戏的不同区服的抽卡网址的域名均以「`public-operation`」开头：

- 受米游社管辖的 UID 的抽卡网址的域名均以 `mihoyo.com` 结尾。
- 受 HoYoLAB 管辖的 UID 的抽卡网址的域名均以 `hoyoverse.com` 结尾。

抓包时需要用户在开启流量监听状态的情况下打开游戏内的抽卡记录（祈愿/跃迁记录）页面。

您抓取的网址的有效期可能只有一到两个小时，请尽快使用。

您抓取到的网址与资料属于您的个人隐私，请慎重考虑是否将相关数据分享给其他人。

$ EOF.


------------------

# 披薩小助手常見問題解答（FAQ）

本文僅解答那些無法由《披薩小助手隱私政策》與《披薩小助手使用者授權合約與免責聲明（EULA）》回答的問題。

## // 安全疑慮與軟體可靠性答疑

#### Q: 該怎麼使用小工具？有沒有 watchOS 小工具？

披薩小助手從 v5.0.3 版開始對 watchOS 提供小工具。有關如何在 Apple 裝置上使用小工具的資訊，請諮詢 Apple 支援。請注意：小工具的功能可能會因不同的作業系統及其年度更新而有所不同。

#### Q: 披薩小助手有沒有 Android 版本？

暫無開發 Android 版本之計劃。

#### Q: 使用該工具是否會導致遊戲帳號被停權？

根據到目前為止的反饋來看，迄今為止尚無先例。根據熱心玩家向米哈遊專屬客服的求證，得到的答覆是遊戲帳號不會被停權。（《披薩小助手使用者授權合約與免責聲明（EULA）》有提及：**開發者對於因使用者行為所導致之任何損害不承擔任何責任**。）

#### Q: 我藉由披薩小助手登入米遊社 / HoYoLAB 帳號的過程是安全的嗎？

披薩小助手**對米游社帳號是採取 QRCode 掃碼登入的、不會牽涉到帳號盜取的嫌疑**；對 HoYoLAB 帳號雖然需要密碼登入，但使用者對自己帳號的密碼輸入是**直接由 iOS 系統的安全鍵盤接管（macOS 平台則是 SecureEventInput 模式從硬體層面接管所有的鍵盤輸入訊號）、然後直接被 iOS / macOS 內建的 WKWebView 轉交給 HoYoLAB 完成登入**、才產生了可以由披薩小助手在所處裝置賴以使用的 Cookie。**整個登入過程當中，披薩小助手始終無權截獲使用者對密碼的鍵盤輸入**。感謝 Apple 一直以來致力於對資訊安全環境的營造。

#### Q: 披薩小助手會怎麼處理使用者的抽卡記錄？

在《披薩小助手隱私政策》有提及：玩家的抽卡記錄只會被披薩小助手存放在這三個位置：

- 閣下使用披薩小助手時之 Apple 數位裝置。
- 以及該數位裝置當時所已經登入使用 iCloud Drive 的 Apple ID 之自身的 iCloud 私有雲空間。
- 以及任何被登入該 Apple ID 使用 iCloud Drive 且有安裝披薩小助手之數位裝置。

雖然披薩小助手允許使用者匯入、匯出抽卡記錄，但開發團隊不建議您將這些資料上交給任何可能會擅自公開統計結果的第三方網站。

#### Q: 披薩小助手的哪些網路服務會受到外界不可抗力之影響？

至少有這幾類服務會受到影響：

1. HoYoLAB 或米遊社：實時便箋、個人戰報、帳簿、遊戲統計、抽卡記錄獲取、角色庫存清單。
2. Enka Networks：角色展櫃。
3. Yatta.moe：原神每日材料。
4. Ennead.cc：星穹鐵道每日 HoYoLAB 純文字新聞。

所受支援的每款遊戲在各自的大版本更新時，往往伴隨著上述服務的暫時不可用。特別是 Enka Networks，每次版本維護大概需要一至兩天的時間。

## // App 與開發團隊

#### Q: 我是星鐵披薩小助手的使用者，請問在遷移過來時需要注意什麼？

一是資料同步：雖然基於統一披薩引擎的全新的披薩小助手可以藉由 iCloud 讀取到同一 Apple ID 下的星鐵披薩小助手的雲端資料，但同步讀取資料是需要時間的、且可能受到包括連線狀態等多方因素之影響。如希望能有更穩妥的遷移手段的話，您可以藉由星鐵披薩小助手將其本機帳號全部匯出為一個 JSON、再匯入到目前的新版披薩小助手內。抽卡記錄也可以用類似的手段遷移（使用 UIGF v4 格式）。

二是小工具（小組件）：全新的披薩小助手的所有看似給原神設計的小工具都是可以顯示星穹鐵道的內容的（洞天寶錢等原神專屬小工具除外），直接在小工具設定裡面選擇您創建的星穹鐵道專用的本機帳號即可。依賴 iOS 內建的即時動態（Live Activity）功能實作的玩家體力計時器也可以用來顯示星穹鐵道的開拓力回滿狀態。對於小工具的自訂背景的功能支持會欠奉一段時間，待諸多條件允許之後可能會再行實作。

#### Q: 披薩小助手的工作原理是什麼？

米游社 / HoYoLAB 客體應用（client app）會藉由向米哈遊 / Cognosphere 的伺服器的後端請求遊戲內的一些資訊。這個手段可以查詢到一些與此有關的遊戲狀態資訊（比如玩家體力的回滿進度，等）。披薩小助手使用您的 UID 與 Cookie 資訊可以重複這個查詢過程、代替您使用這兩款 App 向對應的伺服器的後端請求遊戲內的這些資訊、並展示於披薩小助手的主介面與小工具當中。《披薩小助手隱私政策》已經解釋了與這些 Cookies 的使用有關的內容。

#### Q: 未來會收費嗎？

米哈遊不允許收費或植入收費廣告，所以披薩小助手的所有功能都是免費提供開放使用的。

披薩小助手曾經接受過來自使用者的自發捐贈（目前不再接受捐贈），且敝團隊不會因此對捐贈者產生任何義務。這類捐贈內容會用於 App 開發、及其連帶網路設施的維護。當然，藉由 Apple App Store 發行軟體所必須的 Apple Developer Program 會員身分的年費也會從這筆捐贈金報銷。如有收到大宗捐贈的話，敝團隊可能會公示他們的貢獻。敝團隊也可能會考慮在適當的時間點將用不完的經費捐贈給社會公益之用途。

#### Q: 小工具（小組件）是怎樣自動更新玩家的帳號的原粹樹脂 / 開拓力 / 絕區電量狀態的？

這些在披薩小助手被統稱為「玩家體力（Stamina）」。從 5.0.4 版開始，披薩小助手的小工具每過一個玩家體力點恢復時間就會嘗試向米遊社 / HoYoLAB 伺服器請求一次最新的實時便箋資料（裡面包括了對應 UID 的原粹樹脂 / 開拓力 / 絕區電量狀態等資訊）。桌面小工具額外會有用於重載內容專用的刷新按鈕。開啟披薩小助手本體 App 時，所有小工具都會自動重新請求一次實時便箋資料。如果您未曾登入遊戲消耗過玩家體力的話，理論上藉由小工具顯示的玩家體力的誤差不會超過 1。

然而，對於3年以上的舊款iPhone機種來講，哪怕有更換過新的電池，上述的小工具運作規律也會增加電力的消耗。因此，請在使用這類機種時盡量控制小工具的數量。

#### Q: 開發團隊的自我介紹呢？如何解決其他疑問和討論其他話題？

各位可以在披薩小助手的「關於」畫面找到披薩小助手的 QQ 頻道和 Discord 頻道。從 2023 年四月開始，開發團隊變成了三個人（Lava; Bill Haku; Shiki Suen）。各位可以在「關於」畫面的右上角點一下「開發組」就能看到他們的聯絡資料。

#### Q: 請問何時會實作與絕區零有關的進階功能？比如抽卡記錄管理之類的。

至少一年內不會實作。原因有很多，但開發團隊分身乏術也是重要原因之一。

## // 技術故障

> 本章節內容以披薩小助手 5.0 版開始的版本為討論情形。

#### Q: iOS 鎖屏小工具（小組件）無法加載出內容，怎麼解決？

這有很大概率是小工具卡在資料獲取狀態了。可以進入鎖屏小工具編輯狀態，編輯對應的小工具的內容，重新選擇本機帳號（哪怕選擇的還是之前的本機帳號），這樣可以觸發鎖屏小工具的內容更新流程。

#### Q: Apple Watch 無法從 iCloud 同步帳號？

以 iOS 18 為例：先關閉披薩小助手的 iCloud 同步功能、再重新打開，並進入披薩小助手的本體應用、再靜置一分鐘，隨後打開 Apple Watch App 嘗試同步即可。具體操作方法為：在 iPhone 上點按「設定」-「你的 Apple 帳號」-「iCloud」-「儲存至 iCloud」，然後把頁面往下翻，找到披薩小助手的開關，關掉之後再重新點開就可以了。

#### Q: 嘗試添加小工具（小組件）時，找不到小工具。

請嘗試重新啟動系統後靜置十分鐘、不行的話再試試關閉再打開披薩小助手的通知，有較大概率解決。如果您在用 macOS 的且這樣做之後該問題仍舊存在的話，請洽 Apple Support 讓他們的專員引導您確認 App 是否被安裝到了正確的位置、或者在不同的位置有重複安裝。

#### Q: 錯誤碼 -1（未獲取到數據）或 錯誤碼 10102、10103、10104（Cookie 與 UID 不對應）

檢查是否開啟米遊社的實時便箋（或 HoYoLAB 的實時便箋）功能，並重新獲取 Cookie。另請注意登入的帳號本身是否正確。

#### Q: 錯誤碼 10001 （Cookie 有誤或 Cookie 失效）

建議將對應的本機帳號重新登入。這個過程會重新獲取 Cookie。

#### Q: 錯誤碼 1008（UID 有誤）

檢查 UID 是否與您選擇的伺服器彼此對應（注意：是原神/星穹鐵道/絕區零的UID，不是米遊社通行證帳號的 ID 數字）。如無法解決，請向我們反饋。另：披薩小助手自從 v5.0 版本開始，會在藉由本機帳號管理畫面輸入 UID 時自動嘗試判定所屬的伺服器。

#### Q: 受米遊社管轄的絕區零 UID 該如何自備設備指紋？

該功能需要對 iOS 版米遊社 App 與米哈遊伺服器之間的通訊進行流量監聽、獲取 `x-rpc-device_fp` 字段。這種工具會為系統新增本機虛擬專用網路、來完成流量監聽。

目前的唯一解決方案是由使用者自己使用專門的流量監聽工具來完成抓包工作。這裡推薦 Stream Lab Inc. 開發的「Stream」這款專門用來抓包的 iOS 應用。

因為抓到的內容屬於個人資訊，所以需要使用者親自完成。抓到的自己的設備的指紋也請僅供自己使用。

#### Q: 該怎樣處理 Paimon.moe 的抽卡記錄格式？

由於該網站提供的 Excel 抽卡記錄格式缺失了太多關鍵資訊欄位（都是 UIGFv4 規定的），我們在此前針對原神披薩小助手實裝 UIGFv4 支持的時候就已經徹底放棄了對 Paimon.moe 的私有 Excel 格式的支持。如果您有將資料讀入披薩小助手等 UIGFv4 標準的應用內的需求，請向 Paimon.moe 提出建議。

#### Q: 該怎樣針對「星穹鐵道 UID」以及「受 HoYoLAB 管轄的原神 UID」獲取抽卡記錄？

該功能需要對這些遊戲客戶端（包括米哈遊的雲遊戲）與米哈遊伺服器之間的通訊進行流量監聽、篩檢任何包含特定字段與域名的網址。這種工具會為系統新增本機虛擬專用網路、來完成流量監聽。

目前的唯一解決方案是由使用者親自使用專門的流量監聽工具來完成抓包工作。

- 如果您用的是 iOS 的話，這裡推薦 Stream Lab Inc. 開發的「Stream」這款專門用來抓包的 iOS 應用。
- Windows 與 macOS 系統的抓包工具太多，不作贅述。

抓包規則就是篩檢所有包含「`/api/getGachaLog`」路徑內容的 URL。不同遊戲的不同區服的抽卡網址的域名均以「`public-operation`」開頭：

- 受米遊社管轄的 UID 的抽卡網址的域名均以 `mihoyo.com` 結尾。
- 受 HoYoLAB 管轄的 UID 的抽卡網址的域名均以 `hoyoverse.com` 結尾。

抓包時需要使用者在開啟流量監聽狀態的情況下打開遊戲內的抽卡記錄（祈願/躍遷記錄）頁面。

您抓取的網址的有效期可能只有一到兩個小時，請儘快使用。

您抓取到的網址與資料屬於您的個人隱私，請慎重考慮是否將相關資料分享給其他人。

$ EOF.

------------------

# The Pizza Helper FAQ

This document only addresses questions not covered by *The Pizza Helper Privacy Policy* and *The Pizza Helper End-User License Agreement and Disclaimer*.

## // Security Concerns and Usability of App Features

#### Q: How to use widgets? Are widgets available for watchOS?

The Pizza Helper introduced watchOS widgets since v5.0.3. For information on how to use widgets on Apple devices, please consult Apple Support. Please note that widget functionalities may vary across different operating systems and their annual updates.

#### Q: Is there an Android version of The Pizza Helper?

Currently, there are no plans to develop an Android version.

#### Q: Will using this tool result in my game account being suspended?

Based on feedback received so far, there have been no reports of this happening. According to confirmation from enthusiastic players who contacted miHoYo's dedicated customer service, the response was that game accounts will not be suspended. (*The Pizza Helper End-User License Agreement and Disclaimer* mentions: **The developer is not responsible for any damages caused by user actions**.)

#### Q: Is it safe for me to login my Miyoushe / HoYoLAB account via The Pizza Helper?

**Miyoushe account logins in this app is through QRCode scan which does not need a password input**; For HoYoLAB accounts, **the process is protected by different methods supplied by Apple which varies by your device type**: if iOS, the system-provided secure input keyboard on your screen is the one retrieving your password input; if macOS, the system-provided hardware-level SecureEventInput API directly retrieving your physical keyboard inputs. **Both inputs will be directly passed through WKWebView to HoYoLAB login page**. Then the server generates the device-specific Cookie which this app utilizes for servicing the user's information needs. **This entire process is not interceptable by anyone else (nor The Pizza Helper app)**. Thanks to Apple for making these security efforts.

#### Q: How does The Pizza Helper handle users' gacha records?

As mentioned in *The Pizza Helper Privacy Policy*, players' gacha records are stored only in these three locations:

- The Apple device you use for The Pizza Helper.
- The iCloud private cloud space of the Apple ID currently signed in to iCloud Drive on that device.
- Any other digital devices logged into that Apple ID with iCloud Drive enabled and The Pizza Helper installed.

Although The Pizza Helper allows users to import and export gacha records, the development team does not recommend sharing these records to any third-party websites that may disclose statistical results without permission.

#### Q: Which online services of The Pizza Helper might be affected by external factors beyond our control?

At least the following types of services could be affected:

1. **HoYoLAB or miHoYo Community:** Real-time notes, personal battle reports, ledgers, game statistics, gacha record retrieval, character inventory lists.
2. **Enka Networks:** Character showcases.
3. **Yatta.moe:** Genshin Impact daily materials.
4. **Ennead.cc:** Star Rail daily HoYoLAB news (plain-text only).

Each supported game, during its major version updates, often comes with temporary unavailability of the aforementioned services. Especially Enka Networks, each version maintenance typically takes one to two days.

## // App and Development Team

#### Q: I am a refugee of the Pizza Helper for HSR. What should I be aware of when migrating to this new app?

1. **Data Sync**: Although the new unified Pizza Helper engine can read cloud data from Pizza Helper for HSR on the same Apple ID via iCloud, the data synchronization may take time and can be affected by factors like connection status. For a more reliable migration, you can export your local accounts from Pizza Helper for HSR as a JSON file (profile package) and import it into the new version of The Pizza Helper. Gacha records can also be migrated using a similar method (via file exchange conforming to UIGF v4 format).

2. **Widgets**: All widgets in the new The Pizza Helper that seem to be designed for Genshin Impact can now also display Star Rail content (excluding Genshin-specific widgets like the Realm Currency). Simply select the local profile dedicated to Star Rail in the widget settings. The Stamina Timer, implemented using iOS's built-in Live Activity feature, can also be used to show the Trailblaze Power refill status in Star Rail. Custom background support for widgets will be delayed for some time and may be implemented later, depending on conditions.

#### Q: How does The Pizza Helper work?

The miHoYo / HoYoLAB client app requests game-related information from the miHoYo / Cognosphere server backend. This method can retrieve some game state information (such as stamina refill progress, etc.). The Pizza Helper uses your UID and Cookie information to replicate this query process and request this data from the corresponding server backend on your behalf, displaying it in The Pizza Helper's main interface and widgets. The Privacy Policy already explained how the Cookies will be used.

#### Q: Will there be any charges in the future?

miHoYo does not allow charging or embedding ads, so all features of The Pizza Helper are freely available. 

The Pizza Helper did accept voluntary donations from users for a while, and the development team does not have any obligations to the donors. These donations will be used for app development and maintenance of associated network infrastructure. Of course, the annual fee for the Apple Developer Program membership required to distribute software via the Apple App Store will be reimbursed from this donation fund. If large donations are received, the team may publicly acknowledge the contributors. The team may also consider donating any unused funds to charitable causes at an appropriate time.

#### Q: How do widgets automatically update a player's account status for Original Resin / Trailblaze Power / ZZZ Energy?

These are collectively referred to as "player stamina" in The Pizza Helper. Since version 5.0.4, The Pizza Helper's widgets will attempt to request real-time note data from the Miyoushe / HoYoLAB servers every certain minutes necessary for the recovery of a stamina point (which differs among supported game titles). The real-time note data includes the corresponding UID's Original Resin / Trailblaze Power / ZZZ Energy status. Desktop widgets also include a refresh button for reloading content. When you open The Pizza Helper app, all widgets will automatically request real-time data again. If you haven’t consumed stamina in-game, the stamina discrepancy shown in the widgets should not exceed 1.

However, for iPhone models that are more than 3 years old, even if the battery has been replaced with a new one, the above widget operating mode will put a strain on battery life, so please try to minimize the number of widgets you use on such models.

#### Q: How can I learn more about the development team or discuss other topics?

You can find the development team's QQ channel and Discord channel in the "About" section of The Pizza Helper. Since April 2023, the development team has grown to three members (Lava; Bill Haku; Shiki Suen). You can click "Development Team" at the top-right corner of the "About" section to see their contact details.

#### Q: Any plan on implementing advanced features regarding Zenless Zone Zero? e.g. Gacha Record Management, etc.

These features won't be considered to implment in at least a year. There were too many reasons and concerns behind this decision, but one of them is that we are almost running out of our available time on this project.

## // Technical Issues

> This section discusses issues starting from The Pizza Helper version 5.0.

#### Q: The iOS lock screen widgets are not loading content. How can I fix this?

This is likely because the widget is stuck in the data retrieval state. You can enter the lock screen widgets' edit mode, modify the widget content, and reselect the local profile (even if it's the same as the previous one). This will trigger the content update process.

#### Q: Apple Watch is unable to sync accounts from iCloud?

For iOS 18: First, turn off The Pizza Helper's iCloud sync feature, then turn it back on. Open The Pizza Helper app and leave it idle for a minute, then try syncing through the Apple Watch app. Please consult Apple Support for further instructions.

#### Q: Can't find widgets when trying to add them?

Try restarting the system and wait 10 minutes. If that doesn’t work, try turning off and on The Pizza Helper's notifications. This has a high chance of resolving the issue. If you're on macOS and the problem persists, please contact Apple Support to ensure that the app is installed in the correct location or is not duplicated in multiple locations.

#### Q: Error codes -1 (data not retrieved) or 10102, 10103, 10104 (Cookie and UID mismatch)

Check whether the real-time notes feature in Miyoushe or HoYoLAB is enabled and retrieve a new Cookie. Also, make sure the logged-in account is correct.

#### Q: Error code 10001 (Cookie error or expired Cookie)

It is recommended to log in again with the corresponding local profile. This process will retrieve a new Cookie.

#### Q: Error code 1008 (UID error)

Check if the UID corresponds to the server you selected (note: this refers to the Genshin Impact / Star Rail / Zenless Zone Zero UID, not the miHoYo / HoYoVerse Passport ID Number of your Miyoushe / HoYoLAB account). If you can't resolve the issue, please report it to us. Since version 5.0, The Pizza Helper will automatically attempt to determine the server when entering the UID in the local profile management screen.

#### Q: How to prepare device fingerprints for a Zenless Zone Zero UID governed by Miyoushe?

(This question is irrelevant to those UIDs governed by HoYoLAB.)

This function requires traffic monitoring between the iOS version of the Miyoushe App and miHoYo server, specifically to obtain the `x-rpc-device_fp` field. Such tools will create a local virtual private network for the system to enable traffic monitoring.

The only current solution is for the user to use specialized traffic monitoring tools to perform packet capturing. We recommend "Stream" by Stream Lab Inc., an iOS app specifically designed for packet capture.

The captured contents are personal information. We suggest that the user captures & users his / her own data by himself / herself.

#### Q: How to handle the Paimon.moe gacha record format?

Due to the lack of critical information fields in the Excel gacha record format provided by the website (which are all specified by UIGFv4), we have already completely abandoned support for the proprietary Excel format of Paimon.moe when implementing UIGFv4 support in (the previously) Genshin Pizza Helper. This feature is indeed not implemented in (currently) The Pizza Helper. If you need to import the data into applications that support the UIGFv4 standard, please send a feature request to Paimon.moe.

#### Q: How to obtain gacha records for "Star Rail UID" and "Genshin UID hosted by HoYoLAB"?

This function requires traffic monitoring between these game clients (including miHoYo's cloud games) and the miHoYo server, specifically to filter any URLs containing specific fields and domains. This tool will create a local virtual private network to enable traffic monitoring.

The only current solution is for the user to personally use specialized traffic monitoring tools to perform packet capturing.

- If you're using iOS, we recommend "Stream" by Stream Lab Inc., an iOS app specifically designed for packet capture.
- There are too many packet capture tools for Windows and macOS systems to list here.

The packet capturing rule is to filter all URLs containing the path "`/api/getGachaLog`". The domains of gacha URLs for different game regions will all start with "`public-operation`":

- Gacha URLs for UIDs governed by Miyoushe will have domains ending with `mihoyo.com`.
- Gacha URLs for UIDs governed by HoYoLAB will have domains ending with `hoyoverse.com`.

While capturing packets, the user needs to open the gacha record page (Wish / Warp history) in the game while traffic monitoring is active.

The validity period of the URL you capture may only be one or two hours, so please use it as soon as possible.

The URL & data you capture is of your personal privacy; please carefully consider whether to share it with others.

$ EOF.


------------------

# ピザ助手 FAQ

この文書は、「ピザ助手 プライバシーポリシー」および「ピザ助手アプリ使用者許諾契約及び免責声明」で言及されていない内容のみの質問に対応しています。

## // セキュリティに関する懸念、且つアプリの機能の信頼性

#### Q: ウィジェットはどうやって使いますか。watchOS でもウィジェットが利用できますか。

ピザ助手（無印）は v5.0.3 版にて watchOS のウィジェットを正式に提供し始めました。Apple デバイスでのウィジェットの使い方については、Apple サポートをご確認ください。ウィジェットの機能は、オペレーティングシステムやその年次アップデートによって異なる場合があります。

#### Q: ピザ助手のAndroid版はございますか？

現在、Android版の開発予定はございません。

#### Q: このツールを使用すると、ゲームアカウントが停止されることはございますか？

これまでそのような報告はございません。miHoYoの専用カスタマーサービスに連絡した熱心なプレイヤーからの確認によれば、ゲームアカウントが停止されることはないとのことです。(*ピザ助手アプリ使用者許諾契約及び免責声明* には次のように記載されています: **開発者は使用者の行為による損害について一切責任を負わぬ**。）

#### Q: ピザ助手を通じて、米遊社 / HoYoLABアカウントにログインしても安全ですか？

**米遊社アカウントへのログインはQRコードスキャンを通じて行われ、パスワードの入力は不要です**。HoYoLABアカウントの場合、**iOSデバイスではシステム提供のセキュアな入力キーボードがパスワードの入力を取得し、macOSではハードウェアレベルのSecureEventInput APIが直接物理キーボードの入力を取得します**。**両方の入力はWKWebViewを通じてHoYoLABのログインページに直接渡されます**。その後、サーバーはデバイス固有のクッキーを生成し、このアプリは使用者の「情報のニーズ」に応じてそれを利用します。**この過程は他の誰にも（ピザ助手アプリにも）傍受されません**。Appleのセキュリティ対策に感謝します。

#### Q: ピザ助手は使用者のガチャ記録をどのように扱いますか？

*ピザ助手 プライバシーポリシー* に記載されているように、プレイヤーのガチャ記録は以下の3つの場所にのみ保存されます（柔らかい日本語で言い直します）：

- 使用者が当アプリを使用しているApple製のデジタルデバイス。
- 使用者のApple IDに紐づけられているiCloud個人クラウド空間。
- 同じApple IDにてiCloud Driveにログインし、当アプリがインストールされている他のデジタルデバイス。

ピザ助手は使用者がガチャ記録をインポートおよびエクスポートできるようにしていますが、開発チームはこれらの記録を「勝手に統計結果を公開する第三者とそのウェブサイト」に共有することを推奨していません。

#### Q: ピザ助手（無印）のネットワークサービスはどのような不可抗力に影響を受けますか。

少なくとも下記のサービス提供者に関わります：

1. HoYoLAB と米游社：リアルタイム便箋、個人作戦報告、元帳、統計簿、ガチャ記録の受け取り、「持っているキャラの一覧」。
2. Enka Networks：キャラクターショーケース。
3. Yatta.moe：原神の毎日の材料情報。
4. Ennead.cc：スターレイルの公式ニュース（プレーンテキスト）。

このアプリがサポートしているゲームは大規模なアップデートの際に、上記の関連サービスが一時的に利用できなくなることがあります。特に Enka Networks では、アップデートに伴うメンテナンスに1～2日かかるのが一般的です。

## // アプリと開発チーム

#### Q: 『崩スタピザ助手』の使用者です。この新しい『ピザ助手（無印）』に移行する際に注意すべきことはございますか？

1. **データ同期**：新しい『統一ピザ助手エンジン』で稼働している『ピザ助手（無印）』は、同じApple IDでiCloudを通じて『崩スタピザ助手』のクラウドデータを読み取ることができますが、データ同期には時間がかかる場合があり、接続状態などの要因によって影響を受けることがございます。より確実な移行を行うためには、『崩スタピザ助手』からローカルアカウントをJSONファイル（プロファイル統括パッケージ）として書き出し、『ピザ助手（無印）』に読み込むすることをお勧めします。ガチャ記録も同様の方法で移行できます（UIGF v4形式に準拠したファイル交換を通じて）。

2. **ウィジェット**：『ピザ助手（無印）』では、『原神』専用のウィジェットも『スターレイル』のコンテンツを表示できるようになりました（洞天集宝盆などの『原神』固有のウィジェットは除く）。ウィジェット設定で『スターレイル』用のローカルプロファイルを選択してください。iOSの組み込みLive Activity機能を使って実装されたスタミナタイマーも、『スターレイル』での開拓力の補充状況を表示するために使用できます。ウィジェットのカスタム背景サポートは一時的に遅れる可能性があり、条件によって後で実装される予定です。

#### Q: ピザ助手はどのように動作しますか？

miHoYo / HoYoLABクライアントアプリは、miHoYo / Cognosphereサーバーバックエンドからゲーム関連の情報をリクエストします。この方法では、ゲームの状態情報（例えば、スタミナの補充進行状況など）を取得できます。ピザ助手は、あなたのUIDとクッキー情報を使用してこのクエリ過程を再現し、あなたの代わりに対応するサーバーバックエンドからデータをリクエストし、その情報をピザ助手のメインインターフェースやウィジェットに表示します。Cookies の取り扱いの安全配慮について、プライバシーポリシーで既に説明済みですので、その説明をご参考にしてください。

#### Q: 将来的に料金が発生することはございますか？

miHoYoは課金や広告の埋め込みを許可していないため、ピザ助手のすべての機能は無料で利用できます。

ピザ助手は使用者からの任意の寄付を受け入れていましたが、開発チームは寄付者に対して義務を負いません。これらの寄付はアプリの開発や関連するネットワークインフラの維持に使用されます。もちろん、Apple Developer Programメンバーシップの年間費用もこの寄付金から支払われます。大きな寄付を受けた場合、チームは寄付者を公に認めることがございます。チームはまた、適切なタイミングで未使用の寄付金を慈善団体に寄付することを検討することがございます。

#### Q: ウィジェットはどのようにしてプレイヤーのアカウントステータス（天然樹脂、開拓力、ZZZエネルギー）を自動更新しますか？

これらはピザ助手内で「プレイヤースタミナ」として総称されます。バージョン5.0.4以降、ウィジェットは「1点ごとのスタミナの回復に要る時間」ごとに米遊社 / HoYoLABサーバーから2時間ごとにリアルタイムデータをリクエストしようと試みます（対応するUIDの天然樹脂、開拓力、ZZZエネルギーステータスを含む）。デスクトップウィジェットには、コンテンツを再読み込みするためのリフレッシュボタンも含まれています。ピザ助手アプリを開くと、すべてのウィジェットは自動的にリアルタイムデータを再リクエストします。ゲーム内でスタミナを消費していない場合、ウィジェットに表示されるスタミナの差異は1を超えることはございません。

ところが、３年以上古い iPhone 機種には、たとえ電池が新品交換したとしても、上記のウィジェットの稼働パターンは電力の消耗の負担が掛かりますので、このような機種をお持ちしている方はできる限りウィジェットの数をお控えくださいませ。

#### Q: 開発チームについてもっと知りたい、または他のトピックについて話し合いたいですか？

開発チームのQQチャンネルやDiscordチャンネルは、ピザ助手の「設定」セクションにございます。2023年4月から、開発チームは3人のメンバー（Lava、Bill Haku、Shiki Suen）で構成されています。「設定」セクションの右上隅にある「開発チーム」をクリックすると、彼らの連絡先情報を見ることができます。

## // 技術的な問題

> このセクションでは、ピザ助手（無印）バージョン5.0以降の問題について説明します。

#### Q: iOSのロック画面ウィジェットがコンテンツを読み込まない。どうすれば修正できますか？

これは、ウィジェットがデータ取得状態で固まっている可能性がございます。ロック画面ウィジェットの編集モードに入り、ウィジェットの内容を変更し、ローカルプロファイルを再選択してください（前のものと同じでも構いません）。これにより、コンテンツの更新過程がトリガーされます。

#### Q: Apple WatchがiCloudからアカウントを同期できません？

iOS 18の場合：まず、ピザ助手のiCloud同期機能をオフにし、再度オンにします。その後、ピザ助手アプリを開いて1分ほど放置し、Apple Watchアプリを通じて同期を試みてください。さらにサポートが必要な場合は、Apple Supportにお問い合わせください。

#### Q: ウィジェットを追加しようとすると見つからない？

システムを再起動し、10分ほど待ってください。それでも解決しない場合は、ピザ助手の通知をオフにした後、再度オンにしてみてください。これで問題が解決する可能性が高いです。macOSで問題が解決しない場合は、Apple Supportに連絡して、アプリが正しい場所にインストールされているか、重複してインストールされていないか確認してください。

#### Q: エラーコード-1（データが取得できない）または10102、10103、10104（クッキーとUIDの不一致）

米遊社またはHoYoLABでリアルタイム便箋機能が有効になっているか確認し、新しいクッキーを取得してください。また、ログインしているアカウントが正しいことを確認してください。

#### Q: エラーコード10001（クッキーエラーまたはクッキーの期限切れ）

対応するローカルプロファイルで再度ログインすることをお勧めします。この過程で新しいクッキーが取得されます。

#### Q: エラーコード1008（UIDエラー）

UIDが選択したサーバーに対応しているか確認してください（注意：これは『原神』 / 『スターレイル』 / 『ゼンレスゾンゼロ』のUIDであり、米遊社アカウント・HoYoLABアカウントのID番号ではございません）。問題が解決しない場合は、報告してください。バージョン5.0以降、ピザ助手はローカルプロファイル管理画面でUIDを入力する際にサーバーを自動的に判定しようとします。

#### Q: ゼンレスゾンゼロ UID（米遊社在籍）のデバイス指紋をどのように準備すればよいか？

（この質問は、HoYoLAB在籍のUIDとは無関係です。）

この機能は、iOS版米遊社アプリと株式会社米哈遊のサーバー間の通信を監視し、特に`x-rpc-device_fp`フィールドのデータ値を取得する必要があります。このようなツールは、通信監視を有効にするためにシステムにローカル仮想専用ネットワーク（VPN）を作成します。

現在の唯一の解決策は、使用者自身が専門的な通信監視ツールを使用してパケットキャプチャを行うことです。ここでは、Stream Lab Inc.が開発したiOS専用のパケットキャプチャアプリ「Stream」を推奨します。

キャプチャした内容は個人情報です。使用者ががご自身のデータをキャプチャし、ご自身だけで用いることを推奨します。

#### Q: Paimon.moeのガチャ記録フォーマットはどう処理すればよいか？

当該サイトが提供するExcel形式のガチャ記録フォーマットには、UIGFv4規定に従った重要な情報欄が不足しているため、この前「原神ピザ助手」にはUIGFv4対応を実装した際に、Paimon.moeの独自Excelフォーマットのサポート機能を完全に放棄しました。この機能は現在の「ピザ助手（無印）」にも実装されていません。当該サイトのガチャ記録データをUIGFv4標準に対応するアプリに読み込む必要がある場合は、Paimon.moeには「UIGFv4で記録を書き出す機能を実装なさる」よう、ご要求くださいませ。

#### Q: 「星穹鉄道 UID」および「HoYoLABがホストする原神UID」のガチャ記録をどのように取得すればよいか？

この機能は、これらのゲームクライアント（米哈遊のクラウドゲームを含む）と米哈遊サーバー間の通信を監視し、特定のフィールドやドメインを含むURLを検出する必要があります。このツールは、通信監視を有効にするためにシステムにローカル仮想専用ネットワーク（VPN）を作成します。

現在の唯一の解決策は、使用者が専門的な通信監視ツールを使用してパケットキャプチャを行うことです。

- iOSを使用している場合は、Stream Lab Inc.が開発した「Stream」というiOSアプリを推奨します。
- WindowsおよびmacOSのパケットキャプチャツールは多すぎるため、詳細は省略します。

パケットキャプチャのルールは、「`/api/getGachaLog`」パスを含むすべてのURLを検出することです。異なるゲーム地域のガチャURLのドメインはすべて「`public-operation`」で始まります：

- 米遊社在籍のUIDのガチャURLのドメインは、`mihoyo.com`で終わります。
- HoYoLAB在籍のUIDのガチャURLのドメインは、`hoyoverse.com`で終わります。

パケットキャプチャ時には、使用者が通信監視を有効にした状態で、ゲーム内のガチャ記録ページ（祈願／跳躍記録）を開く必要があります。

キャプチャしたURLの有効期限は1〜2時間しかない可能性があるため、できるだけお早めにご使用くださいませ。

キャプチャしたURLなどのものは個人情報です。他者と共有するかどうかは慎重に検討してください。

$ EOF.


------------------

