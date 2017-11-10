AWS 기반 서버 세팅 방범

mongodb 설치
https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
Install on amazon이 아닌 Install on Ubuntu를 참조해야.

mongodb listener 켰음에도 불구하고 mongoose를 통해 connection이 안맺어짐. 로컬에선 테스트 완료했는데 서버에서 확인 필요

mongoose module을 local에서는 global 설치하여 구동가능한데 server에서는 local 설치해야 사용 가능. 이유 확인 필요.

local - github - alpha server간의 code deploy 전략 필요.
