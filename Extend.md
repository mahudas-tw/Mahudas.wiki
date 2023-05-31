# Extend
extend分成兩種，一種是擴充app，一種是擴充ctx，分別以 `/app/extend/application.js` 與 `/app/extend/context.js` 進行定義。  
需要注意的是，extend如果是對ctx進行擴充，以目前的設計，並不會將ctx綁定到extend裡，因此如果需要存取ctx，須透過controller或service。

# Extend的寫法
## 直接Export Object
在`application.js`或`context.js`直接回傳一個Object，定義要擴充的function或properties。  
例如；
```js
// extend/application.js
module.exports = {
  utils: {
    toJson(str): {
      return JSON.parse(str);
    }
  }
}
// 可以使用 app.utils.toJson() 呼叫
```

## 使用function回傳Object
有時我們有些extend會需要使用到config，這時Mahudas也允許extend是一個function的形式，接收app為參數，回傳Object：
```js
module.exports = (app) => {
  const {config} = app;

  return {
    someThing: (config) => { console.log(config); }
  }
}
```

# Mahudas內建的extend

## Application
### app.utils.is
app.utils.is 是做資料/型別檢驗，基本上都是回傳Boolean
function | 說明
--- | ---
class(target:*) | 檢查是否為class
stream(target:*) | 檢查是否為stream
readableStream(target:*) | 檢查是否為readableStream
writableStream(target:*) | 檢查是否為writableStream
duplexStream(target:*) | 檢查是否為duplexStream
finite(target:*) | 是否無限大
NaN(target:*) | 是否為NaN
boolean(target:*) | 是否為boolean
null(target:*) | 是否為null
undefined(target:*) | 是否為undefined
nullOrUndefined(target:*) | 是否為null或undefined
number(target:*) | 是否為number
string(target:*) | 是否為string
symbol(target:*) | 是否為symbol
object(target:*) | 是否為object
array(target:*) | 是否為array
function(target:*) | 是否為function
buffer(target:*) | 是否為bugger
asyncFunction(target:*) | 是否為asyncFunction
promise(target:*) | 是否為promise
primitive(target:*) | 是否為原生型別 (null,boolean,number,string,symbol,undefined)
email(target:String) | 是否為email
FQDN(target:String) | 是否為頂級網域
is(target:String) | 是否為ip
url(target:String, [options:Object]) | 是否為url，參數請參考[這裡](https://github.com/validatorjs/validator.js/blob/master/src/lib/isURL.js)

### app.utils.to
相較於`app.utils.is`是做資料驗證，`app.utils.to`是除了資料驗證以外，也進行了資料轉換，可以快速的將不同型別進行轉換。  
由於也進行了資料驗證，因此若是資料驗證不符合的話，`app.utils.to`回傳的就會是空字串或是null。(每個function不一定)
function | 說明
--- | ---
string(target:*) | 強制轉換成字串，過濾一些已知的有害字元(看不見的特殊字元)，並且trim，null或undefined會被轉換成空字串。
alphanumeric(target:*) | 轉換成只有「英文與數字」的字串，若是字串裡有其他字元，則回傳空字串。
normalString(target:*) | 轉換成只有「英文字母、數字、以及_@.-」的字串，若是有其他字串，則回傳空字串。
number(target:*) | 轉換成數字，若不是數字，會回傳NaN。
email(target:*) | 驗證是否為email，否則回傳空字串。
mongoID(target:*) | 驗證是否為mongo的ObjectID，否則回傳空字串。
url(target:*) | 驗證是否為url，否則回傳空字串。
boolean(target:*, [restrict:Boolean=true] | 轉換成Boolean，預設除了1,'1','true',或true以外，都返回false。如果restrict=false，則只有0,'0',false或'false'才會回傳false，其餘都是true。
json(target:*) | 轉換成json，轉換出來的物件會是原物件的deep copy。失敗的話會回傳null。
array(target:*) | 轉換成array，轉換出來的物件會是原物件的deep copy。失敗的話會回傳null。
escapeRegex(target:*) | 過濾掉危險的Regex，用來保護資料庫避免惡意query。(其實很少用到)
escape(target:*) | 將 <, >, &, ', " 以及 / 取代成HTML編碼
SBC(target:*) | 將字串裡的全形字轉為半形字
latlng(target:*) | 將經緯度的字串(`'${lat},${lng}'`)轉成經緯度的物件`{lat: 22.1111, lng: 120.1111}`，會做經緯度驗證，若是非合法的經緯度，則回傳空物件`{}`
date(target:*) | 驗證傳入的日期格式是否為'YYYY-MM-DD'格式，用dayjs驗證，若是合法，則回傳'YYYY-MM-DD'，否則回傳空字串。
datetime(target:*) | 驗證傳入的日期格式是否為'YYYY-MM-DD HH:mm:ss'格式，用dayjs驗證，若是合法，則回傳'YYYY-MM-DD HH:mm:ss'，否則回傳空字串。

### app.utils.dayjs
`app.utils.dayjs`基本上就是dayjs本身，但是額外擴充了幾個function
function | 說明
--- | ---
isValid(date:String, strict:Boolean=false, format:String='YYYY-MM-DD') | 驗證輸入的字串是否是合法的日期字串
loadPlugin(pluginName:String) | 導入dayjs的extends，等同於`dayjs.extend('dayjs/plugin/${pluginName}')`
loadLocale(localeName) | 等同於`dayjs.locale(localeName)`

### app.logger & app.coreLogger
[請參考Logger單元。](https://github.com/MedialandDev/2022_08_Mahudas/wiki/Logger)


## Context

### ctx.runInBackground
如果有一些動作可以在背景執行，且不希望阻礙目前時間進程的，可以透過`ctx.runInBackground`放到背景裡執行。  
```js
// 用法
const test = async(p1, p2) => {
  // do something

  console.log(p1, p2); // it will print '參數1 參數2'
}
ctx.runInBackground(test, ['參數1', '參數2']);
```

放到runInBackground裡執行的動作，如果有發生錯誤，會被捕捉，並發送到`onBackgroundError`事件。  
如果要知道有哪些錯誤發生在背景裡，可以監聽`onBackgroundError`事件。

### ctx.runAndCache
> v0.1.4 之後支援

定義：
```js
ctx.runAndCache(key:String, fn:function, params:[*]): Promise
```
參數名稱 | 型別 | 說明
--- | --- | ---
key | String | 識別key值，使用者自訂，用來區隔不同的執行命令
fn | function | 要被執行的function
params | [*] | 要傳入給fn的參數

在同一個ctx階段時，如果有時有一些function有可能會同時被多個service呼叫，或是在不同的時間點會被呼叫，為了避免造成運算資源浪費(通常是讀取資料庫)，希望能夠確保該function只會被執行一次的話，可以用`ctx.runAndCache`。  
另外，`ctx.runAndCache`也會把執行的結果暫時儲存起來，因此若是再次呼叫時，會優先把先前執行的資料返回，以節省資源。  
`ctx.runAndCache`的判斷依據是依照`key`加上`params`來當作工作命名，如果執行多個runAndCache並且`key`與`params`完全相同的話，會被視為是同一個工作，這樣的話fn就只會被執行一次。

使用：
```js
const userid = 'abc';
const rs = await ctx.runAndCache('getUser', ctx.service.getUser, [userid]); // 會執行ctx.service.getUser(userid);
const rs2 = await ctx.runAndCache('getUser', ctx.service.getUser, [userid]); // 會直接從cache取得資料
```

