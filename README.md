# 허진영 포트폴리오 (Vol.3)

AI 도구(Claude, Gemini, ChatGPT Codex)를 활용해 기획부터 설계, 구현, 스토어·웹 배포까지 1인으로 진행한 프로젝트를 모은 개인 포트폴리오입니다.

- 사이트: https://herjy6372.github.io/portfolio/
- 개발 블로그: https://herjy6372.github.io/blog/ (프로젝트별 문제 해결 기록, 한국어·영어)
- 메인: `index.html` · 소개 서브페이지: `herjy6372_v3_0_sub.html`

## 수록 프로젝트

| 프로젝트 | 유형 | 주요 기술 | 상태 / 링크 |
|---|---|---|---|
| 나의 할 일 | Flutter 앱 (v1.7.1, 1.7.2 검토 중) | Firebase Auth·Firestore, fl_chart, home_widget·WidgetKit 위젯, flutter_quill 메모 서식, AdMob 배너·보상형 광고·UMP/ATT 동의, CustomPainter 응원단 애니메이션, R8 난독화 | [코드](https://github.com/herjy6372/mytodo) · [Google Play 정식 출시](https://play.google.com/store/apps/details?id=com.terablack.mytodo) |
| 성경&찬양 | Flutter 앱 (v1.6.5) | pdfx, CustomPainter 필기, MethodChannel(Android SAF·iOS 문서 선택기), Isolate, 성경 역본 비교 보기, zip 파일 백업/복원(archive), Firestore 보안 규칙(필드·형식 제한), 에셋 최적화(악보 흑백 재인코딩 −24MB), Dart 난독화, Google 재인증 계정 삭제 | [코드](https://github.com/herjy6372/churchpraise-app) · [스토어 이미지](https://github.com/herjy6372/churchpraise-app/tree/main/docs/play-store) · Google Play 비공개 테스트 (교회 홈페이지에서 테스터 모집) |
| 김천침례교회 | 웹사이트 | HTML/CSS/JS, Firebase Auth·Firestore 보안 규칙(승인 회원 전용 게시판, 에뮬레이터 테스트), 이미지 최적화(앨범 WebP 썸네일 −87%), SRI, GitHub Pages | 개인정보 보호로 비공개 · 성경&찬양 앱 테스터 모집 페이지 운영 |
| 나의 레시피 | Flutter 앱 | Riverpod, Dio, Hive, TheMealDB | [코드](https://github.com/herjy6372/myrecipe) · Google Play 비공개 테스트 |
| 두근두근 카드 뒤집기 | 웹 미니게임 | Vanilla JS, Firestore 실시간 순위 | [플레이](https://herjy6372.github.io/cardflipmatch/) · [코드](https://github.com/herjy6372/cardflipmatch) |
| 루티니 | Flutter 앱 | Health Connect·HealthKit 연동(걸음 수·운동 거리·체중), 권한 팝업 없는 자동 동기화, 홈 화면 위젯, Hive, Firestore | [코드](https://github.com/herjy6372/routiny) · Google Play 비공개 테스트 |
| 한국 랜덤여행 | Flutter 앱 | CustomPainter·GeoJSON 지도, Provider, Hive, Firebase Auth·Firestore | [코드](https://github.com/herjy6372/randomtravel) · Google Play 비공개 테스트 |
| TeraBlack 스쿨 오피스 | 웹앱 · AI 에이전트 | TypeScript, React 19, Canvas 게임 엔진, Hono, Claude API(스트리밍·도구 사용), GitHub PR 연동, Neon Postgres, Google 로그인, Vitest·Playwright, Render | [체험](https://terablack-school-office.onrender.com) (구글 로그인 필요) · 코드 비공개 |
| 언제 와요? (가족 보드) | 웹앱 · PWA | Vanilla JS, Firestore 실시간 동기화, Firebase Auth 구글 로그인, Security Rules(가족 계정만·내보내기), 홈 화면 추가 안내·움직이는 그림(1.3.0), 가족 호칭·기타(1.4.0), 공유하기 두 가지(1.5.0), 에뮬레이터 규칙 테스트·Playwright, Firebase Hosting(GitHub Actions 자동 배포) | [체험](https://family-board-f3dfe.web.app) (구글 로그인) · 코드 비공개 |

## 출시 상태 배지 (`status.json`)

포트폴리오 카드와 블로그 프로젝트 페이지의 상태 배지는 모두 이 저장소의 `status.json` **하나**를 읽어 그립니다.

| 값 | 배지 | 뜻 |
|---|---|---|
| `released` | 🟢 출시됨 | 배포되어 누구나 사용할 수 있음 |
| `beta` | 🔵 베타 | 비공개 테스트 중, 곧 출시 |
| `private` | 🔴 비공개 베타 | 내부에서 만드는 중, 아직 출시 전 |

플랫폼은 `android`, `ios`, `mobile`(Android · iOS · iPadOS를 배지 하나로), `web` 중에서 고르며, 적은 순서대로 배지가 나옵니다. 예를 들어 나의 할 일이 Play 스토어에 정식 출시됐을 때처럼 `"mytodo": { "android": "released", "ios": "private" }`로 한 단어만 바꿔 `main`에 반영하면, 1~2분 뒤 포트폴리오와 블로그에 함께 보입니다. 파일을 읽지 못하면 카드에 원래 있던 상태 글자가 그대로 보입니다.

## 구조

```
index.html                  메인 (About · Skills · Portfolio · Contact, 작업과정 모달 포함)
herjy6372_v3_0_sub.html     소개 서브페이지
assets/img/                 사진·미리보기 이미지
assets/cardflipmatch.png    카드 게임 미리보기
```

## 스토어 이미지

Google Play 스토어 등록정보에 올린 이미지(앱 아이콘, 그래픽 이미지, 휴대전화·태블릿 스크린샷)는 이 사이트가 아니라 각 앱 저장소에 보관합니다.

| 프로젝트 | 위치 |
|---|---|
| 성경&찬양 | [churchpraise-app/docs/play-store](https://github.com/herjy6372/churchpraise-app/tree/main/docs/play-store) — `graphics/`(아이콘 512×512, 그래픽 1024×500), `phone/`(1080×1920 6장), `tablet/`(1920×1080 6장, v1.5.0에서 교체·v1.6.5까지 그대로 사용, 2026 크리스마스 시즌에는 스토어 아이콘을 `docs/icons/store_icon_512_christmas.png`로 교체) |

이 사이트의 성경&찬양 미리보기 이미지(`assets/img/pf-praise-compare-20261122.jpg`, `assets/img/praise-*-20261115.jpg`, `assets/img/praise-compare*-20261122.jpg`, `assets/img/praise-file-backup-20261128.jpg`)는 성경 비교 보기(휴대폰·태블릿 가로)·형광펜·색상 권 선택·여러 절 선택·2027 읽기표가 들어간 최신 화면이고, 앱 저장소의 `docs/screenshots/`와 같은 화면입니다. (스토어 이미지는 v1.5.0 기준) 이미지를 바꿀 때는 브라우저 캐시 때문에 예전 이미지가 보이지 않도록 파일 이름의 날짜를 바꿔 새 이름으로 올립니다.

김천침례교회 미리보기 이미지(`assets/img/pf-church-20261122.jpg`)는 2026년 표어와 성경&찬양 앱 비공개 테스트 배너가 보이는 메인 화면입니다. 교회 홈페이지의 앱 테스트 신청 페이지에는 성경&찬양의 비교 보기·파일로 백업 화면 스크린샷이 나란히 들어가며, 이 이미지는 교회 홈페이지 저장소의 `images/app/`에 보관합니다.

빌드 과정 없는 정적 사이트이며, 로컬에서는 `python3 -m http.server`로 확인할 수 있습니다.

© 2026 Heo Jinyoung. 개인 포트폴리오용으로 제작되었습니다.
