### API 공통
- 서버 URL : www.wonplace.net

- 토큰인증 (인증이 필요한 API 만)
  - 헤더 
    - **X-WONPLACE-USERAGENT : 앱종류/버전네임/버전코드 안드로이드/버전/SDK 모델**
      - ex) WonPlaceApp/1.2.0/4 Android/4.4.4/13 SHV-E250L, 가능하면 넣어주세요
    - **X-WONPLACE-TOKEN : 로그인후 토큰값(핸드폰에 저장 시켜둬야함)**
	- X-WONPLACE-USERAGENT, X-WONPLACE-TOKEN 는 존재 하면 무조건 보내야함
		- 유저 구별을 위해서
	
### 일반
- 서버 살아있나 ping
  - (공사중)죽어있으면 블로그나 그런데로 넘거야 할듯
  - ping
  - GET

### 유저 관련
- 유저 모델
  - id: 1
  - email
  - auth_token : 로그인 회원 가입후 받아서 X-WONPLACE-TOKEN 헤더에 넣어줘야 함 

- 회원 로그인
  - /api/v1/auth/sign_in
  - POST
  - email
  
- 유저 체크인한 리스트
  - /api/v1/users/holy_lands
  - GET
  - auth_token

- 유저 24개 체크인 완료
  - /api/v1/users/check
  - POST 
  - user 에 roation_count  

### 포스팅 관련
- 포스팅
	- id
	- content
	- hashtags
	- img_url : 이미지 정보
	- media_url : 음성 정보 
	- spot_id : 위치 아이디
   
- 포스팅 생성
	- /api/v1/posts
	- POST (multi-part)
	- spot_id : 해당 spot_id 에 대하여 포스팅 생성
	- img : 이미지 정보
	- media : 음성 정보
	- content : 포스팅 내용
	- hashtags : 해쉬 태그 내용 ex) #해쉬 #태그

- 해당 위치 아이디에 포스팅 리스트 가져오기
	- /api/v1/posts
	- GET
	- spot_id : 위치 아이디

- 포스팅 하나 정보 가져오기
	- /api/v1/posts/:post_id
	- GET
	- post_id : 포스팅한 아이디

- 포스팅 open 으로 전환
   - /api/v1/posts/open
   - ids : 아이디 리스트
	
- 포스팅 삭제
   - /api/v1/posts
   - DELETE
   - id : 삭제할 아이디

- 포스팅 open 전체 
   - /api/v1/posts/all
   - GET
   - count : 한번에 가져올 갯수 (20)
   - page : 페이지 숫자 (1)
  
- 포스팅 검색
   - /api/v1/posts/search
   - GET
   - text : 검색할 문자
   - count : 한번에 가져올 갯수 (20)
   - page : 페이지 숫자 (1)

### 체크인
- 특정 장소 체크인
        - /api/v1/holy_lands/check
	- POST
        - spot_id : 장소 아이디
     
### 순례 예약
- 순례예약
        - /api/v1/reservations
        - POST
	- start_date(시작일 ex)2015-10-30 00:00:00), end_date(끝나는일), person(인원 ex) 10), 
	- room_inquiry(룸 문의), meal_inquiry(식사 문의), etc_inquiry(기타 문의)
	- phone_number(핸드폰)