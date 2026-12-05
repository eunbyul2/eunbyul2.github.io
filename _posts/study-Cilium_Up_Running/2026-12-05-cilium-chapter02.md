---
layout: post
title: "[Cilium Up&Running] Chapter 2. Inside Cilium"
date: 2026-12-05 17:56:00 +0900
categories: [Kubernetes, Cilium]
tags: [cilium, ebpf, kubernetes, networking]
published: true
---

# [Cilium Up & Running] Chapter 2. Inside Cilium


## 1. Cilium at a Glance

![Figure 2-1. How all the Cilium components work together](img/study-Cilium_Up_Running/figure-2-1.png)

*Figure 2-1. Cilium 컴포넌트 간 상호작용*

Cilium은 각 컴포넌트가 특정 책임을 담당하는 모듈형 아키텍처(Modular Architecture)를 가진다.

| 컴포넌트 | 주요 역할 |
| --- | --- |
| Cilium Agent | 노드별 네트워크 상태 및 eBPF Datapath 관리 |
| Cilium CNI Plugin | Pod의 네트워크 연결 및 초기 구성 |
| Cilium Operator | 클러스터 수준의 리소스 관리 및 IPAM |
| eBPF Programs | 커널 내부의 패킷 처리, 정책 집행, 로드밸런싱 |
| eBPF Maps | 정책, 연결 상태, Service Backend 등 공유 데이터 저장 |
| Cilium CLI | 설치, 설정, 운영 및 트러블슈팅 |
| Envoy Proxy | HTTP 등 애플리케이션 계층 트래픽 처리 |
| DNS Proxy | DNS 요청 및 응답 관찰, FQDN 기반 정책 지원 |
| Hubble | 노드 및 클러스터 단위 네트워크 관찰 |
| Cluster Mesh API Server | 클러스터 간 Service 및 Endpoint 정보 공유 |

### Control Plane과 Data Plane

Cilium의 구조를 이해하려면 네트워크의 상태를 관리하는 영역과 실제 트래픽을 처리하는 영역을 구분해야 한다.

| 구분 | Control Plane | Data Plane |
| --- | --- | --- |
| 역할 | 네트워크 상태 및 정책 관리 | 실제 트래픽 처리 |
| 대표 구성 요소 | Cilium Agent, Operator | eBPF Programs, 필요한 경우 Proxy |
| 주요 작업 | 리소스 감시, 상태 동기화, 정책 구성 | 패킷 전달, 차단, NAT, 로드밸런싱 |
| 실행 영역 | 주로 User Space | Kernel Space 및 User Space Proxy |

예를 들어 NetworkPolicy가 생성되면 Agent는 Kubernetes API를 통해 변경 사항을 감지하고 Datapath에 필요한 정책 상태를 구성한다. 이후 실제 패킷이 발생하면 커널의 eBPF 프로그램이 해당 정책을 참조하여 통신을 처리한다.

즉, Cilium Agent가 모든 패킷을 직접 처리하는 것이 아니라, Agent가 구성한 Datapath가 실제 패킷 처리를 담당한다.

## 2. The Cilium Agent

Cilium Agent(cilium-agent)는 Cilium의 핵심 컴포넌트로, 일반적으로 DaemonSet 형태로 각 노드에서 실행된다.

Kubernetes 노드는 각각 독립적인 Linux Kernel을 가지고 있기 때문에 노드별 네트워크 인터페이스, eBPF 프로그램 및 Map을 관리하는 Agent가 필요하다.

![Figure 2-2. Cilium agent lifecycle responsibilities](img/study-Cilium_Up_Running/figure-2-2.png)

*Figure 2-2. Cilium Agent의 주요 책임*

Agent는 호스트의 네트워크 구성 및 커널 자원을 관리해야 하므로 일반적인 애플리케이션보다 높은 시스템 권한으로 실행된다. Agent 자체는 User Space에서 실행되고, Agent가 로드한 eBPF 프로그램은 Kernel Space에서 실행된다.

### 2.1 Installing the CNI Plugin

Cilium 배포 및 초기화 과정에서 각 노드의 호스트 파일시스템에 CNI 설정 파일과 실행 파일을 설치한다.

| 경로 | 역할 |
| --- | --- |
| `/etc/cni/net.d/` | CNI 설정 파일 디렉터리 |
| `/etc/cni/net.d/05-cilium.conflist` | Cilium CNI 설정 파일 예시 |
| `/opt/cni/bin/` | CNI 실행 파일 디렉터리 |
| `/opt/cni/bin/cilium-cni` | Cilium CNI 실행 파일 |

Container Runtime이 Pod 네트워크를 구성할 때 호스트에 설치된 CNI 실행 파일을 호출할 수 있도록 준비하는 과정이다. 실제 설치 작업은 배포 구성에 따라 Init Container 등이 담당할 수 있다.

### 2.2 Loading eBPF Programs and Maps

Agent는 노드의 Linux Kernel에 필요한 eBPF 프로그램을 로드하고, 관련 Map을 생성하거나 갱신한다.

eBPF 프로그램은 Network Policy Enforcement, NAT, Connection Tracking, Service Load Balancing 등의 기능을 수행하며, Transparent Encryption이 활성화된 경우 WireGuard 또는 IPsec 등의 기능과 연계할 수 있다.

Agent는 Service Backend, Security Identity 등의 변경 사항을 Map에 반영하고, eBPF 프로그램은 이러한 정보를 사용하여 패킷을 처리한다.

### 2.3 Reconciling Kubernetes State

Reconciliation은 목표 상태(Desired State)와 실제 상태(Current State)를 일치시키기 위한 지속적인 조정 과정이다.

Cilium Agent는 kube-apiserver를 통해 Pod, Service, EndpointSlice, NetworkPolicy 및 Cilium Custom Resource 등의 변경을 감시하고, 그 결과를 실제 Datapath에 반영한다.

예를 들어 Service의 Backend Pod가 추가되면 다음과 같은 과정이 발생한다.

1. 새로운 Pod가 Service의 사용 가능한 Backend가 된다.
2. EndpointSlice 등의 정보가 변경된다.
3. Cilium Agent가 변경 사항을 감지한다.
4. 관련 Load Balancing Map을 갱신한다.
5. 이후 새로운 연결은 갱신된 Backend 정보를 이용할 수 있다.

모든 리소스를 매번 처음부터 조회하는 대신 Kubernetes의 List/Watch 등의 메커니즘을 활용하여 변경 사항을 효율적으로 반영한다.

### 2.4 Applying Configuration

Cilium의 설정은 `cilium-config` ConfigMap 및 기능별 Custom Resource 등을 통해 제공된다.

- ConfigMap: 클러스터 수준의 기본 동작 설정
- CRD(CustomResourceDefinition): 새로운 API 리소스 종류를 정의하는 명세
- Custom Resource: CRD로 정의된 실제 설정 또는 정책 객체

Helm으로 설치하는 경우 Helm Values는 ConfigMap, DaemonSet 등 다양한 Kubernetes 리소스로 렌더링된다. 모든 설정이 ConfigMap에 저장되는 것은 아니며, 설정 변경 시 Agent 재시작이 필요한 경우도 있다.

### 2.5 Exposing Debugging and Troubleshooting Interfaces

Cilium Agent Pod 내부에서는 `cilium-dbg`를 사용하여 해당 노드의 상세 상태를 확인할 수 있다.

| 명령어 | 확인 대상 |
| --- | --- |
| `cilium-dbg status` | Agent의 상태 |
| `cilium-dbg endpoint list` | 노드에서 관리하는 Endpoint |
| `cilium-dbg service list` | Service 및 Backend 정보 |
| `cilium-dbg bpf lb list` | eBPF Load Balancing Map |
| `cilium-dbg bpf ipcache list` | IP 및 Identity 관련 정보 |

Cilium 1.15 이전에는 Agent 내부의 디버깅 도구도 `cilium`이라는 이름을 사용했으므로 오래된 문서를 읽을 때 주의해야 한다.

## 3. The Cilium CNI Plugin

CNI(Container Network Interface)는 Container Runtime과 네트워크 플러그인 간의 연동 방식을 정의하는 표준이다. Cilium CNI Plugin은 이 표준을 구현하여 Kubernetes Pod의 네트워크 연결을 구성한다.

Cilium 전체와 `cilium-cni` 바이너리는 구분해야 한다. CNI Plugin은 Pod 네트워크를 구성하는 컴포넌트이며, 지속적인 네트워크 상태 관리와 실제 패킷 처리는 Agent와 Datapath가 담당한다.

### 3.1 CRI와 CNI

| 구분 | CRI | CNI |
| --- | --- | --- |
| 전체 명칭 | Container Runtime Interface | Container Network Interface |
| 연결 대상 | kubelet과 Container Runtime | Container Runtime과 Network Plugin |
| 주요 역할 | Pod Sandbox 및 컨테이너 관리 | 네트워크 연결 및 해제 |
| 구현 예시 | containerd, CRI-O | Cilium CNI, Calico CNI |

### 3.2 CNI Operations

| Operation | 역할 |
| --- | --- |
| `ADD` | 컨테이너를 네트워크에 연결 |
| `DEL` | 컨테이너의 네트워크 연결 제거 |
| `CHECK` | 기존 네트워크 구성 상태 확인 |
| `VERSION` | 지원하는 CNI 명세 버전 반환 |

### 3.3 Pod Creation Workflow

![Figure 2-3. Pod creation workflow and CNI integration](img/study-Cilium_Up_Running/figure-2-3.png)

*Figure 2-3. Pod 생성 과정과 CNI 연동*

일반적인 containerd 및 veth 기반 환경에서 Pod가 생성되는 과정은 다음과 같다.

1. 사용자가 `kubectl apply`를 통해 Pod 생성 요청을 kube-apiserver에 전달한다.
2. kube-scheduler가 Pod를 실행할 Node를 선택하고 API에 반영한다.
3. 해당 노드의 kubelet이 자신에게 할당된 Pod를 확인한다.
4. kubelet이 CRI를 통해 Container Runtime에 Pod Sandbox 생성을 요청한다.
5. Container Runtime이 Pod의 Network Namespace를 준비하고 CNI Plugin을 호출한다.
6. CNI Plugin이 Cilium Agent와 연동하여 IP 할당, 네트워크 인터페이스 및 라우팅 구성, Endpoint 등록을 수행한다.
7. Agent가 Endpoint에 필요한 eBPF Datapath 및 정책 상태를 구성한다.

이는 일반적인 개념적 흐름이며 세부 호출 순서 및 책임 분담은 구현과 설정에 따라 달라질 수 있다.

#### Network Namespace

Network Namespace는 Linux의 네트워크 자원을 격리하는 기능이다. 각 Namespace는 독립적인 네트워크 인터페이스, IP 주소, 라우팅 테이블 및 소켓 공간 등을 가질 수 있다.

일반적인 Kubernetes Pod는 독립된 Network Namespace를 사용하며, 같은 Pod 내부의 컨테이너들은 이를 공유한다. 따라서 같은 Pod의 컨테이너는 `localhost`로 통신할 수 있다. `hostNetwork: true`인 Pod는 예외적으로 호스트의 Network Namespace를 사용한다.

#### veth pair

veth(Virtual Ethernet)는 두 개의 가상 Ethernet 인터페이스를 쌍으로 생성하는 Linux 네트워크 장치다. 한쪽에서 송신한 Ethernet Frame은 반대쪽에서 수신된다.

일반적인 Cilium veth 기반 환경에서는 한쪽 인터페이스가 Pod Network Namespace의 `eth0`로 배치되고, 반대쪽은 호스트에 `lxc...` 등의 이름으로 존재한다.

```text
Pod Network Namespace         Host Network Namespace
┌─────────────────────┐       ┌─────────────────────────┐
│ Application         │       │ Host / eBPF Datapath    │
│       │             │       │          │              │
│     eth0            │=======│        lxc...           │
└─────────────────────┘ veth  └─────────────────────────┘
```

veth pair를 통해 격리된 Pod와 호스트 사이에 네트워크 연결이 형성된다. Cilium의 모든 Datapath 모드가 반드시 veth를 사용하는 것은 아니다.

### 3.4 CNI Configuration

교재에서 소개하는 `/etc/cni/net.d/05-cilium.conflist`의 예시는 다음과 같다.

```json
{
  "cniVersion": "0.3.1",
  "name": "cilium",
  "plugins": [
    {
      "type": "cilium-cni",
      "enable-debug": false,
      "log-file": "/var/run/cilium/cilium-cni.log"
    }
  ]
}
```

| 필드 | 설명 |
| --- | --- |
| `cniVersion` | 설정에 사용되는 CNI 명세 버전 (Cilium 버전과 별개) |
| `name` | 네트워크 설정 이름 |
| `plugins` | 실행할 플러그인 목록 |
| `type` | 호출할 CNI 바이너리 종류 |
| `enable-debug` | 디버그 활성화 여부 |
| `log-file` | CNI 로그 경로 |

kind 환경에서는 다음 명령어로 설정을 확인할 수 있다.

```bash
docker exec -it kind-worker cat /etc/cni/net.d/05-cilium.conflist
```

일반적인 VM 또는 Bare Metal 환경에서는 해당 노드에 접속하여 파일을 확인한다.

### 3.5 CNI와 kube-proxy의 관계

CNI 규격의 목적은 Pod의 네트워크 연결을 구성하는 것이다. Kubernetes Service 트래픽을 Backend Pod로 전달하기 위한 규칙 관리는 전통적으로 kube-proxy가 담당한다.

Cilium은 kube-proxy replacement 기능을 통해 Service 네트워킹도 eBPF 기반으로 구현할 수 있다. 이때 `cilium-cni` 바이너리가 kube-proxy를 직접 대체하는 것이 아니라, Cilium Agent와 eBPF Datapath가 관련 기능을 제공한다.

## 4. The Cilium Operator

Cilium Operator는 개별 노드가 아닌 클러스터 수준의 조정 작업을 담당하며 Deployment 형태로 실행된다.

주요 역할은 Cilium CRD 등록 및 관련 리소스 관리, IPAM 모드에 따른 IP 주소 범위 할당, 클러스터 수준의 리소스 정리 등이다.

| 구분 | Cilium Agent | Cilium Operator |
| --- | --- | --- |
| 관리 범위 | Node Level | Cluster Level |
| 배포 형태 | DaemonSet | Deployment |
| 주요 역할 | 노드별 Datapath 및 Endpoint 관리 | 클러스터 전체 조정 |
| eBPF 프로그램 관리 | 직접 수행 | 직접 수행하지 않음 |

교재는 Operator가 CRD 등록을 관리하는 구조를 설명한다. CRD 등록과 실제 Custom Resource 생성은 구분해야 하며, 모든 Custom Resource를 Operator가 직접 생성하는 것은 아니다.

### 4.1 IPAM (IP Address Management)

IPAM은 IP 주소를 할당하고 회수하며 중복되지 않도록 관리하는 체계다.

![Figure 2-4. The Cilium operator manages IP address allocation](img/study-Cilium_Up_Running/figure-2-4.png)

*Figure 2-4. Cilium Operator의 IP 주소 할당 구조*

그림은 Cluster Pool IPAM에서의 역할 분담을 보여준다. Operator가 노드별 PodCIDR을 할당하고, Agent가 해당 범위에서 개별 Pod IP를 할당한다.

예를 들어 node1에 `10.1.1.0/24`가 할당되었다면 관련 CiliumNode 리소스는 개념적으로 다음과 같이 표현할 수 있다.

```yaml
apiVersion: cilium.io/v2
kind: CiliumNode
metadata:
  name: node1
spec:
  ipam:
    podCIDRs:
      - 10.1.1.0/24
```

Operator는 다른 노드에 할당된 범위와 중복되지 않도록 CIDR을 관리한다. Agent는 CiliumNode에서 자신의 할당 범위를 확인하고 CNI 요청 시 사용 가능한 IP를 제공한다.

`/24`는 IPv4 주소 256개를 포함하지만 예약 주소 및 노드 설정 등으로 인해 실제 할당 가능한 Pod 수는 이보다 적을 수 있다.

### 4.2 IPAM Mode에 따른 차이

Figure 2-4의 Host Scope allocator라는 표현은 노드 내부의 개별 주소 할당기를 의미한다. IPAM Mode 자체가 Kubernetes Host Scope라는 뜻은 아니다.

| 구분 | Kubernetes Host Scope | Cluster Pool |
| --- | --- | --- |
| IPAM Mode | `kubernetes` | `cluster-pool` |
| 노드별 CIDR 할당 주체 | Kubernetes | Cilium Operator |
| 저장 위치 | `Node.spec.podCIDRs` | `CiliumNode.spec.ipam.podCIDRs` |
| 개별 Pod IP 할당 | Cilium Agent | Cilium Agent |

IPAM의 세부 동작은 Chapter 4에서 다룬다.

## 5. eBPF Programs and eBPF Maps

eBPF는 Linux Kernel을 수정하거나 다시 빌드하지 않고도 지원되는 Hook Point에 프로그램을 동적으로 연결하여 커널의 동작을 확장할 수 있는 기술이다.

### 5.1 Verifier와 JIT Compiler

eBPF 프로그램은 커널에 로드될 때 Verifier의 검증을 거친다. Verifier는 메모리 접근, 포인터 사용, 프로그램 실행 경로 등이 허용된 안전성 조건을 충족하는지 확인한다.

JIT(Just-In-Time) Compiler는 지원되고 활성화된 환경에서 eBPF Bytecode를 CPU가 직접 실행할 수 있는 Native Machine Code로 변환한다. 검증 및 JIT 컴파일은 패킷이 들어올 때마다 반복되는 것이 아니다.

```text
eBPF Source Code
       ↓ Compile
eBPF Bytecode
       ↓ Load
Kernel Verifier
       ↓ Accepted
JIT Compiler (활성화 시)
       ↓
Loaded eBPF Program
       ↓ Attach
Kernel Hook Point → 이벤트 발생 시 실행
```

Verifier는 프로그램의 모든 논리 오류나 보안 취약점까지 제거해 주는 것은 아니다.

### 5.2 eBPF Programs

eBPF Program은 특정 이벤트에 의해 실행되는 사용자 정의 코드다.

- Event-driven: 연결된 Hook Point에서 이벤트가 발생하면 실행된다.
- Stateless: 개별 실행의 지역 변수 상태는 다음 실행에 자동으로 유지되지 않는다.
- Packet Processing: 패킷의 정보를 검사하고 허용된 범위에서 수정, 전달 또는 차단할 수 있다.

Cilium은 TC, XDP, cgroup Socket Hook 등 여러 커널 연결 지점을 활용할 수 있다.

### 5.3 eBPF Maps

eBPF Map은 Linux Kernel이 관리하는 데이터 구조로, User Space 프로세스와 eBPF 프로그램 또는 여러 eBPF 프로그램 사이에서 상태를 공유할 수 있도록 한다.

```text
User Space       Cilium Agent
                      ↕ Read / Write
────────────────────────────────────
Kernel Space        eBPF Maps
                  ↗          ↖
          eBPF Program A   eBPF Program B
```

Agent는 Kubernetes의 변경 사항을 Map에 반영하고, eBPF 프로그램은 패킷 처리 시 Map을 조회하거나 연결 상태 및 카운터 등을 갱신한다.

| Map의 역할 | 저장 정보 예시 |
| --- | --- |
| Endpoint | Endpoint IP 및 인터페이스 관련 정보 |
| IP Cache | IP 주소와 Security Identity의 관계 |
| Policy | 허용되는 통신 정책 |
| Load Balancing | Service 및 Backend 정보 |
| Connection Tracking | 연결 상태 |
| NAT | 주소 및 포트 변환 상태 |

eBPF Program을 Stateless Microservice, eBPF Map을 공유 상태 저장소에 비유할 수 있다. 다만 Map은 일반적인 영구 저장용 데이터베이스와는 다르다.

### 5.4 eBPF 기반 Datapath의 주요 기능

| 기능 | 설명 |
| --- | --- |
| Connection Tracking | 연결 상태를 추적하여 기존 연결 및 응답 트래픽 등을 식별 |
| NAT | 출발지 또는 목적지 주소와 포트를 변환 |
| Service Load Balancing | Service 트래픽을 적절한 Backend로 전달 |
| Network Policy Enforcement | IP, Port, Protocol, Security Identity 등을 기반으로 정책 집행 |
| Observability | 네트워크 이벤트 및 통계 정보 제공 |

개별 eBPF 프로그램 실행이 Stateless하더라도 Connection Tracking Map에 연결 상태를 저장하면 Stateful Inspection을 구현할 수 있다.

예를 들어 패킷 기반 Service Load Balancing에서는 Service 주소 `10.96.0.100:80`을 Backend 주소 `10.1.2.20:8080`으로 변환할 수 있다. Socket-level Load Balancing 등 설정에 따라 실제 변환 위치와 방식은 달라질 수 있다.

## 6. The Cilium CLI

Cilium CLI는 관리자가 자신의 PC 또는 관리 서버에서 Cilium을 설치, 관리하고 장애를 분석할 수 있도록 제공되는 도구다. kubeconfig를 이용하여 Kubernetes API와 통신한다.

```bash
kubectl config current-context
cilium status
```

교재의 `cilium status` 예시에서는 Cilium 및 Envoy DaemonSet 각각 4/4, Operator Deployment 1/1이 Ready 상태이며, Hubble Relay와 ClusterMesh는 disabled로 표시된다.

| 출력 항목 | 의미 |
| --- | --- |
| `Desired` | 실행되어야 하는 Pod 수 |
| `Ready` | Ready 조건을 만족하는 Pod 수 |
| `Available` | 가용성 조건을 만족하는 Pod 수 |
| `Cluster Pods: 3/3 managed by Cilium` | CLI가 집계한 관리 대상 Pod 중 Cilium이 관리하는 수 |
| `disabled` | 기능이 비활성화된 상태로, 반드시 장애를 의미하지 않음 |

Cilium과 Envoy는 별도의 버전 체계를 사용하므로 이미지 버전이 서로 다를 수 있다.

| 명령어 | 역할 |
| --- | --- |
| `cilium status` | 전체 Cilium 컴포넌트 상태 확인 |
| `cilium connectivity test` | 네트워크 연결성 검증 |
| `cilium config view` | 설정 조회 |
| `cilium sysdump` | 장애 분석 정보 수집 |
| `cilium install` / `uninstall` | 설치 및 제거 |
| `cilium upgrade` | 업그레이드 |

설치, 제거, 업그레이드, 테스트 리소스 생성 등 클러스터 상태에 영향을 주는 명령은 대상 Context와 작업 범위를 확인한 후 실행해야 한다.

## 7. Hubble

Hubble은 Cilium의 Observability 컴포넌트로, eBPF Datapath 및 Proxy에서 발생하는 네트워크 이벤트를 관찰하고 Kubernetes 메타데이터를 추가하여 제공한다.

![Figure 2-5. Hubble, the observability component of Cilium](img/study-Cilium_Up_Running/figure-2-5.png)

*Figure 2-5. Hubble의 구성 및 데이터 제공 경로*

### 7.1 Hubble Components

| 컴포넌트 | 역할 |
| --- | --- |
| Hubble Server | Agent 내부에서 노드별 이벤트를 수집하고 Flow 정보 제공 |
| Hubble Relay | 여러 노드의 Hubble Server에 gRPC로 연결하여 통합 조회 제공 |
| Hubble CLI | 터미널에서 Flow 조회 및 필터링 |
| Hubble UI | 서비스 간 통신 관계 및 Flow 시각화 |

Hubble Relay와 UI는 선택적 구성 요소다. Relay가 비활성화되어 있어도 노드별 Hubble Server는 활성화되어 있을 수 있다.

### 7.2 Metrics Path와 Flow Path

Hubble이 제공하는 두 가지 데이터 경로

| 구분 | Metrics Path | Flow Path |
| --- | --- | --- |
| 인터페이스 | `/metrics` | gRPC API |
| 데이터 | 집계된 수치 및 통계 | 개별 네트워크 관찰 이벤트 |
| 소비 컴포넌트 | Prometheus | Hubble Relay / CLI |
| 시각화 | Grafana | Hubble UI |

Prometheus는 설정된 Metrics Endpoint에서 데이터를 수집(Scrape)하고, Grafana는 Prometheus 등의 데이터 소스를 조회해 시각화한다. Hubble Relay는 노드별 Flow를 통합 조회하는 역할을 담당한다.

예를 들어 Prometheus로 Drop 이벤트 증가 추세를 확인하고, Hubble Flow로 어떤 Pod의 통신이 어느 지점에서 차단되었는지 조사할 수 있다.

### 7.3 Hubble Flow Log 분석

서로 다른 노드에 위치한 두 Pod 사이의 ICMPv6 통신을 다음과 같이 관찰한다.

```bash
hubble observe --ipv6 --from-pod pod-worker
```

```text
Sep  7 15:11:18.288: default/pod-worker (ID:3211) ->
  default/pod-worker2 (ID:50760)
  to-overlay FORWARDED (ICMPv6 EchoRequest)
Sep  7 15:11:18.289: default/pod-worker (ID:3211) ->
  default/pod-worker2 (ID:50760)
  to-endpoint FORWARDED (ICMPv6 EchoRequest)
```

| 항목 | 의미 |
| --- | --- |
| Timestamp | 네트워크 이벤트 관찰 시간 |
| `default/pod-worker` | 출발지 Namespace 및 Pod |
| `default/pod-worker2` | 목적지 Namespace 및 Pod |
| `ID:3211`, `ID:50760` | Cilium Security Identity |
| `to-overlay` | Overlay 네트워크 방향으로 전달되는 관찰 지점 |
| `to-endpoint` | 대상 Endpoint 방향으로 전달되는 관찰 지점 |
| `FORWARDED` | 해당 관찰 지점에서 전달 처리됨 |
| `ICMPv6 EchoRequest` | IPv6 Echo 요청 메시지 |

두 로그는 교재에서 동일한 EchoRequest가 서로 다른 관찰 지점을 통과하면서 기록된 사례로 설명된다.

```text
pod-worker (kind-worker)
      ↓
to-overlay / FORWARDED
      ↓
Overlay Network
      ↓
to-endpoint / FORWARDED
      ↓
pod-worker2 (kind-worker2)
```

Hubble Flow 한 줄이 반드시 하나의 TCP 연결이나 하나의 고유 패킷을 의미하지는 않는다. 동일한 패킷이 여러 관찰 지점에서 기록될 수 있다.

또한 `FORWARDED`는 해당 관찰 지점의 처리 결과이지 최종 애플리케이션 응답 성공을 보장하지 않는다. 따라서 장애 분석 시 Verdict와 Observation Point를 함께 확인해야 한다.

Hubble은 패킷 전체를 영구 저장하는 패킷 캡처 도구가 아니다. 장기적인 Flow 보관에는 별도의 Export 및 저장 구성이 필요할 수 있다.

## 8. The Envoy Proxy

Cilium은 일반적인 L3/L4 트래픽을 eBPF Datapath에서 처리한다. HTTP Method, Path 등의 애플리케이션 계층 정보가 필요한 경우 Envoy Proxy를 활용한다.

| 기능 | Envoy의 역할 |
| --- | --- |
| Ingress / Gateway API | 외부 애플리케이션 트래픽 처리 및 라우팅 |
| L7 Network Policy | HTTP Method, Path 등 기반 정책 집행 |
| L7 Observability | 애플리케이션 프로토콜 관련 정보 제공 |
| TLS Termination | 적절한 TLS 구성을 통한 연결 종료 및 복호화 |

예를 들어 다음 두 요청이 동일한 목적지 IP와 TCP Port를 사용한다고 가정한다.

```http
GET /api/users
DELETE /api/users
```

L3/L4 정책만으로는 HTTP Method의 차이를 기준으로 두 요청을 구분하기 어렵다. Envoy를 이용하면 GET 요청은 허용하고 DELETE 요청은 거부하는 등 애플리케이션 계층 정책을 구성할 수 있다.

```text
L3/L4 트래픽: Pod → eBPF Datapath → Destination

L7 정책 대상: Pod → eBPF Datapath → Envoy Proxy
                                      ↓
                               허용 시 목적지 전달
```

모든 트래픽이 Envoy를 통과하는 것은 아니다. 또한 암호화된 HTTP 내용을 검사하려면 적절한 TLS 종료 또는 복호화 설정이 필요하다.

교재에서는 별도 `cilium-envoy` DaemonSet을 사용하는 구성을 설명한다.

```bash
kubectl get daemonset -n kube-system cilium-envoy
```

배포 설정에 따라 Agent Pod 내부에서 Envoy 프로세스를 실행하는 방식도 있으므로, 별도 DaemonSet이 없다는 사실만으로 Envoy가 비활성화되었다고 판단하면 안 된다.

## 9. The DNS Proxy

Cilium DNS Proxy는 DNS Query와 Response를 관찰하여 도메인 이름을 기반으로 네트워크 정책을 적용할 수 있도록 지원한다.

FQDN(Fully Qualified Domain Name)은 DNS 계층에서 완전히 지정된 이름으로, 예를 들어 `api.example.com.`과 같은 형태다.

### 9.1 FQDN 기반 정책이 필요한 이유

외부 서비스는 동일한 도메인 이름을 유지하면서 IP 주소가 변경될 수 있다. 고정 IP 기반 정책만 사용한다면 IP가 변경될 때마다 정책을 수정해야 할 수 있다.

Cilium은 DNS 응답을 관찰하여 도메인과 IP의 관계를 학습하고, 관련 Identity 및 Datapath 정책 상태를 갱신함으로써 FQDN 기반 접근 제어를 지원한다.

### 9.2 DNS Proxy 동작 과정

1. Pod가 외부 서비스의 도메인 이름을 조회한다.
2. 설정된 DNS 정책에 따라 요청이 노드의 DNS Proxy로 전달된다.
3. DNS Proxy는 허용된 요청을 CoreDNS 등의 DNS Server로 전달한다.
4. DNS 응답에서 도메인에 대응하는 IP 주소를 학습한다.
5. Cilium은 FQDN Cache 및 관련 Datapath 정책 정보를 갱신한다.
6. Pod가 해당 IP로 연결을 시도하면 eBPF Datapath가 연결 정책을 집행한다.

실제 IP Header에는 일반적으로 목적지 도메인 이름이 포함되지 않는다. 따라서 FQDN 정책은 모든 HTTPS 패킷의 도메인 이름을 직접 검사하는 방식이 아니라, DNS 응답에서 학습한 주소를 이용하여 연결을 제어하는 방식이다.

동일한 IP를 공유하는 서로 다른 도메인을 FQDN 정책만으로 완전히 구분하지 못할 수 있다는 점에도 주의해야 한다.

### 9.3 Envoy Proxy, DNS Proxy, CoreDNS 비교

| 컴포넌트 | 주요 역할 |
| --- | --- |
| Envoy Proxy | HTTP 등 애플리케이션 계층 트래픽 처리 |
| Cilium DNS Proxy | DNS 요청·응답 관찰 및 FQDN 정책 지원 |
| CoreDNS | DNS 이름 해석 및 레코드 응답 |

DNS Proxy는 CoreDNS를 대체하지 않는다. 또한 DNS 자체에 대한 L7 정책과 DNS에서 학습한 IP를 기반으로 하는 L3/L4 연결 정책은 구분해야 한다.

## 10. 정리

Cilium의 전체 동작은 다음 네 가지 흐름으로 구분할 수 있다.

| 흐름 | 주요 컴포넌트 | 설명 |
| --- | --- | --- |
| 상태 관리 | Operator, Agent | 클러스터 및 노드 수준의 네트워크 상태 관리 |
| Pod 네트워크 구성 | Runtime, CNI Plugin, Agent | Network Namespace, IP, 인터페이스, Endpoint 구성 |
| 실제 트래픽 처리 | eBPF Program, Map, Proxy | 패킷 전달, 차단, NAT, 로드밸런싱 및 L7 처리 |
| 네트워크 관찰 | Hubble Server, Relay, UI/CLI | 네트워크 이벤트 수집 및 통합 조회 |

이번 Chapter에서 가장 중요하게 이해한 내용은 Cilium Agent와 Operator의 책임 분담, Pod 생성 시 CNI가 호출되는 과정, eBPF Program과 Map의 관계이다.

Cilium Agent는 Kubernetes의 네트워크 관련 상태를 커널 Datapath에 반영하고, eBPF 프로그램은 실제 트래픽을 처리한다. 필요한 경우 Envoy와 DNS Proxy가 애플리케이션 계층 처리 및 FQDN 정책을 지원하고, Hubble은 그 처리 과정에서 발생하는 네트워크 이벤트를 관찰한다.
