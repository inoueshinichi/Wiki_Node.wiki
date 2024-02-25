# Monorepoの基本
+ パッケージ管理に使用する
+ 各ソース(pakcages.json)毎に分かれているパッケージを一括管理する

## 参考
+ 
+ 

## Monorepo
+ `$ npm install workspace`

```
project/
|----- packages/
|.        |- frontend
|.        |    |- public/
|.        |    |- src/
|.        |    |- http-server.js
|.        |    |- package.json (*)
|.        |- backend
|.             |- public/ (SSR)
|.             |- server.js
|.             |- package.json (*)
|
|
|
|
|
|- package.json
|- package-lock.json
```
+ ルート(project/)直下のpackage.jsonでは, Monorepoで管理したパッケージ(*)を指定する

```
// projects/package.json
{
  'private': true,
  'workspace': ['packages/*'] // pattern
}
```
