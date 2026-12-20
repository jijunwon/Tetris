# Tetris Project

로그인과 랭킹이 있는 테트리스 웹 게임입니다.  
React 화면과 Spring Boot API를 JAR 하나로 묶어 AWS EC2에 배포했습니다.

- 배포 주소: https://jijunwon-tetris.duckdns.org
- 저장소: https://github.com/jijunwon/Tetris

![테트리스 플레이](docs/image/TetrisDemo.gif)

---

## 목차

1. [프로젝트 소개와 문제 정의](#1-프로젝트-소개와-문제-정의)
2. [기술 스택과 선택 이유](#2-기술-스택과-선택-이유)
3. [시스템 구조와 패키지 구조](#3-시스템-구조와-패키지-구조)
4. [주요 기능과 핵심 API](#4-주요-기능과-핵심-api)
5. [트러블슈팅과 개선](#5-트러블슈팅과-개선)
6. [실행 방법과 환경 변수](#6-실행-방법과-환경-변수)
7. [테스트와 검증](#7-테스트와-검증)

---

## 1. 프로젝트 소개와 문제 정의

브라우저에만 계정을 만들면 비밀번호가 `localStorage`에 남고, 랭킹도 브라우저마다 따로 쌓입니다.  
그래서 회원가입, 로그인, 점수 저장은 서버에서 처리하고, 게임과 API는 같은 주소에서 제공합니다.

**목표**

1. React로 테트리스를 플레이할 수 있게 만든다
2. Spring Boot로 회원가입, 세션 로그인, 점수 저장, 랭킹 API를 만든다
3. 운영 DB는 MySQL, 서버는 AWS EC2에 올린다
4. `main`에 push하면 테스트, 빌드, 배포가 돌아가게 한다
5. 랭킹 조회는 캐시로 줄이고, 로그인·가입·점수 저장은 Nginx에서 요청 수를 제한한다

자세한 로드맵은 `docs/PLAN.md`, 날짜별 기록은 `docs/Update.md`에 있습니다.

---

## 2. 기술 스택과 선택 이유

| 구분 | 기술 | 선택 이유 |
| --- | --- | --- |
| 프론트 | React 19, Vite, Vitest | 로그인, 랭킹, 테마처럼 화면 상태가 많아서 React로 구현 |
| 백엔드 | Java 21, Spring Boot, Security, JPA, Validation | 회원가입, 세션, 점수 API를 한 애플리케이션에서 처리 |
| DB | 로컬 H2 / 운영 MySQL 8 | 개발은 설치 없이 H2, 운영은 재시작 후에도 데이터가 남는 MySQL |
| 인증 | 세션 쿠키, BCrypt | 같은 주소에서 쿠키로 로그인을 유지하고, 비밀번호는 해시만 저장 |
| 캐시 | Spring Cache + Caffeine | 서버가 한 대라 로컬 메모리 캐시로 랭킹 조회 반복을 줄임 |
| 웹 서버 | Nginx | HTTPS와 요청 제한을 앱 앞에서 처리하고, 요청은 `:8080`으로 전달 |
| 인프라 | AWS EC2, DuckDNS, Let's Encrypt | 한 대에 Nginx, 앱, MySQL을 올리고 무료 도메인과 HTTPS를 연결 |
| CI/CD | GitHub Actions | `main`에 올라간 코드만 서버에 반영 |
| 부하 테스트 | k6 | 랭킹 조회 API의 캐시 전후를 같은 조건으로 비교 |

---

## 3. 시스템 구조와 패키지 구조

### 시스템 구조

![Tetris 배포 아키텍처](docs/image/TetrisArchitecture.png)

```text
Browser
  → Nginx (:443)     HTTPS, rate limit, gzip
  → Spring Boot JAR  (:8080)
       static/       React 화면
       /api/auth     회원가입, 로그인
       /api/scores   점수 저장, 랭킹
  → MySQL (:3306)    로컬 기본값은 H2
```

- 운영에서는 Nginx가 화면과 API 요청을 모두 JAR로 넘깁니다.
- 개발에서는 Vite(`:5173`)가 `/api`를 `:8080`으로 넘겨, 쿠키가 같은 방식으로 동작합니다.
- `bootJar`가 `front_end/dist`를 JAR 안의 `static/`에 넣습니다. 배포 파일은 JAR 하나입니다.

### 패키지 구조

```text
Tetris/
├── front_end/src/
│   ├── game/          보드, 피스, 점수
│   ├── hooks/         게임, 로그인, 랭킹, 오디오
│   ├── components/    Board, Ranking, AuthForm
│   ├── audio/         배경음악, 효과음
│   └── api.js         /api 호출
├── back_end/.../tetris/
│   ├── controller/    AuthController, ScoreController
│   ├── service/       AuthService, ScoreService
│   ├── repository/    UserRepository, ScoreRepository
│   ├── domain/        User, Score
│   ├── dto/
│   ├── config/        Security, Cache
│   └── exception/
├── deploy/nginx/      운영 Nginx 설정
├── load-test/         k6 스크립트와 결과
└── docs/              로드맵, 기록, 이미지
```

백엔드는 `Controller → Service → Repository` 순서로 요청을 처리합니다.

---

## 4. 주요 기능과 핵심 API

### 주요 기능

- 테트리스: 7종 블록, 홀드, 고스트, 콤보, Back-to-Back, T-스핀, All Clear
- 로그인 후 플레이, 게임 오버 시 서버에 점수 저장
- 아이디와 닉네임 중복 금지, 랭킹에는 닉네임 표시
- 테마 3종(라이트, 다크, 네온), 배경음악, 효과음
- 랭킹 조회 캐시, Nginx 요청 제한, 정적 파일 캐시

로그인하면서 아이디와 닉네임 중복을 막는 화면입니다.

![로그인과 아이디·닉네임 중복 확인](docs/image/SignIn.gif)

### 핵심 API

| Method | Path | 설명 | 로그인 |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | 회원가입. 아이디·닉네임이 겹치면 409 | 불필요 |
| POST | `/api/auth/login` | 로그인, 세션 쿠키 발급 | 불필요 |
| POST | `/api/auth/logout` | 로그아웃 | 필요 |
| GET | `/api/auth/me` | 현재 로그인 사용자 | 필요 |
| POST | `/api/scores` | 점수 저장. 성공하면 랭킹 캐시를 비움 | 필요 |
| GET | `/api/scores/top?limit=10` | 상위 랭킹. `limit`은 1~100 | 불필요 |

로그인 없이 보호된 `/api/**`를 호출하면 `401`과 `{"message":"로그인이 필요합니다."}`를 반환합니다.  
게임 화면과 정적 파일은 로그인 없이 열립니다.

### 조작

| 키 | 동작 |
| --- | --- |
| ← → | 이동 |
| ↑ / X | 회전 |
| ↓ | 소프트 드롭 |
| Space | 하드 드롭 |
| C / Shift | 홀드 |
| P / Esc | 일시정지 |
| Enter | 시작 / 재시작 |

---

## 5. 트러블슈팅과 개선

### 트러블슈팅

**게임 루프가 멈추던 문제**  
브라우저 시각과 `requestAnimationFrame` 시각을 섞어 재서, 시계가 어긋나면 블록이 내려오지 않았습니다.  
이후에는 rAF 타임스탬프만으로 시간을 재도록 바꿨습니다.

**게임 오버 때 블록이 겹쳐 보이던 문제**  
나올 자리가 막힌 뒤에도 새 피스를 그렸습니다. 겹친 상태로는 그리지 않게 수정했습니다.

**JAR로 열면 게임 화면까지 로그인을 요구하던 문제**  
로그인 검사가 `/api/**` 바깥까지 적용되어 있었습니다. 인증이 필요한 경로를 `/api/**`로 한정했습니다.

**첫 자동 배포가 `UnauthorizedOperation`으로 실패한 문제**  
GitHub Secret의 보안 그룹 ID와 IAM 정책이 맞지 않았습니다. 둘을 맞춘 뒤 다시 실행했습니다.

**닉네임 unique 조건을 넣기 전 운영 데이터가 맞지 않던 문제**  
닉네임 칸을 나중에 추가했고, 스키마는 `ddl-auto=update`로 바뀌었습니다.  
운영 DB를 백업한 뒤, 빈 닉네임을 채우고 중복 계정 1개를 점수와 함께 삭제했습니다.  
스크립트: `back_end/db/2026-11-11-fill-nicknames.sql`

### 개선

- 랭킹 조회에 Caffeine 캐시를 넣고, 점수가 저장되면 캐시를 비웁니다.
- Nginx에서 로그인·가입은 IP당 분당 5회, 점수 저장은 분당 20회로 제한합니다. 넘으면 `429`를 반환합니다.
- 이 한도는 부하 테스트로 정한 값이 아니라, 무차별 대입과 랭킹 도배를 줄이려는 정책값입니다.
- 프론트는 `429`일 때 “요청이 너무 많습니다. 잠시 후 다시 시도해 주세요.”를 보여 줍니다.
- `/assets/`는 1년 캐시, `index.html`은 캐시하지 않습니다.
- CloudWatch에서 EC2 CPU 80% 이상, 상태 검사 실패 시 메일을 보냅니다.

### 캐시 적용 전후

로컬 H2에서 `GET /api/scores/top?limit=10`을 50 VU로 30초 동안 호출했습니다.  
출처: `load-test/results/comparison.md`

| 지표 | 캐시 전 | 캐시 후 |
| --- | --- | --- |
| 초당 처리 수 | 393.39 req/s | 471.70 req/s |
| p95 응답 시간 | 30.58 ms | 8.20 ms |
| 오류율 | 0.00% | 0.00% |

이 수치는 로컬 앱을 직접 호출한 결과입니다. Nginx를 거치지 않았고, 운영 MySQL에서 잰 값도 아닙니다.

---

## 6. 실행 방법과 환경 변수

준비물: JDK 21 이상, Node.js  
MySQL을 쓸 때만 MySQL 8이 필요합니다.

### 개발 실행

터미널 1, 백엔드. 기본값은 H2입니다.

```powershell
cd back_end
.\gradlew bootRun
```

터미널 2, 프론트.

```powershell
cd front_end
npm install
npm run dev
```

브라우저: http://localhost:5173

### JAR 하나로 실행

```powershell
cd back_end
.\gradlew build
java -jar build\libs\tetris-0.0.1-SNAPSHOT.jar
```

브라우저: http://localhost:8080

### 로컬 MySQL로 실행

```powershell
$env:DB_PASSWORD="비밀번호"
cd back_end
.\gradlew bootRun --args='--spring.profiles.active=prod'
```

### 환경 변수

| 이름 | 사용 시점 | 설명 |
| --- | --- | --- |
| 없음 | 기본 실행 | `local` 프로필이라 H2로 실행 |
| `DB_PASSWORD` | `prod` | MySQL 비밀번호. 운영 서버는 `/etc/tetris/tetris.env` |
| `DB_URL` | `prod`, 선택 | 기본값 `jdbc:mysql://localhost:3306/tetris` |
| `DB_USERNAME` | `prod`, 선택 | 기본값 `tetris` |

GitHub Actions Secret: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `EC2_SECURITY_GROUP_ID`, `EC2_HOST`, `EC2_SSH_KEY`

### 배포

1. `main`에 push하면 GitHub Actions가 테스트하고 JAR를 빌드합니다.
2. 배포하는 동안만 SSH를 열고, JAR를 `/opt/tetris/app.jar`에 올린 뒤 서비스를 재시작합니다.
3. Nginx가 80/443 요청을 `8080`으로 넘기고, HTTPS는 Let's Encrypt로 처리합니다.

다른 브랜치에 push하면 테스트와 빌드만 합니다. Nginx 설정은 `deploy/nginx/`에 있습니다.

---

## 7. 테스트와 검증

### 자동 테스트

```powershell
cd front_end
npm test

cd back_end
.\gradlew test
```

- 프론트: Vitest로 보드, 피스, 게임, 점수 로직을 확인합니다.
- 백엔드: `AuthAndScoreApiTest`로 가입, 중복 409, 로그인, 점수 저장 권한, 랭킹 닉네임, 캐시 갱신을 확인합니다.

### 직접 확인

- 개발 화면에서 가입 → 로그인 → 플레이 → 게임 오버 후 랭킹이 바뀌는지 확인
- JAR 실행 후 http://localhost:8080 에서 게임과 API가 함께 열리는지 확인
- 배포 후 `/api/scores/top`이 최대 2분 30초 안에 응답하는지 확인

### 부하 테스트

로컬에서만 실행합니다. 백엔드를 켠 뒤 프로젝트 루트에서:

```powershell
k6 run load-test/ranking-get.js
```

대상은 `GET /api/scores/top?limit=10`, 기본 조건은 50 VU, 30초, `http://localhost:8080`입니다.  
결과는 `load-test/results/`에 있습니다.
