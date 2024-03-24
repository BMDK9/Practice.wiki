# 의도

### Dto 인터페이스로 추상화
- 대상
  - Response
     - 공통으로 보유하고 있는 빌더를 활용한 생성 of 메서드 구현
  - Request

### CRUD Service 인터페이스로 추상화
- 목표
  - Dto 인터페이스를 구현한 각 도메인 Dto를 매개변수로 받는 CRUD Service 구축
  - 각 도메인 고유 Service와 공통된 CRUD Service를 CRUD Service Imp로 분리하기