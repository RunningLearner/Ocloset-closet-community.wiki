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

## 3. OOP vs FP
현재 코드를 보면서 OOP로 전환 시에 얻을 수 있는 이점이 있을까 고민하게 되었다.  
상속과 다형성의 수혜를 받을 만한 반복되는 코드가 많은가?  
- 코드 재사용성이 필요할 정도의 규모가 아니다.  
객체지향 프로그래밍의 단점
- 속도가 조금 느리다.
- 설계할 시간과 노력 필요
- 객체가 많아지면 용량이 커질 수 있다.
함수형 프로그래밍의 단점
- 외부 데이터 혹은 내부 데이터의 상태를 조작할 수 없다.
함수형을 택할 시 얻을 수 있는 장점?
- 코드가 간결해진다.
- 가독성이 좋아진다.
따라서, 함수형 프로그래밍을 적용해 보려고 한다.  
현재 코드는 절차지향적으로 짜여져있다.


