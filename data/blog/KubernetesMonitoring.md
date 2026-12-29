---
title: CKAD-Monitoring
date: '2026-12-29'
tags: ['기술', 'CKAD', 'kubernetes']
draft: false
summary: Metrics Server와 kubectl top 정리
---
## Kubernetes Monitoring 참고 정리

### 1. Kubernetes Monitoring이란?

Kubernetes Monitoring은 클러스터와 애플리케이션의 리소스 사용량과 상태를 확인하는 것이다.

주로 다음과 같은 정보를 확인한다.

```
Node 수준 메트릭
Pod 수준 메트릭
CPU 사용량
Memory 사용량
Network 사용량
Disk 사용량
```

예를 들어 다음 내용을 알고 싶을 수 있다.

```
클러스터에 Node가 몇 개인가?
정상 상태의 Node는 몇 개인가?
각 Node의 CPU와 Memory 사용량은 어느 정도인가?
Pod는 몇 개 실행 중인가?
각 Pod의 CPU와 Memory 사용량은 어느 정도인가?
```

---

## 2. Kubernetes 기본 모니터링 한계

Kubernetes 자체에는 완전한 기능을 갖춘 모니터링 시스템이 기본 내장되어 있지 않다.

따라서 별도의 모니터링 도구를 사용한다.

대표적인 도구는 다음과 같다.

```
Metrics Server
Prometheus
Elastic Stack
Datadog
Dynatrace
```

CKAD에서는 Prometheus, Elastic Stack, Datadog 같은 고급 모니터링 도구까지 깊게 알 필요는 없다.

---

## 3. Metrics Server란?

Metrics Server는 Kubernetes 클러스터에서 CPU와 Memory 같은 기본 리소스 메트릭을 수집하는 구성 요소이다.

Metrics Server는 각 Node와 Pod의 메트릭을 가져와 집계한다.

```
Node CPU 사용량
Node Memory 사용량
Pod CPU 사용량
Pod Memory 사용량
```

하지만 Metrics Server는 단순하고 가벼운 모니터링 구성 요소이다.

중요한 특징은 다음과 같다.

```
클러스터당 보통 하나의 Metrics Server를 사용한다.
Node와 Pod의 CPU/Memory 사용량을 수집한다.
메트릭을 메모리에 저장한다.
장기 저장용 모니터링 시스템은 아니다.
과거 메트릭 분석은 제공하지 않는다.
```

즉 Metrics Server는 현재 리소스 사용량을 확인하는 데 적합하다.

과거 데이터 분석, 대시보드, 알림, 장기 저장이 필요하면 Prometheus 같은 별도 도구를 사용한다.

---

## 4. Metrics Server는 어디서 메트릭을 가져오는가?

각 Kubernetes Node에는 `kubelet`이 실행된다.

`kubelet`은 Node에서 Pod를 실행하고 관리하는 에이전트이다.

kubelet 안에는 컨테이너 리소스 사용량을 수집하는 구성 요소가 있다.

강의에서는 이를 `cAdvisor`, 즉 Container Advisor라고 설명한다.

흐름은 다음과 같다.

```
Pod / Container
→ cAdvisor가 리소스 사용량 수집
→ kubelet이 메트릭 노출
→ Metrics Server가 각 Node의 kubelet에서 메트릭 수집
→ kubectl top 명령으로 확인
```

---

## 5. kubectl top 명령

Metrics Server가 설치되어 있으면 `kubectl top` 명령으로 현재 리소스 사용량을 확인할 수 있다.

### Node 리소스 사용량 확인

```bash
kubectl top node
```

또는:

```bash
kubectl top nodes
```

출력 예:

```
NAME           CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
controlplane   166m         8%     1200Mi          40%
node01         80m          4%     900Mi           30%
```

의미:

```
각 Node의 CPU와 Memory 사용량을 보여준다.
```

---

### Pod 리소스 사용량 확인

```bash
kubectl top pod
```

또는:

```bash
kubectl top pods
```

출력 예:

```
NAME      CPU(cores)   MEMORY(bytes)
webapp    5m           50Mi
redis     20m          120Mi
```

의미:

```
각 Pod의 CPU와 Memory 사용량을 보여준다.
```

---

### Namespace 지정

특정 Namespace의 Pod 메트릭을 보고 싶으면 `-n` 옵션을 사용한다.

```bash
kubectl top pod -n <namespace>
```

예:

```bash
kubectl top pod -n kube-system
```

---

### 모든 Namespace의 Pod 확인

```bash
kubectl top pod -A
```

또는:

```bash
kubectl top pod --all-namespaces
```

---

## 6. Metrics Server가 없을 때

Metrics Server가 설치되어 있지 않으면 `kubectl top` 명령이 동작하지 않을 수 있다.

예를 들어 다음과 같은 오류가 날 수 있다.

```
error: Metrics API not available
```

또는:

```
metrics not available yet
```

이 경우 Metrics Server가 설치되어 있지 않거나, 아직 메트릭을 수집하지 못한 상태일 수 있다.

Metrics Server는 설치 직후 바로 데이터가 보이지 않을 수 있고, 잠시 수집 시간이 필요하다.

---

## 7. Minikube에서 Metrics Server 활성화

Minikube 환경에서는 addon으로 Metrics Server를 활성화할 수 있다.

```bash
minikube addons enable metrics-server
```

활성화 후 잠시 기다린 뒤 확인한다.

```bash
kubectl top node
kubectl top pod
```

---

## 8. 일반 Kubernetes 환경에서 Metrics Server 설치

일반 클러스터에서는 Metrics Server 배포 YAML을 적용해서 설치할 수 있다.

강의에서는 GitHub의 Metrics Server 배포 파일을 사용한다고 설명한다.

개념적으로는 다음 흐름이다.

```
Metrics Server manifest 적용
→ Metrics Server Pod, Service, RBAC 생성
→ Metrics Server가 kubelet에서 메트릭 수집
→ kubectl top 명령 사용 가능
```

CKAD에서는 Metrics Server 설치 방법을 깊게 외울 필요는 낮다.

시험에서는 보통 이미 필요한 환경이 준비되어 있거나, `kubectl top` 명령 사용 정도만 알아두면 된다.

---

## 9. CKAD 관점에서 볼 내용

이 강의는 CKAD에서 핵심으로 깊게 파고들 내용은 아니다.

CKAD에서 중요도는 다음 정도로 보면 된다.

| 내용 | CKAD 중요도 | 비고 |
| --- | --- | --- |
| `kubectl top pod` | 중간 | 리소스 확인용으로 알아두기 |
| `kubectl top node` | 낮음~중간 | 클러스터 상태 확인용 |
| Metrics Server 개념 | 낮음 | `kubectl top`이 이것을 사용한다는 정도 |
| Metrics Server 설치 | 낮음 | CKAD 핵심 아님 |
| cAdvisor 구조 | 낮음 | 참고용 |
| Prometheus / Elastic Stack | 낮음 | CKAD 핵심 아님 |
| Datadog / Dynatrace | 낮음 | 참고용 |
| 장기 메트릭 저장/분석 | 낮음 | CKAD보다 운영/모니터링 영역 |

---

## 10. CKAD에서 알아둘 명령어

```bash
kubectl top node
```

```bash
kubectl top pod
```

```bash
kubectl top pod -n <namespace>
```

```bash
kubectl top pod -A
```

이 정도만 기억하면 충분하다.

---

## 11. Logging과 Monitoring 차이

앞에서 배운 Logging과 Monitoring은 다르다.

| 구분 | Logging | Monitoring |
| --- | --- | --- |
| 목적 | 애플리케이션 로그 확인 | 리소스 사용량/상태 확인 |
| 대표 명령 | `kubectl logs` | `kubectl top` |
| 확인 내용 | 에러 메시지, 출력 로그 | CPU, Memory 사용량 |
| CKAD 중요도 | 높음 | 낮음~중간 |

예를 들어:

```bash
kubectl logs webapp
```

은 애플리케이션이 출력한 로그를 보는 명령이다.

```bash
kubectl top pod
```

은 Pod의 CPU와 Memory 사용량을 보는 명령이다.

---

## 12. 최종 정리

```
Kubernetes Monitoring은 Node와 Pod의 리소스 사용량을 확인하는 것이다.

Kubernetes 자체에는 완전한 모니터링 솔루션이 기본 제공되지 않는다.

Metrics Server는 CPU와 Memory 같은 기본 리소스 메트릭을 수집하는 가벼운 구성 요소이다.

Metrics Server는 메트릭을 메모리에 저장하며, 과거 데이터 분석이나 장기 저장 용도는 아니다.

장기 저장, 대시보드, 알림이 필요하면 Prometheus, Elastic Stack, Datadog 같은 별도 도구를 사용한다.

kubectl top node 명령으로 Node의 CPU/Memory 사용량을 확인할 수 있다.

kubectl top pod 명령으로 Pod의 CPU/Memory 사용량을 확인할 수 있다.

kubectl top 명령은 Metrics Server가 설치되어 있어야 동작한다.

CKAD에서는 Metrics Server 설치나 Prometheus 같은 고급 모니터링보다 kubectl top 명령 정도만 알아두면 된다.
```

## 한 줄 요약

Monitoring은 Pod와 Node의 CPU/Memory 사용량을 확인하는 것이며, CKAD에서는 고급 모니터링 도구보다 `kubectl top pod`, `kubectl top node` 정도만 참고용으로 알아두면 된다.
