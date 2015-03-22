### API 공통
- 서버 URL(임시)
  - API : http://todaytrend.cafe24.com:9000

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
   - deviceToken=<푸시토큰>
   - locale=<언어코드> 
      - ex) ko_KR
   - os=<해당 os> 
      - ex) iOS, Android

- 전화번호 인증요청(전화번호로 인증번호 보냄)
	- /users/phone/token
	- POST
	- apiToken 헤더 필요
	- phoneNumber=<전화번호>

- 전화번호 인증(유저가 인증번호 재대로 입력했는지 확인)
	- /users/phone/auth
	- POST
	- apiToken 헤더 필요
	- phoneNumber=<전화번호>
	- phoneNumberToken=<입력한 인증번호>

- 로그인
	- /users/signin
	- POST
	- loginId=<로그인아이디>
    - password=<패스워드>

- 친구 목록 가져오기
	- /users/friend
	- POST
	- apiToken 헤더 필요
	- phoneNumbers=<전화번호1>,<전화번호2>,<전화번호3>
		- ex) phoneNumbers=01087389278,01087777777,01088884444,....
	
### 채팅
- 보낼수 있는 채팅 리스트 가져오기(그냥 앱안에 로직으로 해도됨)
	- /chats/type/all
	- GET
	- 지금은 롤(1), 술(2), 밥(3), 커피(4)

- 친구한테 푸시 전송
	- /chats/new
	- POST
	- apiToken 헤더 필요
	- userId=<유저아이디>
	- chatTypeId=<보낼 채팅> 
		- ex) 0,1,2

- 친구 챗에 좋아요로 응답
	- /chats/14/ok
	- POST
	- apiToken 헤더 필요

- 친구 챗에 싫어요로 응답
	- /chats/14/no
	- POST
	- apiToken 헤더 필요
	
### TEMP
```txt
curl -X POST http://todaytrend.cafe24.com:9000/users/signup -d "loginId=rangken&password=abcd&deviceToken=09d26515ee7ea107cc7427fc2ceacc231423c708d87af97c98473f5abf9917db&locale=ko_KR&os=iOS"
curl -X POST http://todaytrend.cafe24.com:9000/users/phone/token -d "phoneNumber=01087389278" -H "apiToken:d31ar7n0u9v234tahhlrchjuh2"
curl -X POST http://todaytrend.cafe24.com:9000/users/phone/auth -d "phoneNumber=01087389278&phoneNumberToken=3425" -H "apiToken:d31ar7n0u9v234tahhlrchjuh2"
curl -X POST http://todaytrend.cafe24.com:9000/users/signin -d "loginId=rangken5&password=abcd"
curl -X POST http://todaytrend.cafe24.com:9000/chats/new -H "apiToken:v5r1dsss1pj2qflrv8mj28mmqr" -d "userId=2&chatTypeId=1"
curl -X POST http://todaytrend.cafe24.com:9000/chats/14/ok -H "apiToken:v5r1dsss1pj2qflrv8mj28mmqr"
curl -X POST http://todaytrend.cafe24.com:9000/users/friend -d "phoneNumbers=01087389278,01087389277" -H "apiToken:2oss78o40nlp0abgj897saf2j7"
curl http://todaytrend.cafe24.com:9000/chats/type/all
```