### `hasOwnProperty()` 메소드는 무슨 일을 하나요?

자바스크립트의 `hasOwnProperty` 메소드는 딱 한가지 일만 할 수 있습니다.<br />
어떤 객체가 특정 프로퍼티를 가지고 있는지? 아닌지? 를 true 나 false 로 반환하는 일만 할 수 있습니다.<br />
예를 들어 아래와 같이 `user` 라는 객체가 있다고 할때.. 
`name` 이라는 프로퍼티가 있는지를 확인할때 쓸 수 있지요.

```jsx
// 이 객체는 name이라는 프로퍼티와 age라는 프로퍼티를 가지고 있다!
const user = {
  name: 'tiger',
  age : 32
}

// user라는 객체에 age 이라는 프로퍼티가 있나?
console.log(user.hasOwnProperty('age')) // 있음. true

console.log('나이는', user.age, '입니다') // 나이는 32 입니다
```

### `hasOwnProperty()` 메소드는 왜 쓰나요?

원래 `user` 라는 객체에는 `name` 이라는 프로퍼티와 `age` 라는 프로퍼티가 있었습니다.<br />
그런데 프로그램을 수정하는 중에 `age` 라는 프로퍼티를 지웠네요?
그러면 코드에서 에러가 발생하겠죠?

```jsx
// 이 객체는 name이라는 프로퍼티와 age라는 프로퍼티를 가지고 있었다!
// 수정하는 중에 age라는 프로퍼티를 지우긴 했지만.
const user = {
  name: 'tiger',
  // age : 32
}

console.log('나이는', user.age, '입니다') // 나이는 undefined 입니다
```

이럴때 `hasOwnProperty()` 메소드를 사용하면 에러를 막을 수 있습니다.

```jsx
// 이 객체는 name이라는 프로퍼티와 age라는 프로퍼티를 가지고 있었다!
// 수정하는 중에 age라는 프로퍼티를 지우긴 했지만.
const user = {
	name: 'tiger',
	// age : 32
}

// user 라는 객체에 age 라는 프로퍼티가 있어야 블록 안의 코드를 실행할 수 있다!
if (user.hasOwnProperty('age')) {
  console.log('나이는', user.age, '입니다')
}
```

### `hasOwnProperty()` 메소드를 엉망진창으로 만들 수 있다고?

`user` 객체가 `Object.prototype.hasOwnProperty` 를 물려받았기에 `user.hasOwnProperty()` 라고 쓸 수 있습니다.

```jsx
Object.prototype.hasOwnProperty === user.hasOwnProperty // true
```

그런데, 아래와 같이 코드를 쓰면 자바스크립트 엔진을 속여서 프로그램을 엉망진창으로 만들수가 있어요.<br />
엉망진창으로 만드는 방법 1)<br />

```jsx
// 이 객체는 name이라는 프로퍼티와 age라는 프로퍼티를 가지고 있었다!
// 수정하는 중에 age라는 프로퍼티를 지우긴 했지만.
const user = {
  name: 'tiger',
  // 부모의 hasOwnProperty 를 실행하지 않고 user 객체 안의 hasOwnProperty 를 실행하도록 속인다
  hasOwnProperty() {
    return true
  }
}

// user 라는 객체에 age 라는 프로퍼티가 있어야 블록 안의 코드를 실행할 수 있다!
// 앗.. 그런데 user.hasOwnProperty 가 호출되어서 코드가 엉망진창이 되었다..
if (user.hasOwnProperty('age')) {
  console.log('나이는', user.age, '입니다')
}
```

엉망진창으로 만드는 방법 2)<br />

```jsx
// 이 객체는 name이라는 프로퍼티와 age라는 프로퍼티를 가지고 있었다!
// 수정하는 중에 age라는 프로퍼티를 지우긴 했지만.
const user = {
  name: 'tiger',
}

// hasOwnProperty() 원본을 고쳐버리자!
Object.prototype.hasOwnProperty = function() {
  return true
}

// user 라는 객체에 age 라는 프로퍼티가 있어야 블록 안의 코드를 실행할 수 있다!
// 앗.. 그런데 수정된 Object.prototype.hasOwnProperty 가 호출되어서 코드가 엉망진창이 되었다..
if (user.hasOwnProperty('age')) {
  console.log('나이는', user.age, '입니다')
}
```