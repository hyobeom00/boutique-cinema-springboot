# Boutique Cinema (Backend)

영화 예매, 상영관 안내, 고객센터(공지사항·1:1 문의), 마이페이지, 관리자 운영 기능을 제공하는 **Boutique Cinema** 팀 프로젝트의 Spring Boot 백엔드 API 저장소입니다.

- **개발 기간**: 2024.08 ~ 2024.11 (5인 팀 프로젝트)
- **Frontend 저장소**: [boutique-cinema-react](https://github.com/jjanggu1234/boutique-cinema-react)
- **원본 팀 저장소**: [Boutique-Cinema/boutique-cinema-springboot](https://github.com/Boutique-Cinema/boutique-cinema-springboot)

---

## 🛠️ 기술 스택

- **Language & Framework**: Java 17, Spring Boot 3.3.3, Gradle
- **Data & ORM**: Spring Data JPA, Oracle DB (`ojdbc11`), ModelMapper
- **Security**: Spring Security, JWT (`jjwt 0.11.5`, Access/Refresh Token), Bean Validation
- **Integration & Media**: Spring WebFlux (`WebClient` — 티켓 이미지 검증 AI 연동), Thumbnailator

---

## 📂 패키지 구조

```text
src/main/java/com/cinema/
├── config/          # Security, CORS/Servlet, WebClient, ModelMapper 설정
├── controller/      # Member, Movie, Reservation, Notice, Question, APIRefresh, Python 연동, 예외 처리
├── dto/             # member, movie, qna, reservation DTO
├── entity/          # Member, MemberRole, Movie, Reservation, Notice, Question, Answer
├── repository/      # Spring Data JPA Repository
├── security/        # CustomUserDetailService, JWTCheckFilter, 로그인·인가 핸들러
├── service/         # 도메인별 비즈니스 로직 (Service / ServiceImpl)
└── util/            # JWTUtil, CustomFileUtil, CustomJWTException
```

### 프로젝트에 대한 설명은 PPT로 올립니다.
[PPT 다운로드 링크](http://naver.me/GkRAcWO4)
