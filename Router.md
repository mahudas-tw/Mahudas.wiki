# Router
router由於會有順序問題，所以Mahudas只會載入 `/app/router/index.js`，而不是遍巡整個router目錄。  
如果router過多，可以進行分檔，由開發者自行在index.js檔裡決定每個子router的載入順序。  
router被讀取後就會直接生效，不會額外將router再儲存在app裡。  

Mahudas的router使用的是[Koa-router](https://www.npmjs.com/package/koa-router)。  
Mahudas會將`koa-router`的實體存在`app.router`，我們就透過`app.router`來進行router的設定。

# Router的寫法
router的寫法為一個function，接收app參數。
```js
module.exports = (app) => {
  const { middleware, controller, router } = app;

  router.get(['/demo', '/demo/(.*)'], middleware.user.jwt, controller.user.getMe);
}
```