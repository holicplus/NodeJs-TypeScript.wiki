### Module 이란
Node.Js에서 사용하는 라이브러리 npm (**N**ode **P**akage **M**anager)을 통하여 node_modules경로에 저장 된다.
* [내부 함수 < local module < global module ](설치시 -g 옵션에 따라 설치경로가 다르다)

### module 생성하기
module.exports.모듈생성호출키값 = 함수 or 값;
* 파일에서 

### module 가져오기
[var or const] 내부사용변수 = require('경로/파일명');
* 파일명의 확장자는 붙여도 안붙여도 동작하며 경로는 내장 모듈을 제외하고 적어주어야 한다.

### module 에서 모듈 호출시 주의점
호출된곳에서 사용되지 않고 상위에서 사용시 함수를 호출하지 말고 할당만 해주어야 한다.
```
  const sub001 = require('./sub001.js');
  var tmp =  sub001.function; 
```

