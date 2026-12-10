## app-development

> ### 03 — API와 HTTP Request / Response


<br>

# 01 API

### 1) 용어의 정의

- **API(Application Programming Interface)** : 서로 다른 프로그램이 정해진 규칙에 따라 기능이나 데이터를 요청하고 사용할 수 있도록 연결해주는 인터페이스임

### 2) 사용하는 이유

앱이 서버나 외부 서비스의 기능과 데이터를 이용할 수 있도록 해줌

앱은 서버의 내부 구현을 모두 알지 않아도 정해진 API 규칙에 맞춰 요청하고 결과를 받을 수 있음

### 3) 비슷한 용어와의 차이

- **API**는 프로그램 사이에서 기능이나 데이터를 주고받는 규칙임
- **HTTP**는 웹에서 요청과 응답을 주고받을 때 사용하는 통신 규칙임

HTTP는 API가 동작할 때 사용할 수 있는 통신 방식 중 하나임

### 4) 일반적인 앱에서의 예시

날씨 앱이 현재 날씨를 보여주기 위해 날씨 서비스의 API를 호출함

앱은 지역 정보를 요청으로 보내고 서버는 해당 지역의 날씨 정보를 응답함

### 5) 참고 자료

- [API에서 요청(Request) 응답(Response) JSON BODY란 — Velog](https://velog.io/@cha-suyeon/API%EC%9D%98-%EA%B8%B0%EB%B3%B8-%EC%9A%94%EC%B2%ADRequest-%EC%9D%91%EB%8B%B5Response-%EA%B7%B8%EB%A6%AC%EA%B3%A0-JSON-BODY-%EC%99%84%EB%B2%BD-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)


<br>
<br>

# 02 HTTP Request / Response

### 1) 용어의 정의

- **HTTP Request** : 클라이언트가 서버에 데이터나 기능을 요청할 때 보내는 메시지임
- **HTTP Response** : 서버가 요청을 처리한 뒤 클라이언트에 결과를 돌려주는 메시지임

요청에는 주소와 메서드가 들어가고 필요에 따라 헤더와 본문도 포함됨

응답에는 처리 결과를 나타내는 상태 코드와 헤더가 들어가고 필요에 따라 본문도 포함됨

### 2) 사용하는 이유

클라이언트와 서버가 어떤 방식으로 요청하고 결과를 전달할지 정해져 있어야 서로 데이터를 주고받을 수 있음

HTTP를 사용하면 요청의 목적과 처리 결과를 정해진 형식으로 표현할 수 있음

### 3) 비슷한 용어와의 차이

- **Request**는 클라이언트가 서버로 보내는 요청임
- **Response**는 서버가 클라이언트로 보내는 응답임
- **HTTP Method**는 요청에서 원하는 작업을 나타냄
- **HTTP Status Code**는 요청이 처리된 결과를 나타냄

예를 들어 `GET`은 정보를 조회할 때 자주 사용하고 `POST`는 데이터를 보내거나 생성할 때 자주 사용함

### 4) 일반적인 앱에서의 예시

사용자가 앱에서 상품 목록을 열면 앱은 서버에 상품 목록을 요청함

서버는 요청을 처리한 뒤 성공 여부를 나타내는 상태 코드와 상품 정보를 응답으로 보냄

### 5) 참고 자료

- [HTTP의 구조와 특징 그리고 API의 이해 — Velog](https://velog.io/@hajieun02/HTTP%EC%99%80-RESTful%ED%95%9C-API%EB%A5%BC-%EC%9D%B4%ED%95%B4%ED%95%98%EC%9E%90)
- [API에서 요청(Request) 응답(Response) JSON BODY란 — Velog](https://velog.io/@cha-suyeon/API%EC%9D%98-%EA%B8%B0%EB%B3%B8-%EC%9A%94%EC%B2%ADRequest-%EC%9D%91%EB%8B%B5Response-%EA%B7%B8%EB%A6%AC%EA%B3%A0-JSON-BODY-%EC%99%84%EB%B2%BD-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)


<br>
<br>

# 03 JSON

### 1) 용어의 정의

- **JSON(JavaScript Object Notation)** : 데이터를 주고받을 때 사용하는 텍스트 기반 형식임

데이터를 이름과 값의 쌍으로 표현할 수 있어 사람이 읽기 쉽고 여러 프로그래밍 언어에서 처리할 수 있음

### 2) 사용하는 이유

앱과 서버가 서로 다른 언어나 환경으로 만들어져 있어도 JSON 형식으로 데이터를 주고받을 수 있음

구조가 간단하고 읽기 쉬워 API 요청과 응답에서 자주 사용됨

### 3) 비슷한 용어와의 차이

- **JSON**은 데이터를 표현하는 형식임
- **HTTP**는 요청과 응답을 전달하는 통신 규칙임
- **API**는 프로그램 사이에서 기능이나 데이터를 주고받는 규칙임

JSON은 HTTP를 통해 전달되는 데이터 형식 중 하나임

### 4) 일반적인 앱에서의 예시

앱이 서버에서 상품 정보를 받으면 응답 본문에 `{"name":"텀블러","price":12000,"available":true}` 같은 JSON 데이터가 들어갈 수 있음

앱은 이 데이터를 읽어 상품명과 가격을 화면에 표시할 수 있음

### 5) 참고 자료

- [API에서 요청(Request) 응답(Response) JSON BODY란 — Velog](https://velog.io/@cha-suyeon/API%EC%9D%98-%EA%B8%B0%EB%B3%B8-%EC%9A%94%EC%B2%ADRequest-%EC%9D%91%EB%8B%B5Response-%EA%B7%B8%EB%A6%AC%EA%B3%A0-JSON-BODY-%EC%99%84%EB%B2%BD-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)


<br>
<br>

# 04 Error Handling

### 1) 용어의 정의

- **Error Handling** : 오류 처리로 앱이나 서버에서 오류가 발생했을 때 이를 확인하고 적절하게 대응하는 과정임

오류가 생긴 상황을 파악하고 앱이 갑자기 종료되거나 잘못된 결과를 보여주는 일을 줄이는 것이 목적임

### 2) 사용하는 이유

네트워크 연결이 끊기거나 서버가 응답하지 않는 등 앱에서는 여러 종류의 오류가 생길 수 있음

오류를 처리하면 사용자에게 상황을 알리고 다시 시도하거나 입력을 수정하도록 안내할 수 있음

### 3) 비슷한 용어와의 차이

- **Error**는 예상한 대로 작업이 진행되지 않은 상황임
- **Error Handling**은 오류가 발생한 상황을 확인하고 대응하는 방법임
- **HTTP Status Code**는 서버가 요청을 처리한 결과를 나타내며 오류 상황을 파악하는 데 활용할 수 있음

### 4) 일반적인 앱에서의 예시

사용자가 게시글을 불러오는 중 인터넷 연결이 끊기면 앱은 무한히 기다리는 대신 오류 안내를 보여줄 수 있음

사용자에게 다시 시도 버튼을 제공하고 버튼을 누르면 앱이 서버에 요청을 다시 보냄

### 5) 참고 자료
 
- [HTTP의 구조와 특징 그리고 API의 이해 — Velog](https://velog.io/@hajieun02/HTTP%EC%99%80-RESTful%ED%95%9C-API%EB%A5%BC-%EC%9D%B4%ED%95%B4%ED%95%98%EC%9E%90)
- [API에서 요청(Request) 응답(Response) JSON BODY란 — Velog](https://velog.io/@cha-suyeon/API%EC%9D%98-%EA%B8%B0%EB%B3%B8-%EC%9A%94%EC%B2%ADRequest-%EC%9D%91%EB%8B%B5Response-%EA%B7%B8%EB%A6%AC%EA%B3%A0-JSON-BODY-%EC%99%84%EB%B2%BD-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)