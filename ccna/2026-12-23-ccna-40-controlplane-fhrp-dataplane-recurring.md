# 2026-12-23 (수, 비번2일차)

## 한 일
- 오픽 데일리 3문제
- 네트워크관리사 2급 실기 복습 (햄릿슈 강의)
- 복습 5문제 — **1/5** (FHRP만 정답)
- CCNA 영어 문제 40문제(새 29 + 복습 10, 1문제 미응답) — **11/39 (28%)**

## 반복 오답 — 오늘도 그대로 재발

### 1000BASE-LX/T 공통점 (또 틀림)
오늘 복습 퀴즈에서 "한 줄 암기(매체는 달라도 이더넷 프레임은 같다)"까지 다시 설명했는데, CCNA 40문제 쪽에서 똑같은 문제(e2-364)가 또 나왔고 또 A(커넥터)를 골라 틀림. 정답은 B(데이터링크 헤더/트레일러 포맷 동일). **다음 복습에서 이 문제를 맨 앞에 고정하고, 정답 자체("B, 포맷 같음")를 먼저 외우는 방식으로 전환.**

### Control/Data plane 계열 — 오늘 2문제 추가로 더 걸림
- **e2-413** "SDN에서 분산되어 트래픽 포워딩을 담당하는 플레인은?" → 정답 **data plane**(control plane 고름, 오답). 지금까지는 "컨트롤러가 뭘 중앙화하냐"는 질문에서 반대로 골랐는데, 오늘은 반대 방향 질문("뭐가 분산되어 있냐")에서도 똑같이 반대로 고름 — **control=중앙(컨트롤러), data=분산(각 장비)** 이 짝을 통째로 다시 박아야 함.
- **e2-454** "Southbound API의 기능?" → 정답: SDN 컨트롤러와 스위칭 패브릭(장비) 사이의 **flow control 관리**(아래 방향, 컨트롤러→장비). Northbound API는 컨트롤러↔애플리케이션(위 방향). 오늘은 "애플리케이션과의 정보 교환"을 골라 북바운드와 혼동함.

### FHRP/게이트웨이 이중화 — e2-410 새로 틀림
"HSRP의 기능은?" → 정답: **가상 MAC 주소를 써서 LAN의 게이트웨이 이중화를 제공한다**. "gratuitous ARP로 클라이언트 캐시 갱신"은 HSRP의 실제 동작 디테일이 아니라 함정 보기.

## 오늘 새로 틀린 것 (요약만)
- IPv6 정적 경로 문법(`ipv6 route ::/0 ...`, e2-326)
- 트렁크 캡슐화 dot1q 전환 + VLAN 범위 확장 명령(e2-16)
- WLC 단일 IP 멀티 분산시스템 포트 → LAG(802.3ad, e2-335)
- PC 서브넷/게이트웨이 불일치 수정(e2-287)
- LACP 포트채널 active+passive 조합(e2-79: DE가 정답, active만 있으면 안 되고 반드시 active+passive 조합)
- 하이퍼바이저 역할(물리자원 제어·분배, e2-404)
- 스위치 프레임 포워딩 방식(목적지 조회로 학습, e2-460)
- 음성/영상 QoS = low-latency queuing(e2-344)
- point-to-multipoint AP 모드 = bridge(e2-320)
- spine-leaf 특징(모든 장치가 동일 홉수, e2-78)
- 피싱 링크 클릭 후 안전했다는 보고 = user awareness 프로그램의 결과(e2-411)
- LACP 포트채널 확립 조건(SW1쪽 모드를 active/passive로 맞춰야 함, e2-323)
- REST에서 JSON 요청시 필요한 헤더 = `Content-Type: application/json`(e2-285, Accept가 아니라 Content-Type)
- OSPF EXCHANGE 상태에서 멈춤 → MTU 불일치 의심(e2-299)
- OSPF DR 확정 상태 = FULL(e2-229)
- LACP VLAN 범위 불일치 수정은 누락된 쪽에 "add"로 추가(e2-13)
- WLC 권장 로드밸런싱 모드 = source-destination IP(e2-406)
- SSH 관리의 주목적 = 관리 트래픽 암호화(e2-269)
- 네트워크 연결 확인에 필요한 3요소: IP/서브넷마스크/기본게이트웨이(DNS·DHCP서버 아님, e2-45)
- 라우팅 테이블 보고 기본경로 부재 판단(e2-353)
- EIGRP 동일 메트릭 두 경로 = 로드밸런싱(e2-351)
- Wi-Fi에서 noise의 정의 = Wi-Fi가 아닌 간섭(e2-456)
- SSH v2 활성화 최소 구성 요소(hostname+domain-name+rsa키+ssh버전2+transport input ssh, e2-522)
- IPsec tunnel 모드 사용 조건(목적지≠보안종단점, e2-458)

## 다시 볼 것
1000BASE-LX/T(정답 자체 암기 전환), control/data plane 전체 세트(e2-490/413 모두), southbound/northbound API 방향, FHRP/HSRP 세부 동작, scrypt 비밀번호, DMVPN/GETVPN.

## AI에게 확인한 것
복습 5문제 + CCNA 40문제 오답 전체 Claude에게 채점·개념 설명 요청. 1000BASE 문제는 같은 날 두 번이나 틀려서 반복설명 대신 암기 전환 방식으로 바꾸기로 함.
