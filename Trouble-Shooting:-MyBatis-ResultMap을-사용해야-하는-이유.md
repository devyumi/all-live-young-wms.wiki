## Trouble Shooting: MyBatis `ResultMap`을 사용해야 하는 이유
`Join` 연산이 필요한 테이블을 `SELECT` 할 때 `ResultMap`을 사용해야 하는 이유에 대해 정리합니다.

<br>

## 문제 발생
Expense 테이블을 전체 조회하기 위해 `Expense.xml`에 `findAll` `SELECT` 태그를 작성하였다.

하지만, 결과값을 제대로 매핑해오지 못하는 오류가 발생하였다.

<img src="https://github.com/user-attachments/assets/9bb9fe9b-ecec-4779-93ec-e4976c9fa83c">

<br><br>

## 원인
오류가 발생한 원인은 크게 2가지였다.

<br>

### 1. MyBatis는 테이블 간 관계를 명시적으로 정의하지 않으면 오류가 발생한다.
가령, JPA를 사용할 경우 Entity에서 @ManyToOne를 사용하여 Entity 간 연관 관계를 설정할 수 있다.

하지만, MyBatis는 domain에서 연관 관계를 매핑하는 작업을 하지 않으므로 xml에서 매핑 처리를 진행해야 한다.

<br>

### 2. Expense 테이블은 Warehouse 테이블과 `N:1` 관계이며, `Join` 연산 후의 결과값이 Java 객체와 매핑이 필요하다.

Expense 테이블을 조회 시 `Join Warehouse w ...`과 같은 SQL 문을 사용하게 된다. 이때, Warehouse의 id 값을 가져오기 위해서는 `w.id`를 사용해야 한다.

그러나, Warehouse domain에서는 `w.id` 가 아닌 `id`라는 필드명이 사용된다.

이와 같이 `Join`연산을 사용하면 별칭(alias)이 사용되기 마련인데, alias를 domain에 그대로 적용하는 것은 Java의 기본적인 코드 컨벤션에 어긋난다.

따라서 `ResultMap`을 활용하여 SQL 결과를 객체 필드에 적절히 매핑하는 과정이 필수적이다.

<img src="https://github.com/user-attachments/assets/e25ea0ea-9399-4191-9ee7-1f27621ca708" height="300">

<br><br>

## 해결
다음과 같이 `ResultMap`을 정의하면 전체 조회가 정상적으로 작동한다.

<img src="https://github.com/user-attachments/assets/f12ca48a-7c83-4916-87bd-c7bf1ee3e9d3">
<img src="https://github.com/user-attachments/assets/0af4cbea-f2e7-45ab-b153-753891828eaa">

<br><br>

## 결론: `ResultMap`을 사용해야 하는 이유
트러블 슈팅을 통해 `ResultMap`을 사용해야 하는 이유를 정리하면 다음과 같다.

```
1. 복잡한 결과 매핑을 관리할 수 있다. (Join 연산 등)

2. 중복 없이 결과값을 객체로 변환할 수 있다.

3. SQL 쿼리와 Java 객체를 분리한다.

4. 가독성 및 유지보수성을 향상된다.
```
