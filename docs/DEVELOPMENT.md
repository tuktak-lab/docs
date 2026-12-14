# 개발 가이드

> 작성일: 2026-11-23 · 상태: 초안 · 기준 문서: [요구사항 명세서](../요구사항명세서.md), [기획서](../기획서.md), [결정 체크리스트](../결정체크리스트.md)
> **개발 저장소: [tuktak-lab/Keepsy](https://github.com/tuktak-lab/Keepsy)** (2026-11-23 생성). 이 문서의 Git 전략·컨벤션·도구는 대부분 **[제안]**이고, 요구사항에서 나온 규칙에만 **[확정]**과 근거 ID를 붙였다. 팀이 정하면 상태를 바꾼다.

## 1. 저장소

| 저장소 | 역할 | 상태 |
| --- | --- | --- |
| `tuktak-lab/docs` (이 저장소) | 기획·결정·설계 문서. 애플리케이션 코드를 두지 않는다 | 현재 운영 방식 |
| `tuktak-lab/Keepsy` (개발 저장소) | 저장소 하나에 `backend/`(Spring Boot)와 `frontend/`(Next.js)를 함께 두고, 실행은 따로 한다. 배포하지 않고 로컬에서만 연다 (A14, `docs/ARCHITECTURE.md` 「3」). 로컬에서는 이 저장소와 같은 상위 폴더에 클론해 `../docs`로 문서를 읽는다 | 생성됨 (2026-11-23) |

## 2. Git 전략

### 이 저장소 (현재 운영 방식)

작업 브랜치 → PR → check 통과 후 올린 사람이 바로 머지한다. 승인은 필요 없고 `main`에 직접 push하지 않는다 (2026-11-24 변경). 규칙은 `.claude/rules/git-workflow.md`.

### 개발 저장소 [제안]

`main` 하나와 작업 브랜치만 두는 가벼운 흐름이다.

**꼭 지킬 것**

1. `main`에 직접 push하지 않고 PR로만 합친다. `main`과 남의 브랜치에는 force push하지 않는다.
2. 주요 기능은 이슈에서 시작하고(이슈 → 브랜치 → PR), PR 본문에 `Closes #N`을 적는다. 소규모 버그 수정 · UI 개선 · 코드 정리처럼 별도 이슈가 필요 없는 작업은 이슈 없이 PR로 바로 관리하고, PR 본문에 변경 목적 · 변경 내용 · 검증 결과를 적는다. `Closes #N`은 관련 이슈가 있을 때만 적는다 (2026-11-30 정리. 이전 브랜치 · 이슈 · PR 이력은 바꾸지 않는다).
3. PR 제목은 `<type>(<scope>)?: <설명>`. squash merge하면 PR 제목이 `main`의 커밋이 된다.
4. GitHub 리뷰 승인 1명 이상을 받으면 작성자가 바로 머지한다 (2026-11-24 결정).
5. 비밀 값과 실제 개인정보를 커밋하지 않는다.

**충돌 줄이기 · 머지 (2026-11-24 결정)**: 여러 사람이 각자 Claude Code 세션에서 동시에 작업하며 쌓인 PR과 공용 파일에서 충돌이 반복되어 정했다. 개발 저장소 `CLAUDE.md` 「충돌 줄이기」가 같은 내용이다.

1. PR을 쌓지 않는다. 앞 PR이 머지된 뒤 `main`에서 새 브랜치를 딴다. 쌓았다면 앞 PR이 머지된 직후 작성자가 `git rebase --onto origin/main <앞 PR의 마지막 커밋>`과 `git push --force-with-lease`를 한다.
2. PR을 올리기 직전과 머지 직전에 `git fetch && git rebase origin/main` 후 빌드한다. 충돌은 작성자가 푼다.
3. 승인되면 작성자가 바로 머지한다. 승인된 PR을 쌓아 두지 않는다.
4. **구현 단계에서는 코드가 먼저, docs는 나중이다 (2026-12-03 팀 결정).** 계약 · 스키마 · 정책이 바뀌는 코드 PR도 docs PR을 기다리지 않고 Draft를 풀어 리뷰 · 머지한다. 대신 PR 본문 「영향 범위」에 바뀐 계약 · 스키마 · 결정을 적어 둔다. docs(결정체크리스트 · 명세서 · CONTRACTS · ARCHITECTURE)는 이후 문서 정리 단계에서 머지된 PR들을 근거로 한꺼번에 맞춘다. docs PR은 올린 사람이 check 통과 후 바로 머지한다 (리뷰 불필요). 이전 규칙(docs PR 먼저 머지 → 코드 PR Draft 해제, 2026-11-24)을 대신한다.
5. 결정을 공유할 때 메시지 끝에 `반영: @담당 / 저장소`를 적는다. 구현 중 결정은 먼저 코드 PR 본문에 남기고, `결정체크리스트.md` 기록은 4번의 문서 정리 단계에서 한다. Slack은 알림으로만 쓴다.
6. 공용 파일(`common/`, `application.yaml`, `SecurityConfig`, 테스트 지원 클래스) 변경은 기능 PR과 나눠 작게 올린다. 먼저 본 사람이 승인하고, 그 파일을 주로 쓰는 사람은 리뷰어로 지정한다.
7. 공용 문서 · 목록은 끝에 덧붙이지 않고 정해진 자리에 넣는다. CONTRACTS 6장은 영역 소절(4장 순서)에, enum · 목록은 관련 값 옆에.
8. 머지 후 브랜치 자동 삭제를 켠다. 그 브랜치를 base로 쓰던 PR은 GitHub가 `main`으로 옮긴다. CLI로 지울 때는 그 PR의 base를 먼저 `main`으로 바꾼다 (바로 지우면 PR이 닫힌다).

**브랜치 이름**: 기본은 `<type>/<이슈번호>-<짧은-설명>`, 이슈 없는 소규모 작업은 `<type>/<짧은-설명>` (영문 소문자·숫자·`-`). `style`은 화면 표시 · 문구 · 레이아웃 개선에 쓴다.

```text
^(feat|fix|refactor|style|test|docs|chore)/([0-9]+-)?[a-z0-9]+(-[a-z0-9]+)*$
예: feat/12-shift-login, fix/31-reservation-overlap
예 (소규모): fix/visit-deleted-customer-lock, style/pin-wording
```

**PR 제목**: scope를 쓰면 영역 라벨과 같은 값(`acc`, `rsv`, `cmp` …)을 쓴다.

```text
^(feat|fix|refactor|perf|test|docs|style|build|ci|chore)(\([a-z0-9-]+\))?: .{1,50}$
예: feat(rsv): 담당 스탭 빈 시간만 예약 시작 시각으로 제공
```

**권장**: 브랜치 안의 커밋 메시지는 자유. 변경이 400줄을 넘으면 나눈다. 리뷰 요청을 받으면 24시간 안에 첫 의견을 남긴다. 변경 요청에는 이유를 한 줄 남긴다.

**GitHub 설정** (저장소를 만든 뒤): `main` 보호(PR 필수, 승인 1명, force push·삭제 금지), squash merge만 허용, 머지 후 브랜치 자동 삭제, 이 저장소의 `.github/` 템플릿·라벨 복사, CI의 `backend` · `frontend` job을 필수 status check로 등록(둘 다 통과해야 머지, `frontend`는 2026-11-30 추가).

## 3. 이슈와 라벨 [제안]

- 이슈 템플릿: Feature · Bug · Task (`.github/ISSUE_TEMPLATE/`). Feature는 요구사항 ID와 우선순위가 필수다.
- 작업 단위: 요구사항 ID 하나 또는 밀접한 몇 개. 「상세 / 수용 기준」 열을 완료 조건으로 옮긴다.
- 라벨: 종류(`feature` · `bug` · `chore`) + 영역(`area:acc` … 명세서 ID 영역 코드). 정의는 개발 저장소 `.github/labels.yml`.
- 우선순위 라벨(`priority:p1~p3`)은 지금 붙이지 않는다. 대부분 구현할 예정이라 구분이 필요 없다 (2026-11-23 팀 결정). 명세서 우선순위는 Feature 본문의 「우선순위」 칸에 그대로 적는다.
- 마일스톤은 지금 쓰지 않는다. 시연·검증 단계(기획서 12장)에서 필요해지면 그때 만든다 (2026-11-23 팀 결정).
- 담당은 이슈 assignee로 정한다. 영역(백엔드 패키지, `docs/ARCHITECTURE.md` 「4」) 단위로 나눠, 사람이 늘면 담당자가 없는 영역부터 맡는다.
- 백엔드 이슈는 개발 저장소 Issues #1~#108에 있다 (2026-11-23, CONTRACTS 4장 기준). 프론트 이슈는 데모가 `frontend/`에 올라온 뒤 만든다.

## 4. 코드 컨벤션

### 요구사항에서 나온 규칙 [확정]

| 규칙 | 근거 |
| --- | --- |
| 모든 조회·변경은 세션의 매장(`shop_id`)으로 제한한다. 다른 매장 데이터는 404 | NFR-03, 명세서 5장 |
| 권한은 API에서 검사한다. 화면 숨김은 권한 검사가 아니다 | NFR-04 |
| 비밀번호·PIN은 BCrypt 해시로만 저장한다 | NFR-02 |
| 입력은 서버에서 검증하고, 출력은 이스케이프한다 | NFR-08 |
| API 키·DB 비밀번호는 환경 변수로만 다룬다 | NFR-09 |
| 날짜 계산·야간 제한은 Asia/Seoul 기준 | NFR-12 |
| 매장이 바꾸는 값(이탈 신호 기간 상한, 귀속 기간, 일 발송 한도, 재발송 제한 기간, 보관 기간, 가상 발송 실패 비율, 카테고리별 기본 주기, PIN 잠금 기능 목록)은 코드 상수가 아니라 매장 설정(`shop`)에서 읽는다 | 명세서 5장 shop, FR-SET-03·04·06 |
| 메시지 발송 처리는 한곳에 모은다 | FR-CMP-17의 구조 조건 (전환 자체는 범위 밖, F75) |

### 구조 [제안]

- **Controller → Service → Repository.** Controller는 요청 검증(Bean Validation)·권한 검사·응답 DTO 변환만 한다. 트랜잭션은 Service에 두고, 기능 하나가 Service 메서드 하나에서 끝나게 한다.
- 규칙의 위치: 엔티티의 상태를 바꾸는 규칙(예: 예약 완료·취소·노쇼, 캠페인 상태 전이)은 엔티티 메서드에 두고, 규칙을 어기면 엔티티가 예외를 던진다. Service는 "조회 → 엔티티에 일 시키기 → 결과 반환" 흐름만 맡는다. 값만으로 결과가 정해지는 계산 규칙은 아래처럼 별도 클래스에 둔다.
- Entity를 응답으로 바로 내보내지 않고 DTO로 바꾼다. 마스킹 같은 권한별 필드 차이는 DTO 변환에서 처리한다.
- 다른 패키지(도메인)와는 아래 「도메인 연동」 방식으로만 주고받는다.
- 값만으로 결과가 정해지는 규칙(예측 계산, 상태 분류, 우선순위, 귀속, 예약 가능 시간, 광고 문구·바이트 계산)은 별도 클래스로 떼어 단위 테스트한다 (`docs/ARCHITECTURE.md` 「4」).
- Lombok: Entity에는 `@Getter`와 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`만 쓴다. `@Setter`는 쓰지 않는다(값은 엔티티 메서드로만 바꾼다). `@Data`·`@ToString`·`@EqualsAndHashCode`는 연관관계를 따라가 무한 루프나 의도치 않은 지연 로딩을 일으키므로 Entity에 쓰지 않는다. DTO는 `record`나 `@Getter`. IntelliJ에서는 annotation processing을 켠다.
- 같은 도메인 안의 연관관계는 기본 단방향 N:1, 지연 로딩. 다른 도메인의 엔티티는 객체로 매핑하지 않는다(「도메인 연동」). 목록 조회는 fetch join 등으로 N+1을 막는다 (NFR-01).
  - `@ManyToOne`·`@OneToOne`에는 `fetch = FetchType.LAZY`를 명시한다 (기본값이 즉시 로딩이다).
  - 양방향은 부모가 자식 컬렉션을 실제로 쓰는 곳에만 둔다. 외래 키를 가진 `@ManyToOne` 쪽이 주인이고, 부모의 `@OneToMany`에 `mappedBy`를 쓴다. 양쪽 값은 부모의 편의 메서드(예: `addService(...)`) 한 곳에서 함께 맞춘다.
  - `cascade`·`orphanRemoval = true`는 부모와 함께 생기고 사라지는 자식 방향에만 건다. 다른 엔티티를 향한 cascade는 두지 않는다.
  - `@ManyToMany` 대신 연결 엔티티와 `@ManyToOne` 두 개를 쓴다.
- 의존성은 생성자 주입만 쓴다 (`private final` 필드 + `@RequiredArgsConstructor`). 필드 `@Autowired`나 `new XxxService()`로 의존 객체를 만들지 않는다.
- 조회만 하는 Service 메서드는 `@Transactional(readOnly = true)`로 둔다.
- 반복문 안에서 Repository를 호출하지 않는다. ID를 모아 `findAllById()` 등으로 한 번에 조회하고 Map으로 맞춘다.
- 쿼리는 매개변수 바인딩으로만 쓴다. JPQL·네이티브 쿼리에 사용자 입력을 문자열로 이어 붙이지 않는다.
- 예외는 공통 예외 하나와 오류 code 열거형으로 던지고, 전역 예외 처리 한 곳에서 `docs/CONTRACTS.md` 「2」 모양으로 바꾼다. 예외를 잡아서 무시하지 않는다.
- 매장 설정이 아닌 고정 숫자(예: PIN 인증 유지 시간(F82로 10분), 로그인 잠금 15분)는 상수 한 곳에 모은다.
- 성급한 추상화를 만들지 않는다. 구현이 하나뿐인 인터페이스는 교체 계획이 문서에 있을 때만 둔다. 단, 「도메인 연동」의 Port는 예외로 둔다.

### 로깅 [제안]

- `System.out.println`·`printStackTrace()`를 쓰지 않고 SLF4J 로거(Lombok `@Slf4j`)를 쓴다. 값은 문자열 더하기 대신 `{}` 자리 표시자로 넘긴다 (예: `log.info("예약 완료 reservationId={}", id)`).
- 레벨: 오류는 `error`, 예상 가능한 문제는 `warn`, 주요 업무 흐름은 `info`, 개발용 상세 값은 `debug`. 반복문 안에서 `info`를 대량으로 찍지 않는다. 패키지별 레벨은 `logging.level`로 조정한다.
- 예외를 기록할 때는 예외 객체를 마지막 인자로 넘겨 원인을 남긴다 (예: `log.error("발송 실패 campaignId={}", id, e)`). 처리하지 못한 예외는 전역 예외 처리 한 곳에서 한 번만 기록한다.
- 비밀번호·PIN·세션 쿠키·고객 연락처를 로그에 남기지 않는다. 요청 DTO나 엔티티를 통째로 찍지 않는다. 개인정보 접근 기록은 로그가 아니라 `access_log`에만 남긴다 (NFR-06).

### 도메인 연동 (2026-11-23 팀 결정)

도메인은 백엔드 패키지(`docs/ARCHITECTURE.md` 「4」)다. 강사 코드 점검표의 「도메인 주도 개발」·「도메인 간 연동」 항목(D-3, I-1~4·8~10)을 따른다.

- 다른 도메인의 엔티티는 객체가 아니라 ID로 참조한다 (예: `Reservation`의 `Long customerId`). DB 외래 키는 명세서 5장대로 둔다.
- 다른 도메인의 엔티티·Repository를 import하지 않는다.
- 다른 도메인의 값이 내 로직에 필요하면, 값을 쓰는 쪽 도메인의 `port` 패키지에 인터페이스를 둔다 (예: `visit.port.VisitReferences`, `reservation.port.ReservationReferences`, `customer.port.CustomerDeletionReferences`). 이름과 메서드는 "내가 무엇이 필요한가"로 짓고, 반환 타입은 상대 도메인의 타입이 아니라 내 도메인의 record다.
- Adapter는 상대 도메인이 공개한 Service와 그 응답 DTO를 호출해 내 record로 바꾸는 것이 원칙이다. 목록용으로 여러 ID를 한 번에 조회하는 메서드를 둔다 (N+1 방지).
- **제한적 구현 예외** (2026-11-30 기준, 2026-12-01 `d973862` · 2026-12-03 `b1a3d90`에서 다시 확인. 코드는 그대로 둠): 아래 Adapter 5개는 참조 값 조회와 업무상 행 잠금을 위해 다른 도메인 테이블을 JDBC로 직접 읽는다. SQL은 조회뿐이고(일부 `SELECT … FOR UPDATE`) 다른 도메인의 데이터를 바꾸지 않는다. 다른 도메인의 상태 변경은 아래 원칙대로 공개 Service로 하고, 다른 도메인의 엔티티 · Repository는 import하지 않는다. 개발 비용과 쿼리 효율 때문에 둔 것이며, 나중에 상대 도메인의 공개 조회 Service로 바꿀 수 있다 (`docs/ARCHITECTURE.md` 「9」 「향후 개선」).
  - `account.port.JdbcStaffReservations`: 스탭의 남은 예약 (예약 · 고객 조회)
  - `prediction.port.JdbcPredictionVisits`: 예측 계산용 방문 · 시술 · 카테고리 기본 주기 (방문 · 예약 · 매장 · 시술 카테고리(`service_category`, V14) · 고객 조회)
  - `reservation.port.JdbcReservationReferences`: 시술 메뉴 · 영업시간 · 스탭 휴무 · 휴무일 (조회, 스탭 행 잠금)
  - `settings.port.JdbcDayOffReferences`: 스탭 상태와 휴무일의 확정 예약 (조회, 스탭 행 잠금. 매장 휴무면 매장 스탭 전체를 id 순으로 잠금, F92 · Keepsy #644, `docs/ARCHITECTURE.md` 「5」 「잠금 순서」 ⑨)
  - `visit.port.VisitReferencesAdapter`: 시술 메뉴 · 스탭 · 고객 상태 (조회, 고객 행 잠금). 예약 되돌리기 · 사진 삭제 · 예측 재계산은 그 도메인의 공개 Service를 부른다
- 다른 도메인의 상태를 바꿔야 하면 그 도메인이 공개한 Service 메서드를 Port로 호출한다 (예: 시술 마감 카드 저장 때 예약 완료 처리, FR-PAY-04). 시술 마감 카드는 결제·방문 생성·예약 완료를 한 트랜잭션으로 묶는다 (`docs/ARCHITECTURE.md` 「4」, 점검표 D-7의 의식적 예외).
- 화면에 보여 줄 도메인 횡단 조회(대시보드, 통합 검색, 성과 분석 등)는 조회 전용 Repository(`query` 패키지)에서 DTO Projection(JPQL `select new`)으로 필요한 컬럼만 가져온다. 메모리에서 거르거나 정렬하지 않는다.
- Projection으로 조회한 DTO로 상태를 바꾸거나 규칙을 판단하지 않는다. 상태 변경은 엔티티를 Repository로 불러와 엔티티 메서드로 한다.

### 프론트 [제안]

- TypeScript `strict`. `any`를 쓰지 않는다.
- 데이터는 모두 브라우저에서 `src/lib/api.ts`를 거쳐 가져온다. 화면 코드에서 `fetch('/api/…')`를 직접 부르지 않는다. 오류 code 처리는 그 한곳에서 한다 (`docs/ARCHITECTURE.md` 「4」 「API 호출 규칙」).
- Next.js 서버 기능(SSR, API Routes, Server Actions, 미들웨어)과 동적 경로(`[id]`)를 쓰지 않는다. 정적 빌드라 빌드가 실패한다 (`docs/ARCHITECTURE.md` 「3」).
- 권한에 따라 버튼을 숨기거나 잠긴 영역을 가리는 것은 편의일 뿐이다. 실제 검사는 서버가 한다 (NFR-04).
- API 응답 타입은 그 영역의 화면 파일이나 `src/features/<영역>/types.ts`(지금은 account · customer)에 두고, `docs/CONTRACTS.md`의 이름(camelCase 필드, enum 값)을 그대로 쓴다.
- 스타일은 Next.js 기본 CSS Modules로 시작한다.
  - 데모에서 옮긴 화면은 당분간 화면별 CSS를 문자열로 받아(`import css from './X.css?inline'`, `next.config.ts`의 turbopack 규칙) 그 화면이 떠 있는 동안에만 `<head>`에 넣는다(`useStyleSheet`). 데모 화면끼리 `.card`·`.btn` 같은 클래스 이름이 겹치고 정의가 달라 전역 CSS로 합치면 화면이 깨지기 때문이다. CSS Modules로는 각 화면 이슈에서 옮긴다 (Keepsy #119, 2026-11-24).

**라이브러리** (A14: 필요할 때 추가). 새 라이브러리는 PR 「영향 범위」에 적는다.

| 쓰는 곳 | 후보 | 언제 |
| --- | --- | --- |
| 기본 | React, Next.js, TypeScript, ESLint(Next.js 기본) | 골격부터 |
| 사용 가이드 | driver.js 1.14.0 | 쓰는 중 (탭별 사용 가이드, Keepsy #471) |
| 3D | three.js | 쓰지 않음 (요구사항에 3D 화면은 없음) |
| 성과 분석 차트 (FR-ANL-01·05) | 차트 라이브러리 하나 (예: Recharts) | 쓰지 않음. 차트는 화면에서 직접 그린다 |
| 서버 데이터 캐시·재요청 | TanStack Query | 쓰지 않음 (`api.ts` · `useLoad`로 충분) |
| 스타일 | Tailwind CSS | 쓰지 않음 |

2026-11-30 최종 구현(Keepsy `5fe21dd`)의 프론트 런타임 의존성은 next · react · react-dom · driver.js뿐이다 (`frontend/package.json`). 2026-12-03 `b1a3d90`에서도 같다.

### 이름 [제안]

- Java: 클래스 `PascalCase`, 메서드·필드 `camelCase`, 상수 `UPPER_SNAKE`, 패키지 소문자. React 컴포넌트 파일 `PascalCase.tsx`, 그 밖의 TypeScript 모듈 `camelCase.ts`.
- Entity 이름은 명세서 5장 엔티티 이름을 PascalCase로 바꾼다: `Shop`, `Staff`, `DayOff`, `Customer`, `CustomerPrediction`, `Consent`, `PreferenceTag`, `ConsultNote`, `ServiceMenu`, `ServiceCategory`, `Reservation`, `ReservationService`, `Payment`, `Visit`, `VisitService`, `VisitNote`, `MessageTemplate`, `Campaign`, `CampaignMessage`, `PredictionSnapshot`, `SearchMissLog`, `PasswordResetToken`, `VirtualMail`. `photo` · `access_log` · `campaign_target`은 엔티티 없이 JDBC로 다룬다 (구현 `d973862` 기준, 2026-12-03 `b1a3d90`에서도 같음. `ServiceCategory`는 명세서 5장 `service_category`, Keepsy #536).
  - `ReservationService`·`VisitService` Entity는 Spring의 `…Service` 클래스와 헷갈린다. Entity는 이 이름을 쓰고, 해당 업무 Service는 `ReservationAppService`처럼 다른 접미사를 쓰거나 패키지로 구분하는 것을 권장한다.
- 서비스 용어는 doc-editor 「용어」 표를 따른다: 스탭(`Staff`), 현재 근무자(`currentStaff`), 잠긴 기능(기능 키, `docs/CONTRACTS.md` 「3」).
- 시간 값에는 단위를 붙인다: `attributionDays`, `pinTimeoutMinutes`.

## 5. 환경 변수 [제안]

- 저장소에는 변수 이름과 설명만 담은 `.env.example`을 커밋한다. 실제 값 파일(`.env`, `.env.*`, 단 `.env.example`은 제외)은 `.gitignore`에 둔다.
- 값은 이슈·PR·댓글·채팅·터미널 출력에 붙이지 않는다. 확인은 "설정됨 / 미설정"까지만 한다 (NFR-09).
- CI는 비밀 값 없이 통과해야 한다.

실제 값은 저장소 루트의 `.env` 하나에 둔다. `compose.yaml`은 같은 폴더의 `.env`를 자동으로 읽고, 백엔드는 `application.yaml`의 `spring.config.import: optional:file:../.env[.properties]`로 같은 파일을 읽어 `${MYSQL_USER}`처럼 쓴다 (그래빗과 같은 방식). 그래서 DB 값을 두 번 적지 않는다.

| 변수 | 쓰는 곳 | 비고 |
| --- | --- | --- |
| `MYSQL_DATABASE` · `MYSQL_USER` · `MYSQL_PASSWORD` | 로컬 MySQL 생성 + 백엔드 DB 접속 | MySQL 공식 이미지가 읽는 이름을 백엔드도 그대로 씀 |
| `MYSQL_ROOT_PASSWORD` | 로컬 MySQL | 백엔드는 쓰지 않음 |
| `MYSQL_HOST` · `MYSQL_PORT` | 백엔드 DB 접속. `MYSQL_PORT`는 `compose.yaml`의 개발 DB 포트에도 쓰임 | 선택. 없으면 `localhost` · `3306` |
| `APP_STORAGE_DIR` · `APP_STORAGE_SIGNING_KEY` | 사진 저장소 | 비공개 디렉터리 경로와 서명 URL용 HMAC 비밀키 (결정체크리스트 F16, `docs/ARCHITECTURE.md` 「7」). 디렉터리는 저장소에 커밋하지 않는다. **키는 32바이트(UTF-8) 이상**이어야 하고, 비었거나 짧으면 백엔드가 시작하지 않는다(`APP_STORAGE_SIGNING_KEY는 32바이트 이상이어야 합니다`). `.env.example`을 복사만 하면 이 상태라 값을 채워야 한다 (Keepsy #426) |
| `MYSQL_TEST_HOST` · `_PORT` · `_DATABASE` · `_USER` · `_PASSWORD` | 백엔드 테스트(`./gradlew test` · `build`) | 선택. 기본 `127.0.0.1` · `3307` · `keepsy_test` · `keepsy_test` · `keepsy-test`(compose `mysql-test`용 임시 값). DB 이름이 `_test`로 끝나지 않거나 접속할 수 없으면 테스트가 바로 실패한다. 테스트는 사진 경로 · 서명 키를 테스트 값으로 고정한다 (`TestDatabaseGuard`). CI는 이 이름으로 서비스 컨테이너를 가리킨다 |
| `MYSQL_DEMO_HOST` · `_PORT` · `_DATABASE` · `_USER` · `_PASSWORD` | 시드 적재(`./gradlew seedDemo`) | 선택. 기본 `127.0.0.1` · `3308` · `keepsy_demo` · `keepsy_demo` · `keepsy-demo`(compose `mysql-demo`용 임시 값). DB 이름은 `_demo`로 끝나야 한다 |
| `MYSQL_TEST_PORT` · `MYSQL_DEMO_PORT` | `compose.yaml`의 테스트 · 데모 DB 포트 | 선택. 기본 `3307` · `3308` |
| `SPRING_MAIL_*` | 비밀번호 재설정 메일 | 쓰지 않음. 실제 메일 없이 가상 메일함으로 처리 (F59) |

세션 쿠키 Secure는 Spring 기본값(`false`)을 그대로 쓴다. 로컬은 http이고, HTTPS로 운영하게 되면 그때 켠다 (NFR-02·05).

이름은 `[제안]`이다. `.env.example`과 이 표가 같은 이름을 쓰고, 바뀌면 함께 고친다.

## 6. 골격 만들기와 실행 명령

### 백엔드 골격 [제안]

IntelliJ에서 새 프로젝트를 Spring Boot(Spring Initializr)로 만든다. 고를 값:

| 항목 | 값 |
| --- | --- |
| Language · Type | Java · Gradle (Groovy) — 그래빗과 같음 |
| JDK · Java | 21 |
| Packaging | Jar |
| Group · Artifact | `com.tuktaklab` · `keepsy` (기본 패키지 `com.tuktaklab.keepsy`, 개발 저장소 골격에서 정함) |
| Spring Boot | 4.2.0 (`docs/ARCHITECTURE.md` 「2」) |
| Dependencies | Spring Web, Spring Security, Spring Data JPA, Validation, MySQL Driver, Flyway Migration, Lombok |

골격은 만들어졌다(Keepsy 저장소 `backend/`). 실제 버전과 의존성은 `backend/build.gradle`이 기준이다. 최종 구현(`5fe21dd`) 기준으로 Gradle wrapper 9.9.2, 위 의존성에 더해 Apache Commons CSV 1.14.1(CSV 일괄 등록, F50), Spotless 8.11.0 + google-java-format(F18)을 쓴다 (2026-12-03 `b1a3d90`에서도 같음). 메일(F59 가상 메일함)과 사진 저장소 SDK(F16 로컬 디렉터리)는 쓰지 않는다.

### 프론트 골격 [제안]

만들어졌다(Keepsy 저장소 `frontend/`, 버전은 `docs/ARCHITECTURE.md` 「2」와 `frontend/package.json`). TypeScript · ESLint · App Router · `src/` 디렉터리를 켜고, Tailwind는 끈다(4절). `next.config`에 정적 빌드(`output: 'export'`), 이미지 최적화 끄기(`images.unoptimized`), 개발 모드에서만 `/api/**`를 8080으로 넘기는 설정을 넣는다 (`docs/ARCHITECTURE.md` 「3」).

### 실행 명령

실제로 돌려 보고 확인된 명령만 "확인됨"으로 적고, 확인한 날짜와 근거(직접 실행 또는 Keepsy PR 보고)를 함께 적는다. "확인 전"은 아직 돌려 보지 않은 명령이다.

| 할 일 | 명령 | 상태 |
| --- | --- | --- |
| 개발 DB 띄우기 (3306) | `docker compose up -d` (저장소 루트에서, `.env` 필요) | 확인됨 (2026-11-23, MySQL 8.4) |
| 테스트 DB 띄우기 (3307, 데이터는 메모리) | `docker compose --profile test up -d --wait mysql-test` (저장소 루트에서) | 확인됨 (2026-11-25, Keepsy #355) |
| 데모 DB 띄우기 (3308) | `docker compose --profile demo up -d --wait mysql-demo` (저장소 루트에서) | 확인됨 (2026-11-25, Keepsy #380) |
| 백엔드 실행 | `./gradlew bootRun` (`backend/`에서, `127.0.0.1:8080`) | 확인됨 (2026-11-23, Git Bash. 127.0.0.1 바인딩은 Keepsy #355) |
| 백엔드를 데모 DB로 실행 | `MYSQL_PORT=3308 MYSQL_DATABASE=keepsy_demo MYSQL_USER=keepsy_demo MYSQL_PASSWORD=keepsy-demo ./gradlew bootRun` (`backend/`에서, 로컬 시연 컨테이너용 임시 값) | 확인됨 (2026-11-25 Keepsy #380, 2026-11-26 최종 점검에서 다시 실행) |
| 백엔드 테스트 · 빌드 | `./gradlew test` · `./gradlew build` (`backend/`에서). 테스트 DB(3307)가 떠 있어야 하고 개발 DB는 쓰지 않는다. `seed` 태그 테스트는 빠진다 | 확인됨 (2026-11-26 최종 점검에서 `./gradlew clean build`, 테스트 660개 통과. CI `backend` job에서도 통과). 2026-11-30 `./gradlew clean build` 테스트 696개 통과(Spotless 포함, #531 브랜치 `a473d83` = main `5fe21dd`). 2026-12-01 main `d973862`에서 `./gradlew clean build` 테스트 714개 통과, 실패 0(Spotless 포함). 최종: 2026-12-03 `c4644d8`에서 `./gradlew clean build` 테스트 745개 통과, 실패 · 건너뜀 0(Spotless 포함). 그 뒤 `b1a3d90`까지 백엔드 변경 없음, main CI `b1a3d90` 성공 |
| 백엔드 포매팅 | `./gradlew spotlessApply` (`backend/`에서, 커밋 전). 검사(`spotlessCheck`)는 `./gradlew build`에 포함 | 확인됨 (2026-11-23, Git Bash, Keepsy #150) |
| 프론트 개발 서버 · 빌드 | `npm run dev` · `npm run build` (`frontend/`에서, Node 24) | 확인됨 (2026-11-24, Keepsy #119. `dev`는 `127.0.0.1:3000`에서 열리고 `/api/**`를 8080으로 넘김, `build`는 `out/`에 정적 파일을 만듦. 2026-11-26 깨끗한 checkout에서 `build` 다시 통과. 2026-11-30 `build` 통과, 정적 페이지 29개. 2026-12-01 `d973862`에서 `npm ci` 뒤 `build` 통과, 정적 페이지 29개. 최종: 2026-12-03 `13a00f1`(머지 결과 `b1a3d90`과 트리가 같음)에서 `npm ci` 뒤 `build` 통과) |
| 프론트 린트 | `npm run lint` (`frontend/`에서) | 통과 (2026-11-26, 깨끗한 checkout에서 오류 0, 경고만). 2026-11-30 오류 0, 소스 경고 20(`<img>` 사용 등. 로컬에 남은 `dist/` 경고는 아래 「로컬 산출물 문제」). 2026-12-01 `d973862` 오류 0, 경고 20(모두 `@next/next/no-img-element`). 최종: 2026-12-03 `13a00f1` 오류 0, 경고 20(`@next/next/no-img-element` 16 · `@next/next/no-page-custom-font` 4) |
| 프론트 단위 테스트 | `npm test` (`frontend/`에서, `node --test`로 `src/**/*.test.ts`) | 확인됨 (2026-11-26, 143개 통과). 2026-11-30 201개 통과. 2026-12-01 `d973862` 212개 통과. 최종: 2026-12-03 `13a00f1` 255개 통과 |
| 프론트 타입 검사 | `npm run typecheck` (`frontend/`에서). `build` 또는 `dev`를 한 번 돌린 뒤에 실행한다 | 확인됨 (2026-11-26, `build` 뒤 통과. 새로 받은 checkout에서 먼저 돌리면 생성 파일 `next-env.d.ts`가 없어 이미지 모듈 오류로 실패). 2026-11-30 `build` 뒤 통과. 2026-12-01 `d973862` `build` 뒤 통과. 최종: 2026-12-03 `13a00f1` `build` 뒤 통과 |
| 시드 데이터 적재 (C17) | 데모 DB를 띄운 뒤 `backend/`에서 `./gradlew seedDemo -Pseed.scale=perf -Pseed.until=<시연일>`. 규모 `small` · `demo` · `perf`(기본 `demo`), 기준일 `-Pseed.until`(기본 오늘), 고정 난수 `-Pseed.random=…`(기본 20261211), 다시 만들기 `-Pseed.recreate=true`(데모 매장 행만 지움). DB 이름이 `_demo`로 끝나지 않으면 거부 | 확인됨 (2026-11-25, Keepsy #380. perf 규모 약 12분 25초) |
| 최종 발표 DB 공유 덤프 복원 (예비 시연 노트북, `seed.until=2026-12-10`) | 아래 「최종 발표 DB 공유 덤프 복원」 | 확인됨 (2026-12-04, Windows 11 · PowerShell 5.1. 임시 DB에 만들기 · 복원 · 건수 · Flyway · 지우기. 백엔드 기동은 같은 덤프로 복원한 리허설 DB로 확인) |
| 팀 공유 덤프 복원 (이전, 테스트용, `seed.until=2026-12-11`) | 아래 「팀 공유 덤프 복원 (2026-11-26 기록)」 | 확인됨 (2026-11-26, Windows 11 · PowerShell, Keepsy #426) |
| 리허설용 DB에 시드 적재 | 아래 「리허설용 DB」 | 확인 전 |
| 다른 이름의 데모 DB에 시드 적재 | 빈 DB를 만든 뒤 `backend/`에서 `MYSQL_DEMO_DATABASE=<이름>_demo ./gradlew seedDemo -Pseed.scale=perf -Pseed.random=20261211 -Pseed.until=2026-12-10` | 확인됨 (2026-12-03, `keepsy_final_demo`에 V1~V18 적용 + perf 시드, 1,206초. 아래 「최종 발표 DB」) |
| 백엔드를 리허설 DB · 별도 사진 폴더로 실행 | `MYSQL_PORT=3308 MYSQL_DATABASE=keepsy_rehearsal_demo MYSQL_USER=keepsy_demo MYSQL_PASSWORD=keepsy-demo APP_STORAGE_DIR=<리허설용 사진 폴더> ./gradlew bootRun` (`backend/`에서) | 확인됨 (2026-12-03, 최종 회귀 검증 · 평상시 실행) |

로컬에서 여는 순서: ① 개발 DB 띄우기 → ② 백엔드 실행(8080) → ③ 프론트 개발 서버 실행(3000) → 브라우저에서 `http://127.0.0.1:3000`. 시연은 ①을 데모 DB로, ②를 「백엔드를 데모 DB로 실행」으로 바꾼다.

**최종 발표 DB (2026-12-03, 시연 노트북)**: 최종 발표 기준 DB는 `keepsy_final_demo`다. 같은 데모 컨테이너의 빈 DB에 최신 백엔드로 V1~V18을 적용하고 perf · `seed.random=20261211` · `seed.until=2026-12-10` 시드를 넣은 뒤(위 표), 화면과 같은 API로 두 스탭이 함께 시술한 예약 3건을 마감했다(공동 시술 매출 시연용, SQL로 직접 고치지 않음). 시드 결과는 아래 `keepsy_demo`(같은 시드 조건, V16)와 고객 · 예약 · 방문 · 시술 · 결제 · 결제 합계 · 예측 · 캠페인 · 메시지 건수가 같다. 다른 점은 `access_log`(원본은 화면 사용 기록 2,073행, 새 DB 0행)와 새 칼럼(`visit_service.price` · `customer.birth_date`가 모두 채워짐)이다.

- `keepsy_final_demo`는 쓰지 않고 백엔드도 붙이지 않는다. 평상시 · 리허설은 그 덤프를 복원한 `keepsy_rehearsal_demo`로 띄운다(위 표). 복원 뒤 27개 테이블의 `CHECKSUM TABLE` 값이 같음을 확인했다.
- 백업은 `mysqldump --single-transaction --routines --triggers`(DB 이름 없이)와 SHA-256, 테이블 `CHECKSUM` 값을 함께 둔다. 덤프와 복원 명령은 시연 노트북의 백업 폴더에 두고 저장소에는 넣지 않는다. 복원 전에는 백엔드를 끄고 대상 DB 이름을 두 번 확인한다.
- 사진은 DB 덤프에 들어가지 않는다. 사진을 올린 뒤에는 그 DB용 `APP_STORAGE_DIR` 폴더를 함께 백업한다. 사진이 있는 상태의 백업 · 복원은 확인하지 않았다(2026-12-03 사진 0장).
- 이전 DB `keepsy_demo`(V16) · `keepsy_midterm_demo` · `keepsy_sandbox_demo`는 덤프로 백업하고 그대로 둔다(백업 전후 `CHECKSUM` 같음).

**최종 발표 DB 공유 덤프 복원 (확인됨 2026-12-04, 예비 시연 노트북)**: 발표 당일 예비 노트북에서도 같은 데이터로 시연할 수 있게 `keepsy_final_demo` 덤프를 팀에 공유한다. 팀원 노트북에서는 기존 `keepsy_demo`를 덮어쓰지 않도록 새 DB `keepsy_final_demo`에 복원하고, 그 DB에 바로 백엔드를 붙여 시연한다(시연 노트북의 `keepsy_final_demo`는 백엔드를 붙이지 않는 기준 DB라는 점이 다르다). 팀원이 Claude Code에 붙여 넣는 단계별 지시(`RESTORE-PROMPT.md`)를 덤프와 함께 zip으로 준다.

- 파일: `keepsy-final-demo-team.sql`(SHA-256 `295da98e…3f620`, 2026-12-03 발표 DB 덤프와 같은 파일), `keepsy-final-demo-team.sql.sha256`, `RESTORE-PROMPT.md`. **저장소 밖 폴더**에 푼다.
- 필요: Keepsy main `b1a3d90` 이후(덤프가 Flyway V18까지라 옛 코드로 띄우면 검증이 실패한다. `3a82878` 이후 코드로 띄우면 V19 `payment.request_key`가 자동으로 적용된다, `docs/ARCHITECTURE.md` 「5」 「V7 이후 migration」), Docker Desktop, Java 21, Node 24, `.env`의 `APP_STORAGE_DIR` · `APP_STORAGE_SIGNING_KEY`(5장).
- 덤프에는 DB 이름(`CREATE DATABASE` · `USE`)이 없어 DB를 먼저 만든다. 아래 명령은 Windows PowerShell 5.1에서 그대로 돌려 확인했다. PowerShell 5.1은 인자 안쪽의 큰따옴표를 지우므로 `sh -c "…"` 안에 큰따옴표를 넣지 않는다. Git Bash에서는 컨테이너 경로가 바뀌지 않게 `MSYS_NO_PATHCONV=1`을 붙인다.

```bash
# 저장소 루트에서
docker compose --profile demo up -d --wait mysql-demo
docker exec keepsy-mysql-demo mysql -uroot -pkeepsy-demo-root -N -e "SELECT COUNT(*) FROM information_schema.schemata WHERE schema_name='keepsy_final_demo'"   # 0이어야 진행
docker exec keepsy-mysql-demo mysql -uroot -pkeepsy-demo-root -e "CREATE DATABASE keepsy_final_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; GRANT ALL ON keepsy_final_demo.* TO 'keepsy_demo'@'%';"
docker cp <공유 폴더>/keepsy-final-demo-team.sql keepsy-mysql-demo:/tmp/keepsy-final-demo-team.sql
docker exec keepsy-mysql-demo sh -c "mysql -uroot -pkeepsy-demo-root keepsy_final_demo < /tmp/keepsy-final-demo-team.sql"
docker exec keepsy-mysql-demo rm /tmp/keepsy-final-demo-team.sql
# backend/에서
MYSQL_PORT=3308 MYSQL_DATABASE=keepsy_final_demo MYSQL_USER=keepsy_demo MYSQL_PASSWORD=keepsy-demo APP_STORAGE_DIR=<이 DB용 사진 폴더> ./gradlew bootRun
```

복원 뒤 값 (2026-12-04, 임시 DB에 복원해 확인):

| 항목 | 값 | 항목 | 값 |
| --- | ---: | --- | ---: |
| customer | 3,001 | campaign | 74 |
| reservation | 20,433 | campaign_message | 10,568 |
| visit | 19,049 | staff | 5 |
| visit_service | 19,187 | photo · access_log | 0 · 0 |
| payment | 19,184 | 취소 안 된 결제 합계 | 1,361,125,000원 |

- `flyway_schema_history`는 18행, 모두 `success=1`, 마지막 version 18. 백엔드 로그에 `Successfully validated 18 migrations`와 `No migration necessary`가 나온다.
- 복원 직후 12월 매출은 10,720,000원(혼자 담당 10,520,000원 + 공동 시술 200,000원)이고 12/10 확정 예약은 21건이다. 시연에서 마감 · 결제하면 바뀐다.
- 처음 상태로 되돌리기: 백엔드를 멈추고 대상 DB 이름을 확인한 뒤 `DROP DATABASE keepsy_final_demo;` → 위 만들기 · 복원을 다시 한다(복원 4초 안팎). 시연 중 사진을 올렸다면 그 사진 폴더도 비운다. `docker compose down -v`는 쓰지 않는다.
- 확인한 범위: 임시 DB에서 만들기 · 복원 · 건수 · Flyway · 지우기를 PowerShell 5.1로 실행했다. 백엔드 기동은 같은 덤프로 복원한 `keepsy_rehearsal_demo`로 확인했다. Git Bash · macOS에서는 이 명령을 그대로 돌려 보지 않았다.

**발표용 데모 DB (2026-12-01까지의 기록)**: 발표용 `keepsy_demo`는 시연 노트북에서 perf · `seed.random=20261211` · `seed.until=2026-12-10`(발표일) 시드로 만들었다. 12/10 확정 예약 21건 · 취소 1건이다. 다시 만들거나 덮어쓰지 않는다. 데이터를 바꾸는 확인은 같은 컨테이너의 복사 DB에서 한다. 2026-11-30 최종 검증은 원본을 `mysqldump --single-transaction`으로 `keepsy_verify_demo`에 복사하고, 사진 경로를 따로 둔 백엔드로 Flyway 검증 · 화면 · API를 확인한 뒤 복사 DB를 지웠다. 검증 전후 원본의 행 수는 같았다. 2026-12-01에는 원본을 덤프로 백업한 뒤 V14(`service_category`)를 적용했다. 행 수와 집계는 그대로이고 `flyway_schema_history`가 1행, `service_category`가 5행(데모 매장의 기본 카테고리) 늘었다. 12/2 발표용 `keepsy_midterm_demo`는 V13 백업에서 복원한 DB이고 백엔드를 띄울 때 V14가 자동으로 적용된다. 아래 2026-11-26 팀 공유 덤프는 이전 팀원 로컬 테스트용 기록이다.

**팀 공유 덤프 복원 (2026-11-26 기록, 확인됨, Keepsy #426)**: 2026-12-04부터 팀 공유는 위 「최종 발표 DB 공유 덤프 복원」을 쓴다. 이 절은 이전 덤프(V12)의 기록이다. 팀이 공유한 덤프(`keepsy-demo-team.sql`, perf · `seed.random=20261211` · `seed.until=2026-12-11`)를 데모 DB에 복원한다. 시드를 다시 만들지 않으므로 `seedDemo`를 `keepsy_demo`에 실행하지 않는다.

- 사전 준비: Docker Desktop(Windows는 WSL2도 필요하고 설치 뒤 재부팅), Java 21, Node 24. 공유 zip은 **저장소 밖 폴더**에 푼다(저장소 안에 두면 untracked 파일로 잡혀 커밋될 수 있다). `.env`의 `APP_STORAGE_DIR`(저장소 밖 폴더) · `APP_STORAGE_SIGNING_KEY`(32바이트 이상, 5장)를 채운다.
- 체크섬: `keepsy-demo-team.sql`의 SHA-256이 `keepsy-demo-team.sql.sha256`과 같아야 한다. 다르면 복원하지 않는다 (PowerShell `Get-FileHash … -Algorithm SHA256`, Git Bash `sha256sum`).
- 데모 DB(`keepsy_demo`)에 이미 테이블이 있으면 덮어쓰지 말고 먼저 백업 여부를 정한다. PowerShell은 `<` 입력 리다이렉션이 안 되므로 파일을 컨테이너에 넣고 컨테이너 안에서 복원한다.

```bash
# 저장소 루트에서
docker compose --profile demo up -d --wait mysql-demo
docker exec keepsy-mysql-demo mysql -uroot -pkeepsy-demo-root -N -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='keepsy_demo'"   # 0이어야 복원
docker cp <공유 폴더>/keepsy-demo-team.sql keepsy-mysql-demo:/tmp/keepsy-demo-team.sql
docker exec keepsy-mysql-demo sh -c "mysql -uroot -pkeepsy-demo-root keepsy_demo < /tmp/keepsy-demo-team.sql"
docker exec keepsy-mysql-demo rm /tmp/keepsy-demo-team.sql
```

복원 뒤 건수 (이 체크섬의 파일 기준: SHA-256 `58934852…a403b2`, 덤프 2026-11-26 14:23:40). 경고 표시를 켜고 별도 DB에 한 번 더 복원해 오류 없이 26개 테이블이 모두 들어오는 것을 확인한 값이다(경고는 `int(11)` 표기 사용 중단 안내 1681뿐). 덤프가 바뀌면 이 표를 새 체크섬 기준으로 다시 적는다.

| 표 | 건수 | 표 | 건수 |
| --- | ---: | --- | ---: |
| customer | 3,000 | campaign_message | 10,305 |
| visit | 19,061 | prediction_snapshot | 17,197 |
| reservation | 20,445 | customer_prediction | 3,716 |
| payment | 19,197 | staff | 5 |
| campaign | 73 | photo | 0 |

- `flyway_schema_history`는 12행, 모두 `success=1`, 마지막 version 12. `version`은 문자열이라 `MAX(version)` 대신 `installed_rank`로 정렬해 본다.
- 덤프는 V12 기준이다. 최신 백엔드(V13 이후)를 이 DB로 실행하면 Flyway가 그 뒤 migration을 적용한다. V13(`shop.industries`) 뒤에는 `flyway_schema_history`가 13행이고, 데모 매장의 `industries`는 5개 모두다 (F72). 덤프 복사본(별도 DB)에서 확인했다 (2026-11-27). V14부터는 `shop.industries`와 카테고리 기본 주기 칼럼이 없어지고 `service_category`로 옮겨진다 (`docs/ARCHITECTURE.md` 「5」 「V7 이후 migration」). V15~V19도 같은 방식으로 적용된다(V19는 Keepsy `3a82878` 이후 코드). 2026-12-03 V16 데모 DB 덤프를 일회용 컨테이너에 복원해 V17 · V18 적용과 `ddl-auto: validate` 기동을 확인했다(전후 업무 데이터 건수 · `birth_year` 합 같음, `birth_date` · `price`는 모두 NULL). 위 건수 표는 V12 복원 직후 값이다.
- photo 0은 정상이다. 시드 생성기는 사진 행을 만들지 않는다(`PHOTO`는 동의 항목 이름으로만 나온다).
- `access_log`는 덤프에 39행이 들어 있고, 백엔드로 화면 · API를 쓰면 늘어난다. 처음 상태가 필요하면 백엔드를 멈추고 `keepsy_demo`만 지운 뒤(`DROP DATABASE` → `CREATE DATABASE … utf8mb4_0900_ai_ci` → `GRANT ALL ON keepsy_demo.* TO 'keepsy_demo'@'%'`) 다시 복원한다. 볼륨을 지우는 `docker compose down -v`는 쓰지 않는다.

데모 매장 로그인은 `demo@example.com` / `keepsy-demo-1234`, 근무자 PIN은 아래와 같다 (모의 데이터, 2026-11-26 근무자 전환 API로 확인).

| PIN | 스탭 |
| --- | --- |
| 1111 | 원장 (잠긴 기능 · 원장 PIN) |
| 2222 | 네일 디자이너 |
| 3333 | 속눈썹 디자이너 |
| 4444 | 왁싱 디자이너 |
| 5555 | 반영구 디자이너 |

시드 데이터는 기준일(`seed.until`)까지의 방문이 들어 있어, 그 전에 열면 「미래」 방문이 보이고 대시보드의 「오늘」은 실제 날짜를 쓴다. 이전 팀 공유 덤프(2026-11-26)는 2026-12-11 기준이고 12/11 확정 예약은 21건이다. 최종 발표 DB와 그 공유 덤프(2026-12-04)는 2026-12-10(발표일) 기준이고 12/10 확정 예약은 21건이다.

**리허설용 DB (확인 전)**: 발표용 데모 DB(2026-12-03부터 `keepsy_final_demo`, 그 전 `keepsy_demo`)는 그대로 두고, 리허설 날짜에 맞춘 시드는 같은 컨테이너의 다른 DB에 넣는다. 2026-12-03부터 `keepsy_rehearsal_demo`는 발표 DB 덤프를 복원한 평상시용 DB로 쓰고 있으므로, 리허설 날짜 시드는 아래 이름 대신 `_demo`로 끝나는 다른 이름을 쓴다. `seedDemo`는 `MYSQL_DEMO_DATABASE`로 DB를 바꿀 수 있다(5장). 데모 컨테이너는 이름이 고정이라 하나 더 띄울 수 없다.

```bash
# 한 번만: 리허설 DB 만들기 (root 값은 compose.yaml에 적힌 로컬 임시 값)
docker exec keepsy-mysql-demo mysql -uroot -pkeepsy-demo-root -e "CREATE DATABASE keepsy_rehearsal_demo; GRANT ALL ON keepsy_rehearsal_demo.* TO 'keepsy_demo'@'%';"
# backend/에서: 리허설 날짜로 시드 (날짜를 바꿔 다시 만들 때는 -Pseed.recreate=true)
MYSQL_DEMO_DATABASE=keepsy_rehearsal_demo ./gradlew seedDemo -Pseed.scale=perf -Pseed.until=<리허설일>
# 리허설용으로 실행
MYSQL_PORT=3308 MYSQL_DATABASE=keepsy_rehearsal_demo MYSQL_USER=keepsy_demo MYSQL_PASSWORD=keepsy-demo ./gradlew bootRun
```

**로컬 산출물 문제**: CI는 매번 새로 받아 돌리므로 아래는 로컬에서만 생긴다.

- Keepsy #393(화면을 `(shop)` 그룹으로 옮김) 전에 `npm run dev`를 돌린 적이 있으면, 남은 `frontend/.next/` 타입 파일 때문에 `npm run build` · `typecheck`가 옛 경로를 찾다 실패한다. `frontend/.next/`를 지운다(다시 생성되는 캐시).
- 데모 시절 Vite 빌드 결과 `frontend/dist/`가 남아 있으면 `npm run lint`가 그 파일까지 읽어 경고가 수백 개 나온다. gitignore 대상이라 지워도 된다.
- `npm run typecheck`는 `build` 또는 `dev` 뒤에 돌린다(위 표).

이 저장소의 문서 검사는 지금 쓸 수 있다.

```bash
node scripts/check-docs.mjs    # 필수 파일 · 상대 링크 · 표 열 수 · 요구사항 ID (Node 18+)
```

YAML 형식까지 보려면 `yaml` 패키지가 필요하다. CI(`.github/workflows/docs-check.yml`)는 설치해서 함께 검사하고, 로컬에서 패키지가 없으면 YAML 검사만 건너뛰고 알려 준다.

## 7. 테스트·검증 전략

| 검증 | 방법 | 상태 |
| --- | --- | --- |
| MVP 수용 테스트 | 기획서 7장 시나리오 여섯 개를 그대로 수용 테스트 기준으로 쓴다 | [확정] 기획서 7장 |
| 요구사항별 완료 | 명세서 「상세 / 수용 기준」 열의 조건마다 성공·실패 경로 확인 | [제안] |
| 지표 계산 검증 | 답을 미리 아는 시드 데이터로 측정 지표(예측 정확도, 주기 내 재방문율, 재예약 전환율, 대조군 비교)가 정확히 계산되는지 확인. 결과는 "모의 데이터로 생성한 결과값"으로 밝힌다. 데모 시드에서 잰 예측 정확도와 그 해석은 `docs/ARCHITECTURE.md` 「9」 「알려진 한계와 미구현」 | [확정] 기획서 4·12장, E9 |
| 성능 구조 점검 | 페이징, `EXPLAIN` 인덱스 사용, N+1 없음, 진행 상태 표시 | [확정] NFR-01, C17 |
| 시드 데이터 | 매장 1곳·스탭 5명(네일 2·속눈썹 1·왁싱 1·반영구 1)·고객 3천 명·3년 치 방문 약 1.9만 건. 구성은 C17 표가 기준. 예약 경로 분포, 고객 없는 방문, 대조군 캠페인을 포함 | [확정] C17, 기획서 12장 |
| 단위 테스트 우선 대상 | 예측 계산(FR-PRD-01, 방문 1·2·3회 이상, 주기 계산 제외, 종료 신호), 상태 분류(FR-PRD-04), 우선순위(FR-PRD-09), 귀속과 승계(FR-ANL-03, FR-VIS-04), 예약 가능 시간(FR-RSV-04), 광고 문구·바이트 계산(FR-CMP-04·05), 야간 제한(FR-CMP-07), 기능별 공용/PIN 검사(명세서 2장) | [확정] 구현 (NextVisitCalculatorTest · PredictionStatusClassifierTest · ManagementPriorityTest · AttributionTest · AvailableTimesTest · MessageComposerTest · NightSendPolicyTest · FeatureGuardTest) |
| 백엔드 테스트 도구 | JUnit 5 + Spring Boot Test. DB가 필요한 테스트는 실제 MySQL 8로 돌린다. 내장 DB는 쓰지 않는다 (그래빗과 같음). 로컬은 개발 DB와 나눈 테스트 전용 DB(compose `mysql-test`, 3307)를 쓰고, `TestDatabaseGuard`가 DB 이름(`_test`)과 접속을 먼저 확인하며 사진 경로를 테스트 값으로 고정한다. 시드 생성(`seed` 태그)은 기본 `test`에서 빠진다 (Keepsy #355 · #380) | [확정] 구현 |
| 프론트 검증 | `npm run lint` · `npm test`(화면 계산 규칙 단위 테스트, `node --test`) · `npm run build`(타입 검사·정적 빌드 포함). `npm run typecheck`는 따로 돌릴 수 있다(6장 순서 주의). 화면 흐름 E2E 자동화는 없다 (`docs/ARCHITECTURE.md` 「9」) | [확정] 구현 |
| CI (개발 저장소) | `.github/workflows/ci.yml`: PR과 `main` push마다 `backend` job은 MySQL 8.4 서비스 컨테이너로 `./gradlew build`(테스트 · Spotless 포함), `frontend` job은 `npm ci` · `npm run lint` · `npm test` · `npm run build` | [확정] 구현 (main `b1a3d90` 성공, 이전 `d973862` · `5fe21dd`) |
| 최종 검증 (2026-11-30) | 기준 Keepsy `5fe21dd`. 직접 실행한 빌드 · 테스트는 6장 표, 실제 브라우저 · API 수동 검증과 미검증 항목은 [docs/reviews/final-release-audit-2026-11-30.md](./reviews/final-release-audit-2026-11-30.md) | 기록 |
| 최종 재검증 (2026-12-01) | 기준 Keepsy `d973862`. V14 이관 전후 대조, 발표용 DB 적용 · 중간발표 리허설, 권한 · 최근 변경 검증과 미검증 항목은 [docs/reviews/final-release-audit-2026-12-01.md](./reviews/final-release-audit-2026-12-01.md) | 기록 |
| 최종 검증 · 코드 동결 (2026-12-03) | 기준 Keepsy `b1a3d90`(동결). V16 → V18 업그레이드(복사본) · 신규 V1~V18과 시드, 최종 발표 DB 구성 · 백업 · 복원, 결함 수정(#681~#685) 회귀, 미검증 항목은 [docs/reviews/final-release-audit-2026-12-03.md](./reviews/final-release-audit-2026-12-03.md) | 기록 |

법 관련 기능(동의, 광고 표기, 재확인, 파기, 접근 기록)의 테스트는 팀이 정한 규칙(D 묶음)대로 동작하는지 확인하는 것이다. 상업 운영이 아니라 법 조문 원문 대조는 하지 않는다 (결정체크리스트 「법 조문 확인 범위」).
