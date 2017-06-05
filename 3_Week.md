### Typescript 란
MS사에서 만들어서 공개한 Javascript에 객체지향의 의미를 부여하여 확장하여 언어

### Typescript 장점
* 모든 브라우져의 호환성
* 모든 OS의 호환성
* 다양한 언어의 지원 (angularjs)
* 다양한 Editor들의 지원

### 변환되는 과정이 있는데 왜 굳이 Typescript를 사용할까?
* 순수 Javascript 사용의 어려움
* ECMAScript 버전에 따른 이슈 보안
* 자동 타입 변화에 따른 오류 코드의 발생 우려 저하

### Typescript 설치
우리는 Node.js를 사용하기 때문에 npm을 사용한다.
```
 npm install -g typescript
```





### Typescript 파일 변환
* 파일작성 ([typescrit001.js](https://github.com/holicplus/NodeJs-TypeScript/blob/master/week03/typescript001.ts))
```
  function f() {
    var message = "Hello, world!";

    console.log(message);
}
f();

```
* 변환
```

 tsc typescript001.ts
 
```
* 실행
```

 node typescript001
 Hello, world!
```


