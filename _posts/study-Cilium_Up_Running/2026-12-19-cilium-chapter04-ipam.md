---
layout: post
title: "[Cilium: Up & Running] Chapter 4: IP Address Management"
date: 2026-12-19 19:40:00 +0900
categories: [Kubernetes, Cilium]
tags: [Cilium, Kubernetes, IPAM, PodCIDR, IPv4, IPv6]
published: true
---

# Chapter 4. IP Address Management

Cilium을 Kubernetes Cluster에 배포하기 전에 고려해야 할 네트워크 설정 중 하나는 Pod IP 주소를 어떤 방식으로 할당할 것인지 결정하는 것이다. Cilium은 Kubernetes의 기본 CIDR 할당 방식을 사용하는 Kubernetes Host Scope부터 자체적으로 주소 공간을 관리하는 Cluster Scope, 여러 IP Pool을 동적으로 관리하는 Multi-Pool 등 다양한 IPAM Mode를 제공한다.

IPAM Mode는 Pod의 주소 할당뿐만 아니라 Cluster의 확장성, Node별 Pod 수용량, Multi-Tenant 환경의 주소 관리에도 영향을 준다. 운영 중인 Cluster에서 IPAM Mode를 변경하면 기존 Workload의 네트워크 연결에 영향을 줄 수 있으므로 초기 설계 단계에서 충분히 고려해야 한다.

이번 챕터에서는 각 IPAM Mode의 주소 할당 주체와 내부 동작 방식, IP 주소 부족 시의 동작, IPv4 및 IPv6 Cluster 구성에 대해 정리한다.

## 1. IPv4 and IPv6 Support in Cilium

Kubernetes는 CNI Plugin의 지원 여부와 Cluster 네트워크 설정에 따라 IPv4 Single Stack, IPv6 Single Stack 및 Dual Stack 구성을 지원한다.

| 구성 | Pod IP | Service IP |
| --- | --- | --- |
| IPv4 Single Stack | IPv4 | IPv4 |
| IPv6 Single Stack | IPv6 | IPv6 |
| Dual Stack | IPv4 + IPv6 | IPv4, IPv6 또는 둘 다 |

IPv4는 32bit 주소 공간을 사용하는 반면 IPv6는 128bit 주소 공간을 사용한다. Pod가 동적으로 생성되고 삭제되는 Kubernetes 환경에서 IPv6는 넓은 주소 공간을 확보할 수 있다는 장점이 있다.

Dual Stack은 동일한 Pod에 IPv4와 IPv6 주소를 할당하여 두 주소 체계의 시스템과 통신할 수 있도록 한다. 다만 IPv4와 IPv6에 대한 Routing, Security Policy, DNS 및 Observability를 함께 고려해야 하므로 운영 복잡도가 증가할 수 있다.

Dual Stack Cluster에서도 Service의 주소 체계는 별도로 설정할 수 있다.

## 2. IP Address Management (IPAM)

IPAM(IP Address Management)은 네트워크에서 사용되는 IP 주소를 할당하고, 사용 상태를 관리하며, 반환된 주소를 다시 사용할 수 있도록 관리하는 기능이다.

Cilium의 Pod IPAM은 Node에서 사용할 주소 공간을 기반으로 Pod에 중복되지 않는 IP 주소를 할당한다. Pod가 삭제되면 기존 주소를 반환하여 재사용할 수 있도록 관리한다.

IPAM과 Routing은 서로 다른 기능이다. IPAM은 **어떤 IP 주소를 사용할 것인지** 결정하고, Routing은 **해당 IP 주소로 Packet을 어떻게 전달할 것인지** 결정한다.

### PodCIDR

PodCIDR은 Pod에게 할당할 IP 주소의 범위를 CIDR(Classless Inter-Domain Routing) 형식으로 나타낸 것이다.

예를 들어 Cluster 전체 Pod CIDR이 `10.244.0.0/16`이고 Node별 CIDR 크기가 `/24`인 경우, 전체 주소 공간을 다음과 같이 분할할 수 있다.

| 구분 | CIDR |
| --- | --- |
| Cluster Pod CIDR | `10.244.0.0/16` |
| Node 1 | `10.244.0.0/24` |
| Node 2 | `10.244.1.0/24` |
| Node 3 | `10.244.2.0/24` |

IPv4 CIDR에 포함되는 전체 주소 수는 2^(32 - Prefix Length)로 계산할 수 있다. 위 구성에서는 /16 주소 공간에 총 65,536개의 주소가 포함되며, 이를 256개의 /24 블록으로 분할할 수 있다.

이때 CIDR에 포함된 전체 IP 주소 수와 실제 Pod에 할당할 수 있는 IP 수는 동일하지 않다. Network Address, Broadcast Address, Cilium 내부 Endpoint의 주소 사용 및 Node의 Pod 수용 제한을 고려해야 한다.

### Pod IP Address Allocation

![Cilium Pod IP Allocation]({{ '/img/study-Cilium_Up_Running/pod-ip-allocation.png' | relative_url }})

Pod가 생성될 때 주소 할당과 네트워크 구성은 다음과 같은 과정을 거친다.

1. Kubernetes Scheduler가 Pod를 실행할 Node를 결정한다.
2. 해당 Node의 kubelet은 CRI를 통해 Container Runtime에 Pod Sandbox 생성을 요청한다.
3. Container Runtime은 `/etc/cni/net.d/`의 CNI 설정을 참조하여 Cilium CNI Plugin을 호출한다.
4. Cilium CNI Plugin은 Cilium Agent에 IP 주소 할당을 요청한다. Agent는 설정된 IPAM Mode에 따라 사용 가능한 주소를 할당한다.
5. Pod의 Network Namespace에 IP 주소, Interface, Route 등을 구성하고 Cilium Agent는 Endpoint와 eBPF Datapath를 관리한다.

Cilium에서 IP 주소 할당은 주로 User Space의 IPAM 구성 요소가 처리한다. eBPF는 할당된 IP를 기반으로 Packet Forwarding, Network Policy Enforcement 등의 Datapath 기능을 수행한다.

이번 챕터에서 다루는 주요 IPAM Mode는 다음과 같다.

- Kubernetes Host Scope
- Cluster Scope (Cluster Pool)
- Multi-Pool
- CRD-Backed
- AWS ENI

## 3. Kubernetes Host Scope IPAM Mode

Kubernetes Host Scope는 Kubernetes가 Node별 PodCIDR을 관리하고, Cilium Agent가 해당 CIDR에서 개별 Pod IP를 할당하는 방식이다.

kube-controller-manager는 Cluster CIDR을 기준으로 Node별 CIDR을 할당하고, 그 결과를 Kubernetes `Node` Resource의 `spec.podCIDR` 또는 `spec.podCIDRs`에 기록한다.

![Kubernetes Host Scope and Cluster Pool]({{ '/img/study-Cilium_Up_Running/host-scope-cluster-pool.png' | relative_url }})

Cilium Agent는 자신이 실행 중인 Node에 할당된 PodCIDR 정보를 조회하고 해당 범위에서 Pod IP 주소를 관리한다. 따라서 Kubernetes 측에서 Node CIDR 할당이 활성화되어 있어야 한다.

### Configuration

```yaml
ipam:
  mode: kubernetes
```

Node에 할당된 PodCIDR은 다음 명령어로 확인할 수 있다.

```bash
kubectl get node kind-worker -o jsonpath='{.spec.podCIDRs}'
```

```text
["10.244.1.0/24"]
```

해당 Node에 Pod를 배포할 경우 다음과 같이 Node의 PodCIDR에 포함되는 IP 주소를 할당받는다.

```bash
kubectl get pods -o wide
```

```text
NAME              STATUS    IP             NODE
netshoot-client   Running   10.244.1.20    kind-worker
```

Kubernetes Host Scope는 구조가 단순하지만 Node 단위의 CIDR 크기를 개별적으로 조정하거나 추가 CIDR을 동적으로 할당하기 어렵다. 특정 Node의 IP 주소가 고갈되더라도 다른 Node의 남은 주소를 직접 사용할 수는 없다.

## 4. Cluster Scope IPAM Mode

Cluster Scope는 Cilium의 기본 IPAM Mode로, Kubernetes가 아닌 Cilium Operator가 전체 IP Pool을 기반으로 Node별 PodCIDR을 할당한다.

Kubernetes Host Scope와 동일하게 개별 Pod IP의 할당은 Cilium Agent가 담당한다. 차이점은 주소를 공급하는 주체와 할당 결과가 저장되는 Resource이다.

Cilium Operator는 Node별 PodCIDR을 할당하고 그 결과를 `CiliumNode` Custom Resource의 `spec.ipam.podCIDRs`에 기록한다.

### Configuration

```yaml
ipam:
  mode: cluster-pool
  operator:
    clusterPoolIPv4PodCIDRList:
      - 10.0.0.0/8
    clusterPoolIPv4MaskSize: 24
```

`clusterPoolIPv4PodCIDRList`는 Cluster 전체에서 사용할 IPv4 CIDR 목록이며, `clusterPoolIPv4MaskSize`는 각 Node에 할당할 CIDR의 Prefix 길이를 의미한다.

```bash
kubectl get ciliumnodes \
  -o custom-columns='NODE:.metadata.name,CIDR:.spec.ipam.podCIDRs'
```

```text
NODE                 CIDR
kind-control-plane   [10.0.0.0/24]
kind-worker          [10.0.1.0/24]
kind-worker2         [10.0.2.0/24]
```

Node에 할당된 CIDR과 실제 IP 주소 사용 상태는 Cilium Agent에서도 확인할 수 있다.

```bash
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg status --verbose
```

```text
Allocated addresses:
  10.0.1.235 (default/netshoot-client)
  10.0.1.133 (router)
  10.0.1.238 (health)
```

출력 결과를 통해 일반 Pod뿐만 아니라 Cilium의 Router 및 Health Endpoint에도 IP 주소가 할당되는 것을 확인할 수 있다.

### IP Address Exhaustion

교재에서는 작은 CIDR을 구성하여 Node의 IP 주소가 고갈되는 상황을 설명한다.

```yaml
ipam:
  mode: cluster-pool
  operator:
    clusterPoolIPv4MaskSize: 29
    clusterPoolIPv4PodCIDRList:
      - 10.0.42.0/28
      - 10.0.84.0/28
```

하나의 /28 CIDR에는 16개의 주소가 포함되며, 이를 8개의 주소를 포함하는 두 개의 /29 CIDR로 나눌 수 있다.

| 원본 IP Pool | 분할되는 Node별 CIDR |
| --- | --- |
| `10.0.42.0/28` | `10.0.42.0/29`, `10.0.42.8/29` |
| `10.0.84.0/28` | `10.0.84.0/29`, `10.0.84.8/29` |

/29 CIDR에서 Network Address와 Broadcast Address를 제외하면 IPAM에서 사용할 수 있는 주소는 6개이다. Cilium Router 및 Health Endpoint가 각각 주소 하나를 사용하는 경우 일반 Pod에 할당할 수 있는 주소는 더 적어진다.

Node의 주소가 모두 할당된 상태에서 추가 Pod가 배치되면 IP 할당에 실패하여 Pod가 ContainerCreating 상태에 머무를 수 있다.

```text
IPAM: IPv4: 6/6 allocated from 10.0.84.8/29
```

여기서 **Cluster 전체 IP Pool의 고갈과 특정 Node의 PodCIDR 고갈을 구분해야 한다.**

Cilium 공식 문서에 따르면 Cluster Pool은 기존 CIDR을 수정하지 않고 목록에 새로운 CIDR을 추가하여 전체 주소 공간을 확장할 수 있다. 다만 기존 Node의 CIDR 크기를 변경하거나 동일 Address Family의 추가 CIDR을 자동으로 공급하는 방식은 지원하지 않는다.

## 5. Multi-Pool IPAM Mode

Multi-Pool은 여러 IP Pool을 관리하고 Pod 또는 Namespace에 따라 특정 Pool에서 IP 주소를 할당할 수 있는 방식이다.

Cluster Pool과 달리 동일한 Node에 서로 다른 Pool의 CIDR을 함께 할당할 수 있으며, 필요한 IP 수에 따라 추가 CIDR을 동적으로 공급할 수 있다.

![Multi-Pool IPAM Architecture]({{ '/img/study-Cilium_Up_Running/multi-pool.png' | relative_url }})

Multi-Pool에서 IP Pool은 `CiliumPodIPPool` Custom Resource로 정의한다. Node에 필요한 CIDR은 Cilium Agent와 Cilium Operator가 `CiliumNode` Resource를 통해 공유한다.

### Configuration

```yaml
ipam:
  mode: multi-pool
  operator:
    autoCreateCiliumPodIPPools:
      default:
        ipv4:
          cidrs:
            - 10.10.0.0/16
          maskSize: 27

routingMode: native
endpointRoutes:
  enabled: true
autoDirectNodeRoutes: true
ipv4NativeRoutingCIDR: 10.0.0.0/8
```

위 설정은 교재의 Native Routing 구성 예시이다. `autoCreateCiliumPodIPPools`를 통해 Cilium 설치 시 기본 Pool을 생성하고, 각 Node에 /27 단위의 주소 블록을 공급한다.

Native Routing과 Multi-Pool은 서로 다른 기능이며 Multi-Pool 자체는 Tunnel Routing도 지원한다. 실제 구성 시에는 Underlay Routing 및 Masquerading 설정을 별도로 고려해야 한다.

### Namespace 기반 IP Pool 할당

두 Tenant를 위한 별도의 IP Pool을 생성한다.

```yaml
apiVersion: cilium.io/v2alpha1
kind: CiliumPodIPPool
metadata:
  name: acme-pool
spec:
  ipv4:
    cidrs:
      - 10.20.0.0/16
    maskSize: 27
---
apiVersion: cilium.io/v2alpha1
kind: CiliumPodIPPool
metadata:
  name: foobar-pool
spec:
  ipv4:
    cidrs:
      - 10.30.0.0/16
    maskSize: 27
```

Namespace에 Annotation을 추가하면 신규 Pod가 지정된 Pool에서 IP 주소를 할당받도록 구성할 수 있다.

```bash
kubectl annotate namespace acme-corp ipam.cilium.io/ip-pool=acme-pool
kubectl annotate namespace foobar-inc ipam.cilium.io/ip-pool=foobar-pool
```

예를 들어 동일한 `kind-worker2` Node에서 실행되는 Pod들이 다음과 같이 서로 다른 주소 공간을 사용할 수 있다.

| Namespace | IP Pool | Pod IP |
| --- | --- | --- |
| default | default | `10.10.0.7` |
| acme-corp | acme-pool | `10.20.0.25` |
| foobar-inc | foobar-pool | `10.30.0.13` |

Namespace Annotation 외에도 Pod Annotation 및 버전에 따라 Label Selector를 활용하여 IP Pool을 선택할 수 있다.

### Dynamic CIDR Allocation

Multi-Pool의 핵심은 Node에서 필요한 IP 주소 수에 따라 추가 PodCIDR을 동적으로 할당하는 것이다.

CiliumNode에는 다음과 같은 필드가 존재한다.

- `spec.ipam.pools.requested`: Cilium Agent가 해당 Node에서 필요한 Pool별 IP 주소 수를 기록한다.
- `spec.ipam.pools.allocated`: Cilium Operator가 해당 Node에 할당한 CIDR 목록을 기록한다. Agent는 반환한 CIDR을 목록에서 제거할 수 있다.

예를 들어 ACME Tenant의 Deployment Replica 수를 10개에서 40개로 증가시키는 경우, 기존 /27 블록 하나만으로는 주소가 부족하므로 추가 CIDR이 할당될 수 있다.

```bash
kubectl scale deployment nginx-deployment -n acme-corp --replicas=40
```

```bash
kubectl get ciliumnode kind-worker2 -o yaml | yq '.spec.ipam'
```

```yaml
pools:
  requested:
    - pool: acme-pool
      needed:
        ipv4-addrs: 40
  allocated:
    - pool: acme-pool
      cidrs:
        - 10.20.0.0/27
        - 10.20.0.32/27
    - pool: default
      cidrs:
        - 10.10.0.0/27
    - pool: foobar-pool
      cidrs:
        - 10.30.0.0/27
```

(출력 중 일부 필드 생략)

Cilium Agent가 필요한 주소 수를 보고하면 Cilium Operator는 Pool에서 추가 /27 CIDR을 할당한다. Agent는 해당 CIDR을 사용해 새로운 Pod IP를 할당한다.

이 과정에서 기존에 실행 중인 Pod의 IP 주소를 변경하지 않고 Node의 주소 공간을 늘릴 수 있다. 다만 Pool 전체의 주소 공간이 소진되거나 Node의 Pod 수용 제한에 도달하면 추가 배치에 제한이 발생한다.

### Multi-Tenant 환경에서의 활용

Tenant별 주소 공간을 구분하면 IP 기반 트래픽 분석, 외부 방화벽 정책 및 Routing 정책 관리에 활용할 수 있다.

다만 IP Pool 분리는 네트워크 통신 격리 자체를 제공하지 않는다. Tenant 간 통신을 제한하려면 Network Policy 등을 별도로 구성해야 한다. 또한 외부 Egress 트래픽에 SNAT가 적용되면 외부에서 Pod의 원래 IP를 확인할 수 없으므로 Masquerading 및 Routing 설정도 함께 고려해야 한다.

## 6. CRD-Backed IPAM Mode

CRD-Backed IPAM은 외부 Controller에 IP 주소 공급을 위임하는 방식이다.

외부 Controller가 `CiliumNode.spec.ipam.available`에 사용 가능한 IP 주소를 제공하면 Cilium Agent는 해당 주소 목록에서 Pod IP를 할당하고 사용 상태를 `status.ipam.used`에 기록한다.

이미 별도의 IP 주소 관리 시스템을 운영하는 환경에서 유연하게 연동할 수 있지만, 할당된 주소로 Packet이 전달될 수 있도록 네트워크 Routing을 별도로 구성해야 한다.

## 7. ENI IPAM Mode

ENI(Elastic Network Interface)는 AWS EC2 Instance에 연결되는 가상 Network Interface이다.

Cilium ENI IPAM에서는 AWS VPC의 ENI에 연결된 Secondary Private IP 또는 위임된 Prefix를 이용하여 Pod IP를 할당한다. Pod가 VPC에서 라우팅 가능한 주소를 사용하기 때문에 적절한 Routing과 정책 하에서 별도 Overlay Tunnel 없이 VPC 내부 통신이 가능하다.

### Address Allocation

1. Cilium Agent는 EC2 Instance Metadata를 통해 Instance 및 VPC 관련 정보를 확인하고 CiliumNode에 기록한다.
2. Cilium Operator는 AWS EC2 API를 통해 ENI와 할당 가능한 IP 주소를 확인한다.
3. 필요한 경우 ENI 및 추가 IP 주소 또는 Prefix를 확보하고 CiliumNode에 관련 정보를 기록한다.
4. Cilium Agent는 공급받은 주소 공간에서 개별 Pod IP를 할당한다.

ENI Mode는 EC2 Instance Type별 ENI 수와 주소 할당 제한, Subnet의 남은 주소 공간 등에 영향을 받는다.

이를 보완하기 위해 Prefix Delegation을 사용할 수 있다. 개별 IPv4 주소 대신 /28 등의 Prefix를 ENI에 위임받아 Pod 주소 공간을 확보하는 방식으로, Node의 Pod IP 수용량을 증가시킬 수 있다.

```yaml
ipam:
  mode: eni

eni:
  enabled: true
```

교재에서는 ENI IPAM의 IPv6 미지원을 언급하지만, Cilium 1.20.6 공식 문서에서는 IPv6 지원을 Beta로 안내한다. 실제 사용 시 설치 버전과 AWS Subnet 조건을 확인해야 한다.

## 8. IPv6 Clusters

### Dual Stack (IPv4/IPv6)

Kind에서 Dual Stack Cluster를 구성하려면 다음과 같이 설정한다.

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
networking:
  disableDefaultCNI: true
  ipFamily: dual
```

Cilium에서도 IPv6 지원을 활성화해야 한다.

```yaml
ipv4:
  enabled: true
ipv6:
  enabled: true
ipam:
  mode: kubernetes
```

```bash
kubectl get node kind-worker -o jsonpath='{.spec.podCIDRs}'
kubectl get pod pod-worker -o jsonpath='{.status.podIPs}'
```

예시 출력:

```text
Node PodCIDRs: ["10.244.1.0/24","fd00:10:244:1::/64"]
Pod IPs:       10.244.1.117, fd00:10:244:1::8204
```

Service의 Address Family는 `ipFamilyPolicy`와 `ipFamilies`를 통해 제어한다.

```yaml
spec:
  ipFamilyPolicy: PreferDualStack
  ipFamilies:
    - IPv6
    - IPv4
```

| ipFamilyPolicy | 설명 |
| --- | --- |
| SingleStack | 하나의 Address Family 사용 |
| PreferDualStack | 가능하면 Dual Stack 사용 |
| RequireDualStack | Dual Stack을 반드시 사용 |

위 예시에서는 IPv6가 Primary Address Family가 되며, Service의 전체 ClusterIP 목록은 `spec.clusterIPs`에서 확인할 수 있다.

DNS A Record는 IPv4, AAAA Record는 IPv6 주소를 반환한다. 다음과 같이 각각의 연결성을 확인할 수 있다.

```bash
nslookup -type=A echoserver
nslookup -type=AAAA echoserver

curl -4 http://echoserver
curl -6 http://echoserver
```

### Single Stack (IPv6 Only)

IPv6 Only Cluster는 Pod와 일반 ClusterIP Service에 IPv6 주소만 할당한다.

```yaml
ipv4:
  enabled: false
ipv6:
  enabled: true
ipam:
  mode: kubernetes
routingMode: native
autoDirectNodeRoutes: true
ipv6NativeRoutingCIDR: "2001:db8:10::/48"
```

Kind 실습 시에는 `ipFamily: ipv6`로 설정하고 Pod CIDR과 Service CIDR이 겹치지 않도록 지정한다. 예를 들어 Pod에는 `2001:db8:10::/48`, Service에는 `2001:db8:20::/112`를 사용할 수 있다. 해당 주소는 문서 및 실습용이며 실제 운영 주소로 사용하지 않는다.

IPv6 Only 환경에서는 외부 Container Registry, API Endpoint 등의 IPv6 지원 여부를 확인해야 한다. IPv4 Only Endpoint에 접근해야 하는 경우 DNS64 및 NAT64와 같은 전환 기술을 고려할 수 있다.

## 9. IPAM Mode 비교

| 구분 | Host Scope | Cluster Pool | Multi-Pool | CRD-Backed | ENI |
| --- | --- | --- | --- | --- | --- |
| 주소 공급 주체 | Kubernetes | Cilium Operator | Cilium Operator | 외부 Controller | AWS + Cilium |
| 주요 Resource | Node | CiliumNode | CiliumNode, CiliumPodIPPool | CiliumNode | CiliumNode |
| Node별 추가 주소 공간 공급 | 불가 | 불가 | 가능 | 외부 구현에 따름 | IP/Prefix 할당 |
| Workload별 Pool 선택 | 불가 | 불가 | 가능 | 외부 구현에 따름 | 기본 미지원 |
| 사용 환경 | 일반 Kubernetes | 일반 Kubernetes | Multi-Tenant | 외부 IPAM 연동 | AWS VPC |

Host Scope와 Cluster Pool의 핵심적인 차이는 Node별 CIDR을 누가 할당하는지에 있다. Multi-Pool은 이를 확장하여 하나의 Node에 여러 Pool의 CIDR을 공급하고 필요한 주소 공간을 동적으로 할당하는 방식이다.

운영 환경에서 IPAM Mode를 선택할 때는 Cluster 규모, Node별 Pod 밀도, 전체 주소 공간, Underlay Network와의 주소 중복, Tenant별 주소 구분 필요 여부를 함께 고려해야 한다. IPAM 전환은 일반적인 설정 변경과 달리 기존 주소 및 Routing 상태에 영향을 줄 수 있으므로 해당 버전에서 문서화된 Migration 절차를 확인해야 한다.

## References

- Cilium: Up & Running, Chapter 4 — IP Address Management
- [Cilium IP Address Management](https://docs.cilium.io/en/stable/network/concepts/ipam/)
- [Kubernetes Host Scope](https://docs.cilium.io/en/stable/network/concepts/ipam/kubernetes/)
- [Cluster Scope](https://docs.cilium.io/en/stable/network/concepts/ipam/cluster-pool/)
- [Multi-Pool IPAM](https://docs.cilium.io/en/stable/network/concepts/ipam/multi-pool/)
- [CRD-Backed IPAM](https://docs.cilium.io/en/stable/network/concepts/ipam/crd/)
- [AWS ENI](https://docs.cilium.io/en/stable/network/concepts/ipam/eni/)
- [Helm Reference](https://docs.cilium.io/en/stable/helm-reference/)
- [Kubernetes IPv4/IPv6 Dual Stack](https://kubernetes.io/docs/concepts/services-networking/dual-stack/)
- [RFC 3849 — IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849)
- [RFC 9637 — Expanding the IPv6 Documentation Space](https://www.rfc-editor.org/rfc/rfc9637)

*그림은 교재의 동작 원리와 Cilium 공식 문서를 바탕으로 재구성했으며, 명령어 출력은 교재 및 설명용 예시이다.*
