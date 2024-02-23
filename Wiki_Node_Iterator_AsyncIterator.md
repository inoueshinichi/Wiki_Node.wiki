# IteratorとAsyncIteratorの作り方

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



