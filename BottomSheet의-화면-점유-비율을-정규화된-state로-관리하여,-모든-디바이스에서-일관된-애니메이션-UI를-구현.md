## 구현 결과

BottomSheet 내부 컴포넌트의 크기, 위치, 투명도(알파) 애니메이션 효과 구현

| 시스템 네비게이션바 O | 시스템 네비게이션바 X |
|:--------------------:|:--------------------:|
| ![기능1 데모](https://github.com/user-attachments/assets/ac111949-653b-4f55-a962-c83639af0d74) | ![기능2 데모](https://github.com/user-attachments/assets/a8f89db2-4fe0-40b8-947c-4d5c439cae17) |


---

## 문제 상황

**BottomSheet의 RequiredOffset을 정규화된 값으로 변환하는 과정의 어려움**

XML 기반 BottomSheet에서는 드래그 상태를 정규화된 [`SlideOffset`](https://developer.android.com/reference/com/google/android/material/bottomsheet/BottomSheetBehavior.BottomSheetCallback#:~:text=bottom%20sheet%20view.-,slideOffset,-float%3A%20The%20new)값으로 제공하여, 일관된 애니메이션 효과를 쉽게 구현할 수 있었습니다:
- **-1**: Collapsed (완전히 접힌 상태)
- **0**: PartiallyExpanded (중간 확장 상태)  
- **1**: Expanded (완전히 펼쳐진 상태)


하지만 Compose의 BottomSheet는 현재 화면에서 차지하는 위치를 픽셀 단위의 [`requiredOffset`](https://developer.android.com/reference/kotlin/androidx/compose/material3/SheetState#requireOffset()) 값으로만 제공하기 때문에, 
일관된 애니메이션 효과를 위한 정규화 작업이 필요했습니다.

**PartiallyExpanded** 상태를 정규화하는 과정이 까다로웠습니다. BottomSheet의 PartiallyExpanded 위치는 디바이스의 크기, 시스템 네비게이션 바 및 키보드 창 표시 유무에 따라 동적으로 변하기 때문에, `requiredOffset` 값 또한 변하는 문제가 있었습니다.

---

## 해결 방법


BottomSheet가 AppBar, BottomNavigationBar, 각 화면들과 상호작용해야 했기 때문에, 전체 UI 구조를 다음과 같이 설계했습니다.

```
// MainScreen.kt - 전체 UI 구조 정의

MainScreen(){
└──Scaffold(BottomNavigation)
   └── BottomSheetScaffold(TopAppBar + BottomSheet)
       └── NavHost(Home/Library/Convert)
}
```

### 핵심 아이디어

- **Scaffold(BottomSheet의 부모)의 실제 height**를 실시간으로 측정하여 시스템 UI(키보드, 네비게이션바 등) 영향을 반영
- 해당 Height 값을 바탕으로, BottomSheet가 실제 화면을 차지하는 픽셀 값을 정규화
- -1 ~ 0 ~ 1 구간의 상태값으로 변환 → 어느 환경에서도 일관된 애니메이션/이펙트 구현 가능

---

### 1. 정규화된 Offset 상태 선언  
애니메이션 및 효과를 위한 일관된 정규화 state입니다.

```kotlin
var bottomSheetOffset by remember { mutableFloatStateOf(0f) }
```


### 2. Scaffold의 Height 값 저장

Keyboard, 시스템 네비게이션 바 등 환경 변화가 반영된 부모 Scaffold의 실시간 Height 정보를 상태로 관리합니다.
```kotlin
var parentScaffoldHeightPx by remember { mutableFloatStateOf(0f) }

Scaffold(
    modifier = Modifier.onGloballyPositioned { coordinates ->
        parentScaffoldHeightPx = coordinates.size.height.toFloat()
    },
    ...
)
```

### 3. BottomSheet가 실제 화면을 차지하는 픽셀 값 정규화

BottomSheet의 위치가 변할 때마다 `requiredOffset`을 실시간 정규화하여 `bottomSheetOffset`에 업데이트합니다. (searchBar 상태, 패딩 등 동적 환경 반영)

```kotlin
LaunchedEffect(sheetState, parentScaffoldHeightPx) {
    snapshotFlow { sheetState.requireOffset() }
        .collect { currentOffset ->

            val partiallyExpandedOffset = when (searchBarState) {
                SearchBarState.CLOSED ->
                    parentScaffoldHeightPx - with(density) {
                        (scaffoldInnerPaddingBottomPadding + 56.dp).toPx()
                    }
                SearchBarState.OPENED ->
                    parentScaffoldHeightPx - with(density) {
                        scaffoldInnerPaddingBottomPadding.toPx()
                    }
            }

            val progress = calculateDragProgress(
                currentOffset,
                partiallyExpandedOffset,
                parentScaffoldHeightPx
            )

            bottomSheetOffset = progress
        }
}

```
### 4. Offset 정규화 함수 예시

정규화 값은 -1 ~ 1 사이로 변환되어, UI 효과에 일관되게 사용할 수 있습니다.

```kotlin
private fun calculateDragProgress(
    currentOffset: Float,
    partiallyExpandedOffset: Float,
    hiddenOffset: Float
): Float {
    val expandedOffset = 0.0f

    val result = when {
        currentOffset <= expandedOffset -> {
            1f
        }

        currentOffset < partiallyExpandedOffset -> {
            val range = partiallyExpandedOffset - expandedOffset
            val position = currentOffset - expandedOffset
            val ratio = (position / range).coerceIn(0f, 1f)
            val result = 1f - ratio
            result
        }

        currentOffset <= hiddenOffset -> {
            val range = hiddenOffset - partiallyExpandedOffset
            val position = currentOffset - partiallyExpandedOffset
            val ratio = (position / range).coerceIn(0f, 1f)
            val result = -ratio
            result
        }

        else -> {
            -1f
        }
    }

    return result
}
```


### 적용 효과

- 어떤 환경(키보드, 네비게이션 바 등)에서도 BottomSheet의 상태를 -1(접힘) ~ 0(중간) ~ 1(펼침)로 변환 가능

- 정규화 값을 활용해 각종 애니메이션, 알파, 크기 등 UI 효과를 쉽게 일관되게 구현 가능

- 다양한 디바이스 및 환경 변화에 유연하게 대응하는 BottomSheet UI를 구현할 수 있었습니다.






