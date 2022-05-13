# RIBs의 개념

## RIBs 아이디어

1. view가 아닌 business logic 중심의 구조
 - state 변화는 view가 아닌 business logic에서 관리
 - 하나의 화면이 여러 ViewController로 이루어질 수 있다는 점이 존재

2. State 관리는 scope를 이용하여 관리 (isolation)

3. 모듈화에 의해 co-working에 유리 dependency가 제대로 inject되어 있다면 각 RIB을 합치기 쉬운 장점

## RIB - 6개의 컴포넌트로 이루어진 하나의 기능 단위

1. Required
 - Router: RIB이 어떻게 attach, detach될 것인지 (animation)
 - Interactor: 비즈니스 로직 관리, 어떤 RIB들을 attach, detach할 것인지 명령
 - Builder: RIB 생성 (Mock에 유리)

2. Optional
 - View: layout, animation
 - Presenter: translation logic(Interactor <-> View)
   View로직이 필요할때만 추가되는 컴포넌트



### 참고자료

https://ios-development.tistory.com/417?category=976659