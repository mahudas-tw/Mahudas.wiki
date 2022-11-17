# 快速開始

## 啟動Mahudas

### 開發模式
要開發Mahudas的話，直接在Mahudas根目錄上啟動即可。  
在這種模式之下，app.startMode==='standalone'。
```
npm i
node index
```

### npm
在package.json的script裡加上啟動命令：
```json
{
  "script": {
    "mahudas": "NODE_ENV=dev APP_ENV=dev mahudas"
  }
}
```

安裝mahudas並執行，在這種模式下啟動，app.startMode==='framework'
```
npm mahudas -s
npm run mahudas
```

### 本地掛載
目前可以透過GitHub或是指定本機目錄的方式來將Mahudas安裝到自行編寫的App之下。  
例如：
```
npm i ../2022_08_Mahudas --save
```

然後在package.json的script裡加上啟動命令：
```json
{
  "script": {
    "mahudas": "NODE_ENV=dev APP_ENV=dev mahudas"
  }
}
```

接著使用npm啟動Mahudas，在這種模式下啟動，app.startMode==='framework'
```
npm run mahudas
```

## framework模式下的程式進入點
當Mahudas被掛載成framework時，基本上並沒有一定需要某個程式進入點。因為controller、middleware、router...等等的資源都會被Mahudas主動載入。  
Mahudas App的目錄結構跟Mahudas的原始結構一樣，唯一的差別是，Mahudas會在Mahudas App的根目錄尋找app.js並載入它。  
開發者可以透過app.js處理生命週期或是其他需要早期被執行的程式：
```js
// app.js
module.exports = (app) => {
  app.on('configDidLoad', ()=> {
    console.log('config檔被載入完成');
  });
  app.on('beforeClose', async ()=> {
    // App即將被shut down，這裡通常會處理一些關閉資料庫等等的動作
  });
}
```

## mount模式
在某些時候Mahudas可能不會是主要的http server，而是掛載到別的http server，例如: Nuxt。
這時Mahudas就需要成為mount模式，在mount模式下，Mahudas不會啟動自己的http監聽，並且需要回傳app.callback()給其他http server使用。
```js
const Mahudas = require('mahudas');

const app = new Mahudas({
  startMode: 'mount',
  root: __dirname,
});

module.exports = app.callback();
```

## 啟動參數
如果開發者自行new Mahudas()時，可以允許帶入參數：
```js
const app = new Mahudas(options);
```
參數 | 說明
--- | ---
startMode | 通常不會特別指定，預設會由Mahudas自行判斷，除非是要成為mount模式才需要指定startMode='mount'
root | 可以直接指定app的根目錄，這種情況通常是在啟動目錄與Mahudas app不在同一個層級時，強制指定app目錄。有時在進行測試時，這個參數也會很有用。


