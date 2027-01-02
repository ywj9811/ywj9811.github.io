---
title: 'CKAD-Deployment Rollout & Rollback'
date: '2027-01-03'
tags: ['기술', 'CKAD', 'kubernetes']
draft: false
summary: 'Deployment 배포 전략과 롤백 정리'
---
## Kubernetes Deployment Rollout & Rollback 정리

### 1. Rollout이란?

Deployment를 처음 생성하면 Kubernetes는 새로운 Rollout을 수행한다.

Rollout은 쉽게 말해 다음 작업이다.

```
Deployment의 Pod 버전을 배포하는 과정
```

예를 들어 Deployment를 처음 만들면 Kubernetes는 내부적으로 ReplicaSet을 생성하고, 그 ReplicaSet이 Pod를 만든다.

```
Deployment 생성
→ ReplicaSet 생성
→ Pod 생성
→ Rollout 완료
```

이후 Deployment의 Pod Template이 변경되면 새로운 Rollout이 다시 발생한다.

예를 들어 다음과 같은 변경이 있으면 새로운 Rollout이 발생한다.

```
컨테이너 이미지 변경
Pod template label 변경
컨테이너 command/args 변경
환경변수 변경
Probe 변경
Resource 설정 변경
```

주의할 점은 `replicas` 수만 변경하는 것은 일반적으로 새 Revision을 만드는 Rollout 변경으로 보지 않는다.

---

## 2. Revision이란?

Revision은 Deployment의 변경 이력이다.

Deployment를 처음 생성하면 Revision 1이 만들어진다.

이후 이미지 등을 변경하면 새 Revision이 만들어진다.

```
처음 생성
→ Revision 1

nginx:1.16에서 nginx:1.17로 변경
→ Revision 2

nginx:1.17에서 nginx:latest로 변경
→ Revision 3
```

Revision이 중요한 이유는 문제가 생겼을 때 이전 버전으로 롤백할 수 있기 때문이다.

---

## 3. Rollout 상태 확인

Deployment의 Rollout 상태를 확인하려면 다음 명령을 사용한다.

```bash
kubectl rollout status deployment/<deployment-name>
```

예:

```bash
kubectl rollout status deployment/nginx
```

출력 예:

```
deployment "nginx" successfully rolled out
```

의미:

```
Deployment의 새 버전 배포가 정상 완료되었다.
```

---

## 4. Rollout History 확인

Deployment의 변경 이력을 확인하려면 다음 명령을 사용한다.

```bash
kubectl rollout history deployment/<deployment-name>
```

예:

```bash
kubectl rollout history deployment/nginx
```

출력 예:

```
REVISION  CHANGE-CAUSE
1         <none>
2         image updated to nginx:1.17
```

의미:

```
Deployment의 Revision 목록을 확인한다.
```

---

## 5. 특정 Revision 상세 확인

특정 Revision의 상세 내용을 확인하려면 `--revision` 옵션을 사용한다.

```bash
kubectl rollout history deployment/<deployment-name> --revision=<number>
```

예:

```bash
kubectl rollout history deployment/nginx --revision=1
```

확인할 수 있는 정보:

```
해당 Revision의 Pod Template
컨테이너 이미지
Label
Annotation
Volume
환경변수
```

CKAD에서는 롤백 전 특정 Revision의 이미지가 무엇인지 확인할 때 유용하다.

---

## 6. Deployment 생성 예시

```bash
kubectl create deployment nginx --image=nginx:1.16
```

확인:

```bash
kubectl get deployment
```

Rollout 상태 확인:

```bash
kubectl rollout status deployment/nginx
```

Revision 확인:

```bash
kubectl rollout history deployment/nginx
```

---

## 7. Deployment 업데이트 방법

Deployment를 업데이트하는 방법은 여러 가지가 있다.

대표적으로 두 가지를 많이 사용한다.

```
1. YAML 수정 후 kubectl apply
2. kubectl set image
```

---

### 방법 1. YAML 수정 후 apply

Deployment YAML 파일에서 image 값을 변경한다.

예:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.17
```

적용:

```bash
kubectl apply -f deployment.yaml
```

이렇게 하면 새로운 Rollout이 발생하고 새 Revision이 만들어진다.

장점:

```
YAML 파일과 실제 클러스터 상태를 일치시킬 수 있다.
Git으로 관리하기 좋다.
```

---

### 방법 2. kubectl set image

명령어로 컨테이너 이미지를 바로 변경할 수 있다.

```bash
kubectl set image deployment/<deployment-name> <container-name>=<new-image>
```

예:

```bash
kubectl set image deployment/nginx nginx=nginx:1.17
```

의미:

```
nginx Deployment의 nginx 컨테이너 이미지를 nginx:1.17로 변경한다.
```

확인:

```bash
kubectl rollout status deployment/nginx
```

주의:

```
kubectl set image로 변경하면 클러스터의 Deployment는 바뀌지만,
로컬에 가지고 있는 deployment.yaml 파일은 자동으로 바뀌지 않는다.
```

따라서 나중에 같은 YAML을 다시 apply하면 예전 이미지로 되돌아갈 수 있다.

---

## 8. CHANGE-CAUSE 기록

Rollout History의 `CHANGE-CAUSE`는 해당 Revision이 왜 만들어졌는지 기록하는 용도이다.

예전 강의에서는 `--record` 옵션을 사용한다.

```bash
kubectl set image deployment/nginx nginx=nginx:1.17 --record
```

하지만 현재는 `--record` 방식은 오래된 방식이므로 시험이나 실습에서 굳이 의존하지 않는 것이 좋다.

대신 annotation으로 직접 기록할 수 있다.

```bash
kubectl annotate deployment/nginx kubernetes.io/change-cause="image updated to nginx:1.17"
```

그 후 이미지를 변경한다.

```bash
kubectl set image deployment/nginx nginx=nginx:1.17
```

또는 변경 후 annotation을 남길 수도 있다.

```bash
kubectl annotate deployment/nginx kubernetes.io/change-cause="image updated to nginx:1.17" --overwrite
```

확인:

```bash
kubectl rollout history deployment/nginx
```

CKAD에서는 `CHANGE-CAUSE`까지 깊게 요구될 가능성은 낮다.

중요한 것은 다음이다.

```
rollout history로 Revision 확인
rollout undo로 롤백
```

---

## 9. Deployment Strategy

Deployment에는 대표적으로 두 가지 배포 전략이 있다.

```
Recreate
RollingUpdate
```

---

## 10. Recreate 전략

Recreate 전략은 기존 Pod를 모두 삭제한 뒤 새 버전 Pod를 생성하는 방식이다.

```
기존 Pod 5개 삭제
→ 새 버전 Pod 5개 생성
```

문제점:

```
기존 Pod가 모두 내려간 뒤 새 Pod가 올라오기 전까지 서비스가 중단될 수 있다.
```

즉 Downtime이 발생할 수 있다.

YAML 예시:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 5
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: nginx
        image: nginx:1.17
```

---

## 11. RollingUpdate 전략

RollingUpdate는 기존 Pod를 한 번에 모두 삭제하지 않고, 조금씩 새 버전으로 교체하는 방식이다.

```
기존 Pod 일부 제거
→ 새 Pod 일부 생성
→ 준비되면 다음 Pod 교체
→ 반복
```

장점:

```
애플리케이션 중단 없이 점진적으로 업그레이드할 수 있다.
```

Deployment의 기본 전략은 `RollingUpdate`이다.

즉 별도로 strategy를 지정하지 않으면 RollingUpdate가 사용된다.

---

## 12. RollingUpdate 동작 방식

예를 들어 replicas가 5개인 Deployment가 있다고 하자.

기존 버전:

```
nginx:1.16 Pod 5개
```

새 버전으로 변경:

```
nginx:1.17
```

RollingUpdate에서는 다음처럼 동작한다.

```
기존 Pod 1개 줄임
새 Pod 1개 생성
새 Pod 준비 완료
기존 Pod 또 1개 줄임
새 Pod 또 1개 생성
반복
```

즉 서비스가 한 번에 모두 내려가지 않는다.

---

## 13. ReplicaSet과 Rollout 관계

Deployment는 내부적으로 ReplicaSet을 만든다.

처음 Deployment 생성 시:

```
Deployment
→ ReplicaSet 1
→ Pod 5개
```

이미지를 업데이트하면:

```
Deployment
→ 기존 ReplicaSet 1의 Pod 수를 줄임
→ 새 ReplicaSet 2 생성
→ 새 ReplicaSet 2의 Pod 수를 늘림
```

확인:

```bash
kubectl get replicasets
```

또는 짧게:

```bash
kubectl get rs
```

업데이트 후에는 보통 다음처럼 보일 수 있다.

```
NAME                 DESIRED   CURRENT   READY
nginx-abc123          0         0         0
nginx-def456          5         5         5
```

의미:

```
이전 ReplicaSet은 남아 있지만 Pod 수는 0개
새 ReplicaSet이 현재 Pod를 관리
```

이전 ReplicaSet이 남아 있는 이유는 롤백에 사용하기 위해서이다.

---

## 14. Recreate와 RollingUpdate 차이

| 구분 | Recreate | RollingUpdate |
| --- | --- | --- |
| 방식 | 기존 Pod 모두 삭제 후 새 Pod 생성 | 기존 Pod와 새 Pod를 점진적으로 교체 |
| 서비스 중단 | 발생 가능 | 거의 없음 |
| 기본 전략 여부 | 기본 아님 | Deployment 기본 전략 |
| 장점 | 단순함 | 무중단 배포 가능 |
| 단점 | Downtime 발생 | 진행 과정이 상대적으로 복잡 |

---

## 15. Rollback이란?

Rollback은 문제가 생긴 Deployment를 이전 Revision으로 되돌리는 것이다.

예를 들어 새 이미지 `nginx:latest`로 업데이트했는데 문제가 생겼다고 하자.

이 경우 이전 버전으로 되돌릴 수 있다.

```bash
kubectl rollout undo deployment/nginx
```

의미:

```
nginx Deployment를 바로 이전 Revision으로 롤백한다.
```

---

## 16. 특정 Revision으로 Rollback

바로 이전 버전이 아니라 특정 Revision으로 되돌릴 수도 있다.

```bash
kubectl rollout undo deployment/<deployment-name> --to-revision=<number>
```

예:

```bash
kubectl rollout undo deployment/nginx --to-revision=1
```

의미:

```
nginx Deployment를 Revision 1 상태로 롤백한다.
```

롤백 후 확인:

```bash
kubectl rollout status deployment/nginx
```

이미지 확인:

```bash
kubectl describe deployment nginx | grep -i image
```

또는:

```bash
kubectl get deployment nginx -o yaml | grep image
```

---

## 17. Rollback 전후 ReplicaSet 변화

롤백 전:

```
이전 ReplicaSet → Pod 0개
새 ReplicaSet → Pod 5개
```

롤백 후:

```
이전 ReplicaSet → Pod 5개
새 ReplicaSet → Pod 0개
```

즉 Kubernetes는 새 ReplicaSet의 Pod를 줄이고, 이전 ReplicaSet의 Pod를 다시 늘린다.

---

## 18. 자주 쓰는 명령어 요약

### Deployment 생성

```bash
kubectl create deployment nginx --image=nginx:1.16
```

### Deployment 목록 확인

```bash
kubectl get deployments
```

또는:

```bash
kubectl get deploy
```

### Rollout 상태 확인

```bash
kubectl rollout status deployment/nginx
```

### Rollout 이력 확인

```bash
kubectl rollout history deployment/nginx
```

### 특정 Revision 확인

```bash
kubectl rollout history deployment/nginx --revision=1
```

### 이미지 업데이트

```bash
kubectl set image deployment/nginx nginx=nginx:1.17
```

### 바로 이전 Revision으로 롤백

```bash
kubectl rollout undo deployment/nginx
```

### 특정 Revision으로 롤백

```bash
kubectl rollout undo deployment/nginx --to-revision=1
```

### ReplicaSet 확인

```bash
kubectl get rs
```

### Deployment 상세 확인

```bash
kubectl describe deployment nginx
```

### 이미지 확인

```bash
kubectl describe deployment nginx | grep -i image
```

---

## 19. CKAD에서 자주 나오는 문제 형태

### 문제 예시 1

```
Create a deployment named nginx using image nginx:1.16.
```

명령:

```bash
kubectl create deployment nginx --image=nginx:1.16
```

---

### 문제 예시 2

```
Update the image of deployment nginx to nginx:1.17.
```

명령:

```bash
kubectl set image deployment/nginx nginx=nginx:1.17
```

확인:

```bash
kubectl rollout status deployment/nginx
```

---

### 문제 예시 3

```
Check the rollout history of deployment nginx.
```

명령:

```bash
kubectl rollout history deployment/nginx
```

---

### 문제 예시 4

```
Rollback deployment nginx to the previous revision.
```

명령:

```bash
kubectl rollout undo deployment/nginx
```

확인:

```bash
kubectl rollout status deployment/nginx
```

---

### 문제 예시 5

```
Rollback deployment nginx to revision 1.
```

명령:

```bash
kubectl rollout undo deployment/nginx --to-revision=1
```

---

### 문제 예시 6

```
Change deployment strategy to Recreate.
```

YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  strategy:
    type: Recreate
```

실제 YAML에서는 기존 Deployment의 `spec` 아래에 추가한다.

---

## 20. 시험에서 특히 조심할 점

### 1. 컨테이너 이름 확인

`kubectl set image`를 사용할 때는 컨테이너 이름이 필요하다.

```bash
kubectl set image deployment/nginx nginx=nginx:1.17
```

여기서 앞의 `nginx`는 Deployment 이름이고, 뒤의 `nginx=nginx:1.17`에서 `nginx`는 컨테이너 이름이다.

구조:

```
kubectl set image deployment/<deployment-name> <container-name>=<new-image>
```

컨테이너 이름을 모르면 확인한다.

```bash
kubectl describe deployment nginx
```

또는:

```bash
kubectl get deployment nginx -o yaml
```

---

### 2. set image는 YAML 파일을 수정하지 않음

`kubectl set image`는 클러스터 안의 Deployment를 직접 수정한다.

하지만 로컬의 `deployment.yaml` 파일은 수정하지 않는다.

따라서 시험에서 YAML 파일을 제출하거나 apply해야 하는 상황이면 파일도 같이 수정해야 한다.

---

### 3. RollingUpdate가 기본 전략

Deployment의 기본 배포 전략은 RollingUpdate이다.

따로 strategy를 쓰지 않아도 기본적으로 RollingUpdate가 사용된다.

---

### 4. Recreate는 Downtime 가능

Recreate는 기존 Pod를 모두 내린 뒤 새 Pod를 올리기 때문에 서비스 중단이 발생할 수 있다.

---

### 5. Rollback은 Deployment에서 자주 사용

시험에서는 다음 정도를 손에 익히면 된다.

```bash
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout undo deployment/<name> --to-revision=<number>
```

---

## 21. 최종 정리

```
Deployment를 생성하면 Rollout이 발생하고 Revision이 만들어진다.

Deployment의 Pod Template이 변경되면 새로운 Rollout과 Revision이 생성된다.

rollout status 명령으로 배포 진행 상태를 확인할 수 있다.

rollout history 명령으로 Deployment의 Revision 이력을 확인할 수 있다.

--revision 옵션으로 특정 Revision의 상세 내용을 확인할 수 있다.

Deployment 업데이트는 YAML 수정 후 apply하거나 kubectl set image로 수행할 수 있다.

kubectl set image는 클러스터 상태만 바꾸며 로컬 YAML 파일은 수정하지 않는다.

Deployment의 기본 배포 전략은 RollingUpdate이다.

RollingUpdate는 기존 Pod와 새 Pod를 점진적으로 교체하므로 무중단 배포가 가능하다.

Recreate는 기존 Pod를 모두 삭제한 뒤 새 Pod를 생성하므로 Downtime이 발생할 수 있다.

Rollback은 rollout undo 명령으로 수행한다.

특정 Revision으로 롤백하려면 --to-revision 옵션을 사용한다.

업데이트와 롤백 과정에서 Deployment는 내부적으로 ReplicaSet을 새로 만들거나 기존 ReplicaSet을 다시 확장한다.
```

## 한 줄 요약

Deployment Rollout은 애플리케이션 버전 변경을 배포하고 Revision으로 기록하는 과정이며, RollingUpdate는 기본 무중단 배포 전략이고, 문제가 생기면 `kubectl rollout undo`로 이전 Revision으로 롤백할 수 있다.
