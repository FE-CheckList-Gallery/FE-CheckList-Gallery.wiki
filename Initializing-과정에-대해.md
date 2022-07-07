본 문서는 프로젝트를 생성하고, 기본적인 툴 세팅 과정에 대해 설명합니다.


# Vite create
<img src='https://user-images.githubusercontent.com/50083131/173065062-011d2236-f321-4a4d-96c0-e2bd9ff19d08.png' height=200px width=200px/>

**Vite(빗)을 이용해 프로젝트 빌딩**을 하였습니다. <br>
Vite은 최근 Create-React-App을 사용했을 때 기본으로 구성되어있는 **Webpack의 대항마로 여겨지는 차세대 자바스크립트 번들러**입니다. <br>
특별한 철학이 있어서라기 보다는 Webpack에 비해 얼마나 빠른지 체감해보고자 하는 의미가 컸습니다.<br>

다음 명령어를 통해 프로젝트 생성이 가능합니다.<br>
React + TS 템플릿을 선택했습니다.<br>
<br>
```bash
$ npm create vite@latest [폴더명]
```
<br><br>
# Eslint

Eslint를 설치합니다.
<br>
```bash
$ npm i -g eslint
```
<br>
프로젝트 폴더에 들어간 뒤 터미널 환경에서 eslint 명령어를 사용할 수 있습니다.
<br>

```bash
$ eslint --init
```
<br>
명령어를 실행하면 몇 가지 설문조사를 거쳐 사용자에게 맞는 플러그인을 세팅해줍니다.

본 프로젝트에서는 다음과 같은 설정을 해주었습니다.

- Airbnb
- Browser, Node
- Typescript
<br>
이 작업이 끝나고 나면 프로젝트의 lint 오류가 나는 부분을 전역적으로 수정해 줄 필요가 있습니다.<br>
<br>

**package.json**
```json
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint --fix \"**/*.{js,jsx,ts,tsx}\""
  },
```
<br>
이제부턴 다음 명령어를 통해 전역적으로 eslint의 autofix를 사용해볼 수 있습니다.<br>
또한 VSC상에서 파일 세이브 액션에 따라 autofix를 이용해보고 싶다면

[save액션에 autofix를 적용](https://minemanemo.tistory.com/98)해볼 수 있습니다.

```bash
npm run lint
```

그 외에 자잘한 오류들을 잘 정리해놓은 [블로그](https://velog.io/@he0_077/React-Typescript-eslint-prettier-%EC%84%A4%EC%A0%95)의 5번 항목을 참고해 나머지 오류를 해결하였습니다. <br><br>
해결한 오류 목록

💣 problem : 'react/jsx-filename-extension' / JSX not allowed in files with extension '.tsx'<br>
💡 solution : "react/jsx-filename-extension":["warn",{"extensions":[".tsx"]} ] 룰 추가<br>
<br>
💣 problem : 'import/no-unresolved' / Unable to resolve path to module './App'<br>
💡 solution : eslint-import-resolver-typescript 패키지 설치 후 "settings":{"import/resolver":{"typescript":{}}} 추가<br>
<br>
💣 problem : 'import/extensions' / Missing file extension 'tsx' from './App'<br>
💡 solution : 
  "import/extensions":[
        "error",
        "ignorePackages",
        {
          "ts":"never",
          "tsx":"never"
        }
    ]
룰 추가.

<br><br>
# styled-component
<img src='https://user-images.githubusercontent.com/50083131/173188591-14b4fe15-fa97-43be-8c1a-f2045b2b26bd.png' height=200px width=200px/>
<br><br>
Typescript 환경에서 Styled-component를 사용하려면 다음 명령어를 통해 두 패키지를 설치합니다.
<br><br>

```bash
$ npm i styled-components && npm i -D @types/styled-components
```
<br>
설치되었다면 src 폴더에 styled-component 세팅을 위한 styles폴더를 만듭니다.<br>
styles 폴더에는 세 가지 파일을 만듭니다. 또한 기본 세팅 되어있는 css를 모두 걷어내 주었습니다.

```bash
── src
   ├── global-style.ts (css reset 등 전역 스타일 설정)
   ├── styled.d.ts (theme.ts에 생성되는 테마 object type 정의)
   └── theme.ts (전역으로 제공하는 palette, device size 등 정의)
``` 
global-style.ts 파일에 css reset을 넣어주기 위해. [에릭 마이어의 css reset](https://meyerweb.com/eric/tools/css/reset/)을 넣어주는 styled-reset 라이브러리를 설치했습니다.
<br><br>

```bash
npm i styled-reset
```
<br>
이렇게 세팅된 세 파일의 코드 초기상태는 다음과 같습니다.
<br><br>

**global-style.ts**
```typescript
import { createGlobalStyle } from 'styled-components';
import { reset } from 'styled-reset';

export const GlobalStyle = createGlobalStyle`
  ${reset};
  html, body{
  }

`;
```
**styled.d.ts**
```typescript
import 'styled-components';

declare module 'styled-components'{
    export interface DefaultTheme {
        palette:{

        }
    }
}
`;
```

**theme.ts**
```typescript
import { DefaultTheme } from 'styled-components';

export const theme:DefaultTheme = {
  palette: {

  },

};
```
