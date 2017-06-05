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

### 실습
* [main001.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week02/main001.js)
```
const sub001 = require("./sub001.js");
const sub002 = require("./sub002");

console.log("My name is " + sub001.value001 + " !!!");
sub001.function001();

//함수이기에 호출
sub002.function002();
sub002.function003();

```
* [sub001.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week02/sub001.js)
```
module.exports.value001 = "jw";

module.exports.function001 = function () {
	
	console.log("sub001`s function!!");
};
```
* [sub002.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week02/sub002.js)
```
var sub003 = require("./sub003");

//sub003.funtion003 함수이지만 상위에서 사용시 ()를 빼준다 
//그렇지 않으면 로딩중에 실행되어 undefined로 할당된다.
module.exports.function002 = sub003.function004;

module.exports.function003 = function () {
		console.log("sub002`s function!!");
};
```
* [sub003.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week02/sub003.js)
```
module.exports.function004 = function () {
	
	console.log("sub003`s function!!");
};
```
* 실행
```
 node main001
My name is jw !!!
sub001`s function!!
sub003`s function!!
sub002`s function!!
```