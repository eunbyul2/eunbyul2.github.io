---
layout: post
title: "[Cilium: Up & Running] Chapter 5: The Cilium Datapath"
date: 2026-12-26 18:40:00 +0900
categories: [Kubernetes, Cilium]
tags: [Cilium, Kubernetes, Datapath, eBPF, VXLAN, Geneve, Routing]
published: true
---

# Chapter 5. The Cilium Datapath

## 1. Overview

Chapter 4에서는 IPAM을 통해 Pod IP와 Node별 PodCIDR이 할당되는 방식을 살펴보았다. 이번 Chapter에서는 할당된 IP를 기반으로 Pod 간 패킷이 어떻게 처리되고 전달되는지 살펴본다.

Cilium Datapath는 Linux Kernel과 eBPF를 활용하여 패킷 처리, 라우팅, 전달 및 네트워크 정책 적용을 수행하는 영역이다.

![Figure 5-1. Intranode versus internode communication]({{ '/img/study-Cilium_Up_Running/figure-5-1.png' | relative_url }})

*Figure 5-1. Intranode versus internode communication*

- **Intranode Communication**: 동일한 Node 내의 Pod 간 통신. 외부 네트워크를 거치지 않는다.
- **Internode Communication**: 서로 다른 Node에 위치한 Pod 간 통신. Node를 연결하는 기반 네트워크를 통해 패킷을 전달한다.

## 2. Linux Networking Essentials for Cilium

### 2.1. Network Namespace

Network Namespace는 Linux Kernel에서 네트워크 리소스를 논리적으로 격리하는 기능이다. 각 Namespace는 Network Interface, IP Address, Routing Table, Neighbor Table, Firewall Rule 등을 독립적으로 관리한다.

일반적인 Kubernetes Pod는 독립적인 Network Namespace를 가지며, 동일한 Pod 내부의 Container들은 이를 공유한다. Node의 Host Network Namespace는 Cilium Agent를 비롯한 Host 네트워크를 사용하는 프로세스들이 공유한다.

### 2.2. Veth Pair

Veth(Virtual Ethernet)는 두 개의 가상 Ethernet Interface가 한 쌍으로 구성된 장치이다. 한쪽 Interface에서 송신한 패킷은 반대쪽 Interface에서 수신된다.

![Figure 5-2. High-level view of container networking]({{ '/img/study-Cilium_Up_Running/figure-5-2.png' | relative_url }})

*Figure 5-2. High-level view of container networking*

Cilium의 veth 기반 구성에서는 한쪽 Interface를 Pod Namespace의 `eth0`으로, 반대쪽 Interface를 Host Namespace의 `lxc*`로 배치한다. 이를 통해 격리된 Pod와 Host의 네트워크를 연결한다.

## 3. Intranode Connectivity

Cilium은 Host 측 Veth Interface에 eBPF Program을 연결하여 Pod에서 발생한 패킷을 처리한다. eBPF Map을 통해 Endpoint, Security Identity, Network Policy, Connection Tracking 등의 정보를 조회하고 패킷 전달 여부와 경로를 결정한다.

기존 Linux Bridge 및 iptables 기반 CNI와 달리 Cilium은 eBPF를 활용하여 패킷을 Datapath에서 직접 처리하고 전달할 수 있다.

### 3.1. Pod-to-Pod Communication

동일한 `kind-worker` Node에 배치된 두 Pod의 IP를 확인한다.

```bash
kubectl get pods -o wide
```

| Pod | Pod IP | Node |
|---|---|---|
| pod-a | 10.244.1.203 | kind-worker |
| pod-b | 10.244.1.69 | kind-worker |

```bash
kubectl exec -it pod-a -- ping -c 2 10.244.1.69
```

ICMP Echo Request와 Reply를 통해 동일 Node 내 Pod 간 통신을 확인한다.

### 3.2. Pod Interface 및 Routing Table

```bash
kubectl exec -it pod-a -- ip address show eth0
kubectl exec -it pod-a -- ip route
```

```text
23: eth0@if24: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 10.244.1.203/32 scope global eth0

default via 10.244.1.198 dev eth0 mtu 65470
10.244.1.198 dev eth0 scope link
```

`23`은 현재 Interface의 Index이며, `@if24`는 반대편 Veth Interface의 Index이다. Pod IP가 `/32`로 설정되어 있으므로 다른 Pod IP를 직접 연결된 Subnet으로 판단하지 않고 Default Gateway를 이용한다. `scope link` 경로는 Gateway 자체가 해당 Interface에서 직접 도달 가능함을 나타낸다.

### 3.3. Host Interface 확인

```bash
docker exec kind-worker ip address
```

| Pod | Pod Interface | Host Interface |
|---|---|---|
| pod-a | eth0@if24 (23) | lxcbee302eb186c@if23 (24) |
| pod-b | eth0@if26 (25) | lxcc5b0a1b7ddfb@if25 (26) |

각 Interface의 Index와 Peer Index를 비교하면 Pod와 Host 사이의 Veth Pair를 확인할 수 있다.

![Figure 5-3. Intranode pod-to-pod connectivity]({{ '/img/study-Cilium_Up_Running/figure-5-3.png' | relative_url }})

*Figure 5-3. Intranode pod-to-pod connectivity*

### 3.4. Cilium Network Interfaces

| Interface | 역할 |
|---|---|
| `lxc*` | Pod와 Host Namespace 연결 |
| `cilium_host` | Host와 Pod 간 통신 처리에 사용되는 가상 Interface |
| `cilium_net` | cilium_host의 Veth Peer |
| `cilium_vxlan` | VXLAN 기반 Internode 터널링 |
| `cilium_geneve` | Geneve 기반 Internode 터널링 |

책의 예제에서 `cilium_host`에는 `10.244.1.198/32`가 할당되어 있으며, 이는 Pod의 Default Gateway와 동일하다. 다만 Gateway 주소가 cilium_host에 할당되어 있다고 해서 모든 패킷이 해당 Interface를 통과하는 것은 아니다. eBPF Redirect를 통해 목적지 Endpoint로 직접 전달할 수 있다.

### 3.5. eBPF Program Attachment

해당 Node의 Cilium Agent에서 다음 명령을 실행한다.

```bash
bpftool net show
```

| Interface | Attachment Point | eBPF Program |
|---|---|---|
| eth0 | tcx/ingress | cil_from_netdev |
| cilium_net | tcx/ingress | cil_to_host |
| cilium_host | tcx/ingress | cil_to_host |
| cilium_host | tcx/egress | cil_from_host |
| cilium_vxlan | tcx/ingress | cil_from_overlay |
| cilium_vxlan | tcx/egress | cil_to_overlay |
| lxc* | tcx/ingress | cil_from_container |

Pod에서 나가는 패킷은 Pod의 eth0 기준으로 Egress이지만, 반대편 Host의 lxc Interface 기준으로는 Ingress이다. 따라서 `cil_from_container`는 Host 측 lxc Interface의 Ingress에 연결된다.

### 3.6. Packet Flow

```mermaid
flowchart LR
    A[pod-a eth0] --> B[Host lxc-a ingress]
    B --> C[eBPF Datapath]
    C --> D[Host lxc-b]
    D --> E[pod-b eth0]
```

출발지 Pod의 패킷은 Veth Pair를 통해 Host Namespace로 전달된다. Cilium은 eBPF를 통해 정책 및 목적지 Endpoint 정보를 확인하고, 허용된 패킷을 목적지 Pod로 전달한다. 동일 Node 내 통신이므로 VXLAN Encapsulation은 수행되지 않는다.

```bash
tcpdump -i lxcc5b0a1b7ddfb icmp
```

```text
IP 10.244.1.203 > 10.244.1.69: ICMP echo request
IP 10.244.1.69 > 10.244.1.203: ICMP echo reply
```

Cilium 1.16부터는 Linux 6.7에서 도입된 netkit 장치도 지원한다. netkit은 veth의 대안으로, eBPF 기반 패킷 처리 성능을 개선하기 위해 사용된다.

## 4. Internode Connectivity

서로 다른 Node에 위치한 Pod가 통신하려면 목적지 Pod가 위치한 Node와 해당 Node까지의 전달 경로를 알아야 한다.

Kubernetes 네트워크 모델에서는 직접적인 Pod-to-Pod 통신 시 NAT 없이 서로의 Pod IP를 이용할 수 있어야 한다. Cilium은 이를 위해 Native Routing과 Encapsulation Routing을 지원한다.

### 4.1. Native Routing Mode

Native Routing은 별도의 터널 헤더를 추가하지 않고 기존 네트워크의 라우팅 기능을 이용하여 Pod 패킷을 전달하는 방식이다.

각 Node가 다른 Node의 PodCIDR에 대한 경로를 가지고 있거나, 기반 네트워크가 PodCIDR을 라우팅할 수 있어야 한다.

![Figure 5-4. Native routing mode]({{ '/img/study-Cilium_Up_Running/figure-5-4.png' | relative_url }})

*Figure 5-4. Native routing mode*

| Node | PodCIDR | Node IP |
|---|---|---|
| kind-worker | 10.10.0.0/27 | 172.18.0.3 |
| kind-worker2 | 10.10.0.32/27 | 172.18.0.4 |
| kind-control-plane | 10.10.0.64/27 | 172.18.0.5 |

kind-worker에서 `10.10.0.33`으로 패킷을 전달할 경우 목적지 IP가 `10.10.0.32/27`에 포함되므로 Next Hop인 `172.18.0.4`로 전달한다. 이때 IP 헤더의 출발지 및 목적지 Pod IP는 유지된다.

#### Auto Route Injection

Node들이 동일한 L2 네트워크에 위치한 경우 `autoDirectNodeRoutes`를 이용하여 다른 Node의 PodCIDR 경로를 자동으로 등록할 수 있다.

```yaml
ipam:
  mode: multi-pool
  operator:
    autoCreateCiliumPodIPPools:
      default:
        ipv4:
          cidrs: ["10.10.0.0/16"]
          maskSize: 27
routingMode: native
endpointRoutes:
  enabled: true
autoDirectNodeRoutes: true
ipv4NativeRoutingCIDR: 10.0.0.0/8
```

- `routingMode`: Native Routing 활성화
- `endpointRoutes.enabled`: Endpoint별 직접 라우팅 경로 사용
- `autoDirectNodeRoutes`: 원격 Node의 PodCIDR 경로 자동 등록
- `ipv4NativeRoutingCIDR`: 기반 네트워크에서 라우팅 가능하다고 간주하는 CIDR 범위로, 해당 목적지에 대한 일반적인 Egress Masquerading을 제외한다. 이 설정 자체가 실제 라우팅 경로를 생성하는 것은 아니다.

```bash
kubectl get ciliumnodes -o yaml
docker exec kind-worker ip route
```

책의 실제 실습 출력은 Figure 5-4의 예시와 CIDR 및 Node IP 배정이 다르다. 다음은 p.83의 실습 결과이다.

```text
10.10.0.0/27 via 172.18.0.4 dev eth0 proto kernel
10.10.0.32/27 via 172.18.0.2 dev eth0 proto kernel
```

#### Static Routing

관리자가 각 Node의 Routing Table에 원격 PodCIDR과 Next Hop을 직접 등록하는 방식이다.

```bash
ip route add 10.10.0.32/27 via 172.18.0.4 dev eth0
```

위 명령은 Figure 5-4의 주소 배정을 기준으로 한다. 응답 트래픽을 위한 반대 방향 경로도 필요하다. Node 추가 및 삭제 시 경로를 수동으로 관리해야 하므로 규모가 큰 환경에는 적합하지 않다.

#### Dynamic Routing with BGP

BGP(Border Gateway Protocol)를 이용하여 Node가 자신의 PodCIDR을 기반 네트워크의 Router에 광고하는 방식이다. Router는 학습한 경로를 기반으로 Pod IP 목적지의 패킷을 전달한다.

책의 BGP 설정 예제에서는 `CiliumBGPPeerConfig`의 Advertisement Selector를 통해 `CiliumBGPAdvertisement`를 참조한다.

```yaml
apiVersion: cilium.io/v2
kind: CiliumBGPPeerConfig
metadata:
  name: peer-config-generic
spec:
  families:
    - afi: ipv4
      safi: unicast
      advertisements:
        matchLabels:
          advertise: pod-cidr
---
apiVersion: cilium.io/v2
kind: CiliumBGPAdvertisement
metadata:
  name: pod-cidr
  labels:
    advertise: pod-cidr
spec:
  advertisements:
    - advertisementType: PodCIDR
```

위 예제는 전체 BGP 구성의 일부이며, 실제 Peering을 위해서는 BGP 활성화 및 Peer를 지정하는 ClusterConfig 등이 필요하다. Multi-Pool IPAM의 Pool 광고에는 지원 버전에 맞는 `CiliumPodIPPool` Advertisement 구성을 사용해야 한다. Cilium BGP Control Plane은 경로를 광고하지만 Node의 Datapath Routing Table을 직접 구성하는 기능은 아니다.

### 4.2. Encapsulation Mode

Encapsulation Mode는 기존 Pod 패킷을 새로운 헤더로 감싸 Node 간에 전달하는 방식이다. Cilium의 기본 Routing Mode이며 VXLAN과 Geneve를 지원한다.

- **Underlay Network**: Node 간 IP 통신을 제공하는 기반 네트워크
- **Overlay Network**: Underlay 위에 구성된 논리적 Pod 네트워크
- **Encapsulation**: 기존 패킷에 터널 전달을 위한 외부 헤더를 추가하는 과정
- **Decapsulation**: 목적지 Node에서 외부 헤더를 제거하는 과정

Underlay는 PodCIDR에 대한 경로를 알 필요가 없으며 Node IP 간 통신과 터널 UDP 포트가 허용되어야 한다.

#### Encapsulation Mode with VXLAN

VXLAN(Virtual Extensible LAN)은 Ethernet Frame을 UDP 패킷 내부에 캡슐화하여 L3 네트워크를 통해 전달하는 터널링 프로토콜이다.

VXLAN은 24bit VNI(VXLAN Network Identifier)를 사용하여 약 1,677만 개의 식별자를 표현할 수 있다. 기존 VLAN의 VID는 12bit이다.

![Figure 5-5. Encapsulation routing mode]({{ '/img/study-Cilium_Up_Running/figure-5-5.png' | relative_url }})

*Figure 5-5. Encapsulation routing mode*

Cilium은 목적지 PodCIDR에 대응하는 원격 Node의 Tunnel Endpoint 정보를 관리한다. Host Routing Table에서는 PodCIDR 경로가 로컬 `cilium_host`를 향하도록 구성될 수 있으며, eBPF Datapath는 목적지 정보를 조회하여 `cilium_vxlan`을 통해 패킷을 전달한다. 최적화된 eBPF 경로에서는 cilium_host를 직접 통과하지 않을 수 있다.

```bash
docker exec kind-worker ip route
docker exec kind-worker ip address show cilium_vxlan
```

#### VXLAN Packet Format

![Figure 5-6. VXLAN encapsulation]({{ '/img/study-Cilium_Up_Running/figure-5-6.png' | relative_url }})

*Figure 5-6. VXLAN encapsulation*

```text
Outer Ethernet | Outer IP | UDP | VXLAN | Inner Ethernet | Inner IP | Payload
```

| Header | 역할 |
|---|---|
| Outer Ethernet | Underlay의 L2 전달 |
| Outer IP | 출발지 및 목적지 Node IP |
| Outer UDP | 터널 트래픽 전달 (Cilium 기본 목적지 포트 8472) |
| VXLAN | VNI 등 터널 메타데이터 |
| Inner Frame | 원래 Pod-to-Pod 트래픽 |

일반 VXLAN에서 VNI는 Overlay Network를 구분하는 데 사용되지만, Cilium은 이를 출발지 Endpoint의 Security Identity 전달에 활용한다. 목적지 Node는 해당 정보를 이용하여 정책을 적용할 수 있다.

```bash
tcpdump -r vxlan_traffic.pcap
```

```text
IP 172.18.0.3.51713 > 172.18.0.4.8472: OTV, flags [I]
IP 10.244.0.185.52442 > 10.244.1.212.4240: Flags [.]
```

Outer IP는 Node 간 통신을 나타내며 Inner IP는 실제 Pod 간 통신을 나타낸다. 목적지 Node에서 Decapsulation을 수행한 후 원래 Pod IP를 기반으로 패킷을 전달한다.

IPv4 기반 VXLAN의 일반적인 Encapsulation Overhead는 약 50 bytes이다. Underlay MTU가 1500이라면 다른 추가 헤더가 없을 때 Pod MTU는 일반적으로 1450으로 설정할 수 있다. Encapsulation은 NAT 또는 암호화와는 다른 기능이다.

#### Encapsulation Mode with Geneve

Geneve(Generic Network Virtualization Encapsulation)는 VXLAN과 동일하게 UDP 기반 터널링을 수행하지만, TLV(Type-Length-Value) 형식의 가변 옵션을 통해 추가적인 메타데이터를 전달할 수 있다.

책에서는 Azure Kubernetes Service의 BYOCNI 환경에 Cilium을 설치하여 Geneve를 실습한다. 핵심 Helm 설정은 다음과 같다.

```yaml
aksbyocni:
  enabled: true
ipam:
  mode: cluster-pool
tunnelProtocol: geneve
```

| Node IP | PodCIDR | Pod IP |
|---|---|---|
| 192.168.10.4 | 10.0.2.0/24 | 10.0.2.75 |
| 192.168.10.5 | 10.0.0.0/24 | 10.0.0.125 |
| 192.168.10.6 | 10.0.1.0/24 | 10.0.1.219 |

출발지 Node의 Cilium Agent에서 IP Cache를 확인한다.

```bash
cilium-dbg bpf ipcache list
```

```text
10.0.2.0/24  encryptkey=0 tunnelendpoint=192.168.10.4 flags=hastunnel
10.0.1.0/24  encryptkey=0 tunnelendpoint=192.168.10.6 flags=hastunnel
```

목적지 Pod IP가 `10.0.2.75`인 경우 `10.0.2.0/24`에 대응하는 Tunnel Endpoint인 `192.168.10.4`로 패킷을 전달한다.

#### Geneve Packet Format

![Figure 5-7. Geneve encapsulation]({{ '/img/study-Cilium_Up_Running/figure-5-7.png' | relative_url }})

*Figure 5-7. Geneve encapsulation*

```text
Outer Ethernet | Outer IP | UDP | Geneve + Options | Inner Ethernet | Inner IP | Payload
```

Geneve는 기본 UDP 목적지 포트로 6081을 사용한다. 책의 예제에서 Version은 0, Protocol Type은 Ethernet을 나타내는 `0x6558`이며, Option Length는 0이다. Geneve 옵션은 DSR(Direct Server Return) 등의 기능에서 추가 메타데이터 전달에 활용될 수 있다.

```bash
tcpdump -r geneve.pcap
```

```text
IP 192.168.10.5.49135 > 192.168.10.4.6081: Geneve, vni 0x382e:
    IP 10.0.0.125 > 10.0.2.75: ICMP echo request, length 64
```

VNI `0x382e`를 10진수로 변환하면 `14382`이다. 이는 출발지 Pod의 Cilium Security Identity에 해당한다.

```bash
kubectl get ciliumid 14382 -o yaml
```

```yaml
security-labels:
  k8s:app: pod-worker
```

Security Identity는 Pod IP 자체가 아니라 보안 관련 Label 집합을 기반으로 관리되며, 동일한 Label 집합을 가진 Endpoint들이 공유할 수 있다.

## 5. Routing Mode 비교

| 구분 | Native Routing | VXLAN | Geneve |
|---|---|---|---|
| Routing Mode | native | tunnel | tunnel |
| Encapsulation | 없음 | 사용 | 사용 |
| Underlay의 PodCIDR 인지 | 전달 경로 필요 | 불필요 | 불필요 |
| 기본 터널 UDP 포트 | 없음 | 8472 | 6081 |
| Overhead | 터널 오버헤드 없음 | 약 50 bytes (IPv4) | 기본 약 50 bytes, 옵션에 따라 증가 |
| 추가 메타데이터 | 터널 헤더 없음 | VNI 활용 | VNI 및 TLV 활용 |
| 주요 고려 사항 | 경로 관리 및 기반 네트워크 구성 | MTU 및 터널 포트 | MTU, 터널 포트 및 가변 옵션 |

## 6. Summary

Intranode 통신은 Veth 기반 구성에서 Host Namespace의 eBPF Datapath를 통해 처리되며, 별도의 Encapsulation이 필요하지 않다.

Internode 통신은 Native Routing 또는 Encapsulation Mode를 통해 이루어진다. Native Routing은 기존 네트워크의 라우팅 경로를 활용하고, Encapsulation Mode는 VXLAN 또는 Geneve 터널을 통해 원래 Pod 패킷을 전달한다.

Native Routing은 터널 오버헤드를 줄일 수 있지만 PodCIDR에 대한 경로 구성이 필요하다. Encapsulation Mode는 기반 네트워크에 대한 의존성을 줄이는 대신 추가 헤더에 따른 MTU 및 성능을 고려해야 한다.