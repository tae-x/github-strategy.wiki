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
- 이슈를 생성할 때 다음 세가지 템플릿 중 하나를 골라 만든다.
  - 버그인 경우 : 제목이 `[bugfix]` 로 시작하는 템플릿을 고른다.
  - 긴급한 기능 개선 혹은 버그 경우 : 제목이 `[hotfix]` 로 시작하는 템플릿을 고른다.
  - 그 외의 경우 : 제목이 `[feature]` 로 시작하는 템플릿을 고른다.
- 작업할 개발자가 확실한 경우에는 assignee 를 지정해두고, 그렇지 않다면 비워둔다.
- 라벨은 다음 중 적당한 것으로 다중 선택한다.
  - `hotfix`, `bug`, `feature` : 위의 세가지와 동일 (필터링 기능을 위해 여기에서도 선택해주도록 하자)
  - `high priority` : 우선순위 높은 작업일 때
  - `user interface` : UI 관련 작업일 때
  - `duplicate` : 이 라벨은 중복된 카드를 관리하기 위한 라벨이기 때문에 생성할 때는 사용하지 않음
- 이슈를 생성하면 Dev 워크스페이스에서는 `To Do` 파이프라인에, Code Review 와 QA 워크스페이스에서는 `Ready (in Dev)` 파이프라인에 카드가 생긴다.
