### 솔리디티 Storage와 Memory

솔리디티에는 변수를 저장할 수 있는 Storage와 Memory 라는 공간이 존재한다.
Storage는 블록체인 상에 영구적으로 저장되며, Memory는 임시적으로 저장되는 변수로 함수의 외부 호출이 일어날 때마다 초기화되어짐.
(비유하자면 Storage는 하드 디스크, Memory는 RAM에 저장되는 것을 의미)

대부분의 경우에는 솔리디티가 알아서 메모리 영역을 구분해 준다, 상태 변수(함수 외부에 선언된 변수)는 storage로 선언되어 블록체인에 영구적으로 저장되는 반면, 함수 내에 선언된 변수는 memory로 선언되어 함수 호출이 종료되면 사라지게 됩니다.
## 1. storage
```jsx
contract SandwichFactory {
  struct Sandwich {
    string name;
    string status;
  }

  Sandwich[] sandwiches;

  function eatSandwich(uint _index) public {
    // 솔리디티는 `storage`나 `memory`를 명시적으로 선언해야 한다는 경고를 출력합니다.
    Sandwich mySandwich = sandwiches[_index];
}
```

mySandwich 구조체에 storage 선언을 추가하기
```jsx
contract SandwichFactory {
  struct Sandwich {
    string name;
    string status;
  }

  Sandwich[] sandwiches;

  function eatSandwich(uint _index) public {
    Sandwich storage mySandwich = sandwiches[_index];

}
```
## 2. memory
```jsx
contract SandwichFactory {
  struct Sandwich {
    string name;
    string status;
  }

  Sandwich[] sandwiches;

  function eatSandwich(uint _index) public {
    Sandwich memory mySandwich = sandwiches[_index];
    // 메모리 변수의 상태가 변해도 블록체인에는 영향을 미치지 않습니다.
    mySandwich.status = "eaten";
}
```