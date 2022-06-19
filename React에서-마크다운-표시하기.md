## 개요

description field를 생성하다 문득 description은 마크다운 형태로 뷰잉을 해주면 좋겠다는 생각을 하여 진행해보았습니다.

재사용성을 고려하여 '마크다운 뷰어'로서만 기능할 수 있도록 lib폴더에 Markdown.tsx파일로 작성했습니다.

## Toast UI Editor

상상한 라이브러리는 모두 갖춘 노드이므로 대충 react markdown이라 검색하면 여러 패키지가 나오는데<br>
의외로 설정하는법을 공부해야할 거 같은 react-markdown 패키지 보단 바로 써먹을 수 있는 Toast UI의 에디터를 사용하기로 했습니다.<br>

```bash $ npm install @toast-ui/editor```
```bash $ npm install @toast-ui/react-editor```

다음 두가지 패키지 설치만으로 간단하게 사용할 수 있습니다.<br>
어려운 설정 없이도 꽤나 깔끔한 UI를 완성했습니다.
```
import React, { forwardRef } from 'react';
import { Editor, Viewer } from '@toast-ui/react-editor';
import '@toast-ui/editor/dist/toastui-editor.css';

interface ViewerProps{
  text:string,
}

export const MarkdownEditor = forwardRef((props, ref) => (
  <Editor ref={ref} />
));

export function MarkdownViewer({ text }:ViewerProps) {
  return (
    <Viewer initialValue={text} />
  );
}

```

## forwardRef
<br>
코드에서 그나마 눈에 띄는 부분은 일반적인 컴포넌트 함수선언이 아닌 forwardRef를 통해 컴포넌트를 생성하고 있다는 점입니다.<br>
<br>

> forwardRef는 부모 컴포넌트에서 자식컴포넌트의 ref를 직접 참조하고 싶을 때 사용합니다. <br>

해당 에디터는 ref내부 함수를 통해 string데이터를 받기때문에<br> 
라이브러리를 직접 import하지 않고, 별도의 파일로 분리하여 설정해놓고 사용하기 위해서는 forwardRef가 필요했습니다.
<br><br>
상위컴포넌트에서는 다음과 같이 마크다운 string데이터를 받아올 수 있습니다.<br>
본 프로젝트에서는 publish페이지의 submit이벤트 발생 시 실행됩니다.

```typescript
Ref.current.getInstance().getMarkdown();
```