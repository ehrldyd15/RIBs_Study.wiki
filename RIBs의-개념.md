# RIBs의 개념

## RIBs 아이디어

### 1. view가 아닌 business logic 중심의 구조
 - state 변화는 view가 아닌 business logic에서 관리
 - 하나의 화면이 여러 ViewController로 이루어질 수 있다는 점이 존재

### 2. State 관리는 scope를 이용하여 관리 (isolation)

### 3. 모듈화에 의해 co-working에 유리 dependency가 제대로 inject되어 있다면 각 RIB을 합치기 쉬운 장점

## RIB - 6개의 컴포넌트로 이루어진 하나의 기능 단위

### 1. Required
 - Router: RIB이 어떻게 attach, detach될 것인지 (animation)
 - Interactor: 비즈니스 로직 관리, 어떤 RIB들을 attach, detach할 것인지 명령
 - Builder: RIB 생성 (Mock에 유리)

### 2. Optional
 - View: layout, animation
 - Presenter: translation logic(Interactor <-> View)
   View로직이 필요할때만 추가되는 컴포넌트

## RIB 트리

### 1. 로그인 기능: 로그인이 안된 화면이므로 LoggedOut 트리가 붙어있는 상태

<img width="738" alt="스크린샷 2022-05-13 오후 2 17 22" src="https://user-images.githubusercontent.com/46097621/168216013-a4a01922-f131-4609-b437-ea2f4514805d.png">

### 2. 목적지 검색 기능

<img width="775" alt="스크린샷 2022-05-13 오후 2 17 29" src="https://user-images.githubusercontent.com/46097621/168216016-63971c36-2a48-45eb-b8cd-c78e697c8019.png">

### 3. riding 기능: 좌상단의 메뉴버튼이 있으므로, Ride RIB뿐만이 아닌 Menu RIB도 attach되어 있는 상태
 - 하나의 화면에 하나의 RIB이 담당하는것이 아니고, 다양한 RIB이 담당할 수 있는 점이 존재

<img width="776" alt="스크린샷 2022-05-13 오후 2 17 34" src="https://user-images.githubusercontent.com/46097621/168216022-dd640027-b00a-460c-9eed-bf1a400dbe82.png">

## Scope

### 1. 상속의 개념과 유사하게 child에서는 parent의 내용을 그대로 받아서 사용 가능
 - 상속 개념: parent RIB에서 authToken획득 -> children RIB에서 authToken이 존재하는지 if체크 X, 당연히 있다고 가정하고 작업 가능
 - isolation: coupling이 감소

### 2. State관리는 scope를 이용하여 관리 (isolation)
 - child RIB에서는 parent RIB의 내용을 이미 가지고 있다고 가정하고 작업 

<img width="690" alt="스크린샷 2022-05-13 오후 3 28 24" src="https://user-images.githubusercontent.com/46097621/168224587-02f3d31f-7d2a-4754-85f3-ce958cecfe7c.png">

<img width="718" alt="스크린샷 2022-05-13 오후 3 28 33" src="https://user-images.githubusercontent.com/46097621/168224594-52567af6-fcc5-4bdb-9344-f78c96b1b8eb.png">

- View만으 ㄹ가지고 트리를 구성한 경우 -> 트리의 깊이가 낮아지는 문제가 발생

<img width="727" alt="스크린샷 2022-05-13 오후 3 28 44" src="https://user-images.githubusercontent.com/46097621/168224600-e32e4869-f534-482d-abe9-ed4c08727fc8.png">

## Communication

### 1. 직관적인 방법 - 복잡하여 해당 방법 X

<img width="606" alt="스크린샷 2022-05-13 오후 3 28 49" src="https://user-images.githubusercontent.com/46097621/168224604-455a5ee5-c9ea-47ed-a21d-d347ce701dcb.png">

### 2. child -> parent: Listener를 구현하여, child로부터 받은 데이터들을 가지고 request 수행

 - parent에서 listener를 구현하여, child로부터 받은 데이터들을 가지고 request 수행
 - ex) Main에서 delegate.request(response)가 구현되어 있고, Request에서 listener를 통해 데이터 이동
 - child노드는 parent노드를 모르게 하게끔 (memory leak 방지)

### 3. parent -> child: Observable stream 사용
 - ex) Main에서 gps정보를 계속 emit -> Home에서 현위치 버튼을 누를 경우 해당 데이터 사용

## RIBs Life cycle

### 1. RIB의 Life cycle은 RIB이 Attach, Detach되는 상태가 존재

<img width="616" alt="스크린샷 2022-05-13 오후 3 46 21" src="https://user-images.githubusercontent.com/46097621/168226730-1d4016dd-ee46-4a58-8417-65aa377ce254.png">

### 2. Router에서 Animation설정이 필요하므로 Router에 Will, did에 관한 라이프사이클을 추가하여 사용하면 편리

<img width="894" alt="스크린샷 2022-05-13 오후 3 46 24" src="https://user-images.githubusercontent.com/46097621/168226709-aa18680d-25df-49e3-b7d6-2adbbbcb37a8.png">

## RIBs의 단점

### 1. Boilerplate: 한 기능에 많은 클래스 수, 하나의 파일에 여러가지 클래스

### 2. Framework 의존성: RIBs라는 한 프레임워크에 프로젝트 전체가 종속

### 참고자료

https://ios-development.tistory.com/417?category=976659

https://www.youtube.com/watch?v=FmnshYCDeW8