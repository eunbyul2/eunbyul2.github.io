---
title: "웹 서버 접속 장애의 체계적인 트러블슈팅과 재발 방지"
date: 2026-12-01 20:00:00 +0900
categories: [Infrastructure, Troubleshooting]
tags: [Linux, Network, SRE, HTTP, TCP, Troubleshooting, Monitoring]
published: true
---

# 웹 서버 접속 장애의 체계적인 트러블슈팅과 재발 방지

웹 서버에 접속할 수 없다는 증상만으로 웹 서버 자체에 문제가 있다고 판단할 수는 없다. 사용자의 요청이 서비스에 도달하기까지 DNS, 네트워크, TCP, TLS, HTTP, 웹 서버 및 백엔드 애플리케이션 등 여러 구성 요소가 관여하기 때문이다.

장애 대응 과정에서 명령어를 실행하고 서비스를 복구하는 것도 중요하지만, 왜 해당 명령어를 실행하는지, 그 결과로 어떤 사실을 확인할 수 있는지, 장애 원인이 다른 구성 요소에 어떤 영향을 미치는지 이해해야 이후 유사한 장애에도 대응할 수 있다.

이번 글에서는 Google SRE의 Effective Troubleshooting을 기반으로 장애 분석 방법론을 정리하고, 계층별 트러블슈팅 전략을 웹 서버 접속 장애에 적용한다. 마지막으로 반복적인 진단 작업을 자동화하고 재발을 방지하기 위한 방향을 살펴본다.

## 1. Troubleshooting

### 1.1 트러블슈팅의 개념

트러블슈팅은 시스템의 비정상적인 동작을 관찰하고, 가능한 원인을 가설로 설정한 뒤 증거를 통해 검증하면서 문제를 해결하는 과정이다. 단순히 오류를 제거하거나 서비스를 재시작하는 것과는 구분된다.

Google SRE에서는 효과적인 트러블슈팅에 두 가지 지식이 필요하다고 설명한다.

| 구분 | 설명 | 웹 서버 장애 적용 |
|---|---|---|
| Generic troubleshooting knowledge | 특정 시스템에 종속되지 않는 문제 해결 방법 | 가설 수립, 검증, 범위 축소 |
| System-specific knowledge | 해당 시스템의 구조 및 정상 동작에 대한 지식 | Linux, DNS, TCP/IP, TLS, Nginx, HTTP |

예를 들어 `ss` 명령어를 알고 있더라도 TCP Listening Socket의 의미를 이해하지 못하면 출력 결과를 장애 분석에 활용하기 어렵다. 반대로 TCP 동작을 이해하더라도 체계적인 조사 절차가 없으면 불필요한 점검을 반복할 수 있다.

### 1.2 복구와 원인 해결의 차이

| 용어 | 의미 |
|---|---|
| Symptom | 사용자가 관찰하는 장애 증상 |
| Proximate Cause | 증상을 직접 발생시킨 원인 |
| Root Cause / Contributing Factors | 장애를 발생시키거나 악화한 근본적인 요인 |
| Mitigation | 장애의 영향 최소화 |
| Recovery | 서비스 정상 동작 복구 |
| Remediation | 확인된 문제에 대한 개선 |
| Prevention | 동일하거나 유사한 장애의 재발 방지 |

가령 프로세스가 OOM으로 종료되어 웹 서버 접속이 실패했다면, 프로세스를 재시작하는 것은 복구이고 메모리 누수나 부적절한 메모리 제한을 개선하는 것은 원인 해결이다. 가용 메모리와 OOM 이벤트를 모니터링하는 것은 조기 탐지에 해당한다. 실제 장애에서는 단일 근본 원인보다 여러 기여 요인이 결합하는 경우도 있다.

## 2. Google SRE — Effective Troubleshooting

### 2.1 Theory: 가설 연역법(Hypothetico-Deductive Method)

Google SRE는 트러블슈팅을 가설 연역법의 적용으로 설명한다. 시스템에 대한 지식과 관찰 결과를 바탕으로 가능한 원인을 생각하고, 그 가설이 맞다면 나타나야 할 결과를 예측한 뒤 검증한다.

예를 들어 HTTP 접속에서 Connection refused가 발생했다면 다음과 같이 접근할 수 있다.

| 단계 | 예시 |
|---|---|
| Observation | TCP 연결이 거부되었다. |
| Hypothesis | 목적지 포트에 Listening Socket이 없을 수 있다. |
| Prediction | 해당 주소와 포트의 Listening Socket이 확인되지 않을 것이다. |
| Test | 서버에서 `ss -lntp`를 실행한다. |
| Result | Listening Socket이 존재한다면 해당 가설을 수정한다. |
| Next hypothesis | 바인딩 주소 불일치, 연결 거부 정책, 잘못된 목적지 등을 조사한다. |

가설이 틀렸다는 결과도 조사 범위를 줄이는 증거다. 단, 관찰 시점이나 테스트 조건이 다르면 가설을 완전히 배제할 수 없는 경우도 있다.

### 2.2 Problem Report — 장애 보고

장애 보고에는 정상적으로 기대되는 동작, 실제 관찰된 동작, 재현 방법이 포함되어야 한다. 추가로 발생 시각, 대상 URL, 사용자 영향 범위, 최근 변경 사항을 기록하면 도움이 된다.

예를 들어 단순히 '웹 서버가 안 된다'고 보고하는 것보다 '특정 HTTPS URL에서 HTTP 502가 발생하며 내부 접속 여부는 아직 확인되지 않았다'고 보고하면 초기 조사 범위를 좁힐 수 있다.

### 2.3 Triage — 장애 분류 및 초기 대응

장애의 심각도와 영향 범위를 평가한다. 특정 사용자에게만 발생하는지, 일부 API에만 발생하는지, 전체 서비스가 중단되었는지 구분한다.

대규모 장애에서는 근본 원인 분석을 완료하기 전에 장애 서버를 트래픽 경로에서 제외하거나 안전한 롤백을 수행하는 등 서비스 영향 완화가 우선될 수 있다. 이때 가능한 범위에서 장애 시점의 로그와 시스템 상태를 보존해야 한다.

### 2.4 Examine — 시스템 상태 조사

| 정보 | 확인 목적 | 예시 |
|---|---|---|
| Metrics | 시간에 따른 상태 및 성능 변화 | CPU, 메모리, 오류율, 응답 시간 |
| Logs | 특정 시점의 이벤트 및 오류 | journalctl, Nginx access/error log |
| Traces | 요청이 여러 구성 요소를 통과하는 경로 | OpenTelemetry, 분산 트레이싱 |
| Current State | 현재 시스템의 구성 및 실행 상태 | ip, ss, systemctl, df |

현재 상태만 확인해서는 이미 종료된 간헐적 장애를 설명하기 어려울 수 있다. 시간에 따른 기록과 요청 단위 추적 정보를 함께 활용해야 한다.

### 2.5 Diagnose — 가설 수립 및 장애 범위 축소

- **Simplify and Reduce:** 시스템을 구성 요소 및 인터페이스 단위로 나누어 입력과 출력을 확인한다. 프록시를 우회해 백엔드에 직접 요청하는 것이 한 예다.
- **Ask What, Where, and Why:** 무엇이 발생했는지, 어느 구간에서 발생했는지, 왜 발생했는지 반복적으로 조사한다.
- **What Touched It Last:** 최근 배포, 설정, 인증서, 방화벽, 데이터 및 트래픽 특성의 변화를 확인한다. 시간상 일치한다는 사실만으로 원인을 확정하지 않는다.
- **Specific Diagnoses:** 서비스 특성에 맞는 진단 도구와 자동화 스크립트를 구축한다.

### 2.6 Test and Treat — 가설 검증 및 조치

가능성이 높은 가설부터 검증하되 테스트의 위험성과 비용을 함께 고려한다. 조회 및 안전한 테스트 요청을 우선 활용하고, 시스템 변경이 필요하면 영향 범위와 원복 방법을 확인한다.

테스트는 실제 장애 조건과 최대한 일치해야 한다. 관리자 PC에서는 접속이 되더라도 실제 사용자의 네트워크에서는 방화벽 정책에 따라 실패할 수 있다. 또한 디버그 로그를 활성화하는 행위 자체가 서버 부하에 영향을 줄 수도 있다.

수행한 테스트, 시각, 관찰 결과, 변경 사항을 기록해야 한다.

### 2.7 Negative Results Are Magic

예상과 다른 결과는 실패가 아니라 새로운 정보다. 예를 들어 TCP 연결이 성공했다면 해당 시점과 경로에서 TCP 연결 자체가 불가능하다는 가설은 배제할 수 있다. 다만 다른 요청이나 백엔드 구간까지 정상이라는 의미는 아니다.

### 2.8 Cure 및 Postmortem

확인된 원인을 개선하고 동일한 조건에서 서비스가 정상인지 다시 검증한다. 이후 장애 보고서에 영향 범위, 타임라인, 증거, 원인 및 기여 요인, 복구 작업, 재발 방지 조치를 기록한다. 실제 환경에서는 복구와 원인 분석이 병행될 수 있다.

### 2.9 Common Pitfalls — 흔한 실수

| 실수 | 개선 방법 |
|---|---|
| 관련 없는 메트릭 조사 | 관찰된 증상을 설명하는 지표인지 판단 |
| 과거 장애와 동일한 원인으로 단정 | 현재 장애의 증거로 가설을 검증 |
| 상관관계와 인과관계 혼동 | 공통 원인 및 다른 가설 확인 |
| 무작정 서비스 재시작 | 가능하면 증거 보존, 영향과 복구 필요성 고려 |
| 여러 설정을 동시에 변경 | 통제된 변경과 결과 기록, 원복 가능성 확보 |

### 2.10 원문 사례에서 얻을 수 있는 교훈

Shakespeare 검색 서비스에서는 외부 모니터링을 통해 간헐적인 검색 실패를 발견했고, HTTP 502 응답에 포함된 요청 추적 헤더를 활용해 조사할 백엔드 범위를 좁혔다. 원문은 이 사례의 최종 근본 원인까지 제시하지 않는다.

App Engine 사례에서는 요청량이 정상 수준으로 돌아왔는데도 지연 시간과 CPU 사용량이 높았다. 초기에는 데이터 저장소 인덱스 문제를 의심했지만, 정적 콘텐츠도 느리다는 관찰로 가설을 수정했다. 최종적으로 보안 스캔과 기존 접근 제어 버그가 결합해 불필요한 Whitelist 객체가 누적되고 매 요청에서 이를 검사하는 문제가 확인되었다. CPU 리소스 증설은 임시 완화였고 버그 수정 및 객체 제거가 원인 해결이었다.

## 3. 계층별 Troubleshooting Strategies

### 3.1 OSI 7계층과 진단 도구

| 계층 | 장애 사례 | 주요 점검 도구 |
|---|---|---|
| L7 Application | DNS 해석 오류, HTTP 500/502, 애플리케이션 오류 | curl, dig, getent, 웹 서버 로그 |
| L6 Presentation 관련 | 데이터 표현 및 암호화 관련 오류 | openssl, curl |
| L5 Session 관련 | 세션 관리 및 연결 유지 관련 오류 | 애플리케이션 로그, 프로토콜 분석 |
| L4 Transport | TCP 연결 실패, 포트 미리스닝 | nc, ss, tcpdump |
| L3 Network | IP 주소, 라우팅, 게이트웨이 오류 | ip addr, ip route, ping, traceroute |
| L2 Data Link | ARP, MAC, VLAN 오류 | ip neigh, bridge, tcpdump |
| L1 Physical | 링크 및 물리적 연결 장애 | ethtool, ip link |

OSI는 참조 모델이다. 실제 TCP/IP 환경에서는 TLS를 L6에 정확히 고정할 수 없으며, 일반적인 HTTPS over TCP에서는 HTTP와 TCP 사이에서 동작한다. DNS 역시 L7 프로토콜이지만 웹 서버와 별도의 통신 경로를 사용할 수 있다. 방화벽이나 프록시도 여러 계층에 걸쳐 동작한다.

### 3.2 Top-Down Troubleshooting

상위 계층에서 시작해 필요에 따라 하위 계층으로 내려가는 방식이다. 웹 서비스의 실제 접속 증상을 먼저 확인할 때 효과적이다.

```mermaid
flowchart TD
    A[HTTP 요청: curl] --> B[TLS 연결 및 인증서]
    B --> C[TCP 연결 및 소켓]
    C --> D[IP 및 Routing]
    D --> E[ARP / VLAN / Link]
```

예를 들어 HTTP 502를 수신했다면 해당 응답을 반환한 게이트웨이까지의 통신은 성립했다는 근거가 있다. 따라서 클라이언트의 물리적 연결부터 전부 확인하기보다 프록시와 백엔드 사이를 먼저 조사하는 것이 효율적이다.

Top-Down은 모든 계층을 반드시 순서대로 점검해야 한다는 뜻이 아니다. 관찰된 증상에 따라 필요한 계층으로 이동하는 것이 핵심이다.

### 3.3 Bottom-Up Troubleshooting

하위 계층에서 시작해 상위 계층으로 올라가는 방식이다. 신규 서버 구축, NIC 연결, VLAN이나 IP 설정 오류 등 기반 네트워크 문제가 의심될 때 유용하다.

```mermaid
flowchart TD
    A[Link: ip link / ethtool] --> B[IP: ip addr]
    B --> C[Routing: ip route]
    C --> D[Neighbor: ip neigh]
    D --> E[TCP: nc / ss]
    E --> F[HTTP: curl]
```

위 순서는 실제 Linux 진단에 맞춘 예시이며 엄격한 OSI 계층 순서 자체는 아니다. Neighbor 확인은 L2/L3 경계에 해당하며 라우팅 결과에 따라 다음 홉이 정해진다.

| 명령어 | 확인하는 대상 | 장애 분석 목적 |
|---|---|---|
| `ip -br link` | 인터페이스, MAC, 링크 상태 | 인터페이스 활성화 여부 |
| `ip -br addr` | IPv4/IPv6 주소 및 Prefix | 주소 할당 및 서브넷 확인 |
| `ip route` | 라우팅 테이블 | 목적지로 가는 경로 확인 |
| `ip route get <IP>` | 특정 목적지에 대한 경로 선택 | 실제 선택될 인터페이스와 Next-hop 확인 |
| `ip neigh` | Next-hop IP와 링크 계층 주소 매핑 | ARP/NDP 해석 상태 확인 |
| `ping` | ICMP Echo 요청과 응답 | IP 수준의 도달 가능성 확인 |

인터페이스가 UP이라고 해서 IP 주소, 라우팅, 외부 통신까지 정상인 것은 아니다. `ip neigh`의 STALE도 그 자체로 장애가 아니며, 지속적인 INCOMPLETE 또는 FAILED는 조사할 필요가 있다. Ping 실패 역시 ICMP 차단 때문에 발생할 수 있다.

### 3.4 Divide and Conquer Troubleshooting

중간 계층이나 컴포넌트를 먼저 점검하고 결과에 따라 조사 범위를 양분하는 방식이다.

```mermaid
flowchart TD
    A[TCP 포트 연결 확인: nc] --> B{연결 성공?}
    B -->|Yes| C[TLS / HTTP / Application 조사]
    B -->|No| D[Listening Socket / Firewall / Routing 조사]
```

서비스 아키텍처에도 적용할 수 있다. Client → Load Balancer → Reverse Proxy → Backend → Database 구조에서 Reverse Proxy와 Backend 사이를 직접 점검하면 조사 범위를 줄일 수 있다. 단, Host 헤더, 인증, URL, 출발지 네트워크 등 실제 요청 조건과의 차이를 고려해야 한다.

### 3.5 세 가지 전략 비교

| 구분 | Top-Down | Bottom-Up | Divide and Conquer |
|---|---|---|---|
| 시작 지점 | 애플리케이션 | 물리 및 네트워크 | 중간 계층 또는 컴포넌트 |
| 대표 도구 | curl | ip link, ip route | nc, ss |
| 조사 방향 | 상위 → 하위 | 하위 → 상위 | 결과에 따라 양방향 |
| 장점 | 사용자 증상 중심 | 기반 연결 상태 검증 | 빠른 범위 축소 |
| 단점 | 기반 문제 확인이 늦어질 수 있음 | 불필요한 하위 계층 조사 | 적절한 분기 지점 선정에 지식 필요 |
| 적합한 상황 | 웹 서비스, API 장애 | 신규 서버, 네트워크 장애 | 복합적인 시스템 장애 |

실제 운영에서는 세 가지 전략을 혼합한다. 처음 curl로 증상을 확인한 뒤 TCP 또는 백엔드 연결을 기준으로 범위를 좁히고, 필요하면 하위 네트워크까지 조사한다.

## 4. Web Request Lifecycle — 정상적인 웹 요청 처리 과정

새로운 HTTPS over TCP 연결을 기준으로 다음과 같은 과정이 진행된다. HTTP/3는 QUIC/UDP를 사용하므로 이 TCP 중심 설명과 다르다.

```mermaid
sequenceDiagram
    participant C as Client
    participant D as DNS Resolver
    participant W as Web Server / Proxy
    participant B as Backend
    C->>D: 도메인 해석 요청
    D-->>C: IP 주소
    C->>W: SYN
    W-->>C: SYN-ACK
    C->>W: ACK
    C->>W: TLS Handshake
    C->>W: HTTP Request
    W->>B: Upstream Request (필요한 경우)
    B-->>W: Response
    W-->>C: HTTP Response
```

### 4.1 DNS Resolution

도메인 이름을 IP 주소로 변환한다. 로컬 캐시 및 hosts 파일 등 시스템 이름 해석 정책이 사용될 수 있으므로 반드시 매 요청마다 외부 DNS 질의가 발생하는 것은 아니다.

### 4.2 TCP Connection

TCP는 SYN, SYN-ACK, ACK를 교환해 연결을 수립한다. 목적지 IP와 포트가 필요하며 서버에서는 연결을 받을 Listening Socket이 존재해야 한다.

Linux 애플리케이션은 일반적으로 `socket()`으로 소켓을 생성하고 `bind()`로 주소와 포트를 연결한 뒤 `listen()`으로 연결을 대기하고 `accept()`로 연결된 소켓을 얻는다. 웹 서버가 실행 중이어도 잘못된 주소에 바인딩되어 있으면 외부 요청을 수신하지 못할 수 있다.

### 4.3 TLS Handshake

HTTPS에서는 일반적으로 TCP 연결 이후 TLS Handshake를 수행한다. 서버 인증서 검증, 암호화 매개변수 협상 등이 이루어진다. 인증서 만료, 호스트 이름 불일치, 신뢰 체인 문제 등이 연결 실패로 이어질 수 있다.

### 4.4 HTTP Request / Response

클라이언트가 HTTP 요청을 전송하고 웹 서버가 응답한다. Reverse Proxy 구성에서는 웹 서버가 별도의 연결을 통해 백엔드에 요청을 전달할 수 있다. 클라이언트와 프록시 사이가 정상이어도 프록시와 백엔드 사이가 실패할 수 있다.

## 5. 웹 서버 접속 장애의 초기 진단

### 5.1 curl을 먼저 실행하는 이유

```bash
curl -v --connect-timeout 5 --max-time 10 https://web.example.com/
```

`curl -v`는 DNS 해석, 연결 시도, TCP 연결, TLS 협상, HTTP 요청 및 응답에 관한 정보를 제공한다. 출력 형식은 버전과 환경에 따라 달라질 수 있다.

| 관찰된 출력 | 확인 가능한 사실 | 아직 확인되지 않은 원인 |
|---|---|---|
| Could not resolve host | 호스트 이름 해석 실패 | DNS 서버, 로컬 설정, 잘못된 도메인 |
| Connection refused | 연결 거부 | 포트 미리스닝, REJECT 정책, 잘못된 대상 |
| Connection timed out | 연결 단계에서 제한 시간 초과 | 패킷 차단, 경로 오류, 서버 응답 실패 |
| SSL certificate problem | 인증서 검증 실패 | 만료, 이름 불일치, CA 신뢰 문제 |
| HTTP 502 | 게이트웨이가 정상적인 업스트림 응답을 얻지 못함 | 백엔드 중지, 네트워크, 응답 형식 오류 |

오류 메시지는 조사 시작점이지 근본 원인의 확정 결과가 아니다. 특히 curl의 일반적인 timeout 오류는 DNS, TCP, TLS, HTTP 처리 등 여러 단계에서 발생할 수 있으므로 verbose 출력과 시간 지표로 구분해야 한다.

### 5.2 증상에 따른 조사 흐름

```mermaid
flowchart TD
    A[장애 보고 및 영향 범위 확인] --> B[curl -v로 증상 재현]
    B --> C{실패 단계}
    C -->|DNS| D[이름 해석 및 DNS 서버 조사]
    C -->|TCP| E[포트 / 소켓 / 방화벽 / 라우팅 조사]
    C -->|TLS| F[인증서 / SNI / 신뢰 체인 조사]
    C -->|HTTP| G[상태 코드 / 웹 서버 / 백엔드 조사]
    C -->|성공 또는 지연| H[간헐 장애 / 응답 내용 / 성능 조사]
    D --> I[가설 검증 및 조치]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[동일한 조건에서 재검증]
    J --> K[원인 분석 및 재발 방지]
```

## 6. 장애 유형별 분석 방법

아래 내용은 일반적인 Linux 및 Nginx 환경을 가정한 진단 예시이며 실제 장애 실측 결과가 아니다. 도메인과 IP 주소는 예시이므로 실제 대상에 맞게 변경해야 한다.

### 6.1 DNS 해석 실패

**관찰:** `Could not resolve host`.

**가설:** 도메인 레코드가 없거나, Resolver 설정 또는 DNS 서버와의 통신에 문제가 있다.

```bash
getent ahosts web.example.com
dig web.example.com
resolvectl status
```

`getent`는 시스템 이름 해석 정책을 따르는 결과를 확인하고, `dig`는 DNS 질의 결과를 확인한다. 두 결과가 다르면 hosts 파일, NSS 정책, DNS 설정 등의 차이를 조사한다. `resolvectl`은 systemd-resolved를 사용하는 환경에 해당한다.

정확한 서비스 IP를 알고 있다면 다음 명령으로 DNS 해석을 우회할 수 있다.

```bash
curl -v --resolve web.example.com:443:192.0.2.10 https://web.example.com/
```

도메인, HTTP Host 및 TLS SNI를 유지하면서 지정된 IP로 연결한다. 우회 시 정상이라면 이름 해석 또는 DNS가 반환한 주소의 문제가 유력해진다.

### 6.2 Connection refused

**관찰:** TCP 연결이 즉시 거부된다.

**가설:** 목적지 포트를 수신하는 소켓이 없거나 방화벽 또는 중간 장비가 연결을 거부한다.

클라이언트에서 TCP 연결을 확인한다.

```bash
nc -vz -w 3 web.example.com 80
```

서버에서는 소켓과 프로세스 상태를 확인한다.

```bash
sudo ss -lntp
systemctl status nginx --no-pager
journalctl -u nginx -n 100 --no-pager
```

`ss`는 커널의 소켓 상태, `systemctl`은 서비스 상태, `journalctl`은 서비스 이벤트와 종료 원인을 조사하는 데 사용한다.

`127.0.0.1:80`은 로컬 Loopback에만 바인딩된 상태이고, `0.0.0.0:80`은 모든 IPv4 로컬 주소를 대상으로 수신하는 상태다. 포트가 열려 있어도 실제 패킷이 해당 주소까지 도달할 수 있는지는 별도로 확인해야 한다.

### 6.3 Connection timeout

**관찰:** TCP 연결 단계에서 제한 시간 내 연결이 수립되지 않는다.

**가설:** 방화벽 DROP, 라우팅 문제, 패킷 손실, 반환 경로 오류 등이 존재한다.

```bash
ip route get 192.0.2.10
nc -vz -w 3 192.0.2.10 80
```

대상 서버의 적절한 인터페이스에서 권한을 확보한 후 패킷을 관찰한다.

```bash
sudo tcpdump -ni any 'tcp port 80'
```

| 관찰 | 다음 조사 방향 |
|---|---|
| 클라이언트에서 SYN을 보냈지만 서버에서 관찰되지 않음 | 중간 네트워크, 방화벽, 캡처 위치 확인 |
| 서버에서 SYN 수신 후 SYN-ACK 미송신 | 서버 방화벽, 소켓 및 커널 상태 조사 |
| 서버에서 SYN-ACK 송신했지만 클라이언트 미수신 | 반환 경로 및 중간 필터링 조사 |
| TCP 연결 이후 요청 처리 지연 | HTTP, 백엔드, 리소스 병목 조사 |

패킷 캡처 지점과 필터가 적절한지 먼저 확인한다. 패킷이 관찰되지 않았다는 사실만으로 특정 장비가 차단했다고 확정할 수 없다.

### 6.4 TLS 인증서 오류

**관찰:** HTTPS 연결에서 인증서 검증이 실패한다.

```bash
openssl s_client -connect web.example.com:443 \
  -servername web.example.com \
  -verify_hostname web.example.com \
  -verify_return_error </dev/null
```

인증서 유효기간, 호스트 이름, 신뢰 체인, 서버가 실제 제공하는 인증서를 확인한다. SNI를 올바르게 지정해야 가상 호스팅 환경에서 의도한 인증서를 검사할 수 있다.

인증서 검증을 생략하는 `curl -k`는 정상 복구 방법이 아니다. 검증을 우회하더라도 원인을 해결한 것은 아니기 때문이다.

### 6.5 HTTP 502 / 503 / 504

| 상태 코드 | 의미 | 주요 조사 대상 |
|---|---|---|
| 502 Bad Gateway | 게이트웨이가 유효한 업스트림 응답을 얻지 못함 | 백엔드 주소, 포트, 프로세스, 응답 프로토콜 |
| 503 Service Unavailable | 현재 요청을 처리할 수 없음 | 과부하, 점검 상태, 정상 백엔드 유무 |
| 504 Gateway Timeout | 게이트웨이가 업스트림 응답을 적시에 얻지 못함 | 백엔드 지연, DB, 네트워크, Timeout 설정 |

```bash
sudo tail -n 100 /var/log/nginx/error.log
sudo tail -n 100 /var/log/nginx/access.log
curl -v --max-time 5 http://127.0.0.1:8080/health
```

백엔드 주소와 로그 경로는 실제 설정에 맞게 변경한다. 백엔드에 직접 요청하여 실패하면 해당 컴포넌트와 의존 서비스에 집중하고, 성공하면 프록시 설정 및 실제 요청 조건의 차이를 조사한다.

### 6.6 시스템 리소스 장애

서비스 프로세스와 포트가 정상이라도 리소스 부족으로 요청 처리가 지연되거나 실패할 수 있다.

| 리소스 | 명령어 | 확인 목적 |
|---|---|---|
| CPU | top, vmstat | CPU 사용률, 실행 대기 |
| Memory | free -h, journalctl -k | 가용 메모리, OOM 이벤트 |
| Disk | df -h | 파일시스템 사용량 |
| Inode | df -i | 파일 생성에 필요한 inode 고갈 여부 |
| Disk I/O | iostat -xz 1 | I/O 지연 및 포화 |
| Network | ip -s link, ss -s | 인터페이스 오류, 소켓 상태 |
| File Descriptor | /proc/<PID>/limits | 프로세스의 FD 제한 |

`iostat`은 sysstat 패키지가 필요할 수 있다. 높은 사용률 자체가 원인임을 의미하지 않으므로 장애 시점, 요청량, 프로세스별 사용량 및 로그와 함께 분석한다.

## 7. Failure Propagation — 장애의 연쇄적 영향

장애가 관찰되는 계층과 실제 원인이 존재하는 계층은 다를 수 있다.

### 7.1 웹 서버 프로세스 종료

```mermaid
flowchart TD
    A[Nginx 프로세스 종료] --> B[Listening Socket 해제]
    B --> C[해당 주소 및 포트에 수신 소켓 없음]
    C --> D[TCP SYN에 RST 응답]
    D --> E[Connection refused]
    E --> F[웹 서비스 접속 실패]
```

다른 프로세스가 같은 주소와 포트를 수신하지 않고 방화벽이 패킷을 차단하지 않는 일반적인 조건을 가정한다. 실제 운영에서는 프로세스가 왜 종료되었는지도 조사해야 한다.

### 7.2 방화벽 DROP

```mermaid
flowchart TD
    A[방화벽에서 SYN 패킷 DROP] --> B[SYN-ACK 응답 없음]
    B --> C[클라이언트 SYN 재전송]
    C --> D[연결 제한 시간 초과]
    D --> E[Connection timeout]
```

웹 서버와 Listening Socket이 정상이어도 네트워크 정책 때문에 접속이 실패할 수 있다.

### 7.3 백엔드 연결 실패

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Reverse Proxy
    participant B as Backend
    C->>P: TCP 연결 및 HTTP 요청 성공
    P->>B: TCP 연결 시도
    B-->>P: RST (포트 미리스닝 예시)
    P-->>C: HTTP 502 Bad Gateway
```

백엔드 구간의 L4 연결 실패가 사용자에게는 L7 HTTP 오류로 나타난다. 따라서 오류가 표출된 위치만으로 실제 장애 위치를 판단하면 안 된다.

### 7.4 세 가지 장애 비교

| 항목 | 프로세스 종료 | 방화벽 DROP | 백엔드 종료 |
|---|---|---|---|
| 웹 서버 프로세스 | 중지 | 정상 | 정상 |
| 웹 서버 Listening Socket | 없음 | 존재 | 존재 |
| 클라이언트 TCP 연결 | 거부 | Timeout | 성공 |
| HTTP 응답 | 없음 | 없음 | 502 가능 |
| 우선 진단 도구 | ss, systemctl, journalctl | tcpdump, 방화벽 정책, ip route | error.log, 백엔드 curl 및 ss |

위 결과는 각각의 장애 조건을 독립적으로 가정한 예상 결과다.

## 8. 장애 재발 방지 및 자동화 설계

### 8.1 Black-box / White-box Monitoring

| 구분 | Black-box | White-box |
|---|---|---|
| 관점 | 서비스 외부 동작 | 시스템 내부 상태 |
| 질문 | 사용자가 서비스를 정상적으로 이용할 수 있는가? | 내부 구성 요소가 어떤 상태인가? |
| 점검 | HTTP 상태, 응답 내용, 응답 시간 | 프로세스, 소켓, CPU, 메모리, 디스크 |
| 한계 | 내부 원인을 직접 파악하기 어려움 | 실제 사용자 요청 성공을 보장하지 않음 |

서버 내부의 localhost 점검만으로 외부 접속 경로의 장애를 탐지할 수는 없다. 사용자와 유사한 네트워크 위치의 외부 Probe와 서버 내부 점검을 함께 활용하는 것이 효과적이다.

### 8.2 USE 및 RED Method

USE는 리소스의 Utilization(사용률), Saturation(포화), Errors(오류)를 확인하는 방법이다. RED는 서비스 요청의 Rate(요청률), Errors(오류), Duration(처리 시간)을 관찰하는 방법이다. Google SRE의 Four Golden Signals는 Latency, Traffic, Errors, Saturation이다.

주기적으로 curl을 실행하는 단일 Probe만으로 전체 서비스의 요청률이나 오류율을 측정할 수는 없다. 이를 위해서는 서버 메트릭 또는 전체 요청 로그가 필요하다.

### 8.3 자동화의 목적

| 장애 원인 또는 문제 | 자동화 및 개선 방안 |
|---|---|
| 웹 서버 비정상 종료 | 프로세스 점검, 종료 로그 수집, 원인 개선, 제한적 재시작 정책 |
| DNS / 네트워크 장애 | 외부 HTTP Probe, 변경 후 연결 검증 |
| 인증서 만료 | 만료 전 경고, 갱신 자동화 및 갱신 결과 검증 |
| 설정 오류 | 배포 전 설정 검증, 변경 이력 및 롤백 절차 |
| 디스크 / inode 부족 | 임계치 경고, 로그 보존 정책 |
| 백엔드 장애 | 실제 요청 경로 Health Check, 의존 서비스 모니터링 |
| 간헐 장애 | 장애 시점의 진단 정보 및 시간 기록 |

장애 탐지와 자동 복구는 재발 방지 자체와 동일하지 않다. 근본 원인을 개선하는 작업과 함께 적용해야 한다.

### 8.4 쉘 스크립트 설계 방향

스크립트는 다음과 같이 구성할 수 있다.

```mermaid
flowchart TD
    A[주기적인 Health Check] --> B[HTTP 요청 및 결과 수집]
    B --> C{정상 응답?}
    C -->|No| D[Exit Code와 HTTP 상태 분류]
    D --> E[관련 진단 정보 수집 및 알림]
    C -->|Yes| F[정상 상태 기록]
    A --> G[디스크 / inode / 인증서 임계치 점검]
    G --> H[위험 징후 사전 경고]
```

curl의 Exit Code와 HTTP Status Code는 서로 다르다. 기본 옵션에서 HTTP 502를 정상적으로 수신했다면 curl 자체는 Exit Code 0을 반환할 수 있다.

| curl Exit Code | 의미 |
|---|---|
| 0 | curl 작업 성공 |
| 6 | 호스트 이름 해석 실패 |
| 7 | 대상 연결 실패 |
| 22 | --fail 계열 옵션 사용 시 HTTP 오류 |
| 28 | 작업 제한 시간 초과 |
| 35 | TLS 연결 오류 |
| 60 | 서버 인증서 검증 실패 |

스크립트 구현에서는 두 값을 독립적으로 평가하고, 오류 유형별로 필요한 진단 정보를 수집하도록 구성한다. 운영 적용 시에는 외부 및 내부 실행 위치, 중복 알림 억제, 권한, 실행 제한 시간, 로그 보존, 임계치, 민감정보 보호를 고려해야 한다.

이번 글에서는 방법론과 설계 방향까지만 정리하며 실제 쉘 스크립트 구현 및 장애 재현 검증은 별도의 실습 문서에서 다룬다.

## 9. 웹 서버 장애 대응 Runbook

다음 표는 Google SRE의 원칙과 계층별 전략을 결합하여 재구성한 절차다. 고정된 명령어 실행 순서가 아니라 관찰 결과에 따른 의사결정 기준으로 사용한다.

| 단계 | 확인 사항 | 결과에 따른 다음 행동 |
|---|---|---|
| 1. Problem Report / Triage | 발생 시각, URL, 실제 오류, 영향 범위 | 긴급한 경우 서비스 완화 우선 |
| 2. Localize | curl로 실패 단계 확인 | DNS, TCP, TLS, HTTP 중 조사 범위 선정 |
| 3. Hypothesize | 증상에 부합하는 가능한 원인 | 가능성과 위험도를 고려해 우선순위 설정 |
| 4. Verify | 계층별 도구와 로그로 가설 검증 | 틀린 가설 수정 및 추가 조사 |
| 5. Mitigate / Recover | 통제된 복구 및 변경 | 동일 조건에서 사용자 요청 재검증 |
| 6. Analyze | 직접 원인, 근본 원인 및 기여 요인 | 확인된 사실과 미확인 사항 구분 |
| 7. Prevent | 원인 개선, 모니터링, 자동화 | 재발 방지 조치 검증 및 기록 |

## 10. 결론

웹 서버 접속 장애는 반드시 웹 서버 프로세스의 문제만을 의미하지 않는다. 정상적인 요청 처리 과정과 시스템 구조를 이해하고, 사용자가 관찰한 증상으로부터 가설을 세워 각 계층 및 구성 요소를 검증해야 한다.

Top-Down, Bottom-Up, Divide and Conquer는 각각 독립적으로 고정된 절차가 아니라 장애 범위를 좁히기 위한 전략이다. Google SRE의 가설 기반 방법론과 결합하여 상황에 맞게 사용하면 불필요한 진단 작업을 줄일 수 있다.

트러블슈팅에서 중요한 것은 명령어 실행 자체가 아니라 해당 명령어를 실행하는 이유와 결과를 통해 무엇을 판단할 수 있는지 이해하는 것이다. 나아가 서비스 복구와 근본 원인 해결을 구분하고, 반복적인 점검 및 증거 수집을 자동화하여 운영 안정성을 개선해야 한다.

## References

- [Google SRE — Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) : 가설 연역법, 장애 분류, 진단 및 검증, 사후 분석.
- [Google SRE — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) : Black-box/White-box Monitoring, Four Golden Signals.
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html) : TCP 연결과 Reset.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) : HTTP 상태 코드와 의미.
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) : TLS 프로토콜.
- [Everything curl](https://everything.curl.dev/) : 연결 과정과 curl 활용.
- [curl Exit Codes](https://everything.curl.dev/cmdline/exitcode.html) : curl 종료 코드.
- [Linux socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) : Linux 소켓 인터페이스.
- [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html) : 웹 서버와 Reverse Proxy.
- [Brendan Gregg — USE Method](https://www.brendangregg.com/usemethod.html) : 리소스 분석 방법론.
- [Grafana — The RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/) : 서비스 요청 관측 방법론.
