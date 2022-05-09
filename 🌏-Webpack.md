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