- マイグレーションツール。

- application.yaml内でconfigを書く。

- migrationsされるファイルの命名規則が存在する。

Vversion__description.sql <br>
db/migration/
  ├── V1__create_users.sql
  ├── V2__create_skillsheets.sql
  ├── V3__add_index_to_users.sql
とか。

<br>
- v1はversionという意味だけど、アプリケーション内でDDLを種類ごとに分けたかったら、v1,v2,v3と書いていくこともあるから、v1はアプリケーションで使う最初のDDL全てというわけでもない。<br>
- V1が複数あるとエラーになる。v2,v3と作成していくのが決まりになっている。
<br>
- Vはversionというより、order、実行順序を表している。
