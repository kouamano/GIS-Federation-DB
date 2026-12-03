# GBIFデータのimport（テスト）
## DB
01a1d2e2-5476-74e6-982b-6158fd9d9006

## Table
01a1d331-836d-7551-8f15-bda257c9273c

## user
gisuser

## 接続元・先
- ホスト: VMのホストから 127.0.0.1 に接続
- port: 54321
- 実行ユーザー: ホストのローカルユーザー: kouamano
- 確認:
  ```
  % psql -U gisuser -d "01a1d2e2-5476-74e6-982b-6158fd9d9006" -p 54321 -h 127.0.0.1
  ```
  OK

## データ
- ホスト: VMのホスト上のデータ
- file: /Users/kouamano/gitsrc/GIS-Federation-DB/testdata/ex.csv
- 作成の記録: GBIF.nb

## copy
```
$ psql -h 127.0.0.1 -U gisuser -d "01a1d2e2-5476-74e6-982b-6158fd9d9006" -p 54321 -c "\copy \"public\".\"01a1d331-836d-7551-8f15-bda257c9273c\" FROM '/Users/kouamano/gitsrc/GIS-Federation-DB/testdata/ex.csv' WITH (FORMAT CSV, HEADER TRUE, ENCODING 'UTF8')"
ユーザー gisuser のパスワード:
COPY 10
```

### 実行
```
% psql -h 127.0.0.1 -U gisuser -d "01a1d2e2-5476-74e6-982b-6158fd9d9006" -p 54321 -c "\copy \"public\".\"01a1d331-836d-7551-8f15-bda257c9273c\" FROM '/Users/kouamano/gitsrc/GIS-Federation-DB/testdata/ex.csv' WITH (FORMAT CSV, HEADER TRUE, ENCODING 'UTF8')"
Password for user gisuser: 
COPY 21

```
