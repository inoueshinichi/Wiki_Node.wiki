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

## モジュールのモック化
+ require()でローディングするモジュールをモック化できる
+ jest.mock('your/path/to/*.[js|ts]', モック化したモジュールの戻り値)

```
const mockRedisGet = jest.fn();
const mockRedisScanSteam = jest.fn();

jest.mock('your/path/to/file', () => {
  return {
    getClient: jest.fn().mockImplementation(
      () => {
        return {
          get: mockRedisGet,
          scanStream: mockRedisScanStream
        };
      });
    }),

    getSomeone: jest.fn().mockImplementation(
      () => { return ... }
    );
  };
});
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


## モックによるテスト
```
// handlers/users.test.js

const mockRedisGet = jest.fn();
const mockRedisScanStream = jest.fn();

jest.mock('../lib/redis', () => {
  return {
    getClient: jest.fn().mockImplementation(
      () => {
        return {
          get: mockRedisGet,
          scanStream: mockRedisScanStream
        };
    });
  };
});

// モック関数の初期化
beforeEach(() => {
  mockRedisGet.mockClear();
  mockRedisScanStream.mockClear();
});

const { getUser, getUsers } = require('./users');

// getUserのテスト
test("getUser", async () => {

  // モック関数で出力したい値を指定
  mockRedisGet.mockResolvedValue(JSON.stringify({id: 1, name: 'alpha'});
  
  // 仮のリクエスト
  const reqMock = { params: { id: 1} };

  // モックによるレスポンス
  const res = await getUser(reqMock);

  // 戻り値のテスト
  expect(res.id).toStrictEqual(1);
  expect(res.name).toStrictEqual('alpha');
  
  // 呼び出し回数のテスト
  expect(mockRedisGet).toHaveBeenCalledTimes(1);
  
  // 引数のテスト
  const [arg1] = mockRedisGet.mock.calls[0];
  expect(arg1).toStrictEqual('users:1');
});


// getUsersのテスト
test('getUsers', async () => {
  // AsyncIterator
  const streamMock = {
    async* [symbol.asyncIterator]() {
      yield ['users:1', 'users:2'],
      yield ['users:3', 'users:4']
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
  const res = await getUsers(reqMock);
  
  // 呼び出し回数のテスト
  expect(mockRedisGet).toHaveBeenCalledTimes(4);
  
  // 値のテスト
  expect(res.users.length).toStrictEqual(4);
```


## Generator関数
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

## Symbol
+ 重複することの無い値を生成する
+ Iteratorを実装するには, オブジェクトプロパティにSymbo.iteratorを実装する
+ AsyncIteratorを実装するには, オブジェクトプロパティにSymbol.asyncItetatorを実装する

```
let sym1 = Symbol('sym');
let sym2 = Symbol('sym');
console.log(typeof sym1); // symbol
console.log(sym1.toString()); // Symbol(sym)
console.log(sym1.description); // sym
console.log(sym1 == sym2); // false

// Symbolは文字列や数値への暗黙的変換はできない
console.log(sym1 + ""); // エラー
console.log(sym1 - 0); // エラー

// Boolean型への暗黙的変換はOK
console.log(typeof !!sym1); // boolean
```

## Iterator
+ SymbolとGeneratorの2つを組み合わせる

```
const iter = {
  * [Symbol.iterator]() {
    yield 1;
    yield 2;
  },

  Symbol('iterator'): * () => {
    yield 1;
    yield 2;
  },
}

for (const elem of iter) {
  console.log(elem); // 1, 2
}
```

## AsyncIterator
+ SymbolとGeneratorとasync の3つを組み合わせる

```
// AsyncIterator
const stream = {
  Symbol('asyncIterator'): async * () => {
    yield 1;
    yield 2;
  },

  async * [Symbol.asyncIterator]() {
    yield 1;
    yield 2;
  },
}

for await (const elem of stream) {
  console.log(elem); // 1, 2
}
```

