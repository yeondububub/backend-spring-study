# JPA 기본편

## 1. JPA 소개와 ORM의 필요성

### 1.1 SQL 중심 개발의 문제점

* **반복적인 CRUD 작성**: 테이블마다 수많은 `INSERT`, `UPDATE`, `SELECT`, `DELETE` SQL을 손으로 써야 한다.
* **객체와 RDB 사이의 패러다임 불일치**: 객체지향은 **추상화, 캡슐화, 정보은닉, 상속, 다형성**을 지향하지만 RDB는 **데이터의 정규화된 저장과 집합 연산**에 초점을 둔다.

### 1.2 패러다임 불일치 4가지

1. **상속**: 객체에는 상속 계층이 있지만 RDB에는 상속 개념이 없고 슈퍼타입-서브타입 모델링만 있다.
2. **연관관계**: 객체는 참조(`member.getTeam()`)로 한 방향만 탐색하지만 DB는 외래 키(`JOIN ON ...`)로 양방향 조인이 된다.
3. **객체 그래프 탐색**: 객체는 그래프를 자유롭게 탐색할 수 있어야 하지만 SQL 중심 개발에서는 처음 실행한 SQL에 따라 탐색 범위가 고정되어 엔티티를 믿고 쓸 수 없다.
4. **비교**: RDB는 PK 값으로 행을 구분하지만 자바는 동일성(`==`)과 동등성(`equals()`)을 따로 다룬다.

### 1.3 ORM과 JPA

* **ORM (Object-Relational Mapping)**: 객체와 관계형 데이터베이스의 데이터를 자동으로 매핑해 주는 기술이다.
* **JPA (Jakarta/Java Persistence API)**: 자바 진영의 **ORM 기술 표준 명세**다. 인터페이스 모음이며 대표적인 구현체로 **하이버네이트(Hibernate)** 를 쓴다.

![JPA와 하이버네이트 · JDBC 동작 계층](./images/jpa_01_architecture.svg)

> [!NOTE]
> **JPA를 쓰는 이유**
> * **생산성**: `em.persist(member)`, `em.find(Member.class, id)` 같은 단순한 메서드로 CRUD를 해결한다.
> * **유지보수**: 필드를 추가하거나 바꿀 때 SQL을 전부 고치지 않고 엔티티 클래스만 수정하면 된다.
> * **패러다임 불일치 해결**: 상속, 연관관계, 객체 그래프 탐색, 동일성 보장을 JPA가 처리한다.
> * **성능 최적화**: 1차 캐시, 쓰기 지연(Transactional Write-behind), 지연 로딩(Lazy Loading)을 제공한다.

---

## 2. JPA 시작과 기본 설정

### 2.1 `persistence.xml` 설정

JPA는 `META-INF/persistence.xml`에 DB 연결 정보와 방언(Dialect)을 선언해 시작한다. *(스프링 부트 3.0+ 환경에서는 `javax.persistence.*` 대신 `jakarta.persistence.*` 속성을 쓴다.)*

```xml
<persistence version="3.0" xmlns="https://jakarta.ee/xml/ns/persistence">
    <persistence-unit name="hello">
        <properties>
            <!-- 필수 속성 -->
            <property name="jakarta.persistence.jdbc.driver" value="org.h2.Driver"/>
            <property name="jakarta.persistence.jdbc.user" value="sa"/>
            <property name="jakarta.persistence.jdbc.password" value=""/>
            <property name="jakarta.persistence.jdbc.url" value="jdbc:h2:tcp://localhost/~/test"/>
            <property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>

            <!-- 옵션 -->
            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.format_sql" value="true"/>
            <property name="hibernate.hbm2ddl.auto" value="create"/>
        </properties>
    </persistence-unit>
</persistence>
```

### 2.2 `EntityManagerFactory`와 `EntityManager`

* **`EntityManagerFactory`**: 애플리케이션을 띄울 때 딱 하나만 만들어 전체에서 공유한다. 생성 비용이 크다.
* **`EntityManager`**: 요청이 들어올 때마다 새로 만들고 사용 뒤 반드시 닫는다. **쓰레드 사이에서 절대 공유하면 안 된다.**

```java
public class JpaMain {
    public static void main(String[] args) {
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("hello");
        EntityManager em = emf.createEntityManager();
        EntityTransaction tx = em.getTransaction();

        tx.begin(); // 트랜잭션 시작

        try {
            Member member = new Member();
            member.setId(1L);
            member.setName("HelloA");

            em.persist(member); // 영속화

            tx.commit(); // 트랜잭션 커밋
        } catch (Exception e) {
            tx.rollback();
        } finally {
            em.close(); // 엔티티 매니저 종료
        }

        emf.close();
    }
}
```

> [!IMPORTANT]
> JPA의 모든 데이터 변경은 반드시 트랜잭션 안에서 실행해야 한다.

---

## 3. 영속성 관리 (Persistence Management)

### 3.1 영속성 컨텍스트와 엔티티 생명주기

영속성 컨텍스트(Persistence Context)는 "엔티티를 영구 저장하는 환경"을 뜻하는 논리적 개념이며 `EntityManager`로 접근해 관리한다.

![엔티티 생명주기와 영속성 컨텍스트 상태 전이](./images/jpa_02_entity_lifecycle.svg)

```java
// 1. 비영속 상태 (New)
Member member = new Member();
member.setId(100L);
member.setName("MemberA");

// 2. 영속 상태 (Managed) - 영속성 컨텍스트에 저장됨 (DB 저장 전)
em.persist(member);

// 3. 준영속 상태 (Detached) - 영속성 컨텍스트에서 분리
em.detach(member);

// 4. 삭제 상태 (Removed) - 영속 상태 엔티티 삭제 요청 (준영속 상태에서는 불가)
Member findMember = em.find(Member.class, 100L);
em.remove(findMember);
```

### 3.2 영속성 컨텍스트의 핵심 이점

1. **1차 캐시와 동일성(Identity) 보장**: 메모리 안의 1차 캐시를 먼저 조회해 DB 접근 횟수를 줄이고 같은 트랜잭션 안에서는 `a == b` 비교가 `true`임을 보장한다.
2. **쓰기 지연(Transactional Write-behind)**: `em.persist()`를 부를 때마다 DB에 SQL을 바로 보내지 않고 **쓰기 지연 SQL 저장소**에 모아 두었다가 커밋 시점에 한 번에 보낸다.
3. **변경 감지(Dirty Checking)**: 1차 캐시에 엔티티를 넣을 때 최초 상태 **스냅샷**을 함께 저장한다. 커밋 시점에 현재 엔티티와 스냅샷을 비교해 달라진 값이 있으면 `UPDATE` SQL을 자동 생성해 실행한다.

```java
Member member = em.find(Member.class, 100L);
member.setName("UpdatedName"); // em.update()나 em.persist() 호출 불필요
// tx.commit() 시점에 변경 감지가 작동해 UPDATE SQL 자동 실행
```

### 3.3 플러시(Flush)

영속성 컨텍스트의 변경 내용을 DB에 동기화하는 작업이다.
1. `em.flush()` 직접 호출
2. 트랜잭션 커밋 시 자동 호출
3. JPQL 쿼리 실행 시 자동 호출

---

## 4. 엔티티 매핑 (Entity Mapping)

### 4.1 `@Entity`와 `@Table`

* **`@Entity`**: JPA가 관리할 클래스임을 지정한다. `public` 또는 `protected` 기본 생성자가 필수다.
* **`@Table`**: 매핑할 DB 테이블 이름을 지정한다(생략하면 엔티티 이름 사용).

### 4.2 DDL 자동 생성 옵션 (`hibernate.hbm2ddl.auto`)

* **`create`**: 기존 테이블을 지우고 다시 생성(`DROP + CREATE`)
* **`create-drop`**: `create`와 같지만 애플리케이션 종료 시 `DROP`
* **`update`**: 변경분만 반영(컬럼 추가만 가능, 삭제 불가)
* **`validate`**: 엔티티와 테이블 매핑이 맞는지 검증만 수행
* **`none`**: 사용하지 않음

> [!WARNING]
> **운영 환경에서는 절대 `create`, `create-drop`, `update`를 쓰면 안 된다.** `validate` 또는 `none`만 사용한다.

### 4.3 필드·컬럼 매핑 애노테이션

* **`@Column`**: 컬럼명, `nullable`, `unique`, `length` 등을 지정한다.
* **`@Enumerated`**: 자바 `enum` 매핑이다. **반드시 `EnumType.STRING`을 쓴다.** `ORDINAL`은 순서 숫자로 저장되어 enum이 바뀔 때 데이터 버그를 만든다.
* **`@Temporal`**: 구형 날짜 타입 매핑(`DATE`, `TIME`, `TIMESTAMP`). 자바 8+ `LocalDate`, `LocalDateTime`을 쓰면 생략한다.
* **`@Lob`**: 대용량 데이터(문자 `CLOB`, 바이너리 `BLOB`).
* **`@Transient`**: DB 매핑에서 빼는 메모리 임시 필드다.

```java
@Entity
@Table(name = "MEMBERS")
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name", nullable = false, length = 100)
    private String username;

    @Enumerated(EnumType.STRING) // 필수
    private RoleType roleType;

    private LocalDateTime createdDate;

    @Lob
    private String description;

    @Transient
    private int tempCalculatedValue;
}
```

### 4.4 기본 키 매핑 전략

1. **`IDENTITY`**: 기본 키 생성을 DB에 위임한다(MySQL `AUTO_INCREMENT`). PK 값을 바로 알아야 하므로 `em.persist()` 시점에 즉시 `INSERT` SQL을 실행한다.
2. **`SEQUENCE`**: DB 시퀀스 오브젝트를 쓴다(Oracle, H2). `@SequenceGenerator`의 `allocationSize`로 시퀀스 호출 횟수를 줄여 성능을 높인다.
3. **`TABLE`**: 키 생성 전용 테이블을 쓴다(모든 DB에서 동작하지만 성능이 불리).
4. **`AUTO`**: DB 방언에 따라 위 세 가지 중 하나를 자동 선택한다.

---

## 5. 연관관계 매핑 기초

### 5.1 외래 키와 객체 참조의 차이

테이블은 **외래 키(FK)** 로 조인하고 객체는 **참조**로 탐색한다. 객체에 외래 키 ID 값을 그대로 두면 객체지향적인 그래프 탐색이 끊어진다.

```java
@Entity
public class Member {
    @Id @GeneratedValue
    private Long id;

    private String username;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "TEAM_ID") // FK 컬럼 매핑
    private Team team;
}
```

### 5.2 양방향 연관관계와 연관관계의 주인(Owner)

![양방향 연관관계와 연관관계의 주인(FK 소유)](./images/jpa_03_bidirectional_mapping.svg)

1. 객체의 두 참조 중 하나를 **연관관계의 주인**으로 지정한다.
2. **외래 키(FK)가 있는 쪽을 주인으로 정한다**(예: `Member.team`).
3. **주인만 외래 키를 등록하고 수정**할 수 있다.
4. 주인이 아닌 쪽은 `mappedBy`로 주인을 가리키며 읽기만 가능하다.

### 5.3 연관관계 편의 메서드와 주의점

순수 객체 상태를 고려해 **양쪽 모두 값을 세팅**하는 편의 메서드를 두는 편이 안전하다.

```java
// Member 엔티티 내부의 연관관계 편의 메서드
public void changeTeam(Team team) {
    this.team = team;
    team.getMembers().add(this); // 양방향 연관관계 동시 설정
}
```

> [!IMPORTANT]
> 양방향 매핑 시 `toString()`, Lombok `@ToString`, JSON 직렬화 라이브러리에서 **무한 루프**가 나지 않도록 주의한다.

---

## 6. 다양한 연관관계 매핑

연관관계는 **다중성**(N:1, 1:N, 1:1, N:M), **방향**(단방향·양방향), **연관관계의 주인** 세 가지를 따져 설계한다.

| 연관관계 유형 | 특징 및 실무 권장 여부 |
| :--- | :--- |
| **다대일 (N:1)** | 가장 많이 쓰는 관계다. 항상 N쪽에 FK가 있어 N쪽이 주인이 된다. |
| **일대다 (1:N)** | 1쪽이 주인이지만 FK가 반대편 테이블에 있어 **추가 `UPDATE` SQL**이 나간다. **다대일 양방향 매핑을 권장**한다. |
| **일대일 (1:1)** | 주 테이블이나 대상 테이블에 FK를 둘 수 있다. FK에 `UNIQUE` 제약조건을 붙인다. |
| **다대다 (N:M)** | `@ManyToMany`는 중간 테이블에 추가 컬럼을 넣을 수 없고 숨은 쿼리가 생긴다. **연결 엔티티(`OrderItem`)를 두어 1:N, N:1로 풀어서 쓴다.** |

---

## 7. 고급 매핑 (`@Inheritance` & `@MappedSuperclass`)

### 7.1 상속관계 매핑 전략

| 전략 | 장점 | 단점 |
| :--- | :--- | :--- |
| **조인 전략 (`JOINED`)** | 정규화, 저장 공간 효율, FK 무결성 (**정석 권장**) | 조회 시 조인, 저장 시 `INSERT` 2번 |
| **단일 테이블 (`SINGLE_TABLE`)** | 조인이 없어 조회가 빠름 (기본값) | 자식 컬럼 `NULL` 허용, 테이블이 커질 수 있음 |
| **구현 클래스 (`TABLE_PER_CLASS`)** | 서브타입 구분이 명확 | `UNION` 쿼리 발생 (**실무 비추천**) |

```java
@Entity
@Inheritance(strategy = InheritanceType.JOINED) // 조인 전략 선택
@DiscriminatorColumn(name = "DTYPE") // 구분 컬럼
public abstract class Item {
    @Id @GeneratedValue
    private Long id;
    private String name;
    private int price;
}

@Entity
@DiscriminatorValue("B")
public class Book extends Item {
    private String author;
    private String isbn;
}
```

### 7.2 `@MappedSuperclass`

`createdDate`, `lastModifiedDate` 같은 공통 매핑 정보만 자식 엔티티에 물려줄 때 쓴다. 엔티티가 아니므로 테이블과 매핑되지 않고 직접 생성할 일이 없으므로 **추상 클래스(`abstract class`)** 로 선언한다.

```java
@MappedSuperclass
public abstract class BaseEntity {
    private String createdBy;
    private LocalDateTime createdDate;
    private String lastModifiedBy;
    private LocalDateTime lastModifiedDate;
}
```

---

## 8. 프록시와 연관관계 관리

### 8.1 프록시(Proxy)

* `em.find()`: DB를 조회해 실제 엔티티 객체를 가져온다.
* `em.getReference()`: DB 조회를 미루는 **가짜(프록시) 엔티티 객체**를 반환한다.
* 프록시는 원본 클래스를 상속받으므로 타입을 비교할 때 `==` 대신 **`instanceof`** 를 써야 한다.

### 8.2 즉시 로딩(`EAGER`) vs 지연 로딩(`LAZY`)

* **지연 로딩(`LAZY`)**: 연관 엔티티를 프록시로 두고 실제로 쓰는 시점에 DB를 조회한다.
* **즉시 로딩(`EAGER`)**: 연관 엔티티를 조인으로 한꺼번에 조회한다.

```java
@Entity
public class Member {
    @ManyToOne(fetch = FetchType.LAZY) // 지연 로딩 명시 필수
    @JoinColumn(name = "TEAM_ID")
    private Team team;
}
```

> [!WARNING]
> **실무 로딩 전략 원칙**
> * **모든 연관관계는 지연 로딩(`LAZY`)으로 설정한다.**
> * 즉시 로딩(`EAGER`)은 예상치 못한 SQL이 실행되고 **JPQL N+1 문제**의 주원인이 된다.
> * `@ManyToOne`과 `@OneToOne`은 기본값이 `EAGER`이므로 **반드시 `fetch = FetchType.LAZY`를 명시**해야 한다.

### 8.3 영속성 전이(`CASCADE`)와 고아 객체

* **`CascadeType.ALL`**: 부모 엔티티를 영속화하거나 삭제할 때 자식 엔티티도 함께 처리한다.
* **`orphanRemoval = true`**: 부모와 연관관계가 끊어진 자식 엔티티를 자동 삭제한다.

```java
@OneToMany(mappedBy = "parent", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Child> children = new ArrayList<>();
```

두 옵션을 함께 쓰면 부모 엔티티를 통해 자식의 생명주기를 관리할 수 있다(DDD Aggregate Root 패턴).

---

## 9. 값 타입 (Value Types)

### 9.1 임베디드 타입과 불변 객체

JPA 데이터 타입은 식별자(`@Id`)로 추적하는 **엔티티 타입**과 값만 가지는 **값 타입**으로 나뉜다. 기본 값 타입을 묶어 만든 복합 값 타입이 임베디드 타입(`@Embeddable` / `@Embedded`)이다.

```java
@Embeddable
public class Address {
    private String city;
    private String street;
    private String zipcode;

    protected Address() {} // 기본 생성자 필수
}

@Entity
public class Member {
    @Id @GeneratedValue
    private Long id;

    @Embedded
    private Address homeAddress;
}
```

임베디드 타입을 여러 엔티티에서 공유하면 의도치 않은 부작용(Side Effect)이 생긴다. **Setter를 없애거나 `private`으로 막아 불변 객체로 설계**하고 값을 바꿀 때는 새 인스턴스로 교체한다.

### 9.2 값 타입 컬렉션(`@ElementCollection`)

```java
@ElementCollection
@CollectionTable(name = "FAVORITE_FOOD", joinColumns = @JoinColumn(name = "MEMBER_ID"))
private Set<String> favoriteFoods = new HashSet<>();
```

> [!WARNING]
> **값 타입 컬렉션의 제약과 실무 대안**
> 값 타입 컬렉션에 변경이 생기면 **주인 엔티티와 연관된 데이터를 전부 지우고 현재 값을 다시 저장**하는 심각한 성능 문제가 날 수 있다. 실무에서는 값 타입 컬렉션 대신 **일대다 엔티티(`AddressEntity`)를 만들고 `CascadeType.ALL` + `orphanRemoval = true`를 적용**하는 편이 낫다.

---

## 10. 객체지향 쿼리 언어 (JPQL)

### 10.1 JPQL 기본과 파라미터 바인딩

JPQL은 테이블이 아니라 **엔티티 객체**를 대상으로 작성하는 객체지향 쿼리다. 위치 기반(`?1`)은 순서가 바뀔 때 위험하므로 반드시 **이름 기반(`:username`) 바인딩**을 쓴다.

```java
TypedQuery<Member> query = em.createQuery(
    "select m from Member m where m.username = :username", Member.class);
query.setParameter("username", "MemberA");
```

### 10.2 프로젝션과 페이징 API

* **프로젝션**: `SELECT` 절에 조회 대상을 지정한다. DTO로 바로 받을 때는 `new` 명령어를 쓴다.
* **페이징 API**: DB 방언에 맞춰 페이징 SQL을 자동 생성한다.

```java
List<Member> resultList = em.createQuery("select m from Member m order by m.age desc", Member.class)
    .setFirstResult(0)  // 조회 시작 위치 (0부터)
    .setMaxResults(10)  // 조회할 데이터 수
    .getResultList();
```

### 10.3 페치 조인(Fetch Join)

페치 조인은 연관된 엔티티나 컬렉션을 **SQL 한 번으로 함께 조회**해 N+1 문제를 해결하는 핵심 최적화 기법이다.

![지연 로딩(N+1) vs 페치 조인(Fetch Join) 쿼리 비교](./images/jpa_04_fetch_join.svg)

```java
String query = "select m from Member m join fetch m.team";
List<Member> members = em.createQuery(query, Member.class).getResultList();

for (Member member : members) {
    // 이미 함께 조회되어 지연 로딩 쿼리가 나가지 않음
    System.out.println("member = " + member.getUsername() + ", team = " + member.getTeam().getName());
}
```

> [!WARNING]
> **페치 조인 주의사항 3가지**
> 1. 페치 조인 대상에는 별칭(alias)을 주지 않는다.
> 2. 둘 이상의 컬렉션은 페치 조인할 수 없다.
> 3. 컬렉션을 페치 조인하면 DB 페이징(`setFirstResult`, `setMaxResults`)을 쓸 수 없다(메모리 페이징으로 인한 OOM 위험).

### 10.4 벌크 연산(Bulk Operations)

쿼리 한 번으로 여러 행을 수정하거나 삭제하는 기능(`executeUpdate()`)이다.

```java
int resultCount = em.createQuery(
    "update Product p set p.price = p.price * 1.1 where p.stockAmount < :stockAmount")
    .setParameter("stockAmount", 10)
    .executeUpdate();
```

> [!IMPORTANT]
> 벌크 연산은 영속성 컨텍스트를 거치지 않고 DB에 바로 쿼리를 날린다. 1차 캐시와 DB 값이 어긋나지 않도록 **실행 직후 반드시 `em.clear()`로 영속성 컨텍스트를 초기화**한다.

---

## 11. 최신 JPA(Jakarta Persistence 3.1–3.2 / Hibernate 6.x–7.x)와의 차이점

영속성 컨텍스트, 변경 감지, 지연 로딩, 페치 조인의 핵심 원리는 그대로지만 최신 JPA 명세와 Hibernate에서는 아래 기능들이 크게 달라졌다.

| 구분 | 기존 강의 기준 (JPA 2.2 / Hibernate 5.x) | 최신 표준 (Jakarta Persistence 3.1–3.2 / Hibernate 6.x–7.x) |
| --- | --- | --- |
| **패키지 & Java 표준** | `javax.persistence.*`, Java 8~11 | **`jakarta.persistence.*`**, Java 17+(Jakarta EE 10·11, JPA 3.2) |
| **독립 실행 설정** | `META-INF/persistence.xml` 파일 필수 | **JPA 3.2**에서 코드 기반 **`PersistenceConfiguration`** 표준 API 추가 (XML 없이 `EntityManagerFactory` 생성 가능) |
| **불변 값 타입 (`@Embeddable`)** | 일반 클래스에 기본 생성자 + Setter 제거 | **JPA 3.2**에서 Java **`record`를 `@Embeddable`로 공식 지원** (`public record Address(...)`) |
| **시퀀스·테이블 생성기** | 엔티티나 클래스 레벨에만 선언, `name` 필수 | **JPA 3.2**에서 `package-info.java` **패키지 레벨 선언** 및 `name` 생략 가능 |
| **JPQL 기능 확장** | `UNION`/`INTERSECT` 미지원, `getSingleResult()` 예외 발생 | **JPA 3.2**: `UNION`/`INTERSECT`/`EXCEPT`, `CAST`, `LEFT`, `RIGHT`, `REPLACE`, `\|\|` 표준 추가, `getSingleResultOrNull()` 지원 |
| **Hibernate `DISTINCT` · 스키마** | 컬렉션 페치 조인 시 JPQL `distinct` 수동 명시 | **Hibernate 6+**: 컬렉션 페치 조인 시 중복 엔티티 **자동 제거**. **Hibernate 7**: `EntityManagerFactory#getSchemaManager()` 표준 노출 및 `Session.save/update` 완전 제거 |

---

## 12. 최종 요약

1. **ORM과 JPA**: 객체와 RDB의 패러다임 불일치를 해결하는 자바 표준 명세이며 하이버네이트가 대표 구현체다.
2. **영속성 컨텍스트**: 1차 캐시와 동일성 보장, 쓰기 지연, 변경 감지(Dirty Checking)를 제공한다.
3. **엔티티 매핑**: `@Enumerated(EnumType.STRING)`을 반드시 쓰고 운영 환경에서는 `hbm2ddl.auto`를 `validate` 또는 `none`으로 둔다.
4. **연관관계 주인**: 외래 키(FK)를 가진 쪽을 주인으로 정하고 다대다(N:M)는 연결 엔티티로 풀어낸다.
5. **로딩 전략**: 모든 연관관계는 **`FetchType.LAZY`** 로 명시하고 필요한 조회만 **페치 조인**으로 묶는다.
6. **값 타입과 벌크 연산**: 임베디드 타입은 불변 객체(또는 Java `record`)로 설계하고 벌크 연산 직후에는 `em.clear()`로 영속성 컨텍스트를 비운다.
