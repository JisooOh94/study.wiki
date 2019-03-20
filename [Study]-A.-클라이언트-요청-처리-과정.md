# 클라이언트 요청 처리 과정
1. 웹 브라우저에 url 입력
2. DNS 를 통해 url을 ip주소로 변환
3. Ip 주소를 이용해 서버 컴퓨터 검색
4. 서버컴퓨터와 TCP 커넥션 수립
5. 서버에 HTTP request 메시지 전송
6. Client 요청 처리 결과를 Http response 메시지로 client에 전송
9. 서버와의 커넥션 종료 후 브라우저에 응답메시지 렌더링

***

# 서버 컴퓨터 검색 과정

***

# TCP 커넥션 수립 과정(3 way hand shaking)

***

# 클라이언트–서버 Http 통신 과정

***

# 응답메시지 렌더링 과정
![image](https://user-images.githubusercontent.com/48702893/54668902-61ef5180-4b33-11e9-9016-9cc53250ba31.png)
## 1. 로딩
* 서버로부터 응답받은 리소스 스트림을 로더가 로드
## 2. HTML 문서 파싱(DOM Tree 생성)
* HTML/XML 파서로 리소스 스트림에서 HTML태그를 파싱해 DOM 트리 구성
![image](https://user-images.githubusercontent.com/48702893/54668789-16d53e80-4b33-11e9-910e-0e39ae0cd31e.png)
## 3. CSS 파일 파싱 (스타일 구조체 생성)
* 모든 CSS 데이터(외부 css 데이터, 내부 inline css 데이터)를 참조해 스타일 구조체 생성
## 4. 렌더 트리 생성
* DOM Tree와 스타일 구조체를 이용해 렌더 트리 생성
* 브라우저에 표시될 노드로 구성
   > DOM 트리의 노드중 화면에 표시되지 않는 노드는 포함 x<br>
   > e.g html, head, body ...
* 각 노드에 스타일 정보 포함
## 5. 레이아웃 처리
* 렌더 트리를 참조해 화면 레이아웃 설정
* 렌더 트리 각 노드의 크기 및 위치 계산
## 6. 페인트
* 레이아웃에 맞춰 렌더트리의 노드를 화면에 표현
