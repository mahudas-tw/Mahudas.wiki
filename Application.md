# Application
Mahudas Application繼承自Koa。

## Constructor
Mahudas在實體化時可以被帶入參數：
```js
const app = new Mahudas(options);
```
大部分的參數跟Koa一樣，但有幾個Mahudas自己專屬的參數：
參數 | 型別 | 說明
--- | --- | ---
startMode | String | 通常不會特別指定，預設會由Mahudas自行判斷，除非是要成為mount模式才需要指定startMode='mount'
root | String | 可以直接指定app的根目錄，這種情況通常是在nodejs啟動目錄(process.cwd())與Mahudas app不在同一個層級時，強制指定app目錄。有時在進行測試時，這個參數也會很有用。

## 取得app
在大部分的時候(service、controller、schedule)，如果有接觸到`ctx`時，都可以透過`ctx.app`取得。  
其他的時候(app.js、router、extend...)，`app`會由參數帶入，例如：
```js
module.exports = (app) => {
  ...
}
```

## Methods
### app.newContext(req)
用來產生一個空的ctx，可以用來模擬一個ctx並用來呼叫service。  
req為optional，是一個物件，如果需要給予新的ctx一些資訊(例如header)，可在呼叫`app.newContext`時順便帶入。

### app.getAppStructure()
這個function會回傳一個巢狀的`Object`，顯示目前Mahudas所載入的App結構，例如：
```js
{
  name: 'Main',
  root: '/Users/user/Documents/github/2022_08_Mahudas/test',
  subApps: [
    {
      name: 'MahudasCore',
      root: '/Users/user/Documents/github/2022_08_Mahudas',
      subApps: []
    }
  ]
}
```
這其中的資訊包括App的root路徑以及它的subApps(plugins)。  
在不確定plugin是否被載入或是路徑是否正確時，可以用這個function來進行debug確認。

### app.callback()
當Mahudas是`mount`模式時才會使用到。  
要掛載到別的http server上，會需要取得`app.callback()`。
```js
const http = require('http');
http.createServer(app.callback()).listen(3000);
```

### app.close()
強制停止Mahudas。  
`app.close()`被呼叫時，Mahudas會發送`beforeClose`事件。

