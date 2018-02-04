#facebook #bot

## Save Asset
重複使用欲傳送予使用者的檔案，優化傳送速度

### Save with Send API
第一次傳送時，帶入 `is_reusable` 讓系統儲存，並在Response 中獲得attachment_id

## Quick Replies
在composer 上，提供使用者快速輸入訊息的元件
* 最多**11個**
* 構成為**標題** 與**圖片（圖示）**
* 也可傳送位置

當使用者使用quick reply 後，按鈕會消失，並且按鈕的**標題** 將會以訊息形式送出。接下來此訊息會被送至webhook ，除了標題以外，也會一併送出開發者設定的payload。

Best Practices
o 使用quick replies 在一些即刻回答的場景
o 簡潔，字數過長的quick replies 將會被截短
x 別在quick replies 上放你希望一直停留的資訊，quick replies 將會在下一則訊息後消失

## Sender Actions
可以自由控制**已讀** 與 **輸入中** 這兩種狀態。

## Message Tags
* 僅限使用於非促銷目的的內容
* Message Tags 讓開發者可以主動傳送訊息至已經24 小時沒有與粉絲專頁聯繫的使用者，不過僅限於特定幾種目的。

## Message Templates
Message templates 提供開發者更豐富的組織訊息方式，包含**按鈕**、**圖片**、**列表**、**文字**。
### Generic Template
* 圖片比例為**1.91:1**
* 主要用於有一致結構層級關係的訊息
* 具備內建Carousel （輪播） 的功能，若一次傳送複數個區塊
* **可用於明確有意義的連結**

### List Template
* 預設上，第一個元素會被作為cover image ，除非給定 `"top_element_style": "compact"`
* **二至四**個元素

### Button Template
* 至多三個button

### Open Graph Template
目前僅限制於分享歌曲

方式是讀取帶入URL 中的
* og:title
* og:audio
* music:musician
* og:site_name
* og:image

### Media Template
* 圖片與影片
* 也可直接傳送已經經過上傳的attachment_id 或facebook URL

### Receipt Template
收據式template
### Airline Templates
航班資訊template

## Buttons
注意：此部分僅為元件的spec ，Button 依照policy 可使用於不同的地方，然而並非每種地方的button 都可用以下所有的類型
### URL Button
* 直接在messenger 中開啟一個web view 的按鈕

可用於
* Persistent menu
* Generic template
* List template
* Button template
* Media template
* Open graph template

### Postback Button
* 傳送除了標題外，還帶入設定的payload 至webhook server

可用於
* Persistent menu
* Generic template
* List template
* Button template
* Media template

### Share Button
* 分享用按鈕
可用於
* Generic template
* List template
* Media template

## Persistent Menu
* 可放入URL Button、Postback Button
* 支援巢狀結構
* 一層陣列最多三個
* 若為巢狀結構，陣列中最多五個
* 可停用composer 於mobile app
* 支援本地化

## Broadcast Messages
* 必須有 **pages_messaging_subscriptions** 權限
* 不可使用於促銷用途
* 僅會出現在一般用戶的inbox ，不會出現在粉絲專頁的inbox
* 可利用使用者資訊來作客制化訊息，例如 hello {{first_name}}
* broadcast 的訊息必須要事先上傳至Messenger Platform ，並取得message_creative_id