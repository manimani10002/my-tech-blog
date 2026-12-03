---
title: '서비스를 만들기 위한 기술 스택 선정 (2)'
description: 'Server, Container, Web Server'
date: '2026-12-02'
tags: ['E2E', 'FullStack', '인프라']
draft: false
---


# 서비스를 만들기 위한 기술 스택 선정 (2) — Server, Container, Web Server

> 개발한 애플리케이션을 실제 사용자가 접근할 수 있는 서비스로 만들려면 무엇이 필요할까?

지난 글에서는 Frontend, Backend, Database의 역할과 기술 선택 기준을 알아봤다.

하지만 애플리케이션을 개발했다고 해서 실제 사용자가 접근할 수 있는 서비스가 완성되는 것은 아니다.

애플리케이션이 실행될 환경이 필요하고, 실행에 필요한 의존성을 관리해야 하며, 외부에서 들어오는 요청도 처리해야 한다.

이번 글에서는 이러한 문제를 해결하기 위한 Server, Container, Web Server에 대해 정리해보려고 한다.

| 영역 | 선택 기술 |
| :--- | :--- |
| Server | Ubuntu VM |
| Container | Docker, Docker Compose |
| Web Server | Nginx |

---

## 1. 개발 환경과 배포 환경

프론트엔드를 개발할 때 `npm run dev` 명령어를 실행하면 `localhost:5173`을 통해 화면을 확인할 수 있다.

백엔드도 마찬가지로 Spring Boot를 실행하면 `localhost:8080`을 통해 API에 접근할 수 있다.

하지만 `localhost`는 현재 컴퓨터 자신을 의미한다. 다른 사용자가 자신의 컴퓨터에서 해당 주소에 접속한다고 해서 내가 개발한 서비스에 접근할 수 있는 것은 아니다.

실제 서비스를 운영하려면 애플리케이션이 지속적으로 실행될 환경과 외부에서 접근할 수 있는 네트워크가 필요하다.

이번에 알아볼 세 가지 기술 영역은 각각 다음과 같은 문제를 해결한다.

| 영역 | 해결하려는 문제 |
| :--- | :--- |
| Server | 애플리케이션을 어디에서 실행할 것인가? |
| Container | 애플리케이션의 실행 환경을 어떻게 관리할 것인가? |
| Web Server | 외부 사용자의 요청을 어떻게 처리할 것인가? |

---

## 2. Server — 애플리케이션이 실행되는 환경

### Server란 무엇인가?

서버(Server)는 클라이언트의 요청을 받아 필요한 기능이나 데이터를 제공하는 시스템이다.

서버라는 단어는 크게 두 가지 의미로 사용된다.

| 구분 | 의미 |
| :--- | :--- |
| 하드웨어 관점 | 서비스를 실행하는 물리적 또는 가상 컴퓨터 |
| 소프트웨어 관점 | 클라이언트의 요청을 처리하는 프로그램 |

이번 프로젝트에서 Ubuntu VM은 애플리케이션이 실행되는 컴퓨터 환경이고, Nginx, Spring Boot, PostgreSQL은 그 위에서 실행되는 서버 소프트웨어다.

### 물리 서버와 가상 머신

애플리케이션을 실행하려면 CPU, 메모리, 디스크 등의 컴퓨팅 자원이 필요하다.

이러한 자원을 사용하는 대표적인 방식으로 물리 서버와 가상 머신이 있다.

**Physical Server (물리 서버)**

실제 하드웨어 위에 운영체제를 설치하고 애플리케이션을 실행하는 방식이다.

```text
Application
     ↓
Operating System
     ↓
Physical Hardware
```

하드웨어를 직접 제어할 수 있지만 장비 구매와 유지보수 등의 부담이 발생한다.

**Virtual Machine (가상 머신)**

물리적인 컴퓨터의 자원을 가상화하여 독립적인 컴퓨터 환경을 만드는 방식이다.

![가상 머신](/images/tech-stack-selection-02-01.png)

Hypervisor는 물리적인 하드웨어 자원을 가상 머신에 할당하고 관리하는 가상화 계층이다.

하나의 물리 서버에서 여러 개의 독립적인 운영체제와 애플리케이션을 실행할 수 있다.

AWS EC2, Google Compute Engine 등이 대표적인 클라우드 가상 머신 서비스다.

### IaaS, PaaS, Serverless

서버 환경을 선택할 때는 인프라를 어느 범위까지 직접 관리할 것인지도 고려해야 한다.

**IaaS (Infrastructure as a Service)**

가상 머신, 스토리지, 네트워크 등의 인프라 자원을 제공한다. 사용자는 운영체제와 애플리케이션 실행 환경을 직접 관리한다.

대표적인 서비스로 AWS EC2가 있다.

**PaaS (Platform as a Service)**

애플리케이션을 실행할 수 있는 플랫폼을 제공한다. 운영체제와 실행 환경에 대한 관리 부담을 줄이고 개발에 집중할 수 있다.

대표적인 서비스로 Heroku, Google App Engine이 있다.

**Serverless**

서버를 직접 준비하거나 관리하는 부담을 줄이고 애플리케이션을 실행하는 방식이다.

대표적인 형태인 FaaS(Function as a Service)는 요청이나 이벤트가 발생했을 때 함수를 실행한다. AWS Lambda가 대표적인 예다.

Serverless라고 해서 서버가 존재하지 않는 것은 아니다. 서버 관리를 서비스 제공자가 담당하는 것이다.

### 어떤 서버 환경을 선택해야 할까?

| 방식 | 선택을 고려할 상황 | 고려할 점 |
| :--- | :--- | :--- |
| Physical Server | 하드웨어를 직접 제어해야 하는 경우 | 장비 및 유지보수 비용 |
| VM / IaaS | 서버 환경을 직접 구성해야 하는 경우 | 운영체제 및 보안 관리 |
| PaaS | 빠른 개발과 배포가 중요한 경우 | 플랫폼의 제약과 비용 |
| Serverless | 이벤트 기반 실행과 자동 확장이 필요한 경우 | 실행 제약과 플랫폼 의존성 |

서버를 직접 관리하는 것이 항상 더 좋은 선택은 아니다.

직접 제어할 수 있는 범위가 넓어지는 만큼 관리해야 할 책임도 늘어난다.

### 운영체제 선택

서버 환경을 구성하려면 운영체제도 선택해야 한다.

| 운영체제 | 특징 |
| :--- | :--- |
| Ubuntu | 풍부한 학습 자료와 편리한 패키지 관리 |
| Debian | 안정성을 중시하는 Linux 배포판 |
| Rocky Linux | RHEL 호환 생태계를 고려한 Linux 배포판 |
| Windows Server | Microsoft 기반 시스템과의 연동 |

Ubuntu, Debian, Rocky Linux는 모두 Linux 커널을 기반으로 구성된 배포판이다.

패키지 관리 방식, 업데이트 정책, 기본 제공 소프트웨어 등에서 차이가 있다.

### 서버 환경의 기본 개념

Ubuntu 서버를 구성하면서 애플리케이션 개발과는 다른 개념들을 접하게 되었다.

| 개념 | 역할 |
| :--- | :--- |
| Package Manager | 프로그램 설치 및 업데이트 관리 |
| User / Permission | 사용자와 시스템 접근 권한 관리 |
| SSH | 원격 서버에 안전하게 접속 |
| IP | 네트워크에서 통신할 대상 식별 |
| Port | 컴퓨터에서 실행되는 네트워크 서비스 구분 |
| Firewall | 네트워크 접근 허용 및 차단 |

하나의 서버에서도 여러 프로그램이 서로 다른 포트를 사용해 실행될 수 있다.

```text
Ubuntu Server
 ├── 22   → SSH
 ├── 80   → HTTP
 ├── 443  → HTTPS
 ├── 8080 → Spring Boot
 └── 5432 → PostgreSQL
```

프로그램이 실행 중이라는 것과 외부에서 해당 프로그램에 접근할 수 있다는 것은 별개의 문제다.

외부 접근 여부는 프로그램의 네트워크 설정, 방화벽, 포트 공개 설정 등에 따라 달라진다.

### 이번 프로젝트의 선택 — Ubuntu VM

Todo List를 빠르게 배포하는 것이 목적이었다면 관리형 플랫폼을 선택할 수도 있었다.

하지만 이번 프로젝트에서는 Linux 서버 환경, 사용자 권한, SSH, 네트워크, 방화벽 등을 직접 구성하고 학습하는 것이 목적이다.

따라서 서버 환경을 직접 제어할 수 있는 VM을 선택했고, 운영체제로는 학습 자료가 풍부한 Ubuntu를 선택했다.

---

## 3. Container — 실행 환경의 일관성

### Container는 왜 필요한가?

애플리케이션은 소스 코드만으로 실행되지 않는다.

프로그래밍 언어의 실행 환경, 라이브러리, 환경변수 등 다양한 요소가 필요하다.

예를 들어 개발 환경에서는 Java 21을 사용했지만 실제 서버에는 Java 17만 설치되어 있다면 애플리케이션이 실행되지 않을 수 있다.

이러한 실행 환경의 차이를 줄이기 위한 기술 중 하나가 컨테이너다.

컨테이너(Container)는 애플리케이션과 실행에 필요한 라이브러리 및 런타임 등을 구성하여 격리된 환경에서 실행할 수 있도록 한다.

이를 통해 다른 컴퓨터에서도 실행 환경을 비교적 일관되게 재현할 수 있다.

### VM과 Container의 차이

VM과 Container는 모두 실행 환경을 분리할 수 있지만 동작 방식이 다르다.

- **Virtual Machine** ![가상 머신 구조](/images/tech-stack-selection-02-02.png)
- **Container** ![컨테이너 구조](/images/tech-stack-selection-02-03.png)

| 구분 | VM | Container |
| :--- | :--- | :--- |
| 격리 방식 | 하드웨어 가상화 | 운영체제 수준의 격리 |
| 운영체제 | 독립적인 Guest OS | 호스트 커널 공유 |
| 자원 사용 | 상대적으로 많음 | 상대적으로 적음 |
| 주요 목적 | 독립적인 컴퓨터 환경 | 애플리케이션 실행 환경 격리 |

두 기술은 서로 대체하는 관계만 있는 것이 아니다.

이번 프로젝트처럼 VM 위에서 컨테이너를 실행할 수도 있다.

```text
Physical Server
      ↓
Virtual Machine
      ↓
Ubuntu
      ↓
Docker
      ↓
Application Containers
```

### Docker란 무엇인가?

Docker는 컨테이너 이미지를 생성하고 컨테이너를 실행 및 관리할 수 있도록 지원하는 플랫폼이다.

Docker를 이해하기 위해서는 세 가지 개념을 구분해야 한다.

| 개념 | 역할 |
| :--- | :--- |
| Dockerfile | 이미지를 생성하는 방법을 정의한 파일 |
| Image | 컨테이너를 생성하기 위한 읽기 전용 템플릿 |
| Container | 이미지를 기반으로 생성된 실행 인스턴스 |

```text
Dockerfile
     ↓ Build
Docker Image
     ↓ Run
Docker Container
     ↓
Application 실행
```

하나의 이미지에서 여러 컨테이너를 생성할 수 있다.

객체지향 프로그래밍에서 하나의 클래스로 여러 객체를 생성하는 관계를 떠올리면 이해하기 쉽다.

### Docker Network

Spring Boot와 PostgreSQL을 각각 다른 컨테이너에서 실행한다고 가정해보자.

컨테이너 내부에서 `localhost`는 일반적으로 해당 컨테이너 자신을 의미한다.

따라서 백엔드 컨테이너에서 `localhost:5432`에 접근한다고 해서 PostgreSQL 컨테이너에 연결되는 것은 아니다.

Docker Network를 활용하면 컨테이너 간 통신 환경을 구성할 수 있다.

![도커 네트워크로 컨테이너 통신](/images/tech-stack-selection-02-04.png)

Docker Compose에서는 같은 네트워크에 연결된 서비스끼리 일반적으로 서비스 이름을 통해 접근할 수 있다.

또한 Port Mapping을 활용하면 호스트의 포트와 컨테이너의 포트를 연결할 수 있다.

```text
Host Port 9000
       ↓
Container Port 8080
       ↓
Spring Boot
```

컨테이너끼리 내부 네트워크를 통해 통신한다면 모든 포트를 외부에 공개할 필요는 없다.

### Docker Volume

지난 글에서 데이터 영속성에 대해 알아봤다.

컨테이너에서도 데이터의 저장 위치를 고려해야 한다.

컨테이너의 쓰기 계층에 저장된 데이터는 컨테이너를 삭제하면 함께 제거된다.

PostgreSQL의 데이터를 해당 계층에만 저장한다면 컨테이너를 교체할 때 데이터가 유실될 수 있다.

이를 해결하기 위해 Docker Volume을 사용할 수 있다.

```text
기존 PostgreSQL Container
          │
          ▼
    Docker Volume
          ▲
          │
새로운 PostgreSQL Container
```

Volume은 컨테이너의 생명주기와 분리하여 데이터를 관리할 수 있도록 한다.

다만 Volume은 백업과는 다른 개념이다. Volume 자체가 삭제되거나 디스크에 장애가 발생하면 데이터가 유실될 수 있다.

### Docker Compose란 무엇인가?

이번 프로젝트에서는 Nginx, Spring Boot, PostgreSQL을 함께 실행해야 한다.

각 컨테이너를 개별적으로 관리한다면 이미지, 포트, 네트워크, 환경변수, Volume 등의 설정을 각각 관리해야 한다.

Docker Compose는 여러 컨테이너로 구성된 애플리케이션을 하나의 YAML 파일로 정의하고 관리할 수 있도록 지원하는 도구다.

```text
compose.yaml
 ├── Nginx
 ├── Spring Boot
 ├── PostgreSQL
 ├── Network
 └── Volume
```

정의된 서비스는 `docker compose up -d`와 같은 명령어를 통해 함께 실행할 수 있다.

### Docker와 Kubernetes의 차이

Docker를 공부하면서 Kubernetes라는 기술도 자주 접하게 되었다.

Docker는 컨테이너 이미지를 생성하고 컨테이너를 실행하는 데 활용할 수 있다.

Kubernetes는 컨테이너화된 애플리케이션의 배포, 확장, 장애 복구 등을 관리하는 컨테이너 오케스트레이션 플랫폼이다.

따라서 두 기술은 단순히 서로 대체하는 관계가 아니다.

| 기술 | 선택을 고려할 상황 |
| :--- | :--- |
| 직접 설치 | 구성 요소가 적고 실행 환경이 단순한 경우 |
| Docker | 실행 환경의 격리와 재현성이 필요한 경우 |
| Docker Compose | 여러 컨테이너를 함께 구성하고 관리하는 경우 |
| Podman | 데몬리스 또는 Rootless 중심의 컨테이너 운영을 고려하는 경우 |
| Kubernetes | 여러 노드의 배포, 확장, 장애 복구 자동화가 필요한 경우 |

### 이번 프로젝트의 선택 — Docker, Docker Compose

이번 프로젝트에서는 하나의 Ubuntu VM에서 여러 구성 요소를 실행할 계획이다.

따라서 Docker와 Docker Compose를 통해 다음과 같은 개념을 학습하고자 한다.

- 로컬 환경과 서버 환경의 일관성
- 애플리케이션별 실행 환경 분리
- 컨테이너 간 네트워크 통신
- Volume을 활용한 데이터 영속성
- 여러 컨테이너의 실행 및 관리

로컬에서는 Docker Desktop을 활용하고, 실제 Ubuntu 서버에서는 Docker Engine을 사용하는 구조를 계획했다.

Kubernetes도 학습하고 싶은 기술이지만 현재 프로젝트에는 여러 서버를 관리하거나 복잡한 자동 확장을 구성해야 할 요구사항이 없다.

현재 프로젝트 규모에서는 Docker Compose로 충분하다고 판단했다.

---

## 4. Web Server — 외부 요청을 처리하는 진입점

### Web Server란 무엇인가?

웹 서버(Web Server)는 HTTP 요청을 받아 콘텐츠를 제공하거나 요청을 다른 서버로 전달하는 소프트웨어다.

대표적으로 HTML, CSS, JavaScript, 이미지 등의 정적 파일을 제공할 수 있다.

웹 서버와 애플리케이션 서버는 담당하는 역할을 기준으로 구분할 수 있다.

| 구분 | 주요 역할 |
| :--- | :--- |
| Web Server | 정적 파일 제공, HTTP 요청 처리 및 전달 |
| Application Server | 비즈니스 로직 실행, 데이터 처리, 동적 응답 생성 |

```text
Browser
   ↓
Web Server
   ↓
Application Server
   ↓
Database
```

다만 두 역할의 경계가 항상 명확한 것은 아니다.

Spring Boot도 내장 웹 서버를 통해 HTTP 요청을 처리하고 정적 파일을 제공할 수 있다.

### Spring Boot가 있는데 Nginx는 왜 필요할까?

일반적인 Spring MVC 기반 Spring Boot 애플리케이션은 내장 Tomcat을 활용해 HTTP 요청을 처리할 수 있다.

따라서 Nginx가 반드시 필요한 것은 아니다.

하지만 Nginx를 앞에 배치하면 외부 요청 처리와 비즈니스 로직을 분리할 수 있다.

```text
Browser
   ↓
Nginx
   ├── React 정적 파일 제공
   ├── HTTPS 처리
   └── API 요청 전달
             ↓
         Spring Boot
             ↓
         PostgreSQL
```

이러한 구조에서 Nginx는 서비스의 진입점이 된다.

### Reverse Proxy란 무엇인가?

Proxy는 클라이언트와 서버 사이에서 요청을 중계하는 시스템이다.

대표적으로 Forward Proxy와 Reverse Proxy가 있다.

**Forward Proxy**

클라이언트를 대신하여 외부 서버에 요청을 전달한다.

```text
Client → Forward Proxy → Server
```

**Reverse Proxy**

서버 앞에서 클라이언트의 요청을 받아 내부 서버로 전달한다.

```text
Client → Reverse Proxy → Internal Server
```

| 구분 | Forward Proxy | Reverse Proxy |
| :--- | :--- | :--- |
| 대신하는 대상 | 클라이언트 | 서버 |
| 주요 목적 | 외부 접근 제어, 요청 중계 | 요청 분기, 내부 서버 연결, 부하 분산 |

이번 프로젝트에서는 Nginx를 Reverse Proxy로 활용한다.

### Nginx의 요청 분기

React 프로젝트를 Vite로 빌드하면 HTML, CSS, JavaScript 등의 정적 파일이 생성된다.

Nginx는 이러한 파일을 제공하고 API 요청은 Spring Boot로 전달할 수 있다.

```text
Browser
   ↓
Nginx
   ├── /          → React 정적 파일
   ├── /assets/*  → JavaScript / CSS
   └── /api/*     → Spring Boot
```

사용자는 하나의 서비스 주소를 사용하지만 Nginx는 요청 경로에 따라 다르게 처리한다.

이러한 구조는 프론트엔드 개발에서 자주 접하는 문제와도 연결된다.

**SPA 라우팅**

React Router를 사용하는 SPA에서 특정 경로로 직접 접근하거나 새로고침하면 웹 서버가 해당 경로의 파일을 찾지 못해 404 오류가 발생할 수 있다.

Nginx에서 일반적인 페이지 요청에 대해 `index.html`을 반환하도록 설정하면 클라이언트 라우터가 해당 경로를 처리할 수 있다.

**CORS**

개발 환경에서는 프론트엔드와 백엔드의 포트가 달라 서로 다른 Origin으로 구분될 수 있다.

```text
http://localhost:5173
http://localhost:8080
```

Nginx를 활용하면 프론트엔드와 API를 동일한 Origin으로 제공할 수 있다.

```text
https://example.com
 ├── /          → Frontend
 └── /api/todos → Backend
```

브라우저는 동일한 Origin에 요청을 보내기 때문에 해당 요청에 대한 별도의 교차 출처 접근 설정이 필요하지 않다.

### Nginx의 주요 기능

| 기능 | 역할 |
| :--- | :--- |
| Static File Serving | HTML, CSS, JavaScript 등 정적 파일 제공 |
| Reverse Proxy | 외부 요청을 내부 서버로 전달 |
| TLS Termination | 외부 HTTPS 연결 처리 |
| Load Balancing | 여러 서버에 요청 분산 |

이번 프로젝트에서는 정적 파일 제공과 Reverse Proxy를 중심으로 활용할 계획이다.

### 어떤 Web Server를 선택해야 할까?

| 기술 | 선택을 고려할 상황 | 고려할 점 |
| :--- | :--- | :--- |
| Nginx | 정적 파일 제공, 리버스 프록시, 요청 분기 | 설정 문법과 네트워크 이해 |
| Apache | 다양한 모듈, 기존 Apache 운영 환경 | 모듈 및 설정 관리 |
| Caddy | 간결한 설정과 자동 HTTPS 관리 | 필요한 기능과 운영 환경 확인 |
| Spring Boot 내장 서버 | 별도의 프록시 없이 단순하게 구성하는 경우 | 외부 요청 처리와 정적 파일 제공 방식 |

### 이번 프로젝트의 선택 — Nginx

Todo List를 구현하는 데 Nginx가 반드시 필요한 것은 아니다.

하지만 React 빌드 결과물을 제공하고, API 요청을 백엔드로 전달하며, 외부 요청과 내부 네트워크를 구분하는 구조를 직접 경험하고 싶었다.

따라서 Nginx를 선택했다.

---

## 5. Server, Container, Web Server는 어떻게 연결되는가?

지금까지 알아본 기술들을 이번 프로젝트에 적용하면 다음과 같은 구조가 된다.

![전체 서비스 구성도](/images/tech-stack-selection-02-05.png)

Ubuntu VM은 전체 서비스가 실행되는 환경을 제공하고, Docker는 각 애플리케이션의 실행 환경을 분리한다.

Docker Compose는 여러 컨테이너를 함께 관리하고, Nginx는 외부 요청을 받아 정적 파일을 제공하거나 백엔드로 전달한다.

PostgreSQL의 데이터는 Volume을 통해 컨테이너의 생명주기와 분리하여 관리한다.

각 기술이 독립적으로 존재하는 것이 아니라 서로 다른 역할을 담당하며 하나의 서비스를 구성하는 것이다.

---

## 6. 같은 서비스라도 인프라 구성은 달라질 수 있다

Todo List를 배포하기 위해 반드시 Ubuntu VM, Docker, Nginx를 모두 사용해야 하는 것은 아니다.

| 방식 | 특징 | 적합한 상황 |
| :--- | :--- | :--- |
| 관리형 플랫폼 | 서버 관리 부담 감소 | 빠른 서비스 출시 |
| 서버에 직접 설치 | 실행 환경을 직접 관리 | 단순한 서버 구성 |
| Docker Compose | 여러 실행 환경을 분리하고 통합 관리 | 단일 서버의 다중 컨테이너 운영 |
| Kubernetes | 배포, 확장, 장애 복구 자동화 | 복잡한 분산 환경 운영 |

현재 요구사항에 비해 지나치게 복잡한 기술이나 설계를 도입하는 것을 오버엔지니어링(Overengineering)이라고 한다.

간단한 Todo List에 Kubernetes, Kafka, Redis Cluster 등을 모두 도입한다면 기술을 통해 얻는 이점보다 관리 비용이 더 커질 수 있다.

다만 학습 프로젝트에서는 서비스에 필수적이지 않은 기술도 학습 목적에 따라 도입할 수 있다고 생각한다.

이번 프로젝트에서 Docker와 Nginx를 사용하는 것도 기능 구현만 고려하면 필수적인 선택은 아니다.

하지만 실행 환경과 네트워크, 배포 구조를 직접 학습한다는 목적이 있기 때문에 도입할 이유가 있다.

**중요한 것은 기술의 도입 자체가 목적이 되지 않도록 하는 것이다.**

---

## 7. 마무리

이번 글에서는 애플리케이션을 실행하고 외부에 제공하기 위한 기술을 알아봤다.

| 영역 | 선택 기술 | 선정 이유 |
| :--- | :--- | :--- |
| Server | Ubuntu VM | 운영체제와 서버 환경 직접 관리 |
| Container | Docker, Docker Compose | 실행 환경 재현 및 여러 서비스 관리 |
| Web Server | Nginx | 정적 파일 제공 및 Reverse Proxy 학습 |

프론트엔드 개발을 중심으로 공부할 때는 화면을 구현하고 API를 호출하는 과정에 집중했다.

이번에는 서버가 어디에서 실행되는지, 애플리케이션의 실행 환경은 어떻게 구성되는지, 요청이 어떤 경로를 통해 전달되는지까지 알아볼 수 있었다.

특히 인프라 기술을 선택할 때는 제공하는 기능뿐 아니라 관리해야 하는 범위와 운영 비용도 함께 고려해야 한다는 것을 알게 되었다.

앞으로는 프론트엔드에서 문제가 발생했을 때 화면과 API 응답뿐 아니라 웹 서버, 네트워크, 백엔드 실행 환경까지 원인을 추적할 수 있는 개발자가 되고 싶다.

---

## 다음 글

지금까지 서비스를 구현하는 기술과 실행하는 기술을 알아봤다.

하지만 실제 서비스에서는 기능을 추가하고 버그를 수정할 때마다 테스트, 빌드, 배포 과정이 반복된다.

다음 글에서는 이러한 과정을 자동화하는 CI/CD에 대해 알아보고, 지금까지 학습한 일곱 가지 기술 영역을 종합해 기술 스택을 선정하는 기준을 정리하려고 한다.

**다음 글: 서비스를 만들기 위한 기술 스택 선정 (3) — CI/CD와 기술적 의사결정**
