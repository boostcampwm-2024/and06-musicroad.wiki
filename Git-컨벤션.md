## 브랜치 전략
* main - dev - feature 로 구분, feature의 개발이 완료될때마다 dev에 merge
* 요구사항 중 일정 단계가 구현 및 테스트 완료 될때마다 dev → main으로 통합
* 브랜치 종류 : develop, main, feature, fix
* feature/#이슈번호-기능명

## PR 제목
- `[브랜치 태그] 주요 작업 내용`
- ex) [feature] 작업 내용

## 커밋 컨벤션
- `[태그] 제목`의 형식

  |태그|의미|
  |:---:|:---|
  |feature|새로운 기능 추가|
  |design|디자인 관련 작업|
  |fix|버그 해결|
  |doc|README, ignore 등 문서화 관련 작업|
  |build|빌드 파일 수정 <br> gradle, libs.versions.toml, AndroidManifest.xml 등|
  |refactor|리팩토링 <br> 함수 분리, 코드 구조 변경(단일 파일)|
  |chore|파일 위치 변경, 프로젝트 구조 수정|
  |style|코드 포맷 수정(띄어쓰기, 들여쓰기 등)|
  |test|테스트 코드|

## Xml Convention

<img width="600" alt="image" src="https://github.com/user-attachments/assets/cae9d237-697d-4d7a-9390-22b0225082e7">