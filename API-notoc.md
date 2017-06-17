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
Content-Type: application/json

{ "email": "hoge@example.com",
  "password": "password"}
```
### response
```json
{ "authentication":
  { "user_id": 1,
     "token": "SHA25619c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b" } }
```

# 店舗関連 (/shop)
## 検索 (/shop/search)
### request
```
GET <BaseUrl>/shop/search?lat_min=35.697372&lat_max=35.697379&long_min=139.7100&long_max=139.750139
```
### response
```json
{ "shop":
  [ { "shop_id": 1,
      "name": "\u304a\u3044\u3057\u3044\u30b1\u30fc\u30ad \u30c7\u30fb\u30ea\u30fb\u30b7\u30e3\u30b9",
      "address": "\u6771\u4eac\u90fd\u767e\u4ee3\u7530\u533a\u767e\u4ee3\u75301-1-1",
      "like": 0,
      "latitude": 35.697372,
      "longitude": 139.750131,
      "review": null } ],
  "meta":
  { "status": 200 } }
```
## IDを使用して店の情報取得 (/shop/:id)
### request
```
GET <BaseUrl>/shop/1
```
### response
```json
{ "shop":
  { "shop_id": 1,
    "name": "\u304a\u3044\u3057\u3044\u30b1\u30fc\u30ad \u30c7\u30fb\u30ea\u30fb\u30b7\u30e3\u30b9",
    "address": "\u6771\u4eac\u90fd\u767e\u4ee3\u7530\u533a\u767e\u4ee3\u75301-1-1",
    "latitude": 35.697372,
    "longitude": 139.750131,
    "review":
    { "review_id": 1,
      "shop_id": 1,
      "user_id": 1,
      "rating": 4,
      "review_text": "これはレビューです。これはレビューです。これはレビューです。これはレビューです。これはレビューです。",
      "sweet_type": 1,
      "like": 0,
      "latitude": 35.697365,
      "longitude": 139.750128 } },
  "meta":
  { "status": 200 } }
```

# レビュー (/review)
## 検索 (/review/search)
### request
```
GET <BaseUrl>/review/search?lat_min=35.69735&lat_max=35.697379&long_min=139.7100&long_max=139.750139 HTTP/1.1
```
### response
```json
{ "review":
  [ { "review_id": 1,
      "shop_id": 1,
      "user_id": 1,
      "rating": 4,
      "review_text": "これはレビューです。これはレビューです。これはレビューです。これはレビューです。これはレビューです。",
      "sweet_type": 1,
      "like": 0,
      "latitude": 35.697365,
      "longitude": 139.750128 } ],
  "meta":
  { "status": 200 } }
```
## 作成 (/review/create)
### request
```
POST <BaseUrl>/review/create HTTP/1.1
Content-Type: application/json
Authorization: bearer TOKEN-STRING

{ "shop_id": 1,
  "rating": 1,
  "review_text": "hoge",
  "sweet_type": 1}
```
### response
```json
{ "review":
  { "review_id": 2,
    "shop_id": 1,
    "user_id": 1,
    "rating": 1,
    "review_text": "hoge",
    "sweet_type": 1,
    "like": 0,
    "latitude": 35.697372,
    "longitude": 139.750131 },
  "meta":
  { "status": 200 } }
```
