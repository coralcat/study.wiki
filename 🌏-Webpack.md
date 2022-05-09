🦥 Basic Setup
---
### ✨ 웹팩 설치 및 환경설정
웹팩을 설치할 디렉터리로 이동하여 다음과 같은 명령어로 웹팩을 설치합니다.
```
npm init -y
npm i -D webpack webpack-cli
```
`root`폴더에 `index.html`을 `src`폴더에 `index.js` 파일을 생성합니다.

```
webpack-demo
|- package.json
|- package-lock.json
|- index.html
|- /src
  |- index.js
```

`main` 항목을 제거하고, 실수로 코드가 출시되는 것을 방지하기 위해 `package.json`을 다음과 같이 수정합니다.
```
 {
  ...
  "main": "index.js", // 제거: webpack에서 관리
  "private": true,
  ...
 }
```

🦥 Creating a Bundle
---
`root`상에 있던 `index.html`을 `dist`폴더 안으로 이동합니다.
```
webpack-demo
|- package.json
|- package-lock.json
|- /dist
  |- index.html
|- /src
  |- index.js
```
### ✨ lodash 설치
`lodash`를 사용하기 위해 명령어를 사용하여 설치합니다.
```
npm i --save lodash
```

`src/index.js` 파일에서 `lodash`를 사용합니다.
```
import _ from 'lodash';

function component() {
  const element = document.createElement('div');
  element.innerHTML = _.join(['Hello', 'webpack'], ' ');

  return element;
}

document.body.appendChild(component());
```
`dist/index.html` 파일에 `main.js` 스크립트를 추가합니다.
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Getting Started</title>
  </head>
  <body>
    <script src="main.js"></script>
  </body>
</html>
```
### ✨ npx webpack 실행
`npx webpack`을 실행하여, 엔트리 포인트인 `src/index.js`를 통하여 아웃풋으로 `dist/main.js`를 생성하는지 확인합니다.

🦥 Using a Configuration
---
웹팩 설정 파일을 생성합니다.
```
webpack-demo
|- package.json
|- package-lock.json
|- webpack.config.js
|- /dist
  |- index.html
|- /src
  |- index.js
```
`webpack.config.js` 파일에 다음과 같은 소스코드를 작성합니다.
```
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'main.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```
새로운 설정파일을 이용하여 빌드를 재실행합니다.
```
npx webpack ---config webpack.config.js
```

🦥 NPM Scripts
---
✨ package.json
```
 {
   "name": "webpack-demo",
   "version": "1.0.0",
   "description": "",
   "private": true,
   "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack"
   },
```
```