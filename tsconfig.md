## 1. ts-node 를 사용하여 index.ts 실행 후 Unknown file extension ".ts"오류 발생 
- https://typestrong.org/ts-node/docs/imports/
- typescript를 컴파일 하여 js를 실행할때는 오류가 발생하지 않았으나
- ts-node로 사용할때 오류발생
- loader를 자동적으로 넘겨주는 옵션인 "ts-node": {
    "esm": true
  }를 설정에 추가하여 해결..를 사용하여 해결