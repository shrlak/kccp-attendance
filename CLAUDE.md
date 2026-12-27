# KCCP Attendance — project memory

Korean church (한국중앙교회 피츠버그) attendance system, serving **two departments out of one
app**: 대학·청년부 and 장년부. The active app is a **React + Vite + TS** SPA in `web/`; the legacy
single-file `index.html` was removed at cutover (recoverable from git history). **Production is
live** at https://shrlak.github.io/kccp-attendance/.

## Stack & layout
- `web/` — React + Vite + TypeScript, Tailwind v4 (`@theme` in `web/src/index.css`), Zustand,
  TanStack Query, react-i18next (ko/en in `web/src/i18n/*.json`), React Router, Vitest + RTL.
  Fonts: Jua (display) + Gowun Dodum (body) — rounded/cute Korean.
- `supabase/functions/attendance-api/index.ts` — single Deno edge function (the API gateway,
  uses the **service-role key** → bypasses RLS). `auth.ts` has `verifyAdmin`/`scopeFilter`/
  `inScope` and owns the 부(partition) model. `web/src/lib/partition.ts` is its client mirror —
  keep the two in step, or the UI will offer 부서 the server then rejects.
- `supabase/migrations/` — schema. Prod project ref: `loovulhchmmwagtvjnhc`.

## Auth / data model (post-cutover)
- **부(部) = the partition, and the boundary is the Postgres SCHEMA.** 대학·청년부 (`'youth'`)
  lives in `public`, 장년부 (`'adult'`) in `adult` (migration `20260807`) — separate tables,
  separate sequences, separate backups. Reading `public.members` with no filter at all returns
  zero 장년부 people, because they are not in that table. Two departments, one screen, one
  edge function, one Supabase project; **two databases in every way that matters.**
  - `auth.ts` `dbOf(sb, partition)` is **the one place a 부 becomes a database handle.** In the
    request handler that shows up as `adb` (set by `auth()`), and **every authenticated route
    must use `adb.from(...)`, never `sb.from(...)`, for the six tables a department owns**:
    members · devices · attendance_log · member_roles · config · audit_log. `sb.from(...)` in a
    hardened route is a bug — it writes 장년부 data into 대학·청년부's tables.
  - Shared/global tables stay on plain `sb`: `login_log` + `ip_geo`/`gps_geo` (system-wide
    sign-in trail, readable only by the designated viewer), and the legacy `events` /
    `pending_registrations`. The legacy unauthenticated routes (`/api/export/*`,
    `/api/report/html`, `/api/backup`) read `public` and are therefore 대학·청년부-only for free.
  - `scopeFilter()`/`inScope()` still exist and still matter, but for a **different** job now:
    the 동산/셀 scoping a 리더 needs *inside* their own department, plus belt-and-braces on the
    부서. `inScopeGroup()` is the 부서-only twin for write *destinations* ("register a 새가족
    into this 부서"), which must not demand a 동산 the leader hasn't assigned yet.
  - Settings need no `_adult` suffix scheme: **each schema has its own `config` row (id=1)**
    with ordinary column names. Same for `audit_log` — each 부's admin tab reads its own table
    with no filter. The one deliberate cross-schema read is the card-scan quota
    (`cardScanUsage` sums both), because that limit belongs to a single shared API key.
- **Admin auth = a shared team password (works from ANY device)**: **셋뿐이다** — `kccpadmin` →
  `super_admin` panel, `kccpwelcome` → `welcoming` dashboard (**대학·청년부 전용**, 장년부에는
  이 역할로 들어오는 비밀번호가 없다), **`kccpadults` → the 장년부 panel** (`super_admin` inside
  the adult partition — that department runs itself end to end, so it gets settings/동산/관리자
  for its own people and nothing else). **리더 공용 비밀번호(`kccpleaders`)는 없앴다**: 리더의
  권한 범위는 자기 동산인데 공용 비밀번호는 사람을 가리키지 못해 그 범위를 짚을 수 없었고,
  그래서 그 비밀번호로 들어온 리더는 실제로는 대학·청년부 명단 전체를 보고 있었다. 리더는 구글
  로그인으로 들어온다 (members 행이 잡히므로 `scopeFilter`가 자기 동산으로 좁힌다). 지금 그 값은
  다른 틀린 비밀번호와 똑같이 거절된다. In `auth.ts` `SUPER_PASSWORD` / `WELCOMING_PASSWORD` /
  `ADULT_PASSWORD`, or env overrides; `passwordGrant()` maps password→{role, partition}. All are
  break-glass logins covering their own 부's roster; a password typed on a personal device linked
  to a roled member keeps that member's scope instead — **but only when the grant is in the same
  partition as the password**, so the 장년부 password on a 청년부 리더's phone falls back to
  break-glass rather than handing over the 청년부 scope. No email/Supabase Auth.
- `members` (UUID identity) ⟵ `devices.member_id` / `attendance_log.member_id`; roles in
  `member_roles` (super_admin / leader / pastor / welcoming). Leaders are scoped by group+동산
  (summer mode: KM leaders span 대학부+청년부 = 합동). Pastor is read-only.
- **학기 일정 = 2년치 롤링 목록** (`config.semester_schedule`, `[{year,season,start,end}]` with
  real dates): the 설정 탭 edits the 6 terms that haven't finished (2 academic years). A term that
  ends leaves that window and a fresh one is appended at the back (`rollSchedule`, run on every
  `/api/roster`); finished terms stay stored (last 12) because the archives need the dates the term
  actually ran on. `config.semester_dates` is now just the recurring MM-DD **fallback template** for
  years the list doesn't cover, re-derived from the list on save (`scheduleToDates`). Every date
  helper resolves a term through `termRange(year, season, calendar)` — web `lib/semester.ts`
  (`calendarOf`/`TermCalendar`, fed by `api.ts` `configCalendar(cfg)`), server `term.ts`.
- **여름 모드 is derived, not a toggle**: `term.ts` `isSummerTerm(오늘, config.semester_dates)` —
  on for exactly the 여름학기, off the day after. `config.summer_mode` is dead (never read/written);
  the 설정 탭 shows the state, not a switch.
- **학기 종료 롤오버** (`rolloverDongsan`, runs on the first `/api/roster` after a term ends, once
  per term via `config.dongsan_reset_term`): freezes that term's 동산 편성 into
  `config.dongsan_history` (`{term:{endedAt,subgroups,names,leaders}}`, last 12 terms), then clears
  every member's/device's 동산 + `dongsan_names` + `dongsan_leaders`. `attendance_log.subgroup` is
  left alone (it's that Sunday's record). A NULL `dongsan_reset_term` only seeds the marker — no
  retroactive wipe. The roster returns the (scoped) history so 지난 학기 출석부 keeps its 동산 blocks.
- **A finished 학기 is frozen, roster and 동산 both** (`archive.ts`). Where a term has a snapshot
  it is that term's *only* 동산 source (`archiveGroupBy` no longer falls back to `m.subgroup`) —
  someone the snapshot skips was 동산 미지정 back then, so a later reassignment can't add a block
  to a finished sheet, and re-downloading a term always yields the same workbook. Each period
  also gets its own roster (`periodRoster`): attendance inside the period or a place in that
  term's snapshot proves membership, otherwise `registration_date` — or, when that's blank, the
  member's **first check-in ever** (`firstSeenByName`) — must fall on or before the period's end.
  So a later joiner starts at the term they actually joined, and a 학년도/역년 workbook applies
  all of this per term sheet. The Full Log's 합계 is scored over the union of those rosters.
- `/api/config`는 무인증 경로(랜딩도 부른다)라 신원을 풀지 않고 두 부의 블록을 함께 내려준다
  (`{...youth, adult:{...}}`); 웹은 `useAppConfig()`에서 한 번만 고른다 — 화면 코드는 예전처럼
  `cfg?.summerMode` / `configCalendar(cfg)`를 쓰면 자기 부의 값을 보게 된다. 담긴 것은 날짜와
  색뿐이라 사람 정보가 아니다.
- **장년부는 하위 단위를 "셀"이라 부르고, 셀 이름은 고정이다.** 데이터는 같은 칸
  (`members.subgroup`)이고 이름만 다르다: 대학·청년부는 동산·동산지기·부동산지기, 장년부는
  셀·셀장·부셀장. 화면 문구는 **i18next context**가 맡는다 — `usePartitionT()`가 `t(key,
  {context: partition})`를 걸어 주므로 번역 파일에는 실제로 달라지는 키만 `_adult`로 덧붙이면
  되고(`dongsanNames_adult` …), 없는 키는 원래 문구로 되돌아간다. 번역 파일 밖에서 조립되는
  라벨(엑셀·PDF·출석부 이미지의 언어별 문자열 표)은 `lib/partition.ts` `unitTerms()`를 쓴다.
  **학기 종료 롤오버는 장년부 셀을 초기화하지 않는다** (`RESETS_SUBGROUPS_EACH_TERM`는
  `['youth']`): 스냅숏만 떠서 지난 학기 출석부를 고정하고, 이름·셀장·멤버 배정은 그대로 둔다 —
  바뀌는 것은 셀장·부셀장뿐이기 때문. 웹 쪽 짝은 `subgroupsResetEachTerm()`.
- **장년부 명단은 교회 스프레드시트에서 그대로 옮겨 왔다** (184세대 → 322명, prod
  `adult.members`). 원본이 세대 단위(한 줄에 부부, 전화 D/E·생일 G/H·세례여부 I가 남/여 자리)
  라 사람 단위로 가르기만 하고 **값은 한 글자도 다듬지 않았다** — 전화 표기, 주소 한 줄,
  '집사/권사' 같은 세례여부 문구, 이름에 붙은 `(이사)`까지 원문 그대로다. 어느 사람 것인지
  확실하지 않은 값은 넣지 않고 `notes`에 원문을 남겼고, 가른 뒤에도 되돌릴 수 있도록 그 세대의
  **원본 행 전체가 `adult.members.source_row`(jsonb, `20260809`)** 에 들어 있다. 한 세대는
  `household_id`로 묶인다. 셀 19개와 셀장·부셀장은 교회의 셀 편성표에서 왔고 `adult.config`의
  `dongsan_names`/`dongsan_leaders`에 산다 (`20260810`은 첫 설정만 장년부 것으로 바로잡고,
  이미 편성이 들어 있으면 손대지 않는다). 셀 탭의 `DongsanLeadersEditor`가 그 편집기다 —
  드롭다운은 그 셀 사람들에 **이미 지기로 적혀 있는 바깥 사람을 더한 것**(`leaderOptions`)이라,
  명단과 편성표가 어긋나도 이름이 조용히 지워지지 않는다.
- **여름 합동은 대학·청년부만의 장치**라 장년부에는 존재하지 않는다 (`summerNow(cfg,'adult')`은
  언제나 false, `scopeFilter`도 장년부는 합동으로 승격하지 않는다). 학기 종료 롤오버도 부서별로
  따로 돌며, 편성을 비울 때 자기 부 멤버/기기만 건드린다.
- **RLS is deny-all** on every table in **both** schemas (no anon/authenticated policies); the
  edge function (service-role) is the only data path. The `adult` schema is exposed to PostgREST
  (the migration appends it to `authenticator`'s `pgrst.db_schemas` — appends, never overwrites,
  or Supabase's own `graphql_public` disappears) so `.schema('adult')` can reach it at all.
- 동산지기/부동산지기 are a **display-badge** system (`config.dongsan_leaders`), distinct from the
  `leader` admin role.
- **동산 배정은 최고관리자만의 일이 아니다** (`auth.ts` `canAssignDongsan`): 리더와 **새가족팀
  (kccpwelcome)** 이 같은 자격으로 배정한다 — 새가족팀은 새로 온 사람을 등록하고 어느 동산으로
  보낼지까지 챙기는 자리라, 배정을 못 하면 등록만 해 두고 매번 최고관리자에게 부탁하게 된다.
  둘 다 **자기가 동산지기/부동산지기면 막힌다** (자기 동산으로 사람을 끌어올 수 있으므로;
  공용 비밀번호 로그인은 멤버 행이 없어 지기일 수가 없다). 목사는 읽기 전용이라 언제나 아니다.
  같은 함수를 `/api/roster`의 `canBulkSubgroup`과 `/api/admin/members/bulk-subgroup`이 함께
  읽는다 — 화면과 서버가 갈리면 버튼은 보이는데 403이 난다. `GET /api/admin/dongsan-names`도
  그만큼 열려 있다 (`canReadDongsanNames`): 배정할 수 있는 사람은 고를 이름을 볼 수 있어야
  드롭다운이 빈 채로 남지 않는다. **동산 이름을 만들고 동산지기를 지정하는 것(동산 탭·POST)은
  여전히 최고관리자뿐** — 배정과 편성은 다른 일이다.
- **중복 등록은 자동 병합**: `/api/admin/kiosk-new-member` · `/api/share/new-member` find an existing
  member with the same name + 부서 (and no conflicting phone/생년월일) and update it with the newer
  values instead of inserting a second row — device and attendance history carry over, 등록일자 keeps
  the earlier date so the sheet doesn't blank out past Sundays. Audited as `new-member-merge`.
- **카드 인식은 빈 칸이 있어도 등록한다 — 소속 하나만 빼고** (`features/admin/cardRegistration.ts`).
  종이는 사람이 손으로 채우는 것이라 이름이 안 읽히거나 소속 네모가 안 찍힌 카드가 늘 있는데,
  그때 `CardScanDialog`가 등록을 거절하면 그 사람은 어디에도 남지 않고 종이는 곧 사라진다 —
  빈 칸은 나중에 멤버 탭에서 언제든 채운다. 그래서 빈 칸마다 **우리가 채운 값을 등록 버튼 위에
  적어 주고** 등록은 그대로 진행한다 (조용히 지어낸 값은 나중에 아무도 못 찾는다). 규칙 둘:
  - **이름이 비면 `이름 미기재 08-17 14:23:05`** (Eastern, 초까지). 이름은 이 시스템의 신원이라
    (출석부·키오스크·시트 연동이 이름으로 사람을 찾는다) 빈 이름을 넣을 수 없고, **시각이
    붙는 이유는 유일성**이다 — 서버의 중복 병합은 이름+부서로 찾으므로 자리표가 같으면 연락처
    없는 빈 카드 두 장이 한 줄로 합쳐진다 (등록을 막지 않으려던 것이 사람을 잃는 것으로
    돌아온다). 화면 언어와 무관하게 한글 하나로 둔다 — 저장되는 것은 UI 문구가 아니다.
  - **대학·청년부 카드의 소속은 필수다 — 비면 그 카드만 멈춘다** (`needGroup`, 경고 블록의
    `scan.needGroup` + 누르면 `scan.groupRequired`). 그 네모가 곧 부서인데(대학생 → 대학부,
    나머지 → 청년부) 부서는 명단·출석부·통계·내보내기가 모두 갈라 보는 축이라, 예전처럼
    `적는 사람의 부서 → 청년부`로 떨어뜨리면 그 사람은 명단에 들어가되 **틀린 칸에** 들어간다
    — 이름 자리표와 달리 임시라는 표가 화면에 남지 않아 아무도 고치러 오지 않는다. 이름을
    자리표로 채우는 것과 갈리는 지점이 여기다: 이름은 나중에 그 사람을 찾을 수 있게만 하면
    되지만 부서는 **지금 정해지지 않으면 틀린 값이 사실처럼 남는다**. 네모는 이 화면에서
    바로 찍으면 되므로 종이가 사라지기 전에 끝나고, 못 읽는 카드는 '이 카드 건너뛰기'가 그
    자리다 (묶음의 나머지는 그대로 이어진다). 장년부 카드에는 그 물음 자체가 없다.
  서버(`name and group required`)는 그대로 둔다 — 화면이 언제나 둘을 채워 보내므로 이 길에서는
  걸리지 않고, 다른 경로가 실수로 빈 이름을 보내는 것은 계속 막아야 하기 때문.
- **새가족 등록의 필수 칸은 이름과 소속(=부서) 둘뿐이다 — 키오스크도 카드 사진도 같다**
  (`NewMemberDialog` · `CardScanDialog`). 나머지 칸은 비어 있어도 등록되고 빈 칸은 멤버
  탭에서 채운다. 그 둘만 남은 것은 **둘 다 그 사람이 명단의 어디에 서는지를 정하는 값**이기
  때문이다: 이름은 이 시스템의 신원이고(출석부·키오스크·시트 연동이 이름으로 찾는다), 소속
  네모는 곧 부서다(`groupForAffiliation`). 한때는 소속도 없앴었는데 — 비었을 때 넣을 값이
  있으니(`적는 사람의 부서 → 청년부`) 그 칸 때문에 사람을 못 올릴 이유가 없다는 것이었다 —
  그 값은 **맞는지 아닌지를 아무도 확인하지 않는 사실**로 명단에 앉았다. 등록을 막지 않으려던
  것이 틀린 부서를 남기는 것으로 돌아온 셈이라, 묻는 쪽으로 되돌렸다. 카드 사진 쪽에서 이름만
  자리표로 채우고 소속은 막는 것도 같은 이유다 (위 항목). 화면에도 한 줄로 적어 둔다
  (`kiosk.newMember.optionalHint`) — 비워도 되는지 몰라 붙들려 있는 것이 그때 필수를 줄인
  이유였으므로, 무엇이 필수인지는 화면에 적혀 있어야 한다.
  - **장년부에는 그 둘이 다 없다 — 필수 항목이 없다.** 그 부의 키오스크 등록은 세대 카드를
    받아 적는 자리라(부부·주소·연락처가 한 장에 있다) 이름 한 칸 때문에 막히면 잃는 것이
    사람 하나로 끝나지 않는다. 이름이 비면 거절하는 대신 **카드 사진 등록과 같은 자리표**를
    넣는다 (`cardMemberName` — 시각까지 붙는 이유는 서버의 중복 병합이 이름+부서로 사람을
    찾기 때문: 자리표가 같으면 연락처 없는 두 사람이 한 줄로 합쳐진다). 지어낸 값은 조용히
    넣지 않고 등록 버튼 위에 적어 준다 — 카드 사진 쪽 안내(`admin.newfamily.scan.autoName`)를
    그대로 쓴다. 안내 문구는 `optionalHint_adult`(필수 없음)로 갈린다. **서버는 그대로 둔다**
    (`name and group required`): 화면이 언제나 이름과 부서를 채워 보내므로 이 길에서는 걸리지
    않고, 다른 경로가 빈 이름을 보내는 것은 계속 막아야 한다.
  - **장년부 카드 밑에는 '추가 정보' 한 칸이 있다** (`ExtraNotes`, `members.notes`로 저장 →
    멤버 탭의 '메모'에서 이어 쓴다). 카드 **안**이 아니라 밑인 이유는 그 화면이 인쇄된 종이를
    그대로 옮긴 그림이라서다 — 종이에 없는 칸을 그 안에 그리면 받아 적는 사람이 어느 것이
    종이의 칸인지 알 수 없게 된다. **배우자 행에는 옮겨 적지 않는다**: 주소·전화처럼 한 세대의
    사실이 아니라 그 사람의 사정이다. 서버는 병합일 때 **덮어쓰지 않고 잇는다**
    (`mergeNotes`) — 그 칸에 담기는 것은 값이 아니라 문장이라(시트 연동이 적어 둔 출처, 지난번
    등록의 메모) 새 한 줄이 지우면 그런 문장이 있었다는 것조차 알 수 없다.
- **손으로 적는 등록 창은 하나다 — 키오스크와 새가족 탭이 함께 쓴다**
  (`features/admin/NewMemberDialog.tsx`, 새가족 탭 오른쪽 위 **'직접 등록'**). 종이는 있는데
  사진이 없는 카드, 전화로 받아 적은 사람은 관리자 패널로 들어올 길이 카드 사진 하나뿐이라
  키오스크를 열어야 했다. 그 창이 **컴포넌트 하나**인 이유는 `AttendanceGrid`·`NewFamilyFacts`와
  같다: 같은 종이를 두 화면이 각자 그리면 한쪽만 고쳐지고 어느 쪽이 이 시스템의 등록 화면인지
  알 수 없게 된다 (그래서 `features/kiosk/KioskNewMemberDialog`가 여기로 옮겨 왔다 — 카드 그림도
  장년부 카드도 배우자·자리표 규칙도 전부 admin 밑에 있고, 키오스크는 그 중 한 호출자다).
  갈리는 것은 **오늘 출석까지 찍는가** 하나뿐이라 `checkinChoice`로 받는다: 키오스크는 언제나
  찍고(지금 그 자리에 선 사람을 맞는 자리다), 새가족 탭은 고를 수 있다 — 밀린 카드를 주중에
  옮겨 적을 때 오늘 출석이 함께 찍히면 오지 않은 주일에 사람이 선다. 스위치와 문구는 카드 사진
  등록의 그것을 그대로 쓰고(`scan.checkinToday`), **버튼의 말이 그 스위치를 따라간다**
  (등록 후 출석 ↔ 등록). 명단을 바꾸는 일이라 목사(읽기 전용)에게는 두 등록 버튼이 다 없다.
- **장년부 카드의 배우자는 사람 하나를 더 만든다** (`features/admin/adultSpouse.ts`). 장년부
  카드는 세대 단위라 본인 칸 아래 동행가족 표가 있는데, 자녀는 출석을 찍지 않으므로 그 표
  (`members.family`) 안에 남는 것으로 끝나지만 **배우자는 자기 출석을 찍는다** — 주일마다
  키오스크 앞에 서는 사람이 둘인데 명단에 하나뿐이면 나머지 한 사람은 손님으로 찍히거나 아예
  안 찍힌다. 그래서 관계 칸이 배우자를 가리키는 줄(`배우자`·`남편`·`아내`·`부인`·`와이프`·`처`·
  `spouse`/`husband`/`wife`, 대소문자·덧말 무관)은 **멤버 행을 따로 하나 더** 만든다. 새로 정한
  규칙이 아니라 `20260808`이 처음부터 예상해 둔 모양이다 ("부부는 각자 출석을 찍어야 하므로 멤버
  행이 둘이지만, 주소·전화·자녀는 한 세대의 것이다") — 그 둘을 묶는 값이 `household_id`이고,
  **클라이언트가 UUID를 만들어 두 요청에 같이 싣는다** (서버는 UUID 모양일 때만 받는다; 아니면
  버리고 등록은 그대로 진행한다 — 세대 묶음이 빠진 등록은 예전과 같은 등록이지만 등록이 안 되는
  것은 사람을 잃는 것이다).
  - **세대의 것과 사람의 것을 가른다**: 주소·집 전화·참석동기·교회등록 의사·방문 일자·등록일·
    동행가족 표는 카드 한 장의 사실이라 그대로 복사하고, 이름·영문 이름·성별·생년월일·
    세례여부는 그 줄에 적힌 그 사람의 것으로 채운다. **복사하지 않는 것이 셋**: 교우 등록번호
    (한 사람에게 발급된 번호라 둘이 들면 그 번호로 사람을 찾을 수 없다), 직장·학교명(카드에 한
    칸뿐이고 그건 본인 것이다), 그리고 **이메일**. 휴대폰은 복사한다 — 카드에 번호가 하나뿐이라
    그것이 세대의 유일한 연결 고리다.
  - **이메일은 사람을 가리키는 열쇠라 둘이 들 수 없다**: `adult.members`의 `members_lower_idx`가
    `lower(email)`에 걸린 **유니크 인덱스**다(`email IS NOT NULL`인 줄만). 구글 로그인이 이메일로
    members 행을 찾으므로 교우 등록번호와 똑같은 이유고, **빈 문자열도 그 인덱스에 들어간다** —
    그래서 `''`를 복사해도 두 번째 사람에서 걸린다. 복사하면 배우자 등록이 통째로 실패하는데
    본인은 이미 들어간 뒤라 **배우자 한 사람만 조용히 빠진다**. 그래서 아예 보내지 않아
    (`spousePayload`) 열이 NULL로 남고, NULL은 그 인덱스 밖이다.
    - **이건 배우자만의 함정이 아니었다.** 본인 등록(`adultPayload`)이 빈 이메일을 `''`로 실어
      보내고 있어서, 이메일을 적지 않은 장년부 사람이 둘이 되는 순간 두 번째 등록이 통째로
      거절되고 화면에는 이유를 알 수 없는 **"Could not create member"** 만 남았다 (프로덕션에
      `''` 한 줄이 이미 있었으므로 실제로는 **그 다음 등록부터 전부** 막혔다 — 필수 칸을 없애
      이메일이 늘 비게 된 뒤 곧바로 드러났다). 이제 셋이 함께 막는다: `adultPayload`가 빈 칸을
      **싣지 않고**, 서버가 등록·멤버 편집 두 길에서 빈 칸을 **NULL로 적고**(`adultColValue`,
      `ADULT_NULL_IF_BLANK` = visit_date·email), `20260823`이 남아 있던 `''`를 NULL로 되돌리며
      **인덱스가 빈 문자열을 아예 세지 않게** 한다. 이메일이 있는 사람들 사이의 유일성은 그대로다.
  - `처남`·`처제`·`처형` 따위는 '처'를 품고 있지만 배우자가 아니라 먼저 걷어낸다. 틀리려면
    **놓치는 쪽으로** 틀린다: 배우자를 놓치면 사람이 한 명 빠지지만, 처남을 배우자로 읽으면
    있지도 않은 부부가 명단에 생긴다.
  - 판독 프롬프트가 **관계 칸을 적힌 그대로 옮기게** 한다 (`gemini.ts` 규칙 9). 모델이 '아내'를
    '가족'으로 고쳐 쓰면 배우자가 명단에 올라가지 않는다.
  - 성별만은 **표기를 옮겨 담는다** (`normalizeGender`, M/F → 남/여). 이 칸의 말은 '남'/'여'
    둘뿐인데(엑셀의 칸 색도 멤버 편집 창의 선택지도 그 말만 안다) 영문 이름을 쓴 카드는 성별도
    'M'/'F'로 읽혀 온다. 모르는 값은 적힌 그대로 둔다 — 지우면 그 칸에 뭐가 있었는지가 사라진다.
  - 이 규칙이 서기 전에 들어온 카드들은 `20260820`이 소급해 올린다 (같은 규칙·같은 칸을 SQL로
    옮겨 적은 것이라 `spousePayload`가 그 짝이다). 이름이 같은 장년부 멤버가 이미 있으면 만들지
    않고 — 서버의 중복 병합과 같은 열쇠다 — **기기도 출석도 만들지 않는다**: 그 사람이 그날
    왔다는 기록이 우리에게 없다. 장년부 멤버 301명 중 298명이 이미 기기 없이 그렇게 있다.
  - 등록은 **본인 먼저, 배우자는 그 뒤에 한 명씩**이고 한 명이 실패해도 이미 들어간 본인을
    되돌리지 않는다 (빠진 사람만 다시 넣으면 된다). 누가 함께 등록되는지는 등록 버튼 위에
    이름으로 적어 준다 — 명단에 사람이 하나 더 생기는 일이라, 나중에 "이 사람은 어디서 왔지"가
    되지 않도록. 그 안내가 `SpouseNotice`라는 **자기 컴포넌트**인 이유는 화면이 아니라 컴파일러
    쪽이다: 위쪽 렌더가 동행가족 표까지 훑기 시작하면 사진 배치를 도는 서로 부르는 함수들
    (`processFile` ↔ `nextPhoto`)이 React Compiler의 "선언 전 참조"에 걸려 컴포넌트가 통째로
    최적화에서 빠진다.
- **새가족 카드 사진 등록 링크는 부마다 하나씩**, 로그인이 없다: 대학·청년부 `/share`,
  **장년부 `/share/adult`** (`routes.tsx` → `ShareTargetScreen partition="adult"`). 부마다 종이가
  다르고 담기는 표도 다르므로 문을 따로 둔다 — 장년부 링크로 들어온 사진은 장년부 카드로만 읽고
  (`extract-card`가 `partition`을 받아 `CARD_PROMPT_ADULT`로 간다) 장년부 명단에만 들어간다
  (서버가 `partitionOfGroup(group)`과 링크의 부가 맞을 때만 받는다). 프로덕션 주소는
  `https://shrlak.github.io/kccp-attendance/share` · `.../share/adult`. `share.html`(아이폰
  홈 화면 진입점)은 대학·청년부 `/share`로만 간다 — iOS는 매니페스트의 `start_url` 하나만
  따라가므로 부마다 문서를 하나씩 두어야 하는데, 장년부는 주소를 직접 나눠 주는 것으로 충분하다.
- **멤버 삭제는 출석 기록을 지우지 않는다**: 단일 `/api/admin/member/delete`와 다중
  `/api/admin/members/delete` 모두 `members` 행만 지운다. 연결 기기·권한은 CASCADE로 없어지고,
  `attendance_log.member_id`는 `ON DELETE SET NULL`이 되지만 이름·날짜·당시 부서/동산이 담긴
  출석 행은 그대로 남는다. 다중 삭제는 요청한 전원이 관리자 범위 안일 때만 한 번에 처리한다.
- **방문 기록은 지울 수 있다** (`POST /api/admin/visitor/delete`, 방문자 탭의 줄마다 휴지통).
  키오스크에서 손으로 찍히는 이름이라 오타·중복·시험 삼아 찍어 본 줄이 남는데, 방문자는 멤버가
  아니라 멤버 탭에서 고칠 자리조차 없었다. **지우는 단위는 화면의 한 줄, 곧 이름+날짜다** —
  `visitors.ts` `visitorsByDate`가 같은 이름·같은 날의 줄을 하나로 접어 보여주므로, id 하나만
  지우면 접혀 있던 줄이 다음 새로고침에 그 사람을 되살린다. 그래서 서버가 그 이름·그 날의
  `is_guest` 행을 **전부** 지운다 (멤버 삭제와 반대로 여기서는 출석 행 자체가 그 방문자다 —
  멤버 행이 없어 남겨 둘 사람이 없다). 볼 수 있는 사람만 지운다: 방문자는 동산이 없어
  `/api/roster`가 자기 부 전체를 보는 관리자에게만 실어 보내므로(`seesWholePartition`) 같은
  조건을 서버가 다시 걸고, 목사(읽기 전용)에게는 버튼이 없다. 감사 기록 `visitor-delete`.
- **상태 표기 = a list per member** (`members.status_marks` `[{note,start,end}]`; the old single
  `status_note/start/end` trio is still mirrored by the server and read as a one-entry fallback).
  `web/src/lib/status.ts` is the single reader: 귀국/이주 hides the member from the **출석부**
  (when the mark covers the whole shown stretch — a mid-term departure keeps its earlier O/X) and
  from the **키오스크** (along with 방학, `hiddenFromKiosk`); 방학 also drops out of the 통계
  denominator. Other notes (돌아옴 …) just grey out their dates.
- **Login history is 김호연-only**: `/api/admin/login-log` (login_log + `ip_geo` IP→place
  cache, filled from ipwho.is) is gated by `canViewLoginLog` in `auth.ts` — requires
  super_admin **and** memberId == `LOGIN_LOG_VIEWER_MEMBER_ID` (김호연's UUID, env-overridable),
  so a bare shared password never qualifies. `/api/admin/verify` returns the flag; the web
  Admins tab hides the section for everyone else. **Precise location**: the web verify call
  sends the browser's GPS via `X-Geo-Lat/Lon/Acc` (best-effort `getLoginPosition()`; prompts
  once, null if denied) → stored on login_log (`20260726` migration) → reverse-geocoded to a
  street address at read time via Nominatim, cached in `gps_geo`. Falls back to the ip_geo
  city estimate when GPS wasn't granted; the viewer shows a 정확/대략 (precise/approx) badge.
  **두 부 모두에서 보인다** — login_log는 부서를 가리지 않는 공용 표라 어느 패널에서 보든 같은
  목록이고, 아래의 부 건너가기를 해도 memberId는 그대로라 권한이 따라간다. 다만 **목록 자체는
  부를 넘지 않는다**: `/api/admin/login-log`가 `partition.eq.<내 부>` + `partition.is.null`로
  걸러서, 대학·청년부 비밀번호로 들어온 로그인은 대학·청년부 패널에서만, 장년부 비밀번호로
  들어온 것은 장년부 패널에서만 보인다 (저쪽을 보려면 부를 건너간다). 남는 두 묶음은 **부서별로
  갈라서** 보여준다 (`admins.ts` `groupLoginsByPartition`, 순서는 대학·청년부 → 장년부 →
  부 미기록으로 **고정** — 부는 닫힌 집합이라 자리가 움직이면 매번 찾게 된다). 그러려면 로그인
  마다 그때 들어간 부가 남아야 하므로 `login_log.partition` (`20260814`): 사람의 소속에서
  유도할 수 있는 값이 **아니다** — 유도하면 두 부를 오가는 사람의 장년부 로그인이 전부
  대학·청년부로 읽힌다. 같은 이유로 1시간 중복 제거 키에도 부가 들어간다. 지난 기록은
  `member_id`가 어느 스키마에 있느냐로 되살렸고, 공용 비밀번호 로그인은 **역할로** 가렸다
  (`20260815`): 비밀번호마다 주는 역할이 다르고 역할은 기록돼 있다 — `leader`(당시의
  kccpleaders, 지금은 없앤 비밀번호) · `welcoming`(kccpwelcome) · 레거시 `staff`는 대학·청년부
  에만 있던 비밀번호다. `super_admin`만
  둘(kccpadmin/kccpadults)이 겹치는데, kccpadults는 **2026-08-10 03:14 EDT(#222 배포)에 처음
  생겼으므로** 그 전 것은 kccpadmin일 수밖에 없다. 그래서 남는 진짜 미상은 그 뒤의 super_admin
  공용 로그인 몇 건뿐 → '부 미기록'. 그 NULL 줄들은 **양쪽 패널에 다 남긴다**: 한쪽에 몰면
  있지도 않은 사실을 주장하는 것이고, 한쪽에서 지우면 어디에서도 볼 수 없게 된다.
- **한 계정만 두 부를 다 본다** (`auth.ts` `CROSS_PARTITION_EMAILS`, 기본 `spencerkim1235@
  gmail.com` = 김호연, env override 가능). 보통 부는 고르는 것이 아니라 **이메일이 어느 스키마의
  members에서 나오느냐**로 정해지는데(그 길 하나뿐이다), 이 이메일만은 로그인 뒤 어느 부의
  패널로 들어갈지 **고른다** — `PartitionChoice` 화면, 그 뒤로는 헤더의 전환 버튼(건너갈 쪽의
  이름이 적혀 있다)으로 오간다. 장년부 members에 행을 하나 더 만들어 주는 방법은 쓰지 않았다:
  그러면 명단·출석부·통계·백업이 전부 교인이 아닌 사람을 한 명 세게 된다.
  - 고른 값은 `X-Partition` 헤더로 매 요청 실려 나간다. **요청이지 권한이 아니다** —
    `resolveAdmin`이 그대로 `verifyAdminJwt`에 넘기고, 거기서 `canCrossPartitions(email)`인
    로그인에만 적용된다. 비밀번호 경로는 아예 읽지 않는다 (비밀번호가 이미 부를 뜻한다).
  - 건너간 쪽에는 그 사람의 members 행이 없다. 그래서 그 부의 `super_admin`이 되되 **부서·동산은
    비우고** 간다 (저쪽 부의 자리 이름이라 여기서는 뜻이 없고, 남기면 scopeFilter가 있지도 않은
    동산으로 명단을 좁힌다). `memberId`는 그대로 들고 가고 새 필드 `Role.memberPartition`이 그
    행이 **실제로 사는** 스키마를 가리킨다 — 로그인 기록의 이름을 거기서 찾는다.
  - 웹 쪽: `lib/partition.ts`의 `ADMIN_PARTITION_KEY`/`readStoredPartition()`을 **api 계층과
    인증 스토어가 각자 읽는다** (한쪽이 다른 쪽 로드를 기다리면 첫 요청의 헤더와 첫 렌더가
    엇갈린다). 부를 바꾸면 `queryClient.clear()` + 스냅숏 폐기가 먼저다 — 화면에 남은 명단은
    전부 저쪽 부의 것이다. 로그아웃하면 선택도 지워져 다음 로그인은 다시 고르는 데서 시작한다.

## 새가족 카톡 추가 (`features/admin/contactQr.ts` · `KakaoQrDialog.tsx`)
- **카톡 아이디로 친구를 추가하는 링크는 없다.** 공개된 링크 규칙은 카카오톡 채널
  (`pf.kakao.com/_난수`)뿐이고 그건 업체 채널이지 사람이 아니며, 카톡 앱의 친구 QR은 그
  계정에서 카카오가 만들어 주는 것이라 (그래서 그 QR로 추가할 때 상대의 아이디는 보이지도
  않는다) 우리가 적어 둔 아이디로는 만들 수 없다. **아이디를 그대로 QR에 넣으면 찍어도 글자만
  나온다** — 되는 것처럼 보이는 죽은 QR이라 없는 것보다 나쁘다. 그래서 QR이 담는 것은 카톡
  링크가 아니라 **연락처(MECARD)** 다: 찍으면 연락처로 저장되고, 카카오톡이 **전화번호로** 그
  사람을 친구 목록에 올린다 — 카톡이 친구를 붙이는 진짜 열쇠도 아이디가 아니라 전화번호다
  (올해 새가족 60명 중 전화 50 · 아이디 35, 아이디만 있는 사람은 2명).
- **`kakao_id` 칸에는 아이디가 아닌 것이 자주 들어온다.** 운영 명단에 `+82 10-2744-1580`,
  `010 3220 9178`, `charles9901@naver.com`, `KSW829207 @Naver`가 실제로 있다 — 종이 카드의
  자유 기입 칸이라 사람마다 다르게 채운다. `classifyKakaoId`가 id/phone/email로 갈라서 전화는
  연락처의 번호로(전화 칸이 비어 있으면 **이 값이 유일한 연결 고리다**), 이메일은 EMAIL 칸으로
  보낸다. 아이디로 취급해 두면 아이디로 검색해도 안 나오는 값을 계속 검색하게 된다.
  `KSW829207 @Naver`는 TLD가 없어 이메일이 아니다 — 아이디로 두고 **원문 그대로** 보여준다.
- **번호가 없어 못 찍는 사람은 감추지 않는다.** QR 격자 아래 경고 블록에 이름과 아이디를
  남긴다 — 안 보이면 "이 사람은 왜 없지"가 되고 결국 명단을 다시 뒤진다.
- 아이디는 **여태 쓰기 전용이었다**: 세 곳에서 저장하는데 나오는 곳이 없어 보려면 사람마다
  편집 창을 열어야 했다. 이제 새가족 카드 타일(탭하면 복사, **고정폭** — 아이디는 사전이 없어
  `l/I/1`·`O/0`을 눈으로만 가른다), 엑셀의 '이메일/카톡아이디' 열, 목록 복사로 나온다.

## 새가족 카드의 세 칸 (`NewFamilyFacts.tsx`)
- **학교/직장 · 세례여부 · 신앙생활이 카드에 적힌다** — 종이 카드가 묻는 칸들이고 새가족팀이
  그 사람을 어떻게 맞을지가 거기서 갈리는데, 여태는 사람마다 편집 창을 열어야 보였다 (카톡
  아이디가 그랬던 자리와 같다).
- **그리는 자리는 하나다**: 새가족 탭과 새가족 교육 탭이 **같은 컴포넌트**를 쓴다. 같은 사실을
  두 화면이 각자 그리면 한쪽만 고쳐지고 어느 쪽이 맞는지 알 수 없게 된다 (`AttendanceGrid`를
  두 화면이 함께 쓰는 것과 같은 규칙).
- **값은 적힌 그대로**다. 카드의 보기(`유아세례` · `1-3년`)가 곧 저장되는 말이고, 세례여부는
  여러 개일 수 있어 저장된 문자열 그대로 한 칸에 앉는다(`유아세례, 입교`). 학교/직장은 애초에
  자유 기입란이라(`대학생 · CMU Math` · `피츠버그 대학교 화학공학과`) 다듬으면 그 칸에 뭐가
  있었는지가 사라진다 — 언어를 따르는 것은 라벨뿐이고, 좁은 카드에서 잘리는 값은 `title`에
  원문이 남는다. **빈 칸은 줄을 만들지 않는다** (없는 것을 '—'로 적어 두면 카드만 길어진다).
- 교육 탭의 `SchoolMark`(CMU · Pitt · Duquesne)는 **그대로 함께** 붙는다: 그것은 배정 기준이
  `schoolOf`로 읽어낸 학교 하나를 짧게 짚는 자리이고, 여기 적히는 것은 그 칸에 실제로 적힌
  말이다 — 못 읽는 값('ballet')도 카드에서는 보여야 한다.

## 새가족 출석표 (`AttendanceGrid.tsx` · `NewFamilySheetDialog.tsx` · `AdminNewFamily.tsx`)
- **새가족 탭 오른쪽 위 '출석표' 버튼 → 출석부와 같은 표를 새가족만으로 그린다.** 새가족팀이
  묻는 것은 "이 사람이 등록한 뒤로 계속 오고 있나"인데 카드에는 등록일뿐이라, 여태는 출석부
  탭으로 건너가 이름을 하나씩 찾아야 했다.
- **표를 그리는 자리는 하나다**: 출석부 탭의 `GridView`를 `AttendanceGrid`로 떼어내 두 화면이
  **같은 컴포넌트**를 쓴다 (`AdminSheet`는 그대로 그것을 부른다). 같은 사실(누가 어느 주일에
  왔나)을 두 화면이 각자 그리면 한쪽만 고쳐지고 어느 쪽이 맞는지 알 수 없게 된다. 두 화면이
  갈리는 것은 **누구를 담고 무엇으로 묶느냐** 둘뿐이라 `members`와 `groupBy`(+`caption`)로 받고,
  나머지(주일 열·O/X·상태 표기 회색 칸·총 출석·범례·이름 열 고정)는 손대지 않았다.
- **담기는 사람은 그 탭이 보여주는 새가족 그대로**(`allNewFamily` — 부서·동산 필터와 처지·학교
  칩까지 걸린 뒤). 화면에 보이던 사람과 표의 사람이 다르면 어느 쪽이 이 탭의 명단인지 알 수
  없다. 출석 기록도 **같은 필터를 거쳐** 들어간다 (표가 이름으로 사람을 찾으므로, 안 그러면
  다른 부서의 동명이인이 칸을 채운다).
- **블록은 동산이 아니라 부서로 가른다**: 새가족은 아직 동산이 없는 사람이 많아 동산으로 묶으면
  거의 전부가 '동산 미지정' 한 덩어리가 되어 아무것도 갈라 주지 않는다. 그래서 **지기 색 범례는
  그 표에 실제로 지기가 있을 때만** 뜬다 (`hasLeaders`) — 표가 쓰지 않는 색을 설명하지 않는다.
- 주일 열은 출석부의 **`exportSundays`에 학기 앞쪽을 더한 것**이다 (`newFamilySundays`,
  `AttendanceGrid`의 `sundays` prop). 새가족은 학기가 열리기 전부터 오므로 — 2026 가을의
  새가족은 여름학기가 끝난(8/2) 뒤의 전환 기간인 **8/16**부터 왔다 — 학기 주일만 그리면
  등록일 뒤 몇 주가 통째로 표 밖에 남고, 이 표가 묻는 것("등록한 뒤로 계속 오고 있나")이
  그 사람들에게는 답을 얻지 못한다. 시작일은 `NEW_FAMILY_START_OVERRIDES`에 **semesterKey로**
  걸려 있어(`'2026-fall': '2026-08-16'`, `TERM_START_OVERRIDES`와 같은 방식) 그 한 학기에만
  적용되고 다음 학기가 열리면 저절로 사라진다. **늘리기만 하고 자르지는 않는다** — 학기 안의
  주일을 떨어내면 같은 표가 두 화면에서 다른 사실을 말하게 된다. 등록일 이전은 회색 '새가족'
  칸으로 덮인다 (엑셀·출석부와 같은 규칙). 새가족이 하나도 없으면 그릴 표가 없어 버튼이
  눌리지 않는다. 목사(읽기 전용)에게도 보인다 — 읽는 화면이다.

## 새가족 엑셀 내보내기 (`exports.ts` `newFamilySheets` · `AdminNewFamily.tsx`)
- **교회가 실제로 쓰는 '대청 새가족 리스트' 스프레드시트를 그대로 옮긴 것이다.** 쓰임이
  "내보낸 줄을 그 시트에 이어 붙이기"라 열 하나만 어긋나도 사람이 손으로 옮겨 적게 된다:
  열 열 개(이름·등록일·성별·생년월일·전화번호·**이메일/카톡아이디**·학교/직장 학과·세례·
  목사님 심방·노트)가 그 순서 그대로 나가고, 줄은 **등록일 오름차순**(새로 온 사람이 아래,
  탭 화면의 최신순과 반대)이며, 색도 그 시트의 것이다 — 머리줄 파랑 `6FA8DC`(굵게),
  성별 칸 남 `CFE2F3` / 여 `F4CCCC`, 모든 칸 가운데 정렬. 색 값과 칠할 칸은
  `NEW_FAMILY_FILL`/`genderFill`이 정하고 `newFamilySheets(...).fills`로 나온다.
- 시트와 앱이 칸을 다르게 세는 자리가 셋: **이메일과 카톡 아이디가 한 칸**이라 종이 카드의
  그 칸을 갈라 담지 않고 적힌 그대로 옮기고(비어 있을 때만 `members.email`), **세례 칸은
  세례여부 + 신앙기간을 '; '로 잇는다**("세례; 5년 이상" — `faith_duration`이 나가는 자리는
  여기뿐이다). **주소/동네와 동산 참여 열은 없앴다** — 시트에 없고, 주소는 앱이 모은 적도 없어
  늘 빈 칸이었다. 그래서 부서마다 달라지는 칸이 사라져 머리줄에 부(部)가 들어가지 않는다.
- 부서(`group_name`)마다 시트 하나로 갈리는 것은 그대로다 — 사진 한 장으로는 그 스프레드시트의
  탭 구성을 알 수 없으므로 이미 있던 구성을 건드리지 않았다.
- QR 인코더(`qrEncode.ts` → `qrcode-generator`, 20kB)는 SheetJS·Chart.js와 같은 규칙으로
  **창을 열 때만** 지연 로드된다. 이름이 한글이라 `stringToBytes`를 UTF-8(`TextEncoder`)로
  갈아 끼운다 — **기본값은 latin1이라 한글이 통째로 깨진다**. QR은 테마와 무관하게 언제나
  **흰 바탕 검은 칸**이다 (뒤집으면 못 읽는 리더가 많다).

## 통계 탭의 주별/월별 토글 (`analytics.ts` `Granularity` · `AnalyticsCharts.tsx`)
- **그래프 넷이 토글 하나를 함께 쓴다**: 출석 추이 · 부서별 비교 · 새가족 등록 · 새가족 출석.
  탭 맨 위에 `GranularityToggle`이 한 번만 놓이고 값은 `AdminAnalytics`가 들고 있다 —
  그래프마다 따로 두면 같은 화면의 위아래를 견주는 순간 서로 다른 축을 보게 된다.
- **주별이 기본이자 원래의 그림이다**: 출석은 주일마다 찍히므로 한 칸이 곧 그 주일이고, 월별은
  그 칸들을 달로 묶어 긴 흐름을 보는 자리다. 칸의 열쇠는 `bucketOf(date, gran)` 하나이고
  (주별=그 날짜, 월별=`YYYY-MM`), 축의 글자는 `axisLabel`이 `shortDate`/`shortMonth`로 고른다.
- **월별은 그 달에 한 번이라도 온 사람 수다** (주일마다의 평균이 아니다) — 아래 **월별 요약
  표**의 '출석 인원'과 같은 수여야 하기 때문. 같은 화면의 두 곳이 다른 것을 세면 어느 쪽이
  맞나 싶어진다.
- **표는 토글을 따르지 않는다**: 월별 요약 · 학기별 요약 · 주간 요약 · 새가족 월별 표는 각자
  자기 단위가 이름에 박혀 있는 자리다 (그 넷이 이미 주와 달을 함께 들고 있다).

## 통계 탭에서 동산을 고르면 그 학기만 센다 (`analytics.ts` `termWindowFor`/`clipToTerm`)
- **동산은 학기마다 새로 짜인다** (서버 `rolloverDongsan`: 학기가 끝나면 편성이 통째로 비워지고
  다음 학기에 다시 묶인다). 출석 줄에는 **그날의 동산**이 박혀 있으므로, 동산 이름 하나로 지난
  학기까지 세면 그때 그 이름이던 **다른 사람들**의 출석이 같은 선에 얹힌다 — 이름은 같아도 그
  동산이 아니고, 그렇게 그린 추이는 사람이 늘었는지 편성이 바뀌었는지를 구별해 주지 못한다.
  그래서 동산 칩을 고르면 이 탭은 **이번 학기(`semesterBounds`)의 기록만** 센다.
- **자르는 자리는 탭에 하나뿐이다** — `AdminAnalytics`가 `log`을 만들 때 한 번
  (`clipToTerm(excludeOnBreak(...), termWindow)`). 그래프만 자르고 아래 표(월별·학기별·주간
  요약 · 학교별 · 새가족 블록)를 그대로 두면 같은 화면의 두 곳이 다른 기간을 세게 된다.
- **창이 서는 조건은 둘** (`termWindowFor`): 동산을 골랐을 것 · 편성이 학기마다 새로 짜이는
  부일 것(`subgroupsResetEachTerm`). **부서만 고르면 자르지 않는다** — 부서는 학기를 타지 않는
  값이라 지난 학기의 대학부도 같은 대학부다. **장년부도 자르지 않는다** — 그 부의 셀은 학기가
  끝나도 그대로이고 애초에 학기가 없다.
- **창이 좁아진 것은 화면에 적는다** (`admin.analytics.termOnly`: "동산은 학기마다 새로
  짜이므로 2026 가을 학기(8/16–12/20) 기록만 셉니다"). 안 적으면 동산을 고른 순간 수가 줄어든
  이유를 알 수 없고, 그 동산이 요즘 뜸한 것으로 읽힌다. 학기 경계는 새가족 블록의 '이번 학기
  등록'이 쓰는 그 값이라 **한 번만 구해 둘이 나눠 쓴다** (갈리면 같은 화면이 두 학기를 말한다).
- 학기 사이(전환 기간)는 이 길로 오지 않는다: 롤오버가 편성을 비운 뒤라 동산이 있는 멤버가
  없고, 칩은 명단에서 뽑으므로 고를 동산 자체가 없다.

## 통계 탭에서 동산을 고르면 사람을 보여준다 (`AdminAnalytics.tsx` `DongsanSundayList` · `analytics.ts` `dongsanSundays`)
- **동산 칩을 고르면 이 탭에 남는 것은**: 출석 추이 그래프(`AnalyticsCharts trendOnly`), 그
  동산의 학교 · 새가족 막대(이름 상자, 아래 항목), **주일별 출석 · 결석 이름**. 부서별 비교 ·
  요약 표 · 숫자 타일은 내린다 — 그 자리에서 묻는 것은 숫자가 아니라 사람이다. 장년부의 셀도 같다.
- **주일 목록은 같은 창으로 자른 부 전체의 예배일**이다 (`worshipDates`): 그 동산이 통째로
  빠진 주일도 목록에서는 한 줄, 그래프에서는 0이어야 한다 (`trendSeries`의 세 번째 인자).
- 출석 = 그날 그 동산으로 찍힌 줄 그대로. 결석 = **지금** 그 동산 사람 중 그날 기록이 없는
  사람, 단 등록일 전은 빼고(아직 오기 전) 상태 표기가 그날을 덮는 사람은 '상태 표기'에 표기와
  함께 따로 선다 (방학을 결석으로 세지 않는다). 사람 맞추기는 `memberId` 먼저, 없으면 이름.
  최근 주일이 위, 8주씩 펼친다.

## 통계 탭의 동산 보기 그래프 · 이름 상자 (`AnalyticsCharts.tsx` `DongsanSchoolChart`·`DongsanNewFamilyCharts`·`ChartCanvas tipFor`)
- **동산 칩을 골랐을 때만 선다** — 전체 보기의 학교별 비교 · 새가족 두 그래프(`NewFamilyCharts`:
  등록 막대 + 출석 선)는 예전 그대로다.
- **동산별 학교**: 가로축 = 동산, 쌓은 조각 = 학교(기타 포함). 동산 하나만 남으면(곧 동산을 골랐을
  때) 가로축이 학교로 돈다. **새가족 등록 추이**: 칸마다 동산별로 쌓은 막대 (등록은 **지금의
  동산** — 등록에는 그날의 동산이 없다). **새가족 출석 추이는 선 그래프로 둔다** (사용자 요청 —
  추이는 선이다); 점 판정은 `index`/`intersect:false`라 그 칸 어디에서든 잡힌다. 재료는
  `analytics.ts`의 `dongsanSchoolSeries`·`newFamilyRegistrationsByDongsan`·
  `newFamilyAttendanceByDongsan`(출석은 **그날 찍힌 동산**)이고 **수가 아니라 이름을 들고 온다**.
- **숫자는 늘 그려져 있고**(막대 `stackValueLabels`: 조각 안에 조각 수, 꼭대기에 합 · 선
  `pointValueLabels`), **커서를 올리면(폰은 탭) 그 막대 조각 · 그 점의 사람 이름이 위에 뜬다** —
  Chart.js 툴팁은 캔버스(224px) 안에 그려져 이름이 많으면 잘리므로 `tipFor`를 준 차트만 HTML
  상자(`BarTipBox`)를 띄운다. 자리는 꼭대기 위가 기본이고 화면 위로 잘릴 때만 아래로 내린다.
- 동산 색은 이름이 아니라 그래프 안의 자리로 돈다 (동산은 학기마다 새로 짜인다); '동산 미지정'은
  늘 회색. 배치: 출석 추이 → 학교 · 새가족 그래프(그 동산에 새가족이 있을 때만) → 주일별 출석 ·
  결석. 장년부는 학교를 못 읽으니 학교 그래프가 없다.

## 통계 탭의 새가족 블록 (`analytics.ts` 아래쪽 · `AdminAnalytics.tsx` `NewFamilySection`)
- 위쪽 통계가 전체를 세는 자리라면 그 아래부터는 **새가족만** 센다: 숫자 타일(전체 · 이번 학기
  등록 · 최근 4주 출석 · 새가족 교육 이수), 그래프 둘(등록 막대 · 새가족 출석 선), 월별 표
  (등록 · 출석 인원 · 비중). 입력은 위와 **같은** members + log이라 부서/동산 필터가
  그대로 걸리고, 숨긴 멤버도 그대로 빠진다. 그래프의 가로축 단위는 탭 맨 위의 주별/월별
  토글이 정한다 (바로 아래 항목).
- **여기서 새가족은 `members.is_new_member` 하나다** — 새가족 탭의 `visibleNewFamily`가 아니다.
  그쪽은 "지금 새가족팀이 챙길 사람"이라 떠난 사람을 걷어내고 표시가 해제된 사람도 1년은 데리고
  있는데, **추이는 지나간 사실**이라 그 달의 인원이 이번 주에 바뀌면 안 된다.
- **등록 막대의 주는 주일에서 열린다** (`newFamilyRegistrations`, 주별에서 `worshipSunday`로
  주일→토요일) — 새가족 카드의 '이번 주일 등록/지난주 등록'과 같은 자름이라 수요일에 옮겨 적은
  등록도 그 사람이 온 주일에 앉는다. 등록일은 주일이 아닌 날일 수 있으므로 이 끌어당김이
  필요하고, 월별에서는 적힌 날짜의 달이 곧 그 칸이다. 창은 주별 16주 · 월별 12달
  (`REG_BUCKETS`) — 둘 다 막대 스무 개를 넘지 않아 x축이 겹치지 않는다.
- **축은 지금 칸까지 이어진다** (차트가 `today`를 넘긴다): 마지막 등록에서 축이 끝나 버리면
  몇 주(달)째 아무도 안 온 것이 화면에서 사라진다.
- **등록일이 없는 새가족은 어느 칸에도 놓을 수 없어** 그래프·월별 표에서 빠진다. 그래서 그
  인원수를 블록 머리에 적어 둔다 (`nfUndated`) — 안 적으면 타일의 총계와 그래프의 합이 어긋나
  보인다. 같은 이유로 등록이 없던 칸도 0으로 채운다 (`weeksBetween`/`monthsBetween`): 건너뛰면
  x축이 붙어 "그때도 왔다"로 읽힌다. **출석에서 온 그래프는 반대로 빈 칸을 만들지 않는다** —
  예배가 없던 주일에 0을 그리면 아무도 안 온 것으로 읽히기 때문 (`distinctBuckets`).
- 출석 줄이 새가족의 것인지는 **`memberId`가 열쇠**고(동명이인이 갈린다), 그것이 없는 옛 줄·
  손님 줄만 이름으로 되짚는다. 그날 전체 출석도 같이 세어 두는 이유는 **비중이 새가족 숫자
  만으로는 나오지 않기** 때문 — 점을 누르면 `n / 전체 (%)`가 나온다.
- **출석 추이는 새가족 교육 단계로 갈라 볼 수 있다** — 그래프 위의 칩(전체 · 수강 완료 ·
  1주차만 · 2주차만 · 미수강)이 `newFamilyTrend(members, log, edu)`에 그대로 넘어가고, 갈래와
  문구는 새가족 교육 탭의 `matchesEduFilter` · `eduFilter.*`를 **그대로 쓴다** (같은 네 갈래를
  두 화면이 다르게 부르면 "1주차만"이 어디서는 다른 뜻인가 싶어진다). 한 단계를 고르면 그 뒤에
  **새가족 전체가 흐린 점선으로 깔린다** — 미수강 3명은 새가족이 4명일 때와 40명일 때가 다른
  사실이라 고른 선만으로는 읽을 수 없다. 선이 둘일 때만 범례가 켜진다.
  - **갈래는 언제나 *지금* 상태다**: `new_member_edu_week1/2`는 날짜 없는 참/거짓이라, 지난달에
    아직 미수강이던 사람도 이번 주에 이수를 찍으면 그 달까지 '수강 완료'로 그려진다. 교육을 마친
    사람들이 요즘 어떻게 오고 있나를 보는 선이지, 그때 그 사람의 단계가 아니다.
  - 갈래 판정은 `newFamilyMatcher`를 거친 뒤에 걸리므로 **교육 칸이 비어 있는 일반 멤버가
    '미수강'으로 딸려 들어오지 않는다** (단계는 새가족 안에서만 뜻이 있다).
- 장년부에는 **새가족 교육 타일도 단계 칩도 없고**(그 부에 교육이 없다) "이번 학기"가
  "이번 반기"다 (`nfThisTerm_adult`, `usePartitionT`). 학기 경계는 통계가 정하지 않고
  `newFamily.ts` `semesterBounds`에서 받아 온다 — 부마다 한 해를 나누는 방식이 다르기 때문.

## 멤버 카드 (`AdminMembers.tsx` `MemberCard` · `NewFamilyFacts.tsx` · `KakaoTile.tsx`)
- **멤버 탭의 카드가 새가족 탭의 카드와 같은 것을 보여준다**: 이름(+목사님 심방 · 새가족 ·
  교육 배지) · 부서·동산 · 역할 · **전화** · **학교/직장 · 세례여부 · 신앙생활** ·
  **카톡 아이디**. 여태 이 카드는 이름과 부서·동산 두 줄뿐이라 전화번호 하나를 보려고 사람마다
  편집 창을 열었다 — 같은 사람의 같은 사실이 새가족 탭에서는 카드에 이미 적혀 있는데도.
- **그리는 자리는 하나다**: 세 칸은 `NewFamilyFacts`, 카톡 타일은 `KakaoTile` — 새가족 탭·
  새가족 교육 탭·멤버 탭이 **같은 컴포넌트**를 쓴다 (`AttendanceGrid`와 같은 규칙). 빈 칸은
  줄을 만들지 않는다.
- 카드가 버튼 하나였다가 `li` 안의 버튼이 된 이유는 카톡 타일이다 — 복사 버튼은 카드를 여는
  버튼 **밖**에 있어야 하고(버튼 안의 버튼은 성립하지 않고, 안에 넣으면 복사 탭이 편집 창까지
  연다), 그래서 테두리·부서 색·선택 링은 바깥 `li`가 든다. **여러 명 선택 중에는 타일을
  내린다**: 그때 카드가 하는 일은 고르는 것 하나뿐이라, 탭이 복사로 빠지면 고른 줄 알았던
  사람이 안 고쳐져 있다.
- 격자는 새가족 탭과 같은 폭이다 (lg에서 여섯 칸, 예전의 `xl:grid-cols-8`은 뗐다) — 전화·
  학교/직장까지 담은 카드를 여덟 칸에 넣으면 그 값들을 한 글자도 못 읽는다.
- **숨긴 멤버·운영 계정 카드는 그대로 짧다**: 그 두 목록이 묻는 것은 "표기를 풀까"와 "이
  계정은 무슨 역할인가"라, 학교·세례여부가 거기서 답하는 것이 없다.

## 멤버 탭 정렬 (`memberSort.ts` · `AdminMembers.tsx`)
- **종이 등록 카드가 보기로 묻는 칸과 그 밖의 정보로 줄 세운다**: 이름순(기본 = 서버 순서) ·
  성별 · 소속 · 세례여부 · 신앙생활 · 머물 기간 (`CARD_KEYS`) · 새가족 · 새가족 교육 · 출생연도 ·
  등록 연도 · 목사님 심방 · 연락처 (`INFO_KEYS`). 고르면 **부서 섹션 안에서** 값마다 묶음이 서고
  머리줄에 인원이 붙는다 (대학부 › 남 12 · 여 10 · 미기재 3). 부서를 넘어 섞지 않는다 — 섹션
  머리줄이 부서를 가르는 자리라 그것을 지우면 화면에서 부서가 사라진다.
- **정렬로 고른 칸은 그 칸의 칩 줄이 위 고정 줄에 함께 선다** — 필터 창에서 켜지 않아도 된다
  (`AdminMembers` `shown`). 묶음으로 늘어놓은 값 중 하나만 남기려는 것이 바로 다음 물음이라
  그 칩을 찾으러 창을 다시 열게 하지 않는다. 그 줄은 **정렬을 따라다닌다**: 정렬을 바꾸면
  내려가고 그 줄로 좁혀 둔 것도 푼다 (`chooseSort` — 필터를 끌 때와 같은 규칙). 필터 창에서도
  켜 둔 칸이면 남는다. 창에는 그 줄에 '정렬 중' 딱지가 붙는다 (켜지 않은 줄이 왜 서 있는지).
  정렬 선택 자체는 고정 줄이 아니라 **명단 머리줄**('멤버 · N' 오른쪽)에 있다 — 한 번 정하는
  자리라 따라다닐 필요가 없고, 폰에서 고정 줄이 한 줄 덜 먹는다.
- **세례여부만 묶음과 칩이 다르다**: 여러 개를 고르는 칸이라 묶음은 적힌 조합 그대로
  ('유아세례, 입교')이고 카드에 인쇄된 보기 순서로 서지만, 칩은 보기 하나하나이고 '입교'가
  '유아세례, 입교'로 적힌 사람도 데려온다 — 그래서 이 칩들만은 인원을 더하면 전체보다 클 수 있다.

## 멤버 탭 필터 고르기 (`memberFilters.ts` · `MemberFilterPicker.tsx` · `AdminMembers.tsx`)
- **칩 줄에 무엇을 내걸지 사람이 고른다** — 고정 칩 줄 맨 앞의 '필터' 단추가 창을 연다. 가를 수
  있는 축은 열다섯이고 창에서 세 덩어리로 선다: 명단(부서 · 동산 · 학생/직장 · 학교) · 등록
  카드(성별 · 소속 · 세례여부 · 신앙생활 · 머물 기간) · **그 밖의 정보**(새가족 · 새가족 교육 ·
  출생연도 · 등록 연도 · 목사님 심방 · 연락처). 다 늘어놓으면 폰에서 고정 줄이 화면을 덮고,
  이번에 가를 한두 줄을 찾으려고 나머지를 지나가야 한다. **고른 필터만 줄에 서고, 그 줄에는 그
  필터의 보기만 나온다.** 창의 줄마다 그 필터가 무엇으로 가르는지(보기)를 미리 적어 준다.
- **한 줄에서 칩을 여러 개 함께 고른다** (`filters.ts` `pickChip`: 누르면 넣고 다시 누르면 뺀다,
  '전체'가 다 푼다). **줄 안에서는 '또는', 줄과 줄 사이는 '그리고'** — 대학부 또는 청년부이면서,
  입교 또는 세례를 받은, 여자. 선택은 줄마다 **목록**이고 빈 목록이 '전체'다. 단추의 숫자는 칩
  수가 아니라 **걸려 있는 줄의 수**다 (입교 + 세례는 필터 하나). 여러 개 고르기는 **멤버 탭만**이다
  — 오늘·출석부·새가족 탭의 부서·동산 줄(`Filter`)은 출석 줄을 세는 자리라 값 하나로만 좁히고,
  새가족 탭의 처지·학교 줄은 그 줄에 이어 흐르므로 한 줄 안에서 규칙이 갈리지 않게 하나씩이다
  (`TraitFilter`의 `multiCareer`가 그 갈림이다 — 같은 컴포넌트, 같은 칩).
  - **멤버 탭에서도 동산과 학교는 하나씩이다** (누른 칩 하나로 바뀐다 — 목록은 늘 비었거나
    하나). 그 두 줄이 묻는 것은 "이 동산(이 학교)은 누구누구인가"라, 둘을 섞어 놓으면 그 답이
    흐려진다. 그래서 `SubgroupChips`에는 여러 개 고르기 자체가 없고, `TraitFilter`의 학교 줄은
    어느 탭에서나 하나씩이다 (`multiCareer`는 처지 줄만 연다). 필터 창의 안내
    (`filters.hint`, 장년부는 `hint_adult` — 셀)에도 그렇게 적혀 있다.
- **처음은 예전 그대로**(부서 · 동산 · 학생/직장 · 학교, `DEFAULT_FILTER_DIMS`)이고, 고른 것은
  **이 기기에 남는다** (localStorage `kccp-member-filters` — 사람마다 늘 보는 축이 정해져 있다.
  막힌 브라우저에서는 기본값으로 돈다). 창에는 그 명단에서 **고를 것이 있는** 필터만 나온다
  (`availableFilterDims` — 장년부에는 부서·학교·신앙생활·머물 기간·소속·새가족 교육이 없다).
- **끄면 그 필터로 좁혀 둔 것도 푼다** (`chooseFilters`) — 보이지 않는 칩이 명단을 좁히고 있으면
  화면이 왜 비었는지 알 길이 없다. (정렬로 서 있는 줄은 꺼도 보이므로 그대로 둔다.)
- **두 갈래의 규칙이 다르다**: 명단의 자리는 예전처럼 **사슬**이다 (위 줄을 고치면 아래 줄이
  비워진다, `pickGroups`…). 여러 개를 고를 때도 같다 — 대학부에 청년부를 더하면 고른 동산이
  풀리고, 두 부서의 동산이 부서마다 한 줄씩 함께 선다. 처지 줄은 **청년부 하나만** 고른 동안
  서고(대학부와 함께면 처지는 그 절반에게만 뜻이 있다), 학교 줄은 **직장인 하나만** 고른 동안
  내려간다 (`careerAxis`/`schoolAxis`가 목록을 받는다). 카드의 보기와 그 밖의 정보는 **서로
  곱해지는 독립된 축**이라 위 줄을 바꿔도 비우지 않는다 — 칩은 명단의 자리로 좁혀진 명단에서
  뽑되(청년부만 보면 청년부에 있는 값만), 고른 값이 새 명단에 없으면 **칩을 남겨 둔다** (왜
  비었는지가 칩에 보이고, 누르면 풀린다). 그 줄들끼리는 서로의 칩을 좁히지 않는다 — 한쪽을
  고칠 때마다 다른 쪽 칩이 들고 나면 고를 수가 없다.
- 학생/직장 · 학교 두 줄은 새가족 탭과 같은 `TraitFilter`이고, 여기서만 `showCareer`/`showSchool`로
  따로 켜고 끈다. 학생/직장은 여전히 **청년부를 골랐을 때만** 선다 (`careerAxis`) — 창에 그렇게
  적혀 있다.
- **새 칸은 없다** — 보기와 순서는 `newFamilyCard.ts`, 손으로 적은 값을 읽는 규칙은 교육 동산
  배정의 `eduDongsanTraits.ts`(`genderOf`·`faithStageOf`) 그대로다. 신앙생활만은 카드 순서가
  아니라 **짧은 쪽부터**(1년 미만 → … → 5년 이상 → 모태신앙)다. 읽을 수 없는 값('27'·'No'·
  앞머리 없는 'CMU CS')은 지어내지 않고 '기타', 빈 칸은 '미기재' — 둘 다 맨 끝의 한 묶음이다.
  보기 밖의 자유 기입(장년부 세례여부의 '집사'·'권사')은 보기 뒤에 **많은 것부터** 선다.
- **그 밖의 정보도 이미 있는 칸을 읽는다** (`memberSort.ts` `sortBlockOf`):
  - 새가족 = `is_new_member` (새가족 · 새가족 아님).
  - 새가족 교육 = 새가족 교육 탭의 `eduStage`, 말도 그 탭의 `eduFilter.*` 그대로 (수강 완료 ·
    1주차만 · 2주차만 · 미수강). **교육 칸이 빈 일반 멤버는 '미수강'이 아니라 '새가족 아님'**이다
    (단계는 새가족 안에서만 뜻이 있다) — 다만 표시가 내려간 뒤에도 한 주라도 들은 사람은 그
    단계에 선다 (이수 기록은 사실이다). 장년부 사람은 모두 '새가족 아님'이라 그 부에는 줄이 없다.
  - 출생연도 = `birth_date`의 해. **대학·청년부는 해마다(2001년생), 장년부는 십 년마다
    (1960년대생)** — 장년부는 태어난 해가 60년에 걸쳐 칩이 예순 개가 된다. 갈래는 그 사람의
    부서에서 정하므로 명단이 바뀌어도 한 사람의 값은 그대로다. 등록 연도 = `registration_date`의
    해. 둘 다 보기가 정해져 있지 않아 **이른 해부터** 선다.
  - 목사님 심방 = `pastoral_visit_requested` (심방 요청 · 요청 없음). 연락처 = 전화(휴대폰 또는
    장년부 집 전화)와 카톡 아이디가 적혀 있는가 (전화·카톡 · 전화만 · 카톡만 · 연락처 없음).
  - **역할은 넣지 않았다** — 권한은 `member_roles`에 따로 살고 `members.member_role`은 거의
    비어 있어서(2026-10 운영 명단 187명 중 1명) 가를 것이 없다.
- **고를 수 있는 칸은 읽어낼 수 있는 사람이 있고 값이 둘 이상으로 갈리는 칸뿐** (`sortKeysFor`)
  — 장년부에는 신앙생활 · 머물 기간 · 소속이 뜨지 않고(모두 '미기재' 한 묶음), 아무도 심방을
  요청하지 않은 명단에는 목사님 심방이 뜨지 않는다 (모두 한 값이라 아무것도 갈라 주지 않는다).

## 출석부 고정 열 · 동산별 머리줄 (`AttendanceGrid.tsx` · `index.css` `.grid-viewport`)
- **이름 · 예배 총 출석 두 열이 왼쪽에, 머리줄(이름 · 예배 총 출석 · 날짜)이 그 동산 표의 위쪽에
  고정된다.** 표마다 머리줄이 있고 고정 칸은 자기 표 안에서만 붙어 있으므로, 다음 동산 표가
  올라오면 그 표의 머리줄이 자리를 이어받는다 — 동산마다 머리줄이 고정되는 셈이다. 그 위에
  **동산 이름 띠**가 먼저 붙는다 (머리줄만 남으면 색으로만 어느 동산인지 짐작해야 한다).
- 그러려면 **표가 두 방향으로 스크롤되는 상자 하나 안에** 있어야 한다: 가로 스크롤
  상자(overflow-x)는 세로로도 스크롤 상자가 되어서, 페이지가 내려가는 동안 그 안의 sticky는 붙을
  자리가 없다. 상자 높이(`.grid-viewport`)는 화면에서 헤더 · 칩 줄 · 폰의 아래 탭 막대를 뺀
  만큼이다 — 칩 줄의 높이는 `StickyFilterBar`가 **`--filter-bar-h`로 실측해 내건다**
  (`--admin-header-h`와 같은 방식). 새가족 출석표(창 안)는 `fit="dialog"`로 창에 맞춘다.
  세로 스크롤은 가두지 않는다 — 표 끝에서 페이지로 이어져야 폰에서 손가락이 표 위에 있어도
  페이지를 내릴 수 있다.
- 칸선은 `border-separate` + 칸마다 오른쪽·아래 선이다. `border-collapse`에서는 선이 칸이 아니라
  표의 것이라, 고정된 칸이 움직이면 선은 제자리에 남는다.
- **폰(sm 미만)에서는 열을 좁힌다**: 데스크톱 폭(160 + 120)이면 고정된 두 열만으로 폰 화면이
  다 차서 주일 칸이 하나도 안 보였다. 열 너비는 CSS 변수(`--name-col` 등)라 화면 폭이 바뀌어도
  다시 그리지 않고, 날짜는 MM/DD로 줄인다 (해는 학기 줄에 이미 있다). 엑셀·시트 쪽 표기는
  그대로다.
- **출석부 탭에서 이름을 누르면 멤버 정보 창이 열린다** (`AttendanceGrid` `onOpenMember` →
  `AdminSheet`가 `EditModal`/`AttendanceModal`을 띄운다 — 멤버·오늘·새가족 탭과 **같은 창**).
  출석부를 보다가 그 사람이 누구인지 보려고 멤버 탭으로 건너가 이름을 다시 찾던 자리다. 버튼은
  칸의 글자 모양을 물려받고 말줄임도 칸과 같다. **새가족 출석표에는 걸지 않았다** — 그 표는
  이미 창 안이라 창 위에 창이 겹친다.

## 폰 화면 규칙 (2026-10 점검)
- **버튼 글자는 한 줄이다** (`Button` base의 `whitespace-nowrap`). 좁은 줄에 버튼이 여럿 서면
  flex가 버튼을 눌러 줄이는데, 줄바꿈이 허용돼 있으면 '출석표'가 '출/석/표'로 한 글자씩 세로로
  꺾였다 (새가족 탭 버튼 줄). 그래서 **버튼을 늘어놓는 줄은 flex-wrap이어야 한다** — 모자라면
  버튼째 다음 줄로 내려간다. 일부러 여러 줄로 쓰는 버튼은 `whitespace-pre-line!`로 연다.
- **칩 트랙은 폰에서 줄을 바꾸지 않고 옆으로 민다** (`PillTrack`). 동산이 여덟을 넘으면 트랙 하나가
  폰 폭에서 서너 줄이 되고, 칩 줄은 헤더 밑에 붙어 따라오는 자리라 그 줄들이 화면의 3분의 1을
  덮었다. sm부터는 예전처럼 트랙 안에서 줄을 바꾼다.
- **오늘 탭 출석 카드의 시각은 이름 밑 줄이다** — 이름 오른쪽에 붙어 있던 때는 폰의 두 칸 격자에서
  이름이 30px 남짓밖에 못 받아 한 글자씩 세로로 꺾였다. 이름은 한 줄, 넘치면 말줄임(원문은 title).
- 점검 방법: 320/360/375px에서 모든 탭과 주요 창을 열고 ① 페이지 가로 넘침 ② 글자 수만큼 줄이
  나뉜 텍스트(한 글자씩 꺾임) ③ 화면 밖으로 나간 글자를 찾는다. 같은 증상을 다시 만들지 않으려면
  **좁은 줄에서 글자와 다른 것을 한 줄에 묶을 때 글자 쪽에 `min-w-0` + `truncate`, 나머지에
  `shrink-0`** 을 준다 (키오스크 헤더의 '나가기', 새가족 교육 카드의 '오늘 출석'이 같은 경우였다).

## 키오스크 이름 순서 (`kiosk.ts` `kioskBlocks` · `KioskView.tsx`)
- **부서 블록 하나가 CSS grid 하나이고, 칸 하나가 이름 하나다** — 줄 단위로 채워지므로 열이
  몇 개든(폰 세로 2 · 태블릿 4 · 부서만 보기 8) 왼쪽→오른쪽, 위→아래가 곧 가나다 순이다.
  예전에는 목록을 4열(8열)로 round-robin 나눠 열마다 세로로 쌓았는데, 그 순서는 **화면의 열
  수가 나눈 수와 같을 때만** 맞았다: 폰 세로에서 격자가 2열로 접히면 첫 줄이 1·2번째, 둘째
  줄이 5·6번째가 되어 3·4번째는 한참 아래에 있었다. 열로 미리 나누는 방식으로 되돌리지 않는다.
- **정렬은 `Intl.Collator('ko')`로 고정한다** — 기본 `localeCompare`는 기기 언어를 따라서,
  영어로 설정된 태블릿에서는 영문 이름이 한글보다 앞에 섰다. 'ko'면 어디서든 한글 가나다가
  먼저, 영문 이름이 그 뒤다.
- **이름을 누르면 검색창이 비워진다** (`tap`, 출석·취소 모두) — 검색어는 방금 그 사람의 것이라,
  남아 있으면 다음 사람이 지우는 일부터 해야 한다.

## 칩 줄 — 부서 · 동산 · 처지 · 학교 (`filters.ts` · `GroupFilter.tsx` · `TraitFilter.tsx` · `AdminMembers.tsx` · `AdminNewFamily.tsx`)
- **위에서 아래로 좁혀 간다**: 부서(전체 · 대학부 · 청년부 · 부서 미기재) → **동산**(전체 ·
  동산 미지정 · 그다음 **부서마다 한 줄**) → 처지(청년부에서만: 전체 · 대학원생 ·
  직장인 · 기타) → 학교(전체 · CMU · Pitt · Duquesne · 기타, 청년부에서는
  처지와 곱해진다). 멤버 탭에서는
  이름 검색과 **곱해지고**, 명단·숨긴 멤버·스태프 세 목록에 똑같이 걸린다 — 한 목록만 좁히면
  나머지 목록이 방금 고른 것을 무시하는 것처럼 읽힌다.
- **동산 줄은 부서마다 갈린다** (`subgroupSectionsOf(members, group)` → `SubgroupChips`):
  `대학부  호연동산 선규동산` / `청년부  민서동산 …`. 동산 이름만 늘어놓으면 그 동산이 어느
  부서의 것인지는 이름을 아는 사람만 알고, 부서가 '전체'일 때는 두 부서의 동산이 한 줄에
  섞여 있었다. **같은 이름이 두 부서에 함께 있으면(여름 합동) 가르지 않는다** — 칩이 좁히는
  것은 동산 이름 하나뿐이라 어느 쪽을 눌러도 같은 사람들이 나오므로, 있지도 않은 구분을
  그려 두는 것보다 이름표 없는 한 줄이 정직하다. 부서 이름표는 묶음이 둘 이상일 때만 붙는다
  (장년부처럼 부서가 하나면 늘 같은 값이라 아무것도 말해 주지 않는다).
- **그 줄을 그리는 자리는 하나다** (`GroupFilter.tsx`의 `SubgroupChips`): 오늘 · 출석부 ·
  새가족(`GroupFilter`)과 멤버 탭이 같은 컴포넌트를 쓴다 — 같은 목록을 두 자리가 각자 그리면
  한쪽만 고쳐진다 (`AttendanceGrid`·`TraitFilter`와 같은 규칙). 갈리는 것은 '동산 미지정'
  칩 하나뿐이라 `noneChip`으로 받는다: 출석부·오늘의 `Filter.subgroup`은 이름으로만 좁히므로
  (`filterMembers`) 그 자리에 자리표를 넣을 수 없다.
- **고른 부서 안의 동산만 내건다**: 청년부를 누르면 청년부 묶음 하나, 부서가 '전체'면 둘 다.
  동산은 부서 안에 있으므로 그 줄은 부서 줄 **바로 아래**이고, 부서를 바꾸면 고른 동산은
  비운다 (`pickGroups` — 그 부서에 있지도 않은 동산으로 좁히고 있으면 화면이 왜 비었는지 알
  수가 없다). 처지·학교 칩은 **동산까지 좁혀진 뒤의** 명단에서 뽑는다. `NO_SUBGROUP`(동산
  미지정)은 부서 줄의 `NO_GROUP`과 같은 이유로 있고 어느 부서의 것도 아니라 '전체'와 같은
  맨 윗줄에 선다 — 칩들의 인원을 더하면 그 부서 전체가 되어야 하고, 학기 종료 롤오버가 편성을
  비운 직후에는 그 묶음이 명단의 대부분이다.
- **칩 줄은 패널 헤더 밑에 붙어 스크롤을 따라온다** (엑셀의 행 고정, `StickyFilterBar` ·
  멤버 탭은 자기 도구줄과 한 덩어리): 명단도 출석부도 한 화면에 안 들어가는데, 아래로
  내려가 있는 동안 지금 어느 동산을 보고 있는지가 화면에서 사라지고 바꾸려면 매번 맨 위로
  되돌아가야 했다. **높이는 화면의 40%까지만** 쓰고 넘치면 그 줄 안에서 스크롤된다 — 고정은
  명단을 보면서 고르라고 두는 것이라 명단이 안 보이면 뜻이 없다. 폰에서는 트랙마다 한 줄로 옆으로 민다
  (아래 '폰 화면 규칙').
  **처지·학교 트랙도 그 고정 줄 안이다** — 부서·동산 트랙에 이어 같은 줄로 흐르고, 폭이
  모자라면 다음 줄로 내려간다. 예전에는 그 둘이 고정 줄 **밑**에 따로 서 있어서 명단을
  내려가면 부서·동산은 따라오는데 학교만 화면 밖으로 사라졌다 (좁혀 가는 한 벌의 칩인데
  마지막 줄만 손이 닿지 않았다). 그래서 `TraitFilter`는 감싸는 줄 없이 트랙만 내놓고, 새가족
  탭은 그것을 `GroupFilter`의 `children`으로 넘긴다. 부서·동산이 하나뿐이라 `GroupFilter`가
  빠지는 경우(동산 하나로 좁혀진 리더)에도 학교 칩은 있을 수 있어서, 그 줄을 세울지는
  `filters.ts` `traitChips`로 함께 가른다.
- **오늘 탭에서는 통계 타일 밑이다** (출석부 탭과 같은 차례): 수를 먼저 보고, 그 수를 어느
  부서·어느 동산의 것으로 좁힐지 고른다.
- **일괄 이동 드롭다운도 부서마다 묶는다** (`dongsan.ts` `dongsanSectionsOf` → `optgroup`,
  멤버 탭의 '여러 명 선택'). 한 묶음에 담기는 것은 **설정된 이름 + 그 부서 사람이 실제로
  속해 있는 동산**이고, 여름 합동처럼 두 부서가 같은 이름을 나눠 가지면 칩 줄과 같은 규칙으로
  한 묶음이 된다 (그래서 이 자리에 여름 모드 분기가 없다).
- **처지·학교 두 줄은 멤버 탭과 새가족 탭이 같은 컴포넌트(`TraitFilter`)로 그린다.** 두 탭이
  같은 명단을 다르게 가르면 '대학부 CMU'가 탭마다 다른 사람들을 뜻하게 된다. 부서 줄만은
  각자다 — 멤버 탭은 자기 칩 줄(`groupChipsOf`, 부서 미기재까지), 새가족 탭은 이미 있던
  부서 줄(`GroupFilter`). 그래서 `TraitFilter`가 받는 명단은 **부서로 좁혀진 뒤의 것**이다.
- **새가족 탭에서 고른 칩은 그 탭 전부에 걸린다** — 학기 블록 · 월별 등록 · 내보내기 ·
  카톡 QR. 골라 놓은 학교가 내보내기에는 안 걸리면 화면에 보이던 것과 다른 것이 나간다.
  부서를 바꾸면 아래 두 줄의 선택은 비운다 (멤버 탭의 `pickGroups`/`pickCareer`와 같은 규칙).
- **부서 칩이 있어도 아래 섹션 머리줄은 그대로다** (대학부 · 청년부 · —): 섹션은 부서를 가르되
  **함께** 보여주는 자리이고, 칩은 하나만 놓고 보는 자리다 — 대학부만 훑으려고 청년부를 지나
  내려가지 않아도 되는 것이 이 줄이 생긴 이유다.
- **부서마다 명단을 가르는 축이 다르다** (`careerAxis`/`schoolAxis`): 대학부(와 그 밖)는 학교로
  바로 가고, **청년부는 처지 줄이 하나 더 서서 학교 줄과 곱해진다** — 대학원생을 고르면 학교
  칩이 그 사람들의 학교로 좁혀지므로, **청년부 대학원생을 CMU · Pitt으로 가르는 자리가 그 두
  줄의 곱이다**. 청년부에서 학교 줄이 내려가는 것은 **직장인을 고른 동안뿐** — 그 사람에게
  학교는 지금 어디에 있는지를 말해 주지 않는다. 예전에는 청년부에서 **대학원생을 고르기
  전까지** 학교 줄이 아예 없었는데, 전체 명단에서는 보이던 줄이 청년부를 고르는 순간 사라져
  "청년부는 학교로 못 가른다"로 읽혔다 (실제로는 한 번 더 눌러야 나오는 것이었다). **줄이
  사라지는 것은 고를 것이 없다는 뜻이어야 한다.**
- **위 줄을 고르면 아래 줄의 선택은 비운다** (`pickGroups`/`pickCareer`). 축이 부서마다 다르므로
  남겨 두면 청년부에서 고른 '대학원생'이 대학부에서도 계속 걸린 채로 남고, 사라진 칩으로
  좁히고 있으면 화면이 왜 비었는지 알 수가 없다.
- **공용 필터(`Filter`)에는 넣지 않았다.** 출석부·오늘이 세는 것은 그 주일에 누가 왔는가이고
  학교·처지는 그 질문의 칸이 아니다 — 그래서 `filterLog`은 예전 그대로다 (출석 줄에는 학교가
  없으므로, 넣으려면 줄마다 명단을 되짚어야 한다). 명단을 이렇게 **갈라 보는** 자리는 멤버 탭과
  새가족 탭 둘이고, 통계 탭은 좁히는 대신 **세는** 쪽이다 (아래 학교별 요약).
- **학교도 처지도 부서가 아니라 사람의 칸에서 읽는다** (`schoolOf`/`careerOf`가
  `members.school_or_work` 한 칸을 읽는다 — 새가족 교육 동산 배정이 쓰는 그 함수 그대로). 새
  컬럼도 새 API도 없다. 처지·학교 트랙 앞의 아이콘(Briefcase · GraduationCap)과 `role="group"`
  이름표가 그 트랙들의 '전체'를 갈라 준다 (부서·동산 트랙은 둘뿐이고 나란히 서서 아이콘 없이 읽힌다) — 같은 말이 세 번 나오기 때문.
- **'기타'도 하나의 칩이다**: 칩들의 인원을 더하면 전체가 되어야 한다. 빼 두면 CMU도 Pitt도
  Duquesne도 아닌 사람(과 부서·처지가 비어 있는 사람)이 어느 칩에서도 안 보인다. 학교 칩의
  '기타'는 그 칸을 읽어내지 못한 사람이지 '학교가 없는 사람'이 아니다.
- **고를 것이 없으면 줄이 없다**: 부서가 하나뿐인 부(장년부)에는 부서 줄도 학교 줄도 뜨지
  않는다. **아래 줄의 칩은 위에서 고른 것 안에서 뽑되**(청년부 대학원생의 학교는 그 사람들의
  학교여야 고른 뒤 빈 화면이 안 나온다), 이름 검색은 어느 줄에도 걸리지 않는다 — 검색어를
  치는 동안 칩이 사라졌다 나타나면 고를 수가 없다.
- **학교는 셋이다: CMU · Pitt · Duquesne** (`eduDongsanTraits.ts` `SCHOOL_PATTERNS`/
  `SCHOOL_ORDER`/`SCHOOL_NAMES`). 자유 기입란이라 부르는 말이 그대로 적혀 오므로 Duquesne도
  'Duq'·'듀케인'·'두케인'을 함께 본다. 새가족 교육 동산의 학교 기준(대학부의 흩는 힘)도 이제
  셋을 보는데, 두 값이던 |CMU − Pitt|이 **가장 많은 학교와 가장 적은 학교의 차**로 넓혀졌고
  (`eduDongsan.ts` `deviation`), 셀 칸은 그 주에 실제로 나온 학교뿐이다 (`schoolAxes`) —
  아무도 없는 학교의 0이 모든 조에 얹히면 힘의 크기가 학교 수에 따라 달라진다.

## 통계 탭의 학교별 (`analytics.ts` `schoolSummary` · `AdminAnalytics.tsx` `SchoolBySchool` · `AnalyticsCharts.tsx` `SchoolChart`)
- 칩이 명단을 학교로 **갈라 보는** 자리라면 여기는 **세는** 자리다: 학교마다 인원 · 최근 4주
  출석 · 새가족 세 수. 줄과 순서는 칩과 같은 `schoolsOf`에서 오므로 (CMU → Pitt → Duquesne →
  기타) 칩에서 본 학교가 표에서도 그래프에서도 같은 자리에 있다.
- **그림과 표가 나란히 선다** (`lg:grid-cols-2`, 좁은 화면에서는 그래프가 위): 표는 정확한
  수를 읽는 자리이고 그래프는 학교 사이의 크기를 한눈에 견주는 자리라 서로를 대신하지 못한다
  — 셋을 가로로 견주려고 표의 숫자를 눈으로 빼고 있던 것이 그래프가 생긴 이유다. **세는 일은
  `schoolSummary` 한 번뿐**이고 `SchoolBySchool`이 그 결과를 둘에게 나눠 준다 (각자 세면 위
  필터가 바뀌는 순간 어느 쪽이 맞는지 알 수 없게 된다). 표를 감추는 규칙(학교를 하나도 읽어
  내지 못하는 부에서는 '기타' 한 줄뿐이라 아무것도 말해 주지 않는다)이 그래프에도 그대로 걸린다.
- **막대는 쌓지 않고 나란히 세운다**: 세 수가 한 덩어리의 조각이 아니기 때문 — 새가족은 인원
  안의 일부이고 최근 출석은 그 주일들에 온 사람이라, 쌓으면 셋을 더한 높이가 무언가를 뜻하는
  것처럼 읽힌다. 색은 **이 탭에서 이미 뜻이 정해진 것을 그대로** 쓴다 (최근 출석 = 출석 추이의
  파랑 `#0071E3`, 새가족 = 새가족 그래프의 초록 `NEW_FAMILY_COLOR`); 인원만 그 둘이 딛고 선
  바탕이라 세 번째 색(앰버 `#D97706`)을 새로 뒀고, 셋 다 밝은·어두운 바탕 양쪽에서 3:1을 넘고
  색각 이상에서도 갈린다. 값은 막대마다 위에 적힌다 (`barValueLabels` — 선 그래프의
  `pointValueLabels`가 첫 데이터셋만 도는 것과 달리 모든 데이터셋을 돈다: 한 자리에 셋이
  나란히 서므로 한 줄만 적으면 나머지는 눈금으로 어림하게 된다). 세로축에 `grace`로 한 뼘을
  더 두는 것은 이 그래프에만 범례가 그림 위에 앉기 때문이다 — 없으면 제일 높은 막대의 숫자가
  범례 글자에 닿는다 (`layout.padding`은 범례째로 밀어내므로 그 사이를 벌려 주지 못한다).
- **'기타'도 한 줄이다** — 줄들을 더하면 명단이 되어야 한다. 그래서 이 표가 말하는 것은 "CMU에
  몇 명"이 아니라 "**그 칸을 읽어낼 수 있는 사람 중** CMU가 몇 명"이고, 못 읽은 사람은 사라지지
  않고 기타에 선다.
- 출석은 `memberId`로 학교를 찾고(동명이인이 갈린다) 그것이 없는 옛 줄·손님 줄만 이름으로
  되짚는다 (`newFamilyMatcher`와 같은 규칙). **명단에 없는 사람의 줄은 어느 학교에도 놓을 수
  없어 빠진다** — 이 표가 세는 것은 명단의 사람들이다.
- **학교를 하나도 읽어내지 못하는 부(장년부)에는 표가 뜨지 않는다**: '기타' 한 줄만 남는데 그
  수는 명단 전체와 같아 아무것도 말해 주지 않는다 (칩 줄과 같은 규칙). 위쪽 부서·동산 필터가
  그대로 걸리므로 대학부만 골라 놓으면 표도 대학부의 학교별 수가 된다.

## 새가족 목록에 사람이 남는 규칙 (`newFamily.ts` `visibleNewFamily`)
- **새가족 표시(`is_new_member`)가 붙어 있으면 무조건 뜬다** — 새가족 탭과 새가족 교육 탭이 같은
  이 함수를 읽으므로, 표시를 붙이는 순간 두 탭에 함께 나타난다. 학기도, 새가족 교육 이수도,
  등록일이 언제인지도 사람을 내리지 못한다.
- 예전에는 "지난 학기에 등록한 사람은 교육 두 주를 다 마치면 목록에서 빠진다"였는데, 그러면
  **이수한 사람을 확인할 방법이 교육 탭에 없었다**: 마치는 순간 목록 밖으로 나가므로 '수강 완료'로
  걸러도 아무도 안 나온다. 이수 여부를 적는 탭이 이수한 사람을 못 보여주는 것이라, 그 규칙을
  없앴다. 넘어온 학기 머리줄의 '교육 미완료' 배지도 같이 없앴다 (더는 그 묶음의 사실이 아니다).
- **등록일 2026-01-01 이전을 걸러 내던 선도 없앴다.** 옛 시트에서 옮겨온 명단을 올리지 않으려던
  것이었는데, 그 선이 표시보다 앞서 있어서 **관리자가 그런 사람에게 새가족 표시를 붙여도 목록에
  나타나지 않았다** (표시는 켜져 있는데 화면 어디에도 없는 상태). 그 선은 이제 월별 등록 집계
  (`monthlyRegistrations`)에만 남는다 — 거기는 표시가 아니라 등록 기록을 세는 자리다.
- **표시를 해제해도 1년은 남는다** (`NEW_FAMILY_MEMORY_DAYS = 365`, `recentlyNewFamily`).
  해제는 "이제 새가족이 아니다"라는 판단이지 "화면에서 지워라"가 아닌데, 예전에는 해제하는 순간
  사람이 통째로 사라져 방금까지 챙기던 사람을 멤버 탭에서 이름으로 다시 찾아야 했다. 근거가 되는
  날짜는 **`members.new_member_since`** (마이그레이션 `20260821`, 두 스키마 모두): 표시가 처음
  붙은 날을 서버가 적고 **해제해도 지우지 않는다** — 적는 자리는 셋이다 (새가족 등록·병합
  `mergedMemberFields`, 키오스크/공유 링크 등록의 insert, 멤버 편집 PUT에서 `isNewMember`가 켜질
  때). 이미 적혀 있으면 다시 쓰지 않는다: 껐다 켜는 것으로 1년이 다시 시작되면 "처음 새가족이 된
  날"이 아니게 된다. 그 칸이 생기기 전에 해제된 사람은 되살릴 근거가 없어 그대로 빠진다.
- **적히는 값은 오늘이지 등록일이 아니다.** 등록일은 종이 카드를 나중에 옮겨 적으면서 "실제로 온
  날"을 뒤로 적는 칸이라, 그 값을 쓰면 **오늘 붙인 표시가 이미 1년 지난 것으로 읽힌다** (첫
  소급이 그렇게 적어 프로덕션에서 8명이 자기 행이 만들어지기도 전의 날짜를 들고 있었다 —
  `20260822`가 행이 만들어진 날로 되돌린다. 표시는 그 행보다 먼저 붙을 수 없다).
- 그래서 남는 필터는 둘이다: **숨김 표기(귀국·이주·졸업 …)가 없을 것** · 표시가 켜져 있거나
  1년 안에 켜져 있었을 것. 두 번째 조건 때문에 함수가 오늘 날짜를 받는다 —
  `visibleNewFamily(members, today)`.
- 표시가 이미 해제된 사람의 카드에는 **'새가족 표시 해제' 배지**가 붙는다 (두 탭 모두). 안 적으면
  표시가 켜진 사람과 섞여 보여서 해제 버튼이 아무 일도 안 한 것처럼 읽힌다.
- `isActiveNewFamily`는 남아 있지만 이제 **출석부 엑셀의 새가족 표시**(`exports.ts`, 등록 전
  주일 칸에 붙는 메모) 전용이다. 그쪽은 "아직 새내기인가"를 묻는 자리라 이수가 답을 바꾼다.
- 통계 탭의 새가족 블록은 여전히 **`is_new_member` 하나**로 센다 (지나간 사실을 세는 자리라
  표시가 내려간 사람을 계속 세면 지난달 숫자가 이번 주에 바뀐다).

## 새가족 교육 일정 (`features/admin/eduSchedule.ts` · `AdminNewFamilyEdu.tsx`)
- **1주차 · 2주차가 쉬는 주일 없이 번갈아 돌거나, 한 주일에 두 주차를 함께 연다 — 행사로
  건너뛴 주일만 빠진다.** 건너뛴 주일이 끼거나 실제 순서가 어긋나면 그 뒤의 주차가 밀려 날짜만
  보고 주차를 셈할 수 없으므로, `EDU_TERMS`에 **반복이 끊기지 않고 도는 구간을 한 줄씩** 적는다
  (시작 주일 · 끝 · 반복 · 건너뛴 주일). 반복의 한 칸은 `1` · `2` 또는 **`'both'`(두 주차
  함께, `EduOpen`)**. 2026 가을은 세 줄이다:
  `{start:'2026-09-06', end:'2026-10-04', cycle:[1,2], skip:{'2026-09-20':'전교인체육대회'}}` +
  `{start:'2026-10-11', end:'2026-10-11', cycle:[2]}` +
  `{start:'2026-10-18', end:'2026-12-27', cycle:['both']}` — 9/6 1 · 9/13 2 · 9/20 쉼 · 9/27 1 ·
  10/4 2 · **10/11 2** · **10/18부터 12/27까지 매 주일 1·2주차 함께**, 모두 16번. 10/11은 앞
  줄대로라면 1주차 차례였는데 실제로 2주차를 열어서 그날 새 줄이 섰고(그때는 `[2,1]`로 12/27까지
  이어 셌다), 바로 다음 주일부터 두 주차를 함께 열기로 해서 그 줄은 그 하루로 끝났다 —
  **순서가 어긋나면 앞 줄을 고쳐 쓰지 않고 그 주일부터 새 줄을 시작한다** (고쳐 쓰면 이미
  지나간 주일의 주차까지 바뀐다; 줄의 `end`를 당기는 것은 아직 오지 않은 주일만 바꾼다). 한때는
  `[1,2,null]` — 세 주일마다 쉬는 것으로 적혀 있었는데, 9/20에 쉰 것은 반복이 아니라 그날의
  행사 때문이었다. **`skip`은 날짜에 이유를 붙여 적는다**: 날짜만 남으면 "그날은 왜 쉬었지"에
  아무도 답할 수 없다 (실제로 그 질문에 코드가 답하지 못해서 생긴 칸이다). 건너뛴 주일은 반복의
  칸을 쓰지 않는다 — 1주차 차례에 쉬면 다음 주일이 1주차다. **끝난 줄은 지우지 않는다** —
  이수 체크(`new_member_edu_week1/2`)에는 날짜가 없어서 "지난 주일에 무엇을 열었나"를 아는
  곳이 여기뿐이다.
- **화면이 가리키는 것은 오늘 열면 오늘 것, 아니면 다음에 열리는 것** (`focusEduSession`).
  주중에 이 탭을 여는 이유는 다음 주일을 준비하기 위해서라 지나간 주일로 돌아가지 않는다.
  일정이 끝난 뒤(12/27 다음)에는 가르지 않고 **끝났다고 적는다** — 아무 말도 없으면
  "교육이 없어졌나"가 된다.
- **위 블록은 아직 두 주를 다 마치지 않은 사람 전부다** (`eduUnfinished`). 규칙 둘을 합치면
  그렇게 된다: 1주차 주일에는 그 주차가 빈 사람(미수강 · 2주차만)에 **1주차만 들은 사람**이,
  2주차 주일에는 그 주차가 빈 사람(미수강 · 1주차만)에 **2주차만 들은 사람**이 더해지므로
  어느 주일이든 남는 것은 같다 — 한 주차라도 비어 있는 사람. 그 주일에 챙길 대상은 오늘
  들을 사람만이 아니라 **교육을 아직 끝내지 않은 사람 전부**이기 때문이다.
  그 안에서 **오늘 여는 주차가 비어 있는 사람이 먼저** 온다 (`needsEduSession`) — 같은 블록
  안에서도 오늘 그 자리에 앉을 사람이 앞이라야 명단을 위에서부터 읽을 수 있다. **두 주차를
  함께 여는 주일에는 그 순서가 없다**: 어느 주차가 비어 있든 그날 채울 수 있으므로 아직 수료하지
  않은 사람 전부가 똑같이 그날의 대상이고, 일정 줄에는 주차 대신 '1·2주차 함께'가 적힌다
  (`schedule.both`). 교육이 매주
  열리고 아무 주일에나 처음 올 수 있으므로 **2주차만 들은 사람이 실제로 생긴다** (2주차 주일에 처음 온
  새가족이 그렇다). 두 주를 다 마친 사람만 아래 블록('수강 완료')으로 내려가고, 거기서도
  사라지지는 않는다 — 이수 체크를 고치는 자리라 사라지면 방금 찍은 사람이 통째로 없어진
  것처럼 보인다.
- 장년부에는 없다 (그 부에 새가족 교육 탭 자체가 없다).

## 새가족 교육 동산 배정 (`features/admin/eduDongsan.ts` · `eduDongsanTraits.ts` · `AdminNewFamilyEdu.tsx`)
- **매주 새로 도는 자리다.** 새가족 교육 탭에서 사람을 골라(카드마다 체크) 오른쪽 위 '동산
  배정'을 누르면, 고른 사람들이 조에 나뉘어 `members.new_member_dongsan`에 적힌다.
- **조의 경계는 부서 하나뿐이다** — 대학부는 대학부끼리, 청년부는 청년부끼리
  (`eduBuckets` = `membersByGroup`). 미리보기가 곧 결과다 (부서마다 인원과 **그 부서가 받을 조
  번호**, 둘 이상으로 쪼갤 때만 `→ 1조 2 · 2조 2`처럼 나눗셈까지).
- **교육 단계는 경계였다가 힘이 됐다** (`eduStage`: 미수강 · 1주차만 · 2주차만 · 수강 완료).
  한때는 부서와 함께 조를 갈랐지만 — 1주차 주일에 2주차만 들은 사람과 미수강인 사람이 서로 다른
  조로 — 그러면 **단계 수만큼 조가 강제로 서서 "세 조로 나눠줘"를 들어줄 수 없었다**. 지금은
  조 갯수가 먼저고 단계는 `solveRule`의 **모으는 힘 중 가장 무거운 것**(`STAGE_WEIGHT` 200,
  다른 모으는 힘을 다 합쳐도 못 이긴다)이라, 조가 넉넉하면 예전처럼 단계별로 갈리고 모자라면
  섞이되 가장 덜 섞인다. 부서마다의 기준이 없는 부서(EM 등)에도 이 힘만은 걸린다 — 단계는
  부서의 사정이 아니라 이 탭 전체의 사정이라서, 이제 **모든 부서가 균형 배정을 거친다**.
- **조 이름은 번호다** (`1조` · `2조` …, `eduDongsanLabel`): 교육 시간에 부르는 말이 그것이고,
  그 조가 어느 부서 어느 단계인지는 조 카드 밑에 사람들에게서 읽어 적는다 (`GroupWho` — 손으로
  옮긴 뒤에는 한 카드에 단계가 섞일 수 있어 이름에 박아 둘 수 없다). **번호는 배정 전체에서 한
  줄로 이어진다** — 부서마다 1조부터 다시 세면 두 부서의 `1조`가 같은 이름이 되어 한 조로
  합쳐진다 (이름이 곧 조의 열쇠다). 번호를 매기는 자리는 `eduBucketPlans` 하나이고
  **미리보기와 실제 배정이 그 함수를 함께 쓴다** — 따로 세면 창에서 본 `1조`가 배정된 `1조`와
  다른 조가 된다. 저장되는 값이라 화면 언어와 무관하게 한글 하나로 둔다.
- **학교는 적어 주기만 하고 가르지는 않는다** (`SchoolMark`, 새가족 교육 카드). 카드의 부서
  옆에 CMU · Pitt · Duquesne이 붙어 그 사람이 어느 학교인지가 바로 읽히지만, **조를 가르는
  것은 부서와 교육 단계뿐이다** — 학교는 이 시스템의 칸이 아니라 `school_or_work`에 손으로 적힌 말에서
  읽어낸 값이라(`schoolOf`) 조를 세울 근거로 삼기에는 늘 맞지 않고, 그렇게 세운 조는 왜 그렇게
  갈렸는지를 화면만 보고 알 수 없다. 못 읽으면 **아무것도 붙이지 않는다** — '모름' 딱지는
  알려주는 것이 없다. 학교로 명단을 갈라 보는 자리는 멤버 탭의 칩이다 (위 항목).
- **정하는 것은 '조 갯수' 하나 — 전체를 몇 조로 나눌지다** (`assignEduDongsan`의 `count`,
  배정 창의 숫자 칸). 한 부서를 몇으로 쪼갤지가 아니라 **총합**이고, 그 수를 부서에
  풀어내는 자리가 `allocateGroups`다: 부서마다 한 조씩 깔고, **남는 조는 한 조에 사람이 제일
  많이 몰린 부서부터** 준다 (`인원 / 지금 조 수`가 가장 큰 곳 — 큰 부서가 먼저 쪼개져 조마다의
  인원이 전체에서 고르게 맞는다). 같은 값이면 앞 부서가 먼저다 — 매주 같은 답이 나오도록.
  - **아래위 끝이 있다** (`eduGroupBounds`): 아래는 **부서 수**(부서는 넘지 않으므로 그보다
    적게는 나눌 수 없다 — 단계가 경계였을 때는 여기가 부서×단계였다), 위는 **인원 수**(한 조에
    한 명). 그 밖의 값은 끝으로 당겨 쓰고 **칸에도 당겨진 값을 그대로 보여준다** — 3이 적혀
    있는데 4조가 나오면 어디서 어긋났는지 알 수 없다. 왜 그 사이인지는 칸 아래 한 줄로 적어
    준다 (`groupsRange`).
  - 한 부서가 둘 이상으로 갈릴 때 **비로소 기준(교육 단계 · 성비 · 나이 · 학교 · 전공 · 신앙)이
    누가 어느 쪽으로 갈지를 정한다** — 조가 하나뿐인 부서에서는 고를 것이 없으므로 기준이
    아무것도 바꾸지 않는다.
- **배정 대상은 '고른 사람 전부'이지 '화면에 남은 사람'이 아니다.** 위쪽 필터(부서·이수·오늘
  출석)는 고르는 것을 돕는 도구라 선택은 필터를 넘어 남는다 — 골라 놓고 화면을 좁혔다고 사람이
  조용히 빠지면 배정에서 빠진 것을 알 길이 없다.
- **'전체 선택'이 집는 것은 아직 교육이 남은 사람뿐이다** (`eduUnfinished` — 위 블록의 명단
  그대로). 이 버튼이 있는 이유가 교육 동산 배정이고 그 조에 앉을 사람은 들을 주차가 남은
  사람이라, 수강 완료한 사람까지 한 번에 딸려 오면 배정 창에서 다시 하나씩 빼게 된다. 막는
  것은 아니다 — 그 사람을 넣어야 할 때는 카드에서 직접 고른다 (해제도 같은 명단만 푸므로 손으로
  고른 사람은 남는다). 버튼이 **목록 머리줄**('새가족 교육 · N')에 앉아 있는 것도 같은 이유다:
  집는 것이 필터를 거친 뒤의 명단이라, 필터 위에 있으면 무엇을 고르는 버튼인지가 순서에서
  드러나지 않는다. `section-kicker`는 그 줄의 라벨에만 걸린다 (uppercase가 버튼 안까지 내려가면
  영어 UI에서 버튼 글자가 대문자가 된다).
- **조별 명단이 목록 위에 뜨고, 거기서 사람을 옮긴다** (`groupByEduDongsan` + `EduDongsanResult`).
  카드의 배지는 "이 사람이 몇 동산인가"에 답하지만 교육 시간에 필요한 것은 그 반대다
  ("1조는 누구누구인가"). 카드 밑의 `GroupWho`가 그 조의 부서와 **섞여 있는 교육 단계**를 적어
  주므로, 단계가 섞였는지는 거기서 읽는다. 조는 이름 안의 숫자로 세운다 — 글자만으로 세우면 10조가 2조
  앞에 온다. **조마다 카드 하나, 그 안에 사람이 이름표로 앉고 이름표를 누르면 다른 조로
  옮긴다**: 기준이 뽑아 준 배치가 늘 맞는 것은 아니라(친한 사람 둘, 늦게 온 한 사람) 손으로
  고칠 자리가 있어야 한다. 옮기는 것은 배정 요청 한 줄이라 서버는 같은 길을 쓰고, 그 자리에서
  **배정 해제**도 된다. **끌어다 놓기가 아니라 눌러서 고르는** 이유는 이 화면이 주로 폰에서
  열리기 때문이다 — 손가락으로 끄는 동작은 목록이 함께 스크롤되는 자리에서 자주 어긋난다.
  옮길 곳은 **같은 부서의 조뿐**이다 (부서를 넘지 않는 규칙은 손으로도 넘기지 않는다; 조의
  부서는 이름을 파싱하지 않고 그 조 사람의 `group_name`으로 읽는다). 사람이 다 빠진 조는
  목록에서 사라지므로, 되돌리려면 배정을 다시 돌린다.
- **기준은 두 방향뿐이다** (`eduDongsan.ts` `RULES`): **흩는 힘**(그 값이 조마다 반반이 되게)과
  **모으는 힘**(값이 비슷한 사람을 같은 조로). 부서마다 어느 기준을 어느 방향으로 쓰는지가
  그 표이고, 기준이 없는 부서(EM 등)에는 **교육 단계 하나만** 걸린다 (`solveRule`).
  - **대학부**: 성비 5:5(흩기) · Pitt/CMU 반반(흩기) · 비슷한 전공끼리(모으기)
  - **청년부**: 성비 5:5(흩기) · 나머지는 모두 **모으기** — 비슷한 나이(±2년) · 같은 처지
    (대학원생/직장인) · 같은 학교 · 비슷한 전공 · 비슷한 신앙 연차. **같은 학교 기준이 두 부에서
    방향이 반대다** (대학부는 흩고 청년부는 모은다) — 부서마다 물어서 정한 값이라 그렇다.
- **무게가 곧 우선순위다.** 흩는 힘은 사람 수(0·1·2…)로 세고, 모으는 힘은 **닮은 짝의 비율**
  (0~1)로 센다 — 그래서 모으는 힘 하나가 낼 수 있는 최대값이 그 무게 자체이고, 아래로 갈수록
  절반씩 줄여 두면 **아래 것을 다 합쳐도 위 하나를 뒤집지 못한다** (청년부: 나이 32 · 처지 16 ·
  학교 4 · 전공 4 · 신앙 2, 다 합쳐 58 < 성비 100). 성비를 100으로 크게 떼어 놓은 것도 같은
  이유이고, **교육 단계를 200으로 그 위에 둔 것**은 그것이 예전에 아예 경계였기 때문이다. **짝의 비율로 세는 이유는 빈칸 때문이다**: 짝 수를 그냥 세면 조가 커질수록 모으는 힘이
  제곱으로 자라 성비를 눌러 버리고, 값이 적힌 사람이 둘뿐인 조에서는 그 둘이 붙어도 힘이 거의
  안 생긴다. 그래서 **값을 아는 짝 중에서 몇 쌍이 닮았는가**로 센다.
- **푸는 방법은 무작위 시작 + 맞바꾸기다** (`balancedGroups`): 무작위로 자리를 잡고, 두 사람을
  맞바꿔 더 나아지면 바꾸기를 나아질 것이 없을 때까지 되풀이한다 (8번 다시 시작해 제일 나은
  것). 맞바꾸기는 조의 인원을 건드리지 않으므로 **미리보기(`bucketSizes`)가 계속 맞고**, 시작
  자리가 무작위라 매주 다른 답이 나온다 — 기준을 똑같이 만족하는 답이 여럿일 때 그중 어느
  것이 될지가 그 주의 운이다.
- **다섯 칸을 읽기만 한다** (`eduDongsanTraits.ts`): `members.gender` · `birth_date`(나이는
  **태어난 해**로 센다) · `faith_duration`(신앙기간은 **순서가 있는 칸**이라 짧은 쪽부터 0…4로
  읽고, 손으로 적은 `3년`은 그 수로 칸을 찾아 준다. `27`·`No`처럼 뜻을 알 수 없는 값은 모름이다
  — 지어내지 않는다) · 그리고 **`members.school_or_work` 한 칸**이 학교·전공·처지 셋을 다 담고
  있다 (`' · '` 앞머리가 대학원생/직장인이고, `Other`는 카드의 '기타'라 어느 쪽인지 말해 주지
  않으므로 모름이다). 그 칸은 종이 카드의 '학교/직장 학과'를 손으로 옮겨
  적는 자유 기입란이라 모양이 제각각이고(`대학생 · CMU Math` · `Pitt Bio (Pre-Dental)` ·
  `피츠버그 대학교 화학공학과` · `ballet`), 그래서 형식을 기대하지 않고 **낱말을 찾는다**.
  학교는 **부르는 말이 그대로 적혀 온다** — 'Carnegie Mellon'·'카네기멜론' 옆에 '씨엠유'·
  '시엠유'가, 'University of Pittsburgh'·'UPitt' 옆에 '피츠버그'·'핏대'·'핏츠'가 있다
  (`SCHOOL_PATTERNS`).
  전공 계열 규칙은 **순서가 곧 규칙**이라 좁은 쪽이 위에 있어야 한다 — `화학공학`은 화학이
  아니라 공학이고 `biological science`는 과학이 아니라 생명·의료다. 학교가 둘 적혀 있으면
  먼저 나오는 쪽(자기 학교를 앞에 적는다). **못 읽으면 '모름'이고, 모름은 균형 계산에서만
  빠진다** — 배정에서 빠지지는 않는다 (대학부 65명 중 23명은 이 칸이 아예 비어 있고 10명은
  성별이 비어 있다. 빈칸 때문에 사람을 잃지 않는다는 이 시스템의 규칙이 여기서도 같다).
  화면에 그 인원을 적어 준다 — 안 적으면 "왜 성비가 안 맞지"가 된다. 청년부는 칸이 더 비어
  있다 (103명 중 생년월일 59 · 신앙기간 44 · 학교/직장 62).
- **조마다 구성이 한 줄로 붙는다** (`GroupComposition`: `남2·여2 · 2000~2002년생 · 대학원생3 ·
  CMU1·Pitt2 · 1년 미만3`). 기준대로 나뉘었는지를 눈으로 검산하는 자리다 — 숫자가 없으면 이름을
  세어 확인하게 된다. **그 부서의 기준이 보는 칸만 적는다**: 대학부 카드에 신앙 연차가 뜨면 그
  기준으로 나눈 줄 알게 되고, 기준이 없는 부서에는 검산할 것 자체가 없어 줄이 아예 안 붙는다.
- **전체 초기화가 따로 있다** (조별 명단 블록 오른쪽 위 · `clearAll:true`). 배정 해제는 화면이
  들고 온 사람만 지우는데, **새가족 표시가 내려갔거나 필터에 걸러진 사람에게 남아 있는 값은
  화면이 그 사람을 모르므로 그 길로는 닿지 않는다** — 그 값을 걷어내는 자리다. 서버가 범위
  안에서 훑으므로(리더는 자기 동산, 최고관리자도 자기 부) 명단을 실어 보내지 않고, 지우면
  하루짜리 표시(`edu_dongsan_date`)도 함께 내린다. 화면 밖까지 지워지는 일이라 **확인을 한 번
  거치고**, 목사(읽기 전용)에게는 버튼이 없다.
- 서버는 `POST /api/admin/members/edu-dongsan` 하나뿐이고 `[{memberId,dongsan}]`을 받는다
  (`dongsan:""`가 해제). 같은 조에 들어가는 사람을 묶어 **값마다 UPDATE 한 번** — 사람 수만큼
  왕복하지 않는다. 권한은 **이수 체크와 같다**: 목사(읽기 전용)만 막고 나머지는 자기 범위
  안에서 한다 (`canAssignDongsan`을 걸지 않는 이유는 그 규칙이 막는 것이 "자기 동산으로 사람을
  끌어오는 것"인데, 교육 조는 그 주가 지나면 뜻이 없어지기 때문). 범위 밖 멤버는 조용히 빠진다.
- **기기·출석 행에는 옮겨 적지 않는다** (실제 동산 이동인 `bulk-subgroup`과 다른 점이다):
  그 행들이 담는 것은 그날의 동산이지 교육 조가 아니다.
- **배정은 그날 하루짜리다** (`expireEduDongsan`, 마이그레이션 `20260824`). 이 값이 담는 것은
  "그 주일 교육 시간에 어느 자리에 앉는가"라 그 시간이 지나면 가리키는 것이 없어지고, 다음
  교육은 다음 바퀴에 다시 배정하므로 남아 있는 값은 지난주 것인지 이번 주 것인지 화면만 보고는
  알 수 없다. 그래서 배정 경로가 **그날을 `config.edu_dongsan_date`에 적어 두고**(부마다 자기
  config 행), 날짜가 달라진 뒤 **첫 `/api/roster`**가 그 부의 `new_member_dongsan`을 비운다 —
  학기 종료 롤오버·시트 당김과 같은 시계이고, 멤버를 읽기 전에 돌아서 **그 응답부터 이미 비어
  있다**. 청구권(조건부 UPDATE)을 먼저 집는 이유는 지우는 일이 위험해서가 아니라 여기가 앱에서
  제일 자주 도는 길이기 때문이다. **해제만 한 요청은 날짜를 남기지 않는다** (지울 것이 없다).
  이 규칙이 서기 전에 배정된 값은 마이그레이션이 '오늘 배정한 것'으로 쳐서 하루를 살려 둔다 —
  지금 지우면 오늘 배정해 둔 조가 그 자리에서 사라지기 때문.

## 동산 출석 구글 시트 연동 (`scripts/sheet-sync/`)
- **출석 한 줄에 종류가 붙는다**: `attendance_log.kind` = `worship`(주일예배, 기본값·기존 행 전부)
  또는 `dongsan`(동산/셀 모임). 동산이 쓰는 시트는 한 주일에 두 칸을 적고 그 둘은 같은 사실이
  아니다 — 동산모임엔 왔지만 예배엔 못 온 줄이 실제로 있다. **`/api/roster`가 갈라서 내려준다**:
  `log`은 예전과 똑같이 예배만, `dongsanLog`이 동산모임. 그래서 `log`을 읽는 화면(출석부·오늘·
  통계·아카이브·엑셀)은 손대지 않아도 계속 맞는다. **예배 출석을 묻는 서버 쿼리에는
  `.eq("kind","worship")`이 걸려 있다** — 새 경로를 쓸 때 빠뜨리면 동산모임이 예배로 세어진다.
  백업/복원만은 두 종류를 다 싣는다 (덤프는 완전해야 한다).
- **파싱은 서버가 한다.** 서버가 공개 CSV(`export?format=csv`)를 직접 읽어 `sheetSync.ts`로
  해석한다. 스크립트에 파서를 두면 규칙을 고칠 때마다 시트마다 다시 붙여넣어야 하고 버전이
  갈린다. **시트를 고쳐도 되지만 파서를 고칠 때 시트를 손댈 일은 없다.**
- **동기화는 서버가 스스로 당긴다** (`maybeSheetPull`/`scheduleSheetPull`, `20260819`): Apps
  Script를 붙이지 않아도 돈다. `/api/roster`(앱이 15초마다 부르는 그 길)에 얹되 **쿨다운마다
  한 번만** 실제로 읽는다 — 청구권은 자동 백업과 똑같이 조건부 UPDATE 하나
  (`config.last_sheet_sync_at`, `SHEET_PULL_COOLDOWN_MIN` 기본 10분). 응답은 기다리지 않고
  (`EdgeRuntime.waitUntil`) 읽은 결과는 다음 요청에 실려 온다. 시트가 하나도 없는 부에서는
  문장 하나도 나가지 않고, 읽다가 실패해도 청구권은 이미 잡혀 있어 쿨다운만큼 쉬었다 다시
  시도한다 (망가진 시트를 두드리지 않는다). **아무도 앱을 열지 않는 동안에는 당기지 않는다** —
  그때는 볼 사람도 없고, 다음에 누가 열면 그 자리에서 따라온다. 이 길은 GET이라 자동 백업의
  그물(비-GET)에 안 걸리므로, 실제로 뭔가 바뀐 실행만 `maybeAutoBackup`을 직접 부른다.
  `Code.gs`(Apps Script)는 **선택 사항**으로 남는다 — 편집 즉시 반영이 필요할 때만 붙이고,
  둘이 겹쳐도 같은 값을 다시 쓸 뿐이다.
- **회색 병합을 되살리는 규칙**: CSV는 병합의 왼쪽 칸에만 값을 준다 → *글자가 나오면 구간이
  열리고, 다음에 값이 나오는 칸에서 닫힌다*. 끝까지 안 닫히면 기한 없는 구간(= 명단에서 숨기는
  표기). `이주`·`한국 귀국`·`출장`·`전역` 따위는 `status_marks`로, **`새가족`으로 덮인 앞부분만은
  표기가 아니라 `registration_date`** 로 간다 (그 사람이 아직 오기 전이라는 뜻이므로).
  **빈칸은 결석이 아니다** — 아직 안 적었다는 뜻이라 앱을 건드리지 않는다.
- **C열 `예배 총 출석`이 체크섬이다.** 우리가 센 수와 다르면 우리가 잘못 읽은 것이므로 그 사람은
  반영하지 않고 경고로 올린다. 조용히 어긋난 O를 남기는 것보다 시끄럽게 멈추는 편이 낫다.
- **이름은 열쇠가 아니다.** 시트는 동명이인을 동산으로 가르고(건영동산 김서현 / 윤서동산 김서현)
  명단은 이름에 괄호를 붙여 가른다(`김서현(대학부)` / `김서현(청년부)`). `matchPerson`은
  이름+동산 → 유일한 이름 → **괄호 뗀 이름**(`baseName`) 순으로 찾고, 그래도 안 갈리면 **찍지
  않는다**. 이 단계가 없으면 이미 있는 사람을 새로 만들어 김서현이 넷이 된다 (실제 운영 명단으로
  확인한 사례다). 정말 없는 이름만 새 멤버로 등록된다.
- **시트의 동산은 명단에 옮겨 적지 않는다.** 두 곳이 같은 칸에 다른 것을 담고 있고(시트는
  `건영동산`, 명단 `subgroup`에는 `호연선규`처럼 짝지은 이름), 무엇보다 학기 종료 롤오버가
  일부러 비운 편성을 연동이 매번 도로 채우게 된다. 편성의 주인은 동산 탭. 새로 등록된 사람은
  어느 동산 줄에서 왔는지가 `notes`에 남는다.
- **연동은 자기가 만든 것만 되돌린다**: 연동이 넣은 행은 `attendance_log.source='sheet'`이고,
  O→X로 바뀌면 그 행만 지운다. 키오스크로 직접 찍은 출석(`source` 비어 있음)은 손대지 않는다.
  상태 표기도 같다 — `source:'sheet'`인 표기만 갈아 끼우고 관리자가 앱에서 적은 `방학`은 남는다.
- **관리자가 앱에서 고치거나 지운 시트 표기는 시트가 다시 쓰지 않는다** (`sheetSync.ts`
  `reconcileEditedMarks`, `members.sheet_mark_overrides` = `[{note,start}]`, `20260903`). 멤버
  편집 창은 source를 모르고 `{note,start,end}`만 보내므로, 예전에는 저장하는 순간 시트 표기가
  '사람 표기'로 바뀌고 다음 동기화가 시트 것을 또 얹었다 — 아무 칸이나 고칠 때마다 같은 표기가
  늘었고, 시트가 끝까지 닫지 않은 구간(= 기한 없음 = 숨김)에 끝나는 날을 적어 풀어 준 사람이
  10분 뒤 다시 숨겨졌다 (이래현, 여름 시트의 '한국'). 이제 서버가 편집을 저장할 때 **그대로
  지나간** 시트 표기에는 출처를 되붙이고, 고쳐지거나 지워진 것은 그 열쇠를 남긴다. 열쇠에 끝나는
  날이 없는 것은 일부러다 — 관리자가 고친 게 바로 그 칸이다. 시트가 다른 구간을 적으면 들어온다.
- **연동 키가 곧 부(部)다** (`config.sheet_sync.token`, 부마다 자기 config 행). `/api/sheet/sync`는
  로그인이 아니라 `X-Sync-Token`으로 들어오고, 등록되지 않은 스프레드시트 id는 무시한다. 토큰은
  config에만 살고 `/api/config`(무인증)는 필드를 골라 내려주므로 새지 않는다.
- **붙이는 단위는 스프레드시트가 아니라 탭이다.** 교회의 시트는 **한 스프레드시트 안에서
  학기마다 · 부서마다 새 탭(페이지)** 이 나므로, 소스의 열쇠가 `(id, gid)` 두 칸인 것이 곧
  그 구조와 맞는다 — 같은 파일의 탭 여러 개가 각자 `group`과 `term`을 갖고 나란히 붙는다.
  `#gid=`가 빠진 주소는 "첫 번째 탭"을 뜻하므로, **그 스프레드시트가 이미 붙어 있는데 gid가
  비어 있으면 등록을 거절한다** — 안 그러면 이번 학기 탭인 줄 알고 지난 학기 탭을 읽는다.
  Apps Script의 두드림은 스프레드시트 id로 오므로 그 파일의 등록된 탭이 **전부** 다시 읽힌다.
- **부서는 시트 안에 없다** (동산 이름뿐). 여름 시트는 대학·청년부 합동 한 장이고 봄·가을에는
  부서마다 탭이 따로라, 소스를 등록할 때 사람이 `group`을 정해 준다 (합동이면 빈 문자열).
  지금 붙어 있는 것은 **2026 여름 동산 시트 한 장뿐**이고 (`20260816`이 시드로 넣는다, 합동),
  **가을 시트는 만들지 않았다** — 아직 그런 시트가 없어서 미리 등록하면 동기화가 매번 읽지
  못하는 주소를 두드리게 된다. 가을 링크가 나오면 설정 탭에서 부서를 골라 붙이면 된다.
- **시트에도 학기가 적힌다** (`sources[].term`, 붙인 날의 학기. `20260818`이 이미 등록된 여름
  시트를 `2026-summer`로 소급해 적어 준다 — 이 연동 자체가 그 학기 안에서만 존재했으므로).
  **시트를 붙이면 그 부서의 동산 리더 링크는 걷힌다** (`sheetCoveredGroups`): 한 부서의 동산
  출석은 시트나 링크 중 **하나**로만 들어온다. 둘로 적으면 다음 동기화에서 시트가 자기 값을 도로
  넣어 링크로 적은 것을 지우기 때문. 그래서 시트 등록이 곧 "이 부서는 이번 학기 시트가 담당한다"는
  선언이고, 떼면 다음 `/api/roster`에서 그 부서 링크가 다시 난다. **담당은 이번 학기 시트만
  한다** — 그러지 않으면 여름 시트 한 장이 가을 링크를 영영 막는다. 동기화는 학기를 보지 않고
  계속 돈다 (지난 학기 시트를 다시 읽어도 그 학기 날짜에 같은 값이 들어갈 뿐이다).

## 출석부 → 구글 시트 내보내기 (`sheetExport.ts` · `scripts/sheet-sync/Export.gs`)
- **위 연동의 반대 방향이다**: 키오스크·관리자 화면에서 찍힌 **예배** 출석이 구글 시트로 간다.
  서버에는 구글 계정이 없으므로 **시트가 당긴다** — 받을 스프레드시트에 붙인 `Export.gs`가
  10분마다 `GET /api/sheet/export`를 부르고, 부서마다 탭 하나(`출석부 · 대학부` …)를 통째로
  다시 쓴다. 표를 짜는 규칙은 전부 서버의 `buildExportGrid`에 있고 스크립트는 받아 적기만
  한다 (파서를 서버에 둔 것과 같은 이유).
- **기본 길은 링크만 붙여넣기다** (`googleSheets.ts`, `sheet_sync.exportTargets`): 구글은 로그인
  없는 쓰기를 받지 않으므로 서버가 **서비스 계정**(`GOOGLE_SERVICE_ACCOUNT_JSON`, Supabase 함수
  시크릿)으로 쓴다 — 링크가 '편집자'로 열린 시트는 그 계정도 쓸 수 있어 사람이 할 일은 링크
  하나다. `maybeSheetPush`가 `maybeSheetPull`과 같은 시계(`/api/roster` + 청구권
  `config.last_sheet_push_at`, `20260902`, 기본 10분)로 돌고, 붙이는 순간 한 번 써서 권한 문제를
  그 자리에서 보여준다. 표는 스크립트 길과 **같은 `exportGridFor`**가 짠다. 새로 만든 탭에만 모양
  (고정·굵게·O/X 조건부 색)을 입힌다 — 매번 입히면 조건부 규칙이 쌓인다. 계정이 없으면 화면이
  그렇다고 말하고 아래 스크립트 길(접혀 있다)을 쓴다.
- **스크립트 길의 열쇠는 `config.sheet_sync.exportToken`** — 동기화 토큰(`token`)과 **따로다**: 읽기 전용
  문이라 새어도 명단에 부어 넣을 수 없게. `syncSettings()`가 그 칸을 들고 다니므로 sheet_sync를
  쓰는 모든 자리가 `{...syncSettings(cfg), …}`로 써야 키가 지워지지 않는다. 나가는 것은
  이름·부서·동산·예배 O/X뿐 (연락처 없음). 설정 탭의 `ExportPanel`이 키를 내주고 **키가 채워진
  스크립트**를 복사해 준다 (`Export.gs?raw` — web/ 밖이라 vite/vitest의 `server.fs.allow`에
  그 폴더를 열어 두었다).
- 표의 규칙은 출석부 탭과 같다: 열은 기간 안에 실제로 예배가 찍힌 날짜(`exportWindow`: 지금
  학기 시작~오늘, 학기 사이엔 지난 학기 끝 다음 날부터, `?term=2026-summer`로 지난 학기), 칸은
  O · X · 등록일 전 빈칸 · 상태 표기의 말, 떠난 사람은 표기가 표 전체를 덮을 때만 빠진다,
  운영 계정·방문자·동산모임은 없다. **줄은 동산이 배정된 사람만이다** (동산 미지정은 빠진다) —
  끝난 학기는 `dongsan_history[term].subgroups` 스냅숏이 유일한 출처라, 롤오버 직후 전환 기간엔
  표가 비는 것이 맞다. 출석 줄은 `memberId`로, 없으면 **유일한** 이름으로만 붙는다.

## 동산 리더 링크 (`/dongsan/:token`)
- **시트가 없는 학기에 그 부서의 동산모임 출석을 적는 자리.** 로그인이 아니라 **링크가
  신원**이고, 링크 하나가 **부서 하나 · 학기 하나**를 가리킨다 (`config.dongsan_links` =
  `[{token,group,subgroup,term,createdAt}]`, `20260817`+`20260818`; 지금 내는 링크는 `subgroup`이
  빈 문자열인 부서 링크뿐이다). 대학부 하나, 청년부 하나 — 그 부서 담당자에게 건넨다. 화면은 그 부서를
  **동산별로 묶어** 그리고, 동산이 아직 없는 사람은 '동산 미지정' 블록에 모인다 (편성 전에도
  적을 수 있어야 하므로).
- **적는 자리는 표다** — 세로가 사람, 가로가 최근 8주일이고 칸마다 O/X 드롭다운이다. 주일을
  하나씩 골라 가며 적으면 밀린 주를 채우는 데 화면을 여러 번 오가야 하고 "요즘 어떤가"가 한눈에
  안 보인다. 이름 열은 왼쪽에 고정하고 나머지를 가로로 굴린다 (관리자 출석부의 `GridView`와 같은
  방식 — 폰에서 8주가 한 화면에 안 들어간다). 열마다 **합계**를 두는데, 아직 손대지 않은 주일도
  전부 X로 보이므로 그 열의 0이 "아직 안 적었다"를 알려 주는 유일한 단서이기 때문이다.
  - **동산마다 링크를 따로 내는 길은 두지 않았다**: 적는 사람이 부서 담당자 한 명이면 링크도
    하나여야 관리가 되고, 동산이 새로 서거나 이름이 바뀔 때마다 링크를 다시 내고 다시 나눠 줄
    일이 없다. 동산별로 내던 시절의 링크가 남아 있어도 `parseLinks`가 그대로 읽고
    (`subgroup`으로 좁혀진다) 동산 탭 아래쪽 목록에서 폐기할 수 있다 — 목록에서 감추면 거둘
    방법까지 사라지기 때문.
  - **`group`이 비어 있는 링크는 만들지 않는다** — 부 전체를 여는 열쇠라 범위를 짚지 못하고,
    그런 열쇠를 없앤 것이 이 링크가 생긴 이유다 (서버가 만들 때 막고 `parseLinks`가 읽을 때 또
    버린다). 그 링크로 보이는 것은 그 부서 사람들의 이름과 그들의 **동산모임 출석**뿐이다 —
    예배 출석도, 연락처도, 다른 부서도 이 문으로 나가지 않는다. 공용 비밀번호를
    없앤 이유(범위를 짚지 못하는 열쇠)를 링크에도 똑같이 적용한 것이라, 하나가 새면 새는 것은
    그 부서 하나이고 관리자는 그것만 폐기한다 (동산 탭의 `DongsanLinksSection`).
- **적히는 것은 `kind='dongsan'` + `source='link'`.** 시트에서 온 줄(`source='sheet'`)과 같은
  칸에 앉으므로 출석부의 동산모임 위첨자가 그대로 둘 다 보여준다. 화면에서 X를 고르면
  `source`가 있는 줄(link·sheet 둘 다)을 지우고, `source`가 비어 있는 앱 출석은 건드리지
  않는다. **같은 사람을 시트와 링크로 함께 적지 않는다** — 다음 동기화에서 시트가 자기 값을
  도로 넣는다.
- **적을 수 있는 날은 서버가 정한다** (`recentSundays`, 최근 8주일). 화면이 보낸 날짜도,
  사람 id도 그대로 믿지 않고 링크의 범위 안에 있는지 표에 다시 물어본다.
- **링크는 학기를 따라 저절로 나고 진다** (`dongsanLink.ts` `reconcileTermLinks`, `20260818`).
  규칙은 한 줄이다: **부서 링크는 "지금 학기 × 시트가 담당하지 않는 부서" 만큼 있고, 그 밖에는
  없다.** 학기가 시작하면 그 학기의 링크가 나 있고, 학기가 끝나면 걷힌다 — 사람이 매 학기 내고
  거두지 않는다. 살아남은 지난 학기 링크는 "작년 담당자가 아직 우리 부서 명단을 연다"는 뜻이라,
  그 판단을 관리자의 기억에 맡기지 않는 것이다 (공용 비밀번호를 없앤 이유를 시간 축에 적용한 것).
  - 도는 자리는 **학기 종료 롤오버와 같은 `/api/roster`** (`syncTermLinks`) + 동산 탭의 GET.
    바뀐 게 없으면 아무것도 쓰지 않으므로 매 요청에 불러도 된다. 학기 판정은
    `currentSeason(오늘, config.semester_*)` → `"2026-fall"`, 아카이브·동산 스냅숏이 쓰는 그 키다.
  - **시트가 붙어 있는 부서에는 나지 않는다** (`sheetCoveredGroups`; `group`이 빈 시트는 두 부서를
    다 덮는다 — 여름 합동 시트가 그렇다). 같은 동산을 시트와 링크로 함께 적으면 다음 동기화가
    링크로 적은 값을 덮어쓰기 때문. 예전의 "여름이면 자리 없음" 규칙이 이것으로 대체됐다 —
    이유가 계절이 아니라 시트였으므로. 가을 시트를 붙이면 그 부서 링크는 그때 걷힌다.
  - **학기 중에 폐기하면 그 자리에 새 주소가 곧바로 난다** (POST도 같은 규칙을 거쳐 저장한다).
    폐기의 목적은 새어 나간 주소를 죽이는 것이지 그 부서를 학기 도중에 닫는 것이 아니라, 버튼도
    '새 주소로 바꾸기'다. **`term`이 빈 링크는 규칙 바깥**이라 자동으로 걷히지 않는다 — 동산별로
    내던 시절의 것과 장년부의 셀 링크(학기가 없는 부라 `USES_SEMESTERS` 밖이다)가 그것이고,
    동산 탭 아래쪽 목록에서 사람이 폐기한다.
  - **주소에 학기·연도·부서가 적힌다**: `/dongsan/2026-fall-college-9f3c…` (청년부는 `young`).
    링크를 두 장 나눠 주는 사람이 주소만 보고 갈라야 하기 때문. 여는 것은 뒤의 무작위 96비트고
    이름표는 열쇠가 아니다. 한글을 주소에 실으면 복사할 때 퍼센트 인코딩으로 뭉개진다.
- 드롭다운은 **O/X 둘뿐**이다: 표에서 출석은 "줄이 있다/없다"라 "안 왔다"와 "아직 안 적었다"를
  구별하지 못한다 (시트 파서의 *빈칸≠결석* 규칙은 시트 쪽에서 그대로 살아 있다). 그 한계를
  합계 줄과 화면 아래 한 줄 안내로 메운다.

## Deploy / ops — IMPORTANT gotchas
- **PostgREST는 모든 응답을 1000줄에서 자른다 — 조용히** (프로젝트의 max-rows, Supabase
  기본값). 잘린 페이지는 온전한 페이지와 구별되지 않는다: 오류도, 표시도 없이 그냥 줄이 없다.
  `attendance_log`가 2026년 8월에 그 선을 넘자 `/api/roster`가 **주일을 통째로 잃기 시작했다** —
  8/16은 69줄 전부, 8/23은 82줄 중 79줄이 응답에 실리지 않아 **출석부와 통계에서 그 주일이 비었다**
  (오늘 탭만 멀쩡했던 것은 그 화면이 하루치를 날짜로 물어보기 때문이다). 그래서 **자라기를 멈추지
  않는 표(`attendance_log` · `audit_log`)를 통째로 읽는 자리는 전부 `page.ts` `selectAll()`을
  거친다** — 페이지로 나눠 묻고 덜 찬 페이지에서 멈춘다. 1000줄 미만인 표는 한 번만 묻고 끝나므로
  제일 자주 도는 길에 얹어도 왕복이 늘지 않는다. 새 경로에서 `.select("*")`를 그냥 쓰면 그 표가
  1000줄을 넘는 날 같은 증상이 다시 선다. **페이지를 나누는 질의에는 유일한 칸(`id`)을 마지막
  정렬 기준으로 덧붙인다**: `ts`는 한 번의 일괄 등록이 같은 값을 나눠 가져 절반 넘게 겹치는데,
  값이 같은 줄의 순서는 질의마다 달라도 되므로 그냥 OFFSET을 걸면 어떤 줄은 두 페이지에 다 나오고
  어떤 줄은 어느 페이지에도 안 나온다.
- **백업은 두 줄기**, 스키마 단위로 완전히 갈린다 (`PARTITION` 환경변수 / `backup.yml`의
  `partition` 입력 + matrix). `youth` → `pg_dump --schema=public` → `backups/`,
  `adult` → `pg_dump --schema=adult` → `backups/adult/`. **어느 파일에도 다른 부서의 사람은
  한 명도 없다.** 두 줄기가 같은 검증을 거친다 (일회용 DB에 마이그레이션 재생 → 덤프 적재 →
  행수 왕복 대조). 각 부서에서 데이터가 바뀔 때만 자기 줄기가 깨어나고 (그 스키마 config의
  `last_auto_backup_at` 청구권), 주간 크론은 입력을 실을 수 없으므로 matrix로 둘 다 돈다.
  복원도 스키마 단위다 — 그 스키마의 표를 전부 `TRUNCATE ... RESTART IDENTITY CASCADE` 하고
  백업을 흘려 넣으므로, 시퀀스를 손으로 밀 필요가 없고 다른 부서는 어느 쪽으로도 닿지 않는다.
  **재해복구는 이제 두 파일 다 필요하다** — `backups/`만으로는 장년부가 복구되지 않는다.
  - **검증은 이 저장소의 마이그레이션만 재생한다** — 그래서 프로덕션의 `public`/`adult`에
    저장소 밖에서 생긴 표·칸이 있으면 그 부의 백업이 검증 단계에서 깨진다 (2026-09-20:
    저장소에 파일이 없는 20260826~30이 만든 슬라이드 표들, `20260901`이 옮겨 적었다).
    프로덕션 스키마를 바꾸면 **저장소에도 파일이 있어야 한다.**
  - `backup_reader` 비밀번호를 대시보드에서 바꾸면 GitHub 시크릿
    `SUPABASE_BACKUP_DB_PASSWORD`도 **같이** 바꿔야 한다 — 안 그러면 두 줄기 다
    "Verify backup database login"에서 `password authentication failed`로 멈춘다.
- **Edge function deploys via CI**, not MCP: `mcp__Supabase__deploy_edge_function` and
  `get_edge_function` are **permission-denied** in this environment. `.github/workflows/deploy.yml`
  runs `supabase functions deploy` when the `SUPABASE_ACCESS_TOKEN` repo secret is set (it is).
  So **any `supabase/functions` change deploys on merge to `main`**. Current fn version: v14.
- **Pages deploy `needs` the edge-function job** (atomic cutover) → if the fn deploy **fails**,
  Pages is skipped and the site stays put. But a `changes` job first diffs
  `supabase/functions` over the push range, and the fn job only runs when it actually changed;
  a **skipped** fn job lets Pages through, because an unchanged function is the one the
  frontend was built against. Don't re-tighten this to `needs: success()` — three consecutive
  runner outages ("The job was not acquired by Runner of type hosted") once held back a
  frontend-only deploy that had no function work in it. `changes` failing still blocks Pages
  (unknown ⇒ unsafe). A `notify` job comments deploy-success on the PR.
- **Migrations: add a repo file in `supabase/migrations/` and merge** — since 2026-06-10 prod's
  `schema_migrations` was repaired to match the repo's date-prefix filenames 1:1, so the Supabase
  branching integration is functional again: merge to `main` auto-applies new migration files to
  prod, and PR preview branches replay the full set (keep files **idempotent + guarded**, and
  version prefixes **unique**, ordered after their dependencies — members table exists from
  `20260615`, email from `20260623`). If you must hot-apply via `mcp__Supabase__apply_migration`,
  it records an orphan full-timestamp version that re-breaks the `main` sync ("Remote migration
  versions not found") — afterwards DELETE that row from `supabase_migrations.schema_migrations`
  and add the repo file with the next free date prefix instead.
- **Vite `base: '/kccp-attendance/'`** (GitHub Project Pages subpath) + `BrowserRouter` basename +
  `dist/404.html` SPA fallback. Without the base, every asset 404s → blank page.
  **Vercel PR previews serve at the domain root, so they look broken — preview-only; Pages is prod.**
- Outbound network is allowlisted: `supabase.co` / `github.io` are blocked from this sandbox, so
  HTTP smoke tests of the live function/site fail with "Host not in allowlist". Verify via
  `mcp__Supabase__*` (DB/list_edge_functions) and the GitHub MCP instead.

## Perceived speed — where the waits live
- **A save must never wait on the roster refetch.** `refreshRoster(qc)` (lib/live.ts) is
  deliberately `void`, not awaitable: the mutation already returned, so the dialog closes on
  its own response and the refetch lands underneath. `refreshRosterSettled(qc)` is the
  awaitable twin, for the two callers that need it — the kiosk (holds an optimistic tile
  until the roster confirms) and the DB restore. Re-adding `await refreshRoster(...)`
  reintroduces a full members+log round trip on every save.
- **`/api/roster` is the app's hot path** (every tab reads it, `staleTime: 0`,
  `refetchInterval: 15s`). Its independent queries are batched: `resolveAdmin` ⟂ `getCfg`,
  then members ⟂ guests ⟂ the leader's 동산지기 lookup. The rollover *writes* stay after the
  401 so an unauthenticated request can't trigger a term rollover.
- **Reload** paints from the sessionStorage snapshot (`lib/queryPersist.ts`) before the first
  render; the refetch corrects it underneath.
- **Screen changes** are prefetched, not loaded on tap (`app/prefetch.ts`): route chunks on
  intent *and* on idle after first paint, Chart.js (203 kB) on idle once the panel is up.
  SheetJS (863 kB) is intent-only — the 내보내기 menu opening and hovering an 아카이브
  download — because it's the biggest dependency and exporting is deliberate.
- **Sign-in waits ≤2 s for GPS** (`GEO_LOGIN_WAIT_MS`), then goes without it; a cold
  high-accuracy fix used to hold the verifying screen for up to 9 s to enrich a log line.
  The server still records the IP city estimate, which the viewer labels 대략.
- `fx-*` durations in `index.css` are entrance timings between a tap and usable content —
  keep them short (fade .12s, pop .2s, rise .28s); they are not decoration.

## Git workflow
- Develop on the assigned `claude/...` branch. PRs created as **drafts**, **squash**-merged.
- The branch is deleted on each merge; recurring pattern to ship the next change cleanly:
  `git reset --hard origin/main` → re-apply/`cherry-pick` your commit → `git push --force`.
- Commit identity: `git config user.email noreply@anthropic.com && user.name Claude`. The
  squash-merge commits on `main` (committer `noreply@github.com`) are GitHub's, not yours — never
  rewrite them. Do not put the model id in commits/PRs/code.

## Status
- **새가족 교육 동산은 한 번 없앴다가 다른 모양으로 돌아왔다.** 없앤 것은 *이름 목록을 미리
  정해 두고 사람마다 한 명씩 붙이던* 방식이었다 — 교육용 이름 목록은 동산 탭에서만 정할 수
  있었고, 붙인 값이 나가는 곳은 새가족 카드 타일의 작은 줄 하나뿐이라 아무도 그 칸을 채우지
  않았다. 그때 지운 것은 그대로 지운 채다: 멤버 편집 창의 칸, 동산 탭의 이름 목록 편집기,
  `/api/admin/new-member-dongsan-names` 두 경로, `MemberEdit.newMemberDongsan`(멤버 수정
  COLS에서도 빠져 있다), `config.new_member_dongsan_names`(두 스키마 모두 읽는 코드가 없다 —
  `config.summer_mode`와 같은 처리로 컬럼만 남는다. 백업이 `pg_dump --data-only
  --column-inserts`라 컬럼을 지우면 그 이전 덤프의 INSERT가 전부 깨진다).
  **살아난 것은 `members.new_member_dongsan` 컬럼 하나**이고, 이제 그 칸을 채우는 것은 사람이
  아니라 **매주 새로 도는 무작위 배정**이다 (아래 '새가족 교육 동산 배정'). 동산이 두 벌이라
  헷갈릴 일도 그때와 다르다: 이 값은 교육 시간의 자리일 뿐이라 출석부·통계·엑셀·시트 연동
  어디에도 들어가지 않고, 새가족 교육 탭 밖으로 나가지 않는다.

**장년부 also runs on this system** (`kccpadults`): the same panel, scoped to its own 부 — 오늘 ·
출석부 · 멤버 · 통계 · 새가족 · 방문자 · 관리자 · 동산 · 설정 · 키오스크, all of it. **새가족 교육
is deliberately absent** there (it tracks 대학·청년부's two-week course). Its kiosk draws one 부서
block instead of two and drops the 부서만 보기 chips (nothing to choose between); its 새가족 카드
files everyone under 장년부 instead of guessing 대학부/청년부 from 소속; its 설정 탭 has no 여름
모드 row. **그 부서에서 동산은 "셀"이고,
셀 이름은 고정** — 학기가 끝나도 지워지지 않고 셀장·부셀장만 바뀐다. The panel header names the 부 on every screen, because that label is the only visible
difference between the two.

Full Phase 1–4 parity + production cutover complete. Shipped: branded landing, KCCP logo
(light/dark), 동산 admin tab (summer-combined names), bulk 동산 assign/unassign, clear-all
attendance with super-approval, analytics layout, logout→home (a **reload stays put**: the
route is the screen, and the admin panel's tab is remembered in `sessionStorage` via
`web/src/features/admin/adminTab.ts`; with nothing remembered — a fresh sign-in — the panel
opens on **오늘 on a Sunday and 멤버 every other day**, Eastern time, `defaultTab`), 출석부 archives (`features/admin/archive.ts` +
`ArchiveSection.tsx`: the sheet rolls over to the next 학기 — or the gap between two, shown
with the gap's own full Sunday set — the day a term ends, and every finished 학기/전환 기간,
학년도 and calendar year is downloadable as an Excel workbook built from the log at click
time, so clearing attendance clears the archives too). **출석부 탭은 표 하나만 그린다** — 시간순 '기록' 화면(`LogView`)과 표/기록 전환은 없앴다:
표가 이미 같은 사실을 담고 있고(누가 어느 주일에 왔나) 기록은 그것을 한 번 더 늘어놓을 뿐이라,
둘을 같이 두면 어느 쪽이 정본인지가 흐려진다. 한 줄 단위로 봐야 할 때는 내보내기의 엑셀(전체
기록 시트)이 그 자리를 대신한다. 장년부는 원래 표뿐이었으므로 `showsAttendanceLog`도 같이
없앴다.

**Status marks are the hiding rule**
(`web/src/lib/status.ts` is the single reader): a mark with **no end date** — 졸업, 타교회 정착,
한국 귀국, 이주 … — or any 귀국/이주/졸업 note takes the member **off the roster everywhere**.
The split happens once, in `useRoster`'s `splitRoster` (same place staff are split off), so
`data.members` never contains them and every tab — 출석부, 오늘, 멤버, 통계, 새가족, 새가족 교육,
방문자, 동산 pickers, 키오스크 — and every count is right without knowing the rule exists. They
come back as `data.hiddenMembers`, used in exactly two places: the 멤버 탭's collapsible
**숨긴 멤버** section (tap a card, clear the mark or give it an end date, and they return), and
`ArchiveSection`, which re-adds them on purpose so a finished 학기's Excel still holds everyone
who was actually there (`awayForRange` then decides per period). 키오스크 additionally hides a
current 방학, and — outside 여름학기 — offers a **부서만 보기** segmented control (전체/대학부/
청년부) chosen inside the kiosk, not a setting. See `docs/superpowers/`
(gitignored; force-added curated docs) for the parity inventory, cutover plan, and runbook.
