협업 시 상황별로 지켜야 할 약속들을 정리해 놓은 문서.

# Task 관련 Convention
## 1. Task 진행 전 - Issue 등록 

#### Issue 속성 설정
속성 | 내용
-- | --
Issue 이름 | 진행할 Task의 목적을 나타내는 짧은 문장.
Assigness | Task를 맡아서 진행할 담당자.
Labels | 진행할 Task의 성격을 나타낼 수 있는 Label.
Projects | Issue를 표시할 Project 선택.
Milestone | 진행할 Task가 속할 Milestone.
Development | 속성에서 "Create a branch" 버튼을 눌러 Task를 진행할 브랜치를 생성.
예상 마감시간 | Task의 예상 마감시간 (Projects 창에서 설정 가능).

## 2. Task 진행 중 - Commit log convention
> Commit log는 태그와 대상으로 이루어진다. <br>
> ex) **feat: 로그인 API**

태그 | 설명
-- | --
feat | 새로운 기능 추가 ex)새 함수 추가, 함수 내부에 새로운 코드 추가 등... 
fix | 버그 수정 - 버그로 인한 코드 수정 일체
docs | 문서 수정 - 함수와 클래스 설명 추가, Readme.md 수정 등..
style | 공백, 줄바꿈, 코드 포맷팅 등 단순 변경
refactor | 코드 가독성 향상 - 쓰지 않는 함수 제거, 코드 여러 함수/파일로 쪼개기 등...
perf | 성능 향상을 위한 코드 변경
test | 테스트 코드 추가 및 수정
build | 빌드 설정 변경, 외부 종속성 변 - gradle 파일 수정, package.json수정, 라이브러리 추가 등..
ci | ci 설정파일 및 스크립트 수정
chore | 로그 파일 같은 코드가 들어가지 않은 파일 변경 등..
revert | 기존 커밋 취소

## 3. Task 진행 후 피드백 받기 - PR 등록

#### PR 속성 설정
속성 | 내용
-- | --
PR 이름 | 스쿼시 완료될 최종 Commit의 이름과 동일하게 설정
Reviewers | PR 리뷰를 받아야 하는 사람들의 목록.
Assignees | PR 담당자들.
Labels | PR의 성격을 나타낼 수 있는 Label.
Projects | PR을 표시할 Project 선택.
Milestone | PR이 속할 Milestone.
Development | PR과 연결할 Issue 설정 (PR 상세 내용에서 Link Keyowrd 사용하여 연결).

#### PR 내용 설정
속성 | 내용
-- | --
연결된 이슈 | 해당 PR과 연결할 Issue.
상세 설명 | PR에 대한 상세설명 + 작업한 내용.
테스트 방법 | 작성한 PR이 잘 동작하는지 확인하기 위한 테스트 방법.


## 4. Task 진행 및 피드백 완료 후 - Merge
업데이트 예정.


***


# Code Convention
## 1. FrontEnd
prettier 설정 세미콜론 X, single quote

## 2. BackEnd
### 1) Style Convention
Google Java Styleguide를 따른다. <br>
IntelliJ IDE에 설정 Import 하여 사용. <br>
[Google java styleguide](https://google.github.io/styleguide/javaguide.html)<br>
[Google java styleguide 번역](https://newwisdom.tistory.com/96)<br>
[Google java styleguide intellij 설정용 xml파일 다운로드](https://github.com/google/styleguide)<br>

