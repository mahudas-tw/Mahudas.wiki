# 快速開始

## 啟動Mahudas

### 開發模式
要開發Mahudas的話，直接在Mahudas根目錄上啟動即可。  
在這種模式之下，app.startMode==='standalone'。
```
npm i
node index
```

### 掛載模式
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

