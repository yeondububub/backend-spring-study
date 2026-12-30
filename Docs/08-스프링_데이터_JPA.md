# 스프링 데이터 JPA

## 1. 프로젝트 환경설정

스프링 데이터 JPA 환경을 세팅할 때는 스프링 부트 3.x 이상이 요구하는 자바 버전과 H2 호환성을 먼저 맞추고 하이버네이트 SQL 및 파라미터 로깅을 설정한다.

### 1.1 프로젝트 생성과 필수 요구사항

`start.spring.io`에서 Gradle(Groovy) 프로젝트를 만들고 `spring-boot-starter-data-jpa`, `spring-boot-starter-web`, `h2`, `lombok`을 추가한다.

* **Java 17 이상 필수**: 스프링 부트 3.0부터 최소 자바 기준이 17로 올라갔다.
* **`javax.*` → `jakarta.*` 전환**: Java EE에서 Jakarta EE로 바뀌며 패키지명이 일괄 변경됐다.
  * JPA: `javax.persistence.Entity` → `jakarta.persistence.Entity`
  * 라이프사이클: `javax.annotation.PostConstruct` → `jakarta.annotation.PostConstruct`
  * Bean Validation: `javax.validation.*` → `jakarta.validation.*`
* **H2 데이터베이스**: 2.1.214 이상을 설치해 연동한다.

### 1.2 주요 라이브러리와 `p6spy` 로깅

* **`spring-boot-starter-data-jpa`**: AOP, JDBC, HikariCP, Hibernate ORM, Spring Data JPA 핵심 모듈을 한꺼번에 묶어 제공한다.
* **`p6spy` 파라미터 로깅**: 개발 중 실행되는 SQL에 바인딩된 파라미터까지 보려면 스프링 부트 3.0+ 환경에서 `com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.9.0` 이상을 추가한다.

### 1.3 `application.yml` 설정

```yaml
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/datajpa
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.orm.jdbc.bind: trace # Hibernate 6 바인딩 파라미터 출력
```

* **`ddl-auto: create`**: 앱을 띄울 때 기존 테이블을 `DROP`하고 엔티티 매핑 정보대로 다시 만든다(개발 전용).
* **IntelliJ 실행 속도 개선**: `Settings → Build Tools → Gradle → Build and run using`을 `IntelliJ IDEA`로 바꾸면 실행 속도가 빨라진다.

---

## 2. 예제 도메인 모델

회원(`Member`)과 팀(`Team`) 사이의 다대일(N:1) 양방향 연관관계를 기준으로 예제를 구성한다.

* **`Member` 엔티티**: `member_id`, `username`, `age`, `team` 필드를 가진다. `@ManyToOne(fetch = FetchType.LAZY)`와 `@JoinColumn(name = "team_id")`를 붙여 외래 키(FK)를 관리하는 연관관계의 주인이 된다.
* **`Team` 엔티티**: `team_id`, `name`, `members` 필드를 가진다. `@OneToMany(mappedBy = "team")`을 선언해 주인(`Member.team`)의 읽기 전용 반대편 참조를 구성한다.

### 롬복 활용과 엔티티 구현 수칙

| 구분 | 애노테이션 및 설정 | 실무 수칙과 이유 |
| :--- | :--- | :--- |
| **Setter 관리** | `@Setter` 사용 금지·최소화 | 무분별한 상태 변경을 막고 비즈니스 메서드로 변경 지점을 드러낸다. |
| **기본 생성자** | `@NoArgsConstructor(access = AccessLevel.PROTECTED)` | JPA 스펙상 기본 생성자가 필수지만 외부에서 함부로 생성하지 못하게 `PROTECTED`로 막는다. |
| **`ToString` 설정** | `@ToString(of = {"id", "username", "age"})` | 연관관계 필드를 넣으면 상호 호출로 무한 루프가 나므로 자체 필드만 지정한다. |
| **연관관계 편의 메서드** | `changeTeam(Team team)` | 순수 객체 상태를 고려해 양쪽 참조를 한 번에 안전하게 맞춘다. |

---

## 3. 공통 인터페이스 기능

스프링 데이터 JPA는 반복되는 기본 CRUD 코드를 없애고 인터페이스 선언만으로 데이터 접근 계층을 자동 완성한다.

* **순수 JPA (`MemberJpaRepository`)**: `@PersistenceContext`로 `EntityManager`를 주입받아 `persist()`, `remove()`, `find()`, JPQL을 직접 써야 한다.
* **스프링 데이터 JPA (`MemberRepository`)**: `extends JpaRepository<Member, Long>`만 선언하면 앱 실행 시점에 동적 프록시로 구현 클래스를 만들어 스프링 빈으로 등록한다(`@Repository` 생략 가능).

![공통 인터페이스 계층과 SimpleJpaRepository 구현체](./images/sdjpa_01_repository_hierarchy.svg)

### 주요 메서드 동작 특성

* **`save(S)`**: 신규 엔티티면 `persist()`, 기존 엔티티면 `merge()`를 호출한다.
* **`delete(T)`**: 엔티티 단건을 삭제한다(내부적으로 `EntityManager.remove()`).
* **`findById(ID)`**: 식별자로 조회해 `Optional<T>`로 반환한다(`EntityManager.find()`).
* **`getReferenceById(ID)`** *(구 `getOne(ID)`)*: 프록시 객체 상태로 조회한다(`EntityManager.getReference()`).
* **`findAll(...)`**: 전체 조회나 `Sort`, `Pageable` 기반 정렬·페이징 조회를 실행한다.

---

## 4. 쿼리 메서드 기능

### 4.1 쿼리 메서드 작성 3가지 패턴

1. **메서드 이름으로 쿼리 생성**: `findByUsernameAndAgeGreaterThan(String username, int age)`처럼 명명 규칙을 해석해 JPQL을 자동 생성한다(`find…By`, `read…By`, `count…By`, `exists…By`, `delete…By`, `findDistinct`, `findFirst3` 등). 필드명 오타는 앱 로딩 시점에 바로 잡힌다.
2. **JPA `NamedQuery` 호출**: 엔티티에 `@NamedQuery`를 두고 호출하는 방식이지만 실무에서는 거의 쓰지 않는다.
3. **`@Query` 직접 정의**: 정적 JPQL을 메서드 위에 바로 적는 방식으로 실무에서 가장 많이 쓴다. 메서드 이름이 길어지는 문제를 피하면서도 앱 로딩 시점에 JPQL 문법 오류를 검증해 준다.

### 4.2 값·DTO 조회와 파라미터 바인딩

```java
// 단순 값 조회
@Query("select m.username from Member m")
List<String> findUsernameList();

// DTO 직접 조회 (JPQL new 생성자 문법)
@Query("select new study.datajpa.dto.MemberDto(m.id, m.username, t.name) from Member m join m.team t")
List<MemberDto> findMemberDto();
```

* **파라미터 바인딩**: 위치 기반(`?1`)은 순서가 바뀔 때 위험하므로 항상 `@Param("name")` 이름 기반 바인딩을 쓴다. `in` 절 컬렉션 바인딩(`List<String> names`)도 지원한다.
* **반환 타입 처리**:
  * `List<Member>`: 결과가 없으면 빈 리스트를 돌려준다.
  * `Member` / `Optional<Member>`: 순수 JPA `getSingleResult()`는 결과가 없을 때 `NoResultException`을 던지지만 스프링 데이터 JPA는 이를 감춰 `null`(또는 `Optional.empty()`)을 반환한다. 단, 결과가 2건 이상이면 `NonUniqueResultException`이 난다.

### 4.3 페이징과 정렬

`Sort`와 `Pageable`(구현체 `PageRequest.of(page, size, sort)`)로 페이징과 정렬 조건을 넘긴다.

| 반환 타입 | Count 쿼리 실행 | 반환 데이터와 활용 |
| :--- | :--- | :--- |
| **`Page<T>`** | **실행함** | 목록 + 전체 건수·페이지 수(`totalCount`). 일반 웹 목록 페이징용 |
| **`Slice<T>`** | **실행 안 함** | `limit + 1`만 조회해 다음 페이지 유무 확인. 모바일 더보기·무한 스크롤용 |
| **`List<T>`** | **실행 안 함** | 페이징된 데이터 목록만 반환 |

* **DTO 변환과 Count 쿼리 분리**: API 응답 시 엔티티 대신 `Page.map(MemberDto::new)`로 DTO로 바꾼다. 조인이 무거운 쿼리는 `@Query(value = "...", countQuery = "...")`로 카운트 쿼리의 불필요한 조인을 떼어낸다.
* **Hibernate 6 Left Join 최적화**: 스프링 부트 3(Hibernate 6)+에서는 `left join`을 써도 `SELECT`나 `WHERE`에서 조인 대상 엔티티를 쓰지 않으면 하이버네이트가 조인을 생략한다. 연관 데이터를 함께 가져오려면 `left join fetch m.team`처럼 페치 조인을 명시해야 한다.

### 4.4 벌크성 수정 쿼리, `@EntityGraph`, Hint & Lock

* **벌크성 수정 쿼리(`@Modifying`)**: 벌크 `UPDATE`·`DELETE`는 영속성 컨텍스트를 거치지 않고 DB에 바로 SQL을 날려 1차 캐시와 DB 상태가 어긋날 수 있다. **`@Modifying(clearAutomatically = true)`** 로 연산 직후 영속성 컨텍스트를 자동 비워야 안전하다.
* **`@EntityGraph`**: JPQL 페치 조인 대신 `@EntityGraph(attributePaths = {"team"})`으로 간편하게 `LEFT OUTER JOIN` 페치 조인을 적용해 N+1 문제를 막는다.
* **JPA Hint**: `@QueryHints(@QueryHint(name = "org.hibernate.readOnly", value = "true"))`로 읽기 전용 스냅샷 생성을 막아 메모리를 아낀다.
* **JPA Lock**: `@Lock(LockModeType.PESSIMISTIC_WRITE)`로 DB 레벨 비관적 락을 건다.

---

## 5. 확장 기능

### 5.1 사용자 정의 리포지토리

Querydsl, `JdbcTemplate`, `EntityManager`를 직접 써야 하는 복잡한 동적 쿼리를 메인 리포지토리에 합칠 때 쓴다.

![사용자 정의 리포지토리 다중 상속과 자동 연결](./images/sdjpa_03_custom_repo.svg)

1. 사용자 정의 인터페이스(`MemberRepositoryCustom`)를 만든다.
2. `MemberRepositoryImpl`(또는 `MemberRepositoryCustomImpl`) 규칙에 맞춰 구현 클래스를 작성한다.
3. 메인 `MemberRepository`에서 `JpaRepository`와 `MemberRepositoryCustom`을 함께 상속하면 스프링 데이터 JPA가 구현체를 자동 스캔해 연결한다.

### 5.2 Auditing (생성·수정 이력 자동 추적)

* 설정 클래스에 `@EnableJpaAuditing`을 붙이고 공통 상위 클래스에 `@MappedSuperclass`와 `@EntityListeners(AuditingEntityListener.class)`를 선언한다.
* **`@CreatedDate`**, **`@LastModifiedDate`**, **`@CreatedBy`**, **`@LastModifiedBy`** 를 쓰고 작성자 추적이 필요하면 `AuditorAware<String>` 빈을 등록한다.
* 실무에서는 등록일·수정일만 담은 `BaseTimeEntity`를 두고, 등록자·수정자까지 필요한 엔티티만 이를 상속한 `BaseEntity`를 쓰도록 계층을 나눈다.

### 5.3 Web 확장 기능

* **도메인 클래스 컨버터**: `@GetMapping("/members/{id}") public String findMember(@PathVariable("id") Member member)`처럼 ID를 엔티티로 바로 받는다. 트랜잭션 밖에서 조회된 준영속 객체이므로 **단순 조회용**으로만 쓴다.
* **`Pageable` 바인딩**: 컨트롤러 인자로 `Pageable`을 받으면 `page`, `size`, `sort` 쿼리 파라미터가 자동 바인딩된다. `@PageableDefault`로 기본값을 지정할 수 있다.

---

## 6. 스프링 데이터 JPA 내부 분석

### 6.1 `SimpleJpaRepository`

공통 인터페이스의 실제 구현 클래스다.
* **`@Repository`**: JPA 예외를 스프링 `DataAccessException` 계층으로 자동 변환한다.
* **`@Transactional(readOnly = true)`**: 클래스 레벨에 읽기 전용 트랜잭션이 걸려 있어 조회 시 불필요한 플러시를 건너뛴다. `save()`, `delete()` 같은 변경 메서드에는 `@Transactional`이 따로 붙어 있다.

### 6.2 `save()`와 신규 엔티티 판단(`isNew` / `Persistable`)

```java
@Transactional
public <S extends T> S save(S entity) {
    if (entityInformation.isNew(entity)) {
        em.persist(entity);
        return entity;
    } else {
        return em.merge(entity);
    }
}
```

![save() 호출 시 isNew() 판단과 persist vs merge 분기](./images/sdjpa_02_save_isnew_flow.svg)

* **기본 `isNew()` 기준**: 객체 타입 ID(`Long`)는 `null`, 기본 타입 ID(`long`)는 `0`일 때 신규 엔티티로 본다.
* **직접 ID 할당 시 문제**: `@GeneratedValue` 없이 ID를 직접 넣어 `save()`를 부르면 `isNew()`가 `false`가 되어 `em.merge()`가 실행된다. `merge()`는 DB에 행이 있는지 **먼저 `SELECT` 쿼리를 날리므로** 비효율이 생긴다.
* **해결책**: 엔티티가 **`Persistable<ID>`** 를 구현해 `@CreatedDate` 필드가 `null`인지로 `isNew()`를 재정의하면 불필요한 `SELECT` 없이 바로 `em.persist()`가 실행된다.

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Item implements Persistable<String> {

    @Id
    private String id;

    @CreatedDate
    private LocalDateTime createdDate;

    public Item(String id) {
        this.id = id;
    }

    @Override
    public String getId() {
        return id;
    }

    @Override
    public boolean isNew() {
        return createdDate == null;
    }
}
```

---

## 7. 나머지 기능과 실무 평가

| 기능 | 개요 | 실무 평가 |
| :--- | :--- | :--- |
| **Specifications (명세)** | JPA Criteria 기반 `where()`, `and()`, `or()` 동적 조건 조합 | Criteria 코드가 지나치게 복잡해 유지보수가 힘들다 → **Querydsl 권장** |
| **Query By Example** | 도메인 객체(Probe)와 `ExampleMatcher`로 조건 생성 | `LEFT JOIN` 불가, 조건 매칭이 단순함 → **Querydsl 권장** |
| **Projections** | 엔티티 전체 대신 필요한 필드만 인터페이스·DTO로 조회 | Root 엔티티만 조회할 때 유용. 조인이 섞이면 최적화 효과가 사라져 복잡한 경우 **Querydsl 권장** |
| **네이티브 쿼리** | `@Query(value = "SELECT ...", nativeQuery = true)` | 로딩 시점 문법 검증 불가, 동적 쿼리 불편 → 복잡하면 **`JdbcTemplate` / `JdbcClient` / MyBatis 권장** |

```java
@Query(value = "SELECT m.member_id as id, m.username, t.name as teamName FROM member m left join team t ON m.team_id = t.team_id",
       countQuery = "SELECT count(*) from member",
       nativeQuery = true)
Page<MemberProjection> findByNativeProjection(Pageable pageable);
```

---

## 8. 최신 스프링 데이터 JPA(3.x–4.x / Boot 3.x–4.x)와의 차이점

| 구분 | 기존 강의 기준 (Data JPA 2.x / Boot 2.x) | 최신 환경 (Data JPA 3.x–4.x / Boot 3.x–4.x) |
| :--- | :--- | :--- |
| **프록시 단건 조회 메서드** | `getOne(ID)` | **`getReferenceById(ID)`** 사용(`getOne`은 deprecated/제거) |
| **배치 삭제 메서드** | `deleteInBatch()` | **`deleteAllInBatch()`** 로 이름 통일 |
| **`Page` JSON 직렬화** | `PageImpl` 직접 직렬화(내부 구조 노출 경고) | **Data 3.3+**: **`PagedModel`** 및 `spring.data.web.pageable.serialization-mode: via-dto` (또는 `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)`) 권장 |
| **`@Query` 값 표현식** | 단순 SpEL 제한적 지원 | **Data 3.4+**: `@Query` 안에서 SpEL과 프로퍼티 플레이스홀더를 결합한 **Value Expressions** 지원 |
| **AOT 리포지토리 & 생성자** | 런타임 리포지토리 프록시·파싱 위주 | **Data 4.0(Boot 4.0)+**: 빌드 타임 쿼리 코드 생성(**AOT Repositories**), 다중 생성자 엔티티는 **`@PersistenceCreator`** 명시 강화, **JPA 3.2 / Hibernate 7** 기반 |
| **Hibernate 6 조인 최적화** | 작성한 `left join` 그대로 실행 | 미사용 조인 대상의 **`left join` 자동 제거** → 연관 데이터 조회 시 `join fetch` 명시 필수 |

---

## 9. 최종 요약

1. **공통 인터페이스**: `JpaRepository<T, ID>` 상속만으로 기본 CRUD와 페이징·정렬 구현체가 프록시로 자동 등록된다.
2. **쿼리 메서드**: 단순하면 메서드 이름, 조건이 복잡하면 `@Query` JPQL을 쓰고 파라미터는 항상 `@Param` 이름 기반으로 바인딩한다.
3. **페이징과 최적화**: `Page`는 count 쿼리를 실행하고 `Slice`는 `limit + 1`만 조회한다. API 응답은 `Page.map()`으로 DTO로 바꾸고 최신 버전에서는 `VIA_DTO`(`PagedModel`) 직렬화를 쓴다.
4. **벌크 연산과 로딩 최적화**: 벌크 쿼리는 `@Modifying(clearAutomatically = true)`를 붙이고 지연 로딩 N+1은 `@EntityGraph`나 `join fetch`로 해결한다.
5. **확장 기능**: 복잡한 동적 쿼리는 `MemberRepositoryCustom` + `*Impl`로 확장하고 공통 생성·수정 이력은 `Auditing`으로 자동 관리한다.
6. **`save()`와 `Persistable`**: 직접 ID를 할당할 때 `em.merge()`의 불필요한 `SELECT`를 막으려면 `Persistable`을 구현해 `isNew()` 기준을 재정의한다.
