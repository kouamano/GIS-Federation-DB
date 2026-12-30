# GBIFデータのimport
## Owner
gisuser

## DB
01a1d2e2-5476-74e6-982b-6158fd9d9006

postgresユーザーでownerを'gisuser'にして作成。

PostGISエクステンションをインストールする。

## Table

'gisuser'でログインして以下テーブルを作成。

### テスト用
01a1d331-836d-7551-8f15-bda257c9273c

### 本番用
01a23ae1-6564-75e4-9be8-a4c04caed95e


## 接続元
- ホスト: VMのホストから 127.0.0.1 に接続
- port: 54321
- 実行ユーザー: ホストのローカルユーザー: kouamano
- 確認:
  ```
  % psql -U gisuser -d "01a1d2e2-5476-74e6-982b-6158fd9d9006" -p 54321 -h 127.0.0.1
  ```
  OK

## データ
### テスト用
- ホスト: VMのホスト上のデータ
- file: /Users/kouamano/gitsrc/GIS-Federation-DB/testdata/ex.csv
- 作成の記録: GBIF.nb

### 本番用
- ホスト: VMのホスト上のデータ
- file: /Users/kouamano/gitsrc/GIS-Federation-DB/import/gbif/export.csv
- 作成の記録: GBIF.nb

## Copy
### テスト

```
% psql -h 127.0.0.1 -U gisuser -d "01a1d2e2-5476-74e6-982b-6158fd9d9006" -p 54321 -c "\copy \"public\".\"01a1d331-836d-7551-8f15-bda257c9273c\" FROM '/Users/kouamano/gitsrc/GIS-Federation-DB/testdata/ex.csv' WITH (FORMAT CSV, HEADER TRUE, ENCODING 'UTF8')"
Password for user gisuser: 
COPY 21
```

### 本番
```
% psql -h 127.0.0.1 -U gisuser -d "01a1d2e2-5476-74e6-982b-6158fd9d9006" -p 54321 -c "\copy \"public\".\"01a23ae1-6564-75e4-9be8-a4c04caed95e\" FROM '/Users/kouamano/gitsrc/GIS-Federation-DB/import/gbif/export.csv' WITH (FORMAT CSV, HEADER TRUE, ENCODING 'UTF8')"
Password for user gisuser: 
COPY 4200551
```

### アクセス確認
PC -> mac 2 -> mac 1 -> 
```
psql -U dbviewer -h osamanoina -d 01a1d2e2-5476-74e6-982b-6158fd9d9006 -p 54321
```
OK

## STATUS
成功
