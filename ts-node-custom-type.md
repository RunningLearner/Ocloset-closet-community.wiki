# 1. 커스텀 타입을 사용하여 req 객체 타입에 email 속성을 추가하려 하는데 오류 발생

![image](https://user-images.githubusercontent.com/97277365/226614577-da89a98c-0033-45be-8d66-cdb28ae9b456.png)  
![image](https://user-images.githubusercontent.com/97277365/226614698-a6bd1e5b-7ae2-4dce-b9a7-95417d9b59c9.png)  
- 커스텀 타입을 확장하는 파일을 만들어 주었다.  
=> 동일한 오류발생  

```javascript
//tsconfig.json

"typeRoots": [
      "./node_modules/@types",
      "./src/typings"
    ]

```  
- 커스텀 타입 파일의 위치를 알려주었다.  
=> 동일한 오류 발생  
![image](https://user-images.githubusercontent.com/97277365/226615784-17c5006c-f202-4f4f-b0fe-2cdfb8f8a374.png)  
- 위와 같이 주석으로 해결했지만  
=> 주석이 맘에 들지 않음.  
![image](https://user-images.githubusercontent.com/97277365/226615959-b7a5bc91-d517-45f9-8770-1c0da188112c.png)  
- 결과적으로 tsconfig 안에 옵션을 추가해주었다.  
- files 옵션을 true로 설정하여 ts-node 를 사용할 때 타입파일을 인지 하도록 설정

