# 실전! Querydsl

## 1. 프로젝트 환경설정

### 1.1 스프링 부트 3.x 환경 주의사항

* **Java 17 이상**이 필수다.
* Java EE에서 Jakarta EE로 바뀌며 패키지명이 `javax.*`에서 **`jakarta.*`** 로 변경됐다(`jakarta.persistence.Entity`, `jakarta.annotation.PostConstruct`, `jakarta.validation.*`).
* H2 데이터베이스는 **2.1.214 이상**을 쓴다(H2 1.4.198부터 `MVCC` 옵션이 제거됐다).

### 1.2 `build.gradle` 설정 (스프링 부트 3.x + Querydsl 5.0)

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.9.0'
    compileOnly 'org.projectlombok:lombok'
    runtimeOnly 'com.h2database:h2'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'

    // Querydsl 추가 (Jakarta EE 기준)
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    annotationProcessor "com.querydsl:querydsl-apt:${dependencyManagement.importedProperties['querydsl.version']}:jakarta"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api"
}

clean {
    delete file('src/main/generated')
}
```

> [!NOTE]
> Q-Type 파일(`QMember`, `QTeam` 등)은 컴파일 시점에 자동 생성되므로 **Git 버전 관리에서 제외**하는 것이 좋다.
> `./gradlew clean compileJava` 또는 IntelliJ Gradle 태스크로 생성 여부를 확인한다.

### 1.3 `application.yml` 설정

```yaml
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/querydsl
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        format_sql: true
        use_sql_comments: true # 실행되는 JPQL을 주석으로 출력

logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.orm.jdbc.bind: trace # Hibernate 6 바인딩 파라미터 출력
```

---

## 2. 예제 도메인 모델

회원(`Member`)과 팀(`Team`) 사이의 다대일(N:1) 양방향 연관관계를 사용한다. 외래 키(`team_id`)를 가진 **`Member.team`이 연관관계의 주인**이고 `Team.members`는 `mappedBy = "team"`이 붙은 읽기 전용 반대편 참조다.

* **`@NoArgsConstructor(access = AccessLevel.PROTECTED)`**: JPA 스펙상 기본 생성자가 필수지만 외부에서 함부로 생성하지 못하게 막는다.
* **`@ToString(of = {"id", "username", "age"})`**: 연관관계 필드를 빼 순환 참조 무한 루프를 방지한다.
* **`changeTeam(Team team)`**: 연관관계 편의 메서드로 양쪽 참조를 한 번에 맞춘다.

---

## 3. 기본 문법

### 3.1 JPQL vs Querydsl과 Q-Type 생성

JPQL은 문자열이라 실행 시점에야 오타가 드러나지만 Querydsl은 **자바 코드로 작성해 컴파일 시점에 오류를 잡는 JPQL 빌더**다. 파라미터 바인딩도 자동으로 처리한다.

![Q-Type 생성과 JPQL 빌더 동작 흐름](./images/qdsl_01_compile_flow.svg)

```java
// JPAQueryFactory는 EntityManager를 주입받아 생성
// 스프링의 EntityManager는 트랜잭션마다 영속성 컨텍스트를 분리하므로 필드로 두어도 멀티쓰레드 안전하다
JPAQueryFactory queryFactory = new JPAQueryFactory(em);

Member findMember = queryFactory
    .select(member) // import static study.querydsl.entity.QMember.*;
    .from(member)
    .where(member.username.eq("member1"))
    .fetchOne();
```

* 같은 테이블을 자기 조인할 때만 `new QMember("m1")`처럼 별칭을 따로 주고, 평소에는 기본 인스턴스(`QMember.member` static import)를 쓴다.

### 3.2 검색 조건, 결과 조회, 정렬, 페이징

```java
// where()에 쉼표(,)로 나열하면 AND 결합 + null 조건 자동 무시
List<Member> result = queryFactory
    .selectFrom(member)
    .where(
        member.username.eq("member1"),
        member.age.between(10, 30)
    )
    .orderBy(member.age.desc(), member.username.asc().nullsLast())
    .offset(0)
    .limit(10)
    .fetch();
```

* **주요 조건 메서드**: `eq()`, `ne()`, `isNotNull()`, `in()`, `notIn()`, `between()`, `goe()`(≥), `gt()`(>), `loe()`(≤), `lt()`(<), `like()`, `contains()`, `startsWith()`
* **결과 조회 메서드**:
  * `fetch()`: 리스트 조회(없으면 빈 리스트)
  * `fetchOne()`: 단건 조회(없으면 `null`, 2건 이상이면 `NonUniqueResultException`)
  * `fetchFirst()`: `limit(1).fetchOne()`
  * `fetchResults()` / `fetchCount()`: Querydsl 5.0부터 **deprecated**(아래 8절 참고)

### 3.3 집합과 그룹핑

```java
List<Tuple> result = queryFactory
    .select(team.name, member.age.avg())
    .from(member)
    .join(member.team, team)
    .groupBy(team.name)
    .having(member.age.avg().gt(10))
    .fetch();
```

`count()`, `sum()`, `avg()`, `max()`, `min()` 등 JPQL 집합 함수를 그대로 지원한다.

### 3.4 조인 (기본 조인, ON절, 페치 조인)

1. **기본 조인**: `join(member.team, team)`, `leftJoin()`, `rightJoin()`
2. **세타 조인**: `from(member, team).where(member.username.eq(team.name))` (연관관계 없는 필드로 내부 조인)
3. **ON절 조인**:
   * 조인 대상 필터링: `leftJoin(member.team, team).on(team.name.eq("teamA"))` *(내부 조인이면 `where`절과 같으므로 외부 조인일 때만 사용)*
   * 연관관계 없는 엔티티 외부 조인: `leftJoin(team).on(member.username.eq(team.name))` *(일반 조인과 달리 인자가 `team` 하나만 들어감)*
4. **페치 조인(`fetchJoin()`)**: 연관 엔티티를 SQL 한 번으로 함께 조회해 N+1 문제를 막는다.

```java
Member findMember = queryFactory
    .selectFrom(member)
    .join(member.team, team).fetchJoin()
    .where(member.username.eq("member1"))
    .fetchOne();
```

### 3.5 서브 쿼리, `Case` 문, 상수·문자 더하기

* **서브 쿼리**: `com.querydsl.jpa.JPAExpressions`로 `where`·`select` 절 서브 쿼리를 작성한다. 메인 쿼리와 별칭이 겹치지 않도록 **`new QMember("memberSub")`** 를 따로 만든다.
  * JPQL 한계상 **`from` 절 서브 쿼리(인라인 뷰)는 지원하지 않는다.** 조인으로 풀거나, 쿼리를 두 번 나눠 실행하거나, 네이티브 SQL을 써야 한다.
* **`Case` 문**: 단순 조건은 `when().then().otherwise()`, 복잡한 조건은 `new CaseBuilder()`를 쓴다. `NumberExpression` 변수로 빼면 `select`와 `orderBy`에서 함께 재사용할 수 있다.
* **상수·문자 더하기**: `Expressions.constant("A")`, `member.username.concat("_").concat(member.age.stringValue())` (`stringValue()`는 `ENUM` 등 비문자 타입 변환에 자주 쓴다).

---

## 4. 중급 문법

### 4.1 프로젝션과 DTO 조회

프로젝션 대상이 하나면 해당 타입을 그대로 반환하고, 둘 이상이면 `Tuple`(리포지토리 내부용 권장)이나 DTO로 받는다.

| 방식 | 특징 | 장단점 |
| :--- | :--- | :--- |
| **`Projections.bean()`** | Setter 기반 프로퍼티 접근 | 기본 생성자와 Setter 필요 |
| **`Projections.fields()`** | 필드 직접 접근 | Getter/Setter 없어도 됨. 이름 다르면 `.as("별칭")` 또는 `ExpressionUtils.as()` |
| **`Projections.constructor()`** | 생성자 파라미터 순서 매칭 | DTO를 순수하게 유지. 단, 파라미터 오류를 **런타임에야 발견** |
| **`@QueryProjection`** | 생성자에 애노테이션 부착 → `new QMemberDto(...)` | **컴파일 시점 타입 체크**(가장 안전). 단, DTO가 Querydsl에 의존하고 Q파일 생성 필요 |

```java
// @QueryProjection 활용
List<MemberDto> result = queryFactory
    .select(new QMemberDto(member.username, member.age))
    .from(member)
    .fetch();
```

### 4.2 동적 쿼리 (`BooleanBuilder` vs `Where` 다중 파라미터)

실무에서는 가독성과 재사용성이 뛰어난 **`Where` 다중 파라미터(`BooleanExpression`)** 방식을 우선 권장한다.

![Where 다중 파라미터 동적 쿼리와 null 무시 규칙](./images/qdsl_02_dynamic_where.svg)

```java
public List<MemberTeamDto> search(MemberSearchCondition condition) {
    return queryFactory
        .select(new QMemberTeamDto(
            member.id,
            member.username,
            member.age,
            team.id,
            team.name))
        .from(member)
        .leftJoin(member.team, team)
        .where(
            usernameEq(condition.getUsername()),
            teamNameEq(condition.getTeamName()),
            ageGoe(condition.getAgeGoe()),
            ageLoe(condition.getAgeLoe())
        )
        .fetch();
}

private BooleanExpression usernameEq(String username) {
    return hasText(username) ? member.username.eq(username) : null;
}

private BooleanExpression teamNameEq(String teamName) {
    return hasText(teamName) ? team.name.eq(teamName) : null;
}

private BooleanExpression ageGoe(Integer ageGoe) {
    return ageGoe != null ? member.age.goe(ageGoe) : null;
}

private BooleanExpression ageLoe(Integer ageLoe) {
    return ageLoe != null ? member.age.loe(ageLoe) : null;
}
```

### 4.3 벌크 연산과 SQL 함수 호출

```java
// 벌크 수정 (실행 후 반드시 em.flush(); em.clear(); 호출 권장)
long count = queryFactory
    .update(member)
    .set(member.age, member.age.add(1))
    .where(member.age.lt(28))
    .execute();

// 벌크 삭제
long deleted = queryFactory
    .delete(member)
    .where(member.age.gt(18))
    .execute();
```

* 벌크 연산은 영속성 컨텍스트를 무시하고 DB에 직접 SQL을 실행한다. 실행 직후 **`em.flush(); em.clear();`** 로 1차 캐시를 비워야 데이터 불일치를 막는다.
* **SQL 함수**: DB 방언(Dialect)에 등록된 함수는 `Expressions.stringTemplate("function('replace', {0}, {1}, {2})", member.username, "member", "M")`으로 호출하고, `lower()` 같은 ANSI 표준 함수는 Querydsl 내장 메서드로 바로 쓴다.

---

## 5. 실무 활용 - 순수 JPA와 Querydsl

* **`JPAQueryFactory` 스프링 빈 등록**: `@Bean JPAQueryFactory jpaQueryFactory(EntityManager em)`으로 등록해 주입받아도 된다. 스프링이 넣어주는 `EntityManager`는 트랜잭션 단위로 진짜 영속성 컨텍스트를 찾아주는 프록시이므로 동시성 문제가 없다.
* **검색 조건 DTO와 프로파일 분리**: `MemberSearchCondition`(또는 `MemberCond`)으로 검색 조건을 묶고, 초기 샘플 데이터 로딩 클래스(`InitMember`)에는 `@Profile("local")`을 붙여 테스트(`test` 프로파일)에 영향을 주지 않도록 분리한다.
* **`@PostConstruct`와 `@Transactional` 분리**: 스프링 AOP 프록시 초기화 시점 문제 때문에 `@PostConstruct` 메서드 안에서 `@Transactional`을 함께 쓰지 않고 별도 내부 서비스(`InitMemberService`)에 위임해 호출한다.

---

## 6. 실무 활용 - 스프링 데이터 JPA와 Querydsl

### 6.1 사용자 정의 리포지토리 연동

1. `MemberRepositoryCustom` 인터페이스에 Querydsl 메서드 시그니처를 선언한다.
2. `MemberRepositoryImpl`(또는 `MemberRepositoryCustomImpl`) 클래스에서 `JPAQueryFactory`로 구현한다.
3. 메인 `MemberRepository`에서 `JpaRepository<Member, Long>, MemberRepositoryCustom`을 함께 상속한다.

### 6.2 페이징 연동과 Count 쿼리 최적화

Querydsl 5.0부터는 `fetchResults()`와 `fetchCount()` 대신 **데이터 쿼리와 Count 쿼리를 분리**하고 `PageableExecutionUtils.getPage()`로 최적화한다.

![PageableExecutionUtils 기반 Count 쿼리 분리 최적화](./images/qdsl_03_paging_count.svg)

```java
import org.springframework.data.support.PageableExecutionUtils; // 최신 패키지 위치

public Page<MemberTeamDto> searchPageComplex(MemberSearchCondition condition, Pageable pageable) {
    List<MemberTeamDto> content = queryFactory
        .select(new QMemberTeamDto(
            member.id,
            member.username,
            member.age,
            team.id,
            team.name))
        .from(member)
        .leftJoin(member.team, team)
        .where(
            usernameEq(condition.getUsername()),
            teamNameEq(condition.getTeamName()),
            ageGoe(condition.getAgeGoe()),
            ageLoe(condition.getAgeLoe())
        )
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();

    JPAQuery<Long> countQuery = queryFactory
        .select(member.count()) // select count(member.id), count(*)는 Wildcard.count
        .from(member)
        .leftJoin(member.team, team)
        .where(
            usernameEq(condition.getUsername()),
            teamNameEq(condition.getTeamName()),
            ageGoe(condition.getAgeGoe()),
            ageLoe(condition.getAgeLoe())
        );

    return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
}
```

* `PageableExecutionUtils.getPage()`는 **첫 페이지이면서 결과 크기가 `pageSize`보다 작을 때** 또는 **마지막 페이지이면서 결과 크기가 `pageSize`보다 작을 때** Count 쿼리를 아예 생략한다.
* `Pageable`의 `Sort`는 루트 엔티티를 넘는 조인 정렬에서 깨지기 쉽다. 복잡한 동적 정렬은 파라미터를 직접 받아 `OrderSpecifier`로 매핑하는 편이 안전하다.

---

## 7. 스프링 데이터 JPA가 제공하는 Querydsl 기능의 한계

| 기능 | 장점 | 실무 한계 |
| :--- | :--- | :--- |
| **`QuerydslPredicateExecutor`** | `Pageable`, `Sort` 지원, 간단한 조건 즉시 조회 | **묵시적 조인 외 `left join` 불가**, 서비스 계층이 Querydsl에 의존 |
| **Querydsl Web 지원** | 컨트롤러에서 쿼리 파라미터를 `Predicate`로 바로 수신 | 단순 조건만 가능, **컨트롤러가 Querydsl에 의존** |
| **`QuerydslRepositorySupport`** | `applyPagination()`으로 페이징 변환, `EntityManager` 제공 | Querydsl 3.x 대상 설계 → `from()` 시작, `JPAQueryFactory` 미제공, **`Sort` 오류** |

* **대안**: 위 기능들을 억지로 쓰기보다 `Querydsl4RepositorySupport` 같은 자체 지원 추상 클래스를 만들거나, **사용자 정의 리포지토리 / 조회 전용 리포지토리(`MemberQueryRepository`)** 에서 `JPAQueryFactory`를 직접 쓰는 편이 깔끔하다.

---

## 8. 스프링 부트 3.x–4.x / Querydsl 5.0+ 핵심 변경사항

| 구분 | 기존 강의 기준 (Boot 2.x / Querydsl 4.x) | 최신 환경 (Boot 3.x–4.x / Querydsl 5.0+ & OpenFeign Fork) |
| :--- | :--- | :--- |
| **Gradle 의존성 & 패키지** | `com.ewerk.gradle.plugins.querydsl`, `javax.*` | Boot 3.x: `com.querydsl:querydsl-jpa:5.0.0:jakarta` (`:jakarta` 분류자 필수). 원본 저장소 유지보수 중단 이후 **OpenFeign 포크(`io.github.openfeign.querydsl:7.x`)** 권장 |
| **`PageableExecutionUtils`** | `org.springframework.data.repository.support.PageableExecutionUtils` | **`org.springframework.data.support.PageableExecutionUtils`** 로 패키지 이동 |
| **`fetchResults()` / `fetchCount()`** | 자동 count 쿼리 생성용으로 사용 | **Deprecated(향후 미지원)**. 복잡한 쿼리에서 count가 깨지므로 `contentQuery.fetch()` + `countQuery.select(member.count()).fetchOne()`으로 분리 필수 |
| **`Page` JSON 직렬화** | `PageImpl` 직접 반환 | **Spring Data 3.3+**: `PagedModel` 및 `spring.data.web.pageable.serialization-mode: via-dto` 권장 |
| **StringUtils `isEmpty()`** | `StringUtils.isEmpty()` 사용 | 스프링 5.3+ deprecated → **`StringUtils.hasText()`** 사용 |

---

## 9. 최종 요약

1. **Q-Type & 컴파일 검증**: APT가 엔티티를 읽어 Q-Type을 만들고 자바 코드로 쿼리를 작성해 오타를 컴파일 시점에 잡는다.
2. **동적 쿼리 정석**: `BooleanBuilder`보다 `where()` 다중 파라미터 + `BooleanExpression` 메서드 분리가 가독성과 재사용성에서 유리하다.
3. **DTO 프로젝션**: 타입 안전성이 중요하면 `@QueryProjection`, DTO의 Querydsl 의존을 피하려면 `Projections.constructor()` / `fields()`를 쓴다.
4. **페이징 최적화**: deprecated된 `fetchResults()`·`fetchCount()` 대신 데이터 쿼리와 Count 쿼리를 나누고 `PageableExecutionUtils.getPage(..., countQuery::fetchOne)`로 불필요한 Count 쿼리를 생략한다.
5. **벌크 연산과 조인**: 벌크 연산 후에는 `em.flush(); em.clear();`로 영속성 컨텍스트를 초기화하고, `from` 절 서브 쿼리가 필요하면 조인·쿼리 분리·네이티브 SQL로 우회한다.
6. **최신 환경 대응**: `jakarta` 분류자, 이동된 `PageableExecutionUtils` 패키지, `StringUtils.hasText()`, 그리고 보안·호환성 대응을 위한 OpenFeign Querydsl 포크를 챙긴다.
