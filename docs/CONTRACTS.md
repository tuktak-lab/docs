# 공통 계약 (API · 오류 · 값)

> 작성일: 2026-11-23 · 상태: 초안 · 기준 문서: [요구사항 명세서](../요구사항명세서.md), [결정 체크리스트](../결정체크리스트.md)
> 프론트(TypeScript)와 백엔드(Spring)가 함께 지켜야 하는 약속을 모은다. **[확정]** 기준 문서에 근거 있음 (기준 문서가 스스로 "제안"으로 적은 것은 제외) · **[제안]** 팀 확인 전 초안 · **[검토 필요]** 정해야 하는데 근거 없음.
> 2 · 3 · 4 · 6절은 2026-11-30 최종 구현(Keepsy `5fe21dd`)과 대조해 `[확정]`으로 바꿨다. 엔드포인트 · 기능 키 · 오류 code · enum · 페이지 형식은 전수 대조했고, 6절 필드는 영역별 주요 API를 대조했다. 2026-12-01 최종 구현(Keepsy `d973862`)과 다시 대조해 그사이 바뀐 엔드포인트(시술 카테고리 · 스탭 삭제 · PIN 연장)와 필드(F81~F88)를 반영했다. 요청·응답 필드는 6절 영역별 소절에 있고, 바꿀 때는 5절 절차를 따른다.

## 1. 확정된 API 규칙 [확정]

요구사항이 API 동작을 직접 정한 것들이다. 바꾸려면 결정체크리스트를 거쳐야 한다.

| 규칙 | 근거 |
| --- | --- |
| 권한은 화면이 아니라 API에서 검사한다. 현재 근무자, PIN 인증 스탭과 만료 시각은 서버 세션에 둔다 | NFR-04 |
| 기능별 공용/PIN 설정을 바꾸면 즉시 서버 권한 검사에 반영된다 | FR-ACC-05 |
| 다른 매장 ID로 요청하면 404 | NFR-03 |
| 연락처 마스킹(`010-****-1234`)은 서버 응답 단계에서 적용한다 | NFR-04, A4 |
| 모든 입력은 서버에서 검증하고, 사용자 입력을 출력할 때 이스케이프한다 | NFR-08 |
| 목록 API는 페이징한다. 고객 목록은 서버 기본 20건이고 화면은 7건(`size=7`)으로 부른다 (F86). 기간 조회는 기간을 최대 7일로 제한하고 페이징하지 않는다. 스탭 · 시술 메뉴 목록은 페이징하지 않고, 휴무일 조회는 최대 31일로 제한하고 페이징하지 않는다 | NFR-01, FR-CUS-02, C13, F13, F22 |
| 매장 로그인 5회 연속 실패 시 15분 잠금. PIN은 매장 단위로 실패가 5회 쌓이면(연속 여부와 관계없이, 성공해도 되돌리지 않음) 5분 차단 | FR-ACC-02·08, C1·C22, F60 |
| PIN 인증은 인증 · [연장]한 때부터 10분이 지나거나 [잠금] 시 해제. 잠긴 기능을 써도 늘어나지 않는다 (F82, 이전: 5분 무입력 시 해제) | FR-ACC-08, C23, F82 |
| 예약 저장 시 서버가 겹침을 다시 검사하고, 동시에 같은 시간을 잡으면 하나만 저장한다 | FR-RSV-04, C7 |
| 검토자·검토 시각이 없는 발송 요청은 서버가 거부한다 | FR-CMP-06 |
| 같은 캠페인은 중복 발송되지 않는다 | FR-CMP-08 |
| 예약 발송은 발송 시점에 수신 동의·대상 제외 조건·일 발송 한도를 다시 검사한다 | FR-CMP-09 |
| 광고 표기는 서버가 붙이고, 사용자가 지우거나 바꿀 수 없다 | FR-CMP-04, D5 |
| 사진은 인증된 사용자에게 짧은 만료의 서명 URL로만 준다 | NFR-07 |
| 개인정보 조회·수정·삭제·다운로드는 접근 로그에 남긴다. 고객 목록 · 검색(`GET /api/customers` · `GET /api/search/customers`)은 **실제로 돌려준 페이지의 고객**마다 조회 한 줄씩 남긴다(조건에 맞는 전체가 아님, 결과가 없으면 남기지 않음). 대시보드의 전체 고객 수도 `GET /api/customers?page=0&size=1`의 `totalElements`로 읽으므로 첫 고객 1명의 조회가 남는다. 대상은 유형과 ID만 남기고 이름 · 번호 · 검색어는 남기지 않는다 | NFR-06, D2 |
| 세션 쿠키는 HttpOnly·SameSite(lax), CSRF 보호. Secure는 로컬 http 시연이라 끄고, 실제 운영 때 켠다 (수용한 한계, ARCHITECTURE 9장) | NFR-02 |
| 날짜 계산·야간 제한은 Asia/Seoul 기준 | NFR-12 |

## 2. 오류 응답 [확정] (2026-11-30, 구현 `5fe21dd`의 `ErrorCode` · `GlobalExceptionHandler` · `SecurityConfig`와 대조. 2026-12-03 `b1a3d90`과 다시 대조)

모양은 하나로 통일한다. `code`는 소문자 snake이고 화면은 `code`로 분기한다. `message`는 사용자에게 보여줄 한국어 문장이다. `details`는 필요할 때만 넣는다 (예: 스탭 삭제를 막는 예약 목록).

```json
{ "error": { "code": "pin_required", "message": "PIN을 입력해 주세요" } }
```

같은 상황은 모든 API에서 같은 code를 쓴다. 새 code는 이 표에 먼저 추가한다.

| 상황 | code | HTTP | 근거 |
| --- | --- | --- | --- |
| 매장 로그인 안 됨, 세션 만료 | `unauthorized` | 401 | FR-ACC-02 |
| 매장 계정 이메일·비밀번호 틀림 (어느 쪽이 틀렸는지 말하지 않음) | `login_failed` | 401 | FR-ACC-02 |
| 로그인 실패 잠금 중 (원장 PIN 재설정의 비밀번호 확인도 막힘) | `login_locked` | 429 | FR-ACC-02·09, C1, F11 |
| 현재 근무자 없음 | `worker_required` | 403 | FR-ACC-10 |
| PIN 틀림, "잠긴 기능 사용 허용"이 꺼진 스탭, 삭제한 스탭 | `pin_invalid` | 400 | FR-ACC-04·08 |
| PIN 입력 차단 중 | `pin_locked` | 429 | FR-ACC-08, C22 |
| 원장 PIN 재설정에서 매장 계정 비밀번호 확인 실패 (로그인 세션은 유지) | `password_mismatch` | 400 | FR-ACC-09, F11 |
| 잠긴 기능인데 PIN 인증이 없거나 만료됨 | `pin_required` | 403 | FR-ACC-08, NFR-04 |
| 원장 PIN이 필요한 기능 (예약 제한 고객 예약 포함, `message`에 제한 사유. 고객 없는 예약을 제한 고객과 **연결**할 때는 안내만 하고 이 오류를 내지 않음) | `owner_pin_required` | 403 | 명세서 2장, FR-CUS-14, E3 |
| 대상이 없거나 다른 매장 것 | `not_found` | 404 | NFR-03 |
| 입력 오류 (필수 칸, 휴대폰 형식, 길이(템플릿 본문 1,000자 초과 포함, F93), 파일 형식·크기) | `invalid` | 400 | NFR-08, FR-CUS-08, FR-CMP-03 |
| CSRF 토큰 없음·틀림 | `csrf_invalid` | 403 | NFR-02 |
| 중복 (매장 안의 고객 휴대폰·스탭 PIN·사용 중인 카테고리 이름·같은 날 같은 대상의 휴무일, 전역의 가입 이메일) | `duplicate` | 409 | FR-CUS-01, FR-ACC-01·03, F11 |
| 예약 시간 겹침, 영업시간 밖, 매장·스탭 휴무 | `reservation_conflict` | 409 | FR-RSV-04, FR-SET-07 |
| 동의가 필요한 입력 (사진 동의 없는 사진, 건강 정보 동의 없는 건강 주의사항) | `consent_required` | 409 | FR-CUS-05·08 |
| 캠페인 검토 체크 없음 | `review_required` | 409 | FR-CMP-06 |
| 야간 발송 차단 | `night_send_blocked` | 409 | FR-CMP-07 |
| 일 발송 한도 초과 | `daily_limit_exceeded` | 409 | FR-CMP-12 |
| 그 밖의 상태 충돌 (시작 전 노쇼, 취소·노쇼 예약에 결제, 같은 캠페인 재발송, 남은 예약이 있는 스탭 삭제, 그날 확정 예약이 있는 휴무일 등록, 메뉴가 있는 카테고리의 삭제, 다른 요청과 DB 잠금이 겹쳐 대기 시간 초과·교착. 잠금이 겹친 경우 message는 "다른 작업과 겹쳤습니다. 잠시 후 다시 시도해 주세요"이고 서버는 다시 시도하지 않는다) | `conflict` | 409 | FR-RSV-03, FR-PAY-01, FR-CMP-08, FR-ACC-04, F63 |
| 그 밖의 서버 오류 | `internal_error` | 500 | — |

- Spring Security의 인증·인가 실패도 같은 모양으로 응답한다. 처리하는 곳은 나뉜다: 애플리케이션 예외는 전역 예외 처리(`@RestControllerAdvice`), 인증 실패는 `AuthenticationEntryPoint`, 인가 실패는 `AccessDeniedHandler`(CSRF 실패는 `csrf_invalid` 403, 그 밖의 인가 실패는 `unauthorized` 401). 모두 `SecurityConfig`의 예외 처리 설정에 있다.
- 입력 오류와 권한 오류가 한 요청에 같이 있으면 어느 쪽이 먼저 나와도 된다.
- 로그인하지 않은 요청은 `unauthorized` 401이다. 단 CSRF 토큰 없이 보낸 변경 요청은 CSRF 검사가 먼저 `csrf_invalid` 403으로 막는다(화면은 한 번만 다시 보냄, ARCHITECTURE 4장).
- 프레임워크 표준 오류(지원하지 않는 메서드 405, 미디어 형식 415 등)는 그 상태 코드로 응답한다. code는 404면 `not_found`, 5xx면 `internal_error`, 그 밖에는 `invalid`다.
- `network_error`(서버에 닿지 못함) · `invalid_response`(응답을 읽을 수 없음)는 화면(`src/lib/api.ts`)만 쓰는 code이고 서버는 보내지 않는다.

## 3. 공통 형식과 값 [확정] (2026-11-30, 구현 `5fe21dd`의 enum · `FeatureKey` · `PageResponse`와 대조. 2026-12-03 `b1a3d90`과 enum · 기능 키 다시 대조)

### 형식

| 항목 | 규칙 |
| --- | --- |
| JSON 필드 이름 | `camelCase` |
| ID | 숫자 (`BIGINT`) |
| 날짜 | `YYYY-MM-DD` (Asia/Seoul 기준 날짜) |
| 시각 | ISO 8601, 오프셋 포함 (`2026-11-23T14:30:00+09:00`) |
| 시:분 | `HH:mm` 24시간 (`09:30`). 영업시간처럼 날짜 없는 시각 (F20) |
| 금액 | 원 단위 정수 |
| 페이지 요청 | `?page=0&size=20` (0부터) |
| 페이지 응답 | `{ "items": [...], "page": 0, "size": 20, "totalElements": 123 }` |
| 매장 | 경로·쿼리·본문에 매장 ID를 받지 않는다. 항상 세션의 매장을 쓴다 (NFR-03을 구조로 보장) |

### enum 값

"5장 기재"는 명세서 5장에 이미 영문 값이 적혀 있는 것이다. 나머지("제안")는 5장의 한국어 값을 옮겨 정한 것이다. 값과 순서는 모두 구현(Keepsy `5fe21dd`)의 enum과 같다 (2026-11-30 대조). 시술 카테고리 · 매장 업종은 2026-12-01(Keepsy `d973862`)부터 매장별 값이다 (아래 표, F84).

| 대상 | 값 | 출처 |
| --- | --- | --- |
| 동의 항목 | `PRIVACY` `PHOTO` `MARKETING` `NIGHT_AD` `HEALTH` | 5장 기재 |
| 동의 방법 | `TABLET` `PAPER` `VERBAL` `IMPORT` | 5장 기재 |
| 메뉴 예측 속성 | `NORMAL` `EXCLUDE` `END_SIGNAL` | 5장 기재 |
| 철회 경로 | `UNSUBSCRIBE`(수신 거부) `DIRECT`(직접 철회) | 제안 |
| 시술 카테고리 | 매장마다 정한다 (`service_category`, F84). 가입 때 만드는 기본 5개 `NAIL` `LASH` `WAXING` `SEMI_PERMANENT` `ETC`와 매장이 더한 `C{n}`. 순서는 매장의 카테고리 순서(만든 순, `GET /api/service-categories`)이고 기본 5개는 이 순서다. 요청의 카테고리 값은 형식(기본 5개 코드 또는 `C` 뒤에 숫자 1~9자리)만 검사하고 틀리면 `invalid` 400이다. 매장에 있는지까지 보는 API는 6절에 적는다. 추가 · 이름 수정 · 삭제 화면은 범위 제외 (F87) | 제안 (매장별 값은 F84 · Keepsy #536) |
| 매장 업종 | 사용 중인(숨기지 않은) 시술 카테고리 코드 목록 (1개 이상 켠다. 가입 때 기본 5개 `NAIL` `LASH` `WAXING` `SEMI_PERMANENT` `ETC` 중에서 고르고 매장 설정에서 원장 PIN으로 켜고 끈다. 끄면 화면 선택지에서만 숨긴다: 시술 메뉴 · 기본 주기 설정, 예약 등록 · 수정의 시술 선택, 시술 마감의 시술 추가, 새 캠페인의 카테고리. 이미 고른 시술과 기존 메뉴 · 방문 · 예측 · 캠페인 데이터는 그대로 두고, 서버는 업종으로 다른 API를 막지 않는다(예외 F89: CSV 「시술카테고리」와 카테고리 기본 주기 수정은 입력값 검사로 사용 중인 카테고리만 받는다, 6절). 끈 카테고리는 F84의 삭제와 같은 숨김 칸(`service_category.deleted_at`)을 쓴다. 기존 매장은 5개 모두 켜 두었고(V13), V14가 켜 둔 상태를 그대로 옮겼다) | 확정 F72 · F89 (FR-ACC-01, FR-SET-01 · 02) |
| 예약 상태 | `CONFIRMED` `COMPLETED` `CANCELED` `NO_SHOW` | 제안 (C8) |
| 예약 경로 | `NAVER` `KAKAO` `PHONE` `STORE` `ETC` | 제안 (E3) |
| 유입 경로 | `INSTAGRAM` `NAVER_SEARCH` `REFERRAL` `PASSING_BY` `ETC` | 제안 (FR-CUS-01) |
| 성별 | `FEMALE` `MALE` `OTHER`. 새 고객 등록은 `FEMALE` · `MALE`만 받는다. `OTHER`는 기존 고객 · 수정 · CSV용으로 남긴다 (F90) | 제안 (FR-CUS-01) |
| 선호 언어 | `KO` `EN` `ZH` `JA` `ETC` | 제안 (FR-I18N-01, F76로 범위 제외. API는 계속 받고 돌려준다) |
| 결제 수단 | `CARD` `CASH` `TRANSFER` `ETC` | 제안 (C9) |
| 방문 출처 | `NORMAL` `IMPORT` | 제안 |
| 고객 상태 | `ACTIVE` `DELETED` | 제안 (C12) |
| 스탭 상태 | `ACTIVE` `INACTIVE`(삭제됨, F83. DB 값은 이전 이름 그대로) | 제안 (FR-ACC-04) |
| 요일 | `MONDAY` `TUESDAY` `WEDNESDAY` `THURSDAY` `FRIDAY` `SATURDAY` `SUNDAY` (영업시간, 스탭 정기 휴무 요일) | 결정 F20 |
| 예측 상태 | `SCHEDULED`(예정) `DUE`(주기 도래) `CHURN_SIGNAL`(이탈 신호) `LONG_ABSENT`(장기 미방문) `NO_PREDICTION`(예측 없음) | 제안 (FR-PRD-01·04) |
| 처리 표시 | `CONTACTED` `ON_HOLD` `CLOSED` | 제안 (FR-PRD-07) |
| 다음 액션 | `REVISIT` `CHECK_IN` `WIN_BACK`(템플릿 용도와 같은 값) `REQUEST_CONSENT`(다음 방문 시 동의 요청). 액션이 없으면 `null` | 결정 F19 (FR-PRD-06) |
| 템플릿 용도 | `REVISIT`(재방문 안내) `CHECK_IN`(안부·혜택) `WIN_BACK`(재방문 혜택) `CONSENT_RECONFIRM`(동의 재확인) `ETC` | 제안 (FR-CMP-03) |
| 캠페인 메시지 종류 | `AD`(광고) `INFO`(안내) | 제안 (FR-CMP-03) |
| 발송 메시지 종류 | `AD` `UNSUBSCRIBE_NOTICE` `CONSENT_RECONFIRM` | 제안 (5장 campaign_message) |
| 메시지 유형 | `SMS` `LMS` | 제안 (FR-CMP-05) |
| 발송 상태 | `PENDING` `SENT` `FAILED` (대조군 행은 발송하지 않으므로 상태 없음) | 제안 (FR-CMP-10·18) |
| 캠페인 취소 사유 | `USER_CANCELED`(사용자 취소) `DAILY_LIMIT_EXCEEDED`(예약 발송 시각에 일 발송 한도 초과) `SHOP_INFO_MISSING`(예약 발송 시각에 광고 표기용 매장 전화번호 · 수신 거부 번호 없음) `NIGHT_TIME`(야간 시간대라서 취소됨: 동의 재확인 안내 캠페인의 예약 발송 처리 시각이 야간) | 결정 F7 · F56 · F67 |
| 캠페인 제외 사유 | `UNSUBSCRIBED`(수신 거부) `NO_CONSENT`(미동의·직접 철회) `RESEND_LIMIT`(재발송 제한 기간 안). 고객당 하나, 이 순서로 우선 | 확정 (2026-11-23, FR-CMP-02) |
| 캠페인 상태 | `DRAFT`(작성 중) `SCHEDULED`(예약 발송 대기) `SENDING`(발송 중) `SENT`(발송 완료) `CANCELED`(취소). 상태 전이는 `docs/ARCHITECTURE.md` 「7」 | 결정 F7 |
| 기능 접근 값 | `PUBLIC` `PIN` `OWNER_PIN` (`GET /api/session`의 `features` 값, 기본값 · 고정 값의 표기) | 제안 (FR-ACC-05) |

### 기능 키 (공용/PIN 설정 단위)

명세서 2장 표의 한 행이 기능 키 하나다. 화면과 API가 같은 키를 쓴다.

| 기능 키 | 명세서 2장 행 | 기본값 | 토글 |
| --- | --- | --- | --- |
| `DASHBOARD_SEARCH` | 대시보드, 기능 검색 | 공용 | 고정 |
| `RESERVATION` | 예약 등록·수정, 결제 등록 | 공용 | 가능 |
| `INSIGHT` | 인사이트 | 공용 | 가능 |
| `CUSTOMER_VIEW` | 고객 조회 (연락처 마스킹) | 공용 | 가능 |
| `CUSTOMER_WRITE` | 고객 신규 등록, 시술 기록·사진, 취향·주의사항, 상담 메모 작성 | 공용 | 가능 |
| `CONSENT` | 동의 받기·철회 | 공용 | 고정 |
| `CONTACT_FULL` | 고객 연락처 전체 보기 | PIN | 가능 |
| `CUSTOMER_EDIT` | 고객 기본 정보 수정·동의 정정, 상담 메모 수정·삭제, 방문 수정·삭제 | PIN | 가능 |
| `SALES_ANALYTICS` | 매출·성과 분석 조회 | 원장 PIN | 고정 |
| `PAYMENT_EDIT` | 결제 수정·취소 | PIN | 가능 |
| `CAMPAIGN_VIEW` | 캠페인 목록·결과 조회 | PIN | 가능 |
| `CAMPAIGN_SEND` | 캠페인 작성·검토 체크·발송, 가상 휴대폰 | PIN | 가능 |
| `OWNER_PIN` | 매장 설정·토글, 스탭·PIN 관리, 고객 삭제(파기), 예약 제한 설정·해제와 제한 고객 예약 허용 | 원장 PIN | 고정 |

기본값·토글 열은 명세서 2장을 옮긴 것이다. 다르면 명세서가 맞다. 키 이름에 역할 이름(OWNER/STAFF처럼 폐기된 역할 구조, A3)을 단독으로 쓰지 않는다.

## 4. API 경로와 엔드포인트 [확정] (2026-11-30, 구현 `5fe21dd`의 컨트롤러 매핑 · 기능 키 전수 대조. 2026-12-01 `d973862`과 컨트롤러 매핑 다시 전수 대조. 2026-12-03 `b1a3d90`과 컨트롤러 매핑 다시 전수 대조)

### 경로 규칙

- 모든 API는 `/api/`로 시작한다. 화면(정적 파일)은 `/api/` 밖에 둔다.
- 자원은 복수형 kebab-case: `/api/customers`, `/api/customers/{customerId}/consents`, `/api/service-menus`.
- 상태를 바꾸는 동작은 하위 경로 `POST`: `/api/reservations/{reservationId}/no-show`, `/api/campaigns/{campaignId}/send`.
- 영역이 섞인 화면은 영역별로 API를 나눈다 (`docs/ARCHITECTURE.md` 「6」). 예: 고객 상세의 수신 이력·결제 금액은 별도 API.

### 엔드포인트

"권한" 열: **비로그인** = 로그인 전에도 됨 · **매장 세션** = 매장 로그인만 있으면 됨 · **근무자** = 현재 근무자가 있으면 누구나 · 그 밖에는 3절 기능 키. 목록 조회는 모두 페이징한다 (1절).

**세션 · 매장 계정 · 스탭 (ACC)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `POST /api/shops` | 매장 가입 (매장 + 원장 스탭 생성, 매장 연락처 · 업종) | 비로그인 | FR-ACC-01 |
| `POST /api/session` | 매장 로그인 | 비로그인 | FR-ACC-02 |
| `DELETE /api/session` | 로그아웃 (근무자·PIN 인증도 해제) | 매장 세션 | FR-ACC-02·10 |
| `GET /api/session` | 매장 이름, 현재 근무자, PIN 인증 스탭·만료 시각, 기능별 공용/PIN 설정 | 매장 세션 | FR-ACC-08·10 |
| `PUT /api/session/worker` | 근무자 PIN 입력 · 근무자 전환 (다른 스탭으로 바뀌면 PIN 인증 해제, F88) | 매장 세션 | FR-ACC-08 · 10 |
| `POST /api/session/pin` | 잠긴 기능 PIN 인증 | 근무자 | FR-ACC-08 |
| `PUT /api/session/pin` | PIN 인증 [연장] (F82) | 근무자 | FR-ACC-08 |
| `DELETE /api/session/pin` | [잠금] | 근무자 | FR-ACC-08 |
| `POST /api/password-reset` · `PUT /api/password-reset` | 재설정 메일 요청 · 새 비밀번호 설정 (P2) | 비로그인 | FR-ACC-06 |
| `GET /api/virtual-mailbox?email=` | 가상 메일함 (비밀번호 재설정 메일 확인, 개발 · 시연용) | 비로그인 | FR-ACC-06 |
| `PUT /api/owner-pin` | 매장 계정 비밀번호를 다시 확인하고 원장 PIN 재설정 | 매장 세션 | FR-ACC-09 |
| `GET /api/staff` | 활성 스탭 목록 (담당 스탭 선택용) | 근무자 | FR-RSV-01, FR-ACC-04 |
| `GET /api/staff?includeInactive=true` | 스탭 관리 화면용 목록 (삭제한 스탭은 빠짐, F83. 파라미터 이름은 호환으로 유지) | `OWNER_PIN` | FR-ACC-04, FR-SET-05 |
| `POST /api/staff` · `PATCH /api/staff/{staffId}` | 스탭 등록 · 이름·"잠긴 기능 사용 허용"·정기 휴무 요일 수정 (정기 휴무 요일 변경으로 밀리는 확정 예약이 있으면 응답에 목록, 자동 취소 없음) | `OWNER_PIN` | FR-ACC-03, FR-SET-07, F12 |
| `PUT /api/staff/{staffId}/pin` | 스탭 PIN 재설정 | `OWNER_PIN` | FR-ACC-03 |
| `DELETE /api/staff/{staffId}` | 삭제 (F83, 이전: `POST /api/staff/{staffId}/deactivate`). 남은 예약이 있으면 `conflict` + `details`에 예약 목록 | `OWNER_PIN` | FR-ACC-04 |
| `PUT /api/feature-locks` | 기능별 공용/PIN 설정 변경 | `OWNER_PIN` | FR-ACC-05 |

**고객 (CUS)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `GET /api/customers` | 목록·검색·필터 (서버 기본 20건, 화면은 7건, F86) | `CUSTOMER_VIEW` | FR-CUS-02 |
| `POST /api/customers` | 등록 (개인정보 동의 필수, 선택 동의 함께) | `CUSTOMER_WRITE` | FR-CUS-01 |
| `GET /api/customers/{customerId}` | 상세: 기본 정보(마스킹), 주의사항, 노쇼 횟수, 예약 제한, 방문 요약, 취향 | `CUSTOMER_VIEW` | FR-CUS-03·04·05·11 |
| `GET /api/customers/{customerId}/reservations` | 고객의 예약 목록 (고객 상세의 예약 영역, 최신순) | `RESERVATION` | FR-CUS-03 |
| `GET /api/customers/{customerId}/predictions` | 카테고리별 예측 (방문 리듬 타임라인의 예측 기간 포함) | `INSIGHT` | FR-PRD-02·03, FR-CUS-03 |
| `GET /api/customers/{customerId}/contact` | 연락처 전체 | `CONTACT_FULL` | 명세서 2장 |
| `PATCH /api/customers/{customerId}` | 기본 정보 수정 | `CUSTOMER_EDIT` | 명세서 2장 |
| `PUT /api/customers/{customerId}/cautions` | 시술 주의사항 · 건강 주의사항(건강 정보 동의 필요) | `CUSTOMER_WRITE` | FR-CUS-05 |
| `PUT /api/customers/{customerId}/preferences` | 취향 태그 · 자유 메모 | `CUSTOMER_WRITE` | FR-CUS-04 |
| `GET /api/preference-tags?category=` | 매장에서 쓴 취향 태그 목록 (카테고리별, 중복 제거) | `CUSTOMER_VIEW` | FR-CUS-04, F3 |
| `GET /api/customers/{customerId}/history` | 시술 히스토리북 (방문별 시술·담당 스탭·사진 서명 URL·메모, 결제 금액 제외) | `CUSTOMER_VIEW` | FR-CUS-07 |
| `GET` · `POST /api/customers/{customerId}/consult-notes` | 상담 메모 조회 · 작성 | `CUSTOMER_VIEW` · `CUSTOMER_WRITE` | FR-CUS-06 |
| `PATCH` · `DELETE /api/consult-notes/{noteId}` | 상담 메모 수정 · 삭제 | `CUSTOMER_EDIT` | FR-CUS-06, C5 |
| `GET /api/customers/{customerId}/consents` | 동의 현재 상태와 이력 | `CUSTOMER_VIEW` | FR-CUS-09 |
| `POST /api/customers/{customerId}/consents` | 동의 받기 · 철회 (동의 방법, 철회 경로 `UNSUBSCRIBE` 포함) | `CONSENT` | FR-CUS-09, FR-CMP-11 |
| `POST /api/consents/{consentId}/corrections` | 잘못 입력한 동의 정정 | `CUSTOMER_EDIT` | FR-CUS-09, E8 |
| `POST /api/visits/{visitId}/photos` | 시술 사진 업로드 (multipart, 사진 동의 필요) | `CUSTOMER_WRITE` | FR-CUS-08 |
| `GET /api/photos/{photoId}/file?expires=&signature=` | 사진 파일 (서명 URL. 서명·만료와 세션 매장을 확인, 다른 매장이면 404) | 서명 URL | NFR-07, F16 |
| `GET /api/customers/{customerId}/messages` | 수신 이력 · 캠페인 연결 기록 | `CAMPAIGN_VIEW` | FR-CUS-03, FR-ANL-04 |
| `GET /api/customers/{customerId}/payments` | 결제 금액 이력 | `SALES_ANALYTICS` | FR-ANL-04 |
| `GET /api/customers/{customerId}/deletion-preview` · `DELETE /api/customers/{customerId}` | 삭제 전 확인(취소될 예약 건수) · 삭제(파기) | `OWNER_PIN` | FR-CUS-10 |
| `GET /api/customers/retention-expired` | 파기 대상 목록 | `OWNER_PIN` | FR-CUS-12 |
| `POST /api/customers/import` | CSV 일괄 등록 (P2, 동의 확인 체크 필수) | `CUSTOMER_WRITE` | FR-CUS-13 |
| `PUT /api/customers/{customerId}/booking-restriction` | 예약 제한 켜기·끄기와 사유 (P2) | `OWNER_PIN` | FR-CUS-14 |

**예약 · 시술 마감 · 결제 · 방문 (RSV · PAY · VIS)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `GET /api/reservations?from=&to=` | 기간 예약 (주간 캘린더, 일간 보기). 기간은 최대 7일, 페이징 없음 (7일 초과는 `invalid`) | `RESERVATION` | FR-RSV-02·05 |
| `GET /api/reservations/available-times?staffId=&date=&minutes=` | 예약 가능한 시작 시각 (30분 단위) | `RESERVATION` | FR-RSV-04 |
| `POST /api/reservations` · `PATCH /api/reservations/{reservationId}` | 예약 등록 · 수정 (겹침이면 `reservation_conflict`, 등록 때만 예약 제한 고객이면 `owner_pin_required`, F53) | `RESERVATION` | FR-RSV-01·04, FR-CUS-14 |
| `GET /api/reservations/{reservationId}` | 예약 상세 (주의사항 포함) | `RESERVATION` | FR-CUS-05, FR-DSH-01 |
| `PUT /api/reservations/{reservationId}/customer` | 고객 없는 예약에 고객 연결 | `RESERVATION` | FR-DSH-01, FR-VIS-04 |
| `POST /api/reservations/{reservationId}/cancel` · `/no-show` | 취소 · 노쇼 (노쇼는 시작 시각 뒤에만) | `RESERVATION` | FR-RSV-03 |
| `POST /api/reservations/{reservationId}/complete` | 결제 없이 완료 처리 (실제 시술 확인, 고객 없는 예약은 불가) | `RESERVATION` | FR-VIS-01 |
| `GET` · `POST /api/reservations/{reservationId}/closing` | 시술 마감 카드 채울 값 · 저장 (결제·방문·방문 메모·예약 완료 한 트랜잭션, 선택 헤더 `Idempotency-Key`. 동의는 `consents`, 사진은 `photos` API로 따로) | `RESERVATION` | FR-PAY-01·04, FR-VIS-01·05, F1·F9·F101 |
| `PATCH /api/payments/{paymentId}` · `POST /api/payments/{paymentId}/cancel` | 결제 수정 · 취소 (취소해도 방문은 유지) | `PAYMENT_EDIT` | FR-PAY-02, F8 |
| `PATCH` · `DELETE /api/visits/{visitId}` | 방문의 실제 시술·주기 계산 제외 수정 · 방문 삭제 = 마감 되돌리기 (연결된 예약 모두 확정으로, 결제 취소 표시, 시술·사진·메모 삭제, 예측 재계산. 취소할 결제가 있으면 `PAYMENT_EDIT`도 검사. 고객 없는 방문은 `conflict`) | `CUSTOMER_EDIT` | FR-VIS-03·05, F8 |

**예측 · 인사이트 (PRD)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `GET /api/insights?status=&category=` | 상태별 고객 × 카테고리 행, 추천 액션(`nextAction`, 3장 「다음 액션」), 우선순위 정렬 | `INSIGHT` | FR-PRD-04·05·06·09 |
| `PUT /api/customers/{customerId}/predictions/{category}/handling` | 처리 표시 (연락함 / 보류 / 관리 종료, P2) | `INSIGHT` | FR-PRD-07 |

**캠페인 · 발송 · 가상 휴대폰 (CMP)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `GET /api/message-templates` | 템플릿 목록 | `CAMPAIGN_VIEW` | FR-CMP-03 |
| `POST /api/message-templates` · `PATCH` · `DELETE /api/message-templates/{templateId}` | 템플릿 작성 · 수정 · 삭제 | `CAMPAIGN_SEND` | FR-CMP-03 |
| `POST /api/campaigns/targets` | 대상 미리 계산 (카테고리, 조건 또는 인사이트에서 고른 행 → `targetCount`: 제외 후 발송 대상 고객 수(대조군 분리 전), `excludedCounts`: 3장 「캠페인 제외 사유」 값마다 건수(0건 포함)) | `CAMPAIGN_SEND` | FR-CMP-01·02 |
| `POST /api/campaigns` | 캠페인 만들기 (카테고리, 대상, 템플릿, 대조군 비율) | `CAMPAIGN_SEND` | FR-CMP-01·18 |
| `GET /api/campaigns` · `GET /api/campaigns/{campaignId}` | 캠페인 목록 · 상세(고객별 발송 결과, 취소 사유) | `CAMPAIGN_VIEW` | FR-CMP-10 |
| `GET /api/campaigns/{campaignId}/preview` | 고객별 치환 결과, 바이트 수, SMS/LMS, 발송·대조군 인원, 예상 비용 | `CAMPAIGN_SEND` | FR-CMP-05·18 |
| `POST /api/campaigns/{campaignId}/review` | 검토 체크 (검토자·시각 기록) | `CAMPAIGN_SEND` | FR-CMP-06 |
| `POST /api/campaigns/{campaignId}/send` | 즉시 발송 | `CAMPAIGN_SEND` | FR-CMP-07·08·12 |
| `PUT /api/campaigns/{campaignId}/schedule` | 예약 발송 시각 지정 · 다시 지정 | `CAMPAIGN_SEND` | FR-CMP-09, F56 |
| `POST /api/campaigns/{campaignId}/cancel` | 작성 중·예약 발송 대기 캠페인 취소 (`USER_CANCELED`) | `CAMPAIGN_SEND` | F7 · F56 |
| `GET /api/consent-reconfirm-targets` | 동의 재확인 대상 (2년 되기 30일 전부터) | `CAMPAIGN_VIEW` | FR-CMP-13 |
| `GET /api/virtual-phone/messages?phone=` | 가상 수신함 (최신순) | `CAMPAIGN_SEND` | FR-CMP-16 |
| `POST /api/virtual-phone/unsubscribe` | 가상 휴대폰의 [수신거부] | `CAMPAIGN_SEND` | FR-CMP-11·16 |

**성과 · 대시보드 · 검색 (ANL · DSH · SCH)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `GET /api/campaigns/{campaignId}/funnel` | 발송 → 도달 → 재예약 → 재방문 | `CAMPAIGN_VIEW` | FR-ANL-01·03 |
| `GET /api/campaigns/{campaignId}/control-comparison` | 발송군 vs 대조군 재방문율·재예약률 | `CAMPAIGN_VIEW` | FR-ANL-09 |
| `GET /api/campaigns/{campaignId}/revenue` | 연결 매출 | `SALES_ANALYTICS` | FR-ANL-02 |
| `GET /api/analytics/campaigns?period=` | 기간 안에 발송한 광고 캠페인별 퍼널 · 연결 매출과 전체 합계 (F65) | `SALES_ANALYTICS` | FR-ANL-01·02 |
| `GET /api/analytics/summary?period=` | 매출, 방문 수, 신규 고객 수, 주기 내 재방문율 | `SALES_ANALYTICS` | FR-ANL-05·06 |
| `GET /api/analytics/staff?period=` | 직원별 성과: 스탭별 매출 · 공동 시술 · 시술 · 방문 · 고객 수, 60일 재방문과 직전 기간 값 (F96 · F97) | `SALES_ANALYTICS` | FR-ANL-10·11 |
| `GET /api/analytics/staff/{staffId}/joint-payments?period=` | 한 스탭이 참여한 공동 시술 결제 목록 (F96) | `SALES_ANALYTICS` | FR-ANL-10 |
| `GET /api/analytics/prediction-accuracy?period=` | 적중률, 평균 오차 | `SALES_ANALYTICS` | FR-ANL-07 |
| `GET /api/dashboard/today` | 오늘 예약, 마감 안 된 예약, 이번 주 요일별 건수 | `DASHBOARD_SEARCH` | FR-DSH-01·03·05 |
| `GET /api/dashboard/care-targets` | 오늘 관리할 고객 상위 10행 (관리 종료 `CLOSED` 행은 빼고 고름, F55) | `INSIGHT` | FR-DSH-02 |
| `GET /api/dashboard/recent-campaigns` | 최근 3개 캠페인 재예약 전환율 (P2) | `CAMPAIGN_VIEW` | FR-DSH-04 |
| `GET /api/dashboard/booking-channels?period=` | 예약 경로 비율 (P2) | `DASHBOARD_SEARCH` | FR-DSH-06 |
| `GET /api/search/customers?q=` | 상단 검색창의 고객 결과. 구현돼 있으나 화면은 부르지 않음 (범위 제외, F75) | `CUSTOMER_VIEW` | FR-SCH-04 |
| `POST /api/search/misses` | 결과 없는 검색어 저장 (P2). 구현돼 있으나 화면은 부르지 않음 (범위 제외, F75) | `DASHBOARD_SEARCH` | FR-SCH-06 |

기능 키워드 사전은 정적 파일이라 API가 없다 (FR-SCH-02, `docs/ARCHITECTURE.md` 「4」).

**매장 설정 (SET)**

| 메서드 · 경로 | 하는 일 | 권한 | 요구사항 |
| --- | --- | --- | --- |
| `GET /api/shop` | 매장 이름, 영업시간, 정기 휴무, 켜 둔 업종 (예약 화면에서도 씀) | 근무자 | FR-SET-01 |
| `PUT /api/shop` | 매장 정보·요일별 영업시간·발신번호·수신 거부 번호·업종 (밀리는 예약이 있으면 응답에 목록) | `OWNER_PIN` | FR-SET-01·07 |
| `GET /api/service-menus` | 시술 메뉴 (예약 화면에서도 씀) | 근무자 | FR-SET-02 |
| `POST /api/service-menus` · `PATCH /api/service-menus/{menuId}` | 메뉴 추가 · 수정 (주기·예측 속성을 바꾸면 예측 재계산) | `OWNER_PIN` | FR-SET-02, FR-VIS-05 |
| `GET /api/service-categories` | 시술 카테고리 목록 (지운 것 포함, 기본 주기 · 메뉴 수. 화면 전체의 카테고리 이름 표시에 씀) | 근무자 | FR-SET-02, F84 |
| `POST /api/service-categories` · `PATCH` · `DELETE /api/service-categories/{code}` | 카테고리 추가 · 이름 · 기본 주기 수정 · 삭제(숨김). 화면은 부르지 않음 (범위 제외, F87) | `OWNER_PIN` | FR-SET-02, F84 · F87 |
| `GET` · `PUT /api/category-cycles` | 사용 중인 카테고리의 기본 주기 조회 · 수정 | `OWNER_PIN` | FR-SET-02 |
| `GET /api/day-offs?from=&to=` | 매장·스탭 휴무일 (캘린더에서도 씀) | 근무자 | FR-SET-07 |
| `POST /api/day-offs` · `DELETE /api/day-offs/{dayOffId}` | 휴무일 등록 (그날 확정 예약이 있으면 막고 목록, F92) · 삭제 | `OWNER_PIN` | FR-SET-07 |
| `GET` · `PUT /api/settings` | 이탈 신호 기간 상한, 귀속 기간, 일 발송 한도, 재발송 제한 기간, 가상 발송 실패 비율, 보관 기간 | `OWNER_PIN` | FR-SET-03·04·06 |

## 5. 계약 변경 절차

1. **요구사항이 바뀌는 변경**은 팀(관련 담당)이 먼저 정한다. 문서 반영은 문서 정리 단계에서 결정체크리스트 → 명세서 → 이 문서 순으로 한다. 이 문서에서 먼저 바꾸지 않는다.
2. **구현 단계에서는 코드가 먼저, 이 문서는 나중**이다 (2026-12-03 팀 결정, `docs/DEVELOPMENT.md` 「2」 충돌 줄이기 4번). 계약 변경은 팀(관련 담당)과 합의한 뒤 코드 PR로 먼저 머지하고, PR 본문 「영향 범위」에 바뀐 필드 · enum · 경로 · 오류 code를 적는다. 이 문서는 문서 정리 단계에서 머지된 PR을 근거로 맞춘다. 그동안은 머지된 코드 PR이 이 문서보다 새 계약이다. 이전 규칙(문서가 먼저, 코드가 나중)을 대신한다.
3. **`[제안]`을 `[확정]`으로 바꾸는 것**은 팀 합의 뒤에만 하고, 날짜와 근거를 함께 적는다.
4. 계약을 바꾼 커밋 메시지에는 바꾼 절을 적는다 (예: `CONTRACTS 2: add pin_locked`).
5. 개발 저장소를 만들 때 이 문서를 그쪽으로 옮길지 정한다 [검토 필요]. 옮기면 그 뒤로는 개발 저장소가 기준이고, 여기에는 링크만 남긴다. 같은 계약을 두 곳에서 관리하지 않는다.

## 6. 요청 · 응답 필드 [확정] (2026-11-30, 구현 `5fe21dd`과 영역별 주요 API 대조. 2026-12-01 `d973862`에서 바뀐 API 다시 대조. 2026-12-03 `b1a3d90`과 전 영역(ACC · CUS · RSV · VIS · PAY · PRD · CMP · ANL · DSH · SCH · SET) 다시 대조)

4절 엔드포인트의 요청 · 응답 필드다. 바꿀 때는 5절 절차를 따른다. 형식(camelCase, 날짜 · 시각, 페이지)과 오류 모양은 2 · 3절을 따른다.

### 세션 · 매장 계정 · 스탭 (ACC)

**`POST /api/shops`** 매장 가입 (FR-ACC-01). 비로그인. 성공하면 `201`이고 로그인은 되지 않는다 (로그인은 `POST /api/session`).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `email` | string | 예 | 이메일 형식, 255자 이하. 전역 고유, 이미 있으면 `duplicate` 409 (F11) |
| `password` | string | 예 | 8~64자. 명세서에 규칙이 없어 정한 값 |
| `shopName` | string | 예 | 1~100자 |
| `ownerName` | string | 예 | 원장 스탭 이름, 1~50자 |
| `ownerPin` | string | 예 | 숫자 4~6자리 (FR-ACC-03) |
| `phone` | string | 예 | 매장 연락처. `PUT /api/shop`의 `phone`과 같은 형식이고 빈 값은 받지 않는다. 가입하면 매장 정보의 연락처로 저장한다 (FR-SET-01, F73) |
| `industries` | string[] | 예 | 켜 둘 매장 업종(3절 「매장 업종」), 1개 이상 중복 선택, 같은 값 두 번 없이. 틀리면 `invalid` 400. 가입 뒤에는 `PUT /api/shop`으로 켜고 끈다 (F72) |

- 사업자등록번호 · 주소는 받지 않는다 (F73)

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `shopId` | number | 만든 매장 ID |

규칙을 어기면 `invalid` 400이고 `details`에 칸별 사유가 들어간다: `[{ "field": "ownerPin", "reason": "PIN은 숫자 4~6자리입니다" }]`.

**`POST /api/session`** 매장 로그인 (FR-ACC-02). 비로그인. 성공하면 `200`이고 세션을 새로 발급한다 (세션 고정 방지). 로그인 직후에는 근무자가 없어 근무자 PIN 입력(`PUT /api/session/worker`)만 할 수 있다 (FR-ACC-10).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `email` | string | 예 | 비어 있지 않음 |
| `password` | string | 예 | 비어 있지 않음 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `shopId` | number | 로그인한 매장 ID |
| `shopName` | string | 매장 이름 |

- 이메일이 없거나 비밀번호가 틀리면 둘을 구분하지 않고 `login_failed` 401
- 5회 연속 실패하면 15분 동안 `login_locked` 429. 잠금 중에는 맞는 비밀번호도 거부한다 (C1). 원장 PIN 재설정의 비밀번호 확인 실패도 같은 횟수에 넣는다 (F11 · F14). 성공하면 횟수를 0으로 되돌린다

**`GET /api/session`** 세션 조회 (FR-ACC-08 · 10). 매장 세션이면 근무자가 없어도 된다. 조회는 PIN 인증 만료 시각을 연장하지 않는다 (연장은 `PUT /api/session/pin`으로만, F82).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `shopId` | number | 매장 ID |
| `shopName` | string | 매장 이름 |
| `currentStaff` | object \| null | 현재 근무자 `{ "id", "name" }`. 없으면 null (화면 상단 표시, FR-ACC-10) |
| `pinStaff` | object \| null | PIN 인증 스탭 `{ "id", "name", "owner" }`. `owner`는 원장 스탭이면 true이고, 화면이 원장 PIN 잠금 영역을 열지 정하는 데 쓴다. 인증이 없거나 만료되면 null (FR-ACC-08, F95, Keepsy #572) |
| `pinExpiresAt` | string \| null | PIN 인증 만료 시각. `pinStaff`가 null이면 null |
| (참고) | | 삭제한 스탭이 세션의 근무자 · PIN 인증 스탭으로 남아 있어도 이 응답은 `currentStaff` · `pinStaff`를 그대로 준다. 막는 것은 권한 검사다(다음 요청부터 `worker_required` · `pin_required`, F34) |
| `features` | object | 기능 키(3절) → `PUBLIC` · `PIN` · `OWNER_PIN`. 13개 키가 모두 들어간다. 고정 항목도 같은 값으로 들어간다 |

**`DELETE /api/session`** 로그아웃 (FR-ACC-02 · 10). 매장 세션. 성공하면 `204`이고 세션이 사라져 근무자 · PIN 인증도 함께 해제된다.

**`PUT /api/session/worker`** 근무자 PIN 입력 · 근무자 전환 (FR-ACC-10). 매장 세션. 교대할 때도 같은 API에 다른 PIN을 넣는다. 다른 스탭으로 바뀌면 잠긴 기능 PIN 인증(`POST /api/session/pin`)을 해제하고, 지금 근무자와 같은 스탭이 다시 넣으면 그대로 둔다 (F88, 이전: PIN 인증은 바꾸지 않음). 근무 중에 현재 근무자와 PIN 인증 스탭이 다를 수 있다는 것은 그대로다 (D6).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `pin` | string | 예 | 숫자 4~6자리 (C21). 형식이 틀리면 `invalid` 400이고 실패 횟수에 넣지 않는다 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 현재 근무자가 된 스탭 ID |
| `name` | string | 스탭 이름 |

- 맞는 활성 스탭이 없으면(틀린 PIN, 삭제한 스탭) `pin_invalid` 400
- 매장 단위로 실패가 5회 쌓이면(연속 여부와 관계없이) 5분 동안 `pin_locked` 429이고 차단 후 0부터 다시 센다. 잠긴 기능 PIN 인증과 실패 횟수를 같이 센다 (C22). 성공해도 횟수를 되돌리지 않는다: 자기 PIN 성공으로 원장 PIN 추측 횟수를 비우지 못하게 (F60)

**`POST /api/session/pin`** 잠긴 기능 PIN 인증 (FR-ACC-08). 근무자. "잠긴 기능 사용 허용" 스탭의 PIN만 통과하고, 현재 근무자가 아니어도 된다 (D6). 원장 스탭은 항상 허용이다 (FR-ACC-01).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `pin` | string | 예 | 숫자 4~6자리 (C21). 형식이 틀리면 `invalid` 400이고 실패 횟수에 넣지 않는다 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | PIN 인증 스탭 ID |
| `name` | string | 스탭 이름 (화면 상단 표시, FR-ACC-08) |
| `expiresAt` | string | 인증 만료 시각. 인증한 때부터 10분이고, 잠긴 기능을 써도 늘어나지 않는다. 늘리려면 `PUT /api/session/pin` (F82, 이전: 5분 무입력 시 해제 · 쓸 때마다 연장) |

- 틀린 PIN, "잠긴 기능 사용 허용"이 꺼진 스탭, 삭제한 스탭은 모두 `pin_invalid` 400
- 실패 차단은 근무자 PIN과 같은 매장 단위 횟수다: 실패가 5회 쌓이면(연속 여부와 관계없이, 성공해도 되돌리지 않음) 5분 동안 `pin_locked` 429 (C22, F60)
- 다른 스탭이 인증하면 그 스탭으로 바뀐다

**`PUT /api/session/pin`** PIN 인증 [연장] (FR-ACC-08, F82, Keepsy #535). 근무자. 본문 없음. PIN 인증이 아직 유효하면 PIN을 다시 묻지 않고 만료 시각을 지금부터 10분으로 다시 잡는다. 응답은 `POST /api/session/pin`과 같다 (`id` · `name` · `expiresAt`).

- PIN 인증이 없거나 이미 만료됐으면 `pin_required` 403이고 만료 시각은 바뀌지 않는다. 다시 인증(`POST /api/session/pin`)해야 한다
- PIN을 받지 않으므로 실패 횟수(C22, F60)와 관계없다

**`DELETE /api/session/pin`** [잠금] (FR-ACC-08). 근무자. 성공하면 `204`이고 PIN 인증만 해제된다. 현재 근무자는 그대로다.

**`POST /api/password-reset`** 비밀번호 재설정 메일 요청 (FR-ACC-06, P2, F49). 비로그인. 본문 `{ "email": string }`. 항상 `204`이고 가입된 이메일인지 드러내지 않는다 (FR-ACC-02와 같은 취지).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `email` | string | 예 | 이메일 형식, 255자 이하. 형식이 틀리면 `invalid` 400 |

- 가입된 이메일이면 재설정 토큰을 만들고(유효 30분, C3) 링크 `/password-reset?token=<토큰>`을 담은 메일을 보낸다. 토큰은 해시로만 저장한다 (F14)
- 메일 발송 수단이 정해질 때까지 메일은 가상 메일함(`GET /api/virtual-mailbox`)에만 쌓이고 실제로 나가지 않는다 (F49)

**`PUT /api/password-reset`** 새 비밀번호 설정 (FR-ACC-06, F14 · F49). 비로그인. 성공하면 `204`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `token` | string | 예 | 메일 링크의 토큰 |
| `newPassword` | string | 예 | 8~64자 (가입과 같은 규칙) |

- 토큰은 한 번만 쓴다: `사용 시각 IS NULL AND 만료 시각 > 지금` 조건부 UPDATE로 바뀐 행이 1일 때만 비밀번호를 바꾼다. 같은 토큰으로 동시에 요청해도 하나만 성공한다 (F14)
- 없는 · 만료된(30분 지남) · 이미 쓴 토큰은 구분하지 않고 `invalid` 400, `details`의 `field`는 `token`
- 성공하면 BCrypt로 저장하고(NFR-02), 로그인 실패 횟수 · 잠금을 풀고, 그 매장의 아직 안 쓴 다른 토큰도 쓸 수 없게 한다 (F49)

**`GET /api/virtual-mailbox?email=`** 가상 메일함 (FR-ACC-06, F49 · F59). 비로그인. 그 이메일 주소로 보낸 메일만 보낸 시각 최신순으로 준다. 개발 · 시연용이며 실제 메일은 오가지 않는다. 3절 페이지 응답.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `email` | string | 예 | 이메일 형식, 255자 이하 (`POST /api/password-reset`의 `email`과 같은 규칙) |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 메일 ID |
| `subject` | string | 제목 |
| `body` | string | 본문 (재설정 링크 포함) |
| `sentAt` | string | 보낸 시각 (3절) |

- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400. 받은 메일이 없으면 빈 페이지. 다른 이메일 주소로 온 메일은 보이지 않는다
- 이메일만 알면 그 주소로 온 재설정 링크를 볼 수 있다. 모의 데이터로만 시연하므로 받아들인 것이다 (F59)

**`PUT /api/owner-pin`** 원장 PIN 재설정 (FR-ACC-09, F11 · F14). 매장 세션 (근무자 · PIN 인증 없어도 된다. 원장 PIN을 잊은 경우라서). 매장 계정 비밀번호를 다시 확인하고 원장 스탭의 PIN을 새로 정한다. 성공하면 `204`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `password` | string | 예 | 매장 계정 비밀번호 |
| `pin` | string | 예 | 새 원장 PIN. 숫자 4~6자리 (C21). 같은 매장 다른 스탭(삭제한 스탭 포함)의 PIN과 같으면 `duplicate` 409. 원장의 지금 PIN과 같은 것은 허용 |

- 비밀번호가 틀리면 `password_mismatch` 400이고 로그인 세션은 그대로다. 이 실패는 매장 로그인 실패 횟수에 넣어, 5회 연속이면 15분 동안 `login_locked` 429 (이번 실패로 잠기면 그 응답부터). 잠금 중에는 맞는 비밀번호도 거부한다. 비밀번호가 맞으면 횟수를 0으로 되돌린다 (C1, F11 · F14)
- 검사 순서: 잠금 → 비밀번호 → PIN 중복. 형식이 틀린 요청(`invalid` 400)은 비밀번호를 보지 않으므로 실패 횟수에 넣지 않는다
- 원장의 현재 근무자 · PIN 인증 세션은 그대로 둔다 (다음 PIN 입력부터 새 PIN). 스탭 PIN 재설정(`PUT /api/staff/{staffId}/pin`)과 같다

**`GET /api/staff`** 활성 스탭 목록 (FR-RSV-01, FR-ACC-04). 근무자. 담당 스탭 선택용이라 삭제한 스탭은 빠진다. 페이징 없음 (F22).

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 스탭 ID |
| `name` | string | 이름 |
| `owner` | boolean | 원장 스탭이면 true. 예약 관리의 기본 스탭 필터가 쓴다 (F81) |

- 정렬: 원장 먼저, 그다음 등록 순(ID)

**`GET /api/staff?includeInactive=true`** 스탭 관리 화면용 목록 (FR-ACC-04, FR-SET-05). `OWNER_PIN`. 삭제한 스탭은 넣지 않는다 (F83). 파라미터 이름은 화면 호환으로 그대로 둔다. 위 필드에 아래를 더한다. PIN 해시는 어느 응답에도 넣지 않는다.

| 응답 필드 (추가) | 타입 | 설명 |
| --- | --- | --- |
| `owner` | boolean | 원장 여부 (FR-ACC-01) |
| `lockedFeatureAllowed` | boolean | "잠긴 기능 사용 허용" (FR-ACC-03). 원장은 항상 true |
| `regularDaysOff` | string[] | 정기 휴무 요일(3절 「요일」), `MONDAY`부터 순서. 없으면 빈 배열 (FR-SET-07, F20) |
| `status` | string | 삭제한 스탭이 빠지므로 늘 `ACTIVE` (FR-ACC-04, F83) |

- 정렬: 원장 먼저, 그다음 등록 순(ID)

**`POST /api/staff`** 스탭 등록 (FR-ACC-03). `OWNER_PIN`. 성공하면 `201`과 `{ "id": number }`. 개인 계정 · 초대 링크는 없다 (C2 제외). 원장 스탭은 가입 때만 생긴다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 예 | 1~50자 |
| `pin` | string | 예 | 숫자 4~6자리 (C21). 같은 매장 스탭(삭제한 스탭 포함)의 PIN과 같으면 `duplicate` 409 (명세서 5장 staff) |
| `lockedFeatureAllowed` | boolean | 아니요 | "잠긴 기능 사용 허용". 기본 false (FR-ACC-03) |
| `regularDaysOff` | string[] | 아니요 | 정기 휴무 요일(3절 「요일」), 중복 없이. 기본 빈 배열 (FR-SET-07) |

- 규칙을 어기면 `invalid` 400이다. 형식 위반은 `details`에 칸별 사유가 들어가고, `regularDaysOff`에 같은 요일이 겹치면 `details` 없이 `message`만 준다

**`PATCH /api/staff/{staffId}`** 스탭 수정 (FR-ACC-03, FR-SET-07). `OWNER_PIN`. 보낸 칸만 바꾼다. PIN은 `PUT /api/staff/{staffId}/pin`으로 바꾼다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 아니요 | 1~50자 |
| `lockedFeatureAllowed` | boolean | 아니요 | 원장 스탭에 false면 `invalid` 400 (FR-ACC-01) |
| `regularDaysOff` | string[] | 아니요 | 정기 휴무 요일 전체(3절 「요일」), 중복 없이. 빈 배열이면 정기 휴무 없음 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `pushedReservations` | object[] | 바꾼 뒤 정기 휴무 요일에 걸리는 이 스탭의 확정 예약(지금 이후), 시작 시각순. `{ "id": number, "startAt": string, "customerName": string \| null }`. 자동 취소하지 않는다 (F12). 없으면 빈 배열 |

- 다른 매장 · 없는 스탭이면 `not_found` 404

**`PUT /api/staff/{staffId}/pin`** 스탭 PIN 재설정 (FR-ACC-03). `OWNER_PIN`. 성공하면 `204`. 원장이 직원 스탭의 PIN을 새로 정한다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `pin` | string | 예 | 숫자 4~6자리 (C21). 같은 매장 다른 스탭(삭제한 스탭 포함)의 PIN과 같으면 `duplicate` 409. 그 스탭의 지금 PIN과 같은 것은 허용 |

- 원장 스탭이면 `invalid` 400. 원장 PIN은 매장 계정 비밀번호를 다시 확인하는 `PUT /api/owner-pin`(FR-ACC-09, F11)으로만 바꾼다
- 다른 매장 · 없는 스탭이면 `not_found` 404
- 그 스탭의 현재 근무자 · PIN 인증 세션은 그대로 둔다 (다음 PIN 입력부터 새 PIN)

**`DELETE /api/staff/{staffId}`** 스탭 삭제 (FR-ACC-04, F83, 이전: `POST /api/staff/{staffId}/deactivate`). `OWNER_PIN`. 본문 없음, 성공하면 `204`. 되살릴 수 없다. 스탭 행은 지우지 않고 상태만 바꾸므로 작성한 기록 · 메모 · 지난 방문의 담당 스탭 이름은 그대로 남는다.

- 그 스탭의 확정 예약이 있으면 `conflict` 409이고 삭제하지 않는다. 지금 이후 예약과 마감 안 된 지난 예약(FR-DSH-05, E4)을 모두 보며, 고객 없는 예약도 포함한다 (E3, F34). `details`는 그 예약 목록, 시작 시각순 `[{ "id": number, "startAt": string, "customerName": string | null }]` (`pushedReservations`와 같은 모양). 다른 스탭으로 옮기거나(`PATCH /api/reservations/{reservationId}`) 마감 · 취소한 뒤 다시 부른다
- 원장 스탭이면 `invalid` 400 (FR-ACC-01). 원장에게 확정 예약이 남아 있으면 위 `conflict`가 먼저 나온다(어느 쪽이든 삭제되지 않는다). 이미 삭제했으면 바꾸지 않고 `204`
- 다른 매장 · 없는 스탭이면 `not_found` 404
- 삭제한 스탭은 근무자 전환 · PIN 인증을 할 수 없고 `GET /api/staff`(담당 스탭 선택) · 스탭 관리 목록에서 빠진다. 그 PIN은 다른 스탭이 다시 쓸 수 없다(등록 · 재설정의 `duplicate` 검사에 그대로 들어간다). 지금 어느 세션의 현재 근무자이면 다음 요청부터 `worker_required` 403, PIN 인증 스탭이면 `pin_required` 403(원장 PIN 기능은 `owner_pin_required`) (F34)

**`PUT /api/feature-locks`** 기능별 공용/PIN 설정 변경 (FR-ACC-05, A3). `OWNER_PIN`. 성공하면 `204`. 바꾼 값은 다음 요청부터 바로 권한 검사에 쓰인다 (1절). 지금 값은 `GET /api/session`의 `features`로 본다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `features` | object | 예 | 기능 키(3절) → `PUBLIC` 또는 `PIN`. **보낸 키만 바꾼다** (F38). `GET /api/session`의 `features`를 고쳐 통째로 보내도 된다 |

- 고정 키(`DASHBOARD_SEARCH` · `CONSENT` · `SALES_ANALYTICS` · `OWNER_PIN`)는 3절의 고정 값과 같으면 그대로 두고, 다르면 `invalid` 400 (E8, F38)
- 모르는 키, 토글 가능한 키에 `PUBLIC` · `PIN` 외의 값(`OWNER_PIN` 포함), 빈 `features`면 `invalid` 400

### 고객 (CUS)

**`POST /api/customers`** 고객 등록 (FR-CUS-01). `CUSTOMER_WRITE`. 성공하면 `201`. 처리 스탭은 현재 근무자다 (FR-ACC-10).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 예 | 1~50자 |
| `phone` | string | 예 | `010`으로 시작하는 11자리, 하이픈은 있어도 없어도 된다. `010-0000-0000` 형태로 저장한다. 같은 매장에 있으면 `duplicate` 409 |
| `consents` | string[] | 예 | 동의한 항목(3절 「동의 항목」). `PRIVACY`가 없으면 `invalid` 400 (E3). 동의하지 않은 항목은 넣지 않는다 |
| `consentMethod` | string | 예 | `TABLET` · `PAPER` · `VERBAL`. 등록 때 받은 동의 모두에 쓴다 (`IMPORT`는 CSV 전용) |
| `gender` | string | 예 | `FEMALE` · `MALE`. 없거나 `OTHER`면 `invalid` 400 (F90). 예약 화면 · 마감 카드의 빠른 등록도 보낸다 |
| `birthDate` | string | 아니오 | 생년월일 `YYYYMMDD` 8자리. 실제 있는 날짜, 1900-01-01 ~ 오늘. 빈 문자열은 없음. 틀리면 `invalid` 400 `field: "birthDate"` (F91) |
| `birthYear` | number | 아니오 | 1900 ~ 올해. `birthDate`가 있으면 그 연도를 저장하고 이 값은 쓰지 않는다. 다만 1900 미만이거나 올해보다 크면 `birthDate`가 있어도 `invalid` 400이다. 연도만 있는 기존 고객을 유지할 때만 쓴다 (F91) |
| `preferredLanguage` | string | 아니오 | 3절 「선호 언어」. 화면은 보내지 않는다 (FR-I18N-01 범위 제외, F76). 보내면 지금처럼 저장한다 |
| `acquisitionChannel` | string | 아니오 | 3절 「유입 경로」 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 만든 고객 ID |

- `consents`의 항목마다 동의 이력 행(동의함, 동의 방법, 처리 스탭)을 만든다. 동의하지 않은 항목은 행을 만들지 않으므로 "동의를 받은 적 없음"이 된다 (F19)
- 같은 번호의 삭제된 고객은 번호가 비어 있어 중복으로 보지 않고, 예전 기록과 연결하지 않은 새 고객이 된다 (C12 보완)

**`GET /api/customers`** 고객 목록 · 검색 · 필터 (FR-CUS-02). `CUSTOMER_VIEW`. 삭제된 고객은 나오지 않는다 (FR-CUS-10). 정렬은 최근 등록순.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `q` | string | 아니오 | 숫자 4자리면 휴대폰 뒷자리 일치, 그 밖에는 이름에 포함 |
| `visitCountMin` · `visitCountMax` | number | 아니오 | 총 방문 횟수 범위(가져온 방문 · 주기 계산 제외 방문 포함, FR-CUS-11과 같은 기준). 0 이상, 최소 ≤ 최대 |
| `category` | string | 아니오 | 3절 「시술 카테고리」. 그 카테고리 시술을 받은 적 있는 고객 |
| `predictionStatus` | string | 아니오 | 3절 「예측 상태」. 오늘 기준으로 그 상태인 카테고리가 하나라도 있는 고객. `category`와 함께 주면 그 카테고리의 상태 (FR-PRD-04) |
| `staffId` | number | 아니오 | 가장 최근 방문의 시술 담당 스탭 중 한 명이라도 이 스탭인 고객 |
| `marketingConsent` | boolean | 아니오 | 마케팅 동의 현재 상태(최신 행). `false`는 미동의 · 철회 · 받은 적 없음 |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `name` | string | 이름 |
| `phone` | string | 마스킹한 휴대폰 `010-****-1234` (NFR-04, A4). 전체 번호는 `GET /api/customers/{customerId}/contact` |
| `visitCount` | number | 총 방문 횟수 |
| `lastVisitDate` | string \| null | 마지막 방문일. 방문이 없으면 null |
| `marketingConsent` | boolean | 마케팅 동의 현재 상태 |

- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400
- 돌려준 페이지의 고객마다 조회로 접근 로그에 남긴다. 검색어는 남기지 않는다 (NFR-06, 1장)

**`GET /api/customers/{customerId}`** 고객 상세 (FR-CUS-03 · 04 · 05 · 11). `CUSTOMER_VIEW`. 다른 매장 · 삭제된 고객이면 `not_found` 404. 예약 · 예측 · 히스토리 · 상담 메모 · 동의 · 수신 이력 · 결제 · 연락처 전체는 기능 키가 달라 4절의 각 API로 따로 읽는다 (명세서 2장).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `name` | string | 이름 |
| `phone` | string | 마스킹한 휴대폰 `010-****-1234` (NFR-04, A4). 전체 번호는 `GET /api/customers/{customerId}/contact` |
| `gender` · `birthYear` · `preferredLanguage` · `acquisitionChannel` | string · number · string · string | 등록 때 받은 선택 항목. 없으면 null (`POST /api/customers` 요청 필드) |
| `birthDate` | string \| null | 생년월일 `YYYYMMDD`. 연도만 있는 기존 고객은 null이고 `birthYear`만 있다(화면은 연도만 보인다) (F91) |
| `registeredAt` | string | 등록 일시 |
| `serviceCaution` | string \| null | 시술 주의사항 (FR-CUS-05). 없으면 null |
| `healthCaution` | string \| null | 건강 주의사항 (FR-CUS-05, D7). 없으면 null |
| `noShowCount` | number | 노쇼 예약 수 (C8). 1 이상이면 화면 상단에 표시 |
| `bookingRestricted` | boolean | 예약 제한 여부 (FR-CUS-14, P2) |
| `bookingRestrictionReason` | string \| null | 예약 제한 사유. 제한이 아니면 null |
| `preferenceTags` | object[] | 취향 태그 `{ "category", "tag" }` (FR-CUS-04). 카테고리 · 태그 이름 순. 없으면 빈 배열 |
| `preferenceMemo` | string \| null | 취향 자유 메모 (FR-CUS-04). 없으면 null |
| `visitSummary` | object | 방문 요약 (FR-CUS-11). 아래 표 |

| `visitSummary` 필드 | 타입 | 설명 |
| --- | --- | --- |
| `visitCount` | number | 총 방문 횟수. 주기 계산 제외 방문 · 가져온 방문 포함 (C6, E5) |
| `serviceCount` | number | 총 시술 건수. 한 방문의 시술 항목을 각각 센다 (C6) |
| `firstVisitDate` · `lastVisitDate` | string \| null | 첫 · 마지막 방문일. 방문이 없으면 null |
| `categories` | object[] | 시술 카테고리별 `{ "category", "visitCount", "averageIntervalDays" }`, 3절 「시술 카테고리」 순. 방문한 카테고리만 |
| `menus` | object[] | 시술 메뉴별 `{ "serviceMenuId", "name", "category", "count" }`, 횟수가 많은 순. 한 방문에 여러 메뉴면 메뉴마다 센다 |

- 카테고리 `visitCount`는 그 카테고리 시술이 있는 방문 수다 (주기 계산 제외 방문 포함)
- `averageIntervalDays`는 예측(`customer_prediction`)의 평균 간격과 같은 값이다: 주기 계산 제외 방문을 뺀 최근 5개 간격 평균(반올림, FR-PRD-01). 그 근거 방문이 3회 미만이면 null이고 화면은 "—"로 표시한다
- 메뉴 없는 가져온 방문(A13)은 카테고리마다 `serviceMenuId` · `name`이 null인 행 하나로 모으고, 화면은 "메뉴 미상"으로 표시한다
- 단골 · 세그먼트 같은 라벨은 두지 않는다 (C15)
- 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)

**`GET /api/customers/{customerId}/reservations`** 고객의 예약 목록 (FR-CUS-03). `RESERVATION`. 고객 상세 화면이 공용이어도 이 영역은 "예약 등록 · 수정" 설정을 따른다 (명세서 2장). 상태와 관계없이 모두 넣고, 시작 시각이 늦은 순(같으면 ID가 큰 순)이다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

응답은 3절 페이지 응답이고, 항목 필드는 `GET /api/reservations`의 「예약 필드」(`id` · `status` · `startAt` · `minutes` · `staff` · `consultFirst` · `channel` · `customer` · `services`)에 예약 메모 `memo`(string | null, `GET /api/reservations/{reservationId}`의 `memo`와 같음)를 더한 것이다 (결정 F66).

- 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06, 예약 상세와 같음, F66)
- 다른 매장 · 없는 · 삭제된 고객이면 `not_found` 404
- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400

**`GET /api/customers/{customerId}/predictions`** 카테고리별 예측 (FR-PRD-02 · 03 · 04, FR-CUS-03). `INSIGHT`. 고객 상세 화면이 공용이어도 이 영역은 "인사이트" 설정을 따른다 (A3 보완). 다른 매장 · 삭제된 고객이면 `not_found` 404 (삭제하면 예측도 지운다, FR-CUS-10).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `predictions` | object[] | 그 고객이 받은 적 있는 시술 카테고리마다 한 행, 3절 「시술 카테고리」 순서. 방문이 없으면 빈 배열 |

| `predictions` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `category` | string | 3절 「시술 카테고리」 |
| `status` | string \| null | 오늘(Asia/Seoul) 기준 3절 「예측 상태」. 다음 예약(오늘 이후 확정 예약, 아직 완료되지 않은 오늘 예약 포함)에 이 카테고리 시술이 있으면 관리 대상이 아니라 null이다. 단 예측 없음은 다음 예약이 있어도 `NO_PREDICTION`이다 (FR-PRD-04) |
| `lastServiceDate` | string \| null | 이 카테고리 마지막 시술일 (주기 계산 제외 방문은 뺌). 예측 없음이면 null |
| `startDate` · `endDate` | string \| null | 예측 기간 (방문 리듬 타임라인의 예측 기간, FR-CUS-03). 예측 없음이면 null. 종료 신호면 둘 다 종료 신호 방문일 |
| `averageIntervalDays` | number \| null | 평균 간격(최근 5개 간격 평균). `defaultCycleBased`가 true면 시술 기본 주기 최대값. 예측 없음이면 null |
| `basisVisitCount` | number | 근거 방문 수 "방문 n회" (주기 계산 제외 방문은 세지 않음) |
| `defaultCycleBased` | boolean | 근거 방문이 1~2회라 "시술 평균 주기 기준"으로 표시할지 (FR-PRD-03) |
| `endSignal` | boolean | 종료 신호 예측인지 (FR-PRD-01 ②) |
| `handlingMark` | string \| null | 3절 「처리 표시」 `CONTACTED` · `ON_HOLD` · `CLOSED`. 없으면 null (FR-PRD-07, F55) |
| `handlingMarkedAt` | string \| null | 처리 표시 시각. 표시가 없으면 null |

- 관리 종료(`CLOSED`) 행도 나온다. 고객 상세에서 확인하고 처리 표시 API로 지운다 (F55)
- 모든 방문이 주기 계산 제외인 카테고리도 행이 있고 `status`는 `NO_PREDICTION`, 예측 칸은 null, `basisVisitCount`는 0이다 (FR-PRD-01 ①)

**`GET /api/customers/{customerId}/contact`** 연락처 전체 (명세서 2장 「고객 연락처 전체 보기」, A4). `CONTACT_FULL` (기본 PIN, 토글 가능). 다른 응답은 모두 마스킹한 번호를 주고, 전체 번호는 이 API로만 준다 (NFR-04).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `phone` | string | 전체 휴대폰 번호 `010-0000-0000` |

- PIN으로 잠겨 있는데 PIN 인증이 없거나 만료됐으면 `pin_required` 403이고 번호를 주지 않는다. 공용으로 바꾸면 바로 PIN 없이 된다 (FR-ACC-05)
- 다른 매장 · 삭제된 고객이면 `not_found` 404
- 조회는 접근 로그에 남긴다. 잠긴 상태면 PIN 인증 스탭, 공용이면 현재 근무자로 기록한다 (NFR-06, ARCHITECTURE 6장 「기록에 남는 사람」)

**`PATCH /api/customers/{customerId}`** 고객 기본 정보 수정 (명세서 2장 「고객 기본 정보 수정」). `CUSTOMER_EDIT` (기본 PIN, 토글 가능). 성공하면 `204`. `POST /api/customers`의 기본 정보 칸을 통째로 보내고, 빠진 선택 칸은 비운다. 다만 `phone` · `preferredLanguage`는 빠지면(없음 · null) 지금 값을 그대로 둔다 (F78). 주의사항 · 취향 · 동의 · 예약 제한은 이 API로 바꾸지 않는다 (각 API).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` · `birthDate` · `birthYear` · `acquisitionChannel` | | | `POST /api/customers`와 같다. `birthDate`가 빠지면 생년월일을 비우고 `birthYear`를 저장한다 (F91) |
| `gender` | string \| null | 아니오 | 3절 「성별」. 빠지면 비운다. `OTHER`도 받는다 (기존 고객 수정, F90) |
| `phone` | string \| null | 아니오 | 없거나 null이면 지금 번호를 그대로 둔다(화면은 전체 번호를 조회하지 않는다, F78). 보내면 `POST /api/customers`와 같은 형식이고, 매장 안 다른 고객과 같으면 `duplicate` 409 (자기 번호는 그대로 둬도 된다) |
| `preferredLanguage` | string \| null | 아니오 | 없거나 null이면 지금 값을 그대로 둔다 (F76 ①, F78). 보내면 3절 「선호 언어」 |

- 다른 매장 · 삭제된 고객이면 `not_found` 404
- 수정은 접근 로그에 남긴다. 잠긴 상태면 PIN 인증 스탭, 공용이면 현재 근무자로 기록한다 (NFR-06, ARCHITECTURE 6장 「기록에 남는 사람」)

**`PUT /api/customers/{customerId}/cautions`** 시술 · 건강 주의사항 (FR-CUS-05, D7). `CUSTOMER_WRITE`. 성공하면 `204`. 두 칸을 통째로 보내고, null · 빈 문자열 · 공백만이면 그 칸을 지운다. 앞뒤 공백은 뺀다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `serviceCaution` | string \| null | 아니오 | 시술 주의사항. 1,000자 이하 |
| `healthCaution` | string \| null | 아니오 | 건강 주의사항. 1,000자 이하. 건강 정보 동의(`HEALTH`)의 현재 상태가 동의일 때만 넣을 수 있다 |

- 건강 정보 동의를 받은 적 없거나 철회한 고객에 `healthCaution` 값을 보내면 `consent_required` 409이고 두 칸 모두 바뀌지 않는다. 지우기(null)는 동의 없이도 된다
- 다른 매장 · 삭제된 고객이면 `not_found` 404, 1,000자를 넘으면 `invalid` 400
- 수정은 접근 로그에 남긴다 (NFR-06)

**`PUT /api/customers/{customerId}/preferences`** 취향 태그 · 자유 메모 (FR-CUS-04). `CUSTOMER_WRITE`. 성공하면 `204`. 태그 목록과 메모를 통째로 보낸다 (빈 목록이면 태그를 모두 지운다).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `tags` | object[] | 예 | `{ "category", "tag" }`, 50개까지. 고객 상세 `preferenceTags`와 같은 모양 |
| `tags[].category` | string | 예 | 3절 「시술 카테고리」 |
| `tags[].tag` | string | 예 | 앞뒤 공백을 뺀 1~50자. 같은 카테고리에 대소문자만 다른 태그가 여럿이면 처음 것만 남긴다 |
| `memo` | string \| null | 아니오 | 취향 자유 메모, 1,000자 이하. null · 빈 문자열 · 공백만이면 지운다 |

- 다른 매장 · 삭제된 고객이면 `not_found` 404, 칸 규칙을 어기면 `invalid` 400

**`GET /api/preference-tags?category=`** 매장에서 쓴 취향 태그 (FR-CUS-04, F3). `CUSTOMER_VIEW`. 세션 매장 고객들의 태그를 그 카테고리 안에서 중복 없이 이름 순으로 준다. 페이징 없음.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `category` | string | 예 | 3절 「시술 카테고리」. 없거나 값이 아니면 `invalid` 400 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `tags` | string[] | 태그 이름. 없으면 빈 배열 |

**`GET /api/customers/{customerId}/history`** 시술 히스토리북 (FR-CUS-07, C6, A13, F1). `CUSTOMER_VIEW`. 다른 매장 · 삭제된 고객이면 `not_found` 404. 방문 최신순(방문일 내림차순)으로 페이지를 나눈다. 결제 금액은 넣지 않는다 (`GET /api/customers/{customerId}/payments`).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `visitId` | number | 방문 ID |
| `visitDate` | string | 방문일 |
| `serviceCount` | number | 시술 건수 ("방문 1회 · 시술 n건", C6) |
| `services` | object[] | 실제 시술(visit_service, A13), 저장한 순서 |
| `photos` | object[] | 사진, 올린 순서. 사진 동의(`PHOTO`) 최신 행이 동의가 아니면 빈 배열 |
| `notes` | object[] | 방문 메모(visit_note, F1), 작성한 순서 |
| `imported` | boolean | CSV로 가져온 방문이면 true. 방문 수정(`PATCH /api/visits/{visitId}`)은 `conflict` 409라 화면이 수정 버튼을 두지 않는다(F25). 삭제는 되돌릴 예약이 없어 방문만 지운다(F8) (F77) |

| `services` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `category` | string | 3절 「시술 카테고리」 |
| `menuName` | string \| null | 시술 메뉴 이름. 가져온 방문은 null이고 화면은 "메뉴 미상"으로 보인다 (A13) |
| `staff` | object \| null | 담당 스탭 `{ "id", "name" }`. 가져온 방문이면 null |
| `serviceMenuId` | number \| null | 시술 메뉴 ID. 가져온 방문이면 null. 방문 수정(`PATCH /api/visits/{visitId}`)의 `services`를 채우는 값이다 (F77) |
| `cycleExcluded` | boolean | 이번 시술 주기 계산 제외 (FR-VIS-05). 방문 수정 화면이 지금 값을 보여 주는 데 쓴다 (F77) |

- `services`는 **방문 전체**의 실제 시술이다(같은 날 여러 예약을 마감해 한 방문이 된 경우 그 예약들의 시술 모두, C6). 방문 수정은 이 목록 전체를 보내야 다른 예약의 시술이 지워지지 않는다 (F77)

| `photos` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `photoId` | number | 사진 ID |
| `url` | string | 서명 URL (`GET /api/photos/{photoId}/file`, 발급 뒤 5분 만료, NFR-07) |
| `uploadedAt` | string | 올린 시각 |

| `notes` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `noteId` | number | 방문 메모 ID |
| `content` | string | 내용 |
| `staff` | object | 작성 스탭 `{ "id", "name" }` |
| `createdAt` | string | 작성 시각 |

- 사진만 모아 보는 갤러리는 화면이 방문마다의 `photos`를 모아 보여 준다
- 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)

**`POST /api/customers/{customerId}/consult-notes`** 상담 메모 작성 (FR-CUS-06). `CUSTOMER_WRITE`. 성공하면 `201`. 작성 스탭은 현재 근무자, 작성 시각은 서버 시각이다 (FR-ACC-10, D6).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `content` | string | 예 | 1~2,000자. 공백만이면 `invalid` 400 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `noteId` | number | 만든 메모 ID (수정 · 삭제 `PATCH` · `DELETE /api/consult-notes/{noteId}`의 대상) |

**`GET /api/customers/{customerId}/consult-notes`** 상담 메모 목록 (FR-CUS-06). `CUSTOMER_VIEW`. 최신 작성순(같으면 ID가 큰 순).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

응답은 3절 페이지 응답이다.

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `noteId` | number | 메모 ID |
| `content` | string | 내용 |
| `staff` | object | 작성 스탭 `{ "id", "name" }`. 삭제한 스탭도 그대로 보여준다 |
| `writtenAt` | string | 작성 일시 |

- 두 API 모두 다른 매장 · 삭제된 고객이면 `not_found` 404
- 목록 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)

**`PATCH /api/consult-notes/{noteId}`** 상담 메모 수정 · **`DELETE /api/consult-notes/{noteId}`** 삭제 (FR-CUS-06, C5). `CUSTOMER_EDIT` (기본 PIN, 토글 가능). 둘 다 성공하면 `204`.

| 요청 필드 (`PATCH`) | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `content` | string | 예 | 작성과 같다 (1~2,000자) |

- 수정은 내용만 바꾸고, 작성 스탭 · 작성 시각은 처음 값 그대로다
- `DELETE`는 본문 없음
- 다른 매장 · 없는 메모면 `not_found` 404
- 수정 · 삭제는 그 메모의 고객에 대한 수정 · 삭제로 접근 로그에 남긴다. 잠긴 상태면 PIN 인증 스탭, 공용이면 현재 근무자 (NFR-06, ARCHITECTURE 6장 「기록에 남는 사람」)

**`GET /api/customers/{customerId}/consents`** 동의 현재 상태와 이력 (FR-CUS-09). `CUSTOMER_VIEW`. 다른 매장 · 삭제된 고객이면 `not_found` 404 (삭제하면 동의 이력도 지운다, C12).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `current` | object[] | 항목별 현재 상태. 3절 「동의 항목」 다섯 개가 그 순서로 모두 들어간다 |
| `history` | object[] | 동의 이력 전체, 기록한 순서(오래된 것부터) |

| `current` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `item` | string | 3절 「동의 항목」 |
| `agreed` | boolean | 그 항목 최신 이력 행의 여부. 받은 적 없으면 false |
| `recordedAt` | string \| null | 최신 이력 행의 일시. 받은 적 없으면 null (F19 "동의를 받은 적 없음"과 철회를 이 값으로 구분) |

| `history` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `consentId` | number | 이력 행 ID (정정 `POST /api/consents/{consentId}/corrections`의 대상) |
| `item` | string | 3절 「동의 항목」 |
| `agreed` | boolean | 동의면 true, 철회면 false |
| `recordedAt` | string | 일시 |
| `staff` | object \| null | 처리 스탭 `{ "id", "name" }`. 가상 휴대폰 [수신거부]처럼 스탭 없이 들어온 철회면 null |
| `method` | string \| null | 3절 「동의 방법」. 스탭 없이 들어온 철회 행과, 그 행을 고친 정정 행(바로 앞에 같은 동의 상태의 행이 없을 때)은 null일 수 있다 |
| `withdrawalPath` | string \| null | 3절 「철회 경로」. 철회 행에만 있고 동의 행은 null |
| `correctsConsentId` | number \| null | 정정 행이면 고친 이력 행 ID, 아니면 null (결정 F44). 정정 행의 `recordedAt`은 처리 시각이 아니라 효력 일시다 |

- 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)

**`POST /api/customers/{customerId}/consents`** 동의 받기 · 철회 (FR-CUS-09, FR-CMP-11, E8). `CONSENT`(공용 고정). 요청 하나에 항목 하나다. 성공하면 `201`과 `{ "id": number }`(만든 이력 행 ID). 이력 행을 하나 더 쌓고 그 행이 그 항목의 현재 상태가 된다. 처리 스탭은 현재 근무자다 (FR-ACC-10).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `item` | string | 예 | 3절 「동의 항목」. `PRIVACY` 철회는 받지 않는다: `invalid` 400, 고객 삭제(FR-CUS-10)로 처리한다 (결정 F42) |
| `agreed` | boolean | 예 | 동의면 true, 철회면 false |
| `method` | string | 예 | 3절 「동의 방법」의 `TABLET`(태블릿 본인 체크) · `PAPER` · `VERBAL`. `IMPORT`는 CSV 등록에서만 쓰므로 `invalid` 400 |
| `withdrawalPath` | string | 아니오 | 3절 「철회 경로」. 철회에만 쓰고 기본 `DIRECT`. `UNSUBSCRIBE`(스탭이 수신 거부를 직접 처리, FR-CMP-11)는 `MARKETING`에만 된다. 동의에 보내면 `invalid` 400 |

- 지금 상태와 같아도 행을 쌓는다. 다시 받은 동의는 그 일시가 새 동의일이다 (D1)
- 철회의 부수효과는 같은 트랜잭션에서 한다. `PHOTO`는 그 고객의 사진 행을 지우고 파일은 커밋 뒤에 지운다 (F16). `HEALTH`는 건강 주의사항만 비운다(시술 주의사항은 유지). `MARKETING`은 그 뒤의 대상 계산 · 발송 재검사(F7)에서 바로 빠진다
- 건강 주의사항 저장(`PUT /api/customers/{customerId}/cautions`)과 `HEALTH` 철회는 같은 고객 행 잠금으로 차례를 정해, 철회 뒤에 건강 주의사항이 남지 않게 한다
- 철회 경로 `UNSUBSCRIBE`로 `MARKETING`을 철회하면 수신 거부 처리 안내가 자동 발송된다. 가상 휴대폰의 수신 거부(`POST /api/virtual-phone/unsubscribe`)와 같은 로직이다. 그 전에 이미 수신 거부 상태였으면 이력만 쌓고 안내는 다시 보내지 않는다 (FR-CMP-11, F48)
- 다른 매장 · 삭제된 고객이면 `not_found` 404. 규칙을 어기면 `invalid` 400이고 `details`에 칸별 사유가 들어간다
- 그 고객에 대한 수정으로 접근 로그에 남긴다 (NFR-06)

**`POST /api/consents/{consentId}/corrections`** 잘못 입력한 동의 정정 (FR-CUS-09, E8, 결정 F44). `CUSTOMER_EDIT`(기본 PIN). 성공하면 `201`과 `{ "id": number }`(정정 행 ID). 처리 스탭은 잠긴 상태면 PIN 인증 스탭, 공용이면 현재 근무자다 (ARCHITECTURE 6장).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `agreed` | boolean | 예 | 올바른 동의 여부. 고칠 행과 같은 값이면 `invalid` 400 |

- 원래 행은 고치지 않고 새 이력 행을 쌓는다. 새 행의 `correctsConsentId`가 고친 행이다
- 그 고객 · 항목의 최신 행만 고칠 수 있다. 아니면 `conflict` 409. `PRIVACY`는 고칠 수 없다: `invalid` 400 (F42)
- 새 행의 일시 · 동의 방법 · 철회 경로: 고친 행 바로 앞 행이 `agreed`와 같으면 그 행의 값을 되살리고, 아니면 고친 행의 일시 · 동의 방법을 쓰고 철회 경로는 비운다("받은 적 없음", F19). 그래서 정정이 재확인 주기(D1)를 처리 시각으로 다시 시작하지 않는다
- 정정으로 `PHOTO` · `HEALTH`가 꺼지면 철회와 같이 사진 · 건강 주의사항을 지운다. `MARKETING`이 꺼지면 그 뒤의 대상 계산 · 발송 재검사에서 바로 빠진다. 동의 받기 · 철회와 같은 고객 행 잠금을 쓴다
- 다른 매장 · 없는 동의 이력, 삭제된 고객이면 `not_found` 404
- 그 고객에 대한 수정으로 접근 로그에 남긴다 (NFR-06)

**`POST /api/visits/{visitId}/photos`** 시술 사진 업로드 (FR-CUS-08, C4). `CUSTOMER_WRITE`. `multipart/form-data`의 칸 `file`에 사진 한 장을 보낸다. 성공하면 `201`과 `{ "id": number }`(사진 ID). 마감 카드에서는 마감 저장 응답의 방문 ID로 사진마다 부른다 (F9).

- 형식은 파일 앞 바이트로 판단해 JPG · PNG만 받는다. 파일 이름 · `Content-Type`은 보지 않는다 (NFR-08). 그 밖의 형식 · 빈 파일 · 그 방문의 11번째 사진은 `invalid` 400이고 `details`에 `field: "file"`. 10MB 초과나 `file` 칸이 없는 요청도 `invalid` 400이지만 `details`가 없다
- 그 방문 고객의 사진 동의(`PHOTO`) 최신 행이 동의가 아니면 `consent_required` 409
- 고객 없음으로 마감한 방문이면 `conflict` 409 (FR-PAY-04, E3)
- 다른 매장 · 없는 방문, 삭제된 고객의 방문이면 `not_found` 404
- 파일은 서버가 만든 무작위 키로 비공개 저장소에 둔다 (F16). 저장소에 먼저 쓰고, DB가 롤백되면 그 파일을 지운다. 사진 동의 철회(`POST /api/customers/{customerId}/consents`)와 같은 고객 행 잠금으로 차례를 정해 철회 뒤에 사진이 남지 않게 한다
- 그 방문 고객에 대한 수정으로 접근 로그에 남긴다 (NFR-06)

**`GET /api/photos/{photoId}/file?expires=&signature=`** 사진 파일 (NFR-07, F16). 권한은 기능 키 대신 매장 로그인 + 서명 URL이다. URL은 사진을 보여 주는 API(시술 히스토리북 등)가 권한 · 사진 동의를 확인한 뒤 만들어 응답에 담고, 화면은 그 URL을 그대로 `<img src>`에 쓴다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `expires` | number | 예 | 만료 시각(Unix 초). 발급 뒤 5분 |
| `signature` | string | 예 | 사진 ID · 매장 ID · `expires`의 HMAC-SHA256 서명 (Base64 URL) |

- 성공하면 `200`이고 본문은 파일 그대로다. `Content-Type`은 파일 앞 바이트로 정한다 (`image/jpeg` · `image/png` · `image/gif`, 그 밖에는 `application/octet-stream`)
- 서명이 틀리거나 만료됐거나, 세션 매장과 서명 매장이 다르거나, 다른 매장 · 없는 사진이거나, 저장소에 파일이 없으면 모두 `not_found` 404다. 어느 쪽인지 알려 주지 않는다. 만료된 사진은 화면이 그 사진을 보여 주는 API를 다시 불러 새 URL을 받는다
- `expires` · `signature`가 없거나 `expires`가 숫자가 아니면 `invalid` 400이다 (서명 검사 이전)
- 로그인하지 않았으면 `unauthorized` 401

**`GET /api/customers/{customerId}/messages`** 수신 이력 · 캠페인 연결 기록 (FR-CUS-03, FR-ANL-04). `CAMPAIGN_VIEW`. 고객 상세 화면이 공용이어도 이 영역은 "캠페인 목록·결과 조회" 설정을 따른다 (명세서 2장). 다른 매장 · 삭제된 고객이면 `not_found` 404. 그 고객이 **받은** 메시지(발송 성공 `SENT`)만, 종류(광고 · 수신 거부 처리 안내 · 동의 재확인 안내)와 상관없이 받은 시각 최신순으로 준다. 대기 · 실패 · 대조군 행은 넣지 않는다 (결정 F37). 결제 금액은 `GET /api/customers/{customerId}/payments`다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

응답은 3절 페이지 응답이다.

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `messageId` | number | 발송 기록 ID (귀속 발송 ID, F15) |
| `kind` | string | 3절 「발송 메시지 종류」 |
| `receivedAt` | string | 받은 시각(3절, 발송 결과 시각) |
| `campaign` | object \| null | `{ "id": number, "name": string }`. 수신 거부 처리 안내면 null (FR-CMP-11) |
| `category` | string \| null | 3절 「시술 카테고리」. 광고 캠페인의 카테고리이고, 수신 거부 처리 안내 · 동의 재확인 안내면 null (E7) |
| `reservations` | object[] | 이 발송이 귀속된 예약 `{ "id": number, "startAt": string, "status": string }`, 시작 시각 순. 예약이 나중에 취소 · 노쇼돼도 남고 `status`로 보인다 (FR-ANL-01). 다음 예약이 같은 발송을 이어받으면 둘 다 나온다 (FR-VIS-04). 없으면 빈 배열 |
| `visits` | object[] | 이 발송이 귀속된 방문 `{ "id": number, "visitDate": string }`, 방문일 순. 없으면 빈 배열 |

- 귀속 판정은 퍼널(`GET /api/campaigns/{campaignId}/funnel`)과 같다: 예약 시술 · 방문 시술의 귀속 발송 ID(F15)가 이 광고 메시지이고 그 시술이 같은 카테고리인 것 (A8, E7). 귀속된 예약에서 생긴 방문은 방문일이 귀속 기간 밖이어도 나온다 (F33). CSV로 가져온 방문은 빠진다 (FR-CUS-13). 재예약 고객으로 좁히지 않는다 (F35는 퍼널에만). 안내 메시지는 카테고리가 없어 두 배열이 늘 비어 있다
- 수신 번호 · 본문은 넣지 않는다. 결제 금액(`SALES_ANALYTICS`)은 이 응답에 넣지 않는다 (명세서 2장)
- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400
- 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)

**`GET /api/customers/{customerId}/payments`** 결제 금액 이력 (FR-ANL-04). `SALES_ANALYTICS`. 고객 상세 화면이 공용이어도 이 영역은 "매출·성과 분석 조회" 설정을 따르고, 이 키는 원장 PIN으로 고정이라 원장 PIN 인증이 없으면 `owner_pin_required` 403이다 (F95, 명세서 2장, Keepsy #572). 다른 매장 · 삭제된 고객이면 `not_found` 404. 정렬은 결제 시각 최신순. 취소된 결제도 이력으로 남아 있으므로 빼지 않고 `canceled`로 표시한다 (명세서 5장 payment, F8).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

응답은 3절 페이지 응답이다.

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `paymentId` | number | 결제 ID (결제 수정 · 취소 `PATCH /api/payments/{paymentId}` · `POST /api/payments/{paymentId}/cancel`의 대상) |
| `paidAt` | string | 결제 시각 |
| `amount` | number | 금액(원). 취소된 결제도 취소 전 금액 그대로 |
| `method` | string | 3절 「결제 수단」 |
| `canceled` | boolean | 취소 여부 (FR-PAY-02, F8) |
| `reservationId` | number | 결제를 등록한 예약 ID (FR-VIS-02) |
| `visitId` | number \| null | 결제가 붙은 방문 ID. 방문 삭제(마감 되돌리기)로 취소된 결제면 null (F8) |

- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400
- 조회는 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)

**`GET /api/customers/{customerId}/deletion-preview`** 삭제 전 확인 (FR-CUS-10, C12). `OWNER_PIN`. 다른 매장 · 삭제된 고객이면 `not_found` 404.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `cancelReservationCount` | number | 삭제하면 자동 취소될 확정 예약 수. 시작 시각과 관계없이, 마감 안 된 지난 예약도 센다 |

**`DELETE /api/customers/{customerId}`** 고객 삭제(파기) (FR-CUS-10 · 12, C12). `OWNER_PIN`. 본문 없음, 성공하면 `204`. 화면은 삭제 전 확인을 보인 뒤 부른다. 한 트랜잭션으로 처리한다.

- 고객 행은 남기고 이름 · 휴대폰 · 성별 · 출생 연도 · 생년월일 · 선호 언어 · 시술/건강 주의사항 · 취향 메모 · 예약 제한 사유를 비운 뒤 상태를 `DELETED`로 바꾼다
- 상담 메모 · 취향 태그 · 동의 이력 · 사진(저장소 파일은 커밋 뒤) · 현재 예측 · 그 고객 방문의 방문 메모(F61)를 지운다. 예측 스냅샷 · 결제 · 방문 · 시술 항목은 남긴다
- 캠페인 메시지의 수신 번호 · 치환 본문과 예약 메모를 비우고, 남아 있는 확정 예약을 모두 취소한다
- 같은 번호로 다시 등록하면 예전 기록과 잇지 않고 새 고객이 된다 (C12 보완)
- 다른 매장 · 이미 삭제된 고객이면 `not_found` 404
- 삭제로 접근 로그에 남긴다 (NFR-06, 백업 복구 뒤 다시 삭제할 기준)

**`GET /api/customers/retention-expired`** 파기 대상 목록 (FR-CUS-12, D3, B6). `OWNER_PIN`. 기준일 + 보관 기간(매장 설정 `retentionYears`, FR-SET-06)이 오늘(Asia/Seoul)보다 이전인 정상 고객을 기준일이 오래된 순으로 준다. 삭제는 `DELETE /api/customers/{customerId}`로 한다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `name` | string | 고객 이름 |
| `phone` | string | 마스킹한 번호 `010-****-1234` (NFR-04) |
| `baseDate` | string | 기준일 |
| `baseKind` | string | 기준일의 종류: `VISIT`(마지막 방문일) · `RESERVATION`(방문이 없으면 상태와 상관없이 마지막 예약 시작일) · `REGISTERED`(예약도 없으면 등록일) |

**`POST /api/customers/import`** CSV 고객 일괄 등록 (FR-CUS-13, B4, 결정 F4 · F5 · F50). `CUSTOMER_WRITE`. `multipart/form-data`. 동기 처리이고 성공하면 `200`과 결과 요약. 한 트랜잭션이라 서버 오류면 파일 전체가 롤백된다 (F4). 화면은 처리 중 표시를 하고 중복 제출을 막는다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `file` | file | 예 | CSV 2MB(2,097,152바이트) 이하, 데이터 3,000행(헤더 제외) 이하. 따옴표 안 줄바꿈은 행으로 세지 않는다 |
| `consentConfirmed` | boolean | 예 | "파일의 고객은 매장이 개인정보 수집·이용 동의를 이미 받았습니다" 확인. true가 아니면 `invalid` 400 |

- 첫 줄은 헤더 `이름,휴대폰,성별,생년월일,메모,방문일,시술카테고리` (F91. 예전 `출생연도` 열은 정의되지 않은 헤더). 이름 · 휴대폰은 필수 열, 나머지는 빼도 된다. 순서는 상관없고 헤더 이름으로 찾는다
- 인코딩은 UTF-8(BOM 허용)로 읽고, 실패하면 CP949로 다시 읽는다. 서비스 템플릿은 UTF-8 BOM이다
- 쉼표로 나누고, 따옴표 안 쉼표 · 줄바꿈, 이스케이프한 큰따옴표(`""`), CRLF · LF를 받는다
- 파일 단위 `invalid` 400 (아무것도 저장하지 않음): `consentConfirmed` 없음 · false, 빈 파일, 크기 · 행 수 초과, 두 인코딩 모두 읽지 못함, 중복 · 필수 누락 · 정의되지 않은 헤더
- 처리 중에 다른 요청(고객 등록 · 다른 가져오기)이 같은 번호의 고객을 먼저 저장하면 `duplicate` 409이고 파일 전체를 되돌린다 (아무것도 저장하지 않음). 다시 올리면 그 번호는 기존 고객으로 처리된다 (F63)

| 열 | 필수 | 값 |
| --- | --- | --- |
| `이름` | 예 | 1~50자 |
| `휴대폰` | 예 | 고객 등록(`POST /api/customers`)과 같은 형식, `010-0000-0000`으로 맞춘다 |
| `성별` | 아니오 | `여성` · `남성` · `기타` (3절 「성별」 `FEMALE` · `MALE` · `OTHER`) |
| `생년월일` | 아니오 | `YYYYMMDD` 8자리, 실제 있는 날짜, 1900-01-01 ~ 오늘 (`POST /api/customers` `birthDate`와 같다, F91) |
| `메모` | 아니오 | 2,000자 이하. 상담 메모로 저장하고 작성 스탭은 현재 근무자. 같은 고객에 내용이 완전히 같은 상담 메모가 있으면 만들지 않는다 (F5). 공백만이면 없음 |
| `방문일` | 아니오 | `YYYY-MM-DD`, 오늘(Asia/Seoul) 이전 · 오늘 |
| `시술카테고리` | 아니오 | 사용 중인 시술 카테고리(3절)의 이름. 기본 카테고리는 `네일` · `속눈썹` · `왁싱` · `반영구` · `기타`이고, 업종(F72)에서 끄거나 지운 카테고리 이름은 그 행의 오류다 (F89, Keepsy #536). 방문일과 둘 다 있거나 둘 다 없어야 한다 |

- 비어 있는 선택 값은 없음으로 본다. 행 검사에 걸린 행은 고객 · 방문 · 시술 · 동의 · 상담 메모를 하나도 만들지 않고 건너뛴다
- 새 고객: 개인정보 수집 · 이용 동의(`PRIVACY`)를 동의 방법 `IMPORT`로 기록하고, 마케팅 수신 동의는 행을 만들지 않아 미동의다 (F19)
- 기존 고객(매장 안 같은 번호의 정상 고객): 이름 · 성별 · 생년월일 · 동의를 바꾸지 않고 방문 · 상담 메모만 더한다. 삭제된 고객은 번호가 없어 새 고객이 된다 (C12). 파일 안에 같은 번호가 여러 행이면 처음 정상 행으로 만들고 다음 행은 기존 고객처럼 처리한다
- 방문 (한 행 = 방문 1건): 그날 방문이 없으면 출처 `IMPORT` 방문과 메뉴 없는 시술(카테고리만, A13)을 만든다. 그날 매장 방문(`NORMAL`)이 있으면 카테고리와 관계없이 건너뛰고 그 방문을 고치지 않는다. 그날 가져온 방문(`IMPORT`)이 있으면 같은 카테고리는 건너뛰고 다른 카테고리만 시술을 더한다 (C6). 방문 · 시술이 더해진 고객만 예측을 다시 계산한다
- 가져온 방문은 예측 · 방문 요약(FR-CUS-11)에 들어가고 매출 · 캠페인 귀속에서는 빠진다. 방문 수정은 `conflict` 409다 (F25)

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `createdCustomers` | number | 새로 만든 고객 수 |
| `addedVisits` | number | 새 방문을 만들거나 가져온 방문에 새 카테고리 시술을 더한 행 수 |
| `addedNotes` | number | 새로 만든 상담 메모 수 |
| `skippedDuplicates` | number | 고객 · 방문 · 시술 · 상담 메모를 하나도 더하지 않은 정상 행 수 |
| `errorCount` | number | 행 검사에 걸린 행 수 |
| `errors` | object[] | `{ "row": number, "reason": string }`, 행 번호 오름차순. 행 번호는 헤더가 1행, 첫 데이터가 2행(따옴표 안 줄바꿈은 세지 않음). 한 행에 사유가 여럿이어도 항목은 하나 |

- 항목은 따로 센다. 한 행에서 고객 · 방문 · 상담 메모가 모두 생기면 각각 1씩 늘어 합이 행 수와 같지 않을 수 있다. 같은 파일을 다시 올리면 `createdCustomers` · `addedVisits` · `addedNotes`가 0이다

**`PUT /api/customers/{customerId}/booking-restriction`** 예약 제한 켜기 · 끄기와 사유 (FR-CUS-14, C8, 결정 F53). `OWNER_PIN`. 성공하면 `204`. 제한 여부와 사유를 통째로 바꾼다. 이 API를 부르는 설정 화면은 최종 MVP에 없다(F80 ①). API · 예약 등록 때 검사 · 고객 상세의 제한 표시는 동작한다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `restricted` | boolean | 예 | 예약 제한 여부 |
| `reason` | string \| null | `restricted`가 true면 예 | 앞뒤 공백을 떼고 1~200자. `restricted`가 false면 무시하고 사유를 비운다 |

- 같은 상태로 다시 보내도 된다. 제한을 유지한 채 사유만 바꿀 때도 이 API를 쓴다
- 제한을 걸어도 이미 잡힌 확정 예약은 취소 · 변경하지 않는다. 새 예약 등록(`POST /api/reservations`)만 원장 PIN이 필요해진다 (F53)
- 노쇼 횟수로 자동 제한하지 않는다. 원장이 고객 상세의 `noShowCount`를 보고 판단한다 (C8)
- `restricted` 누락, 사유 누락 · 공백만 · 200자 초과면 `invalid` 400. 다른 매장 · 없는 · 삭제된 고객이면 `not_found` 404
- 수정으로 접근 로그에 남긴다. 기록 스탭은 원장 PIN 인증 스탭 (NFR-06)
- 고객 상세(`GET /api/customers/{customerId}`)의 `bookingRestricted` · `bookingRestrictionReason`에 바로 반영된다

### 예약 (RSV)

**`GET /api/reservations`** 기간 예약 · 주간 캘린더 · 일간 보기 (FR-RSV-02 · 05). 기능 키 `RESERVATION`. 페이징 없음 (F13).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `from` · `to` | string | 예 | 날짜(3절, Asia/Seoul). `to`를 포함하고 `from` ≤ `to`, 최대 7일. 주간은 일요일부터 7일(F98, F10 변경, Keepsy #575), 일간은 `from` = `to` |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `reservations` | object[] | 시작 시각이 기간 안인 예약, 시작 시각 순. 취소 · 노쇼도 포함하고 화면이 `status`로 거른다 |

| 예약 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 예약 ID |
| `status` | string | 예약 상태(3절) |
| `startAt` | string | 시작 시각(3절 시각 형식) |
| `minutes` | number | 소요 시간(분) |
| `staff` | object | 담당 스탭 `{ "id": number, "name": string }`. 스탭별 열은 화면이 이 값으로 묶는다 |
| `consultFirst` | boolean | [상담 후 진행] (A13) |
| `channel` | string | 예약 경로(3절) |
| `customer` | object \| null | `{ "id": number, "name": string \| null }`. null이면 고객 없는 예약이라 화면은 예약 경로와 예정 시술로 표시한다 (E3). 연락처는 넣지 않는다 |
| `services` | object[] | 예정 시술 `{ "serviceMenuId": number, "name": string }`, 등록 순 |

- `from` · `to`가 없거나 날짜가 아니거나, `from` > `to`이거나 7일을 넘으면 `invalid` 400

**`GET /api/reservations/available-times`** 예약 가능한 시작 시각 (FR-RSV-04). 기능 키 `RESERVATION`.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `staffId` | number | 예 | 담당 스탭. 다른 매장 스탭이면 `not_found` 404, 삭제한 스탭이면 `invalid` 400 (FR-ACC-04) |
| `date` | string | 예 | 날짜 (`YYYY-MM-DD`) |
| `minutes` | number | 예 | 소요 시간. 30분 단위가 아니면 `invalid` 400 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `startTimes` | string[] | 고를 수 있는 시작 시각(3절 시각 형식), 이른 순. 영업시간 밖 · 휴무일 · 확정 · 완료 예약과 겹치는 시각은 빠진다. 없으면 빈 배열 (C7) |

**`POST /api/reservations`** 예약 등록 (FR-RSV-01). 기능 키 `RESERVATION`. 성공하면 `201`이고 상태는 `CONFIRMED`다. 저장할 때 서버가 겹침을 다시 검사하고, 동시에 같은 시간을 잡으면 하나만 저장한다 (1절).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `customerId` | number \| null | 아니요 | null이면 고객 없는 예약 (E3). 다른 매장 · 삭제된 고객이면 `not_found` 404 |
| `staffId` | number | 예 | 담당 스탭. 다른 매장 스탭 `not_found` 404, 삭제한 스탭 `invalid` 400 |
| `startAt` | string | 예 | 시작 시각(3절 시각 형식). 30분 단위. 30분 단위가 아니면 예약 가능 시각 목록에 없어 `reservation_conflict` 409 |
| `minutes` | number | 아니요 | 소요 시간, 30분 단위. 빼면 예정 시술 메뉴 소요 시간 합계 |
| `channel` | string | 아니요 | 예약 경로(3절). 빼면 `STORE` |
| `consultFirst` | boolean | 아니요 | [상담 후 진행] (A13). 빼면 false |
| `memo` | string \| null | 아니요 | 1,000자 이하. 고객 없는 예약에 공백이 아닌 값을 보내면 `invalid` 400이고, 비었거나 공백만이면 무시한다 (E3) |
| `serviceMenuIds` | number[] | 예 | 예정 시술 메뉴, 1개 이상 (A13). 다른 매장 메뉴면 `not_found` 404 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 만든 예약 ID |

- 겹침 · 영업시간 밖 · 매장 · 스탭 휴무면 `reservation_conflict` 409 (FR-RSV-04)
- 예약 제한 고객인데 원장 PIN 인증이 없으면 `owner_pin_required` 403이고 `message`에 사유가 들어간다: `"예약 제한 고객입니다. 사유: …"` (FR-CUS-14)

**`PATCH /api/reservations/{reservationId}`** 예약 수정 (FR-RSV-01). 기능 키 `RESERVATION`. 확정 예약만 수정한다 (F30). 성공하면 `204`. 등록과 같은 본문을 통째로 보내고, 빠진 선택 칸은 등록과 같은 기본값이 된다. 고객은 이 API로 바꾸지 않는다 (고객 없는 예약의 고객 연결은 `PUT /api/reservations/{reservationId}/customer`).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `staffId` · `startAt` · `minutes` · `channel` · `consultFirst` · `memo` · `serviceMenuIds` | | | `POST /api/reservations`와 같다 |

- 같은 담당 스탭의 다른 확정 · 완료 예약과 겹치거나 영업시간 밖 · 매장 · 스탭 휴무면 `reservation_conflict` 409. 자기 자신과의 겹침은 보지 않는다 (FR-RSV-04)
- 예약 제한 고객이어도 원장 PIN을 묻지 않는다. 고객을 바꿀 수 없고 이미 받은 예약이라서다 (FR-CUS-14, F53)
- 완료 · 취소 · 노쇼 예약이면 `conflict` 409 (F30), 다른 매장 · 없는 예약이면 `not_found` 404

**`GET /api/reservations/{reservationId}`** 예약 상세 (FR-RSV-01, FR-CUS-05, FR-DSH-01). 기능 키 `RESERVATION`. 상태와 관계없이 조회한다.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 예약 ID |
| `status` | string | 예약 상태(3절) |
| `startAt` | string | 시작 시각(3절 시각 형식) |
| `minutes` | number | 소요 시간(분) |
| `channel` | string | 예약 경로(3절) |
| `consultFirst` | boolean | [상담 후 진행] (A13). true면 화면에 "상담 후 진행"으로 표시한다 |
| `memo` | string \| null | 메모. 고객 없는 예약이면 null (E3) |
| `staff` | object | 담당 스탭 `{ "id": number, "name": string }`. 삭제한 스탭도 그대로 보여준다 |
| `services` | object[] | 예정 시술 `{ "serviceMenuId": number, "name": string, "price": number }`, 등록 순. `price`는 지금 메뉴 가격(원) |
| `actualServices` | object[] | 실제 받은 시술 `{ "serviceMenuId": number, "name": string, "price": number \| null, "staff": { "id": number, "name": string } }`, 기록 순. 이 예약으로 기록된 시술만 나오고 같은 방문에 합쳐진 다른 예약의 시술은 그 예약의 상세에서 본다. 완료(`COMPLETED`)된 예약만 값이 있고 그 밖의 상태는 빈 배열이다. `name`은 지금 메뉴 이름, `price`는 마감 때 남긴 메뉴 가격(원)이라 결제 금액과 다를 수 있고, 가격을 남기기 전에 마감한 시술은 `null`이다 (F94, Keepsy #641) |
| `customer` | object \| null | `{ "id": number, "name": string \| null, "serviceCaution": string \| null, "healthCaution": string \| null }`. 주의사항은 상단 표시용이다 (FR-CUS-05). `healthCaution`은 건강 정보 동의 고객만 값이 있다 (D7). 삭제된 고객이면 `name`이 null (C12). 연락처는 넣지 않는다 (고객 상세에서 본다, NFR-04) |
| `visitId` | number \| null | 완료된 예약의 방문 ID |

- `customer`가 null이면 고객 없는 예약이다. 확정 상태면 `PUT /api/reservations/{reservationId}/customer`로 고객을 연결한다 (E3, FR-DSH-01)
- 고객이 있는 예약을 조회하면 그 고객의 개인정보 조회로 접근 로그에 남긴다 (NFR-06)
- 다른 매장 · 없는 예약이면 `not_found` 404

**`POST /api/reservations/{reservationId}/cancel`** 예약 취소 · **`POST /api/reservations/{reservationId}/no-show`** 노쇼 (FR-RSV-03). 기능 키 `RESERVATION`. 본문 없음, 성공하면 `204`.

- 확정이 아닌 예약이면 `conflict` 409. 노쇼는 시작 시각이 지난 뒤에만 되고, 그 전이면 `conflict` 409 (C8)
- 고객 없는 예약도 노쇼 처리할 수 있다 (E3)

**`PUT /api/reservations/{reservationId}/customer`** 고객 없는 예약에 고객 연결 (FR-RSV-01, FR-DSH-01). 기능 키 `RESERVATION`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `customerId` | number | 예 | 다른 매장 · 삭제된 고객이면 `not_found` 404 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `notice` | string \| null | 예약 제한 고객이면 `"예약 제한 고객입니다. 사유: …"`, 아니면 null. 제한 고객도 PIN 없이 연결한다 (FR-CUS-14, E3) |

- 이미 고객이 있거나 확정이 아닌 예약이면 `conflict` 409

### 방문 (VIS)

**`POST /api/reservations/{reservationId}/complete`** 결제 없이 완료 처리 (FR-VIS-01). 기능 키 `RESERVATION`. 같은 고객 · 같은 날 방문이 있으면 그 방문에 시술을 더한다 (C6). 방문일은 예약일이다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `serviceMenuIds` | number[] | 아니요 | 확인한 실제 시술, 1개 이상. 빼면 예정 시술 그대로. [상담 후 진행] 예약은 보내야 하고, 빼면 `invalid` 400 (A13, 이미 확인한 예약은 구현 차이가 있다: 마감 카드 `servicesConfirmRequired`) |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `visitId` | number | 연결된 방문 ID |

- 고객 없는 예약(시술 마감 카드로만 완료, E3) · 확정이 아닌 예약이면 `conflict` 409
- 예약일(Asia/Seoul)이 오늘보다 늦으면 `conflict` 409 (F71)

**`PATCH /api/visits/{visitId}`** 방문의 실제 시술 · 시술별 담당 스탭 · 주기 계산 제외 수정 (FR-VIS-03 · 05). 기능 키 `CUSTOMER_EDIT`. 성공하면 `204`. 고객이 있는 방문이면 같은 트랜잭션에서 그 고객의 예측을 다시 계산한다. 기준 방문일이 앞당겨지면 예측 스냅샷은 F62대로 처리한다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `services` | object[] | 예 | 방문의 실제 시술 전체 `{ "serviceMenuId": number, "staffId": number, "cycleExcluded"?: boolean }`, 1개 이상. 이 목록으로 바꾼다. 다른 매장 메뉴 · 스탭이면 `not_found` 404. 고객 없음으로 마감한 방문에 `cycleExcluded: true`면 `invalid` 400 (E3) |

- 마감 · 완료 · 방문 수정으로 더하는 시술은 그때의 메뉴 가격을 시술마다 남긴다 (F94). 방문 수정에서 남는 시술은 가격을 바꾸지 않고, 가격이 없던(`null`) 시술도 채우지 않는다/
- 같은 메뉴의 기존 시술은 그 행을 남기고 담당 스탭 · 주기 계산 제외만 바꾼다(귀속 발송 F15 유지). 목록에서 빠진 메뉴의 시술은 지우고, 새 메뉴는 그 방문에 연결된 가장 이른 예약의 시술로 더한다 (F25)
- "앞으로 ○○ 메뉴를 모두 주기 계산에서 제외할까요?" 안내(FR-VIS-05)는 응답에 넣지 않는다. 화면이 `GET /api/service-menus`의 `predictionAttribute`가 `NORMAL`인 메뉴에 체크하는 순간 띄우고, [예]면 `PATCH /api/service-menus/{menuId}`(`OWNER_PIN`)로 바꾼다
- CSV로 가져온 방문이면 `conflict` 409 (F25), 다른 매장 · 없는 방문 · 삭제(파기)된 고객의 방문이면 `not_found` 404 (Keepsy #531)
- 고객이 있는 방문을 고치면 접근 로그에 그 고객의 `UPDATE`를 남긴다 (NFR-06)

**`DELETE /api/visits/{visitId}`** 방문 삭제 = 그 방문의 마감 되돌리기 (FR-VIS-03, F8). 기능 키 `CUSTOMER_EDIT`이고, 그 방문에 취소되지 않은 결제가 있으면 `PAYMENT_EDIT`도 검사한다 (4장). 본문 없음, 성공하면 `204`.

- 한 트랜잭션에서 연결된 예약을 모두 `CONFIRMED`로 되돌리고, 결제를 모두 취소 표시하고(이력은 남음), 시술 · 방문 메모 · 사진과 방문을 지운다. 고객 예측은 다시 계산하고, 예측 스냅샷은 F62대로 처리한다
- 고객 없음으로 마감한 방문이면 `conflict` 409 (E3), 다른 매장 · 없는 방문 · 삭제(파기)된 고객의 방문이면 `not_found` 404 (Keepsy #531). `PAYMENT_EDIT` 검사는 방문 잠금보다 먼저 하므로, 잠긴 상태에서 취소되지 않은 결제가 있는 방문은 404보다 `pin_required`가 먼저 나올 수 있다
- 성공하면 접근 로그에 그 고객의 `DELETE`를 남긴다 (NFR-06)

### 시술 마감 · 결제 (PAY)

**`GET /api/reservations/{reservationId}/closing`** 시술 마감 카드 채울 값 (FR-PAY-01 · 04, FR-VIS-05). 기능 키 `RESERVATION`. 확정 · 완료 예약만 연다.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `reservationId` | number | 예약 ID |
| `status` | string | `CONFIRMED` 또는 `COMPLETED`. `COMPLETED`면 실제 시술은 읽기 전용이고 결제 · 사진 · 메모만 더한다 (E4) |
| `servicesConfirmRequired` | boolean | 확정 상태의 [상담 후 진행] 예약이면 true. 저장할 때 `services`를 보내야 한다 (A13). 구현 차이: 실제 값은 확정이고 [상담 후 진행]이면서 실제 시술을 확인한 적이 없는 예약일 때만 true다. 한 번 확인해 저장한 예약은 방문 삭제(마감 되돌리기)로 다시 확정이 돼도 false이고 `services`를 빼도 `invalid`가 아니다 (`Reservation.complete` · `reopen`, `ClosingCardQuery`). 계약을 구현에 맞춰 바꾸지 않고 차이로 적으며, 알려진 한계는 `docs/ARCHITECTURE.md` 9장에서 다룬다 |
| `visitId` | number \| null | 완료된 예약의 방문 ID. 사진은 이 ID로 올린다 (F9) |
| `customer` | object \| null | `{ "id": number, "name": string \| null }`. null이면 확정 상태에선 고객 연결(`PUT /api/reservations/{reservationId}/customer`) 또는 `noCustomer` 마감이 먼저 필요하고, 완료 상태에선 고객 없음으로 마감한 방문이다 (E3). 연락처는 넣지 않는다 (NFR-04) |
| `services` | object[] | 실제 시술 `{ "serviceMenuId": number, "name": string, "category": string, "price": number, "predictionAttribute": string, "staff": { "id": number, "name": string }, "cycleExcluded": boolean }`. 확정 예약이면 예정 시술을 예약 담당 스탭 · `cycleExcluded: false`로 채우고, 완료 예약이면 이 예약으로 기록된 방문의 실제 시술이다 (A13). `price`는 지금 메뉴 가격(원), `predictionAttribute`는 3절 「메뉴 예측 속성」(`NORMAL` 메뉴에 주기 계산 제외를 체크하면 FR-VIS-05 안내를 띄운다) |
| `photoAllowed` | boolean | 사진 동의 현재 상태(최신 행). 고객이 없으면 false (FR-CUS-08) |
| `consentsToRequest` | string[] | 동의 받기 대상. `PHOTO` `MARKETING` `NIGHT_AD` `HEALTH` 중 현재 동의 상태가 아닌 항목(3절 순서). 고객이 없으면 빈 배열 (E3) |
| `payments` | object[] | **이 예약으로 등록한** 결제 `{ "paymentId": number, "paidAt": string, "amount": number, "method": string, "canceled": boolean }`, 결제 시각순. 확정 예약이면 빈 배열. 같은 방문에 묶인 다른 예약의 결제는 넣지 않는다. 취소된 결제도 `canceled: true`로 남긴다. 고객이 있든 없든 같다. 결제 수정 · 취소(`PATCH /api/payments/{paymentId}` · `POST …/cancel`, `PAYMENT_EDIT`)의 대상이다 (FR-PAY-02 · 04, F77) |

- `payments`는 시술 마감 업무에 필요한 이 예약의 결제만이라 `RESERVATION`으로 준다. 고객 전체 결제 이력(`GET /api/customers/{customerId}/payments`)과 매출 조회는 그대로 `SALES_ANALYTICS`다 (F77, 명세서 2장)
- 결제 수단은 3절 「결제 수단」 값을 그대로 쓴다 (응답에 넣지 않는다)
- 취소 · 노쇼 예약이면 `conflict` 409, 다른 매장 · 없는 예약이면 `not_found` 404

**`POST /api/reservations/{reservationId}/closing`** 시술 마감 카드 저장 (FR-PAY-01 · 04). 기능 키 `RESERVATION`. 결제 · 방문 생성 · 방문 메모 · 예약 완료를 한 트랜잭션으로 처리한다. 완료된 예약이면 같은 방문에 결제 · 메모만 더한다 (E4). 사진(`POST /api/visits/{visitId}/photos`)과 동의 받기는 따로 저장한다 (F9). 재시도 · 중복 제출은 선택 헤더 `Idempotency-Key`로 막는다 (F101, F69 변경). 헤더가 없으면 요청마다 결제를 더한다.

| 요청 헤더 | 필수 | 규칙 |
| --- | --- | --- |
| `Idempotency-Key` | 아니요 | 영문 · 숫자 · `_` · `-` 1~64자. 결제에 남기고 매장 안에서 유일하다 (`payment.request_key`). 화면은 예약마다 키를 하나 만들어 실패 뒤 다시 보낼 때 같은 키를 쓰고, 저장에 성공하면 버린다 (F101) |

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `services` | object[] \| null | 아니요 | 실제 시술 `{ "serviceMenuId": number, "staffId": number, "cycleExcluded"?: boolean }`, 1개 이상. 빼면 예정 시술을 예약 담당 스탭으로 채운다. [상담 후 진행] 예약은 보내야 한다 (A13). 완료된 예약에 보내면 `invalid` 400 (시술 수정은 방문 수정, E4). 다른 매장 메뉴 · 스탭이면 `not_found` 404 |
| `amount` | number | 예 | 원 단위 정수, 0 이상 |
| `method` | string | 예 | 결제 수단(3절) |
| `memo` | string \| null | 아니요 | 방문 메모, 1,000자 이하 (F1). 고객 없음 마감 · 고객 없는 방문이면 `invalid` 400 (E3). 완료된 예약인데 방문의 고객이 삭제됐으면 `invalid` 400 (F61) |
| `noCustomer` | boolean | 아니요 | 고객 없는 예약을 "고객 없음"으로 마감 (E3). 이때 `cycleExcluded`와 `memo`는 받지 않는다. 확정 예약에 고객이 있는데 true면 `invalid` 400이고, 완료된 예약에서는 무시한다 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `visitId` | number | 결제가 붙은 방문 ID. 사진은 이 ID로 올린다 (F9) |

- 고객 없는 예약을 고객 연결 없이(`noCustomer` 없이) 마감하면 `conflict` 409. 먼저 `PUT /api/reservations/{reservationId}/customer`로 연결한다
- 취소 · 노쇼 예약이면 `conflict` 409 (FR-PAY-01)
- 예약일(Asia/Seoul)이 오늘보다 늦은 확정 예약이면 `conflict` 409. 오늘 예약은 시작 시각 전이어도 마감할 수 있다 (F71)
- `Idempotency-Key` 형식이 틀리면(빈 값 · 65자 이상 · 그 밖의 문자) `invalid` 400
- 같은 매장에 같은 키의 결제가 있으면 결제 · 메모를 새로 만들지 않고 그 결제의 `visitId`를 `200`으로 돌려준다. 메모는 비교하지 않는다. 결제만 취소된 마감(방문은 있음)도 같다 (F101)
- 같은 키인데 예약 · 금액 · 결제 수단이 다르거나, 방문 삭제로 되돌린 마감의 키(결제의 방문이 비어 있음)면 `conflict` 409 (F101)

**`PATCH /api/payments/{paymentId}`** 결제 수정 (FR-PAY-02). 기능 키 `PAYMENT_EDIT`. 성공하면 `204`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `amount` | number | 예 | 원 단위 정수, 0 이상 |
| `method` | string | 예 | 결제 수단(3절) |

- 취소된 결제면 `conflict` 409, 다른 매장 · 없는 결제면 `not_found` 404

**`POST /api/payments/{paymentId}/cancel`** 결제 취소 (FR-PAY-02, F8). 기능 키 `PAYMENT_EDIT`. 본문 없음, 성공하면 `204`. 결제만 취소하고 방문은 그대로 둔다 (방문까지 되돌리려면 `DELETE /api/visits/{visitId}`).

- 이미 취소된 결제면 `conflict` 409, 다른 매장 · 없는 결제면 `not_found` 404
- 결제 수정 · 취소는 접근 로그를 남기지 않는다 (구현 기준)

### 예측 · 인사이트 (PRD)

**`GET /api/insights?status=&category=`** 인사이트 목록 (FR-PRD-04 · 05 · 06 · 09). `INSIGHT`. 한 행 = 고객 × 시술 카테고리 (E7). 우선순위 순(FR-PRD-09: 경과 비율 높은 순 → 수신 동의 먼저 → 최근 6개월 결제 합계 높은 순(취소된 결제는 뺀 오늘의 6개월 전 같은 날부터의 합), 같으면 고객 · 카테고리 순)으로 페이지를 나눈다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `status` | string | 아니오 | 3절 「예측 상태」의 `SCHEDULED` · `DUE` · `CHURN_SIGNAL` · `LONG_ABSENT` (상태별 탭). 비우면 네 상태 모두. `NO_PREDICTION`이나 그 밖의 값은 `invalid` 400 |
| `category` | string | 아니오 | 3절 「시술 카테고리」 |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `name` | string | 고객 이름 |
| `category` | string | 3절 「시술 카테고리」 |
| `status` | string | 오늘(Asia/Seoul) 기준 3절 「예측 상태」 |
| `lastServiceDate` | string | 이 카테고리 마지막 시술일 (주기 계산 제외 방문은 뺌, FR-PRD-01) |
| `elapsedDays` | number | 경과일: 오늘 − `lastServiceDate` |
| `startDate` · `endDate` | string | 예측 기간. 종료 신호면 둘 다 종료 신호 방문일 |
| `marketingConsent` | boolean | 마케팅 동의 최신 행이 동의인지. 받은 적 없으면 false |
| `nextAction` | string \| null | 3절 「다음 액션」. 주기 도래 · 이탈 신호 · 장기 미방문 + 동의면 `REVISIT` · `CHECK_IN` · `WIN_BACK`, 동의를 받은 적 없으면(행 없음 또는 철회 경로 없는 미동의, CSV 가져오기 포함) `REQUEST_CONSENT`, 동의를 철회한 고객(`DIRECT` · `UNSUBSCRIBE`)과 예정 상태는 null (FR-PRD-06, F19) |
| `handlingMark` | string \| null | 3절 「처리 표시」 `CONTACTED` · `ON_HOLD` · `CLOSED`. 없으면 null (FR-PRD-07, F55) |
| `handlingMarkedAt` | string \| null | 처리 표시 시각. 표시가 없으면 null |

- 예측 없음 카테고리, 다음 예약(오늘 이후 확정 예약, 아직 완료되지 않은 오늘 예약 포함)에 그 카테고리 시술이 있는 행, 삭제된 고객은 나오지 않는다 (FR-PRD-01 · 04, FR-CUS-10)
- 관리 종료(`CLOSED`) 행은 나오지 않는다. 페이지와 `totalElements`도 뺀 뒤 기준이다. 연락함 · 보류는 그대로 나오고 `handlingMark`로 보인다 (FR-PRD-07, F55)
- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400. 행이 없으면 빈 페이지

**`PUT /api/customers/{customerId}/predictions/{category}/handling`** 처리 표시 (FR-PRD-07, B5, E6, E7, 결정 F2 · F55). `INSIGHT`. 성공하면 `204`. 고객 × 시술 카테고리 하나의 표시를 통째로 바꾼다.

| 경로 · 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `category` (경로) | string | 예 | 3절 「시술 카테고리」. 아니면 `invalid` 400 |
| `mark` | string \| null | 아니오 | 3절 「처리 표시」 `CONTACTED`(연락함) · `ON_HOLD`(보류) · `CLOSED`(관리 종료). null이거나 빼면 표시를 지운다 |

- 표시할 때마다(같은 값을 다시 보내도) 처리 시각을 지금으로, 처리 기준 방문일을 그 카테고리의 지금 마지막 시술일(주기 계산 제외 방문은 뺌)로 새로 쓴다. 지우면 셋 다 비운다
- 자동 해제: 방문이 생기거나 바뀌어 예측을 다시 계산한 뒤 마지막 시술일이 처리 기준 방문일보다 늦어지면 표시를 지운다. 예측만 다시 계산 · 같은 날 방문 · 과거 방문 등록 · 주기 계산 제외 방문 · 다른 카테고리 방문으로는 지우지 않는다 (F2)
- 연락함 · 보류는 중복 연락을 막는 표시이고, 관리 종료는 인사이트 · 오늘 관리할 고객에서 그 행을 숨긴다. 캠페인 대상 고르기 · 발송에는 영향이 없다 (F55)
- 처리 표시를 걸 때는 예측 없는 카테고리(행 없음 또는 마지막 시술일 없음), 지울 때(`mark` null)는 그 카테고리 행이 없을 때, 그리고 다른 매장 · 삭제된 고객이면 `not_found` 404. `mark` 값이 틀리면 `invalid` 400
- 개인정보 수정이 아니라 접근 로그는 남기지 않는다

### 캠페인 · 발송 · 가상 휴대폰 (CMP)

**`GET /api/message-templates`** 템플릿 목록 (FR-CMP-03). `CAMPAIGN_VIEW`. 세션 매장 템플릿만, 만든 순서(오래된 것 먼저)로 준다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 템플릿 ID |
| `name` | string | 이름 |
| `body` | string | 치환 전 본문. 변수는 FR-CMP-03 · C10 (`{고객명}` 등) |
| `purpose` | string | 3절 「템플릿 용도」 |
| `messageKind` | string | 3절 「캠페인 메시지 종류」. 용도로 정해진다: `CONSENT_RECONFIRM`만 `INFO`, 나머지는 `AD` |

- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400

**`POST /api/message-templates`** 템플릿 작성 · **`PATCH /api/message-templates/{templateId}`** 수정 (FR-CMP-03, C10). `CAMPAIGN_SEND`. 작성은 `201`과 `{ "id": number }`, 수정은 `204`. 수정은 같은 본문을 통째로 보낸다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 예 | 1~100자, 공백만이면 `invalid` 400 |
| `body` | string | 예 | 치환 전 본문. 1,000자 이하(코드포인트 하나가 1자라 한글 · 영문 · 이모지 모두 1자, 줄바꿈 1자, F93). SMS/LMS 구분 · 발송 불가는 미리보기에서 바이트로 본다(FR-CMP-05). 광고 표기는 넣지 않아도 된다 (발송할 때 붙음, FR-CMP-04) |
| `purpose` | string | 예 | 3절 「템플릿 용도」. 메시지 종류는 이 값으로 정해진다 |

- 변수는 `{` `}`로 감싼 이름이다. 쓸 수 있는 변수: 모든 용도 `{고객명}` `{매장명}`, `CONSENT_RECONFIRM`이 아닌 용도 `{최근시술}` `{경과일}`, `CONSENT_RECONFIRM`만 `{동의일}` `{야간광고동의}` (C10). 그 밖의 변수가 있으면 `invalid` 400이고 `details`에 `field: "body"`
- `body`가 공백만이거나 1,000자를 넘어도 `invalid` 400이고 `details`에 `field: "body"`
- 다른 매장 · 없는 템플릿이면 `not_found` 404. 수정은 본문 검사(`invalid`)를 먼저 하고 그다음 템플릿을 찾는다
- 작성 중(`DRAFT`) · 예약 발송 대기(`SCHEDULED`) 캠페인이 쓰는 템플릿은 수정할 수 없다: `conflict` 409. 검토한 문구와 캠페인의 메시지 종류가 바뀌지 않게 한다 (결정 F43). 발송 중 · 발송 완료 · 취소 캠페인만 쓰면 수정할 수 있다

**`DELETE /api/message-templates/{templateId}`** 템플릿 삭제 (FR-CMP-03). `CAMPAIGN_SEND`. 본문 없음, 성공하면 `204`. 기본 템플릿도 지울 수 있다.

- 캠페인이 쓰고 있는 템플릿이면 `conflict` 409 (캠페인 기록을 남기기 위해), 다른 매장 · 없는 템플릿이면 `not_found` 404

**매장 기본 템플릿** (FR-CMP-03 · 13, D1). 매장 가입(`POST /api/shops`) 때 아래 4개를 그 매장 템플릿으로 만든다. 매장이 고칠 수 있는 일반 템플릿이다. 광고 본문 앞뒤의 광고 표기 · 매장명 · 전화번호 · 무료수신거부(FR-CMP-04)는 발송할 때 붙으므로 본문에 넣지 않는다.

| 이름 | 용도 | 본문 |
| --- | --- | --- |
| 재방문 안내 | `REVISIT` | `{고객명}님, {매장명}입니다. 지난 {최근시술} 시술 후 {경과일}일이 지났어요. 편하실 때 예약해 주세요.` |
| 안부 · 혜택 | `CHECK_IN` | `{고객명}님, {매장명}입니다. 지난 {최근시술} 시술은 마음에 드셨나요? 다음 방문 때 드릴 작은 혜택을 준비해 두었어요.` |
| 재방문 혜택 | `WIN_BACK` | `{고객명}님, {매장명}입니다. {최근시술} 시술 후 {경과일}일이 지났네요. 다시 찾아 주시면 드릴 혜택을 준비했어요. 예약할 때 이 문자를 보여 주세요.` |
| 동의 재확인 (철회 방법 안내형) | `CONSENT_RECONFIRM` | `[{매장명}] {고객명}님은 {동의일}에 {매장명}의 광고성 정보 수신에 동의하셨습니다 (야간 광고 수신: {야간광고동의}). 동의는 그대로 유지됩니다. 더 받지 않으시려면 [수신거부]를 누르거나 매장에 말씀해 주세요.` |

- 동의 재확인 템플릿은 전송자 명칭(`{매장명}`) · 동의 일자(`{동의일}`) · 유지 또는 철회 방법을 담는다 (FR-CMP-13, D1). 철회 방법의 [수신거부]는 가상 휴대폰의 수신 거부 접수다 (FR-CMP-11)

**`POST /api/campaigns/targets`** 대상 미리 계산 (FR-CMP-01 · 02). `CAMPAIGN_SEND`. 저장하지 않는다. 캠페인 만들기(`POST /api/campaigns`)도 같은 칸으로 대상을 다시 고른다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `kind` | string | 아니오 | 3절 「발송 메시지 종류」의 `AD`(기본) · `CONSENT_RECONFIRM`. 그 밖의 값은 `invalid` 400 |
| `category` | string | 광고면 예 | 3절 「시술 카테고리」. 광고는 이 카테고리의 "고객 × 카테고리" 행(예측 행)이 있는 고객에서 고른다 (E7). 동의 재확인 안내는 보내면 `invalid` 400 |
| `customerIds` | number[] | 동의 재확인이면 예 | 인사이트(광고) · 동의 재확인 대상 목록에서 고른 고객, 3,000명까지. 광고는 그중 그 카테고리 행이 있는 고객만 남는다 |
| `visitCountMin` · `visitCountMax` | number | 아니오 | 총 방문 횟수 범위 (`GET /api/customers`와 같은 기준). 0 이상, 최소 ≤ 최대 |
| `predictionStatus` | string | 아니오 | 3절 「예측 상태」. 그 카테고리의 오늘 기준 상태 |
| `lastServiceFrom` · `lastServiceTo` | string | 아니오 | 그 카테고리 마지막 시술일 범위(주기 계산 제외 방문은 뺌, 양 끝 포함). 시작 ≤ 끝 |

- 광고의 조건 칸(`customerIds`, 방문 횟수, 예측 상태, 마지막 시술일)은 모두 함께(AND) 적용한다. 동의 재확인 안내는 `customerIds` 말고는 보내면 `invalid` 400
- 세션 매장의 정상 고객만 고르고(삭제된 고객 제외, FR-CUS-10), 한 고객은 한 번만 센다 (한 캠페인에서 고객당 메시지 1건)

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `targetCount` | number | 제외 후 발송 대상 고객 수 (대조군 분리 전) |
| `excludedCounts` | object | 3절 「캠페인 제외 사유」 값마다 고객 수, 0건 포함: `{ "UNSUBSCRIBED": number, "NO_CONSENT": number, "RESEND_LIMIT": number }`. 고객당 사유 하나, 이 순서로 우선 |

- 수신 거부 · 미동의는 마케팅 동의 최신 행으로 판정한다 (철회 경로 `UNSUBSCRIBE`면 수신 거부, 받은 적 없음 · 미동의 · 직접 철회는 미동의)
- 재발송 제한은 광고에만 적용하고, 매장 설정 기간(FR-SET-04, 기본 7일) 안에 발송 성공한 광고 메시지가 있으면 제외한다. 실패 · 대조군 행은 세지 않는다. 동의 재확인 안내에는 적용하지 않는다 (FR-CMP-13)

**`POST /api/campaigns`** 캠페인 만들기 (FR-CMP-01 · 03 · 18, 결정 F41). `CAMPAIGN_SEND`. 성공하면 `201`과 `{ "id": number }`. 상태는 `DRAFT`(작성 중)다. 메시지 종류는 템플릿 용도로 정해진다: `CONSENT_RECONFIRM` 템플릿이면 `INFO`(동의 재확인 안내), 나머지는 `AD`(광고).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 예 | 1~100자. 앞뒤 공백을 지우고 저장한다 (공백만이면 `invalid` 400) |
| `templateId` | number | 예 | 세션 매장 템플릿. 다른 매장 · 없는 템플릿이면 `not_found` 404 |
| `controlPercent` | number | 아니오 | 대조군 비율 %, 기본 0. 0~50 (FR-CMP-18). 안내 캠페인은 0만 된다 (F41) |

- 대상 칸(`category` · `customerIds` · `visitCountMin` · `visitCountMax` · `predictionStatus` · `lastServiceFrom` · `lastServiceTo`)은 `POST /api/campaigns/targets`와 같은 규칙이다. `kind`는 받지 않고 템플릿 용도로 정한다
- 만들 때 대상을 다시 고르고(미리 계산 뒤 바뀐 동의 · 발송 기록을 반영) `campaign_target`에 저장한다. 제외 후 대상이 0명이면 `invalid` 400
- 대조군: 제외 후 대상 수 × `controlPercent` ÷ 100을 내림한 인원을 무작위로 고른다. 예: 100명 · 10%면 대조군 10명, 발송 대상 90명. 대조군은 발송하지 않고, 발송을 시작할 때 대조군 행으로 기록된다 (F7)
- 칸 형식 위반과 안내 캠페인의 `controlPercent`는 `invalid` 400이고 `details`에 칸별 사유가 들어간다. 대상 조건 위반(카테고리 없음 · 방문일 · 시술일 범위 거꾸로 · 제외 후 0명 등)은 `details` 없이 `message`만 담긴 `invalid` 400이다

**`GET /api/campaigns`** 캠페인 목록 (FR-CMP-10). `CAMPAIGN_VIEW`. 최근 만든 순(ID 내림차순).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 캠페인 ID |
| `name` | string | 이름 |
| `category` | string \| null | 3절 「시술 카테고리」. 동의 재확인 안내면 null (E7) |
| `messageKind` | string | 3절 「캠페인 메시지 종류」 |
| `status` | string | 3절 「캠페인 상태」 |
| `targetCount` | number | 만들 때 고른 대상 고객 수 (대조군 포함, F41) |
| `controlCount` | number | 대조군 고객 수 |
| `scheduledAt` | string \| null | 예약 발송 시각 |
| `sentAt` | string \| null | 발송 시작 시각 |
| `cancelReason` | string \| null | 3절 「캠페인 취소 사유」 |

**`GET /api/campaigns/{campaignId}`** 캠페인 상세 · 고객별 발송 결과 (FR-CMP-10 · 18). `CAMPAIGN_VIEW`. 다른 매장 · 없는 캠페인이면 `not_found` 404.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 고객별 결과(`messages`)의 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| 목록 항목 필드 | | `GET /api/campaigns` 항목 필드 전부 |
| `templateId` | number | 템플릿 ID |
| `controlPercent` | number | 대조군 비율 % |
| `reviewedBy` | object \| null | 검토 스탭 `{ "id", "name" }` (FR-CMP-06) |
| `reviewedAt` | string \| null | 검토 시각 |
| `canceledAt` | string \| null | 취소 시각 |
| `messages` | object | 고객별 발송 결과의 1절 페이지 응답, 고객 ID 순. 발송을 시작하기 전에는 빈 페이지다 (F7) |

| `messages` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `customerName` | string \| null | 고객 이름. 삭제된 고객이면 null |
| `customerDeleted` | boolean | 삭제된 고객이면 true, 화면은 "삭제된 고객"으로 보인다 (FR-CUS-10) |
| `phone` | string \| null | 마스킹한 수신 번호 `010-****-1234` (NFR-04). 삭제된 고객이면 null (C12) |
| `controlGroup` | boolean | 대조군 여부 (FR-CMP-18) |
| `sendStatus` | string \| null | 3절 「발송 상태」. 대조군 행이면 null |
| `failureReason` | string \| null | 실패 사유 (FR-CMP-10). 발송 시점에 빠진 고객은 `삭제된 고객` · `마케팅 동의 철회` · `재발송 제한` · `야간 광고 동의 없음` · `발송 불가`(이 순서로 우선), 가상 발송기가 정하는 값은 `번호 형식 오류` · `가상 발송 실패` |
| `resultAt` | string \| null | 발송 결과 시각 |
| `messageId` | number \| null | 발송 기록 ID (귀속 발송 ID, F15). 대조군 행이면 null |
| `reservations` | object[] | 이 발송이 귀속된 예약 `{ "id": number, "startAt": string, "status": string }`, 시작 시각 순 (FR-ANL-04). 규칙은 `GET /api/customers/{customerId}/messages`의 `reservations`와 같다. 발송 성공한 광고 메시지가 아니면(대조군 · 실패 · 대기) 빈 배열 |
| `visits` | object[] | 이 발송이 귀속된 방문 `{ "id": number, "visitDate": string }`, 방문일 순 (FR-ANL-04). 규칙은 위와 같다 |

- 고객별 연결 기록(`reservations` · `visits`)은 고객 상세 수신 이력과 같은 귀속 판정이고 재예약 여부로 좁히지 않는다. 그래서 행을 세어도 퍼널의 `revisitedCount`(재예약 ∩ 귀속 방문, F35)와 다를 수 있다. 페이지의 발송 ID로 한 번에 읽는다 (NFR-01)
- 결제 금액은 넣지 않는다. 고객별 연결 매출은 `GET /api/campaigns/{campaignId}/revenue?customerIds=`(`SALES_ANALYTICS`)로 따로 받는다 (명세서 2장)

**`GET /api/campaigns/{campaignId}/preview`** 캠페인 미리보기 (FR-CMP-05 · 18, B3, 결정 F46 · F47). `CAMPAIGN_SEND`. 다른 매장 · 없는 캠페인이면 `not_found` 404. 광고 캠페인인데 매장 정보의 전화번호(`phone`) · 수신 거부 번호(`unsubscribeNumber`) 중 하나라도 비어 있으면 광고 표기(FR-CMP-04)를 붙일 수 없어 `conflict` 409 "광고 표기에 필요한 매장 전화번호와 수신 거부 번호를 매장 정보에 먼저 등록해 주세요."다 (F47, 동의 재확인 안내는 검사하지 않음). 저장하지 않고 부를 때마다 다시 치환한다. 발송할 때도 다시 치환해 바이트 제한을 다시 검사한다 (F46).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 고객별 결과(`items`)의 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `sendCount` | number | 발송 인원: 대상 중 대조군이 아닌 고객 수 (F41) |
| `controlCount` | number | 대조군 인원 (FR-CMP-18) |
| `estimatedCost` | number | 예상 비용(원) = `sendCount` × 매장 가상 단가(기본 0원, B3) |
| `unsendableCount` | number | 발송할 수 없는 고객 수 (2,000바이트 초과 · 변수 값 없음 · 삭제된 고객). 전체 발송 인원 기준이고 사유가 여럿이어도 한 번만 센다 (F47) |
| `items` | object | 발송 인원의 고객별 결과, 1절 페이지 응답, 고객 ID 순 |

| `items` 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `customerName` | string \| null | 고객 이름. 삭제된 고객이면 null |
| `text` | string \| null | 변수를 치환하고 광고 표기까지 붙인 최종 본문 (FR-CMP-04). 값을 구할 수 없는 변수가 있거나 삭제된 고객이면 null |
| `bytes` | number \| null | `text`의 바이트 수 (FR-CMP-05). `text`가 null이면 null |
| `messageType` | string \| null | 3절 「메시지 유형」. null이면 발송 불가 (2,000바이트 초과 · 변수 값 없음 · 삭제된 고객). 화면은 발송 가능 여부를 이 칸으로 판단한다 |
| `missingVariables` | string[] | 템플릿에 쓴 변수 중 값을 구할 수 없는 변수 이름 (예: `["최근시술"]`). 보통 빈 배열. 삭제된 고객은 빈 배열이어도 발송 불가다 |

- 변수 표기는 결정 F46을 따른다. 화면은 본문을 이스케이프해서 보인다 (NFR-08)
- `{동의일}`은 마케팅 동의 최신 행이 동의일 때만 값이 있다. 캠페인을 만든 뒤 철회해 최신 행이 미동의면 그 고객만 `missingVariables`에 `"동의일"`이 들어가고 발송 불가다. 철회일 · 과거 동의일로 대신하지 않는다. 다시 동의하면 새 동의 행의 일시를 쓴다 (F44 · F45 · F47)
- `{경과일}`은 기준 시술일이 오늘(Asia/Seoul)보다 늦으면 값이 없어 `missingVariables`에 `"경과일"`이 들어가고 발송 불가다. 오늘 시술은 0이고, 음수를 0으로 바꾸지 않는다. 발송(`POST …/send` · 예약 발송)도 같은 규칙이다 (F70)
- 캠페인을 만든 뒤 삭제된 고객도 대상(`campaign_target`)에 그대로 남고, 대조군이 아니면 `items` · `sendCount`에 들어간다. `customerName` · `text` · `bytes` · `messageType`은 null이고, 변수 없는 템플릿이어도 발송 불가다. 지난 정보를 되살리지 않는다 (C12 · F41 · F47)
- 미리보기는 대상 · 동의를 다시 거르지 않는다. 발송할 때 동의 · 삭제 여부를 다시 확인해 빠지는 고객에게는 보내지 않는다 (F7 · F45)

**`POST /api/campaigns/{campaignId}/review`** 검토 체크 (FR-CMP-06 · 13). `CAMPAIGN_SEND`. 본문 없음, 성공하면 `204`. 검토자와 검토 시각을 캠페인에 기록한다. 검토자는 잠긴 상태면 PIN 인증 스탭, 공용이면 현재 근무자다 (ARCHITECTURE 6장 「기록에 남는 사람」).

- 작성 중(`DRAFT`) 캠페인만 된다. 다시 체크하면 검토자 · 시각을 새로 쓴다. 그 밖의 상태면 `conflict` 409
- 다른 매장 · 없는 캠페인이면 `not_found` 404
- 즉시 발송 · 예약 발송은 검토 기록이 없으면 `review_required` 409다 (1절). 동의 재확인 안내 캠페인도 같다. 수신 거부 처리 안내는 캠페인 없이 나가므로 해당 없다 (FR-CMP-11)
- 검토한 문구가 바뀌지 않도록 발송 전 캠페인이 쓰는 템플릿은 수정할 수 없다 (`PATCH /api/message-templates/{templateId}`, F43)

**`POST /api/campaigns/{campaignId}/send`** 즉시 발송 (FR-CMP-07 · 08 · 12 · 18, A6, F7 · F51). `CAMPAIGN_SEND`. 본문 없음. 성공하면 `200`. 실제 문자는 보내지 않고 가상 발송기로 처리한다 (A6).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `sendCount` | number | 발송 기록을 대기(`PENDING`)로 만든 고객 수 |
| `skippedCount` | number | 발송 시점에 빠져 실패(`FAILED`)로 기록한 고객 수 (F51) |

- 발송 시작은 `작성 중`(`DRAFT`) · `예약 발송 대기`(`SCHEDULED`)에서 `발송 중`(`SENDING`)으로 바꾸는 조건부 UPDATE 한 문장이다. 바뀐 행이 없으면(이미 발송 중 · 발송 완료 · 취소, 또는 동시에 들어온 두 번째 요청) `conflict` 409이고 아무것도 만들지 않는다 (F7). 발송 기록에도 (캠페인, 고객) 고유 제약이 있다
- 검사는 이 순서로 하고 먼저 걸린 것을 돌려준다: 상태 `conflict`, `review_required`, 매장 정보 `conflict`, `night_send_blocked`, `daily_limit_exceeded`
- 검토 기록이 없으면 `review_required` 409 (FR-CMP-06, 1절)
- 야간(서울 21:00:00~08:00:00 전, F52)이면 `night_send_blocked` 409. 광고 캠페인은 실제로 보낼 고객(대조군 · 발송 시점에 빠지는 고객 제외) 전원이 야간 광고 동의면 허용하고, 동의 재확인 안내 캠페인은 예외가 없다 (FR-CMP-07, C11, F52). 오늘(서울) 실제로 발송기에 넘긴 건수에 이번에 보낼 고객 수를 더해 매장 일 발송 한도(`GET /api/settings`의 `dailySendLimit`)를 넘으면 전체를 거부하고 `daily_limit_exceeded` 409. 대조군 · 발송 시점에 빠진 고객 · 수신 거부 처리 안내는 세지 않는다 (FR-CMP-12, B1, F54). 차단되면 상태 · 발송 기록은 바뀌지 않는다
- 광고 캠페인인데 매장 정보의 전화번호 · 수신 거부 번호가 비었으면 `conflict` 409 (F47, 미리보기와 같음)
- 실제로 보낼 고객이 0명이면 일 발송 한도를 보지 않고, 광고 캠페인은 야간에도 허용한다(동의 재확인 안내 캠페인은 0명이어도 야간에 막힌다)
- 같은 트랜잭션에서 대상(`campaign_target`) 고객마다 발송 기록을 만든다 (F7)
  - 대조군: 발송하지 않고 대조군 행(`controlGroup` true, 발송 상태 없음)으로 남긴다 (FR-CMP-18)
  - 발송 대상: 마케팅 동의 최신 행이 동의이고 삭제되지 않은 고객이면 미리보기와 같은 규칙으로 본문을 만든다(변수 치환 · 광고 표기, FR-CMP-04 · 05). 보낼 수 있으면 `PENDING`
  - 빠지는 고객은 `FAILED`와 사유로 남긴다: `마케팅 동의 철회` · `삭제된 고객` · `발송 불가`(변수 값 없음 · 2,000바이트 초과) (F51) · `재발송 제한`(광고 캠페인에서 매장 설정 기간 안에 발송 성공한 광고 메시지가 있음, FR-CMP-02, F68). 대조군은 다시 검사하지 않는다
- 캠페인의 발송 시각(`sentAt`)을 기록한다. 가상 발송기가 대기 행을 모두 처리하면 캠페인은 `SENT`가 된다 (F7). 모두 빠졌으면 바로 `SENT`
- 다른 매장 · 없는 캠페인이면 `not_found` 404. 기능 키가 PIN으로 잠겨 있고 인증이 없으면 `pin_required` 403

**`PUT /api/campaigns/{campaignId}/schedule`** 예약 발송 지정 · 다시 지정 (FR-CMP-07 · 09, F7 · F56). `CAMPAIGN_SEND`. 성공하면 `204`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `scheduledAt` | string | 예 | 예약 발송 시각 (2절 시각 형식). 지금보다 뒤 |

- `작성 중`(`DRAFT`) · `예약 발송 대기`(`SCHEDULED`)일 때만 `SCHEDULED`로 바꾸고 시각을 기록한다 (조건부 UPDATE). 이미 예약된 캠페인은 같은 API로 시각을 다시 지정한다. 발송 중 · 발송 완료 · 취소면 `conflict` 409
- 검사는 이 순서로 하고 먼저 걸린 것을 돌려준다: 상태 `conflict`, `review_required`, `invalid`(`scheduledAt`), 매장 정보 `conflict`, `night_send_blocked`
- `scheduledAt`이 없거나 지금보다 뒤가 아니면 `invalid` 400
- 검토 기록이 없으면 `review_required` 409 (FR-CMP-06)
- 예약 시각이 야간(F52)이면 즉시 발송과 같은 규칙으로 본다: 광고 캠페인이고 지정하는 지금 실제로 보낼 고객(대조군 · 빠질 고객 제외) 전원이 야간 광고 동의일 때만 허용하고, 아니면 `night_send_blocked` 409. 동의 재확인 안내 캠페인은 야간을 고를 수 없다 (FR-CMP-07 · 13)
- 광고 캠페인인데 매장 정보의 전화번호 · 수신 거부 번호가 비었으면 `conflict` 409 (F47)
- 일 발송 한도는 지정할 때 보지 않고 발송 시점에 본다
- 다른 매장 · 없는 캠페인이면 `not_found` 404. 기능 키가 PIN으로 잠겨 있고 인증이 없으면 `pin_required` 403

예약 시각이 되면 (스케줄러, F56):

- 서버가 30초마다 예약 시각이 지난 `SCHEDULED` 캠페인을 찾아, 캠페인마다 한 트랜잭션에서 즉시 발송과 같은 순서로 처리한다: 매장 행 잠금 → 대상 · 동의 · 재발송 제한 재확인(F51 · F68) → 일 발송 한도(F54) → `SENDING` 조건부 UPDATE → 발송 기록. 그 사이 취소 · 즉시 발송된 캠페인은 조건부 UPDATE가 바꾼 행이 없어 건너뛴다
- 야간 여부는 예약 시각이 아니라 처리 시각(F52 ① 기준)으로 판단한다 (F67). 처리 시각이 야간인 광고 캠페인은 발송 시점에 야간 광고 동의 최신 행이 동의가 아닌 고객만 `FAILED`(사유 `야간 광고 동의 없음`)로 남기고 나머지는 보낸다. 즉시 발송(보낼 고객 전원이 동의일 때만 허용, F52 ②)과 달리 고객별로 거른다
- 처리 시각이 야간인 동의 재확인 안내 캠페인, 일 발송 한도를 넘은 캠페인, 광고 캠페인인데 매장 전화번호 · 수신 거부 번호가 빈 캠페인은 발송 기록 없이 `CANCELED`로 바꾸고 취소 사유(`NIGHT_TIME` · `DAILY_LIMIT_EXCEEDED` · `SHOP_INFO_MISSING`, 3절)와 취소 시각을 남긴다. 다음 날로 미루거나 다시 시도하지 않는다 (F7 · F67)

**`POST /api/campaigns/{campaignId}/cancel`** 캠페인 취소 (F7 · F56). `CAMPAIGN_SEND`. 본문 없음. 성공하면 `204`.

- `작성 중` · `예약 발송 대기`만 `CANCELED`로 바꾸고 취소 사유 `USER_CANCELED`와 취소 시각을 남긴다 (조건부 UPDATE). 발송 중 · 발송 완료 · 이미 취소면 `conflict` 409
- 다른 매장 · 없는 캠페인이면 `not_found` 404. 기능 키가 PIN으로 잠겨 있고 인증이 없으면 `pin_required` 403

**`GET /api/consent-reconfirm-targets`** 동의 재확인 대상 (FR-CMP-13, D1, 결정 F45). `CAMPAIGN_VIEW`. 마케팅 동의 최신 행이 동의인 정상 고객 중 오늘(Asia/Seoul)이 재확인 기한 − 30일 이후인 고객을 기한이 이른 순으로 준다. 기한이 지나도 재확인 안내 발송에 성공할 때까지 남는다. 이 목록에서 고른 고객으로 동의 재확인 안내 캠페인을 만든다 (`POST /api/campaigns`, `CONSENT_RECONFIRM` 템플릿).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID |
| `name` | string | 고객 이름 |
| `phone` | string | 마스킹한 번호 `010-****-1234` (NFR-04) |
| `consentDate` | string | 유효 마케팅 동의일: 최신 동의 행의 일시(정정 행이면 효력 일시, F44)의 날짜 |
| `lastReconfirmedAt` | string \| null | 마지막 동의 재확인 안내 발송 성공(`SENT`) 시각. 없으면 null |
| `dueDate` | string | 재확인 기한 = 기준일(`consentDate`와 `lastReconfirmedAt`의 날짜 중 늦은 날) + 2년 |
| `nightAdConsent` | boolean | 야간 광고 동의 최신 행이 동의인지. 대상 조건이 아니라 함께 보여 주는 정보다 |

- 발송 성공만 기준일을 갱신한다. 대기 · 실패 · 대조군 · 취소된 안내는 갱신하지 않는다 (F45)
- 안내 캠페인의 대상 선정과 발송 시점에 마케팅 동의를 다시 확인한다 (F7)

**`GET /api/virtual-phone/messages?phone=`** 가상 수신함 (FR-CMP-16). `CAMPAIGN_SEND`. 세션 매장이 그 번호로 보낸 메시지 중 받은 것(`SENT`)만, 받은 시각 최신순(같으면 발송 기록 ID가 큰 것 먼저) (F26). 종류(광고 · 수신 거부 처리 안내 · 동의 재확인 안내)와 상관없다 (명세서 5장).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `phone` | string | 예 | `010`으로 시작하는 11자리, 하이픈은 있어도 없어도 된다 (고객 `phone`과 같은 규칙) |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 발송 기록 ID |
| `kind` | string | 3절 「발송 메시지 종류」 |
| `messageType` | string | 3절 「메시지 유형」 |
| `body` | string | 받은 본문 (광고 표기 포함) |
| `receivedAt` | string | 받은 시각(3절, 발송 결과 시각) |

- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400. 받은 메시지가 없으면 빈 페이지

**`POST /api/virtual-phone/unsubscribe`** 가상 휴대폰의 [수신거부] (FR-CMP-11 · 16, E8, F48). `CAMPAIGN_SEND`. 성공하면 `204`. 그 번호의 고객을 마케팅 철회(철회 경로 `UNSUBSCRIBE`)로 처리하고 처리 안내를 자동 발송한다. 실제 문자는 오가지 않는다 (A6).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `phone` | string | 예 | 수신 거부한 번호. `010`으로 시작하는 11자리, 하이픈은 있어도 없어도 된다 (고객 `phone`과 같은 규칙) |

- 동의 이력 행을 하나 쌓는다: `MARKETING` 철회, 철회 경로 `UNSUBSCRIBE`. 고객 본인이 누른 것이라 처리 스탭 · 동의 방법은 비운다 (명세서 5장 consent, F48). 철회 즉시 대상 계산 · 발송 재검사에서 빠진다 (FR-CUS-09)
- 처리 안내: 캠페인 없이(`campaign_id` 비움) 종류 `UNSUBSCRIBE_NOTICE`로 고객 번호에 보낸다. 본문은 "[매장명] 처리일(YYYY-MM-DD) 수신 거부가 처리되었습니다."이고 광고 표기를 붙이지 않는다 (D5). 검토 체크 · 일 발송 한도에서 빠진다 (FR-CMP-11)
- 야간(서울 21:00~08:00)에 접수되면 안내는 다음 08:00에 나간다 (FR-CMP-07, F48)
- 마케팅 동의의 최신 행이 이미 수신 거부 철회면 아무것도 하지 않고 `204` (안내 중복 방지, F48)
- 세션 매장에 그 번호의 활성 고객이 없으면(삭제된 고객 포함) `not_found` 404. 번호 형식이 틀리면 `invalid` 400
- 고객 동의를 바꾸므로 접근 로그(수정)에 남긴다 (NFR-06)

### 성과 · 대시보드 · 검색 (ANL · DSH · SCH)

**`GET /api/campaigns/{campaignId}/funnel`** 캠페인 전환 퍼널 (FR-ANL-01 · 03). `CAMPAIGN_VIEW`. 모든 단계를 **고객 수**로 센다 (한 캠페인에서 고객당 발송 행은 하나, 재예약 단계 수는 고객당 1, FR-ANL-03). 대조군은 어느 단계에도 넣지 않는다 (E2). 재예약 · 재방문은 예약 시술 · 방문 시술에 저장된 귀속 발송 ID(F15)가 이 캠페인의 발송 성공 광고 메시지(실패 · 대조군 제외, 명세서 5장 campaign_message)이고 그 시술이 캠페인과 같은 카테고리인 것만 센다 (A8, E7). 기간 쿼리는 없다: 귀속 기간은 저장할 때 이미 적용됐고, 귀속된 예약에서 생긴 방문은 방문일이 귀속 기간 밖이어도 든다 (결정 F33). 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `sentCount` | number | 발송: 대조군이 아닌 발송 대상 고객 수. 대기 · 실패 포함 |
| `reachedCount` | number | 도달: 그중 발송 성공(`SENT`, MVP는 가상 발송 성공, A6) 고객 수 |
| `rebookedCount` | number | 재예약: 이 캠페인 발송이 귀속된 예약 시술이 하나라도 있는 고객 수. 예약이 나중에 취소 · 노쇼돼도 남는다 (FR-ANL-01). 다음 예약이 같은 발송을 이어받아도 고객당 1 (FR-ANL-03) |
| `revisitedCount` | number | 재방문: 재예약 단계에 든 고객 중 이 캠페인 발송이 귀속된 방문 시술이 하나라도 있는 고객 수. 방문만 귀속된 고객(발송 전에 잡아 둔 예약의 방문 등)은 넣지 않아 `revisitedCount` ≤ `rebookedCount`다 (결정 F35). CSV로 가져온 방문은 빼고(FR-CUS-13), 귀속된 예약에서 생긴 방문은 넣는다(F33). 귀속된 예약이 취소 · 노쇼되고 이어받은 예약도 없으면 방문이 없어 빠진다 (FR-ANL-01) |

- 각 단계는 앞 단계 고객 수를 넘지 않는다 (F35). 전환율은 화면이 앞 단계 수로 나눠 계산한다. 재예약 전환율(`rebookedCount ÷ reachedCount`)은 기획서 4장 지표와 같다. 앞 단계가 0이면 전환율을 보이지 않는다
- 삭제된 고객도 그대로 센다 (C12). 동의 재확인 안내 캠페인은 카테고리가 없어 귀속이 없으므로 재예약 · 재방문이 0이다 (E7)
- 캠페인이 없거나 다른 매장 것이면 `not_found` 404 (NFR-03)
- 기능 키가 PIN으로 잠겨 있고 인증이 없으면 `pin_required` 403

**`GET /api/campaigns/{campaignId}/control-comparison`** 대조군 비교 (FR-ANL-09, E2). `CAMPAIGN_VIEW`. 집단과 재예약 기준은 결정 F36. 모든 값은 **고객 수**이고, 재예약률은 화면이 나눠 계산한다. 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E2, E9). 주기 내 재방문 기준은 결정 F57.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `reachedCount` | number | 발송군: 대조군이 아닌 발송 대상 중 발송 성공(`SENT`) 고객 수. 퍼널의 `reachedCount`와 같다. 대기 · 실패 고객은 받지 않았으므로 어느 집단에도 넣지 않는다 (F36) |
| `rebookedCount` | number | 발송군 재예약: 이 캠페인 발송이 귀속된 같은 카테고리 예약 시술이 하나라도 있는 고객 수. 퍼널의 `rebookedCount`와 같다 (A8, E7, FR-ANL-03) |
| `controlCount` | number | 대조군 고객 수 (FR-CMP-18). 0이면 대조군이 없는 캠페인(대조군 비율 0%이거나 뽑힌 고객 없음)이라 비교 대상이 아니고, 화면은 비율 대신 비교 대상이 아님을 보인다 |
| `controlRebookedCount` | number | 대조군 재예약: 캠페인 발송 시각(`sent_at`) 이후 생성됐고 생성일이 발송일 + 귀속 기간(조회할 때의 매장 설정, FR-SET-04) 이내인 예약 중, 캠페인과 같은 카테고리 예정 시술이 있는 예약을 가진 대조군 고객 수. 기간을 날짜로 세는 방식은 귀속 판정과 같다 (A8). 예약이 나중에 취소 · 노쇼돼도 센다 (퍼널 재예약과 같음, FR-ANL-01). 귀속을 보지 않으므로 다른 캠페인에 귀속된 예약도 든다 |
| `reachedCycleCount` | number | 발송군 중 주기 내 재방문을 셀 수 있는 고객 수: 발송 시각의 예측(캠페인 카테고리 스냅샷 중 발송 시각 이전에 만들어졌고 실제 다음 방문일이 없거나 발송일 이후인 것 가운데 가장 먼저 만든 것)이 있고 그 이탈 신호 기간이 저장된 고객 (F57) |
| `reachedCycleRevisitedCount` | number | 그중 그 예측의 실제 다음 방문일이 예측 종료일 + 이탈 신호 기간 이하인 고객 수 (FR-ANL-09, F57) |
| `controlCycleCount` | number | 대조군에서 같은 기준으로 셀 수 있는 고객 수 |
| `controlCycleRevisitedCount` | number | 그중 같은 기준으로 재방문한 고객 수 |

- 재예약률은 발송군 `rebookedCount ÷ reachedCount`, 대조군 `controlRebookedCount ÷ controlCount`다. 분모가 0이면 그 비율을 보이지 않는다
- 주기 내 재방문율은 발송군 `reachedCycleRevisitedCount ÷ reachedCycleCount`, 대조군 `controlCycleRevisitedCount ÷ controlCycleCount`다. 분모가 0이면 그 비율을 보이지 않는다. 예측 없음 · 종료 신호 · 발송 뒤 같은 기준으로 고쳐 쓴 스냅샷 · 이탈 신호 기간이 저장되기 전 스냅샷인 고객은 분모에서 빠진다. 기간이 끝나지 않았어도 아직 방문이 없으면 재방문 아님으로 센다 (F57)
- 삭제된 고객도 그대로 센다 (C12). 아직 발송하지 않은 캠페인은 대조군 행이 없어(ARCHITECTURE 7장, 발송을 시작할 때 만든다) 모두 0이다
- 캠페인이 없거나 다른 매장 것이면 `not_found` 404 (NFR-03)
- 기능 키가 PIN으로 잠겨 있고 인증이 없으면 `pin_required` 403

**`GET /api/campaigns/{campaignId}/revenue`** 캠페인 연결 매출 (FR-ANL-02). `SALES_ANALYTICS`. 귀속 판정은 퍼널과 같다 (발송 성공 광고 메시지 · 같은 카테고리, A8 · E7 · F33). 재예약 여부로 좁히지 않고 저장된 방문 귀속을 그대로 쓴다 (F35는 퍼널에만 적용). 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `revenue` | number | 연결 매출(원): 이 캠페인 발송이 귀속된 방문 시술이 하나라도 있는 방문의 취소되지 않은 결제 합계 (FR-PAY-02). 결제는 시술별로 나눌 수 없어 방문 결제 전액을 세고(A13), 같은 방문에 이 캠페인 귀속 시술이 여럿이어도 한 번만 센다. 다른 캠페인에도 귀속된 방문은 그 캠페인 매출에도 전액 들어간다 (FR-ANL-02). CSV로 가져온 방문은 빠진다 (FR-CUS-13). 결제일 · 방문일로 거르지 않는다 (F33) |

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `customerIds` | string | 아니오 | 고객별 연결 매출을 함께 받을 고객 ID, 쉼표로 구분해 100개까지(캠페인 상세의 한 페이지). 같은 ID는 한 번만 센다. 쉼표로 구분한 1 이상의 정수여야 하고, 비었거나 형식이 틀리거나 서로 다른 ID가 100개를 넘으면 `invalid` 400이다. 이 검사는 캠페인 존재 확인보다 먼저라서 없는 캠페인이어도 형식이 틀리면 `invalid`가 먼저 나간다 (FR-ANL-04) |

| 응답 필드 (`customerIds`를 보냈을 때) | 타입 | 설명 |
| --- | --- | --- |
| `customers` | object[] | 보낸 고객마다(중복은 한 번) `{ "customerId": number, "revenue": number }`, 보낸 순서. 이 캠페인 귀속 방문이 없으면 0, 이 캠페인 대상이 아닌 고객도 0. 규칙은 `revenue`와 같다(취소 결제 · CSV 방문 제외, 방문은 한 번만). 한 고객에 캠페인 메시지는 하나라 고객별 값을 모두 더하면 `revenue`가 된다. 같은 날 다른 예약의 결제도 그 방문 결제라 함께 센다 (A13). 보내지 않으면 이 칸이 없다 |

- 매장 전체 합계에서 한 방문을 한 번만 세는 규칙(FR-ANL-02)은 매장 기본 지표(`GET /api/analytics/summary`, 결제 기준)와 캠페인 성과 합계(`GET /api/analytics/campaigns`의 `total`)가 지킨다. 이 응답은 캠페인 하나의 값이다
- 삭제된 고객의 결제도 그대로 센다 (C12)
- 캠페인이 없거나 다른 매장 것이면 `not_found` 404 (NFR-03)
- 원장 PIN 인증이 없으면(스탭 PIN 인증만 있어도 원장이 아니면) `owner_pin_required` 403 (`SALES_ANALYTICS`는 원장 PIN 고정, F95, Keepsy #572)

**`GET /api/analytics/campaigns`** 캠페인 성과 목록과 전체 합계 (FR-ANL-01 · 02, 결정 F65). `SALES_ANALYTICS`. 성과 분석 화면이 캠페인마다 퍼널 · 매출을 따로 부르지 않고 한 번에 받는다. 대상은 발송 시각(`sent_at`)의 날짜(Asia/Seoul)가 기간 안인 **광고** 캠페인이다(동의 재확인 안내 · 아직 발송하지 않은 · 취소된 캠페인 제외). 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `period` · `from` · `to` | string | `GET /api/analytics/summary`와 같음 | 같은 값과 규칙 (F24) |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20. `items`에만 적용하고 `total`은 기간 안 캠페인 전체로 계산한다 |

응답은 3절 페이지 응답(`items` · `page` · `size` · `totalElements`)에 아래 필드를 더한 것이다. `items`는 발송 시각이 늦은 순(같으면 ID가 큰 순)이다.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `from` · `to` | string | 계산에 쓴 기간(3절 날짜, 둘 다 포함) |
| `total` | object | 기간 안 캠페인 전체 합계. 아래 「합계 필드」 |

| 항목 필드 (`items`) | 타입 | 설명 |
| --- | --- | --- |
| `id` · `name` · `category` · `sentAt` | number · string · string · string | 캠페인 목록(`GET /api/campaigns`)의 같은 필드. 광고 캠페인만 들어가 `category` · `sentAt`은 null이 아니다 |
| `sentCount` · `reachedCount` · `rebookedCount` · `revisitedCount` | number | 이 캠페인의 퍼널. `GET /api/campaigns/{campaignId}/funnel`과 같은 값 |
| `revenue` | number | 이 캠페인의 연결 매출. `GET /api/campaigns/{campaignId}/revenue`와 같은 값 |

| 합계 필드 (`total`) | 타입 | 설명 |
| --- | --- | --- |
| `campaignCount` | number | 기간 안 광고 캠페인 수 (`totalElements`와 같다) |
| `sentCount` · `reachedCount` · `rebookedCount` | number | 각 단계에 한 캠페인이라도 든 고객 수. 여러 캠페인을 받은 고객도 한 번만 센다 |
| `revisitedCount` | number | 캠페인마다 「재예약 단계에 들고 그 캠페인 귀속 방문이 있는」 고객을 모은 합집합의 고객 수. 그래서 `revisitedCount` ≤ `rebookedCount` (F35) |
| `revenue` | number | 기간 안 캠페인 중 하나라도 귀속된 방문을 중복 없이 모아 취소되지 않은 결제를 더한 값. 한 방문이 여러 캠페인에 귀속돼도 한 번만 센다 (FR-ANL-02) |

- 재예약 · 재방문 · 매출은 퍼널 · 연결 매출 API와 같은 귀속 판정을 쓰고, 조회 기간 밖에서 일어났어도 그 캠페인에 귀속되면 넣는다 (F65). 대조군은 어느 값에도 넣지 않는다
- 삭제된 고객도 그대로 센다 (C12). 다른 매장 캠페인은 넣지 않는다 (NFR-03)
- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400 (`GET /api/analytics/summary`와 같음)
- 원장 PIN 인증이 없으면(스탭 PIN 인증만 있어도 원장이 아니면) `owner_pin_required` 403 (`SALES_ANALYTICS`는 원장 PIN 고정, F95, Keepsy #572)

**`GET /api/analytics/summary`** 매장 기본 지표 (FR-ANL-05 · 06). `SALES_ANALYTICS`. 산식은 결정 F24. 날짜는 Asia/Seoul (NFR-12). 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9). 주기 내 재방문율은 결정 F58.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `period` | string | 예 | `TODAY` · `THIS_WEEK`(이번 주 일요일~토요일, F98, F10 변경, Keepsy #575) · `THIS_MONTH` · `LAST_MONTH` · `CUSTOM` |
| `from` · `to` | string | `CUSTOM`이면 예 | 날짜(3절), 둘 다 포함. `from` ≤ `to`, 길이 제한 없음. `CUSTOM`이 아니면 읽지 않는다 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `from` · `to` | string | 계산에 쓴 기간(3절 날짜, 둘 다 포함) |
| `revenue` | number | 매출(원): 결제일이 기간 안이고 취소되지 않은 결제 합계. 고객 없는 방문 · 삭제된 고객의 결제 포함 (FR-PAY-02, E3, C12) |
| `visitCount` | number | 방문일이 기간 안인 방문 수. CSV로 가져온 방문은 빼고 고객 없는 방문은 넣는다 (FR-CUS-13, E3) |
| `newCustomerCount` | number | 첫 방문일(가져온 방문 포함)이 기간 안인 고객 수. 고객 없는 방문은 빠지고 삭제된 고객은 센다 (E9, C12) |
| `cycleRevisits` | object[] | 주기 내 재방문(FR-ANL-05, F58). 시술 카테고리(3절)마다 하나, 3절 순서. 사용 중인 카테고리는 0건이어도 넣고, 끄거나 지운 카테고리는 대상이 있을 때만 넣는다 (Keepsy #536, 이전: 고정 5개) |

| 카테고리 필드 (`cycleRevisits`) | 타입 | 설명 |
| --- | --- | --- |
| `category` | string | 시술 카테고리(3절) |
| `endedCount` | number | 이탈 신호 기간 끝날(예측 종료일 + 스냅샷의 이탈 신호 기간)이 기간 안이고 오늘보다 이전인 예측 스냅샷 수. 이탈 신호 기간이 빈 스냅샷은 뺀다 (F57) |
| `revisitedCount` | number | 그중 실제 다음 방문일이 끝날 이하인 스냅샷 수 |

- 주기 내 재방문율은 `revisitedCount ÷ endedCount`이고, `endedCount`가 0이면 화면이 비율을 보이지 않는다. 삭제된 고객의 스냅샷도 센다 (F29와 같음)
- `period`가 없거나 값이 틀리면, `CUSTOM`인데 `from` · `to`가 없거나 날짜가 아니거나 `from` > `to`이면 `invalid` 400
- 원장 PIN 인증이 없으면(스탭 PIN 인증만 있어도 원장이 아니면) `owner_pin_required` 403 (`SALES_ANALYTICS`는 원장 PIN 고정, F95, Keepsy #572)

**`GET /api/analytics/staff`** 직원별 성과 (FR-ANL-10 · 11, 결정 F96 · F97, Keepsy #573 · #576). `SALES_ANALYTICS`(원장 PIN 고정, F95). 매출은 결제일, 시술 · 방문 · 고객은 방문일 기준이다. 스탭 수가 적어 직원 필터 없이 매장 전체를 주고 화면이 고른다. 비율 · 증감은 화면이 계산한다. 집계 규칙(공동 시술, 매출 귀속)은 결정 F96, 60일 재방문은 F97이 원본이다. 날짜는 Asia/Seoul (NFR-12). 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `period` · `from` · `to` | string | `GET /api/analytics/summary`와 같음 | 같은 값과 규칙 (F24). 주는 일요일 시작 (F98) |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `from` · `to` | string | 계산에 쓴 기간(3절 날짜, 둘 다 포함) |
| `revenue` | number | 매장 전체 매출(원). `GET /api/analytics/summary`의 `revenue`와 같은 조건(결제일이 기간 안이고 취소되지 않은 결제, F24). 정상이면 `attributedRevenue + jointRevenue`와 같다. 담당 스탭을 찾지 못한 결제(시술마다 담당이 필수라 정상 흐름에서는 생기지 않는 데이터 오류)는 여기에만 들어가고 따로 내보내지 않는다(생기면 서버가 경고 로그를 남긴다) |
| `attributedRevenue` | number | 한 스탭이 혼자 담당한 결제의 합 (스탭별 `revenue`를 모두 더한 값) |
| `jointRevenue` | number | 담당 스탭이 둘 이상인 공동 시술 결제의 합. 결제 금액을 나누지 않은 전액이다 (A13). 스탭별 `jointRevenue`를 더한 값이 아니다 |
| `observationDays` | number | 60일 재방문의 관찰 기간 일수. 기준 방문 다음 날부터 이 날수째까지 (F97) |
| `previousFrom` · `previousTo` | string | 직전 기간(3절 날짜). 평가할 수 있는 길이(진행 중인 기간이면 어제까지)만큼 `from` 바로 앞이고, 평가할 날이 하루도 없으면(오늘 · 이번 주 첫날) 기간 전체 길이를 쓴다 |
| `staff` | object[] | 스탭별 실적. 원장이 먼저, 그다음 ID순 |

| 스탭 필드 (`staff`) | 타입 | 설명 |
| --- | --- | --- |
| `id` · `name` | number · string | 스탭 ID · 이름 |
| `owner` | boolean | 원장 스탭이면 true |
| `status` | string | 스탭 상태(3절). 삭제한 스탭(`INACTIVE`)은 기간의 매출 · 공동 시술 · 시술 · 재방문(`revisit`만 보고 직전 기간 값은 보지 않는다) 중 하나라도 있을 때만 들어가고 이름은 그대로 보인다. 사용 중인 스탭은 실적이 없어도 모두 들어간다 (F83) |
| `revenue` | number | 이 스탭이 혼자 담당한 결제의 합(원). 공동 시술 매출은 나누지 않는다 |
| `jointRevenue` | number | 이 스탭이 참여한 공동 시술 결제의 합(원). 나누지 않은 전액이라 참여한 스탭마다 같은 결제가 들어간다. 스탭끼리 더하지 않는다 |
| `jointPaymentCount` | number | 이 스탭이 참여한 공동 시술 결제 수 |
| `serviceCount` | number | 방문일이 기간 안인 방문에서 그 스탭이 담당한 시술 수(시술 하나는 담당 스탭 한 명에게만 센다. 공동 시술은 결제 기준 개념이다). CSV로 가져온 방문은 뺀다 (FR-CUS-13) |
| `visitCount` | number | 그 스탭의 시술이 있는 방문 수 (같은 조건) |
| `customerCount` | number | 그 스탭의 시술이 있는 방문의 고객 수. 고객 없는 방문은 빠진다 (E3) |
| `revisit` · `previousRevisit` | object | 60일 재방문(F97)의 기간 · 직전 기간 값. 아래 「60일 재방문 필드」. 평가 대상이 없으면 세 값이 모두 0이다(null이 아님) |

| 60일 재방문 필드 (`revisit` · `previousRevisit`) | 타입 | 설명 |
| --- | --- | --- |
| `evaluatedCount` | number | 평가 대상 수: 스탭 · 고객 조합마다, 관찰 종료일(기준 방문일 + 60일)이 평가 기간 안인 기준 방문 중 가장 이른 1건. 기준 방문은 그 스탭의 시술이 있는 고객 있는 `NORMAL` 방문. 관찰이 끝난(관찰 종료일이 오늘보다 이전인) 방문만 평가한다 |
| `shopRevisitCount` | number | 그중 기준 방문 다음 날부터 60일 안에 그 고객의 `NORMAL` 방문이 있는 수(어느 스탭이든). 같은 날 방문은 재방문이 아니다 |
| `sameStaffRevisitCount` | number | 그중 그 60일 안의 `NORMAL` 방문에 같은 스탭의 시술이 있는 수 |

- 비율은 화면이 `shopRevisitCount ÷ evaluatedCount` · `sameStaffRevisitCount ÷ evaluatedCount`로 계산하고, `evaluatedCount`가 0이면 「집계 전」으로 보인다. 이 지표는 예측 스냅샷의 주기 내 재방문율(`GET /api/analytics/summary`의 `cycleRevisits`, F58)과 별개다 (F97)
- 매출 귀속: 결제마다 담당 스탭 수를 세어 한 명이면 그 스탭의 `revenue`, 둘 이상이면 공동 시술(`jointRevenue`)이다. 담당은 그 결제의 방문 · 예약에 붙은 시술의 스탭이고, 없으면 그 방문 전체 시술의 스탭으로 다시 찾는다 (결정 F96)
- 응답에 담당 스탭을 못 찾은 매출(`unattributedRevenue`)은 넣지 않는다 (Keepsy #604)
- 쿼리 오류는 `GET /api/analytics/summary`와 같이 `invalid` 400
- 원장 PIN 인증이 없으면(스탭 PIN 인증만 있어도 원장이 아니면) `owner_pin_required` 403 (`SALES_ANALYTICS`는 원장 PIN 고정, F95, Keepsy #572)

**`GET /api/analytics/staff/{staffId}/joint-payments`** 한 스탭의 공동 시술 결제 목록 (FR-ANL-10, 결정 F96, Keepsy #611). `SALES_ANALYTICS`. 직원별 성과의 「함께 한 시술」 금액이 어떤 결제로 이루어졌는지 보여 준다. 쿼리는 `GET /api/analytics/staff`와 같고(`period` · `from` · `to`), 기간 안 결제일의 취소되지 않은 공동 시술 결제만 준다. 건수와 금액 합계가 그 스탭의 `jointPaymentCount` · `jointRevenue`와 같다. 페이징 없음. 연락처는 넣지 않는다 (NFR-04).

응답은 배열이다. 결제일시 최신순(같으면 ID가 큰 순)이다.

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 결제 ID |
| `paidAt` | string | 결제 시각. 오프셋이 없는 `2026-11-23T14:30:00` 형식이다 (아래 「구현 차이」) |
| `amount` | number | 결제 금액(원). 나누지 않은 전액 |
| `reservationId` | number | 결제를 등록한 예약 ID |
| `customerId` | number \| null | 고객 없이 마감한 결제면 null (E3) |
| `customerName` | string \| null | 고객 없음 · 삭제된 고객이면 null |
| `customerDeleted` | boolean | 삭제된 고객 (C12) |
| `staff` | object[] | 이 결제의 담당 스탭 전부 `{ "id": number, "name": string }` (조회한 스탭 포함, 원장이 먼저, 그다음 ID순). 삭제한 스탭도 이름 그대로 (F83) |

- 구현 차이: `paidAt`은 시각 형식(3절 「시각」)과 달리 오프셋(`+09:00`)이 없다. 서버가 이 응답의 결제 시각을 `LocalDateTime` 그대로 내보내기 때문이다 (`StaffAnalyticsQuery.java`의 `JointPayment`). 계약을 구현에 맞춰 바꾸지 않고 차이로 적는다. 알려진 한계는 `docs/ARCHITECTURE.md` 9장에서 다룬다
- 다른 매장 · 없는 스탭이면 `not_found` 404 (NFR-03). 삭제한 스탭도 조회된다
- 쿼리 오류는 `GET /api/analytics/summary`와 같이 `invalid` 400
- 원장 PIN 인증이 없으면(스탭 PIN 인증만 있어도 원장이 아니면) `owner_pin_required` 403 (`SALES_ANALYTICS`는 원장 PIN 고정, F95, Keepsy #572)

**`GET /api/analytics/prediction-accuracy`** 예측 정확도 (FR-ANL-07). `SALES_ANALYTICS`. 평가 대상과 산식은 결정 F29: 예측 종료일이 기간 안이고 오늘(Asia/Seoul)보다 이전인 예측 스냅샷(FR-PRD-08)만 평가하고, 삭제된 고객의 스냅샷도 넣는다 (FR-CUS-10). 카테고리로 나누지 않는다. 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9).

쿼리는 `GET /api/analytics/summary`와 같다 (`period`, `CUSTOM`이면 `from` · `to`).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `from` · `to` | string | 계산에 쓴 기간(3절 날짜, 둘 다 포함) |
| `evaluatedCount` | number | 평가한 스냅샷 수. 적중률의 분모 |
| `hitCount` | number | 그중 적중(다음 방문이 예측 기간 안) 수. 끝났는데 다음 방문이 없는 스냅샷은 빗나감이라 여기에 들지 않는다. 적중률은 `hitCount / evaluatedCount`로 화면이 계산하고, `evaluatedCount`가 0이면 적중률을 보이지 않는다 |
| `averageErrorDays` | number \| null | 평균 오차(일): 실제 다음 방문일이 있는 스냅샷만으로 `\|실제 방문일 − 예측 중앙일\|`의 평균, 소수 첫째 자리 반올림. 중앙일은 시작 · 종료일의 정확한 가운데(반일 가능). 계산할 스냅샷이 없으면 null |

- 쿼리 오류는 `GET /api/analytics/summary`와 같이 `invalid` 400
- 원장 PIN 인증이 없으면(스탭 PIN 인증만 있어도 원장이 아니면) `owner_pin_required` 403 (`SALES_ANALYTICS`는 원장 PIN 고정, F95, Keepsy #572)

**`GET /api/dashboard/today`** 오늘 예약 · 마감 안 된 예약 · 이번 주 예약 요약 (FR-DSH-01 · 03 · 05). 기능 키 `DASHBOARD_SEARCH`. "오늘" · "지금" · "이번 주"는 Asia/Seoul 기준이고 (NFR-12), 이번 주는 오늘이 속한 주의 일요일부터 토요일까지다 (F98, F10 변경, Keepsy #575). 페이징 없음.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `today` | object[] | 시작 시각이 오늘인 예약, 시작 시각 순. 취소 · 노쇼도 포함하고 화면이 `status`로 거른다 (FR-DSH-01) |
| `unclosed` | object[] | 마감 안 된 예약: 시작 시각이 지금보다 이른 확정(`CONFIRMED`) 예약 전부, 시작 시각 순(오래된 것 먼저). 고객 없는 예약도 넣는다 (FR-DSH-05, FR-RSV-01, E4). `today`와 겹칠 수 있다. 캘린더 · 예약 상세의 「마감 필요」 표시는 목적이 달라 **예정 종료 시각**이 지난 확정 예약을 기준으로 화면이 계산한다(진행이 끝났을 예약 표시). 두 화면 모두 완료 · 취소 · 노쇼는 빼고, 종료 시각이 지났다고 실제 시술이 끝났다는 뜻은 아니다. 화면 문구는 각각 「시작 시각 지남 · 마감 필요」 · 「종료 시각 지남 · 마감 필요」다 |
| `week` | object[] | 이번 주 요일별 예약 건수, 일요일부터 7개 (FR-DSH-03, F98, F10 변경, Keepsy #575) |

| 예약 필드 (`today` · `unclosed`) | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 예약 ID. `unclosed`에서 누르면 이 ID로 시술 마감 카드(`GET /api/reservations/{reservationId}/closing`)를 연다 (E4) |
| `status` | string | 예약 상태(3절) |
| `startAt` | string | 시작 시각(3절 시각 형식) |
| `minutes` | number | 소요 시간(분) |
| `staff` | object | 담당 스탭 `{ "id": number, "name": string }` |
| `consultFirst` | boolean | [상담 후 진행] (A13) |
| `channel` | string | 예약 경로(3절) |
| `customer` | object \| null | `{ "id": number, "name": string \| null, "hasCaution": boolean }`. 누르면 고객 상세로 간다. null이면 고객 없는 예약이라 화면은 예약 경로와 예정 시술로 표시하고, 누르면 예약 상세로 간다 (E3, FR-DSH-01). `hasCaution`은 시술 · 건강 주의사항 중 하나라도 있으면 true (주의 아이콘, FR-CUS-05). 삭제된 고객이면 `name`이 null (C12). 연락처는 넣지 않는다 (NFR-04) |
| `services` | object[] | 예정 시술 `{ "serviceMenuId": number, "name": string }`, 등록 순 |

| 요일 필드 (`week`) | 타입 | 설명 |
| --- | --- | --- |
| `date` | string | 날짜(3절) |
| `counts` | object | 시작 시각이 그 날인 예약을 예약 상태(3절)마다 센 건수, 0건 포함: `{ "CONFIRMED": number, "COMPLETED": number, "CANCELED": number, "NO_SHOW": number }`. 어떤 상태를 합쳐 "예약 건수"로 보일지는 화면이 고른다 |

- 다른 매장 예약은 나오지 않는다 (NFR-03)

**`GET /api/dashboard/care-targets`** 오늘 관리할 고객 (FR-DSH-02, C13, E6, E7). `INSIGHT`: 대시보드 자체는 `DASHBOARD_SEARCH`지만 이 영역은 "인사이트" 설정을 따른다 (명세서 2장). 인사이트(`GET /api/insights`)에서 상태가 주기 도래(`DUE`) · 이탈 신호(`CHURN_SIGNAL`)인 행을 같은 우선순위 순(FR-PRD-09)으로 최대 10행 준다. 페이징 없음.

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| (인사이트 항목과 같음) | | `GET /api/insights`의 항목 필드 그대로. `status`는 `DUE` · `CHURN_SIGNAL` 중 하나, 추천 액션 `nextAction`도 같은 규칙 (FR-PRD-06) |

- 예정 · 장기 미방문 · 예측 없음 행, 다음 예약에 그 카테고리 시술이 있는 행, 삭제된 고객, 관리 종료(`CLOSED`) 행은 나오지 않는다. 관리 종료 행은 10행을 고르기 전에 뺀다 (FR-PRD-07, F55)
- 행이 없으면 빈 배열. 다른 매장 고객은 나오지 않는다 (NFR-03)
- "전체 보기"는 화면이 인사이트(`/insights`)로 이동한다. 이 API는 10행만 준다
- "인사이트"가 PIN으로 잠겨 있고 인증이 없으면 `pin_required` 403. 화면은 이 영역을 가려 두었다가 PIN 인증 뒤 다시 요청한다 (FR-DSH-02)

**`GET /api/dashboard/recent-campaigns`** 최근 캠페인 성과 (FR-DSH-04, P2). `CAMPAIGN_VIEW`: 대시보드 자체는 `DASHBOARD_SEARCH`지만 이 영역은 "캠페인 목록 · 결과 조회" 설정을 따른다 (명세서 2장). 대상은 결정 F36: 발송 시각이 있는(발송을 시작한) 광고 캠페인을 발송 시각 최신순으로 최대 3개, 같은 시각이면 ID가 큰 것 먼저. 아직 발송하지 않은 캠페인과 동의 재확인 안내 캠페인(카테고리가 없어 재예약이 늘 0, E7)은 뺀다. 페이징 없음. 화면은 결과를 "모의 데이터로 생성한 결과값"으로 밝힌다 (E9).

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 캠페인 ID. 누르면 캠페인 결과(`/campaigns/detail?id=`)로 간다 |
| `name` | string | 캠페인 이름 |
| `category` | string | 시술 카테고리(3절) |
| `sentAt` | string | 발송 시각(3절 시각 형식) |
| `reachedCount` | number | 도달 고객 수. `GET /api/campaigns/{campaignId}/funnel`의 `reachedCount`와 같다 |
| `rebookedCount` | number | 재예약 고객 수. 퍼널의 `rebookedCount`와 같다 (F35) |

- 재예약 전환율은 화면이 `rebookedCount ÷ reachedCount`로 계산한다 (퍼널 · 기획서 4장과 같음). `reachedCount`가 0이면 전환율을 보이지 않는다
- 발송한 캠페인이 없으면 빈 배열. 다른 매장 캠페인은 나오지 않는다 (NFR-03)
- "캠페인 목록 · 결과 조회"가 PIN으로 잠겨 있고(기본) 인증이 없으면 `pin_required` 403. 화면은 이 영역을 가려 두었다가 PIN 인증 뒤 다시 요청한다 (FR-DSH-04)

**`GET /api/dashboard/booking-channels`** 예약 경로 통계 (FR-DSH-06, P2). 기능 키 `DASHBOARD_SEARCH`. 대상은 결정 F27: 시작일(Asia/Seoul, NFR-12)이 기간 안인 예약을 상태와 관계없이(취소 · 노쇼 포함) 모두 세고, 고객 없는 예약도 넣는다 (E3). 화면은 결과를 시드 데이터 비율로 밝힌다 (FR-DSH-06).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `period` · `from` · `to` | string | `GET /api/analytics/summary`와 같음 | 같은 값과 규칙 (F24) |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `from` · `to` | string | 계산에 쓴 기간(3절 날짜, 둘 다 포함) |
| `total` | number | 기간 안 예약 수 |
| `channels` | object[] | 예약 경로(3절)마다 하나, 3절 순서(`NAVER` `KAKAO` `PHONE` `STORE` `ETC`)로 5개. 0건 경로도 넣는다 |

| 경로 필드 (`channels`) | 타입 | 설명 |
| --- | --- | --- |
| `channel` | string | 예약 경로(3절) |
| `count` | number | 그 경로의 예약 수 |
| `ratio` | number | `count` ÷ `total`, 0~1 (반올림하지 않음, 표시 자리수는 화면이 정한다). `total`이 0이면 0 |

- `period` · `from` · `to`가 규칙에 맞지 않으면 `invalid` 400 (`GET /api/analytics/summary`와 같음)
- 다른 매장 예약은 세지 않는다 (NFR-03)

**`GET /api/search/customers`** 상단 검색창의 고객 결과 (FR-SCH-04). `CUSTOMER_VIEW`. 기능 검색 자체는 `DASHBOARD_SEARCH`지만 고객 결과는 "고객 조회" 설정을 따른다 (명세서 2장). "고객 조회"가 PIN으로 잠겨 있으면 `pin_required` 403이고, 화면은 고객 결과를 자물쇠로 표시했다가 PIN 인증 뒤 다시 요청한다 (FR-SCH-05). 삭제된 고객은 나오지 않는다 (FR-CUS-10). 정렬은 최근 등록순. FR-SCH-04 · 05가 범위 제외(F75)라 화면은 이 API를 부르지 않는다. 고객 검색은 `GET /api/customers?q=`(고객 목록)를 쓴다. 이 절은 남아 있는 API의 동작 계약이다.

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `q` | string | 예 | 앞뒤 공백을 뺀 값이 숫자 4자리면 휴대폰 뒷자리 일치, 그 밖에는 이름에 포함 (`GET /api/customers`의 `q`와 같은 규칙). 비어 있으면 `invalid` 400 |
| `page` · `size` | number | 아니오 | 1절 페이지 규칙. `size`는 1~100, 기본 20 |

응답은 3절 페이지 응답이다.

| 항목 필드 | 타입 | 설명 |
| --- | --- | --- |
| `customerId` | number | 고객 ID (고객 상세 `GET /api/customers/{customerId}`로 이동) |
| `name` | string | 이름 |
| `phone` | string | 마스킹한 휴대폰 `010-****-1234` (NFR-04, A4). 전체 번호는 `GET /api/customers/{customerId}/contact` |

- 쿼리 값이 규칙에 맞지 않으면 `invalid` 400
- 고객 목록과 같이 돌려준 페이지의 고객마다 조회로 접근 로그에 남긴다. 화면이 부르지 않아도 호출할 수 있는 API라 같은 기준이다 (NFR-06, 1장)

**`POST /api/search/misses`** 결과 없는 검색어 저장 (FR-SCH-06, B9, P2). `DASHBOARD_SEARCH`. 기능 결과와 고객 결과가 **둘 다 없을 때만** 남긴다 (F28). 기능 키워드 사전은 프론트 정적 파일이라(FR-SCH-02) 기능 결과가 없을 때만 화면이 부르고, 고객 결과는 서버가 `GET /api/search/customers`와 같은 규칙으로 다시 찾아 하나라도 있으면 저장하지 않는다. 그래서 "고객 조회"가 PIN으로 잠겨 화면이 고객 결과를 모를 때도 그대로 부르면 된다. 저장했든 안 했든 응답은 같다(204, 본문 없음). FR-SCH-06이 범위 제외(F75)라 화면은 이 API를 부르지 않고, 위 내용은 남아 있는 API의 동작 계약이다.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `keyword` | string | 예 | 검색창에 입력한 말. 1~100자(길이는 앞뒤 공백을 빼기 전 값으로 검사한다), 앞뒤 공백을 빼고 저장한다 (명세서 5장 search_miss_log) |

- `keyword`가 없거나 비었거나 100자를 넘으면 `invalid` 400
- 매장과 저장 시각(Asia/Seoul, NFR-12)은 서버가 세션 · 시계로 채운다. 저장한 검색어를 조회하는 API는 없다 (요구사항 없음)

### 매장 설정 (SET)

**`GET /api/shop`** 매장 정보 · 영업시간 (FR-SET-01). 근무자. 매장 설정 화면과 예약 화면이 함께 쓴다 (F20).

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `name` | string | 매장명 |
| `phone` | string \| null | 매장 연락처 (광고 표기, FR-CMP-04) |
| `senderNumber` | string \| null | 발신번호 |
| `unsubscribeNumber` | string \| null | 수신 거부 번호 |
| `openingHours` | object[] | 요일별 영업시간 7개, `MONDAY`부터 `SUNDAY` 순서. `{ "dayOfWeek": string, "open": string \| null, "close": string \| null }`. 시각은 3절 「시:분」, 정기 휴무인 요일은 `open` · `close`가 `null`이다. 자정에 닫으면 `close`가 `"24:00"`이고, 24시간 영업은 `open` `"00:00"` · `close` `"24:00"`이다. `allDay` 칸은 없다 (C7, F99, F85 변경, Keepsy #632, 이전: `allDay`로 24시간 영업을 표시) |
| `retentionYears` | number | 보관 기간(년). 동의서 고지 문구에 쓴다 (FR-SET-06, FR-CUS-01, F40). 바꾸는 곳은 `PUT /api/settings` |
| `industries` | string[] | 켜 둔 매장 업종(3절 「매장 업종」), 3절 순서. 1개 이상. 화면은 이 카테고리만 선택지로 보여 준다 (F72). 매장이 더한 카테고리(`C{n}`)도 사용 중이면 들어간다 |

- 근무자가 없으면 `worker_required` 403

**`PUT /api/shop`** 매장 정보 · 영업시간 수정 (FR-SET-01 · 07, C7). `OWNER_PIN`. `GET /api/shop`과 같은 모양을 통째로 보낸다 (F39). 바꾼 영업시간은 바로 예약 가능 시간 계산에 쓰인다 (FR-RSV-04). 광고 표기의 매장명 · 전화번호 · 수신 거부 방법도 이 값을 쓴다 (FR-CMP-04).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 예 | 매장명. 1~100자, 앞뒤 공백을 빼고 저장 |
| `phone` · `senderNumber` · `unsubscribeNumber` | string \| null | 아니요 | 매장 연락처 · 발신번호 · 수신 거부 번호. 국내 전화번호(0으로 시작하는 번호 예: `02-000-0000` `010-0000-0000` `080-000-0000`, 대표번호 `1588-0000`처럼 15xx · 16xx · 18xx). 하이픈은 있어도 없어도 되고 보낸 그대로 저장. 빼거나 빈 값이면 `null` (F39, NFR-08) |
| `openingHours` | object[] | 예 | 요일별 영업시간 7개, 요일마다 한 번씩. `{ "dayOfWeek": string, "open": string \| null, "close": string \| null }`. 시각은 3절 「시:분」이고 30분 단위(`:00` · `:30`), `open` < `close`(자정 넘김 없음). 둘 다 `null`이면 정기 휴무, 하나만 `null`이면 `invalid` (C7, F39). 자정에 닫는 요일은 `close`를 `"24:00"`으로 보내고(24시간 영업은 `open` `"00:00"` · `close` `"24:00"`, 자정에 끝나는 예약까지 받고 자정을 넘는 예약은 받지 않음), `close` `"00:00"`이나 `open` `"24:00"`은 `invalid` 400이다. `allDay` 칸은 없다 (F99, F85 변경, Keepsy #632, 이전: `allDay`가 true면 24시간 영업) |
| `industries` | string[] | 아니요 | 켜 둘 매장 업종(3절 「매장 업종」). 보내면 그 목록으로 바꾸고, 빼면 바꾸지 않는다. 1개 이상, 같은 값 두 번 없이, 매장에 있는 카테고리 코드만. 어기면 `invalid` 400이고 아무것도 바뀌지 않는다. 보낸 코드는 사용 중으로 되돌리고 나머지 카테고리(매장이 더한 `C{n}` 포함)는 숨긴다. 그래서 화면은 사용 중인 추가 카테고리 코드도 함께 보낸다. 끈 업종의 메뉴 · 방문 · 예측 · 캠페인은 그대로 둔다 (화면에서만 숨김, F72) |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `pushedReservations` | object[] | 바꾼 뒤 영업시간 밖으로 밀린 확정 예약(지금 이후), 시작 시각순. 정기 휴무가 된 요일의 예약과, 시작부터 종료까지 그날 영업시간 안에 들지 않는 예약. 모든 스탭의 예약이고 고객 없는 예약도 포함한다 (E3). `PATCH /api/staff/{staffId}`의 `pushedReservations`와 같은 모양. 자동 취소하지 않는다 (F12). 없으면 빈 배열 |

- 규칙을 어기면 `invalid` 400이고 `details`에 칸별 사유
- 임시 휴무일은 `POST /api/day-offs`, 스탭 정기 휴무 요일은 `PATCH /api/staff/{staffId}`로 바꾼다
- `GET /api/shop`의 `retentionYears`는 보내도 무시한다. 보관 기간은 `PUT /api/settings`로 바꾼다 (F40)

**`GET /api/service-menus`** 시술 메뉴 (FR-SET-02). 근무자. 예약 화면이 소요 시간 합계를 기본값으로 쓴다 (FR-RSV-01). 페이징 없음 (F22).

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 메뉴 ID |
| `category` | string | 시술 카테고리(3절) |
| `name` | string | 시술명 |
| `price` | number | 가격(원) |
| `durationMinutes` | number | 소요 시간(분), 30분 단위 |
| `cycleMinDays` | number | 기본 주기 최소(일) |
| `cycleMaxDays` | number | 기본 주기 최대(일) |
| `predictionAttribute` | string | 메뉴 예측 속성(3절) `NORMAL` `EXCLUDE` `END_SIGNAL` (E5) |

- 정렬: 카테고리(3절 순서), 그다음 등록 순(ID)

**`POST /api/service-menus`** 시술 메뉴 추가 (FR-SET-02). `OWNER_PIN`. 성공하면 `201`과 `{ "id": number }`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `category` | string | 예 | 시술 카테고리(3절). 매장에 없는 코드면 `invalid` 400. 숨긴 카테고리는 받는다 (F72) |
| `name` | string | 예 | 1~100자, 앞뒤 공백을 빼고 저장 |
| `price` | number | 예 | 가격(원), 0 이상 정수 |
| `durationMinutes` | number | 예 | 소요 시간(분). 30 이상이고 30의 배수 (예: 90 = 1시간 30분) |
| `cycleMinDays` | number | 예 | 기본 주기 최소(일). `1 ≤ cycleMinDays ≤ cycleMaxDays` (카테고리 기본 주기와 같은 규칙) |
| `cycleMaxDays` | number | 예 | 기본 주기 최대(일) |
| `predictionAttribute` | string | 아니요 | 메뉴 예측 속성(3절) `NORMAL` `EXCLUDE` `END_SIGNAL` (E5). 기본 `NORMAL` |

- 규칙을 어기면 `invalid` 400이고 `details`에 칸별 사유
- 새 메뉴는 받은 고객이 없으므로 예측을 다시 계산하지 않는다

**`PATCH /api/service-menus/{menuId}`** 시술 메뉴 수정 (FR-SET-02, FR-VIS-05). `OWNER_PIN`. 보낸 칸만 바꾼다 (F31). 성공하면 `204`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` · `price` · `durationMinutes` · `cycleMinDays` · `cycleMaxDays` · `predictionAttribute` | 추가와 같음 | 아니요 | 추가와 같은 규칙. 최소 ≤ 최대는 바꾼 뒤 값으로 검사한다 |

- `category`를 보내면 `invalid` 400. 카테고리는 바꿀 수 없고 다른 카테고리는 새 메뉴로 추가한다 (F31)
- 기본 주기(`cycleMinDays` · `cycleMaxDays`)나 `predictionAttribute`가 실제로 바뀌면 그 메뉴를 받은 고객 전체의 예측을 같은 트랜잭션에서 다시 계산한다. 이름 · 가격 · 소요 시간만 바뀌면 다시 계산하지 않는다 (FR-SET-02, FR-PRD-01)
- 방문 화면의 "앞으로 ○○ 메뉴를 모두 주기 계산에서 제외"(FR-VIS-05)는 `{ "predictionAttribute": "EXCLUDE" }`만 보낸다
- 다른 매장 · 없는 메뉴면 `not_found` 404

**`GET /api/service-categories`** 시술 카테고리 목록 (FR-SET-02, F84, Keepsy #536). 근무자. 지운 · 끈 카테고리도 넣는다(지난 기록의 이름 표시용). 순서는 3절 「시술 카테고리」. 페이징 없음.

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `code` | string | 카테고리 코드(3절) |
| `name` | string \| null | 이름. 이름을 바꾸지 않은 기본 카테고리는 `null`이고 화면이 코드로 번역한다 |
| `cycleMinDays` · `cycleMaxDays` | number | 카테고리 기본 주기 최소 · 최대(일) |
| `menuCount` | number | 그 카테고리의 메뉴 수 |
| `deleted` | boolean | 지웠거나 업종(F72)에서 끔 |

**`POST /api/service-categories`** 카테고리 추가 (FR-SET-02, F84). `OWNER_PIN`. 성공하면 `201`과 `{ "code": string }`(새 코드 `C{n}`). 화면은 부르지 않는다 (범위 제외, F87).

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `name` | string | 예 | 1~30자, 앞뒤 공백을 빼고 저장. 사용 중인 카테고리와 이름(기본 카테고리는 한국어 이름)이 같으면 `duplicate` 409 (`details`의 칸은 `name`) |
| `cycleMinDays` · `cycleMaxDays` | number | 예 | 기본 주기(일). `1 ≤ cycleMinDays ≤ cycleMaxDays`. 어기면 `invalid` 400 |

**`PATCH /api/service-categories/{code}`** 카테고리 이름 · 기본 주기 수정 (FR-SET-02, F84). `OWNER_PIN`. 보낸 칸만 바꾼다(`name` · `cycleMinDays` · `cycleMaxDays`, 규칙은 추가와 같음). 성공하면 `204`. 화면은 부르지 않는다 (F87).

- 다른 매장 · 없는 · 지운 카테고리면 `not_found` 404. 이름이 겹치면 `duplicate` 409
- 기본 주기가 실제로 바뀌면 그 카테고리에 메뉴 없는 방문이 있는 고객의 예측을 같은 트랜잭션에서 다시 계산한다 (FR-SET-02, FR-PRD-01)

**`DELETE /api/service-categories/{code}?moveTo=&hideMenus=`** 카테고리 삭제 (FR-SET-02, F84). `OWNER_PIN`. 성공하면 `204`. 행을 지우지 않고 숨긴다(`deleted_at`). 지난 방문 · 예측 · 캠페인의 카테고리는 그대로 남는다. 화면은 부르지 않는다 (F87).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `moveTo` | string | 아니요 | 그 카테고리의 메뉴를 옮길 사용 중인 카테고리 코드. 메뉴가 있을 때만 검사하고, 자기 자신이거나 사용 중이 아니면 `invalid` 400 (칸 `moveTo`). 메뉴가 없으면 무시한다. `hideMenus=true`와 함께 보내면 `moveTo`가 우선해 메뉴를 옮긴다 |
| `hideMenus` | boolean | 아니요 | `true`면 메뉴를 옮기지 않고 카테고리와 함께 숨긴다. 기본 `false` |

- 다른 매장 · 없는 · 이미 지운 카테고리면 `not_found` 404. 사용 중인 마지막 카테고리면 `invalid` 400
- 메뉴가 있는데 `moveTo`도 `hideMenus=true`도 없으면 `conflict` 409

**`GET /api/category-cycles`** 카테고리 기본 주기 (FR-SET-02, C16). `OWNER_PIN`. 메뉴 없는 가져온 방문의 예측에 쓴다 (E5). 설정 화면은 이 API 대신 `GET /api/service-categories`의 주기를 읽는다.

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `category` | string | 시술 카테고리(3절). 사용 중인 카테고리만, 3절 순서 (Keepsy #536, 이전: 5개 모두) |
| `minDays` | number | 기본 주기 최소(일) |
| `maxDays` | number | 기본 주기 최대(일) |

**`PUT /api/category-cycles`** 카테고리 기본 주기 수정 (FR-SET-02). `OWNER_PIN`. 위와 같은 모양의 배열을 보내고, 보낸 카테고리만 바꾼다. 성공하면 `204`.

- 사용 중인 카테고리만 한 번씩 보낼 수 있다. 끄거나 지운 카테고리, 두 번 보낸 카테고리, 빠진 `minDays` · `maxDays`, `1 ≤ minDays ≤ maxDays` 위반은 `invalid` 400 (F89, Keepsy #536, 이전: 5개를 모두 한 번씩 보내고 꺼 둔 업종도 값을 그대로 다시 보냄)
- 꺼 둔 업종의 기본 주기는 그대로 남고 다시 켜면 그 값을 쓴다 (F72). `GET /api/service-menus`는 지금처럼 꺼 둔 카테고리의 메뉴도 주고, 가리는 것은 화면이다
- 값이 바뀐 카테고리는 그 카테고리에 메뉴 없는 방문이 있는 고객의 예측을 같은 트랜잭션에서 다시 계산한다 (FR-SET-02, FR-PRD-01)

**`GET /api/day-offs?from=&to=`** 매장 · 스탭 임시 휴무일 (FR-SET-07). 근무자. 캘린더가 휴무일을 고를 수 없게 표시하고(FR-RSV-02), 설정 화면이 목록으로 보여 준다. 페이징 없음 (F22).

| 쿼리 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `from` | string | 예 | 날짜(3절). 이 날부터 |
| `to` | string | 예 | 날짜(3절). 이 날까지(포함). `from` 이후이고 기간은 최대 31일. 어기면 `invalid` 400 |

| 응답 필드 (배열의 원소) | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 휴무일 ID |
| `date` | string | 날짜(3절) |
| `staffId` | number \| null | 스탭 휴무면 스탭 ID, 매장 휴무면 `null` |
| `reason` | string \| null | 사유 |

- 정렬: 날짜순, 같은 날은 매장 휴무 먼저
- 스탭 정기 휴무 요일은 여기 넣지 않는다 (`GET /api/staff?includeInactive=true`의 `regularDaysOff`)

**`POST /api/day-offs`** 휴무일 등록 (FR-SET-07, C7, F92). `OWNER_PIN`. 성공하면 `201`.

| 요청 필드 | 타입 | 필수 | 규칙 |
| --- | --- | --- | --- |
| `date` | string | 예 | 날짜(3절). 오늘(Asia/Seoul) 이후. 지난 날짜면 `invalid` 400 (F32) |
| `staffId` | number \| null | 아니요 | 스탭 휴무면 스탭 ID, 빼거나 `null`이면 매장 휴무. 다른 매장 · 없는 스탭이면 `not_found` 404, 삭제한 스탭이면 `invalid` 400 (FR-ACC-04, F32) |
| `reason` | string \| null | 아니요 | 사유. 100자 이하, 앞뒤 공백을 빼고 빈 값이면 `null`로 저장 |

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | number | 휴무일 ID |

- 그날(오늘이면 지금 이후) 대상의 확정 예약이 하나라도 있으면 `conflict` 409이고 등록하지 않는다 (F92). 매장 휴무면 모든 스탭의, 스탭 휴무면 그 스탭의 예약을 보고, 고객 없는 예약도 포함한다 (E3). `details`는 그 예약 목록, 시작 시각순 `[{ "id": number, "startAt": string, "customerName": string | null }]` (`pushedReservations`와 같은 모양). 예약은 자동 취소하지 않는다 (F12). 다른 날짜 · 스탭으로 옮기거나(`PATCH /api/reservations/{reservationId}`) 취소한 뒤 다시 부른다
- 화면이 목록을 보여 준 뒤 새로 잡힌 확정 예약도 저장 직전에 다시 확인해 막는다. 예약 등록 · 수정과 같은 담당 스탭 행 잠금으로 줄을 세우므로, 동시에 들어오면 먼저 저장된 쪽이 남고 뒤의 휴무 등록은 `conflict` 409, 뒤의 예약은 `reservation_conflict` 409 (F92)
- 같은 날 같은 대상(매장, 또는 같은 스탭)의 휴무가 이미 있으면 `duplicate` 409 (F32). 매장 휴무가 있는 날에 스탭 휴무를 따로 넣는 것은 허용
- 규칙을 어기면 `invalid` 400이고 `details`에 칸별 사유
- 등록한 날은 예약 가능 시간에서 빠진다 (FR-RSV-04)

**`DELETE /api/day-offs/{dayOffId}`** 휴무일 삭제 (FR-SET-07). `OWNER_PIN`. 본문 없음, 성공하면 `204`. 그날 다시 예약할 수 있다.

- 다른 매장 · 없는 휴무일이면 `not_found` 404

**`GET /api/settings`** 매장 설정값 (FR-SET-03 · 04 · 06). `OWNER_PIN`. 가입 직후에는 아래 기본값이다.

| 응답 필드 | 타입 | 설명 |
| --- | --- | --- |
| `churnSignalCapDays` | number | 이탈 신호 기간 상한(일). 기본 120 (FR-SET-03, C15) |
| `attributionDays` | number | 귀속 기간(일). 기본 14 (FR-SET-04, FR-ANL-03) |
| `dailySendLimit` | number | 일 발송 한도(건). 기본 500 (FR-SET-04, FR-CMP-12, B1) |
| `resendBlockDays` | number | 재발송 제한 기간(일). 기본 7, 0이면 제한 없음 (FR-SET-04, FR-CMP-02, B2) |
| `virtualFailurePercent` | number | 가상 발송 무작위 실패 비율(%). 기본 0 (FR-CMP-10, F17) |
| `retentionYears` | number | 보관 기간(년). 기본 3 (FR-SET-06, D3) |

- 가상 단가는 화면에서 바꾸지 않아 넣지 않는다 (명세서 5장 shop)

**`PUT /api/settings`** 매장 설정값 수정 (FR-SET-03 · 04 · 06). `OWNER_PIN`. 위와 같은 모양을 통째로 보낸다. 성공하면 `204`. 바꾼 값은 그 값을 쓰는 계산(예측 상태 · 귀속 · 발송 한도 · 재발송 제한 · 가상 발송 · 파기 대상)이 다음 요청부터 읽는다.

| 요청 필드 | 타입 | 필수 | 규칙 (F40) |
| --- | --- | --- | --- |
| `churnSignalCapDays` | number | 예 | 30~365 |
| `attributionDays` | number | 예 | 1~60 |
| `dailySendLimit` | number | 예 | 1~10,000 |
| `resendBlockDays` | number | 예 | 0~60 |
| `virtualFailurePercent` | number | 예 | 0~100 |
| `retentionYears` | number | 예 | 1~5 (D3) |

- 칸이 빠지거나 범위를 벗어나면 `invalid` 400이고 `details`에 칸별 사유. 하나라도 틀리면 아무것도 바꾸지 않는다
- 보관 기간을 바꾸면 동의서 고지 문구(`GET /api/shop`의 `retentionYears`)도 같이 바뀐다 (FR-SET-06)
