---
title: 'CKAD-Labels, Selectors & Annotations'
date: '2027-01-03'
tags: ['기술', 'CKAD', 'kubernetes']
draft: false
summary: 'Labels, Selectors, Annotations 정리'
---
## Kubernetes Labels, Selectors, Annotations 정리

### 1. Labels와 Selectors란?

Labels와 Selectors는 Kubernetes Object를 그룹화하고 선택하기 위한 표준 방법이다.

쉽게 말하면 다음과 같다.

```
Label = Object에 붙이는 태그
Selector = Label을 기준으로 Object를 찾는 조건
```

예를 들어 동물들을 분류한다고 하자.

```
class=mammal
color=green
type=bird
```

이런 Label을 붙여두면, Selector를 사용해서 원하는 항목만 필터링할 수 있다.

```
class=mammal
→ 포유류만 선택

color=green
→ 초록색 동물만 선택

class=mammal,color=green
→ 초록색 포유류만 선택
```

Kubernetes에서도 같은 방식으로 Pod, Service, ReplicaSet, Deployment 같은 Object를 그룹화하고 연결한다.

---

## 2. Kubernetes에서 Labels가 필요한 이유

Kubernetes 클러스터에는 시간이 지나면 많은 Object가 생긴다.

예를 들어:

```
Pod
Service
ReplicaSet
Deployment
Job
ConfigMap
Secret
```

이런 Object가 수백 개, 수천 개가 될 수 있다.

이때 Label을 사용하면 다음 기준으로 Object를 쉽게 구분할 수 있다.

```
애플리케이션별
환경별
기능별
버전별
팀별
```

예:

```
app=web
env=prod
tier=frontend
version=v1
team=payment
```

---

## 3. Label 작성 위치

Label은 Object의 `metadata.labels` 아래에 작성한다.

예:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  labels:
    app: app1
    tier: frontend
    env: prod
spec:
  containers:
  - name: nginx
    image: nginx
```

의미:

```
이 Pod에는 app=app1, tier=frontend, env=prod Label이 붙어 있다.
```

Label은 원하는 만큼 여러 개 붙일 수 있다.

---

## 4. Label이 있는 Pod 조회하기

Label이 붙은 Pod를 선택하려면 `--selector` 또는 `-l` 옵션을 사용한다.

```bash
kubectl get pods --selector app=app1
```

또는 짧게:

```bash
kubectl get pods -l app=app1
```

여러 조건을 사용할 수도 있다.

```bash
kubectl get pods -l app=app1,tier=frontend
```

의미:

```
app=app1 이면서 tier=frontend 인 Pod만 조회
```

---

## 5. Label 추가, 수정, 제거

### Label 추가

```bash
kubectl label pod webapp app=app1
```

### Label 수정

이미 같은 key가 있으면 `--overwrite`를 사용한다.

```bash
kubectl label pod webapp app=app2 --overwrite
```

### Label 제거

Label key 뒤에 `-`를 붙인다.

```bash
kubectl label pod webapp app-
```

의미:

```
webapp Pod에서 app Label 제거
```

---

## 6. Labels와 Selectors의 주요 사용처

Kubernetes에서 Label과 Selector는 단순 조회뿐 아니라 Object를 서로 연결하는 데 사용된다.

대표적으로 다음 관계에서 사용된다.

```
ReplicaSet → Pod 선택
Deployment → ReplicaSet/Pod 관리
Service → Pod 선택
```

즉 Label과 Selector가 맞지 않으면 Object들이 서로 연결되지 않는다.

---

## 7. ReplicaSet에서 Labels와 Selectors

ReplicaSet은 Selector를 사용해서 어떤 Pod를 관리할지 결정한다.

중요한 점은 ReplicaSet YAML에는 Label이 두 군데 나온다는 것이다.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx
```

여기서 헷갈리기 쉬운 부분이 있다.

```
metadata.labels
→ ReplicaSet 자체의 Label

spec.template.metadata.labels
→ ReplicaSet이 생성할 Pod의 Label

spec.selector.matchLabels
→ ReplicaSet이 관리할 Pod를 찾는 조건
```

ReplicaSet이 Pod를 관리하려면 다음 두 부분이 일치해야 한다.

```
spec.selector.matchLabels
=
spec.template.metadata.labels
```

예:

```yaml
selector:
  matchLabels:
    app: web

template:
  metadata:
    labels:
      app: web
```

의미:

```
ReplicaSet은 app=web Label이 붙은 Pod를 관리한다.
```

---

## 8. ReplicaSet에서 초보자가 자주 하는 실수

다음 두 Label을 혼동하면 안 된다.

```yaml
metadata:
  labels:
    app: web
```

이건 ReplicaSet 자체의 Label이다.

반면:

```yaml
template:
  metadata:
    labels:
      app: web
```

이건 ReplicaSet이 만드는 Pod의 Label이다.

ReplicaSet이 Pod를 찾을 때 중요한 건 이것이다.

```yaml
spec:
  selector:
    matchLabels:
      app: web
```

그리고 이 Selector는 Pod template의 Label과 일치해야 한다.

```yaml
template:
  metadata:
    labels:
      app: web
```

정리하면:

```
ReplicaSet 자체 Label은 관리 대상 Pod 선택과 직접 관련 없다.

ReplicaSet의 selector.matchLabels와 Pod template labels가 맞아야 한다.
```

---

## 9. Service에서 Labels와 Selectors

Service도 Selector를 사용해서 트래픽을 보낼 Pod를 선택한다.

예:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: web
```

그리고 Pod에는 다음 Label이 있어야 한다.

```yaml
metadata:
  labels:
    app: web
```

의미:

```
Service는 app=web Label이 붙은 Pod로 트래픽을 보낸다.
```

만약 Service selector와 Pod label이 맞지 않으면 Service는 Pod를 찾지 못한다.

이 경우 Endpoint가 비어 있을 수 있다.

확인:

```bash
kubectl get endpoints
```

또는:

```bash
kubectl describe svc web-service
```

---

## 10. Service 연결 예시

Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  labels:
    app: web
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: web
```

결과:

```
Service selector app=web
→ app=web Label이 붙은 Pod 선택
→ 해당 Pod로 트래픽 전달
```

---

## 11. Deployment에서 Labels와 Selectors

Deployment도 내부적으로 Selector를 사용해서 ReplicaSet과 Pod를 관리한다.

예:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx
```

중요한 부분:

```
spec.selector.matchLabels
=
spec.template.metadata.labels
```

Deployment에서도 이 둘이 맞지 않으면 오류가 발생하거나 Pod 관리가 제대로 되지 않는다.

---

## 12. Selector 종류

Kubernetes Selector는 크게 두 가지 방식이 있다.

```
Equality-based selector
Set-based selector
```

---

### Equality-based selector

가장 많이 사용하는 방식이다.

```bash
kubectl get pods -l app=web
```

또는:

```bash
kubectl get pods -l env!=prod
```

예:

```
app=web
env=prod
tier!=backend
```

CKAD에서는 이 방식이 가장 자주 나온다.

---

### Set-based selector

여러 값 중 하나를 선택하거나 제외할 수 있다.

```bash
kubectl get pods -l 'env in (dev,prod)'
```

```bash
kubectl get pods -l 'tier notin (frontend,backend)'
```

예:

```
env in (dev,prod)
tier notin (frontend,backend)
```

---

## 13. Annotations란?

Annotations는 Object에 부가 정보를 기록하는 데 사용한다.

Label과 비슷하게 `metadata` 아래에 작성하지만 목적이 다르다.

```
Labels
→ Object를 그룹화하고 선택하기 위해 사용

Annotations
→ 정보 기록용으로 사용
```

예:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  labels:
    app: web
  annotations:
    build: "2026-06-22"
    owner: "dev-team"
    contact: "dev@example.com"
spec:
  containers:
  - name: nginx
    image: nginx
```

Annotations에는 다음과 같은 정보를 넣을 수 있다.

```
빌드 정보
버전 정보
담당자 정보
연락처
도구나 외부 시스템에서 사용하는 메타데이터
```

---

## 14. Labels와 Annotations 차이

| 구분 | Labels | Annotations |
| --- | --- | --- |
| 목적 | Object 그룹화/선택 | 부가 정보 기록 |
| Selector 사용 가능 | 가능 | 보통 선택 조건으로 사용하지 않음 |
| 예시 | `app=web`, `env=prod` | `build=2026-06-22`, `contact=dev@example.com` |
| Kubernetes 연결에 사용 | 많이 사용 | 주로 정보 저장 |
| Service/ReplicaSet 연결 | 사용됨 | 사용 안 함 |

---

## 15. CKAD에서 자주 나올 수 있는 문제 형태

### 문제 예시 1

```
Create a pod named nginx with image nginx and label app=web.
```

명령:

```bash
kubectl run nginx --image=nginx --labels app=web
```

또는 YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: web
spec:
  containers:
  - name: nginx
    image: nginx
```

---

### 문제 예시 2

```
Show all pods with label app=web.
```

명령:

```bash
kubectl get pods -l app=web
```

---

### 문제 예시 3

```
Add label env=prod to pod nginx.
```

명령:

```bash
kubectl label pod nginx env=prod
```

---

### 문제 예시 4

```
Change label env=dev to env=prod on pod nginx.
```

명령:

```bash
kubectl label pod nginx env=prod --overwrite
```

---

### 문제 예시 5

```
Remove label env from pod nginx.
```

명령:

```bash
kubectl label pod nginx env-
```

---

### 문제 예시 6

```
Create a service that selects pods with app=web.
```

Service YAML:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: web
```

---

## 16. 자주 쓰는 명령어

### Label 포함해서 Pod 생성

```bash
kubectl run nginx --image=nginx --labels app=web
```

### Label 기준 조회

```bash
kubectl get pods -l app=web
```

또는:

```bash
kubectl get pods --selector app=web
```

### 여러 Label 조건으로 조회

```bash
kubectl get pods -l app=web,env=prod
```

### Label 전체 확인

```bash
kubectl get pods --show-labels
```

### 특정 Label을 컬럼으로 출력

```bash
kubectl get pods -L app
```

여러 개도 가능하다.

```bash
kubectl get pods -L app,env,tier
```

### Label 추가

```bash
kubectl label pod nginx env=prod
```

### Label 수정

```bash
kubectl label pod nginx env=dev --overwrite
```

### Label 제거

```bash
kubectl label pod nginx env-
```

---

## 17. 최종 정리

```
Label은 Kubernetes Object에 붙이는 key-value 태그이다.

Selector는 Label을 기준으로 Object를 선택하는 조건이다.

Label은 metadata.labels 아래에 작성한다.

Label은 Pod, Service, ReplicaSet, Deployment 등 다양한 Object에 붙일 수 있다.

Service는 selector를 사용해 트래픽을 보낼 Pod를 선택한다.

ReplicaSet과 Deployment는 selector.matchLabels를 사용해 관리할 Pod를 선택한다.

ReplicaSet/Deployment에서는 spec.selector.matchLabels와 spec.template.metadata.labels가 일치해야 한다.

metadata.labels는 Object 자체의 Label이고, template.metadata.labels는 생성될 Pod의 Label이다.

Annotations는 Object에 부가 정보를 기록하는 용도이다.

Labels는 선택과 연결에 사용되고, Annotations는 정보 기록에 사용된다.
```

## 한 줄 요약

Labels는 Object에 붙이는 태그이고, Selectors는 그 Label을 기준으로 Object를 찾는 조건이며, Service·ReplicaSet·Deployment가 Pod를 선택하고 연결할 때 핵심적으로 사용된다.
