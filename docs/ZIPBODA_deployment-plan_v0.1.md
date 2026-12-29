# 집보다(Zipboda) 배포·출시 계획

## 1. 문서 정보

| 항목 | 내용 |
|------|------|
| 문서명 | 집보다(Zipboda) 배포·출시 계획 — 포트폴리오 공개부터 상업 전환까지의 호스팅·스토어·비용 |
| 버전 | v0.2.11 |
| 작성일 | 2026-11-18 |
| 기반 문서 | /docs/ZIPBODA_development-plan_v0.1.md, /docs/ZIPBODA_codex-context.md, /next.config.mjs, /.env.example, ../zipboda-api/docs/ZIPBODA_erd_v0.1.md |

### 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|------|------|--------|-----------|
| v0.1.0 | 2026-11-18 | Claude | 신규 작성 — 사용자 결정(포트폴리오용 개인 프로젝트로 web·앱을 공개하고 반응을 보아 상업 전환), 단계별 계획(무료 구성 → 앱 출시 → 반응 확인 → 상업 전환)·연간 비용, 무료 구성 상세·작업 순서, 스토어 출시 조건, 상업 전환 구성 가안 3종, 무료 선택지 비교, 요금 확인 출처(2026-11 기준) |
| v0.2.0 | 2026-12-24 | Claude | 1단계 진행 반영 — 1번(Neon 프로젝트, 싱가포르 aws-ap-southeast-1)·2번(Vercel API 프로젝트 연결, 두 프로젝트 함수 지역 sin1, API 운영 비밀값 등록) 완료 표시. 3번에서 확인한 것 — Vercel이 src/main.ts를 직접 컴파일하며 경로 별칭(@/)을 풀지 않아 실행 즉시 모듈을 못 찾음(리눅스 컨테이너에서 vercel build 재현) → 진입 파일을 src/bootstrap.ts로, 루트 server.js가 nest build 결과(dist) 모듈로 앱을 만들어 listen 없이 Express 앱을 내보냄(Vercel 실행기가 listen을 가로채 콜백을 부르지 않아 기다리면 멈춤 — 독립 리뷰가 찾고 재현으로 확인), Node 24 고정. 5번 비밀값 목록에 S1 키(JWT_ACCESS_SECRET·PII_ENCRYPTION_KEY·PII_HASH_KEY, S1-c 머지 전에 WEB_BASE_URL) 추가, 4번 직접 연결 주소 전달 방법(.env.neon). 미결 2(지역) 해결 |
| v0.2.1 | 2026-12-28 | Claude | 3번 재검토 반영 — listen을 기다리면 멈추는 범위를 @vercel/node 44.0.0 개발·번들링 실행기로 좁히고 예전 실행기(@vercel/node-bridge 4.0.1)는 어느 쪽이든 동작함을 적음, server.js에서 trust proxy를 1단계로 켜 감사 로그·로그인 기록 IP가 127.0.0.1로 남지 않게 함(재현으로 확인), API CI에 server.js 불러 보기 단계 추가. 미결 6(NODE_ENV)에 실행기별 근거(node-bridge는 dev1 지역이 아니면 production, 개발 실행기는 미설정 → 스키마 기본값 development)와 S1-c는 VERCEL_ENV 등으로 판별하도록 권고 추가 |
| v0.2.2 | 2026-12-28 | Claude | 4번 완료 표시 — Neon 서버 버전(PostgreSQL 18.7), 덤프·리허설·복원 방법(postgres 18 pg_restore, 한 트랜잭션), 원본 대조 결과(행 수·인덱스·함수·트리거·시퀀스 일치, 18의 NOT NULL 제약 기록 차이 설명), prisma migrate status 최신, API를 Neon에 붙인 조회 성공, channel_binding·TLS 접속 확인과 node-postgres sslmode 경고. 미결 7(개발 17·운영 18 주 버전 차이) 추가 |
| v0.2.3 | 2026-12-28 | Claude | 3번 3차 독립 리뷰 반영 — 주소 형식이 아닌 X-Forwarded-For는 기록 IP를 null로(inet INSERT 실패로 로그인 500 방지), CI가 Vercel 진입점 후보 자리에 @nestjs/core를 부르는 파일이 생기면 실패, 기록 IP 설명을 'API를 직접 부른 쪽의 IP'로 정정, chore/vercel-deploy 커밋·푸시 표시. 미결 8(web 서버 경유 요청의 기록 IP, S1-e 착수 시)·9(배포 뒤 확인 — 실행기·NODE_ENV, 기록 IP, 쉰 뒤 첫 요청, 풀링 주소) 추가 |
| v0.2.4 | 2026-12-28 | Claude | 3번 머지(zipboda-api #31)와 운영 API 확인 결과, 7번 완료(ZIPBODA_API_URL 값 형식, 페이지별 200) 표시. 6번 구현 내용(daily-sync.yml 단계·06:17 KST·--scheduled·concurrency·제한 시간·GitHub 기본 실패 알림)과 임시 DB 재현 결과. 5번 GitHub Secrets 위치와 DATABASE_URL은 직접 연결 주소 권장·카카오 허용 IP 주의. 미결 1(배포본 500) 해결, 미결 9-④(풀링 주소) 확인, 미결 10(운영 DB 마이그레이션 적용 절차)·11(공개 저장소 — 로그 공개·60일 무활동 시 예약 중지) 추가. 같은 날 사용자가 GitHub Secrets 3개·Actions 실패 알림 설정을 마쳐 5번에 표시 |
| v0.2.5 | 2026-12-28 | Claude | 6번 독립 리뷰 반영 — 저장 트랜잭션 한도 60초 → 20분(실행기 미국 ↔ Neon 싱가포르 왕복으로 큰 매입임대 공고가 매번 실패, 지연 200ms로 재현), 진행 중 공고 재수집 간격 20시간 → 12시간, main 브랜치에서만 실행, 비밀값은 쓰는 단계에만, 수동 실행은 CLI로 기록, 가리기 단계가 주소를 못 읽으면 멈춤·사용자 이름도 가림, 취소된 실행의 안내 문구. §4.2 정기 수집 행의 "비공개 저장소 월 2,000분"을 공개 저장소(무료·무제한)로 정정 |
| v0.2.6 | 2026-12-28 | Claude | 6번에 첫 수동 실행 결과(성공·LH 네트워크 실패 28건·운영 공고 칸 3,133) 추가, 원인 기록·LH 같은 실행 재시도 작업(미커밋)과 계속 실패하면 한국 실행기 방안 |
| v0.2.7 | 2026-12-29 | Claude | 6번에 #33 머지 뒤 수동 실행 결과(LH 실패 31→13, 남은 네트워크 실패는 응답 전 연결 닫힘)와 느린 네트워크 오류 1회 재시도·걸린 시간 기록 작업(미커밋), 12/29 예약 실행 누락. 미결 12 추가 — 사용자 결정(집 노트북 미사용)과 대안 ①Actions 유지 ②Vercel Cron(Hobby 하루 1회·±1시간·300초) ③한국 리전 클라우드, 권고 |
| v0.2.8 | 2026-12-29 | Claude | 6번·미결 12 정정 — 남은 LH 네트워크 실패 9건 중 8건이 전날에도 실패한 같은 공고(운영 DB sync_failures.retry_count)라 느린 실패 1회 재시도는 빼고, 시도마다 걸린 시간 기록만 남김(브랜치 fix/sync-attempt-durations). ①만으로는 풀리지 않을 수 있다는 점을 미결 12에 적음 |
| v0.2.9 | 2026-12-29 | Claude | 6번에 #34 머지 뒤 측정 결과 — 남은 LH 실패는 모두 10초에서 끊김, 같은 공고가 한국에서는 0.1~7.7초에 정상 응답 → 미국 실행기 경로 문제로 판단, ①로는 풀리지 않음 |
| v0.2.10 | 2026-12-29 | Claude | 미결 6(Vercel 런타임 NODE_ENV)을 S1-c에서 해결로 표시 — 메일 발송기 운영 판별을 VERCEL_ENV=production 또는 NODE_ENV=production으로(머지 대기) |
| v0.2.11 | 2026-12-29 | Claude | 미결 12 해결 — 싱가포르 임시 진단(zipboda-api #35, 확인 뒤 제거)에서 미국 실행기에서 10초에 끊기던 LH 공고 3건이 Vercel 함수(sin1)에서는 0.4~6.7초에 응답 → 매일 수집을 Vercel Cron으로 옮김(#36, 사용자 결정: 점검 워크플로 추가·Actions 수집은 수동 실행만·공공데이터포털 키 이름 변경). 4.1 구성, 4.3 5·6번, 4.4 확인 목록 갱신. 미결 7(사용자 결정: 다음 마이그레이션 전 PG18)·10(사용자 결정: 머지 때 Actions가 자동 적용, 예약 수집에는 마이그레이션 확인이 없음)·11(예약은 점검 워크플로뿐 — 60일 제약) 갱신. 12/29 예약 실행 "누락"은 6시간 반 늦게 돈 것으로 정정. 독립 리뷰 반영 — 첫 운영 실행은 직접 호출이고 받은 공고가 1건뿐이라 평소 물량 시간이 아님을 밝힘, 큰 매입임대 공고·스키마 어긋남은 PARTIAL이라 점검이 알리지 않는 한계, 7.1 수집 이전 방식, 9절 Vercel Cron 출처 |

---

## 2. 배경과 결정

### 2.1 현재 상태(2026-11-18)

- web은 Vercel(무료 Hobby)에 배포되어 있다. 2026-11-17 web PR #52(청약 화면을 zipboda-api로 연결)가 main에 머지되어 배포됐는데, **연결할 API 서버가 없고 Vercel에 `ZIPBODA_API_URL`도 없어** 홈(`/`)·청약 목록·지도(`/subscriptions`)·가점 계산기(`/score`)가 500이다. API를 부르지 않는 화면(쇼핑 등)은 정상이다.
- zipboda-api는 로컬에서만 돈다(개발 DB: Docker Postgres, 127.0.0.1:5433, 약 20MB).
- zipboda-app은 S0 골격(화면 파일 4개)이고 청약 화면·API 연결이 아직 없다.

### 2.2 사용자 결정(2026-11-18)

1. 집보다는 우선 **포트폴리오용 개인 프로젝트**로 web을 공개하고, 앱스토어에도 올려 본다. 반응이 괜찮으면 상업으로 전환한다.
2. 배포 작업은 이 문서로 보관하고, **지금은 서비스(기능) 작업을 먼저 진행**한다. 배포는 필요한 시점에 이 문서의 1단계부터 진행한다.

> 그 사이 배포본을 보여 줘야 하면 #52를 되돌리는 PR로 배포본을 목 데이터 화면으로 잠시 돌릴 수 있다(1단계가 올라가면 다시 적용).

---

## 3. 단계별 계획과 비용

| 단계 | 할 일 | 연 비용(1달러 = 1,400원 가정) |
|------|------|------------|
| 1. 포트폴리오 web | 무료 구성으로 API·DB를 올려 web을 살린다 | 0원 |
| 2. 앱 출시 | 앱 화면을 만들고 애플·구글 스토어에 올린다 | 애플 연 $99(약 14만 원) + 구글 1회 $25(약 3.5만 원) |
| 3. 반응 확인 | 무료 분석 도구로 방문·설치를 본다 | 0원 |
| 4. 상업 전환 | 호스팅을 ② 구성으로 옮기고 사업자 절차를 밟는다 | 호스팅 연 약 57만 원 + 애플 연 $99 + 사업자 관련 |

해외 서비스 결제에는 부가세 10%가 붙을 수 있다(사업자 등록 여부에 따라 다름). 도메인을 쓰면 연 1.5만~2만 원이 더 든다.

---

## 4. 1단계 — 포트폴리오 web(무료 구성)

### 4.1 구성

| 역할 | 서비스 | 무료 조건(2026-11 확인, 정기 수집은 2026-12) | 집보다 쓰임새 |
|------|--------|------------------------|---------------|
| web | Vercel Hobby(지금 그대로) | 개인 비상업 용도 | 환경 변수 `ZIPBODA_API_URL`만 추가 |
| API 서버 | Vercel Hobby(web과 별도 프로젝트) | NestJS를 설정 없이 함수 하나로 배포 | web과 앱이 같은 API 주소를 부른다 |
| DB | Neon Free | 프로젝트당 저장 1GB, 월 100 CU-시간, 쉬면 잠들고 자동으로 깨어남, 카드 불필요 | DB 약 20MB |
| 정기 수집 | Vercel Cron(API 프로젝트, sin1) + GitHub Actions(점검·수동 수집) | Hobby Cron은 하루 1회, 예약한 UTC 시각부터 한 시간 안 아무 때나(예: 21:00~21:59 UTC = 06:00~06:59 KST), 함수 최대 300초. 실행은 보장되지 않아 빠지거나 두 번 불릴 수 있고, 실패 알림·재시도가 없다. Actions는 공개 저장소 표준 실행기 무료(zipboda-api는 공개. 비공개로 바꾸면 월 2,000분) | LH(06시대 KST)·청약홈(08시대) 하루 1회. 배포 직후 직접 부른 첫 실행은 LH 34초·청약홈 2초(2026-12-29 — 받은 공고가 1건뿐이라 평소 물량의 시간은 아니다). 점검 09:17·12:17 |

- 매일 수집은 API 함수 안에서 돈다(2026-12-29부터, zipboda-api #36). Vercel Cron이 `/api/internal/cron/sync-lh`·`sync-applyhome`을 `CRON_SECRET`으로 부르고, 함수 300초 한도에 맞춰 시간 한도 3분(남은 공고는 다음 날)과 실행 시작 4분 뒤의 원천 요청 마감을 둔다. 청약홈은 오늘 LH 수집이 끝났고 실패(FAILED)하지 않았을 때만 돈다(LH를 먼저 — ERD §5 규칙 19) — 아니면 FAILED로 남겨 점검이 알린다. Vercel은 실패를 알리지 않고 빠진 실행을 다시 돌리지도 않아, GitHub Actions `sync-check.yml`이 운영 DB 실행 이력을 보고 오늘 수집이 없거나, 끝나지 않았거나, 실패했거나, 시간 한도로 넘긴 공고가 있으면 실패 메일을 보낸다. 모두 다시 받기 같은 긴 작업은 GitHub Actions `manual-sync.yml`(수동 실행, 원천마다 2시간 한도, 미국 실행기라 일부 LH 공고는 계속 네트워크로 실패할 수 있다)이나 로컬에서 돌린다.
- 큰 매입임대 공고(미국 실행기에서 공고 하나에 10~15분, 대부분 DB 왕복)는 sin1에서 아직 재지 않았다. 한 공고가 4분 마감을 넘으면 그 공고만 실패로 남고 실행은 PARTIAL이라 점검이 알리지 않으니, 그런 공고는 `manual-sync.yml`로 받는다.
- 쉬다가 깨면 첫 요청이 1~2초 늦다. web은 API 응답을 60초씩 데이터 캐시에 두어 체감이 크지 않다.

### 4.2 비상업 유지 조건

Vercel Hobby는 **개인 비상업 용도**로 제한된다(누구든 금전적 이익을 위한 배포는 상업용). 1단계 동안은 광고·결제·실제 판매를 넣지 않고, 가구 쇼핑은 데모로 둔다.

### 4.3 작업 순서

| # | 할 일 | 담당 |
|---|------|------|
| 1 | Neon 가입, 프로젝트 생성(한국과 가까운 지역) — **완료(2026-12): 싱가포르 aws-ap-southeast-1**, 서울·도쿄 리전은 없다. 리전은 만든 뒤 바꿀 수 없다 | 사용자 |
| 2 | Vercel에 zipboda-api 저장소를 새 프로젝트로 연결 — **완료(2026-12)**: API·web 두 프로젝트의 함수 지역을 기본 iad1(워싱턴)에서 sin1(싱가포르)로 — DB와 같은 지역 | 사용자 |
| 3 | API가 Vercel 함수로 도는지 확인·수정 — Prisma 클라이언트 생성(빌드 단계), 시작 코드(`app.listen`), `CORS_ORIGINS`, Neon 연결 주소(풀링). **확인(2026-12-24, 리눅스 컨테이너에서 `vercel build` 재현)**: Vercel NestJS 지원은 `src/main.ts`를 직접 컴파일해 함수 하나로 묶는데 경로 별칭(`@/`)을 풀지 않아 실행 즉시 `Cannot find package '@/common'`로 멈춘다 → 진입 파일을 `src/bootstrap.ts`로 바꾸고(Vercel이 찾는 main·app·index·server를 피함) 루트 `server.js`가 nest build 결과 dist의 모듈로 앱을 만든다(`@nestjs/core` import가 있어야 Vercel이 진입점으로 알아본다). `server.js`는 listen하지 않고 초기화한 Express 앱을 내보낸다 — @vercel/node 44.0.0의 개발·번들링 실행기는 listen을 가로채고 완료 콜백을 부르지 않아, Nest의 `await app.listen()`을 쓰면 모듈 로드가 끝나지 않아 요청이 멈춘다(실행기 코드를 옮긴 재현으로 확인). 예전 실행기 @vercel/node-bridge 4.0.1은 어느 쪽이든 동작하고, 운영 함수가 어느 실행기로 도는지는 배포 뒤 확인한다 — 내보내는 방식은 두 실행기 모두에서 동작한다. 요청은 늘 Vercel을 거쳐 오고 바로 앞은 실행기(127.0.0.1)라 그대로 두면 감사 로그·로그인 기록의 IP가 모두 127.0.0.1이 된다 → `server.js`에서 `trust proxy`를 1단계로 켜, Vercel이 API를 직접 부른 쪽의 공인 IP로 채우는 `x-forwarded-for`(앞단 프록시가 보낸 값은 Vercel이 덮어쓴다)를 쓴다(재현에서 `X-Forwarded-For` 값이 `req.ip`로 들어가는 것 확인). 그 값이 주소 형식이 아니면 inet 컬럼 INSERT가 실패해 로그인이 500이 되므로 null로 기록한다. 테스트는 `server.js`를 부르지 않으므로 API CI에 빌드 뒤 `server.js`를 불러 요청 처리 함수를 내보내는지 보는 단계를 더했다(dist 모듈 이름이 바뀌면 배포 전에 드러남). Vercel은 후보 자리(src/main·app·index·server, 루트 main·app·index) 가운데 `@nestjs/core`를 부르는 파일을 `server.js`보다 먼저 고르므로(@vercel/nestjs 33), 그런 파일이 생기면 CI가 실패하게 했다. **커밋·푸시(2026-12-28)**: zipboda-api `chore/vercel-deploy`. **머지(2026-12-28, zipboda-api #31)** — 운영 API(`https://zipboda-api.vercel.app`) 목록·필터·지도·검색·상세 200(sin1, Neon 데이터 2,918건), 없는 경로 404 엔벌로프, CORS는 web 출처만 허용. 로컬·서버 실행용 `bootstrap.ts`는 listen 그대로. Prisma 클라이언트는 `postinstall`로 생성되고 argon2 리눅스 바이너리도 번들에 든다. `engines`를 `24.x`로 고정(`>=24`면 Vercel이 Node 26을 쓴다) | 개발 |
| 4 | Neon에 스키마 적용(`prisma migrate deploy`) 후 개발 DB 데이터 옮기기(pg_dump → 복원, 약 20MB) 또는 시드 + 수집 실행. 스키마 적용·덤프 복원은 **직접 연결**(Neon Connect 창에서 Connection pooling을 끈 주소, 호스트에 `-pooler` 없음)로 한다 — 사용자가 `zipboda-api/.env.neon`(git 무시)에 `NEON_DIRECT_URL=…` 한 줄로 두고, 값은 채팅에 붙이지 않는다. **완료(2026-12-28)**: Neon 서버는 PostgreSQL 18.7(로컬 개발 DB는 17.11). 로컬 pg_dump 17(`-Fc --no-owner --no-acl`, 1.8MB) → 슈퍼유저가 아닌 역할로 임시 DB에 복원 리허설 → postgres 18 `pg_restore --single-transaction --exit-on-error`로 복원(12초), `analyze`. 테이블 19개의 행 수·인덱스 57·함수 1·트리거 2·시퀀스 2가 원본과 같고, 제약은 CHECK·외래 키·기본 키가 같다(18은 NOT NULL도 `pg_constraint`에 기록해 105개가 더 보이며, 이는 NOT NULL 열 수와 같다). `prisma migrate status` 최신(7개), 빌드한 API를 Neon에 붙여 목록·필터·지도·검색 조회 성공. libpq는 `channel_binding=require`로 접속했고, node-postgres 8.23.1도 같은 주소로 접속(TLS 1.3, 인증서 검증) — node-postgres는 다음 메이저(9)부터 `sslmode=require`가 인증서를 검증하지 않는 뜻으로 바뀐다고 경고하므로 그때 `verify-full`로 바꾼다 | 개발 |
| 5 | 비밀값 등록 — Vercel(API 프로젝트, Production): `DATABASE_URL`(풀링 주소), `CORS_ORIGINS`(`https://zipboda-web.vercel.app`), `JWT_ACCESS_SECRET`·`PII_ENCRYPTION_KEY`·`PII_HASH_KEY`(운영용으로 새로 만든다 — zipboda-api `.env.example`의 명령, `PII_ENCRYPTION_KEY`는 회원 정보를 저장한 뒤 바꾸면 기존 암호문을 못 읽는다), S1-c **머지 전에** `WEB_BASE_URL`(`https://zipboda-web.vercel.app`) — S1-c에서 기본값 없는 필수값이라, 없는 채로 머지되면 자동 배포된 API가 기동하지 못한다 / GitHub Secrets(zipboda-api 저장소 → Settings → Secrets and variables → Actions): `DATABASE_URL`(Neon **직접 연결** 주소 권장 — 수동 수집·점검용 일괄 작업이라 풀러가 필요 없다), `PUBLIC_DATA_SERVICE_KEY`, `KAKAO_REST_API_KEY`(카카오 앱에 REST 키 허용 IP를 걸어 두었다면 GitHub 실행기·Vercel 함수 IP가 막힌다 — 둘 다 고정 IP가 아니다). **Vercel API 비밀값은 등록 완료(2026-12)**, **GitHub Secrets 3개와 Actions 실패 알림 설정 완료(2026-12-28, 값 확인은 첫 수동 실행으로)**. **매일 수집 이전(2026-12-29, #36)**: Vercel(API, Production)에 `CRON_SECRET`(32자 이상)·`DATA_GO_KR_SERVICE_KEY`·`KAKAO_REST_API_KEY`를 Secret으로 등록 완료 — 공공데이터포털 키는 `PUBLIC_` 접두어 이름을 Vercel이 Secret으로 받지 않아 이름을 바꿨고, GitHub Secret은 예전 이름(`PUBLIC_DATA_SERVICE_KEY`) 그대로 두고 워크플로가 새 이름으로 넘긴다. 진단용 `LH_PROBE_SECRET`·`PUBLIC_DATA_SERVICE_KEY`(Vercel, 값이 다시 보이는 Config 유형)는 사용자가 지운다(2026-12-29 기준 미완) | 사용자(값은 공유하지 않는다) |
| 6 | 매일 수집하는 GitHub Actions 워크플로(LH → 청약홈 순, 실패 알림) — **(2026-12-29 Vercel Cron으로 대체 — 4.1·미결 12 참고)** **구현(2026-12-28, zipboda-api `chore/daily-sync`, 미커밋)**: `.github/workflows/daily-sync.yml`이 매일 06:17(KST, 정각은 예약 실행이 몰려 늦어지기 쉽다)과 수동 실행(workflow_dispatch) 때 ① DB 호스트·사용자 이름을 로그에서 가리고(주소를 못 읽으면 주소를 찍지 않고 멈춤) ② `prisma migrate status`로 운영 DB 마이그레이션이 이 커밋과 맞는지 보고(안 맞으면 수집하지 않고 실패) ③ `pnpm sync:lh` ④ `pnpm sync:applyhome`(LH가 실패하면 돌지 않음). 예약 실행만 `--scheduled`(sync_runs.trigger = SCHEDULE), 수동 실행은 CLI로 남는다. main 브랜치에서만 돌고(검토 안 된 브랜치 코드가 운영 DB에 쓰지 않게), 비밀값은 쓰는 단계에만 준다. 같은 수집이 겹치면 기다리고(concurrency), 제한 시간 300분(원천마다 2시간 한도). **독립 리뷰가 찾은 것(반영)**: 실행기(미국)와 Neon(싱가포르) 사이 왕복(200~300ms) 때문에 칸이 많은 매입임대 공고는 저장 트랜잭션 60초를 넘겨 매번 실패했다(지연 200ms로 재현) → 한도 20분, 진행 중 공고를 다시 받는 간격 20시간 → 12시간(낮 수동 실행·예약 지연 뒤에도 다음 날 수집이 건너뛰지 않게). 취소된 실행은 RUNNING으로 남아 3시간 안의 재실행을 막는다(안내 문구를 고침). **머지(zipboda-api #32) 뒤 첫 수동 실행(2026-12-28 14:06, 6분 30초)**: 성공 — LH 270초(받음 31·새 17·갱신 12), 청약홈 104초(받음 35·새 7·갱신 6), 운영 공고 칸 2,918 → 3,133. 그러나 LH 상세·공급정보 27건이 네트워크 오류(TypeError)·1건이 503으로 실패 — 한국에서 돌린 재현은 0건이라 미국 실행기에서만 난다. 원인 코드를 남기지 않아 원인은 모름 → `fix/sync-network-error-cause`(미커밋): 실패에 원인 코드(ECONNRESET 등)·시도 횟수 기록, LH는 네트워크 오류·502·503·504를 같은 실행에서 2번까지 다시 부른다(시간 초과는 제외). **#33 머지(2026-12-29) 뒤 수동 실행**: LH 실패 31 → 13, 어제 네트워크 실패 18건·503 1건이 다시 받아져 닫힘. 남은 네트워크 실패 9건은 모두 "응답 전 연결 닫힘(UND_ERR_SOCKET), 1번 시도" — 10초 넘게 걸린 느린 실패라 다시 부르지 않은 것으로 추정 → 처음엔 느린 네트워크 오류를 한 번 더 부르게 했으나, 독립 리뷰 지적으로 운영 DB를 보니 9건 중 8건이 전날에도 실패한 같은 공고(retry_count 1)라 공고별로 계속 실패하는 것으로 판단, 재시도는 빼고 `fix/sync-attempt-durations`: 실패 메시지에 시도마다 걸린 시간(초)을 남겨 원천이 몇 초 만에 끊는지 잰다. **#34 머지(2026-12-29 11:05) 뒤 수동 실행**: 남은 LH 네트워크 실패 4건이 모두 `UND_ERR_SOCKET, 응답 전, 10초, 1번 시도` — 늘 10초에서 끊긴다. 같은 공고를 한국(개발 PC)에서 부르면 공급정보 0.1~7.7초·응답 1KB 안팎으로 모두 응답(일부는 HTTP 200이지만 SS_CODE N — 미결 12)(0.1초 만에 오는 공고도 미국에서는 10초 동안 응답이 없다가 끊김) → 미국 실행기에서 LH API로 가는 경로의 문제로 판단(원인 장비는 모름). ①로는 풀리지 않는다. ~~같은 날 06:17 예약 실행은 GitHub이 돌리지 않았다~~ → 6시간 반 늦게(12:45) 돌았다(v0.2.11 정정). 실패 알림은 GitHub 기본 기능 — 예약 워크플로가 실패하면 cron을 마지막으로 고친 사람에게 알림이 간다(GitHub Settings → Notifications → Actions). 재현: PostgreSQL 18 임시 DB에 개발 DB 덤프를 복원해 워크플로 단계를 그대로 실행 — 빈 DB는 ②에서 멈추고, 복원한 DB는 LH 58건·청약홈 35건을 받아 약 50초에 끝남(LH 실패 4건은 개발 DB에 이미 열려 있던 LH 상태 N·빈 상세). **이후(2026-12-29)**: 싱가포르에서는 같은 공고가 받아져(미결 12) 예약 수집을 Vercel Cron으로 옮겼고(#36), 이 워크플로는 예약을 끈 `manual-sync.yml`(수동 실행만)이 됐다. 명령의 `--scheduled`는 없앴다 — SCHEDULE은 Cron 경로만 남긴다 | 개발 |
| 7 | Vercel(web)에 `ZIPBODA_API_URL` 추가 후 재배포, 화면 확인(홈·목록·지도·상세·검색·가점) — **완료(2026-12-28)**: 값은 `https://zipboda-api.vercel.app/api`(web은 `/api` 뒤 경로만 붙인다). 홈·목록·지도 보기·상세·평면도(평면도 있는 공고)·검색·가점·영감·쇼핑·커뮤니티·로그인·마이 200, 오류 문구 없음, 상세에 API 공고 제목이 그대로 나온다 | 사용자 + 개발 |

- `KAKAO_REST_API_KEY`는 서버·수집에서만 쓴다. `NEXT_PUBLIC_` 접두어를 붙이지 않는다.
- 원격 사진은 `next.config.mjs` images.remotePatterns와 `src/shared/config/images.ts`에 함께 등록되어 있다(LH 청약센터 `/upload/`).

### 4.4 확인 목록

- [ ] 배포본 홈·청약 목록·지도·상세·검색·가점이 200이고 실데이터가 보인다
- [ ] LH 단지 사진이 보인다
- [ ] 다음 날 `sync_runs`에 started_at이 06시대(LH)·08시대(청약홈) KST인 SCHEDULE 기록이 남고(직접 호출도 SCHEDULE로 기록되므로 시각으로 가른다) 09:17 점검(`sync-check.yml`)이 통과한다 — 배포 직후 두 경로를 직접 불러 LH 34초·청약홈 2초, 네트워크 실패 0건 확인(2026-12-29)
- [ ] Neon 사용량(CU-시간·저장)이 무료 한도 안이다

---

## 5. 2단계 — 앱스토어 출시

### 5.1 선행 작업

zipboda-app은 아직 S0 골격이다. 청약 목록·지도·상세(평면도·3D) 화면을 만들고 web처럼 실제 API에 연결해야 한다(목 데이터는 같은 PR에서 지운다 — frontend-rule A1).

### 5.2 비용과 도구

- 애플 개발자 프로그램: 개인 연 $99(매년 갱신). 개인에게는 회비 면제가 없다.
- 구글 플레이 개발자 등록: 1회 $25.
- 빌드: Expo EAS 무료 플랜(월 iOS 15회·Android 15회 정도, 대기열은 느림)으로 충분하다.

### 5.3 스토어 조건과 주의

| 항목 | 내용 |
|------|------|
| 구글 비공개 테스트 | 2023-11-13 이후 만든 **개인 계정**은 정식 출시 전에 테스터 **12명이 14일 연속** 비공개 테스트에 참여해야 한다(앱마다). 조직 계정(D-U-N-S)은 면제 |
| 애플 4.2 최소 기능 | 웹을 감싸기만 한 앱은 거절 위험이 크다. zipboda-app은 네이티브 앱이라 유리하다 |
| 애플 2.1 완성도 | 미완성 화면·가짜 데이터·동작하지 않는 결제는 거절 사유다. 출시 버전에서 가구 쇼핑 같은 미완성 기능은 숨긴다 |
| 계정 삭제 | 회원가입이 있으면 앱 안에서 계정 삭제가 가능해야 한다(애플). 첫 출시는 로그인 없이 내는 것도 방법이다 |
| 개인정보 | 두 스토어 모두 개인정보처리방침 주소가 필요하다. 애플 개인정보 라벨·구글 데이터 보안 양식을 작성한다 |
| 공공기관 오해 방지 | "공식 앱이 아님"과 데이터 출처(공공데이터포털·LH·청약홈)를 표시한다. LH·SH 로고는 쓰지 않는다 |
| 내 위치 | 지금처럼 기기 안에서 지도 이동에만 쓴다. 서버로 보내거나 저장하게 되면 위치정보법상 신고 대상인지 검토한다 |

---

## 6. 3단계 — 반응 확인

- web: Vercel Web Analytics(무료 한도). 앱: 스토어 콘솔 통계, Firebase Analytics(무료).
- 볼 지표: 방문·재방문, 공고 상세 진입, 3D 집구경 사용, 앱 설치·유지.

---

## 7. 4단계 — 상업 전환

### 7.1 호스팅(② 초기 출시·소규모 운영) — 가안

**가안 1 — Vercel Pro + Render(고정 요금, 권장)**

| 항목 | 요금 | 월 | 연 |
|------|------|----|----|
| web: Vercel Pro | 기본료(배포 담당 1명, 사용량 크레딧 $20 포함) | $20 | $240 |
| API: Render Starter | 512MB, 상시 실행 | $7 | $84 |
| DB: Render Postgres Basic | 256MB | $6 | $72 |
| 수집: Render Cron Job | 실행한 만큼(최소 $1) | 약 $1 | 약 $12 |
| **합계** | | **약 $34** | **약 $408 ≈ 57만 원** |

**가안 2 — Vercel Pro + Railway(쓴 만큼)**: Railway Hobby 월 $5(사용량 $5 포함) + 넘는 만큼. 연 약 $300~384(42만~54만 원). 트래픽에 따라 달라진다.

**가안 3 — Vercel Pro 하나로 + Neon**: API를 같은 Vercel Pro 계정의 함수로 돌리면 사용량 크레딧 안에서 해결될 가능성이 크다. DB는 Neon(무료 또는 쓴 만큼 — CU-시간당 약 $0.106, 쉬면 0원). 연 약 $240~320(34만~45만 원). 쉬다가 깨는 지연이 남는다.

- 가안 1을 권한다 — 요금이 고정이라 예측하기 쉽고, API·DB가 상시 실행이라 지연이 없고, 수집을 같은 곳의 Cron Job으로 관리한다. Render는 싱가포르 지역이 있다.
- 1단계에서 옮길 때 바뀌는 것은 대부분 호스팅 위치와 환경 변수다. 매일 수집은 Vercel Cron 경로(`vercel.json`, `CRON_SECRET`)에서 옮길 곳의 예약 작업(예: Render Cron Job이 `pnpm sync:lh` → `pnpm sync:applyhome` 실행)으로 바뀐다.

### 7.2 사업자 절차

- 사업자등록, 판매·광고 수익이 생기면 통신판매업 신고
- 이용약관·개인정보처리방침 정비, 결제를 넣으면 PG 계약
- 청약홈 API 운영 계정 전환·심의(개발 계정은 자동 승인, 운영 계정은 심의 2~3일)
- 스토어 계정 조직 전환 검토(구글 조직 계정은 12명 테스트 조건이 없다)

### 7.3 본격 운영(③) 참고

트래픽·보안·백업 요구가 커지면 한 클라우드(AWS 서울 리전 등)로 통합한다 — CDN + 컨테이너(web·API), 관리형 DB 이중화, 오브젝트 저장소(도면·3D 자산, S4 관리자 업로드와 함께), 예약 작업, 모니터링·방화벽. 공공기관 납품이면 CSAP 인증 클라우드를 검토한다. 연 비용은 수백만 원 단위부터다.

---

## 8. 무료 선택지 비교(1단계에서 고르지 않은 이유)

| 서비스 | 이유 |
|--------|------|
| Render 무료 | 15분 동안 요청이 없으면 잠들고 깨는 데 30초~1분 — web이 API를 10초까지만 기다려 첫 방문자가 오류 화면을 본다. 무료 Postgres는 30일 뒤 만료 |
| Railway·Fly.io·Koyeb | 신규 가입자용 무료 서버가 사실상 없다 |
| Oracle 상시 무료 서버 | 2026-08 무료 사양 축소(2 OCPU/12GB), 사용량이 낮으면 유휴 회수 위험, 서버 관리(보안·백업·인증서)를 직접 해야 한다 |
| Google Cloud Run | 무료 한도는 넉넉하지만 결제 카드 등록이 필요하고 한도를 넘으면 바로 과금 |
| Supabase 무료 DB | 일주일간 활동이 적으면 일시 정지되고 수동으로 풀어야 한다 |

---

## 9. 요금 확인 출처(2026-11 기준 — 바뀔 수 있어 진행 시점에 다시 확인한다)

- Vercel: [Hobby plan](https://vercel.com/docs/accounts/plans/hobby), [Pro plan](https://vercel.com/docs/plans/pro-plan), [Fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines), [NestJS on Vercel](https://vercel.com/docs/frameworks/backend/nestjs)
- Vercel Cron(2026-12 확인 — 문서가 Cron Jobs를 앞으로 Schedules로 옮길 기능으로 표시): [Usage and pricing](https://vercel.com/docs/schedules/cron-jobs/usage-and-pricing), [Managing cron jobs](https://vercel.com/docs/schedules/cron-jobs/manage-cron-jobs), [Function duration](https://vercel.com/docs/functions/configuring-functions/duration)
- Neon: [Free plan limits and quotas](https://neon.com/faqs/free-plan-limits-and-quotas), [pay for active compute](https://neon.com/faqs/managed-postgres-services-pay-active-compute)
- Render: [Deploy for Free](https://render.com/docs/free), [Pricing](https://render.com/pricing), [Flexible Plans for PostgreSQL](https://docs.render.com/postgresql-refresh)
- Railway: [Pricing Plans](https://docs.railway.com/pricing/plans)
- Supabase: [Pricing](https://supabase.com/pricing)
- Oracle: [Always Free Resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm)
- Google Cloud Run: [Pricing](https://cloud.google.com/run/pricing)
- GitHub: [GitHub's plans](https://docs.github.com/ko/enterprise-server@3.16/get-started/learning-about-github/githubs-plans)
- Apple: [Developer Program 등록(한국)](https://developer.apple.com/kr/programs/enroll/), [회비 면제 안내](https://developer.apple.com/kr/support/fee-waiver/)
- Google Play: [신규 개인 계정 테스트 요건](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)
- Expo: [Plans](https://docs.expo.dev/billing/plans.md)

---

## 10. 미결 사항

| # | 내용 | 결정 시점 |
|---|------|-----------|
| 1 | ~~배포본 500 대응 — #52 되돌리기(임시) 또는 1단계 진행~~ **해결(v0.2.4)** — 1단계 3·4·7번으로 API를 올려 web 페이지가 200 | — |
| 2 | ~~Neon·Vercel(API) 지역 선택~~ **해결(v0.2.0)** — Neon 싱가포르(aws-ap-southeast-1), Vercel API·web 함수 sin1 | — |
| 3 | API 응답 압축(지도 핀 응답 771KB, 압축 없음) — 리버스 프록시·미들웨어 | 1단계 또는 ERD 미결 6 처리 시 |
| 4 | 앱 첫 출시 범위(로그인 포함 여부, 가구 쇼핑 숨김) | 2단계 착수 시 |
| 5 | 상업 전환 가안(1·2·3) 확정 | 4단계 착수 시 |
| 6 | ~~Vercel 런타임의 `NODE_ENV`~~ **S1-c에서 해결(머지 대기, 2026-12-29)** — 메일 발송기가 `VERCEL_ENV=production` 또는 `NODE_ENV=production`이면 운영으로 본다(사용자 결정: VERCEL_ENV). 원래 내용: — S1-c의 메일 발송기는 `NODE_ENV=production`일 때만 링크를 로그에 남기지 않는다. 실행기 소스로 본 것: @vercel/node-bridge 4.0.1(`launcher.js`)은 `NODE_ENV`가 비어 있으면 `VERCEL_REGION`이 `dev1`이 아닐 때 `production`을 넣고, @vercel/node 44.0.0 개발 실행기는 넣지 않아 API env 스키마 기본값 `development`가 된다. 운영 함수가 어느 실행기로 도는지는 확인하지 못했다. Vercel 환경 변수에 직접 넣으면 설치 때 개발 의존성이 빠져 `nest build`가 실패할 수 있다 → S1-c는 `VERCEL_ENV`(또는 전용 변수)로 판별하도록 바꾸고, 배포 뒤 로그로 실제 값을 확인 | S1-c 머지 전 |
| 7 | 개발·운영 PostgreSQL 주 버전 차이 — 운영 Neon 18.7, 로컬 개발·CI 17. 지금 스키마·조회는 양쪽에서 동작을 확인했지만, 18에서만 달라지는 동작은 개발에서 드러나지 않는다 — 개발 컨테이너·CI 서비스를 18로 올릴지 결정 — **사용자 결정(2026-12-29): 다음 마이그레이션 전에 18로 올린다** | 다음 마이그레이션 추가 전 |
| 8 | web 서버를 거친 요청의 기록 IP — API는 X-Forwarded-For(Vercel이 API를 직접 부른 쪽의 IP로 덮어씀)를 쓰므로, web이 서버 컴포넌트·서버 액션으로 로그인 등을 대신 부르면 감사 로그·토큰 기록에 사용자 IP가 아니라 web 함수 IP가 남는다. IP별 호출 제한(ERD 미결 20)을 `req.ip`로 만들면 web 사용자 전체가 한 IP로 묶인다 — web이 공유 비밀로 보호한 헤더로 사용자 IP를 넘길지, 한계로 둘지 결정 | S1-e(web 연결) 착수 시 |
| 9 | 배포 뒤 확인 — ① 운영 함수의 실행기·`NODE_ENV`(미결 6) ② 실제 요청의 기록 IP(로그인 실패 한 건 뒤 `audit_logs.ip`) ③ 함수가 한동안 쉰 뒤 첫 요청: Prisma pg 풀이 Neon에 끊긴 연결을 들고 있다가 첫 쿼리가 500이 될 수 있다(독립 리뷰의 추정, 재현 못 함 — 매일 Cron 호출은 대개 몇 시간 쉰 뒤의 첫 요청이라 여기서 날 수 있고, 나면 실행이 FAILED이거나 기록되지 않아 점검이 알린다) ④ ~~Vercel `DATABASE_URL`(풀링 주소) 접속~~ 확인(운영 API가 Neon 데이터로 응답, 2026-12-28) | 3번 머지 직후 |
| 10 | 운영 DB 마이그레이션 적용 절차 — 지금은 사람이 적용한다. 마이그레이션이 든 PR은 머지 직전에 Neon 직접 연결 주소로 `prisma migrate deploy`를 돌린다(머지하면 Vercel이 새 코드를 바로 배포한다). 수동 수집 워크플로는 `prisma migrate status`로 확인해 어긋나면 수집하지 않지만, 예약 수집(Vercel Cron)에는 이 확인이 없다. 스키마가 어긋나면 실행 전체가 실패하거나 기록되지 않을 때만 점검 메일로 드러나고, 공고별 저장 실패는 바뀌지 않아 건너뛴 공고가 있으면 PARTIAL이라 알리지 않는다 — 마이그레이션은 반드시 배포 전에 적용한다. **사용자 결정(2026-12-29): 머지 때 Actions가 자동 적용** — 머지하면 Vercel이 바로 배포하므로 마이그레이션이 먼저 돌게 순서를 설계한다(예: API 자동 배포를 끄고 마이그레이션 뒤 Deploy Hook으로 배포, 추가형 마이그레이션 원칙) | 다음 마이그레이션 PR 전 |
| 11 | zipboda-api는 공개 저장소다 — ① Actions 로그를 누구나 보므로 수집 워크플로가 DB 호스트를 가린다(키·비밀번호는 Secrets 마스킹과 오류 메시지 설계로 로그에 나오지 않는다) ② 공개 저장소는 60일 동안 저장소 활동이 없으면 GitHub이 예약 워크플로를 끈다 — 이제 예약 워크플로는 점검(`sync-check.yml`)뿐이라, 꺼지면 수집은 Vercel에서 계속 돌지만 실패 알림이 멈춘다. 개발을 오래 쉬면 Actions 화면에서 다시 켠다 | 확인만 |
| 12 | ~~매일 수집의 LH 네트워크 실패(미국 실행기에서만)와 예약 실행 누락~~ **해결(v0.2.11) — ② Vercel Cron으로 옮김(zipboda-api #36)**. 근거: 임시 진단 경로(#35, 확인 뒤 제거)로 미국 실행기에서 10초에 끊기던 공고 3건을 Vercel 함수(sin1)에서 부르니 상세 0.4~0.5초, 공급정보 0.4~6.7초로 모두 응답했다(한국 측정과 비슷함). 그중 2건은 공급정보가 200이지만 SS_CODE N(원천 처리 실패)이라 옮겨도 실패로 남는다. 옮긴 뒤 첫 운영 실행(2026-12-29 15:29, 배포 직후 직접 호출): 네트워크 실패 0건, 남은 실패 4건은 모두 원천 쪽(SS_CODE N 3·빈 상세 1). 예약 실행 "누락"은 GitHub이 6시간 반 늦게(12:45) 돌린 것이었다. 검토했던 대안: ① GitHub Actions 유지(재시도·원인 기록·시도 시간 — 같은 공고가 날마다 10초에 끊겨 풀리지 않음) ② Vercel Cron ③ 한국 리전 클라우드(카드 등록·과금 위험). **사용자 결정(2026-12-29)**: 집 노트북은 서버·자체 실행기로 쓰지 않는다, ②를 고른다, 실패 알림은 점검 워크플로로, GitHub Actions 수집은 수동 실행만, 키 이름은 `DATA_GO_KR_SERVICE_KEY` | — |
