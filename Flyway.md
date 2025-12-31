- マイグレーションツール。

- application.yaml内でconfigを書く。

- migrationsされるファイルの命名規則が存在する。

V<version>__<description>.sql <br>
db/migration/
  ├── V1__create_users.sql
  ├── V2__create_skillsheets.sql
  ├── V3__add_index_to_users.sql
とか。