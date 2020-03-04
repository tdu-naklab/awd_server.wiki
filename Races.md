レース関連API

# POST /races
## Description
レース新規作成

## Parameters
|Name|Required|Description|Example|
|----|--------|-----------|-------|
|course|required|コース番号(1or2)|1|
|players|required|バーコード番号(文字列6桁)の配列(2<=length<=3)|["123456", "718063", "486722"]|

## Example Request
```
$ curl http://localhost:3000/races \
-X POST \
"Content-Type: application/json" \
-d '{"course":1, "players":["123456", "718063", "486722"]}'
```

## Example Response
レースIDを返す
```
1
```


# GET /races
## Description
レース一覧取得

## Parameters
None

## Example Request
```
GET http://localhost:3000/races
```

## Example Response
```
[
  {
    "id": 1,
    "course": 1,
    "status": 0,
    "created": "2020-03-04T02:56:14.000Z",
    "updated": "2020-03-04T02:56:14.000Z"
  },
  {
    "id": 2,
    "course": 1,
    "status": 0,
    "created": "2020-03-04T02:58:21.000Z",
    "updated": "2020-03-04T02:58:21.000Z"
  },
  {
    "id": 3,
    "course": 1,
    "status": 0,
    "created": "2020-03-04T02:58:32.000Z",
    "updated": "2020-03-04T02:58:32.000Z"
  }
]
```


# PUT /races/:id
## Description
タイム更新

# Parameters
|Name|Required|Description|Example|
|----|--------|-----------|-------|
|barcode|required|バーコード番号(文字列6桁)|"123456"|
|raptime|required|タイム(ms)|6543|




# GET /races/ranking
## Description
タイム上位9人の詳細を返す

## Parameters
None

## Example Request
```
GET http://localhost:3000/races/ranking
```

## Example Response
```
[
  {
    "id": 45,
    "lane": 2,
    "user_id": 30,
    "race_id": 16,
    "raptime": 5727,
    "name": "name1",
    "machine_name": null,
    "barcode": "718063"
  },
  {
    "id": 1,
    "lane": 1,
    "user_id": 5,
    "race_id": 1,
    "raptime": 6187,
    "name": "name2",
    "machine_name": machine2,
    "barcode": "486722"
  },

  ...

  {
    "id": 51,
    "lane": 1,
    "user_id": 12,
    "race_id": 19,
    "raptime": 7099,
    "name": "name3",
    "machine_name": machine3,
    "barcode": "577862"
  }
]
```