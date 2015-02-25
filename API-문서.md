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
       - loginId=<로그인아이디>
       - password=<패스워드>
       - phoneNumber=<전화번호>
       - deviceToken=<푸시토큰>
       - locale=<언어코드> 
          - ex) ko_KR
       - os=<해당 os> 
          - ex) iOS, Android






### TEMP
```txt
curl -X POST http://127.0.0.1:9000/users/signup -d "loginId=rangken&password=abcd&deviceToken=09d26515ee7ea107cc7427fc2ceacc231423c708d87af97c98473f5abf9917db&locale=ko_KR&os=iOS"
curl -X POST http://127.0.0.1:9000/users/phone/token -d "phoneNumber=01087389278" -H "apiToken:d31ar7n0u9v234tahhlrchjuh2"
curl -X POST http://127.0.0.1:9000/users/phone/auth -d "phoneNumber=01087389278&phoneNumberToken=3425" -H "apiToken:d31ar7n0u9v234tahhlrchjuh2"
curl -X POST http://127.0.0.1:9000/users/signin -d "loginId=rangken5&password=abcd"
curl -X POST http://127.0.0.1:9000/chats/new -H "apiToken:v5r1dsss1pj2qflrv8mj28mmqr" -d "userId=2&chatTypeId=1"
curl -X POST http://127.0.0.1:9000/chats/14/ok -H "apiToken:v5r1dsss1pj2qflrv8mj28mmqr"
curl http://127.0.0.1:9000/chats/type/all
```