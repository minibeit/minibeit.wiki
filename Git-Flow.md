## Branch
- feature : 기능을 개발하는 브랜치(issue 단위), ex)feature/issue번호
- develop : feature 들이 merge 되는 브랜치, 가장 최신의 작업물을 포함하고 있다.
- master : 배포 버전 작업물을 포함하고 있다.
- release, hotfix 브랜치는 후에 필요하다고 생각되면 사용

## Commit Message Convention
- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 수정
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor : 코드 리팩토링
- test : 테스트 코드
- chore : 빌드 부분 혹은 패키지 매니저 수정사항

## PR Rule
- 리뷰어 중 1명이상의 Approve를 받아서 Merge를 할 수 있도록 한다.
- PR명은 [BE or FE] issue제목 , ex) issue가 '#1 이슈 이름' 이면 브랜치 명은 "feature/1", PR 명은 [BE] 이슈 이름 or [FE] 이슈 이름
- master or develop 브랜치로 바로 푸시하지 않고 무조건 issue 와 PR 생성 후 merge를 사용한다.

## Commit & PR 예시 로그인 기능 개발이 필요한 경우
1. issue 생성 , issue 제목: 로그인 기능 구현 
```
ex) [BE] 로그인 기능 구현, [FE] 로그인 컴포넌트 구현
```
2. feature/issue번호 브랜치 생성
```
ex) feature/1
```
3. 해당 브랜치에서 작업 commit & push 
```
ex) feat: 로그인 기능 구현(#1(이슈번호)) 
```
4. PR 요청 PR 명 [BE] 이슈 제목, PR 본문에 해당 이슈 번호 작성 
```
ex) [BE] 로그인 기능 구현
#1
```
5. PR Approve 되면 develop 브랜치로 merge
