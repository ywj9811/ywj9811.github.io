---
title: CKAD-Docker Security 기본 개념
date: '2026-12-22'
tags: ['기술', 'CKAD', 'kubernetes', 'Docker']
draft: false
summary: SecurityContext를 이해하기 위한 Docker Security 기본 개념
---
## Docker Security 기본 개념 정리

Kubernetes의 `securityContext`는 결국 **컨테이너 안의 프로세스를 어떤 권한으로 실행할지 정하는 설정**이다.

따라서 Kubernetes 보안 컨텍스트를 이해하려면 먼저 Docker 컨테이너가 Linux에서 어떻게 격리되고, 어떤 사용자 권한으로 실행되는지 알아야 한다.

---

## 컨테이너는 VM처럼 완전히 분리된 것이 아니다

가상 머신은 각각 별도의 OS 커널을 가진다.

하지만 **컨테이너는 호스트와 같은 커널을 공유한다.**

```
Docker Host
  ├── Host OS Kernel
  ├── Container A
  ├── Container B
  └── Container C
```

컨테이너는 별도 OS를 완전히 띄우는 것이 아니라, 호스트 커널 위에서 격리된 프로세스로 실행된다.

즉 컨테이너 안의 프로세스도 실제로는 호스트에서 실행되는 프로세스다.

---

## 컨테이너 격리 방식: Namespace

Docker는 Linux의 namespace 기능을 사용해서 컨테이너를 격리한다.

컨테이너 안에서 프로세스를 보면 자기 컨테이너 안의 프로세스만 보인다.

예를 들어 컨테이너 안에서 보면:

```bash
ps aux
```

결과는 대략 이렇게 보일 수 있다.

```
PID   COMMAND
1     sleep 3600
```

컨테이너 안에서는 `sleep` 프로세스가 PID 1처럼 보인다.

하지만 호스트에서 보면 이 프로세스도 호스트의 전체 프로세스 목록 중 하나로 보인다.

```bash
ps aux | grep sleep
```

호스트에서는 다른 PID로 보인다.

```
PID     COMMAND
4567    sleep 3600
```

즉 같은 프로세스라도 다음처럼 다르게 보일 수 있다.

```
컨테이너 내부 PID: 1
호스트에서의 PID: 4567
```

**이것이 namespace를 통한 프로세스 격리이다.**

---

## 기본적으로 컨테이너 프로세스는 root로 실행된다

Docker 컨테이너는 기본적으로 컨테이너 내부에서 root 사용자로 실행된다.

```bash
docker run ubuntu sleep 3600
```

컨테이너 안에서 확인하면 root로 실행된다.

```bash
whoami
```

```
root
```

호스트에서 프로세스를 봐도 root로 실행되는 것처럼 보일 수 있다.

하지만 중요한 점은 다음이다.

> 컨테이너 내부의 root가 호스트의 완전한 root 권한과 동일한 것은 아니다.
> 

Docker는 컨테이너 내부 root 권한을 제한한다.

---

## 컨테이너를 non-root 사용자로 실행하기

컨테이너 안의 프로세스를 root가 아닌 사용자로 실행할 수 있다.

Docker 명령에서는 `--user` 옵션을 사용한다.

```bash
docker run --user=1000 ubuntu sleep 3600
```

이렇게 하면 컨테이너 내부 프로세스가 사용자 ID 1000으로 실행된다.

### Dockerfile에서 사용자 지정하기

이미지 자체에 기본 실행 사용자를 지정할 수도 있다.

```docker
FROM ubuntu
USER 1000
```

이 이미지를 빌드한 뒤 실행하면, 별도로 `--user` 옵션을 주지 않아도 프로세스가 UID 1000으로 실행된다.

```bash
docker build -t custom-ubuntu .
docker run custom-ubuntu sleep 3600
```

정리하면 컨테이너 실행 사용자를 정하는 방법은 두 가지이다.

```
1. docker run --user 옵션 사용
2. Dockerfile의 USER instruction 사용
```

---

## 컨테이너 내부 root는 왜 위험한가?

root 사용자는 Linux 시스템에서 매우 강력한 권한을 가진다.

일반적인 root 권한에는 다음 작업들이 포함된다.

```
파일 권한 변경
파일 소유자 변경
프로세스 생성 및 종료
사용자 ID / 그룹 ID 변경
네트워크 포트 바인딩
시스템 시간 변경
호스트 재부팅
커널 관련 작업
```

만약 컨테이너 내부 root가 호스트 root와 완전히 같은 권한을 가진다면 매우 위험하다.

**그래서 Docker는 Linux capabilities를 사용해 컨테이너 root의 권한을 제한한다.**

---

## Linux Capabilities란?

Linux capabilities는 **root 권한을 여러 개의 세부 권한으로 나눈 것**이다.

즉 root 권한을 전부 주는 대신, 필요한 권한만 일부 줄 수 있다.

예를 들면 다음과 같은 capability들이 있다.

```
CAP_CHOWN
CAP_NET_ADMIN
CAP_SYS_TIME
CAP_SYS_BOOT
CAP_KILL
CAP_SETUID
CAP_SETGID
```

Docker는 기본적으로 컨테이너에 제한된 capability만 부여한다.

그래서 컨테이너 내부에서 root로 실행되더라도 다음과 같은 작업은 기본적으로 할 수 없다.

```
호스트 재부팅
호스트 시스템 시간 변경
커널 설정 변경
다른 컨테이너 방해
호스트 전체 제어
```

### Capability 추가하기: `--cap-add`

컨테이너에 추가 권한이 필요하면 `--cap-add` 옵션을 사용할 수 있다.

```bash
docker run --cap-add=NET_ADMIN ubuntu
```

이렇게 하면 컨테이너에 네트워크 관리 관련 capability를 추가로 부여한다.

### Capability 제거하기: `--cap-drop`

반대로 기본으로 부여된 capability 중 일부를 제거할 수도 있다.

```bash
docker run --cap-drop=KILL ubuntu
```

이렇게 하면 컨테이너에서 특정 권한을 제거할 수 있다.

### 모든 권한 부여: `--privileged`

컨테이너에 거의 모든 권한을 주고 싶으면 `--privileged` 옵션을 사용할 수 있다.

```bash
docker run --privileged ubuntu
```

하지만 이 방식은 보안상 매우 위험하다.

**`--privileged`는 컨테이너가 호스트에 강한 영향을 줄 수 있으므로, 꼭 필요한 경우가 아니면 사용하지 않는 것이 좋다.**

---

## Kubernetes SecurityContext와 연결

Docker에서 다음과 같이 설정하던 것들이:

```bash
docker run --user=1000 ubuntu
docker run --cap-add=NET_ADMIN ubuntu
docker run --cap-drop=KILL ubuntu
docker run --privileged ubuntu
```

Kubernetes에서는 `securityContext`로 설정된다.

예를 들어 Container에서 다음처럼 설정할 수 있다.

```yaml
securityContext:
  runAsUser: 1000
  capabilities:
    add: ["NET_ADMIN"]
    drop: ["KILL"]
```

`--privileged`에 해당하는 설정은 `privileged: true` 이다.

> `runAsUser`는 Pod와 Container 양쪽에 설정할 수 있지만, `capabilities`와 `privileged`는 **Container에만** 설정할 수 있다.
> 

즉 Kubernetes `securityContext`는 컨테이너의 사용자, 권한, capability 등을 제어하는 설정이다.
