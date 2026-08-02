# 로봇 서비스 앱 — 디자인 핸드오프 패키지

외부(claude.ai)에서 만든 UI 디자인을 사내 Android 앱(Kotlin/XML)에 얹기 위한 자료 모음입니다.

## 이렇게 쓰세요
1. `DESIGN_SPEC.md` — 전체 설계도(토큰·화면·인터랙션). 먼저 읽기.
2. `ANDROID_SAMSUNG_NOTES.md` — iOS 톤을 삼성 One UI에서 그대로 내는 구현 규칙(Pretendard 폰트, 블러, 인셋 등).
3. `MOTION_GUIDE.md` — 로봇 애니메이션 등 모션 구현법.
4. `res/` — 바로 프로젝트에 넣을 수 있는 리소스/레이아웃 스캐폴딩.
5. `INTERNAL_CLAUDE_PROMPT.md` — 사내 Claude에 붙여넣을 지시문 + 첨부 체크리스트.

## 폴더 구조
```
ride_design_handoff/
├─ README.md
├─ DESIGN_SPEC.md
├─ ANDROID_SAMSUNG_NOTES.md
├─ MOTION_GUIDE.md
├─ INTERNAL_CLAUDE_PROMPT.md
└─ res/
   ├─ values/   colors.xml · dimens.xml · themes.xml
   ├─ drawable/ bg_field · bg_card_delivery · bg_card_ride · bg_sheet · bg_grabber
   │            · dot_green · dot_blue · bg_clear_circle · avd_wheel_spin
   └─ layout/   activity_base_home.xml · item_service_card.xml · activity_ride_home.xml
```

## 핵심 원칙
- **UI 레이어만 신규 작성** → 기존 로직/반출 이슈와 무관.
- **지도는 실제 SDK** 사용, SVG는 참고용 도식.
- 외부 Claude = 설계도·자재 / 사내 Claude = 실제 코드에 통합. 역할 분담.

## 아직 안 만든 화면
- 초기 서버 선택 화면 (스케치 주시면 동일 톤으로 추가)
- Delivery-Tool 메인홈 (Ride 패턴 재사용)

## 참고: 아이콘
레이아웃이 참조하는 `ic_*` 벡터(핀/설정/홈/검색/로봇/스왑/닫기/체브론 등)는
Android Studio → Vector Asset → Material Symbols 로 동일 이름으로 추가하면 됩니다.

## 화면별 별도 설계
- `SCREEN_live_location.md` + `res/layout/activity_live_location.xml` — 실시간 위치 확인
- `SCREEN_settings_server.md` + `res/layout/activity_settings_server.xml` — 서버(라인) 설정

## 실제 동작 프로토타입 (신규)
- `prototype/` — 5개 화면의 standalone HTML. 브라우저로 열어 동작 확인 + 코드 참고로 활용.
