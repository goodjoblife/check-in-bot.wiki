## 1. 建立粉絲專頁
詳見 [官方文件](https://www.facebook.com/help/104002523024878?helpref=about_content)

## 2. 新增一個 facebook 應用程式
1. 進入 [Facebook developer console](https://developers.facebook.com/)，點選右上角，我的應用程式，新增應用程式
![2017-12-30 4 33 50](https://user-images.githubusercontent.com/3805975/34452679-4e7c614a-ed80-11e7-854b-30c72b154707.png)

2. 給這個 應用程式 (app) 一個名字，並填寫聯絡 email 
![2017-12-30 4 34 20](https://user-images.githubusercontent.com/3805975/34452681-4ea43472-ed80-11e7-8f6a-fd3ec03c52fa.png)

3. 種類選 messenger 
![2017-12-30 4 34 46](https://user-images.githubusercontent.com/3805975/34452682-4ecc7d38-ed80-11e7-959d-bdc2bb286533.png)

4. 從左邊「產品」-> 「Messenger」可以進到設定頁。這邊是綁定這個 app 到粉絲專頁，產生權杖 （accessToken）。
![2017-12-30 4 35 23](https://user-images.githubusercontent.com/3805975/34452683-4ef2e70c-ed80-11e7-9f01-04b062a8f4e5.png)

5. 這邊要設定 webhook 
![2017-12-30 4 35 35](https://user-images.githubusercontent.com/3805975/34452684-4f1b7b7c-ed80-11e7-9799-1ecb4d5c907c.png)

6. webhook 要放 bot server 的 url，以及驗證權杖 (verifyToken）。這邊的驗證權杖跟 accessToken 無關，可以自己取，可以亂數產生一個放進去。這個驗證權杖的目的是讓你的 bot server 不要隨便收到 request 就回應，而是看到這個 token 才回。
下放註冊的事件中，請至少選取 `messages` & `messages_postback` 。
![2017-12-30 4 56 47](https://user-images.githubusercontent.com/3805975/34452815-9c5b8b96-ed82-11e7-8b4a-db808e720163.png)

7. 設定應用程式測試員
左邊的「角色」點下去後，右邊可以設定不同角色，方便團隊夥伴做測試。在 App 還沒通過審查＆設定公開之前，只有這些人可以測試你的 app 。
![2017-12-30 5 13 46](https://user-images.githubusercontent.com/3805975/34452976-f33de920-ed84-11e7-9e90-574ee55ed8c3.png)

8. 左邊的「主控版」點下去後，可以在右邊看到 appId （應用程式編號）＆ appSecret （這個 app 的密碼）
![2017-12-30 4 35 55](https://user-images.githubusercontent.com/3805975/34452685-4f426f7a-ed80-11e7-95dc-85001c75b238.png)

操作完以上的步驟後，你會拿到四個值，分別是：

1. `appId`：應用程式編號
2. `appSecret`：應用程式密鑰
3. `accessToken`：綁定粉專的權杖
4. `verifyToken`：bot server 驗證權杖

這四個值是建立 bot server 必須的，請務必保密，不要隨意放在不安全的地方。

## 3. 伺服器設置

### 1. clone repository

```sh
git clone git@github.com:goodjoblife/check-in-bot.git

cd check-in-bot
yarn install # 請使用 node >= 7.6 版本
```

### 2. 設定環境變數

參考 `config/default.js`，建立新的 `config/development.js`

```js
module.exports = {
  MONGODB_URI: "你的 MONGODB URI",
  CORS_ANY: "TRUE", // 方便本地開發
  ACCESS_TOKEN: "xxx",
  VERIFY_TOKEN: "xxx",
  APP_ID: "xxx",
  APP_SECRET: "xxx",
  FRONTEND_URL: "http://localhost:3000", // 如果有同時開發前端，否則不需要
};
```

### 3.1. 若使用 heroku server

3.1.1. 如果你要使用 heroku server ，先把這個 [Tutorial](https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction) 玩一玩，你就會知道如何 deploy 你的 app 上去

3.1.2. 使用 heroku mlab 的 add-on，就會有個 500 mb 的 mongodb 可以用

3.1.3. 進 https://dashboard.heroku.com/apps/:app-id/settings 頁面，把上述四個必要的值設定進去

### 3.2. 若本地開發，使用 ngrok (小白補充)

這邊 callback url 可以使用 `ngrok`，就不需要自己擁有一個 public domain (heroku) 就可以用 Messenger 打 request 到你 localhost

3.2.1. ngrok 下載: https://ngrok.com/download

3.2.2. 下載之後只要執行 `./ngrok http <PORT>`

3.2.3. 一直開著會拿到 http 和 https 的 ngrok 連結 (E.g. https://xxx.ngrok.io)

3.2.4. 拿這個連結填入到上面設定 webhook 的回呼網址

3.2.5. 之後跟機器人聊天，應該就要可以看到從 Facebook 打 API 到 ngrok 的 request 了!

### 4. 設定 bot profile

```sh
npm run bottender:profile:set
```

## 4. 設定臉書粉絲專頁 (開發選用)
先進到臉書粉絲專頁的「設定」頁面，左邊有個 Messenger 平台

![2017-12-30 7 16 32](https://user-images.githubusercontent.com/3805975/34453723-161c6230-ed96-11e7-9f98-d75ac95d2000.png)

選由機器人自動回覆，下面則是把你的 facebook app 綁定成 primary receiver 

![2017-12-30 7 15 13](https://user-images.githubusercontent.com/3805975/34453722-15f6681e-ed96-11e7-9d2a-febc9086325b.png)

如果粉專要對外公開，記得在「一般」設定的地方，把臉書專頁設成公開！

![2017-12-30 7 14 53](https://user-images.githubusercontent.com/3805975/34453721-15cabdd6-ed96-11e7-8981-f990925fd90a.png)

## 5. 送審核 (開發選用)
facebook 在通過審核之前，都只有測試人員可以使用，所以記得送審核，才能對外發布。
進到 [facebook developer console](https://developers.facebook.com/apps/)，進到你的 facebook app

左邊產品選 messenger 
![2017-12-30 7 20 31](https://user-images.githubusercontent.com/3805975/34453738-9925402a-ed96-11e7-827c-ae74215a19c6.png)

往下捲可以看到這個區塊，選 pages_messages 新增到提交內容
![2017-12-30 7 20 41](https://user-images.githubusercontent.com/3805975/34453739-994d687a-ed96-11e7-9895-e1aeccafd6bb.png)

把詳細資訊打上去，就可以送出審核了
![2017-12-30 7 20 54](https://user-images.githubusercontent.com/3805975/34453740-99761644-ed96-11e7-8e75-18bf3eccbc46.png)

