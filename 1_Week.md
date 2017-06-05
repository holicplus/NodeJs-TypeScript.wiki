### Node.js ([ppt](http://prezi.com/109rxka2aeo1/?utm_campaign=share&utm_medium=copy&rc=ex0share))

### Node.js란?
![라이언달](https://lh4.googleusercontent.com/5cihIsJGmd5Q4t5HW-5AC-hEpEf7XknEicDcYrhKi7Q9k_-tCDdtTRhZY3F15dKNbRUqNUNZ003qMfSLGFI8ePgF9t3U9jaevazFJpJ9hNjKrY9rPTw)
- Node.js를 개발한 2009년 라이언달(RyanDahl)이 공개할때 명명하길
 JavaScript runtime Built on Chrome`s V8 Engine 즉, 크롬의 V8 엔진을 내장하고 있는 자바스크립트 실행기
 
###  기존의 JavaScript는?
- Browser에 사용되는 Browser Engine을 이용하기 편하도록 만드어진 언어 Browser마다 Engine의 종류가 다양했기 때문에..
똑같은 JavaScript를 이용하여 생성을 하였음에도 Browser마다 다르게 표현되었다.

- Google에서 V8이라는 Browser Engine을 개발하여 소스를 공개한 이후 Node.js를 개발할수있는 시점이 됨

### Node.js의 아키텍쳐
![node arc](https://1.bp.blogspot.com/-99jsx43rgKE/VvMsDUDu6LI/AAAAAAAAAKA/LYm_ON57S6A_HYkRjff68mKnbKP8ab_eg/s1600/node_arquitectura.PNG)
 Libuv(IOCP) + V8(JIT) 
- IOCP (**IO C**ompletion ****P****ort): Non Blocking 이며, 비동기적으로 IO를 처리하는 기법인 Overlapped IO를 바탕으로 구현한 방법
- JIT(**J**ust-**I**n-**T**ime compilation): 동적 번역(dynamic translation)은 프로그램을 실제 실행하는 시점에 기계어로 번역하는 컴파일 기법

### 동기와 비동기
- 동  기: 다수의 요청이 올때 순차적으로 요청에 따른 응답이후 다음 요청을 처리하는 방식
- 비동기: 다수의 요청이 올때 모든 요청 후 완료 되었다는 이벤트가 발생시 응답을 하는 방식
```
 ex) 과일 5분/ 나물 7분 / 어전 9분 / 한과 6분 걸리는 작업을 실행시
동기의 경우 순차적으로 구매하기 때문에 5 + 7 + 9 + 6 = 27분 시간소요
비동기의 경우 우선 주문을 후 대기하다가 응답오는 순서대로 받기 때문에 약 9분정도의 시간이 소모됨
```
### Node.js의 특징 및 장점
1. single Thread    (CPU를 적게 소모한다)
2. V8 엔진의 사용   (V8의 성능 향상은 곧 Node.Js의 성능향상)
3. Event Loop 기반의 비동기 I/O  (속도가 빠르다)
4. CommonJs 사용 (학습하는 비용이 적게든다)
5. 오픈소스기반의 확장성

### Node.js의 단점
1. 코드작성의 불편함:
2. 스케일업에 성능향상의 제한적 
* 스케일업(scale-up)[CPU나 Memory를 더 좋은 장비로 교체하여 성능향상]  
* 스케일아웃(scale-out)[서버의 갯수를 늘려서 성능 향상]
3. 오류시 서비스의 종료: 싱글스레드기 때문에 에외처리 밖의 오류시 서비스가 종료

### REPL
* R : Read
* E : Evaluate
* P : Print
* L : Loop
* Node.Js 설치후 ([window Node.js설치](https://docs.google.com/document/d/10qCymH-xdIJrCQ2dmK4X_v7OAmZPnGHLk4HLHnivKig/edit)) window는 cmd에서 MAC은 터미널에서 node 입력시 REPL모드로 진입
* JavaScript의 문법을 따르지만 **JavaScript의 최상위 객체는 window / Node.js의 최상위 객체는 grobal**이다.
### REPL 기본문법
```
ctrl + C : REPL 확인후 종료 (2번 실행시 REPL 모드 종료)
ctrl + D : REPL 종료 
__dirname: 실행하는 js 파일의 경로 (name의 n은 소문자 주의)
__filename: 실행하는 js 파일의 경로와 파일명 (name의 n은 소문자 주의)
_ : 최근에 연산 변수값
`` : 동적인 변수값을 사용시 사용
var name = 'win';
`${name}`
```
### 실습

```
I:\>node
> var a = 3;
undefined
> var b =5;
undefined
> var c = a + b;
undefined
> console.log(c);
8
undefined
> var d = _;
undefined
> console.log(d);
undefined
```
파일([repl.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week01/repl.js))
```
I:\nodeExam>node repl.js
__dirname  >>> I:\nodeExam
__filename >>> I:\nodeExam\repl.js

```
