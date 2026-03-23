# 🚖 TalleMalle (탈래말래) 프로젝트 Wiki

## 1. 프로젝트 개요 (Project Overview)
**TalleMalle**는 비슷한 목적지로 향하는 사용자들을 실시간으로 매칭하여 택시비 등 이동 비용을 절감할 수 있도록 돕는 **동승 매칭 및 실시간 채팅 플랫폼**입니다.
* **주요 기능**: 출발지/목적지 기반 모집글(Recruit) 생성 및 검색, 동승 참여/취소, 상태 관리(모집 중, 인원 꽉 참, 이동 중 등), 실시간 채팅(WebSocket)

---

## 2. 기술 선정 이유 (Tech Stack & Rationale)

| 기술 스택 | 선정 이유 및 활용 방안 |
| :--- | :--- |
| **Java 17 / Spring Boot 3.5.10** | Java 17 LTS와 Spring Boot 3.x 기반으로 안정적인 런타임을 확보하고, 최신 스프링 생태계 기능(Security, JPA, Actuator 등)을 일관되게 사용 |
| **Spring Security + JWT + OAuth2 Client** | 서버 세션 의존도를 낮춘 인증 구조를 위해 JWT(ATOKEN) 기반 인증을 적용하고, 소셜 로그인은 OAuth2 Client로 연동 |
| **Spring Data JPA (Hibernate)** | 도메인 중심 개발 및 트랜잭션 관리를 단순화하고, Fetch Join/락 쿼리 등으로 성능·정합성 제어 |
| **MariaDB (mariadb-java-client 3.4.1)** | 관계형 데이터 일관성과 트랜잭션 처리가 중요한 모집/참여/호출 도메인에 적합하여 채택 |
| **WebSocket + STOMP** | 모집 상태 변경, 호출/운행 이벤트, 알림 등을 클라이언트에 실시간 반영하기 위해 사용 |
| **Web Push (web-push 5.1.1)** | 브라우저 비활성 상태에서도 중요한 매칭/운행 알림을 전달하기 위해 도입 |
| **AWS S3 (spring-cloud-aws-starter-s3 3.4.2)** | 프로필/첨부 파일을 애플리케이션 서버와 분리 저장해 배포·확장 시 안정적으로 파일 제공 |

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

## 🔥 Case 1. N+1 문제 해결 (콜 목록 조회 최적화)

### 상황
드라이버 콜 목록 API(`/call/list`)에서 `CallDto.ListRes` 생성 시 `departureTime`을 채우기 위해 `call.getRecruit()`를 참조했습니다.  
`Call -> Recruit`가 LAZY라서 목록 1회 조회 후 각 row마다 `recruit` 추가 조회가 발생하는 N+1 문제가 생겼습니다.

<details>
<summary><strong>개선 전</strong></summary>

개선 전에는 콜 목록만 먼저 조회한 뒤, DTO 변환 과정에서 `recruit`를 다시 접근했습니다.  
이때 건수만큼 추가 쿼리가 반복되어 `1 + N` 구조가 됩니다.

```sql
-- 1) 콜 목록 조회 (1)
select
    c1_0.id,
    c1_0.driver_idx,
    c1_0.end_lat,
    c1_0.end_lng,
    c1_0.end_location,
    c1_0.estimated_distance,
    c1_0.estimated_duration,
    c1_0.estimated_fare,
    c1_0.recruit_idx,
    c1_0.start_lat,
    c1_0.start_lng,
    c1_0.start_location,
    c1_0.status
from
    calls c1_0
where
    c1_0.status in (?, ?)
order by
    c1_0.id desc
limit
    ?
```

```sql
-- 2) 각 row에서 recruit 접근 시 반복 조회 (N)
select
    r1_0.recruit_idx,
    r1_0.created_at,
    r1_0.current_capacity,
    r1_0.departure_time,
    r1_0.description,
    r1_0.dest_lat,
    r1_0.dest_lng,
    r1_0.dest_point_name,
    r1_0.max_capacity,
    r1_0.owner_id,
    r1_0.start_lat,
    r1_0.start_lng,
    r1_0.start_point_name,
    r1_0.status
from
    recruits r1_0
where
    r1_0.recruit_idx=?
```

- 첫 쿼리로 `calls`를 가져온 뒤
- `call.getRecruit().getDepartureTime()` 접근 때마다 두 번째 쿼리가 반복
- 최종적으로 **1(목록) + N(recruit 반복 조회)**

### 개선 전 테스트 설정
![nGrinder 설정](https://github.com/user-attachments/assets/7c20f897-120e-4277-98f0-a2dd682e975d)
- 총 Vuser: 1,000
- 에이전트: 2
- 프로세스/쓰레드: 10 / 50
- 테스트 시간: 1분

### 개선 전 부하 테스트 그래프
![개선 전 그래프](https://github.com/user-attachments/assets/2d5ef0f5-115f-421b-bce3-7f3a9aa597cc)
![개선 전 그래프2](https://github.com/user-attachments/assets/a5e0d850-3bc3-494b-b078-1b50f2000a29)

</details>

<details>
<summary><strong>개선 후</strong></summary>

목록 조회 단계에서 `Call`과 `Recruit`를 fetch join으로 함께 로드해 DTO 변환 시 추가 쿼리가 발생하지 않도록 변경했습니다.

```sql
select
    c1_0.id,
    c1_0.driver_idx,
    c1_0.end_lat,
    c1_0.end_lng,
    c1_0.end_location,
    c1_0.estimated_distance,
    c1_0.estimated_duration,
    c1_0.estimated_fare,
    r1_0.recruit_idx,
    r1_0.created_at,
    r1_0.current_capacity,
    r1_0.departure_time,
    r1_0.description,
    r1_0.dest_lat,
    r1_0.dest_lng,
    r1_0.dest_point_name,
    r1_0.max_capacity,
    r1_0.owner_id,
    r1_0.start_lat,
    r1_0.start_lng,
    r1_0.start_point_name,
    r1_0.status,
    c1_0.start_lat,
    c1_0.start_lng,
    c1_0.start_location,
    c1_0.status
from
    calls c1_0
left join
    recruits r1_0
        on r1_0.recruit_idx=c1_0.recruit_idx
where
    c1_0.status in (?, ?)
order by
    c1_0.id desc
limit
    ?
```

- 목록 쿼리에서 필요한 연관 데이터까지 한 번에 조회
- DTO 변환 시 `recruit` 접근해도 추가 SQL 미발생
- N+1 제거로 응답 시간/처리량(TPS) 개선

### 개선 후 테스트 설정
![nGrinder 설정](https://github.com/user-attachments/assets/7c20f897-120e-4277-98f0-a2dd682e975d)

### 개선 후 부하 테스트 그래프
![개선 후 그래프](https://github.com/user-attachments/assets/7e1a9323-352a-4adf-b365-51f54e6291c5)
![개선 후 그래프2](https://github.com/user-attachments/assets/49bf1c84-fa4c-428c-bbdb-d71206860b55)

</details>



### 🔥 Case 2. 동시성 제어로 '오버부킹' 및 '데드락' 해결
* **상황**: 정원이 1명 남은 방에 6명의 가상 사용자가 동시에 `join` API를 호출하는 테스트 진행.
  1. **데드락(Deadlock)**: 다수의 스레드가 동시에 `UPDATE` 락을 점유하려다 교착 상태에 빠져 `500 Error` 발생.
  2. **갱신 손실(Lost Update)**: 동시에 같은 인원수 데이터를 읽고 덮어쓰면서, 실제 4명이 들어왔으나 DB의 현재 인원은 2명으로 기록되는 정합성 붕괴 발생.
* **해결**: `RecruitService`의 참여 로직에 **비관적 락(Pessimistic Write Lock, `findByIdForUpdate`)**을 적용하여 스레드 접근을 직렬화.
* **결과**: 오버부킹 완벽 차단. 1명만 정상 참여(`200 OK`) 처리되고, 나머지 5명은 대기 후 `RECRUIT_FULL` 예외를 반환받아 데이터 정합성 100% 보장.