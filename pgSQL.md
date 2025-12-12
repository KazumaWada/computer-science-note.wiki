厳密にいうと、DBの中にこの関数みたいなやつが一緒に入っている。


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