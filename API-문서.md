### API 공통
- 서버 URL
  - API : 아직 미정

- 토큰인증 (인증이 필요한 API 만)
  - 헤더 
    - apiToken : 로그인후 토큰값(핸드폰에 저장 시켜둬야함 암호화 하면 좋고)

### 일반
- 서버 살아있나 ping
  - ping.json


### 유저
- 회원가입 
   - /users/signup
   - POST
       - loginId=<로그인아이디>&password=<패스워드>&phoneNumber=<전화번호>