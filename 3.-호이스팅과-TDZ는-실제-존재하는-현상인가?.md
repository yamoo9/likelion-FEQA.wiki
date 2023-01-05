호이스팅과 TDZ에 대해 조금 다른 관점에서 접근을 해 봅시다.<br />
자바스크립트에서 변수를 선언하면<br />

1. 선언 : 변수를 메모리 공간에 등록하는 단계.
2. 초기화 : 메모리 공간에 등록된 변수에 `undefined` 를 대입하는 단계.
3. 할당 : 메모리 공간에 등록된 변수에 실제 값을 대입하는 단계.

를 거쳐 사용할 수 있게 됩니다.<br />
그리고 변수 선언에는 <code>let</code>, <code>const</code>, <code>var</code> 를 사용할 수 있습니다.<br />
그런데, <code>var</code> 만  <code>선언</code> 과 <code>초기화</code> 가 동시에 일어납니다.<br />

  | 선언 | 초기화 | 할당
-- | -- | -- | --
var | O | O |  
let | O |   |  
const | O |   |  
function | O | O | O

일단 이걸 머릿속에 집어넣고, 글을 읽어주세요.

# 관찰자의 시점에서 설명해 봅시다

<h3>var</h3>
<img width="182" alt="1" src="https://user-images.githubusercontent.com/1357198/210784894-3f8bed6c-b59c-4c31-b7e7-ca60f6e4d07c.png">
<br />
<p><code>a</code>를 선언하는 문장이 나오기 전에 <code>a</code>를 사용했는데, 에러가 안 납니다.</p>
<p>마치 <code>var 로 선언한 변수가 끌어올려지는 듯</code> 보입니다.</p>
<p>아마 미국 사람이라면 <code>hoisting</code> 이라는 표현을 썼을 것 같아요.</p>

### let, const 
### 

<img width="313" alt="2" src="https://user-images.githubusercontent.com/1357198/210786366-ee4bdacc-2da6-4713-a5c6-f22d02ce67eb.png">
<br />
<img width="312" alt="3" src="https://user-images.githubusercontent.com/1357198/210786411-53f9f546-5b94-47d8-903b-285d97e8a9c6.png">
<br />
<p><code>b</code> 를 선언하는 문장이 나오기 전에 <code>b</code>를 사용했으니 에러가 납니다.</p>
<p>아까 <code>var</code> 의 경우와 비교하면 어떻게 설명해야 하지요?? 일관성이 없잖아요?</p>
<p><code>사각지대에 있다</code> 라고 설명을 해 줍시다.</p>
<p>아마 미국 사람이라면 <code>Temporal Dead Zone</code> 이라는 표현을 썼을것 같아요.</p>

# 변수가 초기화되는 단계를 바탕으로 설명해 봅시다.

  | 선언 | 초기화 | 할당
-- | -- | -- | --
var | O | O |  
let | O |   |  
const | O |   |  
function | O | O | O

<h3>var</h3>
<img width="182" alt="1" src="https://user-images.githubusercontent.com/1357198/210784894-3f8bed6c-b59c-4c31-b7e7-ca60f6e4d07c.png">
<br />
<p>var 로 선언한 변수는 <code>선언</code>과 <code>초기화</code> 가 동시에 일어납니다.<br />
<code>초기화</code> 된 변수는 <code>undefined</code> 가 할당되니 위 결과가 설명이 됩니다.</p>
<h3>let, const</h3>
<img width="313" alt="2" src="https://user-images.githubusercontent.com/1357198/210786366-ee4bdacc-2da6-4713-a5c6-f22d02ce67eb.png">
<br />
<img width="312" alt="3" src="https://user-images.githubusercontent.com/1357198/210786411-53f9f546-5b94-47d8-903b-285d97e8a9c6.png">
<br />
<p><code>let</code>, <code>const</code> 로 선언한 변수는 <code>선언</code> 만 일어납니다.<br />
<code>초기화</code> 단계를 거치지 않았으니 에러가 나는게 설명이 됩니다.</p>

<h1>hoisting, TDZ  == 개기일식</h1>
<p><img src="http://image.dongascience.com/Photo/2017/08/15029612494891.jpg" alt="http://image.dongascience.com/Photo/2017/08/15029612494891.jpg"></p>
<p>우리들은 개기일식의 메커니즘을 압니다. 달이 태양을 가리기 때문입니다.</p>
<p>옛날 사람들은 이것이 마치 <code>어떤 검은 존재가 태양을 먹는것 같다</code> 라고 생각해서 <code>일식</code> 이라는 이름을 붙였다고 합니다.</p>
<br />
<p>이제 주어를 바꾸어 봅시다.</p>
<br />
<p>우리들은 호이스팅의 메커니즘을 압니다. var로 선언한 변수는 <code>선언</code> 과 <code>초기화</code> 가 동시에 일어나기 때문입니다.</p>
<p>옛날 사람들은 이것이 마치 <code>변수가 끌어올려지는 것</code> 과 비슷하다 하여 <code>호이스팅</code> 이라는 이름을 붙였다고 합니다.</p>
<br />
<p>우리들은 TDZ의 메커니즘을 압니다. <code>const</code> 와 <code>let</code> 으로 선언한 변수는 <code>선언</code> 만 일어나기 때문입니다.</p>
<p>옛날 사람들은 이것을 <code>사각지대</code>에 있는것 같다 하여 <code>Temporal dead zone</code> 이라는 이름을 붙였다고 합니다.</p>

<h2>결론</h2>
<p><code>var</code>로 선언한 변수만 선언과 초기화가 동시에 일어난다는걸 바탕으로 이해를 해 보는것은 어떨까요?</p>
<p>그러면 호이스팅과 TDZ를 좀 더 쉽게 설명할 수 있지 않을까요?</p>
