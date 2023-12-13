## 🔧 브랜치 전략

### 브랜치 전략 결정
 - Git Flow vs GitHub Flow
   - GitHub Flow : 작은 규모의 개발팀이 민첩하게 사용하기 좋음
   - Git Flow : 근데 dev 브랜치는 있었으면 좋겠음
#### 결론 : 절충해서 master-dev-feature 3개를 사용하는 것으로
 - dev-feature는 GitHub Flow로
 - master에 배포할때는 테스트 철저!

### dev 브랜치
#### dev 브랜치를 BE, AOS 따로 관리할 것인가?
 - 기본적으로 간결하게 가져가는게 좋다고 생각햇음
 - 그러나 BE, AOS의 작업 내역을 편하게 보려면 나누는 것도 좋음
#### 결론 : 커맨드라인 명령어로 아름답게 나눠보는 것을 도전. 추후 불편하면 수정 가능.

### Reference
 - [Git 브랜치 전략 (feat. Git Flow, Github Flow)](https://hudi.blog/git-branch-strategy/)
 - [📈 깃 브랜치 전략 정리 - Github Flow / Git Flow](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-github-flow-git-flow-%F0%9F%93%88-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5)