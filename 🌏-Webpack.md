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
```
npx webpack
```
진입점 `src/index.js`를 통하여 `dist/main.js` 파일을 산출하는지 확인합니다.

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

🦥 Loading CSS
---
### ✨ 스타일로더 설치 및 기본설정
```
npm i -D style-loader css-loader
```
#### 💾 webpack.config.js
- 모듈로더는 체인으로 연결 가능하며, 역순으로 실행됩니다.
- 정규표현식을 사용하여 특정 파일을 찾아 로더에 전달합니다. 
```javascript
module.exports = {
...
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },
};
```

🦥 Loading Images & Fonts
---
### ✨ Asset Modules
webpack5부터 내장된 Asset Modules를 사용하여 쉽게 통합이 가능합니다.
#### 💾 webpack.config.js
```javascript
...
module: {
  rules: [
    ...
    {
      test: /\.(png|svg|jpg|jpeg|gif)$/i,
      type: 'asset/resource',
    },
    {
      test: /\.(woff|woff2|eot|ttf|otf)$/i,
      type: 'asset/resource',
    },
  ],
},
```

🦥 Loading Data
---
```
npm i -D csv-loader xml-loader
```
> JSON 파일은 기본으로 지원됩니다.
#### 💾 webpack.config.js
```javascript
...
module: {
  rules: [
    ...
    {
      test: /\.(csv|tsv)$/i,
      use: ['csv-loader'],
    },
    {
      test: /\.xml$/i,
      use: ['xml-loader'],
    },
  ],
},
```

### ✨ Customize parser of JSON modules
커스텀 파서를 사용하여 다앙한 파일을 JSON 모듈로 가져올 수 있습니다.
```
npm i -D toml yamljs json5
```
#### 💾 webpack.config.js
```javascript
...
module: {
  rules: [
    ...
    {
      test: /\.toml$/i,
      type: 'json',
      parser: {
        parse: toml.parse,
      },
    },
    {
      test: /\.yaml$/i,
      type: 'json',
      parser: {
        parse: yaml.parse,
      },
    },
    {
      test: /\.json5$/i,
      type: 'json',
      parser: {
        parse: json5.parse,
      },
    },
  ],
},
```