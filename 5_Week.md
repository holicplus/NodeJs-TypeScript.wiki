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
