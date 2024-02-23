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