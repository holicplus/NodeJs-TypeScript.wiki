# Typescript의 타입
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
[nomalJS001](11)

var testArr = [1,'a', true];

for (var a in testArr) {
    console.log(testArr[a]);
}
```
결과
```
week04> tsc nomalJS001.ts
week04> node nomalJS001.js
1
a
true
```
그러나 typescript로 진행시 명시된 타입과 다르면 안된다.

```
ex02)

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
ex03)[ts002](ss)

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
