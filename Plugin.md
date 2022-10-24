# Plugin的開發
Plugin本身被視為是一個架構在Mahudas上的小型Application，其結構跟Mahudas是一樣的：  
1. 檔案結構與Mahudas一樣，擁有自己的config。  
2. Plugin可以擴充service、extend、middleware。  
3. Plugin也可以擁有自己的plugin。  
4. 但是plugin的router與controller不會被載入。  

也就是說，可以透過不斷地封裝plugin來擴充Mahudas，但是只有最外層的Application其router與controller才會被Mahudas載入生效。

# 設定plugin
如果Application需要載入plugin，需要定義設定檔來讓Mahudas讀取，設定plugin的檔案是`/config/plugin.xxx.js`。  
檔案命名方式如同config檔案一樣，可以有預設的`plugin.default.js`，然後再依照`process.env.APP_ENV`指定不同環境下的設定。  
`plugin.xxx.js`的寫法如下：
```js
module.exports = {
  // plugin-name 基本上沒有意義，只是用來識別，主要是看package或path兩個參數
  'plugin-name': {
    enable: true, // 是否載入這個plugin
    package: 'package name',
    path: 'plugin folder path',
  }
}
```
如果plugin是被npm安裝的話，需指定package，否則就用path指定plugin的本地路徑。  
基本上package與path兩個參數是互斥的。  
在開發階段，可以使用path來進行plugin的開發。

# plugin的config
大部分的plugin會需要一些參數才能運作，因此通常plugin會有自己的`config/config.default.js`。  
當某個Application載入plugin時，Application可以藉由自己的config檔案來複寫plugin的預設參數。

# config的載入順序
由於plugin被設計為小型的Application，可以被其他Application載入，因此有可能會有某個plugin是被另外一個plugin載入的狀況，因此，如果架構為：
```  
App  
├─ plugin1  
   ├─ plugin2  
```

則config被載入的順序為：
plugin2 -> plugin1 -> App  

由於Mahudas本身是核心，因此Mahudas本身的config會在所有的plugin之前被載入。
