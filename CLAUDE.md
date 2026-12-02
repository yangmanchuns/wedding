# 모바일 청첩장 프로젝트 — 작업 가이드 (양병민 ♥ 김보원)

> 이 파일은 클로드 코드가 자동으로 읽는 프로젝트 컨텍스트입니다. 다른 PC에서 이 저장소를 클론해 이어서 작업할 때 이 문서를 기준으로 진행하세요.

## 1. 개요
- **무엇**: 양병민 ♥ 김보원 모바일 청첩장 (1인용 정적 웹사이트)
- **예식**: 2026. 12. 19.(토) 오후 12:30 · 로얄파크컨벤션(서울 용산구 이태원로 29, 전쟁기념관 내)
- **컨셉**: iOS **잠금화면 → (위로 스와이프) → 홈화면(앱 아이콘) → 각 앱 페이지** 구조
- **핵심 파일**: `index.html` 하나에 HTML+CSS+JS 전부 인라인 (프레임워크/빌드 없음)

## 2. 호스팅 & 배포
- **Cloudflare Pages**로 호스팅. 공개 URL: `https://bowon-byeongmin.pages.dev/` (2026-09 GitHub Pages에서 이전)
- 소스는 여전히 GitHub `yangmanchuns/wedding` 저장소. 이 폴더가 그 저장소의 루트.
- 배포 = **커밋 후 push** → Cloudflare Pages가 main 브랜치를 보고 자동 빌드(~1분). 캐시 때문에 옛 버전 보이면 **시크릿창/하드 새로고침**.
- 커밋은 자유롭게, **push는 보통 사용자(양병민)가 직접** 한다.

## 3. 파일 구조
- `index.html` — 전체 사이트 (수정 대부분 여기)
- `manifest.webmanifest` — PWA(홈 화면 추가 시 전체화면). index.html head 에서 link. 아이콘 `images/icon-192/512/maskable-512.png`, `apple-touch-icon.png`(남색 배경 하트). 설치 버튼은 두지 않음 — 브라우저의 "홈 화면에 추가/앱 설치"로만 설치. 크롬 자동 설치 안내(미니 인포바)는 `beforeinstallprompt` preventDefault 로 막음.
- `supabase_setup.sql` — Supabase 테이블/정책/스토리지 생성 SQL
- `images/` — 사진 (main, gallery-01~23, venue-1~4, story-*, app-icon 등). 장당 200~470KB로 리사이즈됨. 전체 ~8MB.
- `music/bgm.mp3` — 배경음악
- `backup/` — 사용자 백업본(`index_pinter.html`, `index_origin.html` 등). git 추적 대상 아님.

## 4. 화면 구조 (index.html 내부)
- `#lock` 잠금화면: 배경 사진 + 시계(12:30) + 날짜 + "위로 쓸어올려 열기". 스와이프업/탭 → `unlock()`
- `#home` 홈: 배경 + **앱 아이콘 8개** + 하단 독(음악/카톡공유/링크복사)
- 앱 오버레이(각각 `.app`, 아래에서 위로 슬라이드, 우상단 ✕):
  - `app-story` 우리 이야기 (초대글·부모님·연락처·어린시절·달력·카운트다운·마무리) — **텍스트는 사용자가 다듬는 중**
  - `app-location` 오시는 길 (카카오맵·주소·교통·예식장 안내 카드)
  - `app-gallery` 갤러리 (메이슨리 2열, 잘림 없음, 전체표시, 라이트박스)
  - `app-rsvp` 참석 여부 (입력 폼 → `rsvp_submissions` insert)
  - `app-gift` 축의금 (계좌 아코디언)
  - `app-dress` 드레스 코드
  - `app-guestbook` 방명록 (Supabase 실시간)
  - `app-upload` 사진 올리기 (하객 업로드; 2026-12-02 날짜 제한 해제 — 언제든 업로드 가능)
- **비밀 공간** `app-secret`: 홈 아이콘 없음. 홈의 `♥`를 **7번 클릭 → 비밀번호 → 탭2개(하객 사진 / 참석여부 데이터)**. 하객 사진 탭에 **전체 다운로드(ZIP)** — JSZip 을 클릭 시 CDN 에서 불러와 원본을 STORE 로 묶음. 비번은 **코드에 없음** — Supabase `get_rsvp(pw)` RPC가 서버에서 해시 검증.

## 5. 외부 서비스
- **Supabase** (DB+Storage+Realtime): URL/anon key는 `index.html` 상단 `SUPABASE_URL`/`SUPABASE_ANON_KEY`에 있음. anon key는 원래 공개용(보안은 RLS로).
  - 테이블: `guestbook_messages`, `rsvp_submissions`, `photos` / 스토리지 버킷 `wedding-photos`
  - 정책: 방명록 read+write, photos read+write는 anon 허용. **RSVP는 insert만** — 읽기는 `get_rsvp(pw)` RPC(security definer)로만. `private_config` 테이블에 bcrypt 해시 보관.
  - **새 환경/정책 변경 시 `supabase_setup.sql`을 Supabase → SQL Editor에서 실행**. (로컬 파일 수정만으론 실제 DB에 반영 안 됨!)
- **Kakao**: JS 키 `index.html`의 `KAKAO_JS_KEY`. 카카오 공유 + 지도(로얄파크컨벤션 좌표 37.5367693, 126.9755383 고정). Web 플랫폼 도메인에 `https://bowon-byeongmin.pages.dev` 가 등록돼 있어야 공유 작동.

## 6. 편집 규칙 (중요)
- **한글 인코딩**: `Edit` 도구로 한글 포함 라인을 수정하면 깨질 수 있음. **Node `fs`로 utf8 읽고/쓰는 패치 스크립트 방식**을 쓸 것.
  - 패턴: 스크래치패드에 `patch_*.js` 작성 → `fs.readFileSync(f,'utf8')` → `s.split(old).join(new)` → `fs.writeFileSync(f,s,'utf8')`.
- **JS 문법 검사**: 수정 후 `<script>` 블록만 뽑아 `node --check`로 확인 (regex `/<script>([\s\S]*)<\/script>\s*<\/body>/`).
- **인라인 onclick 문자열 안에서 `<script>` 전체 split 금지** (head의 src 스크립트까지 오염됨). 본문 마지막 스크립트만 노려서 `/<\/script>(\s*<\/body>)/` 사용.
- **커밋 메시지**: 무엇을 왜 바꿨는지 한국어로 구체적으로.
- 화면은 480px 프레임 중앙정렬, 색상: 아이보리+프레시그린(`--lime:#6f9f4f`), 폰트 Noto Sans KR + Gowun Batang.

## 7. 남은 작업(TODO) — 상황에 따라 갱신
- [ ] 우리 이야기(app-story) 텍스트·일상 사진 — 사용자가 정리해 전달 예정 (사진 주면 jimp으로 리사이즈 후 `images/`에)
- [ ] 신부 어린시절 실제 사진 + 부모님 손글씨 교체 (현재 임시)
- [ ] 신부측 연락처(김점식/신연정) 전화번호
- [x] 계좌번호: 6개 전부 입력 완료 (신랑/신랑부·모 농협, 신부 국민, 신부부 신한, 신부모 국민)
- [x] 전세버스: 12/19 08:00 새소망교회(전주시 덕진구 백석로 50) 출발 — 안내 카드 맨 앞
- [x] 비밀 기능 서버측 보호(RPC) — `get_rsvp(pw)` 로 이전 완료. 비번은 Supabase `private_config` 에 bcrypt 해시로만 존재.
- [ ] (선택) 하객 사진도 비공개화 — 지금은 버킷이 public + `photos_select using(true)` 라 사진 탭은 사실상 공개

## 8. 참고
- 정적 사이트라 소스/이미지는 F12로 다 보임(숨김 불가). RSVP 데이터는 그래서 RPC 뒤로 옮김(`supabase_setup.sql` 하단 참고).
- 백업본은 `backup/`에. 마음에 안 들면 거기서 복원.

## 9. 현재 이슈 / 이어서 할 것 (2026-09-24 기준)
- GitHub Pages 배포 실패 문제는 **Cloudflare Pages로 이전하며 해소**됨.
- 하객 사진 업로드: 2026-12-02 날짜 제한 해제(`uploadGate()` 는 항상 true).
- 갤러리: gallery-01~23 총 23장 (`GALLERY_SKIP` 비어 있음).
- RSVP 조회: Supabase rsvp_select 정책 실행 완료(작동 확인됨).
- 비밀 공간 비밀번호 입력: type=tel + text-security 로 숫자패드+마스킹 처리 완료.
- **미확정**: 신부측 부모님 계좌 2개, 드론 영상 섹션 존치 여부(`#filmSection` display:none).
