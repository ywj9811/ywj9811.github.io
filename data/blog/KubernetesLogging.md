---
title: CKAD-Logging
date: '2026-12-24'
tags: ['기술', 'CKAD', 'kubernetes']
draft: false
summary: kubectl logs로 Pod 로그 확인하기
---
## Kubernetes Logging 정리

### 1. Docker에서 로그 확인

Docker 컨테이너를 실행하면 애플리케이션 로그가 표준 출력으로 출력된다.

예를 들어 이벤트를 생성하는 컨테이너를 실행한다고 하자.

```bash
docker run kodekloud/event-simulator
```

컨테이너를 포그라운드로 실행하면 로그가 터미널에 바로 출력된다.

하지만 백그라운드에서 실행하면 로그가 바로 보이지 않는다.

```bash
docker run -d kodekloud/event-simulator
```

이때 로그를 확인하려면 `docker logs` 명령을 사용한다.

```bash
docker logs <container-id>
```

실시간으로 로그를 계속 보고 싶으면 `-f` 옵션을 사용한다.

```bash
docker logs -f <container-id>
```

의미:

```
-f = follow
실시간으로 로그를 계속 출력
```

---

## 2. Kubernetes에서 Pod 로그 확인

Kubernetes에서는 `kubectl logs` 명령으로 Pod 로그를 확인한다.

```bash
kubectl logs <pod-name>
```

예:

```bash
kubectl logs event-simulator-pod
```

실시간으로 로그를 보고 싶으면 Docker와 마찬가지로 `-f` 옵션을 사용한다.

```bash
kubectl logs -f <pod-name>
```

의미:

```
Pod 안의 컨테이너 로그를 실시간으로 확인한다.
```

---

## 3. 기본 Pod 로그 예시

예를 들어 다음과 같은 Pod가 있다고 하자.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: event-simulator-pod
spec:
  containers:
  - name: event-simulator
    image: kodekloud/event-simulator
```

로그 확인:

```bash
kubectl logs event-simulator-pod
```

실시간 로그 확인:

```bash
kubectl logs -f event-simulator-pod
```

---

## 4. Multi-Container Pod에서 로그 확인

Pod 안에는 여러 개의 컨테이너가 있을 수 있다.

예를 들어 하나의 Pod 안에 두 컨테이너가 있다고 하자.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: event-simulator
    image: kodekloud/event-simulator

  - name: image-processor
    image: some-image-processor
```

이 경우 단순히 Pod 이름만으로 로그를 조회하면 어떤 컨테이너의 로그를 볼지 Kubernetes가 알 수 없다.

```bash
kubectl logs multi-container-pod
```

그러면 컨테이너 이름을 지정하라는 메시지가 나올 수 있다.

> 최근 버전의 `kubectl`은 에러를 내지 않고, 기본 컨테이너(보통 첫 번째 컨테이너)의 로그를 보여주면서 `Defaulted container ...` 안내를 출력한다.
> 

따라서 Multi-Container Pod에서는 `-c` 옵션으로 컨테이너 이름을 지정해야 한다.

```bash
kubectl logs <pod-name> -c <container-name>
```

예:

```bash
kubectl logs multi-container-pod -c event-simulator
```

실시간 로그 확인:

```bash
kubectl logs -f multi-container-pod -c event-simulator
```

다른 컨테이너 로그 확인:

```bash
kubectl logs multi-container-pod -c image-processor
```

---

## 5. kubectl logs 주요 옵션

### 기본 로그 확인

```bash
kubectl logs <pod-name>
```

### 실시간 로그 확인

```bash
kubectl logs -f <pod-name>
```

### 특정 컨테이너 로그 확인

```bash
kubectl logs <pod-name> -c <container-name>
```

### 특정 컨테이너 로그 실시간 확인

```bash
kubectl logs -f <pod-name> -c <container-name>
```

### 이전에 종료된 컨테이너 로그 확인

컨테이너가 재시작된 경우 이전 컨테이너의 로그를 확인할 수 있다.

```bash
kubectl logs <pod-name> --previous
```

특정 컨테이너의 이전 로그 확인:

```bash
kubectl logs <pod-name> -c <container-name> --previous
```

---

## 6. CKAD에서 중요한 부분

CKAD에서는 고급 로깅 시스템보다 기본 로그 확인 명령이 중요하다.

반드시 알아야 하는 것은 다음이다.

```
kubectl logs <pod-name>
kubectl logs -f <pod-name>
kubectl logs <pod-name> -c <container-name>
kubectl logs <pod-name> --previous
```

특히 Multi-Container Pod에서는 `-c` 옵션이 중요하다.

```bash
kubectl logs multi-container-pod -c event-simulator
```

---

## 7. Docker 로그와 Kubernetes 로그 비교

| 구분 | Docker | Kubernetes |
| --- | --- | --- |
| 기본 로그 확인 | `docker logs <container-id>` | `kubectl logs <pod-name>` |
| 실시간 로그 | `docker logs -f <container-id>` | `kubectl logs -f <pod-name>` |
| 여러 컨테이너 | 컨테이너 ID로 구분 | `-c <container-name>` 필요 |
| 이전 컨테이너 로그 | 상황에 따라 제한적 | `--previous` 사용 |

---

## 8. 자주 나오는 상황

### 상황 1. Pod 로그 확인

```bash
kubectl logs webapp
```

### 상황 2. 로그를 실시간으로 확인

```bash
kubectl logs -f webapp
```

### 상황 3. Multi-Container Pod에서 특정 컨테이너 로그 확인

```bash
kubectl logs webapp -c app
```

### 상황 4. 재시작된 컨테이너의 이전 로그 확인

```bash
kubectl logs webapp --previous
```

### 상황 5. Multi-Container Pod에서 이전 컨테이너 로그 확인

```bash
kubectl logs webapp -c app --previous
```

---

## 9. 최종 정리

```
Kubernetes에서 Pod 로그는 kubectl logs 명령으로 확인한다.

실시간 로그를 보려면 -f 옵션을 사용한다.

Pod 안에 컨테이너가 하나만 있으면 Pod 이름만으로 로그를 볼 수 있다.

Pod 안에 컨테이너가 여러 개 있으면 -c 옵션으로 컨테이너 이름을 지정해야 한다.

컨테이너가 재시작된 경우 --previous 옵션으로 이전 컨테이너 로그를 확인할 수 있다.

CKAD에서는 고급 로깅 시스템보다 kubectl logs 사용법이 중요하다.
```

## 한 줄 요약

Kubernetes에서 로그 확인은 `kubectl logs <pod-name>`를 사용하며, Multi-Container Pod에서는 반드시 `-c <container-name>`으로 컨테이너를 지정해야 한다.
