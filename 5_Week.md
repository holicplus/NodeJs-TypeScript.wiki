### Interface
구조화 하여 코드의 공통화를 통한 소스의 양을 줄이고 인자등의 제약을 줄수있는 구조
***


예제 1번 ([interface001.ts](www.naver.com))
```
function printLabel(labelledObj: { label: string }) {
    console.log(labelledObj.label);
}

let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);
```
결과
```
week05>tsc interface001.ts
week05>node interface001.js
Size 10 Object
```
예제 2번 ([interface002.ts](www.naver.com))
```
interface LabelledValue {
    label: string;
}

function printLabel(labelledObj: LabelledValue) {
    console.log(labelledObj.label);
}

let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);
```
결과
```
week05>tsc interface002.ts
week05>node interface002.js
Size 10 Object
```
예제 3번 ([interface003.ts](www.naver.com))
```
interface SquareConfig {
    color?: string;
    width?: number;
}

function createSquare(config: SquareConfig): {color: string; area: number} {
    let newSquare = {color: "white", area: 100};
	console.log(config.color + '<<<< true');
    if (config.color) {
        newSquare.color = config.color;
		console.log(config.color);
    }
	console.log(config.width + '<<<< false');
    if (config.width) {
        newSquare.area = config.width * config.width;
		console.log(config.width + ' * ' +config.width + '=' + config.width * config.width);
    }
	console.log(newSquare);
    return newSquare;
}

let mySquare = createSquare({color: "black"});
```
결과
```
week05>tsc interface003
week05>node interface003.js
black<<<< true
black
undefined<<<< false
{ color: 'black', area: 100 }
```
? 속성을 삽일시 선택적 속성으로 되는데 오류시 상세 설명이 나온다
***
예제 4번 ([interface004.ts](www.naver.com))
```
interface SquareConfig {
    color?: string;
    width?: number;
}

function createSquare(config: SquareConfig): { color: string; area: number } {
    let newSquare = {color: "white", area: 100};
    if (config.color) {
        // Error: Property 'clor' does not exist on type 'SquareConfig'
        newSquare.color = config.clor;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
}

let mySquare = createSquare({color: "black"});
```
결과
```
week05>tsc interface004
interface004.ts(10,34): error TS2339: Property 'clor' does not exist on type 'Sq
uareConfig'.
```
예제 5번 ([interface005.ts](www.naver.com))
```
interface SquareConfig {
    color: string;
    width: number;
}

function createSquare(config: SquareConfig): { color: string; area: number } {
    let newSquare = {color: "white", area: 100};
    if (config.color) {
        // Error: Property 'clor' does not exist on type 'SquareConfig'
        newSquare.color = config.clor;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
}

let mySquare = createSquare({color: "black"});
```
결과
```
week05>tsc interface005
interface005.ts(10,34): error TS2339: Property 'clor' does not exist on type 'SquareConfig'.
interface005.ts(18,29): error TS2345: Argument of type '{ color: string; }' is not assignable to parameter of type 'SquareConfig'. Property 'width' is missing in type '{ color: string; }'.
```

###Generics
Generics는 함수에서 받는 인자값의 타입을 지정하여 맞지 않는 타입으로 인하여 나올수있는 오류를 줄여주는 역할 및 필터의 역할을 가진다.
T 는 Type , E 는 Element의 약자이다.
```
function identity<T>(arg: T): T {
    return arg;
}
```
위의 코드는 아래의 코드와 같다
```
let output = identity<string>("myString");
```
배열과 함께 쓰기
```
function loggingIdentity<T>(arg: T[]): T[] {
    console.log(arg.length);
    return arg;
}

function loggingIdentity<T>(arg: Array<T>): Array<T> {
    console.log(arg.length);
    return arg;
}

```
함수와 함께 사용
```
function identity<T>(arg: T): T {
    return arg;
}

let myIdentity: <T>(arg: T) => T = identity;
```
위 인터페이스를 리터럴로 사용할 수 있다.
```
function identity<T>(arg: T): T {
    return arg;
}

let myIdentity: {<T>(arg: T): T} = identity;
```

### Generic Constraints
인자의 경우 어떤 데이터인지 알수가 없어서 오류가 발생할수있다
```
function loggingIdentity<T>(arg: T): T {
    console.log(arg.length);  // Error: T doesn't have .length
    return arg;
}
```
extends를 이용하여 해당하는 인자가 어떤 아이인지 명시하면 오류를 제어 할수있다.

```
interface Lengthwise {
    length: number;
}

function loggingIdentity<T extends Lengthwise>(arg: T): T {
    console.log(arg.length);  // Now we know it has a .length property, so no more error
    return arg;
}
```
하지만 기존의 데이터만 넘기는것은 동작 하지 않으며
```
loggingIdentity(3);  // Error, number doesn't have a .length property
```
필수속성을 넣어줘야 가능하다.

```
loggingIdentity({length: 10, value: 3});
```
### Enums
이름 있는 상수들을 정의 할수있다.

```
enum Direction {
    Up = 1,
    Down,
    Left,
    Right
}
```