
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
# mysql終了
\q
```
```bash
# bash終了
exit
```

## Q&A

### `->` から抜け出せない。
`;` がなくて長いSQL文と判断されてるかも。
Ctrl + Cを押すと中断できます。

### mysqlのクエリの変更をもとに戻したいときどうする？
- restoreOnly.shを実行しましょう。

### 変更を反映したいときはどうする？
- `development/mysql/sql/` に `V2.sql` を追加してテスト。
- 改善されてそうなら、 `V1.sql` に変更を反映してコミットする。