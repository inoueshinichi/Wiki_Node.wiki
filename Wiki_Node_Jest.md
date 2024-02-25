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
}

// getUserのテスト(失敗ケース)
// Redisクライアントのget関数でPromise<Reject>を返す
test('Fail getUser', () => {
  // expectが呼ばれる期待数を指定
  expect.assertions(2); // 失敗時にきちんと失敗した場合の期待する関数コールが行われることが重要

  mockRedisGet.mockRejectedValue(new Error('something error'));

  const reqMock = { params: { id: 1 } };
  
  // ここでPromise<Reject>をキャッチする
  try {
    await getUser(reqMock); // エラーを返す
  } catch (err) {
    expect(err.message).toStrictEqual('something error');
    expect(err instanceof Error).toStrictEqual(true);
  }
});
```

### Jestのexpect.assertion(number)の代替手法
1. 正常に処理が終了してしまったら、テストを落とす
2. 想定する処理を網羅できるようにカウンターやフラグを用いてtry-catchの外側でアサーション処理を行う

```
// case 1
const assert = require('assert');

try {
  await SomeFn();
  assert.strictEqual(true, false, 'このassert処理が通ると正常終了しているのでおかしい');
} catch (err) {
  assert.strictEqual(err.message, 'something error', 'エラー文言が正しい');
}

// case 2
const assert = require('assert');

let counter = 0;

try {
  await SomeFn();
} catch (err) {
  counter++;
  assert.strictEqual(err.message, 'something error', 'エラー文言が正しい');
}

assert.strictEqual(counter, 1, 'catchが呼ばれている');
```

## ハンドラー単位の分割とテストのしやすさ
+ 大別して2種類

### resオブジェクトを下位モジュールに伝播させる方法 
+ 下位モジュールの引数にreqとresの2つを与える
+ Jest, MockでResponseオブジェクトのMockが必要になる
+ Mock化したResponseオブジェクトのテストが必要になる
+ 関数分割などでResponseオブジェクトが深い層まで渡された際に, いつどの箇所でレスポンスを返したのか分かりにくい
+ アプリに改修を加える段階で関数をみた時にどの関数に加えたい条件を書けば良いのかわからなくなる
+ Responseオブジェクトを利用する条件が複数箇所で被っているとsend関数の多重呼び出しが発生する可能性がある
+ 改修フェーズで把握に必要な範囲が増える傾向にある
+ デメリットが多い

### 下位モジュールでthrowさせて上位モジュールでtry-catchさせる方法 
+ 下位モジュールでは, Responseオブジェクトに依存せずに,send関数を呼ぶ.
+ try-catchによる例外スローで上位モジュールに報告.
+ 例外スローで例外が発生したモジュール層から上位層に向けて自動でバブリングする.
+ モジュールの最終層ではエラーハンドリング必要.

```
module_level_1() {
  const req = ...;
  module_level_2(req) {
    module_level_3(req) {
      try {
        const res = ...;
      } catch (err) {
        throw new Error('Throw Exception related with Response');
      }
    }
  }
}
``` 

### try-catch構文の関数化と独自例外スロー
+ 関数化してModuleの外側に分離する
+ 独自例外を作成してexpress等のフレームワークによる統括的エラーハンドリングでエラーの種類を分割して判断する

```
// 400 Bad Request 
class BadRequest extends Error {
  #req: Request;
  status: number;
  message: string;
  constructor(message: string, req: Request) {
    super('Bad Request');
    this.status = 400;
    this.req = req;
    this.message = message;
  }
}

// 404 Not Found
class NotFoundHTML extends Error {
  status: number;
  constructor(message: string) {
    super(message);
    this.status = 404;
  }
}

// 下位モジュールからの例外スロー
const validation = (req: Request) => {
  ...
  if (...) {
    throw new BadRequest('BadRequest', req);
  }
}

// 例外スローされるか否かは上位モジュールではわからない
const handler = async (req: Request) => {
  validation(req); // 不明
  ...
}

// クロージャを返す
const wrapAPI = (fn: (req: Request) => any) => {
  return (req: Request, res: Response, next: any) =>
    try {
      fn(req)
      .then((res: Response) => {
        res.status(200).json(res); // json like object
      })
      .catch((err: Error) => next(err)); // Promise<Error>
    } catch ((err : Error) => {
      next(err); // 包括的エラーハンドリングに転送
    }
  );
}

// Express
app.get('your/path/to/api', wrapAPI(handler));

// 包括的エラーハンドリング
app.use((err: Error, req: Request, res: Response, next: any) => {
  if (err instanceof BadRequest) {
    console.log('[Bad Request]', req);
    res.status(err.status).send(err.message);
    return;
  }

  if (err instanceof NotFoundHTML) {
    console.log('[NotFoundHTML]', req);
    res.status(err.status).send(`
     <html>
       <body>
         Not Found
       </body>
     </html>
     `);
  }

  console.error('[Internal Server Error]', req);
  res.status(500).send('Internal Server Error');
});
    
```



