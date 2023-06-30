# commit conventions
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

모든 커밋 메시지 라인은 100글자를 넘지 않도록 하여 가독성을 높인다.

### Subject line        
Subject line에는 변경사항에 대해 간결하게 설명한다.

#### `<type>`
* `feat` 새로운 기능 추가
* `fix` 버그 수정
* `docs` 문서와 관련된 내용
* `style` formatting, semi colon 누락 등의 코드 스타일
* `refactor`
* `test` 테스트 코드
* `merge` merge 시 conflict 해결 등
* `chore` 기타 사소한 변경

#### `<scope>` (optional)
Scope could be anything specifying place of the commit change. For example $location, $browser, $compile, $rootScope, ngHref, ngClick, ngView, etc...

#### `<subject>`
* 커밋 사항에 대한 주제를 간단히 기술한다.
* 영어가 아닌 한글로 작성하기로 한다.

### Message body
* 상세한 설명이 필요한 커밋의 경우 메시지 바디에 해당 내용을 분류하여 기술한다.
* 이후 PR 시 template에 각 commit에 대한 내용을 종합하여 기술한다.

### Referencing issues

* 커밋이 특정 issue와 관계되어 있을 시 issue를 referencing하여 history 추적이 가능하게 한다.
```
[#133] feat: 00 기능 추가
```

참고자료: https://gist.github.com/stephenparish/9941e89d80e2bc58a153
<br>

---

# git flows

<img width="609" alt="git flows" src="https://github.com/f-lab-edu/IMHERO/assets/69712211/d31477cd-38b6-44bf-8f44-8a2cde5dbc40">

- git flows를 준용하여 branch 전략을 가져간다.

참고자료: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
