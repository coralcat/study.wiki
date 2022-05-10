🦥 Basic Setup
---
### ✨ 웹팩 설치 및 기본설정
```
npm init -y
npm i -D webpack webpack-cli
```

`root`폴더에 `index.html`을, `src`폴더에는 `index.js` 파일을 생성합니다.
```
webpack-demo
|- package.json
|- package-lock.json
|- index.html
|- /src
  |- index.js
```

#### 💾 package.json
`main` 항목을 제거하고, 실수로 코드가 출시되는 것을 방지하기 위해 `private` 항목을 추가합니다.
```json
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
```
npm i --save lodash
```

#### 💾 src/index.js
```javascript
import _ from 'lodash';

function component() {
  const element = document.createElement('div');
  element.innerHTML = _.join(['Hello', 'webpack'], ' ');

  return element;
}

document.body.appendChild(component());
```
#### 💾 dist/index.html
`main.js` 스크립트를 추가합니다.
```html
<!DOCTYPE html>
<html>
  ...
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
#### 💾 webpack.config.js
```javascript
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'main.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```
새로운 설정파일 `webpack.config.js`을 읽어오도록 하여 빌드를 재실행합니다.
```
npx webpack --config webpack.config.js
```

🦥 NPM Scripts
---
#### 💾 package.json
스크립트를 추가하면 긴 명령어도 단축어를 사용하여 간단하게 실행할 수 있습니다.
```json
{
  ...
  "scripts": {
    "build": "webpack" //추가
  },
  ...
},
```
`npm run build`를 입력하여 실행합니다.

🦥 Setup
---
`output`의 파일명을 변경해보겠습니다.

`webpack.config.js`
```javascript
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
   filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```
`dist/index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Asset Management</title>
  </head>
  <body>
    <script src="bundle.js"></script>
  </body>
</html>
```

🦥 Loading CSS
---
### ✨ 스타일로더 설치 및 기본설정
```
npm i -D style-loader css-loader
```
