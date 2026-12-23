---
title: CKAD-Readiness & Liveness Probe
date: '2026-12-24'
tags: ['기술', 'CKAD', 'kubernetes']
draft: false
summary: Readiness Probe와 Liveness Probe 정리
---
## Kubernetes Readiness Probe & Liveness Probe 정리

### 1. Probe란?

Kubernetes에서 Probe는 컨테이너 안의 애플리케이션 상태를 확인하는 검사이다.

대표적으로 다음 두 가지가 중요하다.

```
Readiness Probe
Liveness Probe
```

두 Probe는 모두 애플리케이션 상태를 확인하지만 목적이 다르다.

```
Readiness Probe = 트래픽을 받을 준비가 되었는지 확인
Liveness Probe = 애플리케이션이 정상적으로 살아있는지 확인
```

쉽게 말하면 다음과 같다.

```
Readiness Probe 실패
→ “아직 트래픽 보내지 마”

Liveness Probe 실패
→ “얘는 비정상 상태니까 재시작해”
```

---

## 2. Pod 상태와 READY의 의미

Pod는 생성된 뒤 여러 상태를 거친다.

```
Pending
ContainerCreating
Running
Succeeded / Failed
```

### Pending

Pod가 처음 생성되면 `Pending` 상태가 된다.

이 단계에서 Scheduler는 Pod를 어느 Node에 배치할지 결정한다.

만약 적절한 Node를 찾지 못하면 Pod는 계속 `Pending` 상태에 머문다.

확인:

```bash
kubectl describe pod <pod-name>
```

예를 들어 리소스가 부족하거나 Node Affinity 조건이 맞지 않으면 Events에 이유가 표시된다.

### ContainerCreating

Pod가 특정 Node에 배치되면 컨테이너 이미지를 Pull하고 컨테이너를 생성한다.

이때 상태가 `ContainerCreating`으로 보일 수 있다.

### Running

Pod 안의 컨테이너가 실행되면 Pod는 `Running` 상태가 된다.

하지만 중요한 점이 있다.

> Pod가 Running이라고 해서 애플리케이션이 사용자 요청을 받을 준비가 끝났다는 뜻은 아니다.
> 

---

## 3. Pod Conditions

Pod에는 단순한 상태 외에도 여러 조건이 있다.

`kubectl describe pod` 명령으로 확인할 수 있다.

```bash
kubectl describe pod <pod-name>
```

대표적인 Conditions는 다음과 같다.

```
PodScheduled
Initialized
ContainersReady
Ready
```

### PodScheduled

Pod가 Node에 스케줄되면 `True`가 된다.

### Initialized

Init Container 등이 완료되어 Pod 초기화가 끝나면 `True`가 된다.

### ContainersReady

Pod 안의 모든 컨테이너가 준비되면 `True`가 된다.

### Ready

Pod가 실제로 트래픽을 받을 준비가 되었는지를 나타낸다.

---

## 4. kubectl get pods의 READY 의미

```bash
kubectl get pods
```

출력 예:

```
NAME      READY   STATUS    RESTARTS   AGE
webapp    1/1     Running   0          1m
```

여기서 `READY`는 Pod 안의 컨테이너가 준비되었는지를 나타낸다.

```
1/1 = 컨테이너 1개 중 1개가 Ready
0/1 = 컨테이너 1개 중 0개가 Ready
```

즉 `STATUS`가 `Running`이어도 `READY`가 `0/1`이면 아직 트래픽을 받을 준비가 안 된 상태일 수 있다.

---

## 5. 왜 Probe가 필요한가?

Kubernetes는 기본적으로 컨테이너가 실행 중이면 애플리케이션도 정상이라고 생각할 수 있다.

하지만 실제로는 그렇지 않을 수 있다.

예를 들어:

```
컨테이너는 실행 중이지만 애플리케이션 초기화가 끝나지 않음
웹 서버가 아직 사용자 요청을 받을 준비가 안 됨
애플리케이션이 무한 루프에 빠짐
내부 데드락으로 요청에 응답하지 않음
프로세스는 살아있지만 API 응답이 불가능함
```

이런 상황에서 Probe가 없으면 Kubernetes는 애플리케이션의 실제 상태를 정확히 알기 어렵다.

그래서 Readiness Probe와 Liveness Probe를 사용한다.

---

## 6. Readiness Probe란?

Readiness Probe는 컨테이너 안의 애플리케이션이 **트래픽을 받을 준비가 되었는지** 확인하는 검사이다.

Readiness Probe가 성공하기 전까지 Kubernetes는 해당 Pod를 Ready 상태로 보지 않는다.

즉 Service는 그 Pod로 트래픽을 보내지 않는다.

```
Readiness Probe 실패
→ Pod는 Running일 수 있음
→ 하지만 Ready는 아님
→ Service가 트래픽을 보내지 않음

Readiness Probe 성공
→ Pod Ready 상태
→ Service가 트래픽을 보냄
```

---

## 7. Readiness Probe가 필요한 상황

컨테이너가 시작됐다고 해서 애플리케이션이 바로 준비되는 것은 아니다.

예를 들어:

```
간단한 스크립트 → 거의 즉시 준비
데이터베이스 → 시작까지 몇 초 필요
Jenkins 같은 웹 서버 → 초기화에 10~15초 이상 필요
대형 애플리케이션 → 워밍업에 수십 초 또는 몇 분 필요
```

이 상태에서 Service가 바로 트래픽을 보내면 아직 준비되지 않은 Pod로 요청이 들어갈 수 있다.

결과적으로 다음 문제가 생긴다.

```
사용자 요청 실패
일시적인 서비스 장애
배포 중 일부 트래픽 오류
새 Pod로 너무 빨리 트래픽 유입
```

이 문제를 막기 위해 Readiness Probe를 사용한다.

---

## 8. Service와 Readiness Probe 관계

Service는 Ready 상태인 Pod에만 트래픽을 보낸다.

예를 들어 Deployment에 Pod가 3개 있다고 하자.

```
Pod 1 = Ready
Pod 2 = Ready
Pod 3 = 새로 생성 중, 아직 준비 안 됨
```

Readiness Probe가 없으면 Service가 Pod 3에도 바로 트래픽을 보낼 수 있다.

하지만 Readiness Probe가 있으면 다음처럼 동작한다.

```
Pod 3의 Probe 성공 전
→ Service는 Pod 1, Pod 2에만 트래픽 전달

Pod 3의 Probe 성공 후
→ Service가 Pod 3에도 트래픽 전달
```

즉 배포 중 사용자 요청 실패를 줄일 수 있다.

---

## 9. Readiness Probe 실패 시 동작

Readiness Probe가 실패하면 Pod는 죽지 않는다.

대신 Ready 상태에서 제외된다.

```
Readiness Probe 실패
→ Pod는 Running 상태일 수 있음
→ Ready 조건은 False
→ Service Endpoint에서 제외
→ 트래픽을 받지 않음
```

중요한 점은 Readiness Probe 실패가 컨테이너 재시작을 의미하지 않는다는 것이다.

---

## 10. Liveness Probe란?

Liveness Probe는 컨테이너 안의 애플리케이션이 **정상적으로 살아있는지** 확인하는 검사이다.

검사에 실패하면 Kubernetes는 해당 컨테이너를 비정상으로 판단한다.

그리고 컨테이너를 종료한 뒤 재시작한다.

```
Liveness Probe 성공
→ 컨테이너 정상 유지

Liveness Probe 실패
→ 컨테이너 비정상 판단
→ 컨테이너 종료
→ Kubernetes가 컨테이너 재시작
```

즉 Liveness Probe는 장애가 발생한 컨테이너를 자동 복구하는 데 사용된다.

---

## 11. Liveness Probe가 필요한 상황

Kubernetes는 컨테이너 프로세스가 죽으면 자동으로 재시작할 수 있다.

하지만 컨테이너는 살아있는데 애플리케이션이 정상 동작하지 않는 경우가 있다.

예를 들어:

```
애플리케이션이 무한 루프에 빠짐
서버가 요청에 응답하지 않음
내부 데드락 발생
웹 서버 프로세스는 살아있지만 API 응답 불가
```

이 경우 Kubernetes 입장에서는 컨테이너가 계속 실행 중이므로 정상으로 판단할 수 있다.

하지만 실제 사용자는 응답을 받지 못한다.

이때 Liveness Probe를 사용하면 애플리케이션이 비정상 상태인지 확인하고 컨테이너를 재시작할 수 있다.

---

## 12. Readiness Probe와 Liveness Probe 차이

| 구분 | Readiness Probe | Liveness Probe |
| --- | --- | --- |
| 목적 | 트래픽 받을 준비 여부 확인 | 애플리케이션 생존 여부 확인 |
| 실패 시 | Service 트래픽 대상에서 제외 | 컨테이너 재시작 |
| 컨테이너 재시작 여부 | 재시작하지 않음 | 재시작함 |
| Pod 상태 | Running이지만 Ready가 아닐 수 있음 | 재시작으로 RESTARTS 증가 가능 |
| 사용 상황 | 앱 초기화, 워밍업, 일시적 준비 안 됨 | 앱 멈춤, 데드락, 비정상 상태 |
| Service 영향 | Endpoint에서 제외 | 컨테이너가 다시 시작됨 |

핵심 차이는 다음과 같다.

```
Readiness Probe
= 트래픽 받을 준비가 되었는지 확인
= 실패해도 컨테이너 재시작하지 않음
= Service Endpoint에서 제외

Liveness Probe
= 애플리케이션이 살아있는지 확인
= 실패하면 컨테이너 재시작
= 장애 복구 목적
```

---

## 13. Probe는 개발자가 정의해야 한다

Kubernetes는 컨테이너 안의 애플리케이션이 진짜 정상인지 자동으로 알 수 없다.

애플리케이션마다 정상 상태의 기준이 다르기 때문이다.

예를 들어:

```
웹 애플리케이션
→ /health, /ready, /live API가 정상 응답하면 정상

데이터베이스
→ 특정 TCP 포트가 열려 있으면 정상

커스텀 애플리케이션
→ 특정 명령어 또는 스크립트가 성공하면 정상
```

따라서 개발자가 애플리케이션의 정상 기준에 맞게 Probe를 설정해야 한다.

---

## 14. Probe 설정 방식

Readiness Probe와 Liveness Probe 모두 다음 세 가지 방식으로 설정할 수 있다.

```
HTTP GET 방식
TCP Socket 방식
Exec Command 방식
```

---

## 15. HTTP GET Probe

웹 애플리케이션에서 가장 자주 사용한다.

특정 HTTP path와 port로 요청을 보내서 정상 응답이 오면 성공으로 판단한다.

### Readiness Probe 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-readiness
spec:
  containers:
  - name: webapp
    image: nginx
    readinessProbe:
      httpGet:
        path: /
        port: 80
```

의미:

```
Kubernetes가 컨테이너의 80번 포트에 HTTP GET / 요청을 보낸다.
정상 응답이 오면 Pod를 Ready로 판단한다.
```

### Liveness Probe 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-liveness
spec:
  containers:
  - name: webapp
    image: nginx
    livenessProbe:
      httpGet:
        path: /
        port: 80
```

의미:

```
Kubernetes가 컨테이너의 80번 포트로 HTTP GET / 요청을 보낸다.
정상 응답이 오면 컨테이너가 살아있다고 판단한다.
실패하면 컨테이너를 재시작할 수 있다.
```

실무에서는 보통 다음과 같은 endpoint를 사용한다.

```
/ready
/health
/live
/healthz
/actuator/health
```

---

## 16. TCP Socket Probe

TCP Socket Probe는 특정 포트가 열렸는지 확인한다.

데이터베이스나 TCP 서버처럼 특정 포트로 동작하는 애플리케이션에 사용할 수 있다.

### Readiness Probe 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-readiness
spec:
  containers:
  - name: mysql
    image: mysql
    readinessProbe:
      tcpSocket:
        port: 3306
```

의미:

```
컨테이너의 3306 포트에 TCP 연결이 가능한지 확인한다.
연결 가능하면 Ready로 판단한다.
```

### Liveness Probe 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-liveness
spec:
  containers:
  - name: mysql
    image: mysql
    livenessProbe:
      tcpSocket:
        port: 3306
```

의미:

```
컨테이너의 3306 포트에 TCP 연결이 가능하면 살아있다고 판단한다.
```

---

## 17. Exec Command Probe

Exec Command Probe는 컨테이너 안에서 특정 명령어를 실행하고, 성공 종료 코드가 나오면 성공으로 판단한다.

### Readiness Probe 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-exec
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    readinessProbe:
      exec:
        command:
        - cat
        - /tmp/ready
```

의미:

```
컨테이너 안에서 cat /tmp/ready 명령 실행
명령이 성공하면 Ready
명령이 실패하면 Not Ready
```

### Liveness Probe 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-exec
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
```

의미:

```
컨테이너 안에서 cat /tmp/healthy 명령 실행
명령 성공 → 정상
명령 실패 → 비정상
```

커스텀 스크립트도 사용할 수 있다.

```yaml
readinessProbe:
  exec:
    command:
    - sh
    - -c
    - /app/check-ready.sh
```

```yaml
livenessProbe:
  exec:
    command:
    - sh
    - -c
    - /app/check-live.sh
```

---

## 18. Probe 공통 옵션

Readiness Probe와 Liveness Probe는 공통 옵션을 사용할 수 있다.

### initialDelaySeconds

Probe를 시작하기 전 대기 시간이다.

```yaml
initialDelaySeconds: 10
```

의미:

```
컨테이너 시작 후 10초 뒤부터 Probe를 실행한다.
```

애플리케이션이 시작하는 데 시간이 걸릴 때 사용한다.

---

### periodSeconds

Probe를 몇 초마다 실행할지 설정한다.

```yaml
periodSeconds: 5
```

의미:

```
5초마다 Probe를 실행한다.
```

기본값은 보통 10초이다.

---

### failureThreshold

몇 번 연속 실패하면 실패로 판단할지 설정한다.

```yaml
failureThreshold: 3
```

의미:

```
Probe가 연속 3번 실패하면 최종 실패로 판단한다.
```

Readiness Probe에서는 이 기준을 넘으면 Ready 상태에서 제외된다.

Liveness Probe에서는 이 기준을 넘으면 컨테이너가 재시작될 수 있다.

---

### successThreshold

몇 번 연속 성공하면 성공으로 판단할지 설정한다.

```yaml
successThreshold: 1
```

일반적으로 기본값을 많이 사용한다.

---

### timeoutSeconds

Probe 응답을 몇 초까지 기다릴지 설정한다.

```yaml
timeoutSeconds: 2
```

의미:

```
2초 안에 응답이 없으면 Probe 실패로 판단한다.
```

---

## 19. Readiness와 Liveness를 함께 설정한 예시

실무에서는 둘을 같이 설정하는 경우가 많다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
  - name: webapp
    image: nginx
    ports:
    - containerPort: 80

    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5

    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 15
      periodSeconds: 10
```

의미:

```
Readiness Probe
→ 앱이 트래픽 받을 준비가 됐는지 확인
→ 실패하면 Service 트래픽 대상에서 제외

Liveness Probe
→ 앱이 살아있는지 확인
→ 실패하면 컨테이너 재시작
```

보통 Liveness Probe의 `initialDelaySeconds`를 Readiness보다 더 길게 잡는다.

왜냐하면 앱이 시작 중인데 너무 빨리 Liveness Probe가 실패하면, 컨테이너가 계속 재시작될 수 있기 때문이다.

---

## 20. 중요한 주의점

Liveness Probe를 너무 빡빡하게 설정하면 오히려 문제가 될 수 있다.

예를 들어 애플리케이션이 시작하는 데 30초가 걸리는데, Liveness Probe를 5초 뒤부터 실행하면 계속 실패할 수 있다.

결과:

```
앱 시작 중
→ Liveness Probe 실패
→ 컨테이너 재시작
→ 다시 시작 중
→ 또 실패
→ CrashLoopBackOff 가능
```

따라서 애플리케이션 시작 시간이 길다면 `initialDelaySeconds`를 충분히 설정해야 한다.

또는 초기 시작 검사는 `startupProbe`를 사용할 수도 있다.

---

## 21. Deployment에서 Readiness Probe가 중요한 이유

Deployment나 ReplicaSet은 여러 Pod를 운영한다.

예를 들어 Service가 3개의 Pod로 트래픽을 보내고 있다고 하자.

```
Pod 1 = Ready
Pod 2 = Ready
Pod 3 = 새로 생성 중
```

새 Pod가 생성되자마자 Ready로 판단되면 Service가 바로 트래픽을 보낼 수 있다.

하지만 애플리케이션이 아직 준비되지 않았다면 일부 사용자는 오류를 경험한다.

Readiness Probe를 설정하면 새 Pod가 실제로 준비될 때까지 Service가 트래픽을 보내지 않는다.

```
Readiness Probe 설정 전
→ 새 Pod 생성 즉시 트래픽 유입 가능
→ 사용자 요청 실패 가능

Readiness Probe 설정 후
→ 새 Pod가 준비될 때까지 트래픽 차단
→ 안정적인 배포 가능
```

---

## 22. CKAD에서 자주 나올 수 있는 문제 형태

### 문제 예시 1

```
Create a pod named webapp using image nginx.
Configure a readiness probe that checks HTTP path / on port 80.
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
  - name: webapp
    image: nginx
    readinessProbe:
      httpGet:
        path: /
        port: 80
```

---

### 문제 예시 2

```
Create a pod named webapp using image nginx.
Configure a liveness probe that checks HTTP path / on port 80.
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
  - name: webapp
    image: nginx
    livenessProbe:
      httpGet:
        path: /
        port: 80
```

---

### 문제 예시 3

```
Configure a readiness probe with initial delay of 10 seconds and period of 5 seconds.
```

YAML:

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 5
```

---

### 문제 예시 4

```
Configure a liveness probe with initial delay of 10 seconds and period of 5 seconds.
```

YAML:

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 5
```

---

### 문제 예시 5

```
Create a readiness probe that checks TCP port 3306.
```

YAML:

```yaml
readinessProbe:
  tcpSocket:
    port: 3306
```

---

### 문제 예시 6

```
Create a liveness probe that runs the command cat /tmp/healthy.
```

YAML:

```yaml
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
```

---

## 23. 자주 쓰는 확인 명령어

Pod 상태 확인:

```bash
kubectl get pods
```

Pod Ready 상태 확인:

```bash
kubectl get pods
```

상세 확인:

```bash
kubectl describe pod <pod-name>
```

Readiness Probe 실패 원인은 보통 `Events`에 표시된다.

Liveness Probe 실패 시 Events에서 다음과 같은 메시지를 볼 수 있다.

```
Liveness probe failed
Killing container
```

재시작 횟수 확인:

```bash
kubectl get pods
```

출력의 `RESTARTS` 확인:

```
NAME      READY   STATUS    RESTARTS   AGE
webapp    1/1     Running   3          5m
```

특정 Pod의 Endpoint 포함 여부 확인:

```bash
kubectl get endpoints
```

또는 특정 Service 확인:

```bash
kubectl describe svc <service-name>
```

로그 확인:

```bash
kubectl logs <pod-name>
```

이전 컨테이너 로그 확인:

```bash
kubectl logs <pod-name> --previous
```

특정 컨테이너 로그 확인:

```bash
kubectl logs <pod-name> -c <container-name>
```

Pod가 어느 Node에 있는지 확인:

```bash
kubectl get pod -o wide
```

---

## 24. 최종 정리

```
Probe는 컨테이너 안의 애플리케이션 상태를 확인하는 검사이다.

Readiness Probe는 애플리케이션이 트래픽을 받을 준비가 되었는지 확인한다.

Readiness Probe가 실패하면 Pod는 죽지 않고 Service 트래픽 대상에서 제외된다.

Readiness Probe가 성공하면 Pod는 Ready 상태가 되고 Service가 트래픽을 보낸다.

Liveness Probe는 애플리케이션이 정상적으로 살아있는지 확인한다.

Liveness Probe가 실패하면 Kubernetes는 컨테이너를 종료하고 재시작한다.

Pod가 Running 상태여도 애플리케이션이 준비되지 않았거나 정상 동작하지 않을 수 있다.

Probe는 HTTP GET, TCP Socket, Exec Command 방식으로 설정할 수 있다.

initialDelaySeconds는 Probe 시작 전 대기 시간이다.

periodSeconds는 Probe 실행 주기이다.

failureThreshold는 실패 허용 횟수이다.

timeoutSeconds는 Probe 응답 대기 시간이다.

Readiness는 트래픽 제어용이고, Liveness는 장애 복구용이다.

Liveness Probe를 너무 빠르게 시작하면 앱 초기화 중 계속 재시작될 수 있으므로 주의해야 한다.
```

## 한 줄 요약

Readiness Probe는 트래픽을 받을 준비가 되었는지 확인하여 Service 트래픽을 제어하고, Liveness Probe는 애플리케이션이 정상적으로 살아있는지 확인하여 실패 시 컨테이너를 재시작한다.
