# 快速開始

## 專案使用(framework模式)
開啟一個空的專案，安裝`Mahudas`：
```
npm init
npm i mahudas -s
```
在package.json的script裡加上啟動命令：
```json
{
  "script": {
    "mahudas": "mahudas"
  }
}
```
然後直接透過npm執行就可以啟動Mahudas：
```
npm run mahudas
```

在這種模式下啟動，app.startMode==='framework'。  
Mahudas預設的啟動環境為`NODE_ENV=dev APP_ENV=local`，Mahudas的設定檔基本上是以判斷`APP_ENV`為主。  
設定檔的使用可以參考設定檔的章節。

## framework模式下的程式進入點
當Mahudas被掛載成framework時，基本上並沒有一定需要某個程式進入點。因為controller、middleware、router...等等的資源都會被Mahudas主動載入。  
也就是說如果已經寫好了controller及router，主機就可以正常運作。  
不過有時我們會需要在一開始依照Mahudas不同的生命週期處理不同的事項時，我們可以在根目錄放置一個`app.js`，framework模式下Mahudas會在程式執行的根目錄尋找app.js並載入它。  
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

## Mahudas的啟動參數
有時我們希望由程式裡建立Mahudas來擁有更多的自由度時，我們可以在程式裡才new一個Mahudas的instance出來使用，這時允許帶入參數：
```js
const app = new Mahudas(options);
```
參數 | 說明
--- | ---
startMode | 通常不會特別指定，預設會由Mahudas自行判斷，除非是要成為mount模式才需要指定startMode='mount'
root | 可以直接指定app的根目錄，這種情況通常是在啟動目錄與Mahudas app不在同一個層級時，強制指定app目錄。有時在進行測試時，這個參數也會很有用。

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

## 開發Mahudas核心
要開發Mahudas的話，須先clone Mahudas下來，然後直接在Mahudas根目錄上啟動即可。  
在這種模式之下，app.startMode==='standalone'。
```
npm i
node index
```

