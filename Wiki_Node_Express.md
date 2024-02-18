# Express tutorial

## 参考
+
+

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
    return next('router'); // 後述のapp.use('/admin', router, (req, res) => {}); のCB関数(req, res)をスキップ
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
