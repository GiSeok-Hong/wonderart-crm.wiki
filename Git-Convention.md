## Branch Naming

브랜치명 : `<작업종류>/<작업자>-#<이슈번호>`

예시: `feature/GiSeok-Hong-#11`

<br />

## Commit Convention

**기본 규칙**
* 제목과 본문을 빈 행으로 구분
* 제목은 영문 기준 50글자 이하
* 첫 글자는 대문자로 작성
* 제목 끝에 마침표X
* 제목은 명령문으로 사용, 과거형X
* 본문의 각 행은 영문 기준 72글자 이하
* 어떻게 보다는 무엇과 왜

<br />

**Commit Message 구조**
> type(타입) : title(제목) <br /><br/>
  body(본문, 생략 가능) <br /><br/>
  Resolves : #issueNo, ...(해결한 이슈 , 생략 가능) <br /><br/>
  See also : #issueNo, ...(참고 이슈, 생략 가능) <br />

<br />

<html>
<body>
<!--StartFragment-->

Type 키워드 | 사용 시점
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정
style | 코드 스타일 변경 (코드 포매팅, 세미콜론 누락 등 기능 수정이 없는 경우)
design | 사용자 UI 디자인 변경 (CSS 등)
test | 테스트 코드, 리팩토링 테스트 코드 추가
refactor | 코드 리팩토링
build | 빌드 파일 수정
ci | CI 설정 파일 수정
perf | 성능 개선
chore | 자잘한 수정이나 빌드 업무 수정, 패키지 매니저 수정 (gitignore 수정 등)
rename | 파일 혹은 폴더명을 수정만 한 경우
remove | 파일을 삭제만 한 경우

<!--EndFragment-->
</body>
</html>

<br />

## Issue Template
Issue 생성 시 작업할 내용에 맞는 서식 사용하기

* **기능 개발** : [✅FEATURE](https://github.com/GiSeok-Hong/wonderart-crm/blob/main/.github/ISSUE_TEMPLATE/%E2%9C%85feature.md)
* **버그** : [🐞BUG](https://github.com/GiSeok-Hong/wonderart-crm/blob/main/.github/ISSUE_TEMPLATE/%F0%9F%90%9Ebug.md)

<br />

## Pull Request Template
PR 생성 시 작업 내용 작성 및 체크리스트 확인하기
* [&#128221; Pull Request Template](https://github.com/GiSeok-Hong/wonderart-crm/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

<br />

## Reference
* [[Git] 좋은 commit message 작성법](https://jane-aeiou.tistory.com/93)