자바스크립트의 모든 함수는 **`Function` 생성자 함수의 자손입니다.**<br />
그래서 모든 함수는 `Function.prototype.call` 를 사용할 수 있어요.<br />

```jsx
const 화살표함수 = () => {}
화살표함수.call // ƒ call() { [native code] }

function 함수(){}
함수.call // ƒ call() { [native code] }
```

### [Function.prototype.call](http://function.prototype.call/) 은 어떻게 사용하나요?<br />

[Function.prototype.call](http://Function.prototype.call) 은 함수를 호출하는 주체를 바꾸는 용도로 사용합니다.<br />
아래의 두 코드 덩어리는 같은 결과를 냅니다.

```jsx
const 배열 = [1, 2, 3]

배열.map(function(요소){ 
  return 요소 + 1 
}) // [2, 3, 4]

// 부모가 가진 map 메소드를 바로 호출!
Array.prototype.map.call(배열, function(요소){ 
  return 요소 + 1 
}) // [2, 3, 4]
```

### 실전에서는 [Function.prototype.call](http://function.prototype.call/) 를 어떻게 사용하나요?

프로토타입 메소드(=부모가 가진 메소드)를 호출할 때 가장 실용적으로 사용할 수 있습니다.<br />
예를 들어.. 아래의 코드는 HTML 문서에서 `div` 태그를 모두 가져와 `디비젼배열` 이라는 변수 안에 모두 담습니다.<br />

```jsx
const 디비젼목록 = document.getElementsByTagName('div')
```

그런데 `디비젼배열` 안에서 모든 텍스트를 긁어서 배열로 만드는 코드를 만들고 싶단 말이죠?<br />
저것도 배열이니 `[Array.prototype.map](http://Array.prototype.map)` 을 사용하면 가장 깔끔하게 코드를 짤수 있을것 같습니다.. <br />
그러니까 이런 식으로요..<br />

```jsx
const 디비젼목록 = document.getElementsByTagName('div')
const 결과 = 디비젼목록.map(function(디비전) {
  return 디비젼.innerText
}) 
console.log(결과) // [텍스트, 텍스트] 가 나오겠지?
```

하지만 `document.getElementsByTagName` 이 반환하는 값은 `유사배열` 입니다.<br />
배열이 아니므로 `Array.prototype.map`을 사용할수가 없습니다..

```jsx
const 디비젼목록 = document.getElementsByTagName('div')
const 결과 = 디비젼목록.map(function(디비전) {
  return 디비젼.innerText
}) // Uncaught TypeError: 디비젼목록.map is not a function
console.log(결과)
```

이럴때 [Function.prototype.call](http://function.prototype.call/) 이 활약합니다.<br />
[Array.prototype.map](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map) 은 Fuction의 자손이므로 `Array.prototype.map.call` 로 호출할 수 있습니다.<br />

```jsx
const 디비젼목록 = document.getElementsByTagName('div')
const 결과 = Array.prototype.map.call(디비젼목록, function(디비전) {
  return 디비전.innerText
})
console.log(결과) // [텍스트, 텍스트]
```