# WireShark Packet Data skill

1. DNS 패킷 분석

- 패킷 데이터의 구조

1. Frame(프레임) WireShark가 저장하고 보여주는 데이터 형태

2. (MAC 주소) Ethernet(이더넷), Src(데이터를 보낸 네트워크 장치), Dst(데이터를 전달받을 다음 네트워크 장치)

3. Internet Protocol Version 4 (IPv4) Src(내 기기 ip), Dst(내가 요청한 데이터를 전달받은 서버의 ip)로 구성

4. User Datagram Protocol (UDP)
User Datagram Protocol
Src Port: 임시포트번호
Dst Port: 53 (53번인 이유는 가장 기본적으로 사용하는 설정이라서 그렇다)

5. Domain Name System (query)
DNS는 사람이 읽기 쉬운 도메인 이름을 IP 주소로 변환해 주는 시스템이다

Query: 요청
Response: 응답

- Response 데이터 종류

항목	                의미
Questions	     요청한 질문 개수	
Answer RRs	실제 답변 레코드 개수	
Authority RRs	권한 서버 관련 레코드 개수	
Additional RRs	추가 정보 레코드 개수

- 여기서 나오는 RRs의 뜻은 Resource Records DNS에 저장되는 정보 단위라고 생각하면 된다

- Query 데이터 종류

- Transaction ID: 요청과 응답을 연결하기 위한 식별 번호 (패킷을 뜯어봤을때 서로 같은게 있다면 짝이라고 보면 된다)
- Standard query: 일반적인 DNS 조회 요청
- Questions: 0: 질문의 개수
- Answer RRs: 0: 응답 데이터의 개수

-----------

- (CNAME): 도메인의 가명, 별칭같은것이다

CNAME의 구조 예시 데이터 : 

apps.overwolf.com (별칭)
       ↓ CNAME
d16bv4fprkw6sn.cloudfront.net (찐 주소)
       ↓ A 레코드
여러 IPv4 주소

- 1. CNAME를 사용하는데 에는 여러 이유가 있지만 첫번째로 크게 보면 서버나 서비스를 옮길때 편하게 쓰기 위해서다
만약에 도메인을 하나만 쓰고있으면 매번 이름, 시스템을 다 바꿔야한다 하지만 이런식으로 가명, 별칭을 쓴다면 이름만 바꾸면 그만이다

- 2. 두번째로는 서버의 신분노출 위험을 줄이기 위해서다 물론 CNAME을 쓴다고 해서 ip나 이런게 다 가려지는건 아니지만 최소한의 위험방지도 가능하고 ip 노출도 줄일수있다

-----------

Answers

여기서는 CNAME을 쓰고 있는지 진짜 주소를 알수있고 type을 통해 Ipv4 주소인지 Ipv6주소인지 CNAME을 사용하는지 알수있다
대충 지금 보여주는 DNS 정보가 어떤 종류냐고 물어보는 데이터다

표시	          의미
type CNAME	다른 도메인으로 연결하는 별칭 정보
type A	     IPv4 주소 정보
type AAAA	     IPv6 주소 정보
type MX	     이메일 서버 정보


-----------

의심스러운 패킷을 조사할때 눈 여겨볼 5가지

     
IP 주소:	어디서 어디로 통신했는가?
포트 번호:	어떤 서비스와 통신했는가?
DNS:	어떤 도메인을 조회했는가?
패킷 크기:	얼마나 많은 데이터가 오갔는가?
시간:	언제 통신했는가? 

-----------



