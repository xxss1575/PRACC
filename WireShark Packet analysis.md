# WireShark Packet Data skill

1. DNS 패킷 분석

- 패킷 데이터의 구조

1. Frame(프레임) WireShark가 저장하고 보여주는 데이터형태

2. (MAC 주소) Ethernet(이더넷), Src(데이터를 보낸 네트워크 장치), Dst(데이터를 전달받을 다음 네트워크 장치)

3. Internet Protocol Version 4 (IPv4) Src(내 기기 ip), Dst(내가 요청한 데이터를 전달받은 서버의 ip)로 구성

4. User Datagram Protocol (UDP)
User Datagram Protocol
Src Port: 임시포트번호
Dst Port: 53 (53번인 이유는 가장 기본적으로 사용하는 설정이라서 그렇다)

5. Domain Name System (query)
DNS는 사람이 읽기 쉬운 도메인 이름을 IP 주소로 변환해 주는 시스템이다

Query: 요청
Responese: 응답

-----------

의심스러운 패킷을 조사할때 눈 여겨볼 5가지

     
IP 주소:	어디서 어디로 통신했는가?
포트 번호:	어떤 서비스와 통신했는가?
DNS:	어떤 도메인을 조회했는가?
패킷 크기:	얼마나 많은 데이터가 오갔는가?
시간:	언제 통신했는가? 

-----------
