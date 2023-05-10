## CSS Style Guide

스타일 가이드의 대부분은 [NHN Coding Convention](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)을 따릅니다.

- **font** : 특정 브라우저에서 폰트를 올바르게 출력하지 못하는 경우를 대비해 한글, 영문 폰트를 모두 선언합니다.
	```css
	font-family:'돋움',dotum
	```
- **z-index** : 속성 값의 범위는 최소 10, 최고 1000이며 10단위로 증감합니다.
- 초기파일 : 
- 공백을 최소화하고 가독성을 위한 줄바꿈을 하지않습니다.
- 선언 순서를 지킵니다.
  - 규칙 : [****Ordering rules****](https://www.notion.so/Ordering-rules-a18b94c052b145bfae260e9d8df0f52b)

<br>

## React Style Guide

스타일 가이드의 대부분은 [Airbnb React/JSX](https://airbnb.io/javascript/react/) 스타일 가이드를 따릅니다.

### 네이밍
- **Filename**: Component 파일명으로 PascalCase를 사용하고 Non-component 파일명은 camelCase를 사용합니다.
	```js
	// bad 👎🏻
	import Footer from './Footer/Footer';
	import Footer from './Footer/index';

	// good 👍🏻
	import Footer from './Footer';
	```

	```js
	// good 👍🏻
	fetchApi.js
	utilityFile.js
	cookieHelperjs
	```

- **Reference Name**: Component 는 PascalCase를 사용하고 해당 인스턴스에는 camelCase를 사용합니다.
	```js
	// bad 👎🏻
	import reservationCard from './ReservationCard';
	const ReservationItem = <ReservationCard />;

	// good 👍🏻
	import ReservationCard from './ReservationCard';
	const reservationItem = <ReservationCard />;
	```

- **Props Name**: DOM 구성 요소를 prop 이름으로 사용하지 않습니다.
	```js
	// bad 👎🏻
	<MyComponent style="fancy" />
	<MyComponent className="fancy" />

	// good 👍🏻
	<MyComponent variant="fancy" />
	```

- **Props Name**: 항상 camelCase를 사용하고 prop 값이 React 구성 요소인 경우 PascalCase를 사용한다.
	```js
	// bad 👎🏻
	<Foo
		UserName="hello"
		phone_number={12345678}
	/>

	// good 👍🏻
	<Foo
		userName="hello"
		phoneNumber={12345678}
		Component={SomeComponent}
	/>
	```
- inline style 은 camelCase를 사용합니다.
	```js
	<div style={{ fontSize: '1rem', fontWeight: '700' }}></div>
	```


### JSX 구문

- 다음 정렬 스타일을 적용합니다.
	```js
	// bad 👎🏻
	<Foo superLongParam="bar"
	     anotherSuperLongParam="baz" />

	// good 👍🏻
	<Foo
	  superLongParam="bar"
	  anotherSuperLongParam="baz"
	/>
	```

- 속성에는 항상 큰따옴표(`"`)를 사용하고 다른 모든 JS에는 작은따옴표(`'`)를 사용합니다.
	```js
	// bad 👎🏻
	<Foo bar='bar' />

	// good 👍🏻
	<Foo bar="bar" />

	// bad 👎🏻
	<Foo style={{ left: "20px" }} />

	// good 👍🏻
	<Foo style={{ left: '20px' }} />
	```



### 태그

- 자동으로 닫히는 태그에는 항상 하나의 공백을 포함합니다.
	```js
	// bad 👎🏻
	<Foo/>
	// bad 👎🏻
	<Foo
	/>

	// good 👍🏻
	<Foo />
	```

- JSX 중괄호를 공백으로 채우지 않습니다.
	```js
	// bad 👎🏻
	<Foo bar={ baz } />

	// good 👍🏻
	<Foo bar={baz} />
	```

- JSX 태그는 항상 괄호로 묶여야 합니다.
	```js
	// good 👍🏻
	render() {
		return (
			<MyComponent variant="long body" foo="bar">
				<MyChild />
			</MyComponent>
		);
	}
	```

- `<img/>` 태그를 사용할 때는 `alt` 가 항상 뒤에 따라오며 “image”, “photo”, “picture” 과 같은 단어는 생략합니다.
	```js
	// bad 👎🏻
	<img src="hello.jpg" />

	// good 👍🏻
	<img src="hello.jpg" alt="Me waving hello" />

	// good 👍🏻
	<img src="hello.jpg" alt="" />
	```

- 자식이 없는 태그는 항상 자동으로 닫힙니다.
	```js
	// bad 👎🏻
	<Foo variant="stuff"></Foo>

	// good 👍🏻
	<Foo variant="stuff" />
	```

- 구성 요소에 여러 줄 속성이 있는 경우 새 줄에서 해당 태그를 닫습니다.
	```js
	// bad 👎🏻
	<Foo
		bar="bar"
		baz="baz" />

	// good 👍🏻
	<Foo
		bar="bar"
		baz="baz"
	/>
	```

- 배열의 인덱스를 `key`로 사용하지않고 `id`를 사용합니다.
	```js
	// bad 👎🏻
	{todos.map((todo, index) =>
		<Todo
			{...todo}
			key={index}
		/>
	)}

	// good 👍🏻
	{todos.map(todo => (
		<Todo
			{...todo}
			key={todo.id}
		/>
	))}
	```


### import 순서
- builtin - external - internal 순으로 `import`문을 분리합니다.

	```js
	import React from 'react';

	import { PropTypes } from 'prop-types';
	import styled from 'styled-components/native';

	import ErrorImg from '../../assets/images/error.png';
	import colors from '../../styles/colors';
	```


## Architecture & Clean code
- 유틸리티 파일을 만들어서 중복을 피합니다.
- 하나의 파일에 하나의 리액트 컴포넌트를 생성합니다.
- 커밋 전 주석 처리된 코드와 필요없는 주석은 삭제합니다.
- 한 화면에 보이지 않는 함수는 더 작은 단위로 분리합니다.
- 구조 분해 할당을 활용합니다.
- `null` 또는 `undefined` 값을 체크할땐 [Optional Chaining](https://www.jondjones.com/frontend/javascript/js-tips/how-to-enable-optional-chaining-within-your-javascript-project/)을 활용합니다.