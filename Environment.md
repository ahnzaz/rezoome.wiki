AWS 기반 서버 세팅 방범

mongodb 설치
https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
Install on amazon이 아닌 Install on Ubuntu를 참조해야.

mongodb listener 켰음에도 불구하고 mongoose를 통해 connection이 안맺어짐. 로컬에선 테스트 완료했는데 서버에서 확인 필요

mongoose module을 local에서는 global 설치하여 구동가능한데 server에서는 local 설치해야 사용 가능. 이유 확인 필요.
mocha로 mongoose 테스트하는데 테스트 케이스 밖에서 disconnect 하니까 connection이 유지가 안됨. windows환경이랑 다른 듯. it()에서 종료를 해줘야 할거 같음.

local - github - alpha server간의 code deploy 전략 필요.
