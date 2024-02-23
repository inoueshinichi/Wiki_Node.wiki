# Jestによるモックとテスト
+
+

## 参考
+
+

## Mock関数 jest.fn()
+ jest.fn()に下記で機能を追加する
+ jest.fn().mock.callsプロパティでどのような引数で何回呼ばれたか判断できる

jest.fn().mock.callsプロパティは2次元配列<br />
```
[[arg1, arg2, ...],
 [arg1, arg2, ...],
 ...
 [arg1, arg2, ...]
]

*.calls.length // 呼び出し回数
*.calls[0][0] // 1回目の呼び出しのarg1
```

| 関数名 | 意味 |
| :-- | :-- |
| *.mockImplementation(() => { ... }) | 任意の実装 |
| *.mockResolvedValue({value}) | Promise<Resolve{value}> |
| *.mockRejectedValue({value}) | Promise<Reject{value}> |
| *.mockReturnThis() | 戻り値を自分自身にする |
| *.mockReturnValueOnce({value}) | 一度だけ値を返す |


モック作成のための初期化<br />
```
beforeEach(() => {
  ...
  ...
});
```

## 独自のMock関数
```
jest.beforeEach(() => {
  mockRedisScanStream = jest.fn();
  mockRedisGet = jest.fn();
});

test('getUsers', async () => {
  // AsyncIterator(モックからの出力)
  const streamMock = {
    async* [symbol.asyncIterator]() {
      yield ['users:1', 'users:2'];
      yield ['users:3', 'users:4'];
    }
  };

  // mockRedisScanStreamの出力を指定
  mockRedisScanStream.mockReturnValueOnce(streamMock);
  
  // mockRedisGetの実装定義
  mockRedisGet.mockImplemantation((key) => {
    switch (key) {
      case 'users:1':
        return Promise.resolve(JSON.stringify({id: 1, name: 'alpha'}));
      case 'users:2':
        return Promise.resolve(JSON.stringify({id: 2, name: 'beta'}));
    }
    return Promise.resolve(null);
  }

  const reqMock = {};
  // mockRedisScanStreamが内部実行される
  const res = await get
```

## テスト
+ 下記2行は同じ
+ jest.expect(jest.fn().mock.calls.length).toStrictEqual({number})
+ jest.expect(jest.fn()).toHaveBeenCalledTimes({number})

| テスト構文 | 意味 |
| :-- | :-- |
| jest.expect({value}).toStrictEqual({value}) | 戻り値のチェック |
| jest.expect({value}).toHaveBeenCalledTimes({number}) | 呼び出し回数 |
| jest.expect({value}).toHaveBeenCalledWith(...) | 呼び出し |
| jest.expect({value}).objectContaining({...}) | 中身の確認 |
| jest.expect({value}).assertions(...) | アサーション |


## AsyncIteratorのmock化
+ generatorとsymbolを組み合わせる

### Generator関数
```
function *genFunc() {
  yield 1;
  yield 2;
  yield 3;
}

const generator = genFunc();

generator.next().value; // 1
generator.next().value; // 2
generator.next().value; // 3
```
+ Genrator関数を使うと何度も値を返す関数を定義可能になる
+ Node.jsのEventEmitterと似ている
+ イベント発生ごとにemit関数呼び出しで, on関数によって値を受け取る
+ Generator関数とemit関数によって, on関数の呼び出しを実現できる

### Symbol
+ 重複することの無い値を生成する
+ AsyncIteratorを実装するには, オブジェクトプロパティにSymbol.asyncItetatorを実装する
