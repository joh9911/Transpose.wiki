## 구현 결과

**화질 변경 기능 구현 및 버퍼링 병목 현상 해결**

| 기존 방식(360p 고정) | 개선된 방식(화질 선택 가능) |
|:--------------------:|:--------------------:|
| ![기능1 데모](https://github.com/user-attachments/assets/ac111949-653b-4f55-a962-c83639af0d74) | ![기능2 데모](https://github.com/user-attachments/assets/a8f89db2-4fe0-40b8-947c-4d5c439cae17) |

---

## 문제 상황

### 기존 방식
- 기본 `VideoStream` URL을 `MediaItem`에 직접 전달하여 360p 고정 화질로만 재생했습니다.
- Progressive 스트리밍 방식을 사용하여 로컬 파일 재생과 호환되어, 구현이 간단하고 안정적인 재생이 가능했습니다.

### 문제점
화질 변경 기능 구현을 위해 여러 화질의 스트림을 결합하려 했습니다.
- `VideoOnlyStream`과 `AudioOnlyStream`을 `MergingMediaSource`로 합쳐 재생을 시도했습니다.
- 재생 시작 3~4초 후 약 80초간 버퍼링이 지속되는 문제가 발생했습니다.
- 사용자들의 고화질 재생 요구가 증가하여 개선이 필요한 상황이었습니다.

### 문제 발생 예시
https://github.com/user-attachments/assets/2f7de369-a3a0-499a-a376-057f954962c0


---


## 문제 배경

### 로그 분석을 통한 병목 현상 확인

Media3의 `Player.Lister`, `DefaultLoadControl`, `TransferListener`을 통해 로깅을 진행했습니다.

#### 1. 재생 시작 시점 (02:31:08)
```
✅ MediaSourceFactory.createMediaSource - MergingMediaSource로 결합 시도:
   - VideoOnlyStream (1080p): itag=137
   - AudioOnlyStream: itag=139
   
```

#### 2. 초기 버퍼링은 정상 (02:31:10)
```
✅ NetworkMonitor: 
   - Video 전송 속도: 558KB/s (정상)
   - 첫 버퍼링 시간: 2.1초
   - 버퍼된 데이터: 4,969ms (약 5초)
```

#### 3. 두 번째 버퍼링에서 병목 발생 (02:31:16)
```
✅ BufferingDiagnostics: BUFFERING START #2
   - 재생 위치: 5.7초
   - 버퍼 잔량: 190ms (거의 소진)
```

#### 4. 네트워크 성능 급격히 저하 (02:32:33)
```
⚠️ SLOW NETWORK: 
   - Audio 전송 완료 시간: 84.7초
   - 전송 크기: 1,014KB (약 1MB)
   - 평균 속도: 11KB/s (558KB/s → 11KB/s로 급락)
   - 총 버퍼링 시간: 79초
```

### 원인 분석

#### 1. **MergingMediaSource의 구조적 한계**
- Video와 Audio 스트림을 별도로 다운로드하면서 동기화를 유지해야 합니다.
- ExoPlayer가 두 스트림 간 타이밍을 맞추기 위해 지속적으로 대기하는 현상이 발생했습니다.

#### 2. **네트워크 리소스 분산**
- 단일 연결이 아닌 두 개의 별도 HTTP 연결로 인한 대역폭 분산
- 각 스트림이 서로의 다운로드 속도에 영향을 미침

#### 3. **YouTube 서버의 스로틀링**
- 분리된 스트림(itag=137, 139)에 대해 YouTube가 의도적으로 속도를 제한
- 통합 스트림(itag=18)은 정상 속도를 유지하지만, 분리된 고화질 스트림은 제한받음

---

## 해결 방안

### 1. `VideoOnlyStream`과 `AudioOnlyStream`의 Dash용 Manifest 파일 생성

```Kotlin
// 각 Stream의 dash 재생용 manifest 파일을 생성
        when (deliveryMethod) {
            DeliveryMethod.PROGRESSIVE_HTTP -> {

                // Newpipe Extractor 라이브러리의 DashManifest 파일 생성 매소드
                val videoManifestString = YoutubeProgressiveDashManifestCreator
                    .fromProgressiveStreamingUrl(
                        videoOnlyStream.content,
                        videoOnlyStream.itagItem!!,
                        videoDetail.duration
                    )
                val audioManifestString = YoutubeProgressiveDashManifestCreator
                    .fromProgressiveStreamingUrl(
                        audioOnlyStream.content,
                        audioOnlyStream.itagItem!!,
                        videoDetail.duration
                    )

// 각 manifest파일을 MetaData로 집어넣어 mediaItem을 player에 적용
 val updatedMetadata = currentItem.mediaMetadata.buildUpon()
                        .setExtras(Bundle().apply {
                            putString("videoQuality", videoQuality)
                            putString("videoManifestString", videoManifestString)
                            putString("audioManifestString", audioManifestsString)
                            putString("videoUrl", videoOnlyStreamUrl)
                            putString("audioUrl", audioOnlyStreamUrl)
                        })
                        .build()

                    val updatedMediaItem = currentItem.buildUpon()
                        .setUri(videoOnlyStreamUrl)
                        .setMediaMetadata(updatedMetadata)
                        .build()

                    ctrl.replaceMediaItem(currentIndex, updatedMediaItem)
            }
```


### 2. 



