# Express tutorial

## 参考
+
+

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
app.get('your/path/to/users:id', (req, res, next) => {
  res.end(req.params.id);
});
```
