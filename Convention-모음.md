# Commit Message

### 메시지 형식

- header(필수) actions: title
- body (선택) 
- footer (선택) 
<br><br>
### actions 종류

- Feat : 새로운 기능 initializing
- Fix : 기능 fix시 
- Docs : readme등 문서 수정 시

<br>
이외에는 자의적 판단으로 자유롭게 작성가능

<br><br>
# Flow & Branch Guide

### flow

항상 작업은 본 레포지토리가 아닌 Fork를 통해 본인 레포지토리로 옮긴 후 진행합니다.
본인 레포지토리에서 브랜치 생성 후 진행합니다.

브랜치 이름은 /[actions]/[기능명] 처럼 슬래쉬로 구분합니다.

### actions

- feature : 새로운 기능 추가작업 브랜치 
- fix : 기능 수정중인 브랜치
- refactor : 코드 구조 수정중인 브랜치

### merge

merge 시에는 반드시 먼저 본 레포지토리의 dev에서 pull을 시행해 충돌을 확인->해결한 후
본 레포지토리의 dev브랜치에 pull request 넣으시면 됩니다.