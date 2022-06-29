# Github Social Login
<br>

Passport.js를 이용한 OAuth 구현은 프론트엔드 / 백엔드가 철저하게 REST API로 소통하는

프로젝트에서는 사용하기가 어려웠습니다.

오히려 JWT를 이용한 로그인 구현에서는 Passport.js같은 라이브러리가 걸림돌이 되기에 

직접 OAuth flow를 구현하고 JWT를 반환하는 방식을 택하였습니다.

[Tamii님 블로그](https://rrecoder.tistory.com/148)에 많은 도움을 받았습니다.

또한 이 글에서 사용되는 URL에 대해서는 [깃허브 Oauth 공식문서](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps)에 다 나와있습니다.

## Flow

<br>

**간략한 로그인 과정**
<img src='https://user-images.githubusercontent.com/50083131/176512561-dc140f00-f81c-4d9c-a532-7ebf9f105c4f.png' height=550px width=750px//>

<br>

**1. 먼저, 일반적으로 login with github 버튼을 눌렀을 때 리다이렉트 되는 페이지의 URL은 다음과 같습니다.**

```bash
GET https://github.com/login/oauth/authorize
```
해당 url 뒤에 쿼리 파라미터로 넣어야 하는 인자들은 다음과 같습니다.

(필수)

- client_id : 깃허브 Settings -> Developer settings -> OAuth Apps에 등록된 id 
- redirect_uri: 깃허브 Settings -> Developer settings -> OAuth Apps에 등록된 redirect uri

(선택)

- scope, state, allow_signup
<br>

**2. 깃허브에 로그인을 완료하면 redirect_uri의 쿼리 파라미터로 code='fewsjkfhwei' 같은 식의 정보가 넘어옵니다.**

> 이 때 이 code와 함께 백엔드에 임의로 지정한 api 요청을 보냅니다. <br>
본 프로젝트의 엔드포인트는 **{{Host}}/auth/:code**입니다.

<br>

**3. 백엔드에서 다음 요청을 보냅니다.**

```bash
POST https://github.com/login/oauth/access_token
```
해당 url 뒤에 쿼리 파라미터로 넣어야 하는 인자들은 다음과 같습니다.
 
(필수)

- client_id : 깃허브 Settings -> Developer settings -> OAuth Apps에 등록된 id 
- client_secret : 깃허브 Settings -> Developer settings -> OAuth Apps에 등록된 secret
- redirect_uri: 깃허브 Settings -> Developer settings -> OAuth Apps에 등록된 redirect uri
- code : 요청으로 온 쿼리 파라미터

요청의 결과 값으로 Github api에 접근 가능한 access token을 발급 받습니다. 

<br>

**4. Github api에 accesstoken과 함께 해당 유저의 profile을 요청합니다.**

요청 url은 다음과 같습니다.

```bash
GET https://api.github.com/user
```

다음과 같이 헤더 세팅을 해주어야 합니다.

```javascript
const user = await axios.get('https://api.github.com/user', {
      headers: {
        Accept: 'application/json',
        scope: 'repo,gist'//(생략가능),
        Authorization: `token ${data.access_token}`
      }
    })
```
요청 결과로 받은 profile을 통해 로그인 혹은 회원가입을 DB를 통해 진행하면 됩니다.

<br>

**5. 유저의 로그인 처리 결과를 JWT로 보내줍니다.**

<br>

Auth 라우터의 코드는 다음과 같습니다.

```javascript
import { Router } from 'express'
import { userService } from '../services/user-service'
import axios from 'axios'
import jwt from 'jsonwebtoken'
const authRouter = Router()

const findOrCreateUser = async (profile) => {
  const user = await userService.getUser(profile.id, true)

  if (user) {
    return user
  }
  const withdrawal = await userService.getWithdrawal(profile.id)
  if (withdrawal) {
    throw new Error('탈퇴한 회원입니다.')
  }
  const created = await userService.addAuthUser(profile)

  return created
}

authRouter.get('/:code', async (req, res, next) => {
  const { code } = req.params
  try {
    const { data } = await axios.get(
      `https://github.com/login/oauth/access_token?client_id=${process.env.GITHUB_CLIENT_ID}&client_secret=${process.env.GITHUB_CLIENT_SECRET}&code=${code}&redirect_uri=${process.env.GITHUB_REDIRECT_URI}`, {
        headers: {
          Accept: 'application/json'
        }
      }
    )
    const user = await axios.get('https://api.github.com/user', {
      headers: {
        Accept: 'application/json',
        Authorization: `token ${data.access_token}`
      }
    })
    const userInfo = {
      id: user.data.id,
      displayName: user.data.name,
      username: user.data.login,
      profileUrl: user.data.html_url,
      avatar: user.data.avatar_url,
      blog: user.data.blog
    }
    const createdUser = await findOrCreateUser(userInfo)
    const token = jwt.sign({ id: createdUser._id, name: createdUser.username }, process.env.JWT_SECRET_KEY, {
      expiresIn: process.env.ACCESSTOKEN_EXPIRE
    })
    res.status(200).json({ token, username: createdUser.username, userId: createdUser._id })
  } catch (error) {
    next(error)
  }
})

export default authRouter
```

클라이언트에 전달된 JWT는 권장사항에 따라 Localstorage에 저장해서 사용하면 됩니다.
