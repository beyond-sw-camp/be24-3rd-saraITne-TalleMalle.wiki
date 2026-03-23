# 🚖 TalleMalle (탈래말래) 프로젝트 Wiki

## 1. 프로젝트 개요 (Project Overview)
**TalleMalle**는 비슷한 목적지로 향하는 사용자들을 실시간으로 매칭하여 택시비 등 이동 비용을 절감할 수 있도록 돕는 **동승 매칭 및 실시간 채팅 플랫폼**입니다.
* **주요 기능**: 출발지/목적지 기반 모집글(Recruit) 생성 및 검색, 동승 참여/취소, 상태 관리(모집 중, 인원 꽉 참, 이동 중 등), 실시간 채팅(WebSocket)

---

## 2. 기술 선정 이유 (Tech Stack & Rationale)

| 기술 스택 | 선정 이유 및 활용 방안 |
| :--- | :--- |
| **Java 17 / Spring Boot 3.x** | 최신 스프링 생태계 및 Java 17의 모던 문법(Record 등)을 활용해 안정적이고 간결한 백엔드 시스템 구축 |
| **Spring Security & JWT** | 세션리스(Sessionless) 환경을 구축하여 서버 확장성을 높이고, 안전한 사용자 인증/인가 처리 |
| **Spring Data JPA** | 객체 중심의 도메인 설계. 복잡한 연관관계 매핑 및 쿼리 작성을 최소화하여 비즈니스 로직에 집중 |
| **MariaDB** | 오픈소스 기반의 안정적인 RDBMS로, 동시성 제어(Pessimistic Lock) 및 트랜잭션 관리에 최적화 |
| **WebSocket & STOMP** | 매칭된 동승자 간의 지연 없는 실시간 채팅 및 알림(Event) 브로드캐스팅 구현 |

---

## 3. SW 아키텍처 (Software Architecture)
본 프로젝트는 관심사 분리와 유지보수성을 위해 **Layered Architecture** 패턴을 적용했습니다.

* **Controller**: 클라이언트 요청 처리 및 DTO 매핑
* **Service**: `RecruitService` 등 핵심 비즈니스 로직 및 트랜잭션(`@Transactional`) 관리
* **Repository**: 데이터베이스 접근 및 동시성 락(Lock), N+1 최적화 쿼리(Fetch Join) 수행
* **Domain (Entity)**: `Recruit`, `Participation`, `User` 등 데이터베이스 테이블과 1:1 매핑되는 비즈니스 객체

---

## 4. 코딩 컨벤션 (Coding Convention)

### 📝 Naming Rules
* **Class & Interface**: `PascalCase` (예: `RecruitService`)
* **Method & Variable**: `camelCase` (예: `currentCapacity`)
* **Constant (상수)**: `UPPER_SNAKE_CASE` (예: `MAX_CAPACITY`)

### 🌿 Git Flow & Branch Strategy
* `main`: 서비스 배포용 안정화 브랜치
* `develop`: 다음 배포를 위한 개발 통합 브랜치
* `feat/기능명`: 새로운 기능 개발 브랜치 (예: `feat/recruit-join`)
* `test/테스트명`: 성능 및 단위 테스트 브랜치 (예: `test/ngrinder`)

### 💬 Commit Message Convention
* `feat`: 새로운 기능 추가
* `fix`: 버그 수정
* `refactor`: 기능 변화 없는 코드 구조 개선
* `docs`: 문서 (README, Wiki) 작성 및 수정
* `test`: 테스트 코드 작성 및 수정

---

## 5. 기능 테스트 (Functional Testing)
서비스의 핵심인 '동승 매칭' 로직의 안정성을 보장하기 위해 꼼꼼한 테스트를 진행했습니다.

* **모집글 생성 및 상태 변화 테스트**: 인원 추가/감소에 따른 상태(`RECRUITING` ↔ `FULL`) 전이 검증
* **예외 처리 검증**: 방장이 본인 방에 참여 시도 시 예외(`ALREADY_JOINED`), 정원 초과 시 예외(`RECRUIT_FULL`) 발생 확인
* **참여/취소 로직**: `Participation` 엔티티의 상태 업데이트 및 모집글의 `current_capacity` 동기화 테스트

---

## 6. 성능 개선 (Performance Improvement) 🚀
서비스 런칭 전, nGrinder를 활용한 부하 테스트를 통해 데이터베이스 병목과 동시성 이슈를 사전에 차단했습니다.

### 🔥 Case 1. N+1 문제 해결 (조회 성능 최적화)
* **상황**: 메인 화면에서 모집글 목록(`list`) 조회 시, 각 모집글과 연관된 방장(`owner`) 및 참여자 데이터를 가져오기 위해 수십 개의 추가 쿼리가 발생하는 **N+1 문제** 발생.
* **해결**: `RecruitRepository`에 `@Query("SELECT r FROM Recruit r JOIN FETCH r.owner")`를 적용하여 연관 데이터를 단일 쿼리로 최적화.
* **결과**: 다중 사용자 접속 환경에서 평균 응답 시간 대폭 단축 및 TPS 향상.

### 🔥 Case 2. 동시성 제어로 '오버부킹' 및 '데드락' 해결
* **상황**: 정원이 1명 남은 방에 6명의 가상 사용자가 동시에 `join` API를 호출하는 테스트 진행.
  1. **데드락(Deadlock)**: 다수의 스레드가 동시에 `UPDATE` 락을 점유하려다 교착 상태에 빠져 `500 Error` 발생.
  2. **갱신 손실(Lost Update)**: 동시에 같은 인원수 데이터를 읽고 덮어쓰면서, 실제 4명이 들어왔으나 DB의 현재 인원은 2명으로 기록되는 정합성 붕괴 발생.
* **해결**: `RecruitService`의 참여 로직에 **비관적 락(Pessimistic Write Lock, `findByIdForUpdate`)**을 적용하여 스레드 접근을 직렬화.
* **결과**: 오버부킹 완벽 차단. 1명만 정상 참여(`200 OK`) 처리되고, 나머지 5명은 대기 후 `RECRUIT_FULL` 예외를 반환받아 데이터 정합성 100% 보장.