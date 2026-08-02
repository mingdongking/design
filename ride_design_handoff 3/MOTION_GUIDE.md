# 모션그래픽 구현 가이드

서비스 카드의 로봇 애니메이션과 화면 내 미세 모션을 Android로 구현하는 방법입니다.

---

## 결론(권장 순서)

1. **Lottie (1순위)** — 서비스 카드 로봇 애니메이션처럼 여러 요소가 동시에 움직이는 복합 모션.
2. **AnimatedVectorDrawable (AVD)** — 바퀴 회전, LED 점멸 같은 단순 반복 모션.
3. **속성 애니메이션(ObjectAnimator) + 뷰** — 하단 시트 이동, 전조등 알파 펄스 등.
4. **지도 오버레이** — 경로 화살표 흐름, 핀 드롭은 지도 SDK 마커/폴리라인 + 애니메이션.

---

## 1. 프로토타입에 들어간 모션 목록 (재현 대상)

| 이름 | 설명 | Android 구현 |
|---|---|---|
| patrol | Delivery AGV가 좌우로 순찰하듯 이동 | Lottie / `translationX` ObjectAnimator (reverse, infinite) |
| wheel spin | 바퀴 림 고정 + 스포크 회전 | AVD(`avd_wheel_spin.xml`) 또는 Lottie |
| road flow | 바닥 점선이 흐르며 이동감 | Lottie / 반복 `translationX` 되는 점선 뷰 |
| sway | 국소배기 흡입 암 흔들림 | Lottie / `rotation` ObjectAnimator (±5°) |
| suck | 후드로 미세입자 빨려 들어감 | Lottie / 입자 뷰 `translationY`+alpha 반복 |
| blink | 상태 LED 점멸 | AVD / alpha ObjectAnimator |
| glow | 전조등 은은한 밝기 펄스 | alpha ObjectAnimator (0.45↔1) |
| bob | Ride 차체 위아래 바운스 | `translationY` ObjectAnimator (±5dp) |

---

## 2. Lottie 사용법 (권장)

### 2.1 제작
- 디자이너가 After Effects + Bodymovin, 또는 [LottieFiles](https://lottiefiles.com) 에디터로 제작해 `.json` 산출.
- 이 프로토타입의 SVG 형상(로봇 라인아트)을 기준으로 동일 구도로 다시 그려 애니메이션.
- 색: 흰색 라인아트 유지(카드 그라데이션 배경 위). 아트보드 비율 240×210 참고.

### 2.2 적용
```gradle
// build.gradle (app)
implementation "com.airbnb.android:lottie:6.4.0"
```
```xml
<com.airbnb.lottie.LottieAnimationView
    android:id="@+id/cardMotion"
    android:layout_width="match_parent"
    android:layout_height="220dp"
    app:lottie_rawRes="@raw/motion_ride"
    app:lottie_autoPlay="true"
    app:lottie_loop="true" />
```
- 파일: `res/raw/motion_ride.json`, `res/raw/motion_delivery.json`
- 성능: 카드가 화면에서 벗어나면 `pauseAnimation()`, 보이면 `resumeAnimation()` (ViewPager2 page change 콜백).

---

## 3. AVD 예시 — 바퀴 회전

`res/drawable/avd_wheel_spin.xml` 참고(패키지에 포함). 사용:
```xml
<ImageView
    android:layout_width="48dp"
    android:layout_height="48dp"
    android:src="@drawable/avd_wheel_spin" />
```
```kotlin
(imageView.drawable as? AnimatedVectorDrawable)?.start()
// 무한 반복은 API 25+ 에서 repeatCount="infinite" 로 동작. 하위 호환은
// androidx.vectordrawable:AnimatedVectorDrawableCompat + 재시작 콜백 사용.
```

---

## 4. 코드 애니메이션 예시 (Kotlin) — 차체 bob / 전조등 glow

```kotlin
// 차체 위아래 바운스
ObjectAnimator.ofFloat(vehicleView, View.TRANSLATION_Y, 0f, -dp(5), 0f).apply {
    duration = 2600
    repeatCount = ObjectAnimator.INFINITE
    interpolator = AccelerateDecelerateInterpolator()
    start()
}

// 전조등 밝기 펄스
ObjectAnimator.ofFloat(headlightView, View.ALPHA, 0.45f, 1f, 0.45f).apply {
    duration = 1900
    repeatCount = ObjectAnimator.INFINITE
    start()
}
```

---

## 5. 하단 시트 + 컨트롤 동기 이동

`BottomSheetBehavior`에 콜백을 달아 시트 상단(top)에 맞춰 지도 컨트롤을 따라 올리면,
프로토타입과 동일하게 "중앙정렬/로봇 버튼이 시트 위에 붙어 함께 이동"이 재현됩니다.

```kotlin
val behavior = BottomSheetBehavior.from(bottomSheet)
behavior.addBottomSheetCallback(object : BottomSheetBehavior.BottomSheetCallback() {
    override fun onStateChanged(sheet: View, newState: Int) {}
    override fun onSlide(sheet: View, offset: Float) {
        // 시트 top 위 12dp 지점에 컨트롤을 고정
        mapControls.y = sheet.top - mapControls.height - dp(12)
    }
})
```

---

## 6. 지도 경로/마커

- 경로: 지도 SDK Polyline. 그라데이션(그린→블루)은 SDK가 지원하면 사용, 아니면 단색 블루(#007AFF) 또는 구간 분할.
- 진행방향 화살표: SDK의 화살표 폴리라인 옵션, 또는 경로 위 일정 간격 마커(회전 아이콘) + 알파 순차 애니메이션.
- 로봇/정류장: Custom Marker(비트맵 or View). 로봇 탭 → 상태/목적지/ID 툴팁(InfoWindow 커스텀).
- "데리러 오는 중": 출발-도착 경로 숨기고 로봇→출발지 남은 경로만 회색 Polyline + 화살표.
