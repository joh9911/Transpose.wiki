### 구현 결과

| 시스템 네비게이션바가 있을 때 | 시스템 네비게이션바가 없을 때 |
|--------|--------|
| ![기능1 데모](https://github.com/user-attachments/assets/ac111949-653b-4f55-a962-c83639af0d74) | ![기능2 데모](https://github.com/user-attachments/assets/a8f89db2-4fe0-40b8-947c-4d5c439cae17) |

### 문제 상황

**BottomSheet의 RequiredOffset을 정규화된 값으로 변환하는 과정의 어려움**

XML 기반 BottomSheet에서는 [`SlideOffset`](https://developer.android.com/reference/com/google/android/material/bottomsheet/BottomSheetBehavior.BottomSheetCallback#:~:text=bottom%20sheet%20view.-,slideOffset,-float%3A%20The%20new)이 드래그 상태를 정규화된 값으로 제공하여, 일관된 애니메이션 효과를 쉽게 구현할 수 있었습니다:
- **-1**: Collapsed (완전히 접힌 상태)
- **0**: PartiallyExpanded (중간 확장 상태)  
- **1**: Expanded (완전히 펼쳐진 상태)


하지만 Compose의 BottomSheet는 현재 화면에서 차지하는 위치를 픽셀 단위의 [`requiredOffset`](https://developer.android.com/reference/kotlin/androidx/compose/material3/SheetState#requireOffset()) 값으로만 제공하기 때문에, 
원하는 효과를 내기 위해서는 이 offset 값을 각 상태에 맞는 값으로 변환해주는 작업이 필요했습니다.

특히 **PartiallyExpanded 상태(정규화 값 0)를 기준점으로 설정하는 것이 까다로웠습니다**. BottomSheet의 PartiallyExpanded 위치는 시스템 네비게이션 바 및 키보드 표시 유무에 따라 동적으로 변하기 때문에, 고정된 기준점으로 사용하기 어려웠습니다.


### 해결 방법

```
// MainScreen.kt - 전체 UI 구조 정의

MainScreen(){
Scaffold(BottomNavigation)
└── BottomSheetScaffold(TopAppBar + BottomSheet)
└── NavHost(Home/Library/Convert)
}
```


