## All Live 榮 Git Branch 전략

- Git-Flow 전략을 사용하도록 한다.
<br>

> a. `main`: 제품 출시 버전을 관리하는 메인 브랜치
>
> b. `develop`: 다음 출시 버전을 위해 개발하는 브랜치
>
> c. `feature`: 새로운 기능을 개발하는 브랜치
>
> d. `release`: 다음 출시 버전을 준비하는 브랜치
>
> e. `hotfix`: 출시된 제품의 버그를 고치기 위한 브랜치

<br>

- 다섯 가지 브랜치 중에 `main`, `develop`, `feature` 브랜치를 우선적으로 사용하도록 한다.
- `feature` 브랜치는 각 기능별로 생성하여 사용하며 merge 시 브랜치를 삭제하도록 한다. (ex. feature/stock)
- merge 권한은 팀장에게 있다.