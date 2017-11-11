Alpha test 방법
서버주소
http://ec2-52-79-81-140.ap-northeast-2.compute.amazonaws.com:8080/
위 페이지엔 아무것도 없음

http://ec2-52-79-81-140.ap-northeast-2.compute.amazonaws.com:8080/api/user/
서비스DB(mongodb)에 있는 모든 유저 검색

http://ec2-52-79-81-140.ap-northeast-2.compute.amazonaws.com:8080/api/user/5a05ab7376190b07b9ab925b
위와 같이 userId로 검색하면 특정 유저만 조회됨 역시 서비스DB

브라우저로 test할 수 있는 건 get 뿐이지만 user CRUD 모두 구현함

http://ec2-52-79-81-140.ap-northeast-2.compute.amazonaws.com:8080/api/record/010-4564-8787
/api/record/{phoneNumber} 패스는 NexLedger에서 폰번호에 기반한 레코드를 가져와서 Service단에서 보여주는 API
여기는 Get밖에 안만들었음. 서비스에서 Blockchain에 데이터 넣을 일은 없기 때문에
헌욱형이 input 작업 하시면서 여기서도 데이터 조회되는지 확인 부탁. 현재는 폰번호로만 테스트 가능

이 정보와 user를 매핑하는 update 작업도 완료함. 사실상 서비스의 백단은 작업 완료.