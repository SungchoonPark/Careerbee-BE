# CareerBee 🐝

## 📌 프로젝트 개요
**CareerBee**는 복잡한 구직 과정을 단순화하고, AI를 활용해 개인 맞춤형 커리어 성장을 돕는 **AI 기반 커리어 내비게이션 서비스**입니다.  
취업 준비 과정(기업 탐색, 이력서 작성, 면접 준비 등)을 한 플랫폼에서 해결할 수 있도록 설계했으며, 실제 취준생들에게 실질적인 도움을 주는 것을 목표로 합니다.  

---

## ⚙️ 기술 스펙
- **Language**: Java 21  
- **Framework**: Spring Boot 3.4.5  
- **Database**: MySQL 8.4, Redis (Pub/Sub, Cache)  
- **ORM**: JPA (Hibernate), QueryDSL  
- **Infra/DevOps**: AWS EC2, S3 (Presigned URL), Nginx, Docker, GitHub Actions(CI/CD)  
- **Monitoring & Logging**: Spring Actuator, Prometheus, Sentry  

---

## 🚀 주요 기능
- **이력서 생성**
- **지역별 IT 기업 정보 조회**
- **일일 CS 대회**
- **모의 면접 & AI 피드백**
- **실시간 알림 시스템**

---

## 👥 팀 역할

| 이름          | 역할   | 담당       |
|---------------|--------|------------|
| **mumu.park** | 팀장   | 백엔드     |
| **emily.kim** | 팀원   | 프론트엔드 |
| **ellina.kim**| 팀원   | AI         |
| **dain.son**  | 팀원   | AI         |
| **morgan.koo**| 팀원   | 클라우드   |
| **jun.jo**    | 팀원   | 클라우드   |

---

## 📂 프로젝트 구조
```bash
src
 └── main
     ├── java
     │    └── org.choon.careerbee
     │         ├── api/          # 공통 API 응답, 에러 핸들러
     │         ├── common/       # 공통 유틸리티, 상수
     │         ├── config/       # Spring 환경 설정
     │         ├── domain/       # 핵심 도메인 계층
     │         │    ├── auth/          # 인증/인가
     │         │    ├── company/       # 기업 정보
     │         │    ├── competition/   # CS 대회
     │         │    ├── image/         # 이미지 업로드/관리
     │         │    ├── interview/     # 모의면접 & AI 피드백
     │         │    ├── member/        # 회원 관리
     │         │    ├── notification/  # 알림 시스템
     │         │    └── store/         # 상점/포인트
     │         │         ├── controller
     │         │         ├── domain
     │         │         ├── dto
     │         │         ├── repository
     │         │         └── service
     │         ├── filter/       # 요청/응답 필터
     │         ├── interceptor/  # 인터셉터 로직
     │         ├── util/         # 유틸리티 모음
     │         └── CareerbeeApplication.java
     └── resources
          ├── application-dev.yml
          ├── application-local.yml
          ├── application-prod.yml
          └── application-test.yml\
```
---

## 🛠 고민의 흔적들

CareerBee 프로젝트를 진행하며 마주한 문제들과 해결 과정을 블로그에 정리했습니다.  
아래 링크를 통해 상세 내용을 확인할 수 있습니다.

1. [MySQL의 공간인덱스를 적용해보자!](https://choons.tistory.com/69)
   - 공간 인덱스를 활용하여 좌표 기반 검색 성능 개선  

2. [PK 기반 단건 조회시 컬럼 수로 성능 개선을 기대할 수 없는 건에 대하여](https://choons.tistory.com/67)
   - 단건 조회 시 쿼리 최적화와 실제 성능 개선의 한계  

3. [@TransactionalEventListener 에서 DB CUD 작업이 안되는 문제](https://choons.tistory.com/66)
   - Spring 트랜잭션 전파 과정 이해와 별도 트랜잭션 분리로 문제 해결  

4. [멀티 인스턴스에서 안정적인 SSE 구조 설계](https://choons.tistory.com/65)
   - 서버 다중 인스턴스 환경에서 안정적인 실시간 알림 전송 구조  

5. [@Cacheable 은 무적인가?](https://choons.tistory.com/64)
   - `@Cacheable`캐싱 적용 시 주의점

6. [락을 활용해서 동시성 문제를 해결해보자](https://choons.tistory.com/63)
   - 분산락/동시성 제어를 통한 안전한 데이터 처리  
