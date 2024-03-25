# 의도
각 도메인에 있는 CRUD Service를 추상화하여 뽑아내고자 함.  
그러기 위해서는 반환값, 입력값에 사용되고 있는 각 도메인 Dto들 또한 추상화해야함.

## 목표
- 대상
  - Dto
    - Response
       - 공통으로 보유하고 있는 빌더를 활용한 생성 편의 메서드 생성 'of' 구현
    - Request

  - CRUD Service
    - 각 도메인 고유 Service와 공통된 CRUD Service를 분리 CRUD Service는 인터페이스로
    - Dto 인터페이스를 구현한 각 도메인 Dto를 매개변수로 받는 CRUD Service 인터페이스 구축

## 실행

### Case 1

- **인터페이스로 Dto 빌더 패턴 강제하기**

