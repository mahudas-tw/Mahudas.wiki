## Github Actions的設定
選擇「**Publish Node.js Package**」這個action。  
會進入`npm-publish.yml`的設定畫面。  
基本上不需要改變太多東西，只有兩個地方要注意：
1. `npm publish` 需要改成 `npm publish --access public`  
如果只是npm publish的話，在發佈具有scopename的package時，預設會是private，npm針對private的package是需要收費的，因此需要指定access public。


2. `NODE_AUTH_TOKEN: ${{secrets.npm_token}}` 需要改成 `NODE_AUTH_TOKEN: ${{secrets.NPM_TOKEN}}`  
發佈npm package時需要用到npm帳號的token，這個token可以儲存在Github的secret裡，但Github會主動將secret的名稱改成大寫，所以這邊的npm_token需要改成大寫，否則會出錯。

設定好後點選右上角的**Start commit**，Github會commit一個`.github`的目錄，裡面帶有剛剛設定好的`npm-publish.yml`檔案。(可以考慮將.github列入gitignore裡)

## Github secret
**這部分的設定需要由Repo的擁有者才能進行設定。**  

點擊Settings -> Secrets -> Actions -> 右上角New repository secret  
Name輸入 `NPM_TOKEN`，Secret輸入從npm取得的token。 (公司的token會是用dev@medialand.tw這個使用者的token)

## 觸發Github Actions
在`npm-publish.yml`裡有寫到觸發條件：
```yml
on:
  release:
    types: [created]
```
意思就是，當有新的release時，就會觸發這個action。  
因此我們如果要發佈package，就需要release。  

建立新的release需要在Github上進行，在repo首頁右邊側邊欄的**Release**點擊進去，點選右上角的**Draft a new release**。  
選擇Tag(通常用版本號)，如果沒有Tag也可以馬上建立一個，填寫title(通常就是填版本號)，填寫內容(通常是Change log)，就可以送出，這樣就成功建立了一個release。

release建立之後，沒意外的話action也會被啟動，點選到**Actions**那個頁籤下，應該就可以看到進度。

## 注意
+ 在確定要publish package之前，請記得將package.json裡的版本號進行修改。
+ 預設的`npm-publish.yml`裡會執行`npm test`，如果沒有寫測試，請記得將package.json裡的test改成`exit 0`(原本是`exit 1`)，否則會被視為是測試錯誤。


