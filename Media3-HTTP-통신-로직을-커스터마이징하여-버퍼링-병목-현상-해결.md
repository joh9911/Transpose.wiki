## 문제 상황

### 기존 방식
- 기본 `VideoStream` URL을 ExoPlayer의 `MediaItem`에 직접 전달하여 360p 고정 화질로만 재생했습니다.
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

#### 2. 초기 버퍼링은 정상 (00:43:05 ~ 00:43:07)
```
✅ BufferingDiagnostics: STATE BUFFERING (시작)
   - Position: 0ms
   - Buffered: 0%
   - Duration: -9223372036854775807ms (미확인)
...
✅ NetworkMonitor: TRANSFER START
   - Video, Audio 스트림 동시 시작
✅ NetworkMonitor: TRANSFER END
   - Video: 1024KB / 1829ms / 559KB/s
...
✅ BufferingDiagnostics: STATE READY (완료)
   - BufferedPosition: 4,969ms (약 5초)
   - Buffering Time: 2,245ms (2.2초)
```

#### 3. 두 번째 버퍼링에서 병목 발생 (00:43:13 ~ 00:44:27)
```
✅ BufferingDiagnostics: BUFFERING START #2
   - 재생 위치: 5,745ms
   - 버퍼 잔량: 177ms (거의 소진)
...
⚠️ SLOW NETWORK:
   - Audio 전송에 81.9초(81918ms) 소요
   - 전송 크기: 976KB
   - 평균 속도: 11KB/s (초기 559KB/s 대비 급락)
...
✅ BufferingDiagnostics: BUFFERING END
   - Buffering Time: 74,106ms (약 74초)
   - BufferedPosition: 5,922ms (버퍼 재적재 완료)
   - Buffering Count: 2회
   - Playback: 재개됨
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

## 문제 원인

### 1. YouTube CDN의 파라미터 요구사항

#### YouTube CDN은 트래픽을 효율적으로 분산·제어하기 위해, 각 스트리밍 요청 URL에 range 및 여러 파라미터가 정확히 포함되기를 요구합니다.
- 이 파라미터가 누락되면 의도적으로 트래픽이 제한(Throttling)되며, 버퍼링 및 끊김 현상이 발생합니다.
- URL에 적절한 파라미터를 동적으로 삽입하여 원활한 미디어 스트리밍을 구현하는 것이 필수적입니다.

### 2. Progressive와 DASH 형식의 혼재
#### 영상 스트림 정보의 데이터 필드에는 progressive로 표시되어 있지만, 실제 다운로드 가능한 itagItem의 구성과 URL 구조는 DASH(비분리 스트림) 형식과 동일하게 동작합니다.
- URL을 그대로 Progressive 방식(MediaSource)으로 처리하면 예기치 않은 버퍼링/전송 제한 문제가 발생하며,
- 실제로는 DASH 규격에 맞는 DataSource 및 요청 파라미터를 적용해야 정상적인 재생 및 화질 변경 기능을 구현할 수 있습니다.

#### 참고: 
- [NewPipeExtractor PR #810](https://github.com/TeamNewPipe/NewPipeExtractor/pull/810)
- [NewPipe PR #9948](https://github.com/TeamNewPipe/NewPipe/pull/9948)

---

## 해결 시도

### 1. `VideoOnlyStream`과 `AudioOnlyStream`의 Dash용 Manifest 파일 생성

```Kotlin
// Progressive 스트림을 DASH URL로 변환하기 위한 MPD(Manifest) 생성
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

                    // player에 mediaItem 적용
                    ctrl.replaceMediaItem(currentIndex, updatedMediaItem)
            }
```

### 2. Media3의 Http 통신 클래스인 DefaultHttpDataSource를 커스터마이징

``` Kotlin
// DefaultHttpDataSource의 형태를 그대로 따르는 CustomHttpDataSource 생성
@OptIn(UnstableApi::class)
class CustomHttpDataSource(
...
) : BaseDataSource(true), HttpDataSource{

    /**
    * HTTP 연결을 생성하고 구성하는 메서드
    * 
    * 역할:
    * 1. 주어진 URL로 HttpURLConnection 객체를 생성
    * 2. 요청 헤더, 타임아웃, HTTP 메서드 등 연결 속성 설정
    * 3. 실제 네트워크 연결을 수행하고 데이터 전송
    */
private fun makeConnection(
       url: URL,
       httpMethod: Int,
       httpBody: ByteArray?,
       position: Long,
       length: Long,
       allowGzip: Boolean,
       followRedirects: Boolean,
       requestParameters: Map<String, String>
   ): HttpURLConnection {
       
       var requestUrl = url.toString()
       val isVideoPlaybackUrl = url.path.startsWith("/videoplayback")
       
      /**
       * 커스텀 1: RN 파라미터 추가
       * - 목적: YouTube 서버의 반복 요청 트래픽 제한(Throttling) 회피
       * - 배경: 동일 URL 반복 요청 시 서버가 속도 제한을 걸 수 있음
       * - 해결: 각 요청마다 고유 rn 번호(&rn=0, &rn=1, …)를 부여해 "매번 다른 요청"처럼 인식시키고, 전송 속도 저하를 방지함
       */
       if (isVideoPlaybackUrl && rnParameterEnabled && !requestUrl.contains(RN_PARAMETER)) {
           requestUrl += RN_PARAMETER + requestNumber++
           // 예: &rn=0, &rn=1, &rn=2... 순차적으로 증가
       }
       
      /** 커스텀 2: Range 파라미터를 URL에 직접 추가 (헤더 대신)
       * - 목적: HTTP Range 헤더 미지원 환경에서 원하는 바이트 범위만 다운로드
       * - 배경: 일부 서버(특히 YouTube)는 HTTP Range 헤더를 무시하고, 대신 URL 파라미터의 range 값을 사용
       * - 해결: &range=0-1023와 같이 URL에 직접 범위 파라미터를 붙여, 서버가 올바른 위치에서 데이터 전송 시작
       */
       if (rangeParameterEnabled && isVideoPlaybackUrl) {
           val rangeParameterBuilt = buildRangeParameter(position, length)
           if (rangeParameterBuilt != null) {
               requestUrl += rangeParameterBuilt
           }
       }
       
       val httpURLConnection = openConnection(URL(requestUrl))
       
       // 기본 헤더 설정
       httpURLConnection.setRequestProperty(HttpHeaders.USER_AGENT, getAndroidUserAgent())
       
       // 커스텀 3: POST 메서드로 변경하고 특정 바이트 배열 전송
       // YouTube 서버가 특정 POST 바디를 받으면 더 안정적인 스트리밍 제공       
       httpURLConnection.requestMethod = "POST"
       httpURLConnection.doOutput = true
       val POST_BODY = byteArrayOf(0x78, 0)  // 특정 바이트 패턴
       httpURLConnection.setFixedLengthStreamingMode(POST_BODY.size)
       
       httpURLConnection.connect()
       
       // POST 바디 전송
       val os = httpURLConnection.outputStream
       os.write(POST_BODY)  // 특정 바이트 패턴 전송
       os.close()
       
       return httpURLConnection
   }

    /**
    * 데이터 소스를 열고 HTTP 연결을 시작하는 메서드
    * 
    * 역할:
    * 1. HTTP 연결을 생성하고 응답 코드 확인
    * 2. Range 요청 처리 및 스트림 포지션 설정
    * 3. 입력 스트림을 열고 데이터 읽기 준비
    */
   override fun open(dataSpec: DataSpec): Long {
       this.dataSpec = dataSpec
       bytesRead = 0
       bytesToRead = 0
       transferInitializing(dataSpec)
       
       val httpURLConnection: HttpURLConnection
       val responseMessage: String
       try {
           // 위의 makeConnection 호출하여 커스터마이징된 연결 생성
           connection = makeConnection(dataSpec)
           httpURLConnection = connection!!
           responseCode = httpURLConnection.responseCode
           responseMessage = httpURLConnection.responseMessage
       } catch (e: IOException) {
           closeConnectionQuietly()
           throw HttpDataSourceException.createForIOException(
               e,
               dataSpec,
               HttpDataSourceException.TYPE_OPEN
           )
       }
       
      /**
       * 커스텀 4: 바이트 스킵 로직 최적화
       * - 목적: 중복 스킵 방지 및 다양한 서버 정책에 맞는 데이터 수신
       * - 배경: 
       *   (1) Range 헤더/파라미터 미지원 시 서버는 파일 전체(200 OK) 반환 → 직접 position만큼 스킵 필요
       *   (2) Range 파라미터를 URL에 붙이면 서버가 해당 위치부터 반환 → 수동 스킵 불필요
       */
       val bytesToSkip = if (!rangeParameterEnabled) {
           if (responseCode == 200 && dataSpec.position != 0L) {
               // Range 미지원 서버의 경우 수동으로 position만큼 스킵
               dataSpec.position
           } else {
               0L
           }
       } else {
           // Range 파라미터 사용 시 서버가 이미 올바른 위치에서 시작
           0L
       }
       
       // Content-Length 계산 및 스트림 설정
       val isCompressed = isCompressed(httpURLConnection)
       val contentLength = HttpUtil.getContentLength(
           httpURLConnection.getHeaderField(HttpHeaders.CONTENT_LENGTH),
           httpURLConnection.getHeaderField(HttpHeaders.CONTENT_RANGE)
       )
       
       bytesToRead = if (!isCompressed) {
           if (dataSpec.length != C.LENGTH_UNSET.toLong()) {
               dataSpec.length
           } else {
               if (contentLength != C.LENGTH_UNSET.toLong()) contentLength - bytesToSkip else C.LENGTH_UNSET.toLong()
           }
       } else {
           dataSpec.length
       }
       
       // 입력 스트림 열기
       inputStream = httpURLConnection.inputStream.let {
           if (isCompressed) GZIPInputStream(it) else it
       }
       
       opened = true
       transferStarted(dataSpec)
       
       // 최적화된 스킵 처리
       // Range 파라미터 미사용 시에만 수동 스킵 수행
       try {
           skipFully(bytesToSkip, dataSpec)
       } catch (e: IOException) {
           closeConnectionQuietly()
           throw HttpDataSourceException(
               e,
               dataSpec,
               PlaybackException.ERROR_CODE_IO_UNSPECIFIED,
               HttpDataSourceException.TYPE_OPEN
           )
       }
       
       return bytesToRead
   }
}

```

### 3. MediaSource.Factory 커스터마이징 및 위의 CustomHttpDataSource를 통한 MergingSource 생성

```Kotlin

/**
 * CustomMediaSourceFactory 및 CustomHttpDataSource.Factory DI/생성 예시
 * 
 * - DI 환경(Hilt 등)에서 Provider 함수에서 CustomHttpDataSource.Factory 옵션 세팅
 * - MediaSourceFactory 생성 시 인자로 전달하여 내부적으로 HTTP 요청 커스터마이징 적용
 */
 @Provides
 @Singleton
 fun provideCustomMediaSourceFactory(@ApplicationContext context: Context): CustomMediaSourceFactory {
     val customHttpDataSource = CustomHttpDataSource.Factory()
         .setRangeParameterEnabled(true)    // Range 파라미터 요청 활성화
         .setRnParameterEnabled(true)       // RN 파라미터(요청번호) 요청 활성화
     return CustomMediaSourceFactory(context, customHttpDataSource)
 }


/**
 * CustomMediaSourceFactory
 * - CustomHttpDataSource.Factory 기반으로 DASH 스트림 재생을 위한 MediaSource.Factory 구현
 * - Video/Audio DASH Manifest를 받아서 각 스트림을 MergingMediaSource로 결합
 */
@OptIn(UnstableApi::class)
class CustomMediaSourceFactory(
    private val context: Context,
    private val dataSourceFactory: CustomHttpDataSource.Factory
) : MediaSource.Factory {

    // 네트워크 대역폭 측정 (적응형 스트리밍 품질 판단)
    private val bandwidthMeter = DefaultBandwidthMeter.Builder(context).build()

    // Media 데이터 캐시 객체 (반복 재생 시 네트워크 부하 최소화)
    private val cache: SimpleCache = instantiateCacheIfNeeded(context)

    // 캐시 + HTTP 데이터소스 Factory (DASH 청크/조각 단위 캐싱 지원)
    private val cacheFactory = CacheDataSource.Factory()
        .setUpstreamDataSourceFactory(dataSourceFactory)
        .setCache(cache)

    // DASH Chunk 스트리밍용 Factory (영상 조각 단위 스트리밍)
    private val defaultDashChunkSourceFactory = DefaultDashChunkSource.Factory(cacheFactory)

    // YouTube DASH 스트림을 위한 MediaSource Factory
    private val youtubeDashMediaSource = DashMediaSource.Factory(
        defaultDashChunkSourceFactory,
        cacheFactory
    )

    /**
     * DASH 스트림용 MediaSource 생성
     * - Player가 MediaItem을 받았을 때, source 생성을 위해 내부적으로 호출되는 매소드
     * - Video, Audio의 DASH Manifest 및 Uri를 받아 각각의 MediaSource 생성
     * - 둘 다 있을 경우 MergingMediaSource로 결합하여 동기화 재생
     */
    override fun createMediaSource(mediaItem: MediaItem): MediaSource {
        val extras = mediaItem.mediaMetadata.extras

        val videoManifestString = extras?.getString("videoManifestString")
        val audioManifestString = extras?.getString("audioManifestString")
        val videoUri = extras?.getString("videoUrl")
        val audioUri = extras?.getString("audioUrl")

        val videoMediaItem = MediaItem.Builder()
            .setUri(videoUri?.toUri())
            .setMediaId(mediaItem.mediaId)
            .setMediaMetadata(mediaItem.mediaMetadata)
            .build()

        val audioMediaItem = MediaItem.Builder()
            .setUri(audioUri?.toUri())
            .setMediaId(mediaItem.mediaId)
            .setMediaMetadata(mediaItem.mediaMetadata)
            .build()

        // Video DASH MediaSource 생성
        val videoMediaSource = youtubeDashMediaSource.createMediaSource(
            createDashManifest(videoManifestString, null),
            videoMediaItem
        )

        // Audio DASH MediaSource 생성 (manifest 없으면 skip)
        val audioMediaSource = audioManifestString?.let {
            youtubeDashMediaSource.createMediaSource(
                createDashManifest(it, null),
                audioMediaItem
            )
        }

        // Video/Audio 동기화 결합 (둘 다 있으면 MergingMediaSource)
        return when {
            videoMediaSource != null && audioMediaSource != null ->
                MergingMediaSource(true, videoMediaSource, audioMediaSource)
            videoMediaSource != null -> videoMediaSource
            audioMediaSource != null -> audioMediaSource
            else -> throw RuntimeException("No media sources could be created")
        }
    }

    /**
     * DASH Manifest 문자열을 파싱하여 DashManifest 객체 생성
     */
    @OptIn(UnstableApi::class)
    private fun createDashManifest(
        manifestContent: String?,
        manifestUrl: String?
    ): DashManifest {
        require(!manifestContent.isNullOrEmpty()) { "Manifest content is null or empty" }
        val uri = manifestUrl?.toUri() ?: "".toUri()
        val inputStream = ByteArrayInputStream(manifestContent.toByteArray(StandardCharsets.UTF_8))
        return DashManifestParser().parse(uri, inputStream)
    }
}


```

---

## 실행 흐름 요약

#### 1. **화질 변경/재생 요청**
  - UI에서 사용자가 원하는 화질(예: 1080p, 720p 등) 선택
  - 해당 화질의 `VideoOnlyStream`, `AudioOnlyStream` 정보 조회

#### 2. **Progressive → DASH 변환(MPD Manifest 생성)**
  - 각 스트림의 progressive URL과 itagItem, duration을 기반으로 **DASH Manifest(MPD)** 파일(문자열)을 생성

#### 3. **MediaItem 메타데이터에 DASH 정보 주입**
  - 생성한 DASH Manifest 파일 및 URL 정보를 **MediaItem의 메타데이터에 저장**

#### 4. **ExoPlayer에 MediaItem 추가**
  - `ExoPlayer.replaceMediaItem()` 등으로 플레이어에 MediaItem 등록

#### 5. **CustomMediaSourceFactory의 동작**
  - ExoPlayer는 `MediaSource.Factory`로 등록된 **CustomMediaSourceFactory**를 통해 `createMediaSource(mediaItem)` 호출
  - 내부에서 아래 작업 수행:
    - 메타데이터에서 DASH Manifest 파일, URL 추출
    - Media3의 `DashManifestParser`로 manifest 문자열 파싱 → `DashManifest` 객체 생성
    - Video/Audio 각각에 대해 **DASH MediaSource** 생성
    - 둘 다 있으면 `MergingMediaSource`로 동기화 결합

#### 6. **CustomHttpDataSource의 역할**
  - DASH MediaSource 생성 과정에서 **CustomHttpDataSource.Factory**가 HTTP 요청 URL에 range/rn 등 파라미터를 동적으로 삽입
  - YouTube CDN의 throttling 회피 및 안정적 스트리밍 지원

#### 7. **플레이어 재생 및 실시간 네트워크/버퍼링 모니터링**
  - ExoPlayer가 동기화된 Video/Audio 스트림을 **최적화된 네트워크 환경**에서 병목 없이 재생


```Kotlin
[UI 화질 변경] 
    ↓
[Progressive → DASH Manifest 생성]
    ↓
[MediaItem.extras에 DASH 정보 저장]
    ↓
[ExoPlayer에 MediaItem 추가]
    ↓
[CustomMediaSourceFactory.createMediaSource()]
    ↓
    - DASH Manifest 파싱
    - Video/Audio DASH MediaSource 생성
    - MergingMediaSource 결합
    ↓
[CustomHttpDataSource로 HTTP 요청 최적화]
    ↓
[ExoPlayer가 최종 재생]
```

--- 

## 구현 결과


https://github.com/user-attachments/assets/49e0231e-859d-4f84-92a1-48999b248e07



