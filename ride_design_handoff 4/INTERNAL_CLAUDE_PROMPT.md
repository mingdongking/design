# 사내 Claude에 붙여넣을 프롬프트 (템플릿)

아래 내용을 사내 코드에 접근 가능한 Claude(사내 Claude Code 등)에 그대로 전달하세요.
`DESIGN_SPEC.md`, `MOTION_GUIDE.md`, 그리고 프로토타입 스크린샷을 함께 첨부합니다.

---

```
우리 사내 Android 앱(Kotlin, XML View 시스템)에 새 UI 디자인을 적용하려고 해.
외부에서 만든 디자인 스펙(DESIGN_SPEC.md)과 모션 가이드(MOTION_GUIDE.md), 스크린샷을 첨부했어.
프로토타입은 참고용이고, 우리 실제 코드 구조에 맞춰 구현해줘.

지켜야 할 원칙:
1. 기존 로직(ViewModel/Repository/네트워크/DI)은 최대한 건드리지 말고, UI 레이어(레이아웃/리소스/애니메이션)만 신규로 추가·수정해.
2. 지도는 우리가 이미 쓰는 지도 SDK(=여기에 실제 SDK 명시)를 그대로 사용하고, 그 위에 경로 Polyline / 정류장·로봇 Marker 를 얹어.
3. 디자인 토큰(colors.xml/dimens.xml/themes.xml)을 먼저 프로젝트에 반영하고, 화면 레이아웃이 이 토큰을 참조하게 해.
4. 문자열은 우리 strings.xml 컨벤션에 맞게 추출하고, id 는 우리 네이밍 규칙을 따라.

작업 순서:
(1) 첨부된 colors/dimens/themes.xml 를 우리 프로젝트 리소스에 머지 (충돌 시 우리 기존 값 우선 확인).
(2) 아래 화면부터 순서대로 구현:
    - 기본 메인홈 (서비스 카드 스와이프 + 실시간 위치 확인)
    - Ride 메인홈 (지도 + 출발/도착 선택 + 바텀시트 + 배차하기)
    - 운행 상태 4단계 (데리러 오는 중/대기/이동/완료)
(3) 각 화면을 기존 어느 Activity/Fragment 에 넣을지 먼저 제안하고, 우리 확인 후 진행.
(4) 바텀시트는 BottomSheetBehavior, 카드 스와이프는 ViewPager2, 모션은 Lottie(권장) 로.
    Lottie json 이 아직 없으면 임시로 AnimatedVectorDrawable(avd_wheel_spin.xml 참고) 또는 정적 벡터로 대체하고 TODO 표시.
(5) 구현 후 각 화면 스크린샷/프리뷰로 스펙과 대조.

먼저 우리 프로젝트의 화면 구조(관련 Activity/Fragment/네비게이션)를 스캔해서,
어디에 어떻게 붙이는 게 좋을지 계획부터 제안해줘. 바로 코드 작성하지 말고 계획 먼저.
```

---

## 첨부 체크리스트
- [ ] `DESIGN_SPEC.md`
- [ ] `MOTION_GUIDE.md`
- [ ] `res/values/colors.xml`, `dimens.xml`, `themes.xml`
- [ ] `res/drawable/*` (bg_field, bg_card_*, bg_sheet, bg_grabber, dot_*, bg_clear_circle, avd_wheel_spin)
- [ ] `res/layout/activity_base_home.xml`, `item_service_card.xml`, `activity_ride_home.xml`
- [ ] 프로토타입 스크린샷 (기본홈 / Ride홈 / 운행상태 4단계)
- [ ] 우리가 쓰는 지도 SDK 이름과 버전
- [ ] 필요한 아이콘(핀/설정/홈/로봇/스왑/검색 등)은 Android Studio Vector Asset(Material Symbols)으로 추가
```
