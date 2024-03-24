# 의도

### Dto 인터페이스로 묶기
- 대상
  - Response
  - Request

### CRUD Service 인터페이스로 묶기
- 목표
  - Dto 인터페이스를 구현한 각 도메인 Dto를 매개변수로 받는 CRUD Service 구축
  - 각 도메인 고유 Service와 공통된 CRUD Service를 CRUD Service Imp로 분리하기