[eslint는 ECMA스크립트 코드를 분석해서 특정 패턴을 발견하면 보고를 해 주는 프로그램](https://eslint.org/docs/latest/use/getting-started)입니다. 

[사용하기로 결정한 룰](https://eslint.org/docs/latest/rules/)에 따라 특정 코드 패턴을 에러로 처리할수도 있고,

[수정할 수 있는 패턴이라면 eslint가 직접 수정해주기도 합니다](https://eslint.org/docs/latest/use/command-line-interface#fix-problems).

이 도구를 저는 2017년 즈음에 처음 보았는데, 어느 시점부터 너무 당연하다는 듯이 각종 프레임웍에 기본 기능으로 들어가기 시작했습니다.

[next.js 의 경우 ,](https://nextjs.org/docs/basic-features/eslint) [remix 의 경우](https://www.npmjs.com/package/@remix-run/eslint-config) 

모두가 다 아는 기능을 준비해놨다는 식으로 접근하는데, 처음 시작하는 사람들에겐 이것도 큰 벽입니다.

일단 신경을 안 써도 개발을 하는데는 당장 문제가 없으므로 그냥 넘어가기가 쉽습니다.

(실제 그냥 넘어가도 큰 문제는 없습니다.)

하지만 잘만 이용하면 스스로의 코딩 습관을 개선하는데 이용할 수 있습니다.

저의 주관적인 관점이 많이 포함되어 있으니 비판적으로 받아들이시길 바랍니다.

시간이 많지 않으므로 아래와 같은 순서로 진행하려 합니다.

1부에서는 사용법을 빠르게 알아봅니다.

2부에서는 실용적인 사용법을 알아봅니다.

### 1부

1. `eslint` 설치하기
2. `eslint` 의 룰 소개와 사용법 확인하기
3. `husky` 와 함께 사용하기
    1. `git hook` 소개
    2. `github cli` 로 github에 push 하기
    3. `husky + lint-staged` 통합하기 

### 2부

1. [eslint-plugin-functional](https://github.com/eslint-functional/eslint-plugin-functional) 로 함수형 프로그래밍 룰 적용하기

### 마무리

- vscode 설정에 자동수정 옵션 넣기

# 1-1 eslint 설치하기

먼저 프로젝트를 만들고..

```bash
// 디렉토리 생성
mkdir hello-eslint
// 디렉토리 이동
cd hello-eslint
// vscode 열기
code .
```

[공식문서](https://eslint.org/docs/latest/use/getting-started)를 따라 설치해줍시다.

대부분의 프레임워크들이 이 과정을 자동으로 해 줍니다.

```bash
// npm 초기화
npm init -y
// eslint 초기화
npm init @eslint/config
```

저는 설정파일을 자바스크립트 스타일로 만들었습니다.

이 방식은 설정에 주석을 달 수 있다는 장점이 있지요.

`.eslintrc.js`

```jsx
module.exports = {
  // eslint의 동작환경을 지정
	'env': {
		'browser': true,
		'es2021': true,
		'node': true
	},
  // 기본적인 룰셋을 지정
	'extends': 'eslint:recommended',
  // 특정 파일에만 다른 룰을 지정
  'overrides': [],
	// 사용환경을 최신 자바스트립트로 가정
	'parserOptions': {
		'ecmaVersion': 'latest'
	},
  // extends 옵션으로 지정한 룰셋을 덮어씌운다
  rules: {
    // 줄바꿈은 유닉스 스타일로 통일하겠다
    'linebreak-style': ['error', 'unix'],
    // 문자열은 홑 따옴표로 정의하겠다
    quotes: ['error', 'single'],
    // 세미콜론은 사용하지 않겠다(자바스크립트 프로젝트에서는 세미콜론을 권장)
    semi: ['error', 'never'],
  },
};
```

타입스크립트의 힘을 빌리면 자동완성 기능을 사용할 수도 있습니다.

타입스크립트를 몰라도 일단 따라해보세요. 어차피 현업에 가시면 겪을 일입니다.

우선 eslint 의 타입을 설치하시고..

```shell
npm i @types/eslint -D
```

`.eslintrc.js` 에서 `module.exports` 위에 이런 주석을 추가해주세요.

`/**` + `enter` 를 치면 자동완성이 됩니다. jsdoc 스타일의 주석입니다.

```jsx
/**
 * @type {import('eslint').Linter.Config}
 */
```

이 방법은 다른 자바스크립트 기반 설정파일을 다룰 때도 응용할 수 있으니 꼭 배워가세요.

vscode는 타입스크립트를 내장하고 있기 때문에 바로 사용할 수 있습니다.

[JSDoc을 사용하여 자바스크립트에 타입 힌트 제공하기 | PoiemaWeb](https://poiemaweb.com/jsdoc-type-hint)

[Documentation - JSDoc Reference](https://www.typescriptlang.org/ko/docs/handbook/jsdoc-supported-types.html)

[How to use JsDoc annotations with VsCode for intellisense - PART 1 👨‍💻😎](https://dev.to/sumansarkar/how-to-use-jsdoc-annotations-with-vscode-for-intellisense-7co)

# 1-2 eslint의 스탠다드 룰 소개와 사용법 확인하기

이제 `index.js` 를 새로 만들고 코드를 입력해 봅시다.

간단한 클로저 코드입니다.

```jsx
function 바깥함수() {
  var 상태 = 100

  return function 안쪽함수(매개변수) {
    return 상태 + 매개변수
  }
}

var 안쪽함수 = 바깥함수()
console.log(안쪽함수(200))
```

저는 호이스팅을 유발하는 `var` 를 사용하지 않고 싶습니다.

rules 안에 이런 내용을 추가해주세요.

```jsx
  // var는 사용할 수 없다
  "no-var": ["error"],
```

이제 eslint가 마구 지적질을 하기 시작합니다. [고칠 수 있는 코드는 자동으로 고쳐주기도 합니다.](https://eslint.org/docs/latest/use/command-line-interface#--fix) 

이런 rule이 굉장히 많으니, 날을 한번 잡아서 하나하나 찾아보시면서 자신만의 룰을 만들어보시는것도 좋겠습니다. 주석을 달아보면서 자신만의 룰셋을 만들어 보세요.

[eslint 의 스탠다드 룰셋](https://eslint.org/docs/latest/rules/)

저는 이런 룰을 사용하고 있습니다.

```jsx
  rules: {
    // var는 사용할 수 없다
    'no-var': ['error'],
    // 줄바꿈은 유닉스 스타일로 통일하겠다
    'linebreak-style': ['error', 'unix'],
    // 세미콜론은 사용하지 않겠다(타입스크립트 프로젝트에서 권장)
    semi: ['error', 'never'],
    // Function.prototype.apply() 를 사용할 때는 spread 연산자를 사용해야 한다
    'prefer-spread': ['error'],
    // 선언한 표현식은 반드시 사용해야 한다
    'no-unused-expressions': ['error'],
    // Function 객체에 new 연산자를 사용할 수 없다
    'no-new-func': ['error'],
    // goto 구문의 label을 사용할 수 없다
    'no-labels': ['error'],
    // 프로토타입을 동적으로 확장할 수 없다
    'no-extend-native': ['error'],
    // eval을 사용할 수 없다
    'no-eval': ['error'],
    // 생성자 함수는 return을 할 수 없다
    'no-constructor-return': ['error'],
    // if 문에서 return을 하면 else 문에서 return을 할 수 없다
    'no-else-return': ['error'],
    // 안전하지 못한 옵셔널 체이닝을 할 수 없다
    'no-unsafe-optional-chaining': ['error'],
    // 불필요한 반복문은 사용할 수 없다
    'no-unreachable-loop': ['error'],
    // 도달하지 못하는 코드는 사용할 수 없다
    'no-unreachable': ['error'],
    // import한 심볼은 읽기 전용이다
    'no-import-assign': ['error'],
    // 파라미터는 읽기 전용이다
    'no-param-reassign': ['error'],
    // 선언하지 않은 코드를 사용할 수 없다
    'no-use-before-define': ['error'],
    // if ~ else 중첩은 허용하지 않는다
    'max-depth': [
      'error',
      {
        max: 1,
      },
    ],
    // return 문 이전에는 반드시 빈 줄이 있어야 한다
    'padding-line-between-statements': [
      'error',
      {
        blankLine: 'always',
        prev: '*',
        next: 'return',
      },
    ],
    // 삼항연산자를 허용하지 않는다
    'no-unneeded-ternary': [
      'error',
      {
        defaultAssignment: false,
      },
    ],
    // 문자열 선언에는 홑따옴표를 사용한다
    quotes: [
      'error',
      'single',
      {
        avoidEscape: true,
      },
    ],
    // computed property 앞뒤에는 공백이 있어야 한다.
    'computed-property-spacing': [
      'error',
      'never',
      {
        enforceForClassMembers: true,
      },
    ],
    // 중첩된 object 앞뒤에는 공백이 있어야 한다.
    'object-curly-spacing': ['error', 'always'],
    // 중첩된 배열 앞뒤에는 공백이 있으면 안된다
    'array-bracket-spacing': ['error', 'never'],
    // 중괄호의 스타일을 통일
    'brace-style': ['error'],
    // statemnet는 반드시 중괄호로 감싸야 하고 1줄 이상으로 작성해야 한다
    curly: ['error', 'multi-line', 'consistent'],
    // debugger 는 사용을 권장하지 않는다
    'no-debugger': ['warn'],
    // no-alert 룰과 충돌하므로 끔
    'no-restricted-globals': ['off'],
    // alert, confirm, prompt 는 사용을 권장하지 않는다
    'no-alert': ['warn'],
    // console.log 는 사용할 수 없다
    'no-console': [
      'warn',
      {
        allow: ['warn', 'error'],
      },
    ],
    // jsx에는 쌍 따옴표를 사용해야 한다.
    'jsx-quotes': ['error', 'prefer-double'],
    // 문자열 연결에는 템플릿 문자열을 사용해야 한다
    'prefer-template': ['error'],
    // 객체의 프로퍼티 이름은 필요할 때만 따옴표로 감싸야 한다
    'quote-props': ['error', 'as-needed'],
  },
```

이 룰셋은 아래와 같은 코드를 에러로 처리합니다.

**삼항연산자는 사용할 수 없다**

```jsx
var 나이 = 26;
var 음료 = (나이 >= 21) ? "맥주" : "주스";
console.log(음료); // "맥주"
```

이 경우는 early return 을 사용하도록 교정하시는게 좋습니다.

자연스럽게 함수로 만들어서 분리해야 한다는 결과가 나옵니다.

```jsx
function 음료_추천하기(나이) {
  if (나이 >= 21) {
    return '맥주'
  }

  return '주스'
}
let 나이 = 26
let 음료 = 음료_추천하기(나이)
console.log(음료) // "맥주"
```

**중첩된 if 문은 사용할 수 없다**

```jsx
let 점수 = 80
if (점수 > 80) {
  if (점수 > 90) {
    console.log('당신의 학점은 A')
  }
}
```

이런 패턴은 안쪽 if문을 함수를 만들어 분리하라는 신호입니다.

```jsx
function 점수가_90점이상일경우의_처리() {
  if (점수 > 90) {
    console.log('당신의 학점은 A')
  }
}

let 점수 = 80
if (점수 > 80) {
  점수가_90점이상일경우의_처리()
}
```

**매개변수는 수정할 수 없다**

```jsx
function 함수(매개변수) {
  매개변수 = 1

  return 매개변수
}
```

처음부터 수정하려는 시도를 하지 마세요(react.js도 마찬가지).

```jsx
function 함수(매개변수) {
  let 매개변수_복사본 = 매개변수
  매개변수_복사본 = 1

  return 매개변수_복사본
}
```

여기까지만 배우셔도 실무에서 충분히 활용할 수 있습니다.

이해가 되지 않았더라도 나중에 또 배우면 됩니다.

걱정하지 마세요.

# 1-3 husky와 함께 사용하기

이제부터는 고급 기능을 설명합니다. 이해가 되지 않았더라도 회사의 사수가 해 줄테니까 너무 걱정하지 마세요.

회사에서 당황하지 않을 정도로 배우시면 됩니다..

그래도 같이 따라해보시면 얻어가는게 있으실겁니다.

## 1-3-a `git hook` 소개

위에서 스스로 정한 룰을 위반한 코드가 있는지 검사하는 기능을 확인해 봤습니다.

이 기능을 git에 커밋을 할 때마다 자동으로 실행하게 만들 수 있습니다.

그러면 룰을 위반한 코드는 아예 커밋을 못하도록 막아버릴 수가 있습니다.

이때 git hook 이라는 기능을 사용합니다.

git은 커밋을 할때 이벤트를 내뿜는데, 이 기능을 응용하면 커밋을 할 때마다 코드를 교정하도록 기계에게 시킬수가 있습니다.

git hook에 대한 간략한 설명은 아래의 문서를 참조하세요.

[Git hook 이란?](https://github.com/yamoo9/likelion-FEQA/wiki/Git-hook-%EC%9D%B4%EB%9E%80%3F)

## 1-3-b `github cli` 로 github에 push 하기

git에 커밋하고 푸시하는 테스트를 할 것이니, 지금 만든 코드를 깃허브에 올려보겠습니다.

먼저 `.gitignore` 부터  `mrm` 으로 만들어줍시다.

```bash
npx mrm gitignore
```

그리고 저장소를 github에 푸시합시다. `github cli` 를 쓰면 좀 더 쉽게 푸시할 수 있습니다.

```bash
git init
git add .
git comiit -m 'init'
gh auth login
gh repo create
git remote -v
```

## 1-3-C `husky + lint-staged` 통합하기

git hook은 쉘 스크립트로 만들어야 하는데, 쉘 스크립트도 쉽지 않습니다. 

쉘 스크립트를 모르는 사람도 git hook을 금방 사용할 수 있게 도와주는 도구들이 있습니다.

[husky: git hook을 쉽게 만들고 관리할 수 있게 도와주는 프로그램](https://github.com/typicode/husky)

[lint-staged : git 에 커밋할 때 stage 상태가 된 파일에 대해 eslint를 실행하는 git hook을 만들어주는 프로그램](https://github.com/okonet/lint-staged)

위 도구들은 [mrm 을 쓰면 한번에 설치할 수 있습니다.](https://github.com/sapegin/mrm)

아래의 커맨드를 입력하세요

```bash
npx mrm lint-staged
```

husky 설치가 끝나면, package.json의 npm script에 아래와 같은 명령어가 추가됩니다.

```json
"scripts": {
  "prepare": "husky install"
}
```

위 명령어는 사용자가 `npm install` 이라는 명령어를 실행하면, 먼저 `husky install` 커맨드를 실행하라는 뜻입니다.

`husky install` 커맨드는 이미 실행이 되었을 것이고, 그러면 프로젝트 루트에 이런 파일들이 생기는데..

이것이 husky > git hook 으로 이어지는 코드입니다.

이 코드가 없으면 husky가 동작하지 않습니다.

위에서 `.husky/pre-commit` 이라는 파일이 중요합니다.

git에 커밋을 할때(=pre-commit 일때) `lint-staged` 명령을 실행하라는 뜻입니다.

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx lint-staged
```

`npx` 라는 커맨드는 `.node_modules/.bin` 내부의 바이너리를 실행하는 명령이므로, `npx lint-staged` 는 `package.json` 내부에 추가된 `lint-staged` 설정에 따라 서식을 확인할 것입니다.

이제 husky와 git hook, lint-staged이 통합되었고 lint-staged와 연계되는 eslint, prettier가 모두 통합되었습니다.

 **`.husky` 디렉토리는 다른 개발자와 공유해야 하니 반드시 push합시다.**

이제 룰을 위반했지만, eslint 스스로 수정할 수 없는 코드를 index.js에 추가하고 테스트를 해 봅시다.

```jsx
var 나이 = 26;
var 음료 = (나이 >= 21) ? "맥주" : "주스";
console.log(음료); // "맥주"
```

git으로 커밋을 할 때 husky가 eslint가 검사를 합니다.

룰을 위반한 코드를 발견하면 커밋을 막는 것을 알 수 있습니다.

```bash
git commit -m 'add unused var'
```

# 2-1 [eslint-plugin-functional](https://github.com/eslint-functional/eslint-plugin-functional) 로 함수형 프로그래밍 룰 적용하기

이제 `eslint + husky` 환경이 준비되었습니다. 여기에 함수형 프로그래밍 룰을 더해봅시다.

[eslint-plugin-functional](https://github.com/eslint-functional/eslint-plugin-functional) 이라고 하는 플러그인에는 자바스크립트/타입스크립트를 위한 함수형 프로그래밍 룰이 마련되어 있습니다.

이것이 react.js의 함수형 컴포넌트와도 궁합이 좋습니다.

우선 인스톨을 하시고..

```bash
npm i eslint-plugin-functional -D
```

함수형 프로그래밍 스타일을 도입해봅시다.

일단 가장 난이도가 높은 스타일로 가 봅시다.

```json
{
	"extends": ["eslint:recommended", "plugin:functional/recommended"]
	"plugins": ["functional"]
}
```

클로저 코드를 예제로 하겠습니다.

```jsx
function 바깥함수() {
  var 상태 = 100

  return function 안쪽함수(매개변수) {
    return 상태 + 매개변수
  }
}

var 안쪽함수 = 바깥함수()
console.log(안쪽함수(200))
```

에러가 어마무시하게 나옵니다.

진짜 함수형 프로그래밍을 하려면,

[함수를 선언할때 매개변수가 꼭 있어야 하고](https://github.com/eslint-functional/eslint-plugin-functional/blob/main/docs/rules/functional-parameters.md),

함수를 실행하면, 그 결과값을 반드시 사용해야 한다는군요.

[심지어 if ~ else 문도 사용을 할 수가 없어요](https://github.com/eslint-functional/eslint-plugin-functional/blob/main/docs/rules/no-conditional-statement.md).

저는 난이도를 좀 낮춰서 사용하고 있습니다.

이 정도만 해도 코드가 예쁘게 나옵니다.

```json
{
	"extends": ["eslint:recommended", "plugin:functional/lite"]
	"plugins": ["functional"]
}
```

[그래도 어떤 룰이 들어있는지는 꼭 확인해보시길 바랍니다.](https://github.com/eslint-functional/eslint-plugin-functional#supported-rules)

진정한 함수형 프로그램을 체험해보고 싶은 분들은 `plugin:functional/recommended` 에 도전해 보세요!

그리고 함수형 프로그래밍 관련 책이나 동영상을 같이 보면 효과가 두배가 될 겁니다.

[함수형 자바스크립트 프로그래밍(인사이트, 유인동)](http://www.yes24.com/Product/Goods/56885507)

[인프런의 유인동님 코스](https://www.inflearn.com/courses?s=%EC%9C%A0%EC%9D%B8%EB%8F%99)

# 여유가 있으면 할 이야기들

## vscode 설정에 eslint 자동수정 옵션 넣기

vscode에서는 `settings.json` 을 수정해서  eslint 지원을 켤 수 있습니다.

```json
"editor.formatOnSave": true,
"editor.codeActionsOnSave": {
  "source.fixAll.eslint": true
}
```

## prettier와 함께 사용하기
`prettier` 와 `eslint`는 스타일을 교정하는 부분에서 기능 충돌이 생깁니다.

그래서 `eslint-config-prettier` 라는 `eslint`의 플러그인으로 `prettier`의 기능을 끄는 방법을 많이 씁니다.

아래의 커맨드로 `eslint-config-prettier`를 설치하세요.
```jsx
npm i eslint-config-prettier -D
```

그리고 `eslint`의 extends 설정에 'prettier' 라는 문자열을 추가해주세요.

이런 모습이 되겠네요.

```json
{
  "extends": ["eslint:recommended", "prettier"]
}
```

## 특정 파일만 검사하지 않기
`git`에 `.gitignore` 가 있다면, `eslint` 에는 `.eslintignore` 가 있습니다.

`.eslintignore` 를 새로 만들고, 그 안에 `.eslintrc.js` 를 적어주면 `.eslintrc.js`는 eslint 가 검사를 하지 않습니다.