# Extend
extend分成兩種，一種是擴充app，一種是擴充ctx，分別以 `/app/extend/application.js` 與 `/app/extend/context.js` 進行定義。  
需要注意的是，extend如果是對ctx進行擴充，以目前的設計，並不會將ctx綁定到extend裡，因此如果需要存取ctx，須透過controller或service。

# Extend的寫法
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

# Mahudas內建的extend
Mahudas本身內建了application extend：

## app.logger
### app.logger.console(...args):void
擴充原生的console.log，會將時間與發生console.log的程式碼跟著輸出到console上，方便debug。

## app.utils.is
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


