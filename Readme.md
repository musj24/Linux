# Linux
-------------------------------------------
- ifconfig : 인터페이스 설정 및 IP 확인
  - ifconfig eth[] [ip] netmask [] 
- ip route, route
- route add -net 0.0.0.0 gw [ip]
- tcpdump

# IP 주소
---------------------
- ip addr
  - eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
  - inet 10.42.11.242/24
  - link/ether 00:11:22:33:44:55
    - 해석
        - UP        : 인터페이스가 administratively up
        - LOWER_UP  : 실제 링크 감지됨
        - inet      : IPv4 주소
        - link/ether : MAC 주소

# 인터페이스 링크 상태 확인
----------------------
- ip link, ip link show [interface]
  - state UP,DOWN , LOWER_UP, NO-CARRIER (케이블/링크/상대 포트 문제)

# 라우팅 테이블 확인
---------------------
- ip route, route -n
  - default via 10.42.11.1 dev eth0 (기본 게이트웨이가 10.42.11.1)
  - 10.42.11.0/24 dev eth0 proto kernel scope link src 10.42.11.242
    - dev eth0 : 이 데이터를 보낼 때 사용할 네트워크 카드(interface)가 eth0 이다.
    - proto kernel : 이 규칙은 사용자의 수동 설정이 아니라, 리눅스 커널이 인터페이스를 활성화할 때 자동으로 생성했다.
    - scope link : 이 네트워크는 direct conneted다.
    - src 10.42.11.242 : 10.42.11.0/24 대역으로 패킷을 보낼 때, Source IP를 10.42.11.242로 설정한다.

- scope : 해당 route가 네트워크 어디까지 유효한지
  - global : 전역범위. GW를 거쳐서 외부 네트워크로 나가는 경로
     - 예시: default via 10.42.11.1 dev eth0 proto dhcp src 10.42.11.242 scope global
  - link : 로컬범위. 같은 네트워크에 있는 이웃에게 전달하는 경로 (주로 같은 스위치)
  - host : 내 컴퓨터 내부에서만 사용하는 경로. 루프백 주소
    - 예시: 127.0.0.0/8 dev lo proto kernel scope host src 127.0.0.1

# 목적지까지의 경로
-----------------------
- ip route get x.x.x.x
  - 예시 : x.x.x.x via 10.42.11.1 dev eth0 src 10.42.11.242
  - 목적지 x.x.x.x로 가는 다음 홉(GW)는 10.42.11.1 이고, 출발 IP는 10.42.11.242, 인터페이스는 eth0 이다.


# 통신 확인 명령어
-----------------------
- ping [option] [IP]
- traceroute/tracepath [IP] , tcptraceroute [IP] [TCP port]
- DNS 확인
  - nslookup [domain name]
  - dig [domain name]
  - host [domain name]

# 포트/서비스 확인 명령어
-----------------------
- 내 서버에서 열린 포트 확인
  - ss
    - 예시 : ss -tulnp | grep 22
       - tcp LISTEN 0 128 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=1234)) : SSH 서버가 TCP 22번 포트에서 LISTEN 중
     
- 원격 포트 열렸는지 확인
  - telnet x.x.x.x [port]
  - nc (netcat)
    - nc [option] x.x.x.x [port]
    - succeed : 연결 가능
    - connection refused : 목적지 도착, 세션 거부
    - timed out : 경로 도착 불가능

# HTTP/HTTPS 확인
------------------------
- curl [option] [https://domain] or [https://ip]

# ARP/Neighbor
-----------------------
- ip neigh, arp -n
   - 예시 : 10.42.11.1 dev eth0 lladdr aa:bb:cc:dd:ee:ff REACHABLE
   - 10.42.11.1의 MAC 주소를 학습했고, 통신 가능 상태

- ip neigh flush dev [interface] : ARP 삭제
- ip neigh del [ip] dev [interface] : 특정 IP만 삭제

# 패킷 캡처
----------------------
- tcpdump [option] [interface] [option] : 특정 인터페이스 캡처
- tcpdump [option] [interface] [option] [filter] : 특정 프로토콜만 보기
- tcpdump [option] [interface] [option] [host] [IP] : 특정 host만 보기
- tcpdump [option] [interface] [option] port [num] : 특정 포트만 보기


# 인터페이스 상세 정보
-----------------------
- ethtool [interface] : NIC 링크 속도, duplex, auto-negotiation 확인


# 방화벽 확인
-----------------------
- iptable [option]
- nft list ruleset
- ufw status verbose

# 프로세스/로그 확인
-----------------------
- systemctl status [service]
- journalctl [service]

- tail /var/log/syslog , messages, auth.log


# 네트워크 설정 파일 확인
-------------------------
- ls /etc/netplan/
- cat /etc/netplan/*.yaml


  
  
