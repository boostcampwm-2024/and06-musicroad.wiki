# Music Road

위치 기반 노래 공유 및 플레이어 서비스

## 🔮 프로젝트 소개

### 🔔 서비스 배경

> “지금 무슨 노래 듣고 계세요? 뉴진스의 하입보이요”

길거리에서 지나치는 수많은 사람들이 어떤 노래를 듣고 있는지 궁금한 적 있으신가요?

Music Road는 주변 사람들이 어떤 노래를 듣고 있는지, 더 나아가 내가 어떤 노래를 듣고 있는지 손쉽게 공유할 수 있으면 어떨까 라는 생각에서 출발했습니다.

내가 Pick한 음악을 길거리에 남기고, 지도의 Pick을 통해 다른 사람들은 이 장소에서 어떤 음악을 들었는지 둘러보세요.

### 🙆‍♂️ 서비스 대상

- 음악 취향을 공유하고 싶은 사람
- 다른 사람들은 지금 이 장소에서 어떤 노래를 들었는지 궁금한 사람
- 새로운 노래를 찾고 싶은 사람

### 🔨 주요 기능

1. 현재 위치에 나의 픽 등록
2. 현재 위치 주변의 픽 확인
3. 다른 사람의 픽을 담아 보관하기
4. 픽의 음원 감상하기(프리뷰 30초)
5. 픽의 뮤직비디오 감상하기(프리뷰 30초)
6. 백그라운드 상태에서 주변 노래 알림 받기

## 📅 개발일정

주차 | 개발내용
-- | --
1주차 (10.28~11.01) | 프로젝트 기획, 디자인, 화면 흐름도, 백로그 작성, 일정 예측
2주차 (11.04~11.08) | Firebase 연동, Spotify API 연동, Firestore 데이터 구조 정의, 지도 화면 UI 구현, 스플래시 화면 구현
3주차 (11.11~11.15) | 음악 검색, 픽 등록, 픽 정보 화면, 커스텀 마커, 애플 뮤직 API 전환, 영상ㆍ음원 기술 검토
4주차 (11.18~11.22) | 음원 재생, 뮤비 재생 구현, 픽 불러오기 최적화, 기능 개선
5주차 (11.25~11.29) | 유저정보 저장, 음원, 뮤비 Configuration Change 대응, 지도화면 셔플재생, 음원 시각화, 뮤비 컨트롤러, 픽 삭제 구현, 마커 클러스터링
6주차 (12.02~12.06) | 음원 백그라운드 재생, 유저별 프로필 화면, 프로필 수정 구현, 피드백 반영, QA, 발표준비

### 1차 목표 (1-3주)

프로젝트 설정, Firestoreㆍ지도ㆍ음악API 등 외부 서비스 연동, 픽 등록, 마커 생성, 픽 정보 등 기반 기능 구현

### 2차 목표 (4-6주)

마커 클러스터링, 음원 재생, 영상 재생 등 기술적 도전

## 🔨 주요 진행과정

### 지도

- [NaverMap을 Composable함수에서 사용하기](https://www.notion.so/141ea5e5fc178062af40c1452017b50e?pvs=21)
- [지도에 위치 표시 및 초기 로딩 속도 개선](https://www.notion.so/135ea5e5fc17800da096c51e15b8b752?pvs=21)
- [마커 아이콘 커스텀 뷰 만들기](https://www.notion.so/13aea5e5fc1780e3a497fb5cdc4e2e9c?pvs=21)
- [네이버맵SDK 마커 클러스터링](https://www.notion.so/14fea5e5fc17800dab55f4ccf3137748?pvs=21)

### 음원 재생

- [ExoPlayer로 음원재생하기](https://www.notion.so/145ea5e5fc1780849b36c0db2305b47e?pvs=21)
- [Visualizer + Compose 오디오 시각화](https://www.notion.so/14bea5e5fc178002a1a0f6c794617c37?pvs=21)
- [백그라운드 플레이어(1) - MediaSession](https://scratch-energy-939.notion.site/1-MediaSession-1516f05e19ba812f9596c97fa15707c2?pvs=4)
- [백그라운드 플레이어(2) - Notification](https://scratch-energy-939.notion.site/2-Notification-1526f05e19ba8005985ee535b0249732?pvs=4)
- [백그라운드 플레이어(3) - MediaService모듈](https://scratch-energy-939.notion.site/3-MediaService-1526f05e19ba80359b13e6faaf62caa7?pvs=4)
- [백그라운드 플레이어(4) - 구현](https://scratch-energy-939.notion.site/4-1536f05e19ba80469f49c17db5908493?pvs=4)

### 뮤직비디오

- [Swipe 제스처로 자연스럽게 영상 재생하기](https://www.notion.so/142ea5e5fc1780bdb490ea09c310e5fc?pvs=21)
- [뮤직비디오 오버레이와 컨트롤러구현](https://scratch-energy-939.notion.site/4-2305cac537d34e41b55878ca947c555f?pvs=4)
- [Configuration Change 발생 시 플레이어 상태 유지하기](https://scratch-energy-939.notion.site/5-a80c026784314a95abb48ef2cec9c70a?pvs=4)
- [사용자의 눈에 잘 띄도록 뮤직비디오 UX 개선](https://scratch-energy-939.notion.site/6-UX-b389c1f3f0d24f3ab1d61ca8964fa487?pvs=4)

### 공통

- [Paging을 사용해 검색 결과 무한 스크롤](https://scratch-energy-939.notion.site/Paging-b0480bca6f07418cadbd6e35954cf626?pvs=4)
- [Firestore로 데이터 관리하기](https://vaulted-system-3ae.notion.site/Firestore-152f85098cd58040b963e9a2086f43ee)


## 👨‍👩‍👧‍👦 팀원 소개

|K002 강민주|K009 김승규|K050 주윤겸|
|:---:|:---:|:---:|
|<img src="https://avatars.githubusercontent.com/u/88606886?v=4" width="150">|<img src="https://avatars.githubusercontent.com/u/31722615?v=4" width="150">|<img src="https://avatars.githubusercontent.com/u/30407907?v=4" width="150">|
|[@meanjoo](https://github.com/meanjoo)|[@miler198](https://github.com/miller198)|[@yuni-ju](https://github.com/yuni-ju)|
