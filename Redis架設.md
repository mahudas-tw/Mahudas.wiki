# Redis架設

## 安裝
```bash
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt-get update
sudo apt-get install redis
```

## 將Redis加到service裡
```bash
sudo systemctl enable redis-server
```

## 設定
進入`redis-cli`
```js
redis-cli
```

使用者權限設定
1. 設定`requirepass`
2. 新增一個使用者
3. 關閉預設使用者
```
CONFIG SET requirepass "一個新密碼"
ACL SETUSER 新帳號 on ~* &* +@all >新密碼
ACL SETUSER default off
```

設定bind
```
CONFIG SET bind "* -::*"
```

將設定值儲存
```
CONFIG REWRITE
```

離開`redis-cli`，重啟service
```
sudo service redis restart
```

## 設定防火牆
到GCP設定防火牆
