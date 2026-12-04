# trip-planner · 여행 계획

여러 여행의 일정·예약·지출·체크리스트를 한 곳에서 관리하는 개인용 여행 플래너(PWA).

- 배포 주소: https://yulonmusk-777.github.io/trip-planner/
- `index.html` 단일 파일 앱 (HTML + CSS + JS 인라인)
- 입장 비밀번호 잠금: 비밀번호는 SHA-256 해시로만 비교하며 저장소에 평문이 없습니다. 잠금 해제 상태는 기기 `localStorage`(`nayul_trip_unlocked_v1`)에 남습니다.
- 검색 노출 방지: `<meta name="robots" content="noindex, nofollow" />`
- 데이터: `localStorage` `nayul_trip_planner_v1`(여행 데이터), `nayul_trip_cloud_cred_v1`(Supabase 동기화 계정)
- PWA: `manifest.webmanifest`(`id`·`start_url`·`scope` = `/trip-planner/`), `sw.js`(오프라인 캐시, `VERSION` v1.3.0)

## 배포 방법

`main`과 `gh-pages` 브랜치 모두 같은 내용을 두고, GitHub Pages는 `gh-pages` 브랜치 루트에서 서비스합니다.
`index.html`을 고친 뒤 두 브랜치에 푸시하고 Pages 빌드가 `built`가 되는지 확인합니다.
