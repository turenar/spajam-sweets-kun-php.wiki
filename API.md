# 認証系
## ログイン (/login)
### request
```
POST <BaseUrl>/login HTTP/1.1

{ "email": "hoge@example.com",
  "password": "password"}
```
### response
```json
{ "authentication":
  { "user_id": 1,
     "token": "SHA25619c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b" } }
```

## 登録 (/register)
### request
```
POST <BaseUrl>/register HTTP/1.1

{ "email": "hoge@example.com",
  "password": "password"}
```
### response
```json
{ "authentication":
  { "user_id": 1,
     "token": "SHA25619c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b" } }
```