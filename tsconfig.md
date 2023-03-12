## 1. ts-node 를 사용하여 index.ts 실행 후 Unknown file extension ".ts"오류 발생 
- https://typestrong.org/ts-node/docs/imports/
- typescript를 컴파일 하여 js를 실행할때는 오류가 발생하지 않았으나
- ts-node로 사용할때 오류발생
- loader를 자동적으로 넘겨주는 옵션인 "ts-node": {
    "esm": true
  }를 설정에 추가하여 해결..를 사용하여 해결

## 2. ts-node로 index.ts를 실행 시 cannot find module
![image](https://user-images.githubusercontent.com/97277365/224481525-19b640eb-c607-4a07-aebf-7b42bb1aeec5.png)
- import문에서 가져오고자 하는 파일의 확장자로 js 를 때면 오류 발생

<br />

=> 
```
npm install --save-dev @tsconfig/node-lts-strictest-esm
yarn add --dev @tsconfig/node-lts-strictest-esm
```
- tsconfig설정된 파일을 받아서 tsconfig에 추가,
- package.json에서 type:module 삭제

<br />

=> 빌드한 후, dist/index.js 실행 시 import 사용 불가
- 다시 package.json에서 type:module 추가
=> 1번 오류 발생 
- ts-node-esm 으로 실행 해결!
![image](https://user-images.githubusercontent.com/97277365/224482787-ce00cd42-1455-4375-b4fe-b685e757a739.png)

<br />

- tsconfig를 받아서 사용하니 추가적인 설정하는데 어려움 발생
- npm rm 후 필요한 내용 따로 작성

![image](https://user-images.githubusercontent.com/97277365/224482941-5449b779-62c9-44f7-8f7e-e2b970feca79.png)

<br />

=> 다시 2번 오류 발생
- https://www.typescriptlang.org/docs/handbook/esm-node.html
- import 사용 시 ts 파일도 .js 를 명시해야한다.
- 하지만 너무도 이상하기 때문에
- ts-node discussion 에서 방법을 발견
https://github.com/TypeStrong/ts-node/discussions/1781
- "experimentalSpecifierResolution": "node"를 설정에 추가하여 해결
![image](https://user-images.githubusercontent.com/97277365/224518199-eb52f917-cefc-470b-b795-2f8769d1842c.png)

<br />

=> ts-node실행은 되지만 컴파일 시 ./dist/index 에서 파일을 찾지 못하는 에러 발생
- tsconfig 모듈설정에 cjs 추가하여 컴파일시 cjs 방식으로 바꾸어줌
- package.json에서 module 제거하여 컴파일 후에는 cjs방식으로 실행
- 결과적으로 build 후에는 cjs방식 전에는 ts-node로 esm방식으로 코드가 실행된다.

