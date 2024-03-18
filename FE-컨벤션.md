<br />

## FE 컨벤션

`HobbyTrip` JavaScript Style Guide는 [Airbnb JavaScrpit Style Guide](https://github.com/airbnb/javascript#airbnb-javascript-style-guide-)를 기준으로 작성되었습니다.

Airbnb JavaScrpit Style Guide와 다른 부분, 추가적인 부분을 아래 명시합니다.
새로 추가된 부분은 ✨를 표기하였습니다.

***
<br />

## ✨변수
- Boolean 타입 변수는 is 과 같은 prefix를 붙인다.

```jsx
// bad
const open = true;
// good
const isLoading = true;

```

- 라우터 (페이지 이동) 함수 한정으로 to, with, from 과 같은 단어를 사용해서 네이밍한다.

```jsx
// bad
const routeMyPage = () => {};

// good
const goToMyPage = () => {};

```

- 함수 이름은 동사로 시작해야 한다.

```jsx
// bad
const settingName = () => {};

// good
const setName = () => {};
```
<br />

## ✨컴포넌트

- 컴포넌트는 화살표 함수로 작성하고 `export default`로 내보낸다

```jsx
const Example = () => {};

export default Example;
```
<br />
## ✨**파일 네이밍**

- 리액트 컴포넌트를 정의한 파일은 파스칼 케이스로 적는다.

```jsx
// file name
LogComponent.jsx
```

- 리액트 컴포넌트는 .jsx로 컴포넌트가 아닌 것들은 .js로 정의한다.

```jsx
// file name
useLog.ts
```
<br />
## ✨Style

- CSS는 CSS.module을 사용하여 모듈화 한다.
- 공통으로 사용하는 Color 와 Font 는 변수로 만들어 사용한다.

```jsx
// bad
border : solid 2px #000000

// good
border : solid 2px var(--color-example)
```
<br />
## ✨Iteration

- `for-in`이나 `for-of`같은 루프 대신 자바스크립트의 고차함수를 사용

```jsx
// bad
let cnt = 0;
for (let i of numbers) {
  cnt += i;
}
cnt === 15;

// good
let cnt = 0;
numbers.forEach((i) => {
  sum += i;
});
sum === 15;

// best (use the functional force)
const cnt = numbers.reduce((total, i) => total + i, 0);
cnt === 15;
```