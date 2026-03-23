# 🚀 TalleMalle 프로젝트 

## 1. 소프트웨어 아키텍처 (Software Architecture)
본 프로젝트는 확장성과 유지보수성을 고려하여 **Layered Architecture** 기반으로 설계되었습니다.

### 📂 Directory Structure
* **`Controller`**: 클라이언트(Vue.js)의 HTTP 요청을 처리하고 응답을 반환합니다.
* **`Service`**: 핵심 비즈니스 로직을 수행하며, 트랜잭션(`@Transactional`)을 관리합니다.
* **`Repository`**: Spring Data JPA를 활용하여 MariaDB와의 데이터 접근을 담당합니다.
* **`Entity` / `Dto`**: 데이터베이스 매핑 객체와 계층 간 데이터 전송 객체를 엄격히 분리하여 사용합니다.

---

## 2. 시스템 아키텍처 (System Architecture)
사용자의 요청부터 데이터베이스 저장까지의 전체 시스템 흐름도입니다.

* **Frontend**: Vue.js
* **Backend**: Spring Boot 3.x, Java 17
* **Database**: MariaDB
* **Infra/Server**: (배포 환경에 맞게 작성. 예: AWS EC2, Nginx 등)

---

## 3. 핵심 기술 (Core Technologies)

| 기술 스택 | 도입 배경 및 활용 방안 |
| :--- | :--- |
| **Spring Boot 3.x / Java 17** | 최신 스프링 생태계 활용 및 레코드(Record), 텍스트 블록 등 Java 17의 모던 문법을 통한 코드 간결화 |
| **Spring Security & JWT** | 세션리스(Sessionless) 기반의 안전한 인증/인가 구현 및 OAuth2 로그인 연동 |
| **Spring Data JPA** | 객체 지향적인 데이터 접근 및 반복적인 CRUD 쿼리 작성 최소화 |
| **WebSocket & STOMP** | 동승자 간의 실시간 양방향 채팅 기능 구현 |

---

## 4. 성능 개선 (Performance Optimization) 🔥
서비스의 안정성과 응답 속도를 높이기 위해 nGrinder를 활용한 부하 테스트를 진행하고 병목을 개선했습니다.

### 🛠️ Case 1. N+1 문제 해결을 통한 조회 성능 개선
* **상황**: 모집글 목록 조회 시 연관된 사용자 데이터를 지연 로딩(Lazy Loading)으로 가져오면서 수많은 추가 쿼리가 발생하는 N+1 문제 확인.
* **개선**: `Fetch Join`을 적용하여 쿼리 호출 횟수를 1회로 최적화.
* **부하 테스트 결과 (Vuser 50명, 3분 기준)**

| 지표 | 개선 전 (Before) | 개선 후 (After) | 변화율 |
| :--- | :--- | :--- | :--- |
| **평균 응답 시간** | 18,299 ms | (After 결과값) ms | **성능 N% 향상** |
| **TPS (초당 처리량)** | 1.5 | (After 결과값) | **처리량 N배 증가** |
| **Errors (타임아웃)** | 63 건 | 0 건 | **안정성 확보** |

### 🛠️ Case 2. 동시성 제어를 통한 데이터 정합성 보장
* **상황**: 모집글 참여(Join) 시 6명의 사용자가 동시에 남은 1자리에 접근할 경우, 갱신 손실(Lost Update)로 인한 오버부킹 및 데드락(Deadlock) 발생.
* **개선**: 데이터베이스 수준의 **비관적 락(Pessimistic Write Lock)**을 적용하여 트랜잭션 충돌 방지.
* **결과**: 다중 스레드 환경에서도 데이터 정합성(초과 탑승 방지)을 100% 보장하도록 개선.

---

## 5. 코딩 컨벤션 (Coding Convention)
원활한 협업과 코드 가독성을 위해 아래의 규칙을 준수합니다.

### 📝 Naming Convention
* **Class**: `PascalCase`
* **Method & Variable**: `camelCase`
* **Constant**: `UPPER_SNAKE_CASE`

### 🌿 Git Branch Strategy
* **`main`**: 배포 가능한 안정적인 버전
* **`develop`**: 다음 출시 버전을 대비하여 개발하는 브랜치
* **`feat/...`**: 새로운 기능을 개발하는 브랜치
* **`test/...`**: 테스트 코드 및 부하 테스트 스크립트 작성 브랜치

### 💬 Commit Message Rule
* `feat`: 새로운 기능 추가
* `fix`: 버그 수정
* `refactor`: 코드 리팩토링 (기능 변경 없음)
* `docs`: 문서 수정 (Wiki, README 등)
* `test`: 테스트 코드 추가 및 수정