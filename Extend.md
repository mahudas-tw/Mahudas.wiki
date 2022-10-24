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