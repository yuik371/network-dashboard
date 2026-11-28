# network-dashboard

> **빡충이가 빡쳐버려가지고 만든 레파지토리 - NNNNNN번째 ㅋ**

## 1. 프로젝트 배경 및 문제 상황 정의

대학 연구실 PC로 홈페이지 서버(`dblab.ut.ac.kr`)를 올려서 잘 쓰고 있었는데, 어느 날 갑자기 외부 접속이 먹통이 되어버림.  
빡쳐서 학교 전산정보원에 항의 전화를 걸었더니 돌아온 레전드 답변:

> *"원래 학교 전산망은 트래픽 튀거나 이상 징후 보이면 IP 차단하는 게 정상입니다."*  
> *"그럼 **서버 다운(차단)되기 전에 미리 알려주는 기능**을 만드시면 되잖아요."*  
> *"학생 소프트웨어학과 다니고, 요즘 뭐 챗지피티니 뭐니 그게 다 만들어주잖음!!"*  
> *"학생한테 공인 IP 인바운드 포트를 열어줄 순 없습니다. 그거 열어줬다가 학교 전산망에 누가 공격 들어오면 책임지실 겁니까?"*

술 먹다가 서버 내려간 거 확인하고 꼭지가 제대로 돌아버려서, **"그래, 전산원이 자르기 전에 내가 먼저 트래픽 째려보고 알람 띄운다"**는 생각과 **전산정보원이 이기나 빡대가리 벌레충이 이기나 함 보자**는 마인드로 직접 깎아 만든 **연구실 동일 망(LAN) 실시간 패킷 & 트래픽 감시 대시보드**입니다.

### 📡 번외: 처참한 교내 네트워크(`Wi_KNUT`) 실태
* 교내 공용 와이파이(`Wi_KNUT`)는 평일이든 주말이든 트래픽 감당이 안 되는지 평균 속도가 **15Mbps** 수준에 수시로 끊김.
* 심지어 전공 실습 시간에 소프트웨어 하나 설치하려고 하면 속도가 **3~4Mbps**까지 처박히는 대환장 파티가 벌어짐.
* 이런 인프라를 방치하면서, 정작 연구실 서버 관리 문제는 *"당신 소웨과잖아? 챗지피티한테 상의해서 직접 만들어보세요"*라며 학생한테 떠넘기는 현실에 현타가 와서 직접 네트워크 패킷부터 대역폭까지 다 까보려고 만듦.

*(※ 레파지토리 리드미 꼴이 이 모양인 이유: 술 마시고 짰기 때문 ㅋ, 꼭지가 돌아버려서, 대학 연구실에서 현타와서, 무슨 지네가 해결해야 하는 걸 챗지피티한테 상의해서 만들어보세요. 당신 소웨과잖아?)*
<img width="236" height="254" alt="image" src="https://github.com/user-attachments/assets/46be6552-7417-4e82-a4be-3cbb1609881c" />

---

## 2. 주요 특징

* **스위치 포트 미러링 권한 불필요:** 전산원이 권한을 줄 리가 없으므로, 스위치 설정 없이 동일 서브넷 내 Windows PC들의 통신 및 트래픽 상태를 추적합니다.
* **연결된 PC 자동 검지 (ARP / Network Scan):** 연구실 망에 물려 있는 PC들을 자동으로 스캔해 호스트 목록과 활성 상태를 실시간으로 띄웁니다.
* **PC별 트래픽 양 측정 및 임계치 알람:** 전산원이 IP를 차단하기 전에 트래픽 급증(Spike)을 먼저 감지하고 경고(Webhook/디스코드/슬랙 등)를 날립니다.
* **출발지·목적지 IP 상세 패킷 분석:** 어떤 PC가 어느 외부/내부 IP와 어떤 프로토콜(TCP/UDP/ICMP 등)로 얼마나 패킷을 주고받는지 실시간 로그로 까봅니다.
* **초경량 Python(FastAPI) 단일 백엔드:** Nginx 같은 거추장스러운 웹 서버 없이 파이썬 백엔드 하나로 API와 실시간 웹 대시보드를 동시에 서빙합니다.

---

## 3. 프로젝트 아키텍처 및 워크플로우

```text
[연구실 동일 서브넷 (Windows 10/11 PCs)]
       │
       ├── (1) ARP 스캔 & 패킷 캡처 (Npcap + Scapy / Psutil)
       ▼
[모니터링 메인 서버 (Python + FastAPI)]
       │
       ├── (2) PC별 송수신 바이트 집계 & 출발지/목적지 IP 파싱
       ├── (3) 트래픽 임계치 초과 시 전산원 차단 전 선제 알람 발송
       ▼
[실시간 웹 대시보드 (WebSocket / Chart.js)] ──▶ 관리자(빡충이) 브라우저 모니터링
```

1. **Host Discovery:** 동일 대역(Subnet) 내 ARP 브로드캐스트 및 패킷 스니핑을 통해 현재 살아있는 연구실 PC의 IP와 MAC 주소를 자동 수집합니다.
2. **Packet Sniffing:** `Npcap` 드라이버를 통해 NIC(랜카드)를 오가는 패킷의 헤더(`Src IP`, `Dst IP`, `Protocol`, `Payload Length`)를 실시간으로 추출합니다.
3. **Anomaly Alert:** 특정 IP의 아웃바운드/인바운드 패킷이 설정된 임계치를 넘기면 전산정보원 방화벽이 작동하기 전에 즉시 알림을 트리거합니다.
4. **Visualization:** 수집된 데이터를 `FastAPI`의 WebSocket을 통해 프론트엔드 대시보드로 0.5~1초 단위로 스트리밍합니다.

---

## 4. 디렉터리 구조

```text
network-dashboard/
 ├── main.py                  # FastAPI 메인 서버 및 WebSocket 엔드포인트
 ├── requirements.txt         # 파이썬 의존성 패키지 목록
 ├── core/
 │    ├── sniffer.py          # Scapy 기반 실시간 패킷 캡처 및 IP 분석 모듈
 │    ├── scanner.py          # 동일 네트워크 망 연결 PC 자동 탐지 모듈
 │    └── notifier.py         # 트래픽 급증 시 알람 전송 (Discord / Slack 등)
 └── static/
      ├── index.html          # 실시간 모니터링 대시보드 UI
      ├── style.css           # 다크모드 기반 대시보드 스타일시트
      └── app.js              # WebSocket 데이터 수신 및 차트 렌더링
```

---

## 5. 설치 및 준비

### 사전 요구사항 (Windows 필수)
Windows 환경에서 로우 레벨(Low-level) 패킷을 캡처하기 위해 **Npcap** 설치가 반드시 필요합니다.
1. [Npcap 공식 사이트](https://npcap.com)에서 최신 인스톨러 다운로드 및 설치
2. 설치 시 **`Install Npcap in WinPcap API-compatible Mode`** 옵션 체크 필수

### 파이썬 환경 세팅
```powershell
# 1. 레파지토리 클론
git clone https://github.com
cd network-dashboard

# 2. 가상환경 생성 및 활성화
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. 필수 패키지 설치
pip install -r requirements.txt
```

---

## 6. 사용 방법

패킷 스니핑 권한 및 웹 서버 포트 바인딩을 위해 **관리자 권한 PowerShell**에서 실행합니다.

```powershell
# 서버 실행 (기본 포트: 80 또는 8000)
python main.py
```

실행 후 웹 브라우저에서 아래 주소로 접속합니다.
* 로컬 접속: `http://localhost`
* 연구실 도메인 접속: `http://ut.ac.kr` *(인바운드 살아있을 때 기준 ㅋ)*

---

## 7. 스크립트 상세 설명

* **`main.py`**: `FastAPI` 애플리케이션의 진입점입니다. 백그라운드 스레드로 패킷 스니퍼를 구동하고, `static/` 경로의 대시보드 화면을 서빙하며 WebSocket으로 실시간 패킷 통계를 브로드캐스팅합니다.
* **`core/scanner.py`**: `scapy.all.arping`을 이용해 지정된 서브넷 대역(`192.168.x.x/24` 등)에 주기적으로 ARP 요청을 보내 새로 연결되거나 끊긴 Windows PC를 자동으로 리스트업합니다.
* **`core/sniffer.py`**: `AsyncSniffer`를 활용하여 비동기로 패킷을 낚아챕니다. 각 패킷의 출발지 IP(`IP.src`), 목적지 IP(`IP.dst`), 포트 번호, 패킷 크기를 파싱하여 메모리 내 링 버퍼(Ring Buffer)에 집계합니다.
* **`core/notifier.py`**: 단위 시간(예: 10초)당 패킷 수(PPS) 또는 대역폭(Mbps)이 지정한 한계치를 돌파할 경우, 학교 전산망 차단 룰에 걸리기 전에 웹훅(Webhook)으로 경고 메시지를 발송합니다.

---

## 8. 라이선스

본 프로젝트는 **MIT 라이선스**를 따릅니다. (전산원 관계자분들도 갖다 쓰셔도 됩니다 ㅋ)

---

## 9. 참고 기술 (Referenced Technologies)

* **[FastAPI](https://tiangolo.com)**: 초고속 비동기 파이썬 웹 프레임워크 및 WebSocket 통신
* **[Scapy](https://scapy.net)**: 파이썬 기반 패킷 조작, 스니핑 및 ARP 네트워크 스캐닝
* **[Npcap](https://npcap.com)**: Windows 환경 패킷 캡처 드라이버 및 라이브러리
* **[Uvicorn](https://uvicorn.org)**: ASGI 웹 서버 구현체
* **[Chart.js](https://chartjs.org)**: 실시간 트래픽 시계열 그래프 시각화
