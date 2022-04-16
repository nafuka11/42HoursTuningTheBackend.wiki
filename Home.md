
## mysqlの接続方法

```bash
cd ~/42HoursTuningTheBackend/development
# mysqlのコンテナの中でbashを実行する
docker-compose exec mysql bash
mysql
```

```sql
# データベースが初期では選択されてないので、
# データベースを切り替える
use app;
# テーブル一覧表示
show tables;
# categoryテーブルの件数を表示
select count(*) from category;
```