# Schedule
Schedule負責排程。  
schedule統一放在 `/app/schedule/` 目錄之下，Mahudas會自動將schedule儲存在 `app.schedule` 裡面。  
Mahudas會掃描 `/app/schedule/` 底下的子目錄，支援巢狀結構，例如：
```
/app/schedule/run_job.js
/app/schedule/user/update_user.js
```
會被轉換成
```
app.schedule.runJob
app.schedule.user.updateUser
```

schedule的載入順序是在router之後，當schedule被載入後app就會發送`didLoad`事件。  
但此時app的http server尚未被啟動，因此如果schedule被設定為馬上執行又需要發送request到http server時，最好改成等到`serverDidRead`事件後再手動啟動schedule。

# Schedule的寫法
每一個js檔就是一個schedule job:
```js
module.exports = {
  schedule: {
    interval: '3m', // 每3分鐘執行一次
    cron: '*/5 * * * * *', // 每5秒執行一次
    start: true,
    immediate: false,
    enable: true,
    env
    timeZone: 'Asia/Taipei',
  },
  async task(ctx) {
    console.log('running');
  },
};
```
schedule為job的設定，task則是要被執行的function。  
schedule的參數說明如下：  
參數 | 型別 | 說明
--- | --- | ---
interval | String/Number | 可以是數字(毫秒)或是字串([ms](https://www.npmjs.com/package/ms)的表示法)
cron | String | 一般cron的表示法, interval與cron是互斥的設定，如果有interval就會以interval為優先
start | Boolean | 是否馬上啟動job，預設為false
immediate | Boolean | 是否馬上執行一次task，預設為false,
enable | Boolean | 是否enable，若是false則不會採用這個schedule，預設為true
env | String | 如果env符合process.env.APP_ENV才採用這個schedule，不設定此值的話就是所有的env都採用
timeZone | String | 時區設定，預設為Taipei，此設定通常是在cron模式下才會有意義，在interval模式下不會使用到這個參數

> *註：cron的最左邊是秒，請參考`cron`這個package(https://www.npmjs.com/package/cron)

# Schedule的方法
開始某個schedule:  
```js
app.schedule.someJob.start();
```

停止某個schedule:  
```js
app.schedule.someJob.stop();
```

直接執行某個schedule的task:
```js
app.schedule.someJob.run();
```

# 取得Schedule是否有被啟動
使用
```js
const isStarted = app.schedule.someJob.started; // true or false
```
