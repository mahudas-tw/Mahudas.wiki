# Middleware
middleware統一放在 `/app/middleware/` 目錄之下，Mahudas會自動將middleware儲存在 `ctx.middleware` 裡面。  
middleware支援巢狀結構，例如：
```
/app/middleware/user/jwt.js
/app/middleware/user/vip/jwt.js
```
會被轉換成
```
ctx.middleware.user.jwt
ctx.middleware.user.vip.jwt
```

# Middleware的寫法
middleware的寫法跟一般Koa的寫法差不多：  
```js
module.exports = () => {
  const jwt = async (ctx, next) => {
    // do something
    ctx.state = 'ctx.state會往後傳遞';
    await next();
  }
}
```
