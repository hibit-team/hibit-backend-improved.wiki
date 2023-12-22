## GitHub flow

> GitHub flow 기반으로 작성하되, 혼자서 진행하므로 유연하게 바꾸려고 합니다.

- Master 브랜치를 중심으로 운영되며, 작업용 브랜치를 구분하지 않는 단순한 구조

### GitHub flow

- 주요 브랜치 - `master`
- 서브 브랜치 - `feature`(Fix, Refactor, Docs 포함)

<img width="750" alt="github-flow" src="https://github.com/devFancy/hibit-backend-improved/assets/83820185/2ddd6c9c-2541-4249-8036-8dd5be1e2f21">

1. Issues에 작업해야할 내용을 입력하고, 해당 Issues 번호를 기반으로 서브 브랜치를 만든다. `feature/{issue-number}-{domain name}-{description}`
- ex. "매칭 게시글(post) 기능을 구현한다." -> 해당 Isseu 번호가 `1`일 경우 -> `feature/1-post-api`
2. 해당(서브) 브랜치에서 작업을 하며 기능별로 commit을 한다.
3. 기능 또는 오류 수정이 완료되었으면 PR을 보낸다.
4. `mater` 브랜치에 합치기 전에 해당(서브) 브랜치에서 코드를 테스트 해본다. (먼저 배포하여 사용해 본다)
5. 제대로 동작하면 `master` 브랜치에 Merge한다.


## Reference

- https://docs.github.com/en/get-started/quickstart/github-flow