## 1. 첫 번째 error npm ERR! could not determine executable to run
- npx typescript --init 를 이용해서 타입스크립트를 시작하라는 자료를 보았다.
- 하지만 바뀐지 오래..
- npx tsc --init 사용하여 에러 해결!

## 2. js불러오기
![image](https://user-images.githubusercontent.com/97277365/224021141-6ccb79c3-ec7e-43fb-849e-ba873b08ab53.png)
- 위와 같이 js파일을 불러 오는 경우 에러가 나타난다.
- tsconfig 에서 allowJs를 허용하자!

## 3. 경로설정
![image](https://user-images.githubusercontent.com/97277365/224021467-54770af6-9eec-4f09-8881-e7fb2a1c2506.png)
- 어디서 부터 컴파일을 진행할지 알려주지 않아서 뜨는 오류이다.
- tsconfig에서 rootDir를 설정하자 (+ outDir)

## 4. 빌드 후 실행
![image](https://user-images.githubusercontent.com/97277365/224021933-e0094ba8-5c42-4dac-9b11-af062837d58c.png)
- 기존 파일에서 commonJS가아닌 esm을 사용하고 있었는데 tsconfig에서는 commonjs로 설정되어 변환이 되지 않아서 생기는 오류이다.
- tsconfig module: es2015이상으로 변경하자.
- package.json을 바꾸어도 되지만 코드도 다바꾸어야하니 tsconfig를 바꾼다.

## index.ts를 연결했다!
![image](https://user-images.githubusercontent.com/97277365/224022496-1487b422-d90c-473d-8872-4440c6ca66be.png)
![image](https://user-images.githubusercontent.com/97277365/224022580-f9420864-8050-49c7-8444-4d9977de60f9.png)
- 어림없다. 내일은 db를 연결해보자!
