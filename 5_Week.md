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