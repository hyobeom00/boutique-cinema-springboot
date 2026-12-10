# Boutique Cinema (Backend)

영화 예매, 상영관 안내, 고객센터(공지사항·1:1 문의), 마이페이지, 관리자 운영 기능을 제공하는 **Boutique Cinema** 팀 프로젝트의 **Spring Boot 백엔드 REST API 서버**입니다.

- **개발 기간**: 2024.08 ~ 2024.11 (5인 팀 프로젝트)
- **Frontend 저장소**: [boutique-cinema-react](https://github.com/jjanggu1234/boutique-cinema-react)
- **원본 팀 저장소**: [Boutique-Cinema/boutique-cinema-springboot](https://github.com/Boutique-Cinema/boutique-cinema-springboot)

---

## 🛠️ 기술 스택

- **Language & Build**: Java 17, Spring Boot 3.3.3, Gradle
- **Persistence**: Spring Data JPA, Oracle DB (`ojdbc11`), ModelMapper
- **Security**: Spring Security (Stateless), JWT (`jjwt 0.11.5`, Access/Refresh Token), BCrypt, Bean Validation
- **Integration & Media**: Spring WebFlux (`WebClient` — Python 티켓 이미지 검증 AI 연동), Thumbnailator

---

## 🏗️ 백엔드 아키텍처 및 인증 흐름

```text
React Client
   │  Authorization: Bearer <AccessToken>
   ▼
Spring Security (Stateless, CORS, CSRF Disabled)
   ├─ APILoginSuccessHandler / FailHandler  ──▶ 로그인 시 Access/Refresh JWT 발급
   ├─ JWTCheckFilter (OncePerRequestFilter) ──▶ 요청별 Access Token 검증 및 SecurityContext 등록
   └─ APIRefreshController (/api/member/refresh) ──▶ 만료 토큰 검증 후 JWT 재발급
   ▼
Controller ──▶ Service (@Transactional) ──▶ Spring Data JPA Repository ──▶ Oracle DB
   └─ ReqController (/java_service) ──▶ WebClient ──▶ Python AI 티켓 검증 서버
```

---

## 🗄️ 도메인 모델 (JPA Entity)

| 엔티티 | 주요 필드 및 연관관계 |
|---|---|
| `Member` | 회원 정보(`id`, `email`, `name`, `birth`, `phone`, 약관 동의, `joinDate`), `@ElementCollection` 기반 권한(`MemberRole`) |
| `Movie` | 영화 메타데이터(`korTitle`, `enTitle`, `genre`, `runTime`, `director`, `cast`, `rating`, `posterUrl`, `trailerUrl`), 상영 기간 및 회차(`round1~5`, `roundTime1~5`) |
| `Reservation` | `@ManyToOne` (`Member`, `Movie`), 상영관·회차·결제금액, 최대 6석 좌석/인원/가격 정보, 취소 상태(`isCanceled`, `cancelDate`), 관람평(`reviewContent`, `reviewRating`) |
| `Notice` | 공지사항 번호(`nNum`), 제목(`nTitle`), 내용(`nContent`), 등록일(`nDate`) |
| `Question` / `Answer` | 1:1 문의(`@ManyToOne Member`, 상태 `qStatus`) 및 관리자 답변(`Answer`) |

---

## 🔌 주요 REST API

| 도메인 | Base Path | 주요 엔드포인트 |
|---|---|---|
| **회원·인증** | `/api/member` | `POST /joinpage`(가입), `GET /check-id`(중복확인), `POST /findId`, `POST /check-member`, `POST /reset-password`, `GET /list`(관리자 전체 목록), `GET /members`(조건 검색), `GET /refresh`(토큰 갱신) |
| **영화** | `/api/admin/movie` | `POST /`, `GET /{movieNum}`, `PUT /{movieNum}`, `DELETE /{movieNum}`, `GET /list`, `GET /list/latest`, `GET /list/earliest`, `GET /list/movieStartDate`, `GET /list/date`, `GET /view/{posterUrl}` |
| **예매·관람평** | `/api/reservation` | `POST /`, `GET /list`, `GET /member/{mId}`, `GET /{rNum}`, `DELETE /{rNum}`, `PUT /cancel/{rNum}`, `PUT /review/{rNum}` |
| **공지사항** | `/api/admin/notices` | `POST /`, `GET /{nNum}`, `PUT /{nNum}`, `DELETE /{nNum}`, `GET /list`, `GET /list/latest`, `GET /list/earliest` |
| **1:1 문의** | `/api/question` | `POST /`, `GET /list`, `GET /{qNum}`, `PUT /{qNum}`, `DELETE /{qNum}` |
| **AI 연동** | `/java_service` | `POST /java_service` (`WebClient` 기반 티켓 이미지 검증 요청) |

---

## 📂 패키지 구조

```text
src/main/java/com/cinema/
├── config/          # Security, Servlet/CORS, WebClient, RootConfig(ModelMapper)
├── controller/      # 도메인별 REST Controller, advice/GlobalExceptionHandler, python/ReqController
├── dto/             # member, movie, qna, reservation 요청·응답 DTO
├── entity/          # JPA Entity (Member, Movie, Reservation, Notice, Question, Answer)
├── repository/      # Spring Data JPA Repository
├── security/        # CustomUserDetailService, JWTCheckFilter, 인증·인가 핸들러
├── service/         # 도메인별 비즈니스 로직 (Interface / Impl)
└── util/            # JWTUtil, CustomFileUtil, CustomJWTException
```

---

## 👨‍💻 본인 담당 및 백엔드 기여 (이효범 / `jjanggu1234`)

- **기획 및 초기 아키텍처 설계**: 요구사항 명세서, ERD/테이블 모델링, 스토리보드, 기본 백엔드 패키지·레포지토리 틀 구축
- **관리자 회원 관리 API 구현 (`#46`)**: `MemberController`·`AdminMemberListDTO` 기반으로 관리자 회원 전체 목록 페이징 조회(`GET /api/member/list`) 및 이름·ID 조건 검색(`GET /api/member/members`) 구현
- **공지사항 API 연동 및 정렬 개선 (`#58`)**: 공지사항 조회 API 연동 및 등록일 기준 정렬에서 번호(`nNum`) 기준 내림차순 정렬로 개선해 최신 공지 노출 일관성 확보
- **JWT 보안 필터 이슈 수정**: Spring Security + `JWTCheckFilter` 적용 과정에서 발생한 공지사항·예매 리스트 경로 누락 및 접근 권한 오류 수정
- **프론트엔드 풀스택 연동**: React 클라이언트 화면·API 연동 담당 내역은 [boutique-cinema-react](https://github.com/jjanggu1234/boutique-cinema-react) 참고

---

## ▶️ 실행 방법

> Oracle DB 환경에 맞게 `src/main/resources/application.properties`의 데이터소스 접속 정보를 설정한 뒤 실행합니다.

```bash
./gradlew bootRun
```
