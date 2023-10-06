# Middleware
middleware統一放在 `/app/middleware/` 目錄之下，Mahudas會自動將middleware儲存在 `app.middleware` 裡面。  
middleware支援巢狀結構，例如：
```
/app/middleware/user/jwt.js
/app/middleware/user/vip/jwt.js
```
會被轉換成
```
app.middleware.user.jwt
app.middleware.user.vip.jwt
```

載入的middleware「並不會自動生效」，需要在router裡自己將middleware套用。

# Middleware的寫法
middleware的寫法跟一般Koa的寫法差不多：  
1. 回傳一個物件，裡面包含一個或多個middleware
```js
// jwt.js
module.exports = (app) => {
  const pass = async (ctx, next) => {
    // do something
    ctx.state = 'ctx.state會往後傳遞';
    await next();
  }
}
// 可用app.middleware.jwt.pass取得
```

2. 或是直接回傳一個middleware
```js
// some.js
module.exports = (app) => {
  return async(ctx, next) => {
    // do something
    await next();
  }
}
// 可用app.middleware.some取得
```