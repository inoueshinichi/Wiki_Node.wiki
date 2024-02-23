# パフォーマンスチューニング

## 参考
+ 
+ 

## サーバ(URI)に負荷をかけるテスト(vegetaモジュール)
+ `$ echo "GET {URL}" | npx vegeta attack -rate=30 -duration=10s -workers=10 -header 'Cookie:xxx | npx vegeta report`

## サーバ稼働時の負荷の内訳を確認
+ `$ node --prof xxx.js` ・・・ isolate-xxxxx-xxxx-vg.logを出力
+ `$ node --prof isolate-xxxxx-xxxx.vg.log > isolate.txt`

### framegraph.htmlの出力
+ `$ npx 0x --node xxx.js`

```
[Summary]
ticks. total. nonlib. name
0      0.2%.  0.2%.   JavaScript (ユーザ実行プログラム)
114.   82.4%. 89.6%.  C++ (Node.jsのコア)
3.     2.2%.  2.4%.   GC
11.    8.0%.          shared libraries
```

## メモリリーク調査
+ 実際に計測するしか手段がない
+ メモリ使用量をみてGCが起動して使用量が減った後に、徐々に溜まる場合が怪しい挙動

計測コード<br />
```
// 2000msごとにGCを発生させる
setInerval(() => {
  try {
    global.gc();
  } catch (err) {
    console.log('use --expose-gc');
    process.exit(1);
  }
  const heapUsed = process.memoryUsage().headUsed;
  console.log('Heap:', headUsed, 'bytes');
}, 2000);
```

## メモリのヒープダンプ
+ `$ npm install -D (-g) heapdump`
+ https://postd.cc/simple-guide-to-finding-a-javascript-memory-leak-in-node-js/

### 方法: 3点ヒープダンプ法
+ 3回ヒープダンプをとり、2回目と3回目の実行結果からGCから逃れているオブジェクトを見つける手法
1. 1回目のヒープダンプを取得 (基準)
2. 2回目 : 1回目との間で1回以上GCが起動していることが期待できる
3. 3回目 : 2回目との間で更にGCが働き, 合計2回以上GCが働いており, このGCをすり抜けたものがリーク対象と思われるので対策する.

```
const heapdump = require('heapdump');
... プログラム

// 末尾に追記
// SIGUSR2にシグナルが来たら処理が走る
process.on('SIGUSR2', () => {
  console.log('heap dump start!');
  heapdump.writeSnapshot(); // heapdump-xxxxというファイルが生成される
  console.log('heap dump end!');
  // ChromeのDevToolsを開き, Memoryタブ内にあるProfileから
  // 生成されたファイルをLoadするでheapdump-xxxxを確認する.
  // この処理を3回繰り返す
```

+ `$ kill -USR2 {xxx.jsのPID}`
+ USR1シグナルは, Node.jsでdebuggerを起動するために使用されている.
+ USR1とUSR2はLinuxがユーザのために確保しておいたシグナル.
