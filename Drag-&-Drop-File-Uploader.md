## 개요

Drag & Drop 방식으로 file uploader를 구현한 방법을 다룹니다.

lib/FileUpload.tsx에 작성되어있습니다.

다음 게시글을 많이 참고하였습니다.

[React에서 Drag & Drop을 이용한 파일 업로드 하기 📃](https://velog.io/@yiyb0603/React%EC%97%90%EC%84%9C-%EB%93%9C%EB%9E%98%EA%B7%B8-%EC%95%A4-%EB%93%9C%EB%A1%AD%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%8C%8C%EC%9D%BC-%EC%97%85%EB%A1%9C%EB%93%9C-%ED%95%98%EA%B8%B0)

## input태그 설정

드래그앤 드롭을 구현하는데 핵심이되는 점은 input을 display하지 않고, 다른 dom을 조작하여 input에 이벤트를 발생시키는 것입니다.<br>
여기서는 label태그와 내부의 div태그를 통해 드랍박스를 구성하고 있습니다.

```typescript
import React, { useState, useRef } from 'react';
import styled from 'styled-components';

const DragLabel = styled.label<{isDrag:boolean}>`
  width:100%;
  height:100%;
`;

export default function FileUpload({ name }:{name:string}) {
  const [isDragging, setIsDragging] = useState(false);
  const dragRef = useRef<HTMLLabelElement | null>(null);

  return (
    <DragLabel
      isDrag={isDragging}
      htmlFor="fileUpload"
      ref={dragRef}
    >
      <input
        type="file"
        id="fileUpload"
        style={{ display: 'none' }}
        name={name}
        multiple
      />
      <div>Drag & Drop a File Here</div>
    </DragLabel>
  );
}
```

## styling

반응형을 고려해서 설계했습니다. 특징적으로 크기에 따라 div내부의 text를 대체하기 원했는데, <br>
다음과 같은 꼼수로 text대체가 가능했습니다.
<br>

```typescript
@media screen and ${(props) => props.theme.devices.mobile}{
    height: 50%;
    & div{
      font-size: 0;
    }
    & div::before{
      font-size: 1rem;
      content: 'click or touch';
    }
  }
```

styling을 했더니 생산된 코드입니다.

```typescript
import React, { useState, useRef } from 'react';
import styled, { css } from 'styled-components';
import { darken } from 'polished';

const Container = styled.div<{isDrag:boolean}>`
  width:100%;
  height:100%;
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  // hover시 어두워지면서 포인터
   &:hover{
        background: ${(props) => darken(0.3, props.theme.palette.daydream)};
        cursor: pointer;
        transition: 0.3s linear;
      }

  //드래그 중일때 다른 색깔
   ${(props) => {
    const { africanviolet, daydream } = props.theme.palette;
    return props.isDrag ? css`
      background: ${darken(0.3, daydream)};
    `
      : css`
      background: linear-gradient(${africanviolet}, ${daydream});
    `;
  }}
  @media screen and ${(props) => props.theme.devices.mobile}{
    height: 50%;
  }
`;

const DragLabel = styled.label`
  width:80%;
  height:80%;
  & div {
    display: flex;
    justify-content: center;
    align-items: center;
    width:100%;
    height: 100%;
    border-radius: 10px;
    border: 2px dashed ${(props) => props.theme.palette.extrawhite};
    color: ${(props) => props.theme.palette.extrawhite};
  }
  & input{
    display:none;
  }

  // 모바일에서 문구 교체
  @media screen and ${(props) => props.theme.devices.mobile}{
    height: 50%;
    & div{
      font-size: 0;
    }
    & div::before{
      font-size: 1rem;
      content: 'click or touch';
    }
  }
`;

export default function FileUpload({ name, multiple }:{name:string, multiple:boolean}) {
  const [isDragging, setIsDragging] = useState(false); // 드래그 중 상태
  const dragRef = useRef<HTMLLabelElement | null>(null);// 드래그 dom
  const fileId = useRef<number>(0);

  return (
    <Container isDrag={isDragging}>
      <DragLabel
        htmlFor="fileUpload"
        ref={dragRef}
      >
        <input
          type="file"
          id="fileUpload"
          name={name}
          multiple={multiple}
        />
        <div>Drag & Drop a File Here</div>
      </DragLabel>
    </Container>
  );
}

```
<br><br>
## 이벤트 등록
<br>
form은 드래그 드롭 시 기본동작으로 새 탭에서 파일 정보를 불러오게 되어있습니다<br>
그러므로 input의 드래그 이벤트들을 관리하는 핸들러를 추가해줍니다.

```typescript
 // 드래그 시작
  const hadleDragEnter = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
  };
  // 드래그 커서 사라짐
  const hadleDragLeave = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(false);
  };
  // 드래그 중
  const hadleDragOver = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
    if (e.dataTransfer.files) {
      setIsDragging(true);
    }
  };
  // 드롭
  const hadleDragDrop = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(false);
    onUploadFile(e); // 드롭 시 업로드
  };
```
<br><br>
## 드롭 시 업로드 함수

앞 문단 맨 마지막에 있는 함수 onUploadFile을 구현합니다. 실제로는 드래그 드롭만 해도 업로드가 되지만<br>
무슨 파일이 업로드 되는지 사용자에게 보여지지 않기 때문에 이를 개선합니다. 상위 컴포넌트에서 넘어온 state배열에
파일정보를 저장합니다. 기본 input이 제공하는 기능이 시원치않기 때문에 useState를 통해 저장했다가
submit event 발생 시 직접 formData를 업데이트 하는 방식으로 사용합니다.

```
const onUploadFile = (e: React.ChangeEvent<HTMLInputElement> | any) => {
    e.preventDefault();
    let selectFiles: FileList;
    if (e.type === 'drop') {
    // 드래그 앤 드롭 했을때
      selectFiles = e.dataTransfer.files;
    } else {
    // "파일 첨부" 버튼을 눌러서 이미지를 선택했을 때
      selectFiles = e.target.files;
    }
    console.log(selectFiles)
    if (selectFiles.length) {
      if (multiple) {
        Object.keys(selectFiles).forEach((key, index) => {
          setFileState([...fileState, { id: fileId.current++, file: selectFiles.item(0) }]);
        });
      } else {
        setFileState([{ id: 0, file: selectFiles.item(0) }]);
      }
    }
  };
```
<br><br>
## 삭제 버튼 클릭 시 삭제함수
<br>
단순하게 삭제버튼을 누르면 state에서 필터링 됩니다.
```typescript
// 삭제 버튼 클릭 시 삭제
  const deletefileHandler = (e: MouseEventHandler<SVGSVGElement>, id:number) => {
    e.preventDefault();
    e.stopPropagation();
    setFileState(fileState.filter((file) => file.id !== id));
  };
```
<br><br>
## 부모 컴포넌트에서
<br>
맨 처음 작성한 코드에서는 파일이 업도르되는 input에 name속성이 들어있습니다. form태그에서 submit될 때 가져오기 위해서 인데요,<br>
다중파일을 드래그앤드롭 하는데 있어 기본 동작이 원하는대로 잘 되지 않습니다.(파일 한개씩 업로드 시 append가 불가능함)<br> 
그렇기에 name속성은 모두 제거해줘서 submit이벤트에 file이 제출되지 않도록 합니다.<br>
submit 이벤트가 발생하면 직접 state배열을 mapping해서 formdata을 append시켜주겠습니다.

```typescript
  const formSubmitHandler = async (e:React.FormEventHandler<HTMLFormElement>) => {
    e.preventDefault();
    try {
      const formData = new FormData(e.target);
      // 마크다운 데이터 get
      const description = descRef.current.getInstance().getMarkdown();
      formData.append('description', description);
      codeList.forEach(({ file }) => {
        if (file)formData.append('code', file);
      });
      if (thumbnail[0].file)formData.append('thumbnail', thumbnail[0].file);
      // eslint-disable-next-line no-restricted-syntax
      for (const data of formData.entries()) { // string field 입력검증
        if (!data[1]) {
          throw new Error(`${data[0]}필드를 채워주세요.`);
        }
      }

      // publishing 후 리다이렉트
      const newPost = await postApi.publishPost(formData);
      navigate('/');
    } catch (error) {
      alert(error);
    }
  };
```

<br><br>
## FileUpload.tsx
```typescript
import React, {
  useState, useRef, Dispatch, SetStateAction,
} from 'react';
import styled, { css } from 'styled-components';
import { darken } from 'polished';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faFolderMinus } from '@fortawesome/free-solid-svg-icons';

import { FileProps } from '../types/interface';

interface FileUploadProps{
  name:string,
  multiple:boolean,
  fileState: FileProps[],
  setFileState: React.Dispatch<React.SetStateAction< FileProps[]>>
}
const Container = styled.div`
  width:100%;
  height:100%;
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  // hover시 어두워지면서 포인터
${(props) => {
    const { africanviolet, daydream } = props.theme.palette;
    return css`background: linear-gradient(${africanviolet}, ${daydream})`;
  }}
  //드래그 중일때 다른 색깔
`;

const DragLabel = styled.label<{isDrag:boolean}>`
  width:80%;
  height:80%;
  border-radius: 10px;
  border: 3px dashed ${(props) => props.theme.palette.extrawhite};
  &:hover{
    background: ${(props) => darken(0.1, props.theme.palette.daydream)};
    cursor: pointer;
    transition: 0.3s linear;
  }
  ${(props) => {
    const { daydream } = props.theme.palette;
    return props.isDrag ? css`
      background: ${darken(0.1, daydream)};
    `
      : css`
    `;
  }}
  & div {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width:100%;
    height: 100%;
    color: ${(props) => props.theme.palette.extrawhite};
    & * {
      margin:2px 0;
    }
    & h3{
      margin-bottom:5px;
    }
    & p{
      display: flex;
      width: 80%;
      justify-content: space-around;
    }
  }

  & input{
    display:none;
  }

  // 모바일에서 문구 교체
  @media screen and ${(props) => props.theme.devices.mobile}{
    height: 50%;
    & div h3{
      font-size: 0;
    }
    & div h3::before{
      font-size: 1rem;
      content: 'click or touch';
    }
  }
`;

const Delbtn = styled(FontAwesomeIcon)`
  &:hover{
    color: ${(props) => props.theme.palette.triconblack}
    
  }
`;

export default function FileUpload({
  name, multiple, fileState, setFileState,
}:FileUploadProps) {
  const [isDragging, setIsDragging] = useState(false); // 드래그 중 상태
  const dragRef = useRef<HTMLLabelElement | null>(null);// 드래그 dom
  const fileId = useRef<number>(0);

  const onUploadFile = (e: React.ChangeEvent<HTMLInputElement> | any) => {
    e.preventDefault();
    let selectFiles: FileList;
    if (e.type === 'drop') {
    // 드래그 앤 드롭 했을때
      selectFiles = e.dataTransfer.files;
    } else {
    // "파일 첨부" 버튼을 눌러서 이미지를 선택했을 때
      selectFiles = e.target.files;
    }
    console.log(selectFiles);
    if (selectFiles.length) {
      if (multiple) {
        Object.keys(selectFiles).forEach((key, index) => {
          setFileState([...fileState, { id: fileId.current++, file: selectFiles.item(0) }]);
        });
      } else {
        setFileState([{ id: 0, file: selectFiles.item(0) }]);
      }
    }
  };
  // 드래그 시작
  const hadleDragEnter = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
  };
  // 드래그 커서 사라짐
  const hadleDragLeave = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(false);
  };
  // 드래그 중
  const hadleDragOver = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
    if (e.dataTransfer.files) {
      setIsDragging(true);
    }
  };
  // 드롭
  const hadleDragDrop = (e: React.DragEvent<HTMLLabelElement>) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(false);
    onUploadFile(e); // 드롭 시 업로드
  };
  // 삭제 버튼 클릭 시 삭제
  const deletefileHandler = (e: MouseEventHandler<SVGSVGElement>, id:number) => {
    e.preventDefault();
    e.stopPropagation();
    setFileState(fileState.filter((file) => file.id !== id));
  };
  return (
    <Container>
      <DragLabel
        htmlFor={name}
        isDrag={isDragging}
        ref={dragRef}
        onDragEnter={hadleDragEnter}
        onDragLeave={hadleDragLeave}
        onDragOver={hadleDragOver}
        onDrop={hadleDragDrop}
      >
        <input
          onChange={onUploadFile}
          type="file"
          id={name}
          multiple={multiple}
        />
        <div>
          <h3>Drag & Drop a File Here</h3>
          {Boolean(fileState.length) && fileState.map((file) => (
            <p key={file.id}>
              {file.file?.name}
              <Delbtn onClick={(e) => { deletefileHandler(e, file.id); }} icon={faFolderMinus} />
            </p>
          )) }
        </div>
      </DragLabel>
    </Container>
  );
}
```