# Router
router統一放在 `/app/router` 目錄之下，router並不會儲存在app裡，而是會直接生效。  
app.router儲存的是`koa-router`實體，在router的編寫裡，使用app.router來進行router的設定。

# Router的寫法
router的寫法為一個function，接收app參數。
```js
module.exports = (app) => {
  const { middleware, controller, router } = app;

  router.get(['/demo', '/demo/(.*)'], middleware.user.jwt, controller.user.getMe);
}
```