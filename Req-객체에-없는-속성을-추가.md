## 1. req에 jwt안에 있는 email을 추가 하려다 오류 발생
![image](https://user-images.githubusercontent.com/97277365/226178745-5b7e41b7-6ccd-4ed5-9b32-2812fc262813.png)
=>
@types 폴더안에 index.d.ts를 만들어서 기존 request타입에 커스텀 속성을 추가함.  
ide작업 시 타입 오류 알림은 사라졌으나 실행 시 타입을 인지하지 못함  

```javascript
/// <reference path="../@types/express/index.d.ts" />
```
authmiddleware 파일 맨위에 위치를 직접 알려주니 작동..