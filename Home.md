# ZenHub 설치
- Chrome web store 에서 [ZenHub for Github](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd?hl=ko) 을 설치한다.
- 이제 깃헙 repository 에 접속하면 ZenHub 가 탭으로 추가되어 있다.
  <p align="center"><img width="729" alt="스크린샷 2022-03-31 오전 11 35 32" src="https://user-images.githubusercontent.com/101537569/160964979-7d6355f5-e70f-43b4-b0fe-df379d090203.png"></p>
- 참고로 크롬에서 ZenHub 의 기능이 잘 안 보일 때가 있다. 예를 들어 PR 생성 화면에서 `connect issue` 버튼이 안 보일 때가 많은데 이럴 때는 화면 새로고침을 해주면 뜬다.

# Workspace 에서 작업하기
- Dev, Code Review, QA 이렇게 3종류의 Workspace 를 준비해두었다.
  - Dev : 개발자를 위한 Workspace
  - Code Review : 코드 리뷰어를 위한 Workspace
  - QA : 테스터를 위한 Workspace

## 이슈 생성하기
- 누구든 이슈를 생성할 수 있다.
- 이슈를 생성하면 Dev 워크스페이스에서는 `To Do` 파이프라인에, Code Review 와 QA 워크스페이스에서는 `Ready (in Dev)` 파이프라인에 카드가 생긴다.
  <p align="center"><img width="1188" alt="스크린샷 2022-03-31 오전 11 51 54" src="https://user-images.githubusercontent.com/101537569/160966615-6ea92d5a-4d37-4bfb-93a3-cec9f72d6833.png"></p>
- 이슈의 제목은 다음과 같은 규칙에 따라 만든다.
  - [bugfix] 

