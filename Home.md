# 고민거리들
## 1. 타입스크립트 먼저 OOP 먼저?
- 완성도 높은 OOP를 위해서 타입스크립트로 옮기는 것이 선행되어야 한다.
- DI를 완성하려면 구현체가 아닌 추상화에 의존해야 하기 때문이다.
- 인터페이스를 구현하기에는 타입스크립트가 편할 것 같다.
```javascript
//자바스크립트로 인터페이스 구현하기...
const MyInterface = {
  method1() {
    throw new Error('Method not implemented.');
  },
  method2() {
    throw new Error('Method not implemented.');
  }
};

class MyClass {
  method1() {
    console.log('Method 1 implemented.');
  }
}

const myObject = {
  method1() {
    console.log('Method 1 implemented.');
  },
  method2() {
    console.log('Method 2 implemented.');
  }
};

function checkInterface(obj) {
  for (let method in MyInterface) {
    if (!obj[method] || typeof obj[method] !== 'function') {
      throw new Error(`Object does not implement ${method}.`);
    }
  }
}

const myClassInstance = new MyClass();
const myObjectInstance = Object.create(myObject);

checkInterface(myClassInstance); // throws error
checkInterface(myObjectInstance); // no error
```

<br>

## 2. CJS vs ESM?
###### from ts-node documentaions
![image](https://user-images.githubusercontent.com/97277365/224519739-da7d4962-ca93-429e-aacf-21ff43dc18b2.png)

