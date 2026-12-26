# 駅データ.jp 更新後の反映方法

##  STEP 1. 変更後のファイルを公式サイトからダウンロードする

https://ekidata.jp/dl/<br>
使用しているのは、「路線データ」「駅データ」「接続駅データ」の3種<br>
（更新したファイルの対応のみでOK）

ダウンロードした CSVファイルには、最初の行にカラム名が含まれているので、最初の行を削除して保存する

## STEP 2. phpMyAdminで仮テーブルを作成

対象データベースを選択して、SQLタブから以下を実行。

```text
CREATE TABLE m_station_new LIKE m_station;
CREATE TABLE m_line_new LIKE m_line;
CREATE TABLE m_station_join_new LIKE m_station_join;
```

これで既存テーブルと同じカラム・インデックス構成の仮テーブルができる。

## STEP 3. CSVをインポート

phpMyAdminで、それぞれの仮テーブルを選択して「インポート」を実行する。

| インポート先 | ファイル |
|---|---|
| m_line_new | line20260618free.csv |
| m_station_new | station20261223free.csv |
| m_station_join_new | join20260914free.csv |

CSVの1行目にはカラム名があるので、これをデータとして取り込まないようにする。

1. 対象テーブル（例：m_station_new）を選択
2. 上部の「インポート」をクリック
3. ダウンロードしたCSVファイルを選択
4. 「フォーマット固有のオプション」または「CSVオプション」を確認

## STEP 4. インポート結果を確認

SQLタブで以下を実行。

```text
SELECT COUNT(*) FROM m_station_new;
SELECT COUNT(*) FROM m_line_new;
SELECT COUNT(*) FROM m_station_join_new;
```

期待する件数が表示されるか確認する

## STEP 5. 問題なければテーブルを入れ替える

インポート件数とデータ内容を確認したら、最後に以下を実行。<br>
既存テーブルをバックアップとして残す名前にする。

_bak_20261226 は任意の値に変更

```text
RENAME TABLE
  m_station TO m_station_bak_20261226,
  m_line TO m_line_bak_20261226,
  m_station_join TO m_station_join_bak_20261226,
  m_station_new TO m_station,
  m_line_new TO m_line,
  m_station_join_new TO m_station_join;
```

これで3テーブルが一度に切り替わる。<br>
しばらく運用して問題なければ、バックアップを削除する。

## 補足1. SQLの差分を確認する方法

m_staion を比較する場合<br>
_bak_20261226 は任意の値に変更（2箇所）

```text
SELECT
  COALESCE(n.station_cd, o.station_cd) AS station_cd,

  CASE
    WHEN o.station_cd IS NULL THEN '追加'
    WHEN n.station_cd IS NULL THEN '削除'
    ELSE '変更'
  END AS change_type,

  JSON_OBJECT(
    'station_cd', o.station_cd,
    'station_g_cd', o.station_g_cd,
    'station_name', o.station_name,
    'station_name_k', o.station_name_k,
    'station_name_r', o.station_name_r,
    'line_cd', o.line_cd,
    'pref_cd', o.pref_cd,
    'post', o.post,
    'address', o.address,
    'lon', o.lon,
    'lat', o.lat,
    'open_ymd', o.open_ymd,
    'close_ymd', o.close_ymd,
    'e_status', o.e_status,
    'e_sort', o.e_sort
  ) AS before_data,

  JSON_OBJECT(
    'station_cd', n.station_cd,
    'station_g_cd', n.station_g_cd,
    'station_name', n.station_name,
    'station_name_k', n.station_name_k,
    'station_name_r', n.station_name_r,
    'line_cd', n.line_cd,
    'pref_cd', n.pref_cd,
    'post', n.post,
    'address', n.address,
    'lon', n.lon,
    'lat', n.lat,
    'open_ymd', n.open_ymd,
    'close_ymd', n.close_ymd,
    'e_status', n.e_status,
    'e_sort', n.e_sort
  ) AS after_data

FROM m_station_bak_20261226 o

LEFT JOIN m_station n
  ON o.station_cd = n.station_cd

WHERE
  n.station_cd IS NULL
  OR NOT (
    JSON_OBJECT(
      'station_g_cd', o.station_g_cd,
      'station_name', o.station_name,
      'station_name_k', o.station_name_k,
      'station_name_r', o.station_name_r,
      'line_cd', o.line_cd,
      'pref_cd', o.pref_cd,
      'post', o.post,
      'address', o.address,
      'lon', o.lon,
      'lat', o.lat,
      'open_ymd', o.open_ymd,
      'close_ymd', o.close_ymd,
      'e_status', o.e_status,
      'e_sort', o.e_sort
    )
    <=>
    JSON_OBJECT(
      'station_g_cd', n.station_g_cd,
      'station_name', n.station_name,
      'station_name_k', n.station_name_k,
      'station_name_r', n.station_name_r,
      'line_cd', n.line_cd,
      'pref_cd', n.pref_cd,
      'post', n.post,
      'address', n.address,
      'lon', n.lon,
      'lat', n.lat,
      'open_ymd', n.open_ymd,
      'close_ymd', n.close_ymd,
      'e_status', n.e_status,
      'e_sort', n.e_sort
    )
  )

UNION ALL

SELECT
  n.station_cd,
  '追加' AS change_type,
  NULL AS before_data,

  JSON_OBJECT(
    'station_cd', n.station_cd,
    'station_g_cd', n.station_g_cd,
    'station_name', n.station_name,
    'station_name_k', n.station_name_k,
    'station_name_r', n.station_name_r,
    'line_cd', n.line_cd,
    'pref_cd', n.pref_cd,
    'post', n.post,
    'address', n.address,
    'lon', n.lon,
    'lat', n.lat,
    'open_ymd', n.open_ymd,
    'close_ymd', n.close_ymd,
    'e_status', n.e_status,
    'e_sort', n.e_sort
  ) AS after_data

FROM m_station n

LEFT JOIN m_station_bak_20261226 o
  ON n.station_cd = o.station_cd

WHERE o.station_cd IS NULL

ORDER BY station_cd;
```

## 補足2. 万が一、問題があった場合

バックアップが残っている間なら、次のSQLで元に戻せる。<br>
_bak_20261226 は任意の値に変更

```text
RENAME TABLE
  m_station TO m_station_error,
  m_line TO m_line_error,
  m_station_join TO m_station_join_error,
  m_station_bak_20261226 TO m_station,
  m_line_bak_20261226 TO m_line,
  m_station_join_bak_20261226 TO m_station_join;
```