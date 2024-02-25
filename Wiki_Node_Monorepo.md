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
|.        |    |- packages.json (*)
|.        |- backend
|.             |- public/ (SSR)
|.             |- server.js
|.             |- packages.json (*)
|
|
|- packages.json
|- package-lock.json
```
+ ルート(project/)直下のpackage.jsonでは, Monorepoで管理したパッケージ(*)を指定する

```
// projects/packages.json
{
  'private': true,
  'workspace': ['packages/*'] // pattern
}
```

+ backendのpackages.jsonに"script"を定義して, ルート(projects/)ディレクトリからnpm経由でコールする

```
// project/packages/frontend/packages.json
{
  "private": true,
  "dependencies: { ... },
  "devDependencies": { ... },
  "scripts: {
    "start": "node http-server.js"
  }
}
```
+ `projects > $ npm run start -w packages/frontend`


### packages/直下に新規にloggerライブラリを作成して運用
+ `projects > $ npm init -w packages/logger -y`

```
project/
|----- packages/
|.        |- frontend
|.        |    |- public/
|.        |    |- src/
|.        |    |- http-server.js
|.        |    |- packages.json (*)
|.        |- backend
|.        |    |- public/ (SSR)
|.        |    |- server.js
|.        |    |- packages.json (*)
|.        |- logger
|.             |- index.js
|.             |- packages.js
|
|
|- packages.json
|- package-lock.json
```

