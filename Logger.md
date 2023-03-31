# Logger
Mahudas的logger是以winston為基礎的logger，可以輸出到console也可以輸出到檔案。  

## app.coreLogger
`app.coreLogger`是一個替代`console.log`的logger，只會輸出到console，並且當`process.env.APP_ENV`為production或prod時會停止輸出。  
`app.coreLogger`平常只是系統用來輸出一些資訊使用，開發者可以視情況使用，一般來說還是傾向於使用`app.logger`。  

## app.logger
** 注意：`app.logger`會在config被載入後才會被實體化，因此在`configDidLoad`之前是不能使用`app.logger`的。 **   

`app.logger`是一個可被設定的logger，預設的設定值以及說明如下：

```js
// config.env.js
module.exports = {
  logger: {
    consoleLevel: 'debug',
    dir: 'logs',
    outputLevel: 'none',
    outputJSON: true,
    needEnvPrefix: true,
    appLogName: 'app-%DATE%.log',
    errorLogName: 'error-%DATE%.log',
    enableRotate: true,
    rotate: {
      datePattern: 'YYYY_MM_DD',
      zippedArchive: true,
      maxSize: '50m',
      maxFiles: '7d',
    },
    trace: false,
  },
}
```

設定 | 型別 | 說明
--- | --- | ---
consoleLevel | String | 要輸出到console的級別:none, debug, info, warn, error。「none」表示不輸出
outputLevel | String | 要輸出到檔案的級別:none, debug, info, warn, error。「none」表示不輸出
dir | String | 檔案輸出的目錄(相對於Mahudas啟動目錄)
outputJSON | Boolean | 輸出檔案的內容是否要輸出成json格式
appLogName | String | 一般log的檔名格式
errorLogName | String | 錯誤log的檔名格式
needEnvPrefix | Boolean | 是否要把APP_ENV加在檔名之前
enableRotate | Boolean | 是否要把log分成每日產出
rotate | Object | enableRotate:true時的設定
trace | Boolean | 是否要在logger.debug時也輸出當下觸發的程式檔案與行號

## 輸出
```js
app.logger.info('this is a log: %s', '文字取代');
app.logger.error(new Error('some error');
```

## 計算花費時間
### 用法一
```js
const profiler = app.logger.startTimer();
await sleep(100);
profiler.done({message: 'run end!'});
```
> 2023-03-16T04:16:34.348Z [INFO] run end! 102ms

### 用法二
```js
app.logger.profile('test');
await sleep(100);
app.logger.profile('test');
```
> 2023-03-16T04:16:34.348Z [INFO] test 104ms