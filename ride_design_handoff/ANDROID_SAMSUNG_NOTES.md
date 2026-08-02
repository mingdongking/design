# iOS 톤 → 안드로이드(삼성 One UI) 구현 노트

목표: **디자인 톤은 iOS 유지**, 실제 구현은 **안드로이드 / 삼성 One UI**에서 자연스럽게 얹히도록.
비주얼은 바꾸지 않고, 톤을 깨지 않기 위한 "구현 규칙"만 정리한 문서입니다.

---

## 1. 폰트 — Pretendard (가장 중요)

SF Pro는 애플 전용이라 사용 불가. **Pretendard**는 Apple SD Gothic Neo/SF에 거의 동일하게 설계된 무료 한글 폰트로,
"안드로이드에서 iOS 룩"을 낼 때 사실상 표준입니다. 이걸 **앱에 번들**하면 삼성폰 포함 모든 기기에서 동일하게 렌더링됩니다.

### 적용
1. `Pretendard-Regular.ttf`, `Pretendard-Medium.ttf`, `Pretendard-SemiBold.ttf`, `Pretendard-Bold.ttf`를 `res/font/`에 추가.
   (라이선스: SIL OFL — 상용 앱 번들 가능)
2. `res/font/pretendard.xml` (font family):
```xml
<?xml version="1.0" encoding="utf-8"?>
<font-family xmlns:app="http://schemas.android.com/apk/res-auto">
    <font app:fontStyle="normal" app:fontWeight="400" app:font="@font/pretendard_regular" />
    <font app:fontStyle="normal" app:fontWeight="500" app:font="@font/pretendard_medium" />
    <font app:fontStyle="normal" app:fontWeight="600" app:font="@font/pretendard_semibold" />
    <font app:fontStyle="normal" app:fontWeight="700" app:font="@font/pretendard_bold" />
</font-family>
```
3. 테마에 기본 폰트로 지정 (앱 전역):
```xml
<style name="Theme.RobotApp" parent="Theme.Material3.Light.NoActionBar">
    <item name="fontFamily">@font/pretendard</item>
    <item name="android:fontFamily">@font/pretendard</item>
</style>
```
> One UI 기본 폰트로 두면 살짝 안드로이드스러워집니다. Pretendard 하나로 iOS 톤이 유지돼요.

---

## 2. 크기 단위 — 글자 sp / 레이아웃 dp

- 목업의 px 숫자는 **sp/dp로 거의 1:1** 매핑(예: 22px 타이틀 → 22sp).
- 글자는 반드시 **sp** (삼성 "글자 크게" 설정 대응). `dimens.xml`에 이미 sp로 잡혀 있음.
- 아주 큰 글자 배율에서 레이아웃이 깨지지 않게, 라인 수/ellipsize 확인.

---

## 3. 글래스(블러) — RenderEffect (Android 12+, One UI 4+)

삼성 플래그십은 잘 돌아감. 지도 위 컨트롤/헤더 버튼 유리 효과 재현.

```kotlin
// API 31+ : 뷰 뒤 배경을 블러 (glassmorphism)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
    val blur = RenderEffect.createBlurEffect(28f, 28f, Shader.TileMode.CLAMP)
    glassView.setRenderEffect(blur)
}
// 반투명 배경 + 얇은 테두리 + 인셋 하이라이트는 배경 drawable 로 별도 처리
```
- 실제로는 "뒤 콘텐츠를 블러한 레이어" + 그 위 반투명 흰색(0.6~0.72) + 1px 밝은 테두리 조합.
- **폴백(API < 31 / 저사양)**: 블러 없이 반투명 흰색(`#B8FFFFFF`) + 테두리로. 톤은 유지됨.
- 유리 효과는 **컬러/지도 위에 뜨는 컨트롤에만** 쓰고, 흰 배경 위(헤더/하단)는 불투명도를 높여 또렷하게.

---

## 4. 그림자 — iOS 소프트 섀도우 → elevation

- 카드/시트/컨트롤: `elevation` + `outlineProvider`(둥근 모서리 따라 그림자). 또는 커스텀 섀도우 drawable.
- iOS의 은은한 확산 섀도우 느낌: elevation 값 낮게(2~10dp) + 배경 라운드 일치.

---

## 5. 엣지 투 엣지 + 인셋 (삼성 펀치홀/제스처 네비)

```kotlin
WindowCompat.setDecorFitsSystemWindows(window, false)
ViewCompat.setOnApplyWindowInsetsListener(root) { v, insets ->
    val bars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    v.updatePadding(top = bars.top, bottom = bars.bottom) // 상단 카메라/하단 제스처 영역 회피
    insets
}
```
- 헤더는 상단 인셋만큼 패딩, 하단 시트/버튼은 하단 제스처 영역 위로.
- 상태바 아이콘 색: 밝은 배경이므로 다크 아이콘(`isAppearanceLightStatusBars = true`).

---

## 6. 터치 피드백 / 리플

- 안드로이드 기본 리플은 유지하되 **은은하게**(iOS 톤). 버튼에 `?attr/selectableItemBackground` 대신 옅은 커스텀 리플 색.
- iOS식 "누르면 살짝 축소(scale 0.97)" 피드백을 더하면 톤이 더 살아요(터치 다운/업에 스케일 애니메이션).

---

## 7. 네비게이션 / 뒤로가기

- 삼성 제스처 뒤로가기와 화면 내 뒤로가기 버튼 공존. `OnBackPressedDispatcher`로 일관 처리.
- 화면 전환은 Material Motion(Container Transform / Shared axis)로 — iOS의 연속적인 전환감과 잘 어울림.

---

## 8. 체크리스트 (톤 유지용)

- [ ] Pretendard 번들 + 테마 기본 폰트 지정
- [ ] 모든 텍스트 sp, 레이아웃 dp
- [ ] 글래스는 컬러/지도 위 컨트롤에만, RenderEffect + 폴백
- [ ] elevation 기반 소프트 섀도우
- [ ] 엣지 투 엣지 + WindowInsets 처리(상단 카메라/하단 제스처)
- [ ] 상태바 다크 아이콘
- [ ] 터치 타깃 48dp, 리플 은은하게 + press scale
- [ ] 화면 전환 Material Motion
