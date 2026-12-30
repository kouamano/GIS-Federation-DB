# Owner
gisuser


# DB
44DE2637-D191-4AB3-AFE0-AA319E87F6A6

ユーザー postgres で作成
```
postgres=# CREATE database "44DE2637-D191-4AB3-AFE0-AA319E87F6A6" owner gisuser;
```

postgis module
```
44DE2637-D191-4AB3-AFE0-AA319E87F6A6=# CREATE EXTENSION postgis;
CREATE EXTENSION
```

# Table
0660CC1A-3C73-4F51-9E0D-EB49074E22E9

ユーザー gisuser でログイン
```
psql -U gisuser -d "44DE2637-D191-4AB3-AFE0-AA319E87F6A6" -p 54321 -h 127.0.0.1
```

テーブル作成
```
CREATE TABLE "0660CC1A-3C73-4F51-9E0D-EB49074E22E9" (tuple_id UUID, item_key JSONB, item_val JSONB, gis GEOMETRY, gis_annotation JSONB);
```

# Copy
gisuserで
```
% psql -h 127.0.0.1 -U gisuser -d "44DE2637-D191-4AB3-AFE0-AA319E87F6A6" -p 54321 -c "\copy \"public\".\"0660CC1A-3C73-4F51-9E0D-EB49074E22E9\" FROM '/Users/kouamano/gitsrc/GIS-Federation-DB/import/gbif_herbarium_specimens/gbif_herbarium_export.csv' WITH (FORMAT CSV, HEADER TRUE, ENCODING 'UTF8')"
```

# GRANT
postgresで
```
GRANT CONNECT ON DATABASE "44DE2637-D191-4AB3-AFE0-AA319E87F6A6" TO dbviewer;
```

```
GRANT USAGE ON SCHEMA public TO dbviewer;
```

```
GRANT SELECT ON TABLE public."0660CC1A-3C73-4F51-9E0D-EB49074E22E9" TO dbviewer;
```
