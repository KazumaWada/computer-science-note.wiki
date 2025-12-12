厳密にいうと、DBの中にこの関数みたいなやつが一緒に入っている。
DBはデータの格納場所というイメージが強いが、それと一緒に処理系のものも一緒に存在している。


```sql
CREATE OR REPLACE FUNCTION 関数名(引数)
RETUERNS 戻り値の型 AS $$
DECLARE
   -- 変数の宣言
BEGIN
  --処理
　RETURN 値; -- 戻り値
END;
$$ LANGUAGE plpgslql;
```