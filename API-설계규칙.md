## FitTrip API 설계규칙
- NGINX에서 /api로 들어온 요청에 관한 처리
- API Gateway에서 /api/{서비스명}으로 들어온 요청에 관한 처리
- 각 서비스들은 /api/{서비스명}을 제외하고 API 명세를 작성
- API 작성시 경로에 동사는 지양하고 명사를 지향