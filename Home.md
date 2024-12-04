<div align="center">
   <h1> 🎧 Music Road</h1>
   위치 기반 노래 공유 및 플레이어 서비스
</div>

## 🔮 Music Road 소개

### 🔔 서비스 배경

길거리에서 지나치는 수많은 사람들이 어떤 노래를 듣고 있는지 궁금한 적 있으신가요? 

주변 사람들이 어떤 노래를 듣고 있는지, 더 나아가 내가 어떤 노래를 듣고 있는지 손쉽게 공유할 수 있으면 어떨까 라는 생각에서 출발한 Music Road는, 자신이 Pick한 음악을 길거리에 남기고, 지도의 Pick을 통해 다른 사람들은 이 장소에서 어떤 음악을 들었는지 탐색할 수 있는 서비스입니다.  

Music Road는 개인의 음악적 경험을 공유하고 다른 사람들의 경험을 통해 음악의 세계를 확장할 수 있는 기회를 제공합니다.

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

### 👨‍👩‍👧‍👦 팀원 소개

|K002 강민주|K009 김승규|K050 주윤겸|
|:---:|:---:|:---:|
|<img src="https://avatars.githubusercontent.com/u/88606886?v=4" width="150">|<img src="https://avatars.githubusercontent.com/u/31722615?v=4" width="150">|<img src="https://avatars.githubusercontent.com/u/30407907?v=4" width="150">|
|[@meanjoo](https://github.com/meanjoo)|[@miler198](https://github.com/miller198)|[@yuni-ju](https://github.com/yuni-ju)|


## 📅 개발일정

주차 | 개발내용
-- | --
1주차 (10.28~11.01) | 프로젝트 기획, 디자인, 화면 흐름도, 백로그 작성, 일정 예측
2주차 (11.04~11.08) | Firebase 연동, Spotify API 연동, Firestore 데이터 구조 정의, 지도 화면 UI 구현, 스플래시 화면 구현
3주차 (11.11~11.15) | 음악 검색, 픽 등록, 픽 정보 화면, 커스텀 마커, 애플 뮤직 API 전환, 영상ㆍ음원 기술 검토
4주차 (11.18~11.22) | 음원 재생, 뮤비 재생 구현, 픽 불러오기 최적화, 기능 개선
5주차 (11.25~11.29) | 유저정보 저장, 음원, 뮤비 Configuration Change 대응, 지도화면 셔플재생, 음원 시각화, 뮤비 컨트롤러, 픽 삭제 구현, 마커 클러스터링
6주차 (12.02~12.06) | 음원 백그라운드 재생, 유저별 프로필 화면, 프로필 수정 구현, 피드백 반영, QA, 발표준비


### 1차 목표 (1~3주)
프로젝트 설정, Firestoreㆍ지도ㆍ음악API 등 외부 서비스 연동, 픽 등록, 마커 생성, 픽 정보 등 기반 기능 구현

### 2차 목표 (4~6주)
마커 클러스터링, 음원 재생, 영상 재생 등 기술적 도전 

## 💡 주요 진행과정
(정리중입니다...!)

### 지도

[NaverMap을 Composable함수에서 사용하기](https://cultured-lan-6c6.notion.site/NaverMap-Composable-141ea5e5fc178062af40c1452017b50e?pvs=4)

[지도에 위치 표시 및 초기 로딩 속도 개선](https://cultured-lan-6c6.notion.site/135ea5e5fc17800da096c51e15b8b752?pvs=4)

[마커 아이콘 커스텀 뷰 만들기](https://cultured-lan-6c6.notion.site/API-13aea5e5fc1780e3a497fb5cdc4e2e9c?pvs=4)

[네이버맵SDK 마커 클러스터링](https://cultured-lan-6c6.notion.site/SDK-14fea5e5fc17800dab55f4ccf3137748?pvs=4)

### 음원 재생

[음원 재생 - 기술 검토 및 기획](https://cultured-lan-6c6.notion.site/139ea5e5fc17805d86ccd288f434be9a?pvs=4)

[ExoPlayer로 음원재생하기](https://cultured-lan-6c6.notion.site/ExoPlayer-145ea5e5fc1780849b36c0db2305b47e?pvs=4)

[Visualizer + Compose 오디오 시각화](https://cultured-lan-6c6.notion.site/Visualizer-Compose-14bea5e5fc178002a1a0f6c794617c37?pvs=4)

### 뮤직비디오

[영상 처리 - 기술 검토 및 기획](https://cultured-lan-6c6.notion.site/138ea5e5fc1780b2817ad722558936b4?pvs=4)

[뮤직비디오 정보 가져오기](https://cultured-lan-6c6.notion.site/144ea5e5fc1780129124e216472f59cb?pvs=4)

[Swipe 제스처로 자연스럽게 영상 재생하기](https://cultured-lan-6c6.notion.site/Swipe-142ea5e5fc1780bdb490ea09c310e5fc?pvs=4)

### 공통

[동적으로 색상이 변경되는 그라데이션 배경화면](https://cultured-lan-6c6.notion.site/13dea5e5fc17808cb2d3fc2ad54aeb03?pvs=4)

[반응형으로 만드는 InfoWindow UI](https://cultured-lan-6c6.notion.site/InfoWindow-UI-13aea5e5fc1780c8a4c1ee28618b73f1?pvs=4)


## 📚 기술 및 학습
(정리중입니다...!)

### 공통

[GeoFire와 GeoHash를 이용한 Firebase 위치 데이터 쿼리](https://cultured-lan-6c6.notion.site/GeoFire-GeoHash-Firebase-137ea5e5fc17802fbe50def3722f19de)

[반응형으로 만드는 InfoWindow UI](https://cultured-lan-6c6.notion.site/InfoWindow-UI-13aea5e5fc1780c8a4c1ee28618b73f1)

[NavBackStackEntry와 컴포즈에서의 ViewModel 공유](https://cultured-lan-6c6.notion.site/ViewModel-NavBackStackEntry-136ea5e5fc1780ea94b7f254b370a11a?pvs=4)

[CompositionLocal](https://cultured-lan-6c6.notion.site/CompositionLocal-141ea5e5fc1780359874cac0efa77d2d?pvs=4)

[viewModel()과 hiltViewModel()](https://cultured-lan-6c6.notion.site/hiltViewModel-vs-viewModel-137ea5e5fc17801a9ceed78aa9ff1de6?pvs=4)

[모든 버전에 대응하는 Splash 화면](https://cultured-lan-6c6.notion.site/Splash-13aea5e5fc178090893fccc4d88a5e64)

[FocusRequester](https://cultured-lan-6c6.notion.site/FocusRequester-13eea5e5fc178081bd25d8ed34173eb7?pvs=4)

[debounce와 sample](https://cultured-lan-6c6.notion.site/debounce-sample-146ea5e5fc1780278de6da1fb12c284a?pvs=4)

### 지도

[NaverMap을 Composable함수에서 사용하기](https://cultured-lan-6c6.notion.site/NaverMap-Composable-141ea5e5fc178062af40c1452017b50e?pvs=4)

[지도에 위치 표시 및 초기 로딩 속도 개선](https://cultured-lan-6c6.notion.site/135ea5e5fc17800da096c51e15b8b752?pvs=4)