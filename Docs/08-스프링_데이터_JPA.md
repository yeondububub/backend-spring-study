# 스프링 데이터 JPA

## 1. 프로젝트 환경설정

스프링 데이터 JPA 개발 환경 구축의 핵심은 스프링 부트 3.x 기반 프로젝트에서 요구되는 표준 자바 사양과 H2 데이터베이스 버전 호환성을 확보하고, 하이버네이트 및 SQL 파라미터 로깅 프레임워크를 최적으로 설정하는 데 있다.

### 프로젝트 생성 및 필수 선택사항

스프링 부트 스타터(start.spring.io)를 이용하여 Gradle Groovy 기반 프로젝트를 생성하며, 주요 스타터 모듈로 `spring-boot-starter-data-jpa`, `spring-boot-starter-web`, `h2`, `lombok`을 추가한다.

스프링 부트 3.0 이상 버전을 사용할 때에는 다음 필수 제약사항을 준수해야 한다:
- **자바 버전**: Java 17 이상을 반드시 사용해야 한다.
- **패키지명 변경**: 자바 및 오라클 라이선스 변경 정책에 따라 기존 `javax.*` 패키지 명칭이 `jakarta.*`로 일괄 개편되었다.
  - JPA 표준 애노테이션: `javax.persistence.Entity` -> `jakarta.persistence.Entity`
  - 라이프사이클 애노테이션: `javax.annotation.PostConstruct` -> `jakarta.annotation.PostConstruct`
  - Bean Validation 애노테이션: `javax.validation.*` -> `jakarta.validation.*`
- **H2 데이터베이스 버전**: Spring Boot 3.x 환경에 맞춰 H2 데이터베이스 2.1.214 버전 이상을 설치 및 연동해야 한다.

### 주요 라이브러리 구성 및 P6Spy 로깅 설정

- **스프링 부트 스타터 라이브러리**: `spring-boot-starter-data-jpa`는 내부적으로 AOP, JDBC, HikariCP 커넥션 풀, 하이버네이트 ORM 및 Spring Data JPA 핵심 모듈을 통합 제공한다.
- **쿼리 파라미터 로깅 (P6Spy)**: 개발 환경에서 실행되는 SQL의 바인딩 파라미터를 출력하기 위해 외부 라이브러리를 사용한다. Spring Boot 3.0 이상 환경에서는 `com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.9.0` 이상의 버전을 의존성에 추가해야 정상 작동한다.

### 데이터베이스 연동 및 JPA 설정

`application.yml` 파일 설정을 통해 H2 데이터베이스 접속 정보와 JPA 실행 옵션을 제어한다.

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
logging.level:
  org.hibernate.SQL: debug
```

- `ddl-auto: create`: 애플리케이션 시작 시점에 기존 스키마를 drop하고 엔티티 매핑 정보를 기반으로 테이블을 재생성한다.
- `logging.level.org.hibernate.SQL: debug`: 하이버네이트가 생성하는 SQL을 로거를 통해 남긴다.
- **IntelliJ 실행 속도 최적화**: IntelliJ IDEA 환경에서 Gradle을 통한 애플리케이션 실행 방식을 `IntelliJ IDEA` 자바 직접 실행 옵션(Preferences -> Build Tools -> Gradle -> Build and run using: IntelliJ IDEA)으로 변경하면 실행 속도를 대폭 향상시킬 수 있다.

## 2. 예제 도메인 모델

데이터 접근 기술을 검증하기 위한 도메인 모델은 회원(`Member`)과 팀(`Team`) 간의 다대일(N:1) 양방향 연관관계를 중심으로 설계한다.

### 엔티티 구조 및 양방향 매핑 설계

- **Member 엔티티**: 식별자(`member_id`), 회원명(`username`), 나이(`age`), 팀 참조(`team`) 필드로 구성된다. 지연 로딩을 위해 `@ManyToOne(fetch = FetchType.LAZY)`을 지정하고 `@JoinColumn(name = "team_id")`을 선언하여 데이터베이스 외래키(FK)의 등록 및 수정 권한을 갖는 연관관계의 주인이 된다.
- **Team 엔티티**: 식별자(`team_id`), 팀명(`name`), 회원 목록(`members`) 필드로 구성된다. `@OneToMany(mappedBy = "team")`을 부착하여 `Member.team` 연관관계 주인에 대응하는 읽기 전용 참조 관계를 구성한다.

### 롬복(Lombok) 활용 및 엔티티 구현 수칙

단순한 코드 절감을 넘어 JPA 동작 메커니즘을 고려한 엔티티 구현 규칙은 다음과 같다.

| 구 분 | 사용 애노테이션 및 설정 | 실무 설계 수칙 및 사유 |
| :--- | :--- | :--- |
| **Setter 관리** | `@Setter` 사용 금지 또는 최소화 | 엔티티 인스턴스의 무분별한 상태 변경을 방지하고 비즈니스 메서드로 변경 지점을 명확히 제어한다. |
| **기본 생성자** | `@NoArgsConstructor(access = AccessLevel.PROTECTED)` | JPA 스펙 표준상 기본 생성자는 필수이나, 객체의 외부 직접 생성을 차단하기 위해 생성자 접근 수준을 PROTECTED로 제한한다. |
| **ToString 설정** | `@ToString(of = {"id", "username", "age"})` | 양방향 연관관계가 설정된 엔티티 필드를 ToString 대상에 포함할 경우 상호 호출에 의한 순환 참조(무한 루프)가 발생하므로 자체 필드만 지정한다. |
| **연관관계 메서드**| `changeTeam(Team team)` | 객체 상태와 연관관계 편의성을 위해 양쪽 객체의 참조를 한 번에 안전하게 설정하는 편의 메서드를 작성한다. |

## 3. 공통 인터페이스 기능

스프링 데이터 JPA는 상투적으로 반복되는 기본 CRUD 코드를 제거하고, 인터페이스 선언만으로 데이터 접근 계층(DAO)을 자동으로 완성하는 공통 인터페이스 기능을 제공한다.

### 순수 JPA 리포지토리와의 구조적 비교

- **순수 JPA 기반 리포지토리 (`MemberJpaRepository`)**: `@PersistenceContext`를 활용해 `EntityManager`를 주입받은 후 `em.persist()`, `em.remove()`, `em.find()`, 그리고 JPQL 구문을 통해 `findAll()` 및 `count()` 메서드를 직접 개발자가 작성해야 했다.
- **스프링 데이터 JPA 리포지토리 (`MemberRepository`)**: `public interface MemberRepository extends JpaRepository<Member, Long>`과 같이 인터페이스를 선언하면, 스프링 데이터 JPA가 애플리케이션 실행 시점에 동적 프록시 기술로 구현 클래스를 자동 생성하여 스프링 빈으로 등록한다 (`@Repository` 애노테이션 생략 가능).

### 공통 인터페이스 계층 구조

스프링 데이터 공통 기술 패키지에서 출발하여 JPA 특화 기능으로 확장되는 계층적 인터페이스 구조를 갖는다.

- `org.springframework.data.repository.Repository` (최상위 마커 인터페이스)
  - `CrudRepository` (기본 생성, 조회, 수정, 삭제 기능 제공)
    - `PagingAndSortingRepository` (정렬 및 페이징 기능 추가)
      - `org.springframework.data.jpa.repository.JpaRepository` (JPA 특화 메서드 제공: `findAll()`, `saveAndFlush()`, `deleteInBatch()` 등)

### 주요 제공 메서드 동작 특성

- `save(S)`: 새로운 엔티티인 경우 저장(`persist`)하고, 이미 존재하는 엔티티인 경우 병합(`merge`)을 실행한다.
- `delete(T)`: 엔티티 단건을 삭제하며 내부적으로 `EntityManager.remove()`를 수행한다.
- `findById(ID)`: 식별자를 기반으로 엔티티를 조회하고 `Optional<T>`으로 반환한다 (내부적으로 `EntityManager.find()` 호출).
- `getOne(ID)`: 엔티티를 프록시 객체 상태로 조회한다 (내부적으로 `EntityManager.getReference()` 호출).
- `findAll(...)`: 조건 없이 모든 엔티티를 조회하거나, `Sort` 및 `Pageable` 파라미터를 적용하여 정렬 및 페이징 조회를 수행한다.

## 4. 쿼리 메소드 기능

스프링 데이터 JPA의 핵심 경쟁력은 메서드 이름 기반의 automatic query generation, 리포지토리 정적 JPQL 정의, 페이징과 정렬 처리, 벌크 연산, 그리고 지연 로딩 성능 최적화 기능에 있다.

### 쿼리 메서드 작성의 3가지 패턴
1. **메서드 이름으로 쿼리 생성**: `findByUsernameAndAgeGreaterThan(String username, int age)`와 같이 지정된 명명 규칙을 해석하여 JPQL을 자동 생성한다.
   - 지원 키워드: `find…By`, `read…By`, `query…By`, `get…By`, `count…By`, `exists…By`, `delete…By`, `findDistinct`, `findFirst3` 등.
   - 장점: 엔티티 필드명이 변경되거나 오타가 존재할 경우 애플리케이션 로딩 시점에 컴파일/파싱 오류로 인지할 수 있다.
2. **JPA NamedQuery 호출**: 엔티티에 `@NamedQuery`를 선언하고 리포지토리에서 호출할 수 있으나 실무에서는 거의 사용되지 않는다.
3. **`@Query` 어노테이션 (리포지토리 메서드에 쿼리 직접 정의)**: 메서드 상단에 정적 JPQL 구문을 직접 작성하는 방식으로 실무에서 가장 광범위하게 쓰인다.
   - 장점: 복잡한 조건으로 인해 메서드 이름이 길어지는 한계를 극복하며, 애플리케이션 파싱 시점에 JPQL 오타 및 문법 오류를 완벽히 검증한다.

### 값 및 DTO 조회 기술
- **단순 값 조회**: `@Query("select m.username from Member m") List<String> findUsernameList();`
- **DTO 직접 조회**: JPQL의 `new` 생성자 문법을 사용하여 DTO 클래스로 조회 결과를 직접 바인딩한다.

```java
@Query("select new study.datajpa.dto.MemberDto(m.id, m.username, t.name) from Member m join m.team t")
List<MemberDto> findMemberDto();
```

### 파라미터 바인딩 및 반환 타입 메커니즘
- **파라미터 바인딩**: 위치 기반 파라미터(`?1`)는 위치 변경에 따른 오류 위험이 크므로 항상 `@Param("name")` 형태의 이름 기반 바인딩을 사용한다. `in` 절 조회를 위한 컬렉션 바인딩(`List<String> names`)도 지원한다.
- **반환 타입 예외 처리**:
  - `List<Member>`: 결과가 없으면 빈 컬렉션을 반환한다.
  - `Member` / `Optional<Member>` (단건): 순수 JPA의 `Query.getSingleResult()`는 결과가 없을 시 `NoResultException` 예외를 발생시키지만, 스프링 데이터 JPA는 이 예외를 내부에서 무시하고 대신 `null`을 반환하도록 다루기 쉽게 처리해 준다. 단, 결과가 2건 이상인 경우 `NonUniqueResultException` 예외가 발생한다.

### 페이징과 정렬
페이징과 정렬 조건 이관을 위해 `Sort` 및 `Pageable` 인터페이스(구현체 `PageRequest.of(page, size, sort)`)를 활용한다.

| 반환 타입 | Count 쿼리 실행 | 반환 데이터 및 활용 목적 |
| :--- | :--- | :--- |
| `Page<T>` | **실행함** | 데이터 목록과 함께 전체 데이터 수 및 전체 페이지 수(`totalCount`) 계산 결과 반환. 웹 목록 페이징에 주로 사용. |
| `Slice<T>` | **실행 안 함** | 추가 count 쿼리 없이 `limit + 1`을 조회하여 다음 페이지 존재 여부만 확인. 모바일 스크롤 UX에 활용. |
| `List<T>` | **실행 안 함** | 추가 count 쿼리 없이 페이징 처리된 데이터 목록만 반환. |

- **DTO 변환 및 Count 쿼리 분리 최적화**: API 응답 시 엔티티를 직접 반환하지 않고 `Page.map(MemberDto::new)`을 통해 DTO로 변환한다. 카운트 쿼리가 무거운 복잡한 조인 쿼리에서는 `@Query(value = "...", countQuery = "...")` 설정을 사용해 카운트 쿼리의 불필요한 조인을 제거한다.
- **Spring Boot 3 / Hibernate 6 Left Join 최적화**: 스프링 부트 3 이상(Hibernate 6)에서는 JPQL에 `left join`을 작성하더라도 select절이나 where절에서 조인 대상 엔티티(`Team`)를 전혀 사용하지 않는 경우, 하이버네이트가 의미 없는 `left join`을 제거하는 SQL 최적화를 수행한다. 조인을 반드시 유지하여 연관 데이터를 한 번에 가져오려면 페치 조인(`left join fetch m.team`)을 선언해야 한다.

### 벌크성 수정 쿼리
벌크성 Update 및 Delete 쿼리를 처리할 때에는 반드시 `@Modifying` 어노테이션을 부여해야 한다.

- **영속성 컨텍스트 초기화 필수**: 벌크 연산은 영속성 컨텍스트를 거치지 않고 DB에 직접 SQL을 전송하므로 쿼리 실행 후 1차 유효 상태가 불일치할 수 있다. 연산 직후 `@Modifying(clearAutomatically = true)` 옵션을 설정하여 영속성 컨텍스트를 자동 초기화해야 안전하다.

### 지연 로딩 최적화 (`@EntityGraph`)
연관된 엔티티를 N+1 문제 없이 한 번의 SQL로 조회하기 위해 JPQL 페치 조인 대신 간 편하게 `@EntityGraph(attributePaths = {"team"})`을 사용하여 `LEFT OUTER JOIN`으로 객체 그래프를 함께 조회할 수 있다.

### JPA Hint & Lock
- **JPA Hint**: 하이버네이트 실행 엔진에 제공하는 읽기 전용 힌트로, `@QueryHints(value = @QueryHint(name = "org.hibernate.readOnly", value = "true"))` 설정 시 스냅샷을 생성하지 않아 메모리 사용량을 감소시키고 성능을 향상시킨다.
- **JPA Lock**: `@Lock(LockModeType.PESSIMISTIC_WRITE)` 어노테이션을 사용하여 데이터베이스 레벨의 비관적 락을 적용한다.

## 5. 확장 기능

사용자 정의 리포지토리 구축, 엔티티 감사 정보(Auditing) 자동화, 그리고 스프링 MVC 컨트롤러 계층과의 손쉬운 연동을 지원하는 Web 확장 기능을 활용해 개발 효율성을 높인다.

### 사용자 정의 리포지토리 구현
QueryDSL, Spring JdbcTemplate 또는 `EntityManager`를 직접 사용하여 공통 인터페이스로 해결하기 어려운 복잡한 동적 쿼리나 전용 리포지토리 코드를 작성할 때 적용한다.

- **작성 과정**:
  1. 사용자 정의 인터페이스(`MemberRepositoryCustom`) 작성
  2. 구현 클래스 작성: 스프링 데이터 2.x 이상에서는 `사용자정의인터페이스명 + Impl` (`MemberRepositoryCustomImpl`) 또는 `리포지토리인터페이스명 + Impl` (`MemberRepositoryImpl`) 명명 규칙을 적용하면 스프링 데이터 JPA가 이를 자동으로 스캔하여 빈으로 등록한다.
  3. 메인 스프링 데이터 JPA 인터페이스에서 사용자 정의 인터페이스를 다중 상속한다.

### Auditing (엔티티 생성/수정 자동 추적)
엔티티의 생성 일시, 수정 일시, 생성자, 수정자를 자동으로 관리하기 위한 기능이다.

- **기본 설정**: 메인 애플리케이션 또는 설정 클래스에 `@EnableJpaAuditing`을 등록하고, 공통 이력 엔티티 클래스에 `@EntityListeners(AuditingEntityListener.class)` 및 `@MappedSuperclass`를 지정한다.
- **주요 애노테이션**: `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy`
- **AuditorAware 빈 등록**: 등록자와 수정자를 추적하기 위하여 `AuditorAware<String>` 빈을 스프링 컨테이너에 정의한다.
- **도메인 상속 구조 설계**: 실무에서는 대부분의 엔티티에 시간 정보가 필요하므로 `BaseTimeEntity`(등록일, 수정일)를 작성하고, 등록자/수정자가 필요한 엔티티만 이를 상속한 `BaseEntity`를 상속받도록 상속 구조를 분리 구성하는 것이 바람직하다.

### Web 확장 기능
스프링 MVC 계층에서 데이터 접근 계층을 바인딩하는 연동 편의 기능을 제공한다.

- **도메인 클래스 컨버터**: HTTP 요청 파라미터로 전달된 식별자(ID)를 컨트롤러 파라미터 수준에서 도메인 엔티티 객체로 직접 바인딩한다 (`@GetMapping("/members/{id}") public String findMember(@PathVariable("id") Member member)`). 단, 이 엔티티는 트랜잭션 범위 밖에서 조회된 객체이므로 순수 조회 용도로만 사용해야 한다.
- **페이징과 정렬의 컨트롤러 바인딩**: 컨트롤러 메서드 파라미터로 `Pageable`을 직접 바인딩받아 쿼리 파라미터(`page`, `size`, `sort`)를 자동 처리하며, `@PageableDefault` 어노테이션으로 개별 메서드의 페이징 기본 사양을 지정할 수 있다.

## 6. 스프링 데이터 JPA 분석

스프링 데이터 JPA의 핵심 공통 인터페이스 구현체인 `SimpleJpaRepository`의 가동 메커니즘과 새로운 엔티티 판단 기준 및 `Persistable` 인터페이스 활용법을 구체적으로 분석한다.

### `SimpleJpaRepository` 구현체 내부 분석
스프링 데이터 JPA가 제공하는 공통 인터페이스의 실제 구현 클래스는 `SimpleJpaRepository`이다.

- **`@Repository` 적용**: JPA 예외를 스프링의 데이터 접근 추상화 예외 계층(`DataAccessException`)으로 변환 처리한다.
- **`@Transactional(readOnly = true)` 트랜잭션 전파 및 최적화**:
  - 기본적으로 읽기 전용 트랜잭션이 클래스 레벨에 걸려 있어 조회 메서드 실행 시 하이버네이트 플러시(Flush)를 생략함으로써 약간의 성능 향상을 도모한다.
  - 데이터 변경 메서드(`save`, `delete` 등)에는 별도의 `@Transactional`이 적용되어 서비스 계층에 트랜잭션이 없더라도 리포지토리 계층에서 트랜잭션을 시작 및 실행한다.

### `save()` 메서드의 신규 엔티티 판단 및 `Persistable` 구현
`SimpleJpaRepository`의 `save()` 메서드는 객체의 신규 여부에 따라 저장(`persist`)과 병합(`merge`)을 갈라 실행한다.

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

- **기본 신규 엔티티(`isNew`) 판단 기준**:
  - 식별자가 객체(Long 등)인 경우: `null`일 때 신규 엔티티로 판별
  - 식별자가 기본 타입(long 등)인 경우: `0`일 때 신규 엔티티로 판별
- **직접 식별자 할당(`@Id`만 사용) 시의 비효율 및 해결책 (`Persistable`)**:
  - `@GeneratedValue`를 적용하지 않고 개발자가 직접 식별자 값을 할당한 상태에서 `save()`를 호출하면 이미 식별자가 존재하므로 `isNew()`가 false로 동작한다.
  - 이로 인해 `em.merge()`가 실행되는데, `merge()`는 해당 데이터가 DB에 존재하는지 확인하기 위해 우선 DB Select 쿼리를 실행하므로 심각한 성능 비효율이 발생한다.
  - **해결 방안**: 엔티티가 `Persistable<ID>` 인터페이스를 구현하고 `isNew()` 판단 로직을 생성일시(`@CreatedDate`) 필드의 `null` 여부로 오버라이딩함으로써 불필요한 `merge()` Select 조회를 차단한다.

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

## 7. 나머지 기능들

스프링 데이터 JPA가 제공하는 기타 고급 기능들의 특징과 실무적 유용성 및 한계는 다음과 같다.

### Specifications (명세)
도메인 주도 설계(DDD)의 Specification 개념을 JPA Criteria 기반으로 구현한 기능이다. `JpaSpecificationExecutor` 인터페이스를 상속받아 `where()`, `and()`, `or()` 등의 명세를 조합하여 동적 검색 조건을 생성할 수 있다.
- **실무적 평가**: JPA Criteria API 코드 특유의 복잡성과 읽기 어려운 단점 때문에 유지보수가 불가능에 가깝다. 실무에서는 명세 기능 대신 **QueryDSL**을 사용하는 것이 권장된다.

### Query By Example
도메인 객체(Probe)와 `ExampleMatcher`를 사용하여 쿼리 조건을 생성하는 추상화 기술이다.
- **장점**: 도메인 객체를 그대로 활용하며 NoSQL 전환 시에도 인터페이스가 유지된다.
- **실무적 평가**: 내부 조인(INNER JOIN)만 지원되고 외부 조인(LEFT JOIN)이 불가능하며, 조건 매칭이 지나치게 단순하여 실무의 다변화된 동적 쿼리를 대처할 수 없다 (실무에서는 **QueryDSL** 선호).

### Projections
엔티티 전체를 조회하지 않고 원하는 필드만 선택(Projection)하여 DTO나 인터페이스 형태로 가져오는 기술이다.

- **인터페이스 기반 Projections**:
  - Closed Projections: 프로퍼티 getter 형식으로 필드를 지정하며 JPQL SELECT 절 최적화가 동작한다.
  - Open Projections: `@Value` 및 SpEL 문법을 적용할 수 있으나 DB에서 엔티티 전체를 가져와 계산하므로 SELECT 절 최적화가 이루어지지 않는다.
- **클래스 기반 및 중첩 Projections**: DTO 생성자 파라미터 매칭을 이용하거나 중첩 인터페이스 구조를 지원한다.
- **실무적 평가**: 프로젝션 대상이 Root 엔티티인 경우에는 JPQL SELECT 최적화가 유용하지만, Root를 벗어나 조인이 포함되면 모든 필드를 SELECT해서 엔티티로 조회한 다음 계산하므로 최적화 효과가 사라진다. 단순할 때만 제한적으로 사용하고 복잡한 프로젝션은 **QueryDSL**을 사용하는 것이 효과적이다.

### 네이티브 쿼리 (Native Query)
`@Query(value = "SELECT ...", nativeQuery = true)` 구문을 통해 데이터베이스 고유의 SQL을 직접 실행한다.

```java
@Query(value = "SELECT m.member_id as id, m.username, t.name as teamName FROM member m left join team t ON m.team_id = t.team_id",
       countQuery = "SELECT count(*) from member",
       nativeQuery = true)
Page<MemberProjection> findByNativeProjection(Pageable pageable);
```

- **실무적 평가**: 스프링 데이터 Projections와 결합하여 페이징을 처리할 수 있는 이점이 있으나, 애플리케이션 로딩 시점의 문법 검증이 불가하고 동적 쿼리 작성이 어렵다. 복잡한 네이티브 SQL이 필요한 경우에는 **Spring JdbcTemplate**이나 **MyBatis**를 함께 사용하는 것이 바람직하다.
