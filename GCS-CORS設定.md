# 官方說明文件
[連結](https://cloud.google.com/storage/docs/using-cors#command-line)

# 步驟
1. 準備json檔案

描述跨網域的條件：
```json
[
  {
    "origin": ["http://localhost:3000","https://dev.linkgoods.com"],
    "method": ["GET"],
    "responseHeader": ["Content-Type"]
  }
]
```

2. 在GCP的環境下開啟終端機

3. 上傳json檔案

4. 輸入命令設定
```bash
gcloud storage buckets update gs://BUCKET_NAME --cors-file=CORS_CONFIG_FILE
```

5. 確定設定值
```bash
gcloud storage buckets describe gs://BUCKET_NAME --format="default(cors)"
```
