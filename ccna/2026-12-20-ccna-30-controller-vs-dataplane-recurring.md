# 2026-12-20 (일, 야간1일차)

## 한 일
- 오픽 데일리 3문제
- 네트워크관리사 2급 실기 복습 (유튜브 강의)
- 복습 15분
- CCNA 영어 문제 30문제 (새 문제 20 + 복습 10) — **8/30 (27%)**

## 반복 오답 (여러 번째 틀림 — 집중 필요)

### 1. Controller-based networking의 핵심 (e2-490)
"컨트롤러는 SDN 아키텍처의 **중앙 집중식 관리 지점**" (정답 A)이 맞다. 오늘도 "데이터 플레인을 중앙화한다"를 골라서 틀림.
- **control plane(두뇌, 의사결정)**: SDN에서는 컨트롤러로 중앙 집중화됨
- **data plane(실제 패킷 포워딩)**: 속도 때문에 각 스위치/라우터에 그대로 분산되어 남아있음
- → "중앙화되는 건 control plane이지 data plane이 아니다"를 계속 반대로 고르는 패턴. 다음에도 이 문제 보이면 "데이터 플레인"이 들어간 보기는 일단 의심할 것.

### 2. FHRP의 목적 (e2-50)
정답: "활성 게이트웨이에서 **투명한(transparent) 장애조치**를 제공해 가용성을 높인다."
- FHRP(HSRP/VRRP/GLBP)는 라우팅 레벨(RIB/CEF) 백업이 아니라 **첫 홉(게이트웨이) 레벨**에서, 호스트가 눈치채지 못하게(투명하게) 가상 IP/MAC을 다른 라우터가 이어받는 것. "ARP로 경로 제공", "RIB의 보조 경로", "CEF 백업 경로"는 전부 다른 계층 얘기라 오답.

### 3. REST API GET 파라미터 위치 (e2-53)
정답: **URI**. GET 요청은 바디가 없고(관례상), 쿼리 파라미터는 URL 뒤에 `?key=value` 형태로 붙는다. "요청 바디/헤더/인증" 전부 오답.

### 4. DMVPN/GETVPN — 대규모 지사 연결 (e2-86)
정답: **DMVPN + GETVPN**. 지사가 많고 대규모일 때 Cisco 권장:
- DMVPN: 허브-스포크를 동적으로 맺어주고 필요시 스포크 간 터널도 자동 생성 → 지사 수 늘어나도 수동 설정 부담 적음
- GETVPN: 터널 오버헤드 없이 그룹 암호화(주로 MPLS 사설망 위에서) → 대규모에 적합
- site-to-site VPN 단독은 지사마다 수동 설정이라 확장성 낮음, IPsec 원격접속/clientless VPN은 "개인 원격 사용자"용이라 지사 간 연결과 무관.

### 5. 사설 IP를 쓰는 이유 (e2-84)
정답: **B(계층적으로 정리된 서브넷 구성) + E(글로벌 라우팅 테이블에서 로컬 주소를 분리)**.
사설 IP(RFC1918)는 인터넷에 라우팅되지 않는 주소라서, "내부 구조를 조직적으로 나누는 것"과 "글로벌 라우팅 테이블을 가볍게 유지하는 것"이 진짜 목적. "민감 데이터 은닉", "유지보수 비용 절감", "ISP를 통한 보안 라우팅"은 공식적인 이유가 아님(보안은 NAT/사설IP의 부수효과일 뿐 목적이 아님).

### 6. 1000BASE-LX vs 1000BASE-T 공통점 (e2-364)
정답: **데이터링크 헤더/트레일러 포맷이 같다**. 둘 다 기가비트 이더넷(802.3) 표준이라 매체(광/구리)가 달라도 이더넷 프레임 포맷은 동일하게 씀. LX는 광케이블(LC 커넥터, 최대 5km), T는 UTP(RJ-45, 최대 100m)라 커넥터·거리는 전혀 다름.

### 7. local DB 계정 중 가장 강력한 비밀번호 설정 (e2-518)
정답: **`username engineer2 algorithm-type scrypt secret test2021`**.
- `secret`류는 항상 해시 저장(5=MD5, 8=PBKDF2, 9/scrypt=가장 강력)
- `password`류는 `service password-encryption` 없으면 평문, 있어도 type 7(가역적, 취약)
- `secret 4`는 과거 결함 있어 Cisco가 폐기한 해시
- → "가장 강력"이라는 단어가 나오면 scrypt(algorithm-type scrypt secret)를 먼저 떠올릴 것

## 오늘 새로 틀린 것 (핵심만)
- **ARP spoofing 방어 설정(e2-547)**: DHCP snooping(전역+vlan) + 업링크 포트에 `ip dhcp snooping trust`와 `ip arp inspection trust`를 같이 걸어야 함(DAI는 DHCP snooping 바인딩 테이블을 근거로 검증하므로 snooping이 먼저 켜져 있어야 함).
- **WLC 관리 연결 중 MITM 취약(e2-484)**: Telnet — 평문 전송 + 서버 인증 없음.
- **QoS 마킹이 바꾸는 필드(e2-492)**: DSCP(IPv4 ToS 필드를 재정의해서 씀). ECN·체크섬 아님.
- **전용회선(leased line)의 장점(e2-304)**: 설정이 단순함(상시 연결, point-to-point라 주소해석/협상 불필요). 저렴함이 아니라 오히려 비쌈.
- **콘솔/VTY 비밀번호 설정 문법(e2-546)**: `line con 0`(띄어쓰기 주의), `line vty 0 15` 아래 각각 `password ...` + `login` 둘 다 필요.
- **L3 스위치의 기능(e2-303)**: 서로 다른 VLAN 간 트래픽을 IP 기반으로 라우팅한다(inter-VLAN routing).
- **AAA 비교(e2-555)**: Authentication=신원 확인, Accounting=서비스 사용 추적, Authorization=접근 제어(오늘 보기는 이 셋을 서로 바꿔서 냄).
- **포트 보안 static MAC + VLAN 지정(e2-541)**: `switchport port-security mac-address aabb.cc00.1234 vlan 4`처럼 VLAN까지 명시해야 함(음성+데이터 멀티 VLAN 포트라서).
- **JSON 배열 속 한 줄의 의미(e2-486)**: `[` `]` 전체가 array, 그 안의 `{...}` 하나하나가 object. 2번째 줄은 object.
- **OSPF DR/BDR 제거(e2-302)**: `ip ospf network point-to-point`로 바꾸면 DR/BDR 선출이 없어지고(`FULL/-`) 헬로/데드 타이머도 더 빨라짐 — 원하는 결과(Dead Time 단축 + DR 없음)와 일치.
- **SSID 특징(e2-338)**: 문자/숫자/특수문자 다 가능한 그냥 이름 문자열. PoE·스니핑 방지·파일공유와 무관.
- **정적 경로 longest prefix match(e2-540)**: 목적지 172.16.153.154에 대해 `122.16.153.0/24`(첫 옥텟이 172 아님)와 `172.16.153.153/32`(마지막 옥텟이 다름)는 애초에 매치 안 됨 — 실제 매치되는 것 중 가장 긴 `/16`(172.16.0.0/16) → 10.56.22.23.
- **MFA 최소 조건(e2-487)**: 서로 다른 인증 범주(아는 것+가진 것) 조합이어야 함 → 복잡한 비밀번호(아는 것) + TOTP(가진 것). 지문+얼굴, PIN+비번은 같은 범주라 MFA 아님.
- **플로팅 백업 정적경로(e2-349)**: R3 쪽 AD는 그대로 두고, R2 경로에 기본(1)보다 큰 AD(예: 10)를 줘서 평소엔 안 쓰다가 R3 죽으면 쓰이게.

## 다시 볼 것
controller-based networking(control vs data plane 중앙화 주체), FHRP 목적, REST GET 파라미터 위치, DMVPN/GETVPN 용도, 사설 IP 목적, 1000BASE 공통점, strongest password 명령 — 전부 반복 오답이라 다음 복습에 최우선으로 다시 나올 예정.

## AI에게 확인한 것
오늘 24개 오답 전부에 대해 Claude에게 왜 틀렸는지 개념부터 설명을 요청해 확인함.
