# Service
service統一放在 `/app/service/` 目錄裡，Ｍahudas會將service注入到 `app.service` 與 `ctx.service` 裡。  
在大部分的情況下，`ctx.service` 裡的serrvice可以透過`this.ctx`取得ctx物件。  
但若是使用`app.service`的話，`this.ctx`會是一個空的ctx，並無意義。

service支援巢狀結構，例如：
```
/app/service/user/login.js
/app/service/user/vip/create.js
```
會被轉換成
```
ctx.service.user.login
ctx.service.user.vip.create
```

# Service的寫法
service支援三種寫法

## Class
需要繼承`BaseContext`。

例如
```js
// service/path.js
const { BaseService } = global.app.CLASSES;

class Demo extends BaseService {
  async geturl() {
    return `ctx.originUrl=${ctx.originalUrl}`;
  }
}

module.exports = Demo;

// 可使用 ctx.service.path.geturl() 進行呼叫
```

## function
可以直接回傳一個function。  

例如
```js
// service/path/geturl.js
module.exports = function geturl() {
  const { ctx } = this;
  return `ctx.originUrl=${ctx.originalUrl}`;
};

// 可以用 ctx.service.path.geturl() 進行呼叫
```
**注意：** 若是使用arrow function，會無法取得this.ctx

## Object
可以回傳一個Object，裡面包含多個function。

例如
```js
// service/path.js
module.exports = {
  async geturl() {
    return `ctx.originUrl=${ctx.originalUrl}`;
  },
};

// 可以用 ctx.service.path.geturl() 進行呼叫
```

**注意：** 若是使用arrow function，會無法取得this.ctx