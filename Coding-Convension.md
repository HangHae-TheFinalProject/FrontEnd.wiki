## 각자의 코딩 스타일이 다르기 때문에 충돌이 발생할 수 있고  
## 코드의 가독성 또한 떨어질 수 도 있기 때문에 공통적인 형식으로 작성될 수 있도록 정한다.

## FRONT-END CC
(1) 들여쓰기 할 때는 공백 문자 대신 탭을 사용한다.  
(2) 한 줄에 하나의 문장만 허용하며, 문장 종료 시에는 반드시 세미콜론(;)을 사용한다.  
(3) 변수명이 길어지더라도 최대한 상세하게 작명한다.  
  - 상수 : 대문자, 스네이크케이스 `INT_NUMBER`
  - 함수/변수 : 소문자로 시작하는 카멜케이스 `intNumber`
  - 지역변수 : _로 시작하는 카멜케이스
  - 대문자 약어는 대문자로 작성한다. `HTML`, `URL`
  - styled-component : 대문자로 시작하는 카멜케이스, 가장 앞에 태그 붙여주기 ex) `DivSection`
  - Scss : className은 소문자로 시작하는 카멜케이스 `divSection`  

(4) 기능 컴포넌트와 스타일(css) 파일 분리하여 폴더에 담는다.  
(5) 변수 : 값이 변하지 않는 변수는 `const`, 변하는 변수는 `let`을 사용하여 선언한다.  
(6) 공용으로 사용하는 컴포넌트는 elements 폴더 사용한다.  
(7) 외부 모듈과 내부 모듈을 변수 참조할 때, 선언 사이에 공백을 둔다.  
(8) 배열과 객체는 리터럴로 선언한다.  
(9) 콜론 앞에는 공백 사용하지 않는다.  
(10) 주석은 설명하려는 구문에 맞춰 들여쓰기 한다.  

```javascript
===== (7) =====

const react from 'react';
const axios from 'axios';

// 내부 모듈
const Home from '../components/Home.jsx';
const createSlice from '../redux/modules/createSlice.js';

===== (9) =====

// bad
const obj = {
  foo : 'a'
};

// good
const obj = {
  foo: 'a'
};

===== (10) =====

// Bad
function someFunction() {
  ...

// statement에 관한 주석
  statements
}

// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```