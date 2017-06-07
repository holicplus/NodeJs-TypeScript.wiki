# Typescript의 타입
* let
기존에 Javascript는 var 변수 하나만 존재 하였지만 ES6 (ECMAScript 6)에 오면서 기존의 장점이자 단점을 보완하고자 나온 변수타입
var의 경우 중첩 선언으로 재선언될수도 있지만 let은 그렇지 않다.
```
var aaa = 123;
var aaa = 456

console.log(aaa);
456
```

```
> let aaa = 123;
> let aaa = 456;
TypeError: Identifier 'aaa' has already been declared
```

```
var tmp = 'jw1';
console.log(tmp); // jw1
 
if (true) {
  var tmp = 'jw2';
  console.log(tmp); // jw2
}
 
console.log(tmp); // jw2
```
```
let tmp = 'jw1';
console.log(tmp); // jw1
 
if (true) {
  let tmp = 'jw2';
  console.log(tmp) // jw2
}
 
console.log(tmp); // jw1
```
원래 Javascript는 2번 파싱단계를 거쳐서 데이터가 선언되는데 let의 경우 실행단계에서 선언이 된다.
```
let tmp = 'jw1';
console.log(tmp); // jw1
 
if (true) {
  console.log(tmp) // jw1
  tmp = 'jw2';
  console.log(tmp) // jw2
}
 
console.log(tmp); // jw2
```

```
let tmp = 'jw1';
console.log(tmp); // jw1
 
if (true) {
  console.log(tmp);
  // Uncaught ReferenceError: tmp is not defined
 
  let tmp = 'jw2';
}
 
console.log(tmp);
```
Javascript는 원시 데이터 타입으로 숫자, 문자, Boolean, Null, undefined를 가진다.
* 원시데이터 타입: 숫자, 문자, Boolean, Null, undefined
* 객체: 배열
* 함수
* 기타: 날짜, 정규식 등

Typescript는 Boolean, Number, String, Array, Tuple, Enum, Any, void, Null, undefined, Never 가 있다.
* Boolean: True, false로 구성된 논리형값
```
let isDone: boolean = false;
```
* Number: 숫자, Infinity, NaN, 숫자 (양수, 음수, 소수)
```
let decimal: number = 6;
let hex: number = 0xf00d;
let binary: number = 0b1010;
let octal: number = 0o744;
```
* String: 문자
```
let color: string = "blue";
color = 'red';

let fullName: string = `Bob Bobbington`;
let age: number = 37;
let sentence: string = `Hello, my name is ${ fullName }.

I'll be ${ age + 1 } years old next month.`;

```
* Array: 배열 
```
let list: number[] = [1, 2, 3];
let list: Array<number> = [1, 2, 3];
```
기존의 배열의 경우 타입이 정해지지 않아서 아무런 데이터나 입력이 가능했다.
```
ex1)
```
[nomalJS001.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/nomalJS001.js)

```
var testArr = [1,'a', true];

for (var a in testArr) {
    console.log(testArr[a]);
}
```
결과
```
week04> node nomalJS001.js
1
a
true
```
그러나 typescript로 진행시 명시된 타입과 다르면 안된다.

```
ex02)
```
[ts001.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts001.ts)
```
let list: Array<number> = [4, '2', 7];

for(var a in list){
  console.log(list[a]);
}
```
결과
```
week04> tsc ts001.ts
ts001.ts(1,5): error TS2322: Type '(string | number)[]' is not assignable to typ
e 'number[]'.
  Type 'string | number' is not assignable to type 'number'.
    Type 'string' is not assignable to type 'number'.
```
배열의 추가때도 타입이 일치해야 한다.

```
ex03)
```
[ts002.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts002.ts)
```

let list: Array<number> = [4, 2, 7];

list.push(5);

for(var a in list){
  console.log(list[a]);
}

```
결과
```
week04>tsc ts002.ts
week04>node ts002.js
4
2
7
7
```

```
ex4)
```
[ts003.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts003.ts)
```

let list: Array<number> = [4, 2, 7];

list.push('5');

for(var a in list){
  console.log(list[a]);
}
```
실행
```
week04>tsc ts003.ts
ts003.ts(3,11): error TS2345: Argument of type '"5"' is not assignable to parame
ter of type 'number'.
```

* Tuple
배열에서 하나의 타입으로 통일되는 문제점을 보완하기 위해 나온 배열의 형태
```
ex5)
```
[ts004.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts004.ts)
```


let x: [string, number];
x = ["hello", 10];
for(var a in x){
  console.log(x[a]);
}
```
결과
```
week04>tsc ts004.ts
week04>node ts004.js
hello
10
```
```
ex6)
```
[ts005.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts005.ts)
```

let x: [string, number];
x = ["hello", 10];
for(var a in x){
  console.log(x[a]);
}
```
결과
```
week04>tsc ts005.ts
ts005.ts(2,1): error TS2322: Type '[number, string]' is not assignable to type '
[string, number]'.
  Type 'number' is not assignable to type 'string'.
```
* Enum
데이터를 열거형으로 사용하기위해 사용되는 데이터의 형태
```
ex7)
```
[ts006.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts006.ts)
```


enum Color {Red, Green, Blue}
let c: Color = Color.Green;
console.log(Color[c]);
```
실행
```
week04>tsc ts006.ts
week04>node ts006.js
Green
```
또한 enum의 경우 index값을 지정해줄수있다.
```
ex8)
```
[ts007.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts007.ts)
```

enum Color {Red = 1, Green = 2, Blue = 4}

console.log(Color[2]);

```
실행 
```
week04>tsc ts007.ts
week04>node ts007.js
Green
```
enum 값을 인덱스로도 지정 가능하다. 
```
ex9)
```
[ts008.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts008.ts)
```

enum Human {Man = 4 , Woman = 0 , Gender  = Man | Woman, g = "2212312".length}

console.log(Human[4]);  // Gender
```
실행
```
week04>tsc ts008.ts
week04>node ts008.js

Gender
```


* any
어떤 타입인지 모를때 모든 타입이 할당할수있다 Object 타입인듯 하지만 차이점이 있다 해당 내용은 다음시간에..
```
ex10)
```
[ts009.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts009.ts)
```

let a: any = 4;
let b = a;
console.log(b);

a= "5";
b = a;
console.log(b);

a = true;
b = a;
console.log(b);
```
결과
```
week04>tsc ts009.ts
week04>node ts009.js
4
5
true
```
```
ex11)
```
[ts011.ts](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week04/ts011.ts)
```

let list: any[] = [1, true, "free"];

console.log(list[1]);

list[1] = 100;

console.log(list[1]);

```
실행
```
week04>tsc ts010.ts
week04>node ts010.js
true
100
```
