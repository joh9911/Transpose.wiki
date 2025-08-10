## 직면한 문제

1. **YouTube Data API 할당량 제약:**

   일일 할당량(10,000)과 검색당 소모량(100)으로 인해, API Key 하나당 하루 최대 100회만 검색할 수 있었습니다.


2. **사용자 증가에 따른 확장성 한계:**

   사용자 급증으로 API 할당량이 빠르게 소진되어, 서비스 중단 위기에 직면했습니다.


## 해결 시도 과정

### 1. API 키 로테이션 시스템 구축


#### 특징:
- 다수의 API 키를 생성하고 교차적으로 사용하여 할당량 소진을 분산했습니다.
- 각 사용자에게 하루 검색 횟수 제한을 적용해 할당량 소모를 줄이고자 했습니다.

#### 구현 예시:

<img width="500" alt="image (2)" src="https://github.com/user-attachments/assets/ccb55092-12d7-425c-a456-99c4384b4eff" />



#### 한계점:

- 각 API 키별 할당량 모니터링이 불가능하여, 특정 키의 할당량이 소진됐을 때 남은 키로의 전환이 어려웠습니다.
- 사용자 경험 저하와 함께 부정적 피드백이 증가했습니다.

#### 관련 부정적 피드백:


<img width="640" alt="image (4)" src="https://github.com/user-attachments/assets/eee92358-05b8-4b74-943c-454f80b43471" />
<img width="640" alt="image (5)" src="https://github.com/user-attachments/assets/4893bd39-6953-4f5f-999c-378488c3663b" />
<img width="640" alt="image (6)" src="https://github.com/user-attachments/assets/3400e0b1-d1dd-466e-999a-fe1f2b335134" />
<img width="640" alt="image (6)" src="https://github.com/user-attachments/assets/d5ee471a-8c4b-4dce-85ee-023a2ba1a42d" />

---

### 2. 검색 결과 캐싱 전략 도입 ([블로그 정리](https://joh9911-programming-note.tistory.com/entry/Android-11-Youtube-data-api-%ED%95%A0%EB%8B%B9%EB%9F%89-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BA%90%EC%8B%B1))

#### 특징:

- Room 데이터베이스를 이용해, 검색 쿼리별로 받은 YouTube API 결과를 기기 내에 저장했습니다.
- API의 `hasNextPage` 변수를 활용하여 검색 결과 페이지네이션(무한 스크롤)을 지원했습니다.
- 14일 주기로 자동 캐시 갱신 로직을 적용해, 일정 기간 이후에는 최신 데이터를 자동으로 다시 불러오도록 구현했습니다.


#### 한계점:
- 사용자 증가에 따라, 할당량 문제를 근본적으로 해결해주지 못했습니다.

---

### 3. YouTube WebView 기반 검색 및 URL 가로채기를 통한 재생 방식 도입

#### 특징:

- YouTube WebView에서 동영상을 클릭할 때, 해당 동영상 정보가 담긴 URL을 가로채도록 구현했습니다.
- 가로챈 URL에서 필요한 정보를 추출해, 이를 기반으로 스트리밍 URL을 생성해 동영상을 재생합니다.
- 동영상 플레이어 컴포넌트가 자동으로 확장되어, 선택한 영상을 즉시 재생할 수 있습니다.
- Youtube Data API 검색 방식을 대체하여, 할당량 문제를 해결하였습니다.


#### 구현 예시:


https://github.com/user-attachments/assets/58860ab1-df3c-4472-9079-785e621b42e9

#### 한계점:

- 플레이스토어 규정 위반으로 서비스 중단 위기에 직면했습니다.

---

## 최종 해결책
### 오픈소스 전환 및 검증된 third-party 라이브러리 도입
#### 특징:

- [NewPipe Extractor](https://github.com/TeamNewPipe/NewPipeExtractor) 라이브러리를 활용하여 데이터 로딩 방식을 전환하였습니다.
- 라이브러리 문서를 참고하여, 검색·채널·플레이리스트·동영상 등 각 기능별로 커스텀 클래스를 구현해 적용했습니다.
- > 📋 **이전 프로젝트**: [Transpose_App](https://github.com/joh9911/Transpose_App) (XML 기반)


#### 구현 예시:
https://github.com/user-attachments/assets/eef5dad4-162e-401a-bec1-43665e515e88


#### 성과:

1. **확장성 확보:**

   사용자 수와 관계없이 안정적으로 서비스 제공이 가능해졌습니다.

2. **안정성 향상:**

   API 할당량에 대한 의존성을 제거해, 서비스 안정성을 개선했습니다.

3. **사용자 경험 개선:**

   데이터 로딩 속도가 빨라져 사용자 만족도가 향상되었습니다.

---

## 프로젝트 문제 해결 모아보기:

- [사용자 피드백 기반 개선](https://www.notion.so/149c937cfcf98077b926e66dfcb077b7)
- [백그라운드 데이터 로딩 기법 탐구](https://github.com/joh9911/Transpose/wiki/%EB%B0%B1%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A1%9C%EB%94%A9-%EA%B8%B0%EB%B2%95-%ED%83%90%EA%B5%AC)





