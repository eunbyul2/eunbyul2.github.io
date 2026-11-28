---
layout: post
title: "[Cilium Up&Running] Chapter 1. Why Cilium?"
date: 2026-11-28 19:57:00 +0900
categories: [Kubernetes, Cilium]
tags: [cilium, ebpf, kubernetes, networking]
published: true
---

## Chapter 1. Why Cilium?

Kubernetes는 Google의 내부 클러스터 관리 시스템인 Borg의 경험을 바탕으로 개발되었으며, 2014년 오픈소스로 공개되었다. 이후 단순한 컨테이너 오케스트레이션 도구를 넘어 클라우드 네이티브 애플리케이션을 운영하기 위한 표준 플랫폼으로 발전했다.

애플리케이션은 Bare Metal, VM, Container 등 실행 환경과 관계없이 다음과 같은 네트워크 및 보안 요구사항을 가진다.

- IP 주소 할당 및 애플리케이션 간 통신
- 외부 네트워크 접근(Outbound) 및 외부에서의 접근(Inbound)
- 전송 중인 데이터와 저장된 데이터 보호
- 복원력(Resiliency) 및 고가용성(High Availability)
- 규제 및 컴플라이언스 요구사항 충족
- 운영 및 트러블슈팅을 위한 가시성 확보

기존 네트워크 기술도 이러한 요구사항을 충족해 왔다. 하지만 Kubernetes 환경에서는 Pod가 지속적으로 생성, 삭제 및 교체되고, 마이크로서비스 간에 수많은 일시적인 연결(Ephemeral Connection)이 발생한다.

즉, 새로운 네트워크 요구사항이 생겼다기보다 **기존 요구사항을 훨씬 더 동적이고 대규모인 환경에서 충족해야 한다는 점**이 중요하다.

## 2. From Early CNIs to Modern Datapaths

### CNI(Container Network Interface)

CNI는 컨테이너 네트워크 구성을 위한 표준 명세이다. Kubernetes 환경에서는 컨테이너 런타임이 CNI Plugin을 호출하여 Pod의 네트워크 인터페이스와 IP 주소 등을 구성한다.

| 구현체 | 주요 특징 |
| --- | --- |
| Flannel | 기본적인 Pod 간 연결성 제공 |
| Weave Net | 여러 호스트에 분산된 컨테이너 간 연결 제공 |
| Calico | Network Policy 집행 및 BGP 기반 경로 배포 |

초기 Kubernetes 네트워킹에서는 패킷 필터링, NAT, Service Load Balancing 등을 위해 기존 Linux 네트워크 스택과 iptables를 활용했다.

### iptables의 한계

iptables는 Linux 커널의 Netfilter를 기반으로 패킷 처리 규칙을 설정하는 도구이다.

Kubernetes에서는 Pod와 Service가 변경될 때 관련 규칙도 갱신해야 한다. 클러스터 규모가 커지면 규칙 갱신과 탐색에 따른 비용이 증가할 수 있다.

### eBPF의 등장

Kubernetes가 공개된 2014년에는 eBPF도 등장했다. eBPF는 커널 모듈을 작성하거나 커널 자체를 다시 컴파일하지 않고도 Linux 커널의 특정 지점에서 사용자 정의 프로그램을 실행할 수 있도록 하는 기술이다.

- BPF Program: 커널에서 실행되는 처리 로직
- BPF Map: 프로그램의 데이터 및 상태를 저장하고 공유하는 자료구조
- Verifier: 프로그램 로드 시 실행 안전성을 검증하는 구성 요소
- Hook: 특정 이벤트에서 프로그램을 실행하기 위한 연결 지점

교재에서는 eBPF를 웹 브라우저의 JavaScript에 비유한다. 기존 시스템 자체를 수정하지 않고도 프로그래밍을 통해 동작을 확장할 수 있다는 공통점 때문이다.

| 활용 분야 | 대표 사례 |
| --- | --- |
| Networking | Cilium |
| Load Balancing | Meta의 Katran |
| Runtime Security | Tetragon |
| Observability | Hubble |
| Performance Profiling | Flame Graph를 활용한 성능 분석 |

Kubernetes는 동적인 워크로드에 대응할 수 있는 네트워크 및 보안 기술이 필요했고, eBPF는 이를 구현할 수 있는 기반을 제공했다.

## 3. Cilium: Origins and Evolution

Cilium은 2015년 12월 첫 번째 커밋을 시작으로 개발되었다. 초기 목표는 eBPF 기반의 확장 가능한 컨테이너 네트워킹 및 보안 Datapath를 구축하는 것이었다.

이후 Kubernetes와의 통합을 중심으로 발전하면서 Cluster Mesh, Transparent Encryption, Hubble, Sidecarless Service Mesh 등의 기능이 추가되었다.

### Industry Adoption

교재에서는 주요 클라우드 제공업체의 도입 사례로 GKE Dataplane V2, EKS Anywhere, Azure CNI powered by Cilium을 소개한다. DigitalOcean과 Alibaba Cloud 등도 Cilium을 채택했다.

이러한 사례는 Cilium이 대규모 클라우드 환경에서도 활용되는 네트워크 기술로 발전했음을 보여준다.

### Becoming a CNCF Graduated Project

Cilium은 2023년 CNCF Graduated 프로젝트가 되었다. CNCF Graduation은 기술적 성숙도뿐만 아니라 거버넌스, 보안 프로세스, 다양한 조직의 기여 및 지속 가능한 커뮤니티 등을 평가하는 단계이다.

### An Open Source Success Story

Cilium은 다양한 기업과 개인 개발자의 기여를 통해 발전하는 오픈소스 프로젝트이다. 새로운 기능과 설계는 CFP(Cilium Feature Proposal)를 통해 공개적으로 논의된다.

## 4. Cilium's Use Cases

Cilium은 Networking, Security, Observability를 제공하는 모듈형 플랫폼이다. 모든 기능을 활성화할 필요는 없으며, 기본적인 CNI로 시작하여 필요한 기능을 추가할 수 있다.

### 4.1. Networking with Cilium as a CNI

Cilium의 기본적인 역할은 Kubernetes의 Network Fabric으로 동작하는 것이다. Network Fabric은 여러 노드와 워크로드를 연결하는 네트워크 기반 구조를 의미한다.

![Figure 1-1. Cilium as a network fabric](/img/study-Cilium_Up_Running/figure-1-1.png)

- Intranode Communication: 동일한 노드에 존재하는 Pod 간 통신. 일반적으로 노드 내부에서 처리된다.
- Internode Communication: 서로 다른 노드에 존재하는 Pod 간 통신. 기반 네트워크를 통해 패킷을 전달한다.

각 Pod의 `eth0`와 노드의 `eth0`는 서로 다른 Network Namespace에 존재할 수 있는 별개의 인터페이스이다.

Cilium은 노드 간 통신을 위해 Overlay 또는 Native Routing 방식을 사용할 수 있다.

| 구분 | 설명 |
| --- | --- |
| Tunnel Routing | VXLAN, Geneve 등을 이용하여 원래 패킷을 캡슐화하고 전달 |
| Native Routing | 기반 네트워크의 라우팅을 활용하여 Pod IP 패킷 전달 |
| IPAM | Pod에서 사용할 IP 주소의 할당 및 관리 |

이러한 네트워크 연결을 eBPF 기반 Datapath를 중심으로 구현한다.

### 4.2. Ingress and Gateway API

Kubernetes 내부 애플리케이션을 외부에서 접근할 수 있도록 하기 위해 Ingress가 도입되었다. 이후 기존 Ingress의 한계를 보완하기 위해 보다 유연하고 표준화된 Gateway API가 등장했다.

Cilium은 Ingress와 Gateway API를 모두 지원하며, L7 처리에는 Envoy Proxy를 활용한다.

![Figure 1-2. Cilium Gateway API support](/img/study-Cilium_Up_Running/figure-1-2.png)

교재의 그림에서는 다음과 같은 트래픽 처리 방식을 보여준다.

| 요청 | 처리 방식 |
| --- | --- |
| `/foo` | foo-service로 전달 |
| `/bar` | bar-service로 전달 |
| `/app` | app 99%, app-beta 1%로 분산 |
| olddomain.net | newdomain.net으로 HTTP 302 Redirect |
| gRPC 요청 | ProductCatalogService로 전달 |

가중치 기반 트래픽 분산은 신규 버전에 일부 요청만 전달하는 Canary Deployment에도 활용할 수 있다.

### 4.3. Service Mesh Without the Sidecars

Service Mesh는 서비스 간 통신에 필요한 암호화, 로드밸런싱, 트래픽 제어 및 관측 기능 등을 제공한다.

기존 Service Mesh는 각 애플리케이션 Pod에 Envoy와 같은 Proxy를 Sidecar Container로 추가하는 방식이 일반적이었다. 이 방식은 Pod 수가 증가할수록 리소스 사용량과 운영 복잡성이 증가할 수 있다.

![Figure 1-3. The sidecarless service mesh model](/img/study-Cilium_Up_Running/figure-1-3.png)

| 구분 | Sidecar 방식 | Cilium Sidecarless 방식 |
| --- | --- | --- |
| Proxy 위치 | 각 Pod 내부 | Node 수준 |
| 네트워크 처리 | Proxy 중심 | eBPF와 Envoy 활용 |
| 관리 단위 | Pod별 Proxy | Node 수준 Proxy |

Cilium은 가능한 L3/L4 처리를 eBPF Datapath에서 수행하고, L7 처리가 필요한 경우 Node 수준의 Envoy를 활용한다.

**Sidecarless는 Proxyless와 동일한 의미가 아니다.** 각 애플리케이션 Pod에 Proxy를 별도로 삽입하지 않는다는 의미이다.

### 4.4. Multicluster Networking and Load Balancing

고가용성, 재해 복구, 지리적 분산 등을 위해 여러 Kubernetes 클러스터를 운영하는 경우 Cilium Cluster Mesh를 활용할 수 있다.

Cluster Mesh는 클러스터 간 연결성, Service Discovery 및 East-West Load Balancing을 제공한다.

![Figure 1-4. Multicluster networking with Cilium Cluster Mesh](/img/study-Cilium_Up_Running/figure-1-4.png)

교재의 그림에서는 Cluster 2의 Backend에 장애가 발생했을 때 Cluster 1의 정상 Backend로 요청을 전달하는 Failover 구조를 보여준다. 이를 위해서는 서비스 공유 및 적절한 Affinity 설정이 필요하다.

또한 Cilium은 kube-proxy의 Service Load Balancing 기능을 eBPF 기반으로 대체할 수 있으며, Maglev와 같은 로드밸런싱 알고리즘을 지원한다. Maglev는 Backend 구성이 변경될 때 기존 매핑의 변경을 줄이는 Consistent Hashing 기반 알고리즘이다.

### 4.5. Interconnectivity with the Wider Network

Kubernetes 내부 애플리케이션에 외부 네트워크에서 접근하려면 해당 Service IP까지 도달할 수 있는 경로가 필요하다.

Cilium은 BGP(Border Gateway Protocol)를 통해 외부 Router 또는 ToR(Top-of-Rack) 장비에 Service IP 등의 경로 정보를 광고할 수 있다.

![Figure 1-5. Cilium's built-in BGP support](/img/study-Cilium_Up_Running/figure-1-5.png)

그림에서는 Node 1과 Node 2가 외부 Router에 `172.18.255.200/32`, `172.18.255.201/32`의 경로를 광고한다. 실제 Backend는 Node 3과 Node 4에 존재한다.

외부 Router는 광고받은 경로를 이용하여 Node 1 또는 Node 2로 패킷을 전달하고, Cilium Datapath는 적절한 Backend로 트래픽을 전달한다.

즉, BGP는 도달 가능한 경로를 알려주는 역할이며 실제 Service Backend 선택은 로드밸런싱 기능이 담당한다.

### 4.6. Firewalling and Network Policy

Kubernetes NetworkPolicy는 Pod 간 접근을 제어할 수 있지만 기본적으로 L3/L4 수준의 정책을 제공한다.

Cilium은 Kubernetes NetworkPolicy를 eBPF 기반으로 집행하며, 자체 CRD인 CiliumNetworkPolicy를 통해 확장된 정책을 제공한다.

| 구분 | Kubernetes NetworkPolicy | CiliumNetworkPolicy |
| --- | --- | --- |
| 정책 계층 | L3/L4 | L3/L4/L7 |
| IP 및 Port 기반 정책 | 지원 | 지원 |
| Label 기반 정책 | 지원 | 지원 |
| HTTP Method 및 Path 정책 | 미지원 | 지원 |
| FQDN 기반 정책 | 미지원 | 지원 |

Cilium은 보안 관련 Kubernetes Label 집합을 기반으로 Security Identity를 할당한다. 따라서 Pod IP가 변경되더라도 워크로드의 정체성을 기준으로 정책을 적용할 수 있다.

### 4.7. Encryption and Secure Connectivity

Cilium은 IPsec 또는 WireGuard를 이용한 Transparent Encryption을 지원한다.

![Figure 1-6. Cilium Transparent Encryption](/img/study-Cilium_Up_Running/figure-1-6.png)

서로 다른 노드에 존재하는 Frontend와 Backend가 통신할 때 송신 노드에서 트래픽을 암호화하고, 수신 노드에서 복호화한다.

애플리케이션 코드 변경 없이 네트워크 트래픽을 보호할 수 있기 때문에 Transparent Encryption이라고 부른다. WireGuard를 사용하는 경우 Cilium이 키 관리를 자동화한다.

단, 노드 간 네트워크 암호화는 애플리케이션 수준의 TLS와 보호 범위가 다르므로 TLS를 반드시 대체하는 것은 아니다.

### 4.8. Observability with Hubble

Hubble은 Cilium에 통합된 eBPF 기반의 분산형 네트워크 관측 시스템이다.

Hubble을 통해 다음과 같은 정보를 확인할 수 있다.

- Pod 및 Service 간 네트워크 Flow
- Kubernetes Namespace 및 Security Identity
- 네트워크 정책에 의한 허용 및 차단 결과
- Packet Drop 및 관련 원인
- 서비스 간 통신 관계

Hubble CLI 또는 UI를 통해 정보를 확인할 수 있으며, Prometheus와 Grafana를 연동하여 Metrics를 수집하고 시각화할 수도 있다.

## 5. Looking Ahead

Cilium은 기존 마이크로서비스 환경을 넘어 다양한 인프라 요구사항에 대응하는 방향으로 발전하고 있다.

| 발전 방향 | 주요 내용 |
| --- | --- |
| AI/ML Infrastructure | GPU 워크로드의 높은 처리량 및 낮은 지연 시간 요구에 대응 |
| KubeVirt | Kubernetes에서 실행되는 VM의 네트워킹 및 보안 |
| netkit | 기존 veth 기반 네트워킹의 처리 오버헤드 개선 |
| eBPF for Windows | Linux 이외의 운영체제로 eBPF 활용 범위 확장 |

교재에서는 ByteDance의 netkit 도입 후 처리량이 약 10% 증가했다고 보고된 사례도 소개한다. 이는 특정 환경의 사례이며 모든 환경에서 동일한 개선을 보장하는 것은 아니다.

## 6. 정리

Chapter 1에서는 Cilium이 등장하게 된 배경과 주요 활용 사례를 살펴보았다.

Kubernetes의 동적인 워크로드 환경에서는 기존 네트워크 방식의 규칙 관리 및 확장성 문제가 발생할 수 있다. Cilium은 eBPF 기반의 프로그래밍 가능한 Datapath를 활용하여 이러한 문제에 대응하며, 다음 세 가지 영역을 하나의 플랫폼에서 제공한다.

- **Networking**: Pod 연결, Service Load Balancing, Gateway API, Cluster Mesh, BGP
- **Security**: Network Policy, Security Identity, Transparent Encryption
- **Observability**: Hubble을 통한 네트워크 Flow 및 정책 처리 결과 관측

다음 Chapter 2에서는 Cilium Agent, Operator, CNI Plugin, BPF Program 및 Map 등 이러한 기능을 구현하는 내부 구성 요소에 대해 알아볼 예정이다.
