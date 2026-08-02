# 프로토타입 (실제 동작 HTML)

외부(claude.ai)에서 만든 5개 화면의 **실제 인터랙티브 프로토타입**입니다.
브라우저로 열면 그대로 동작하고, 코드를 열어보면 마크업/CSS/SVG/애니메이션을 확인할 수 있어요.
사내 Claude가 이 파일을 **참고(보고 + 코드 읽고)** 해서 안드로이드로 1:1에 가깝게 옮기면 됩니다.

- 1_base_main_home.html — 기본 메인홈(서비스 카드 스와이프 + 로봇 모션)
- 2_ride_main_home.html — Ride 메인홈(출발/도착 선택 + 바텀시트 + 배차)
- 3_ride_status_flow.html — Ride 운행 상태 4단계(상단 버튼으로 전환)
- 4_live_location.html — 실시간 위치 확인(서비스 필터/내 로봇)
- 5_settings_server.html — 서버(라인) 설정

## 주의
- 이 HTML은 **디자인/동작 참고용**입니다. 실제 앱은 이 톤을 Kotlin/XML로 재현합니다(DESIGN_SPEC / ANDROID_SAMSUNG_NOTES 참조).
- 아이콘은 Tabler Icons CDN, 폰트는 시스템 폰트로 대체되어 있어 실제 앱(Pretendard)과 미세하게 다를 수 있어요.
- `sendPrompt()` 는 프로토타입용 스텁(콘솔 로그)입니다.
