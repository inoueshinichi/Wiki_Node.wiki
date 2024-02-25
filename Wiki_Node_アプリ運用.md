# Nodeアプリの運用の基本
+ Node.jsは最新のLTSを利用する
+ 複数クライアントからのリクエストが混ざらないようにする
+ 巨大なJSONファイルを避ける(JSON.parse/JSON.stringifyは同期処理)
+ 同期関数をなるべく避ける
+ 長いループを避ける

## 参考
+
+

### 複数クライアントからのリクエストが混ざらないようにする
+ アンチパターンの(server.jsなど)

```
// Express

let cache = null; // ユーザAとユーザBのリクエスト間で共有してしまっている

app.get('/api', async (req: Request, res: Response) => {
  if (cache) {
    res.status(200).json(cache);
    return;
  }
  try {
    cache = await getData(req.params.userid);
    setTimeout(() => {
      cache = null;
    }, 10 * 1000);
    res.status(200).json(cache);
  } cache (err: Error) {
    cache = null;
  }
});

時系列 -> t
-----------------------------------------------------------------------------------------
リクエストA |. ▫️.   ▫️(キャッシュ更新).    ▫️(レスポンス送信)
-------------↑↓----↓---------------------------------------------------------------------
キャッシュ. |.        | リクエストA |
---------------------------↑↓------------------------------------------------------------
リクエストB |.                ▫️(リクエストAのキャッシュがリクエストBに漏れてる)     ▫️(レスポンス送信)
-----------------------------------------------------------------------------------------

```

#### 対策
+ ユーザIDごとにキャッシュを管理
+ 管理マッピングはRedis等のインメモリを使う

```
const cache = {};

app.get('your/path/to/api', async (req, res) => {
  if (cache[req.params.userid) {
    res.status(200).json(cache[req.params.userid]);
    return;
  }
  try {
    cache[req.params.userid] = await getData(req.params.userid);
    setTimeout(() => {
      cache[req.params.userid] = null;
    }, 10 * 1000);
    res.status(300).json(cache[req.params.userid]);
  } catch (err) {
    cache[req.params.userid] = null;
  }
});

```