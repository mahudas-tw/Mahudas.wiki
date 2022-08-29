# 目錄結構
```
Mahudas Project
├── package.json
├── app
│    ├── controller
│    │    └── home.js
│    ├── extend (option)
│    │    └── help.js
│    ├── middleware (option)
│    ├── router
│    │    └── api.js
│    ├── public (option)
│    │    └── reset.css
│    ├── schedule (option)
│    │    └── task.js
│    ├── view (option)
│    │    └── home.tpl
├── config
│    ├── config.default.js
│    ├── config.prod.js
│    └── config.local.js (option)
└── test
```
***
# 目錄說明
* app/controller/**      用於解析用戶輸入，處理後返回相應結果 
* app/extend/*.js        用於框架的擴展 _(可選)_
* app/middleware/*.js    用於中間件的編寫 _(可選)_
* app/router/*.js        用於配置URL 相應的路由規則
* app/public/**          放置靜態資源 _(可選)_
* app/schedule/*.js      用於定時任務 _(可選)_
* app/view/**            放置模板檔案 _(可選)_
* config/config.{env}.js 用于編寫配置文件
* test/**                用于單元測試 _(可選)_


    