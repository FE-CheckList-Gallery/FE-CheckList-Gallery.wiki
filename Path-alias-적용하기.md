## 개요
> `vite`로 구축한 리액트 프로젝트에 `Path alias` 적용하기


❓ **path alias**: 자신이 원하는 경로에 별칭을 정해두는 것.

## 발단
현재 FE-CheckList-Gallery에서 모듈을 import하는 방식을 살펴보자.
``` js
import styled from 'styled-components';
import IconW from '../../images/GithubIconWhite.png';
import PublishBtn from '../common/PublishBtn';

const GithubButton = styled.a`
  display: flex;
  align-items: center;
```
``` js
import React, { useState, useEffect } from 'react';
import { useSearchParams } from 'react-router-dom';
import { ICategoryProps } from '../../types/interface';
import { postApi, categoryApi } from '../../lib/api';
import TagList from './TagList';
import Tags from './Tags';

interface TagProps extends ICategoryProps {
  selected: boolean;
}
```

현재 파일로부터 원하는 모듈을 찾기위해 `../../`가 앞에 붙는다.

이거.. 저만 거슬리나요? 🤣

## Requirements
아래 3개 package들을 설치 해줍니다.
- @rollup/plugin-alias
- @types/node
- path

## Configuration
1. `tsconfig.json` 설정: `@types/node`패키지로부터 node 타입을 쓸 수 있게한다.
`__dirname`을 사용할 때 필요하다.
```json
"compilerOptions": {
  ...
  "types": [
    ...
    "node"
  ]
}
```

2. `vite.config.ts` 설정

``` ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import alias from '@rollup/plugin-alias';
import { resolve } from 'path';

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    alias(),
    react(),
  ],
  resolve: {
    alias: {
      '@': resolve(__dirname, './src'),
      '@components': resolve(__dirname, './src/components'),
      '@images': resolve(__dirname, './src/images'),
      '@lib': resolve(__dirname, './src/lib'),
      '@styles': resolve(__dirname, './src/styles'),
      '@types': resolve(__dirname, './src/types'),
    },
  },
});
```

## 적용
아래와 같은 식으로 import 구문을 수정하면 된다.

<img width="600" alt="glitch-source" src="https://user-images.githubusercontent.com/27720475/175769916-38a92d86-dce0-4d6b-98ad-0475e52f4927.png">

`../../`와 비교하면 가독성이 좋아졌다.