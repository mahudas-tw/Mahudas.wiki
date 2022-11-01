# Controller
controller統一放在 `/app/controller/` 目錄之下，Mahudas會自動將controller儲存在 `ctx.controller` 裡面。  
controller支援巢狀結構，例如：
```
/app/controller/user/login.js
/app/controller/user/vip/create.js
```
會被轉換成
```
app.controller.user.login
app.controller.user.vip.create
```

# Controller的寫法
controller的寫法跟一般Koa的寫法差不多，暴露一個function，接收ctx這個參數：  
```js
module.exports = (ctx) => {
  // do something...
  ctx.body = 'done';
}
```
