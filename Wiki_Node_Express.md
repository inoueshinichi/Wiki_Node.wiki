# Express tutorial

## 参考
+
+

## __filenameと__dirname
+ ES Moduleで実装するには一工夫必要

```
// ES Module
import path from 'node:path';
import { fileURLToPath } from 'url';

const __filename == fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

## Express
```
const express = require('express');
const app = express();

...
```

## ミドルウェア
+ アプリケーションレベル
+ ルーターレベル
+ エラー処理レベル
+ 標準装備レベル
+ サーバーパーティレベル

### アプリケーションレベル
+ app.use()関数
+ app.{METHOD}()関数: METHOD: get, post, put, del, etc...

```
// JS

// e.g.1 (パスマウントなし)
app.use((reg, res, next) => {
  ...
  next();
});

// e.g.2 (パスマウントあり)
app.use('your/path/to/users/:id', (req, res, next) => {
  const id = reg.params.id;
  console.log(req.originalUrl);
  next();
}, (req, res, next) => {
  console.log(req.method);
  next();
});

// e.g.3 (app.{METHOD}())
app.get('your/path/to/users/:id', (req, res, next) => {
  res.end(req.params.id);
});
```
+ `next('route')`は, `app.{METHOD}()`または`router.{METHOD}()`内でのみ使用できる.

```
// JS

// e.g.4 (router)
app.get('your/path/to/users/:id', 
  (req, res, next) => {
    // Skip to the next route if the user id is 0
    if (Number(req.params.id) === 0) {
      next('route');
    } else {
      next();
    }
  },
  (req, res, next) => {
    // render a regular page
    res.render('regular');
});

// id=0の特別なURLルート
app.get('your/path/to/users/:id',
  (req, res, next) => {
    res.render('special');
});

```
 
### ルーターレベル (基本使わない)
+ routerオブジェクトにバインディングされている点を除いてアプリケーションレベルと同等の挙動をする
+ router.use()関数
+ router.{METHOD}()関数

例1<br />
```
// JS

const router = express.Router();

// ルータへ通達されるすべてのリクエストに対して実行される
router.use((req, res, next) => {
  ...
  next();
});

// '/'パスにrouterミドルウェアをマウント
app.use('/', router);
```

例2<br />
```
// next('router')で残りのルータミドルウェアをスキップする
const app = express();
const router = express.Router();

router.use((req, res, next) => {
  if (!req.headers['x-auth']) {
    return next('router'); // 後述のapp.use('/admin', router, (req, res) => {});のCB関数に飛ぶ
  } else {
    next(); // 後述のrouter.get('/', (req, res) => {}) に到着
  }
});

router.get('/', (req, res) => {
  res.send('hello user!');
});

app.use('/admin', router, (req, res) => {
  res.sendStatus(404); // 禁止
});
```

### エラー処理ミドルウェア
+ 常に4つの引数を使う

```
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send("Something broken!");
  // サーバーエラー
});
```

### 標準装備のミドルウェア
+ express.static() : HTMLや画像など静的リソースを提供する
+ express.json() : `Content Type: application/json; charset=utf-8` JSONペイロードで受信したリクエストを解析
+ express.urlencoded() : `Content Type: application/x-www-form-urlencoded; charset=utf-8` URLエンコードされたペイロードで受信したリクエストを解析


### サードパーティミドルウェア
+ npmでインストールしたライブラリをミドルウェアとして採用
+ `$ npm install cors`

```
const express = require('express');
const app = express();
const cors = require('cors');

// アプリケーションレベル
app.use(cors);

// APIレベル
app.get('/your/path/to/usr/:id', cors, (req, res) => {
  const id = req.params.id;
  ...
});
```

## Expressを静的ファイルを配信するサーバとして稼働させる
+ '$ npm install http-proxy-middleware'

```
const { createProxyMiddleware } = require('http-proxy-middleware');

// /apiに対してProxyを設定してhttp://localhost:8000に転送
app.use('/api', createProxyMiddleware({ target: 'http://localhost:8000' }));
```

## レスポンス関連
+ HTMLタグの表示 : res.send()
+ HTMLファイルの配信 : res.sendFile()
+ 静的ファイル全体の公開 : express.static()

```
| クライアント | index.htmlをリクエスト.     | サーバー |
| JS.       |<------------------------>| static=|
| CSS.      | index.jsをリクエスト.       | 公開.   |
|.          |<------------------------>|.       |

public(公開)
          |- index.html
          |- other.html
          |- spa_index.html
          |- sub
          |    |- sub.html
          |- static
                  |- css
                  |- js
                      |- index.js
---

res.sendFile(path.join(__dirname, 'public', 'index.html');

// ReactでSPAを実現する際は, リロード対策(指定URL以降のパスを指定しても同じhtmlファイルを返す)
app.get('/*', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'spa_index.html');
});

 

```

