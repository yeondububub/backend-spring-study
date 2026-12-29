# 실전! 스프링 부트와 JPA 활용 (1편 & 2편)

---

## Part 1. 웹 애플리케이션 개발 (활용 1편)

## 1. 프로젝트 환경설정

### 1.1 스프링 부트 3.0 이상 환경 주의사항

* **Java 17 이상**이 필수다.
* Java EE에서 Jakarta EE로 넘어가면서 패키지명이 `javax.*`에서 **`jakarta.*`** 로 바뀌었다(`jakarta.persistence.Entity`, `jakarta.validation.Valid`, `jakarta.annotation.PostConstruct`).
* H2 데이터베이스는 **2.1.214 이상**을 권장한다(H2 1.4.198 이후부터 `MVCC` 옵션 제거).

### 1.2 JPA와 DB 설정 (`application.yml`)

```yaml
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/jpashop
    username: sa
    password:
    driver-class-name: org.h2.Driver

  jpa:
    hibernate:
      ddl-auto: create # 실행 시점에 테이블 DROP 후 재생성 (개발 전용)
    properties:
      hibernate:
        # show_sql: true  # System.out 출력 (실무 사용 지양)
        format_sql: true

logging:
  level:
    org.hibernate.SQL: debug               # 로거를 통해 SQL 출력
    org.hibernate.orm.jdbc.bind: trace     # 스프링 부트 3.x / Hibernate 6 바인딩 파라미터 출력
```

> [!NOTE]
> **쿼리 파라미터 로그 라이브러리 (`p6spy`)**
> `com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.9.0`(스프링 부트 3.0+)을 추가하면 바인딩된 파라미터가 채워진 완성형 SQL을 볼 수 있다. 시스템 자원을 쓰므로 운영 환경에 넣기 전에는 반드시 성능 테스트를 거쳐야 한다.

---

## 2. 도메인 분석 설계

### 2.1 도메인 모델과 연관관계

![jpashop 핵심 도메인 엔티티 연관관계](./images/jpa_app_01_domain_model.svg)

* **회원(`Member`) ↔ 주문(`Order`)**: 일대다 / 다대일 양방향 관계(`Order.member`가 외래 키 `ORDERS.MEMBER_ID`를 관리하는 주인).
* **주문(`Order`) ↔ 주문상품(`OrderItem`)**: 일대다 / 다대일 양방향 관계(`OrderItem.order`가 주인).
* **주문상품(`OrderItem`) ↔ 상품(`Item`)**: 다대일 단방향 관계(`OrderItem.item`이 주인).
* **주문(`Order`) ↔ 배송(`Delivery`)**: 일대일 양방향 관계(`Order.delivery`가 주인).
* **카테고리(`Category`) ↔ 상품(`Item`)**: 다대다 관계다. `@ManyToMany`는 중간 테이블에 컬럼을 추가할 수 없고 숨은 쿼리가 생기므로 실무에서는 연결 엔티티를 만들어 1:N, N:1로 풀어서 쓴다.
* **주소(`Address`)**: `@Embeddable` 값 타입(`Member`, `Delivery`에서 공통 사용).

> [!NOTE]
> 테이블 이름을 `ORDER`가 아니라 `ORDERS`로 둔 이유는 SQL 예약어 `ORDER BY`와의 충돌을 피하기 위해서다.

### 2.2 엔티티 설계 시 핵심 주의점 5가지

1. **가급적 Setter를 닫아둔다**: Setter가 열려 있으면 변경 지점이 많아져 유지보수가 어렵다. 값이 바뀔 때는 의도가 드러나는 **비즈니스 메서드**를 따로 제공한다.
2. **모든 연관관계는 지연 로딩(`FetchType.LAZY`)으로 설정한다**: 즉시 로딩(`EAGER`)은 어떤 SQL이 나갈지 예측하기 어렵고 JPQL 실행 시 **N+1 문제**의 주원인이 된다. `@ManyToOne`과 `@OneToOne`은 기본값이 `EAGER`이므로 **반드시 `fetch = FetchType.LAZY`를 명시**하고 함께 조회가 필요할 때만 **페치 조인(`join fetch`)** 이나 엔티티 그래프를 쓴다.
3. **컬렉션은 필드에서 바로 초기화한다**: `private List<Order> orders = new ArrayList<>();`처럼 선언하면 `null` 문제에서 안전하고 하이버네이트가 내장 컬렉션(`PersistentBag`)으로 감싸는 구조가 망가지지 않는다.
4. **테이블·컬럼명 네이밍 전략을 이해한다**: 스프링 부트 기본 물리 네이밍 전략(`CamelCaseToUnderscoresNamingStrategy`)은 카멜 케이스(`memberPoint`)를 스네이크 케이스(`member_point`) 소문자로 자동 변환한다.
5. **값 타입은 불변 객체로 설계한다**: `@Embeddable` 클래스는 `@Setter`를 빼고 생성자로만 초기화한다. JPA 리플렉션을 위해 `protected` 기본 생성자를 둔다.

---

## 3. 애플리케이션 구현과 도메인 개발

### 3.1 계층형 아키텍처

![계층형 아키텍처와 Command / Query 분리](./images/jpa_app_02_architecture.svg)

* **Controller (`web`)**: 웹 요청 처리와 폼·DTO 검증
* **Service (`service`)**: 비즈니스 로직 위임과 트랜잭션 경계 관리(`@Transactional(readOnly = true)`를 기본으로 두고 쓰기 메서드만 `@Transactional`)
* **Repository (`repository`)**: `EntityManager`로 JPA 영속성 관리
* **Domain (`domain`)**: 엔티티와 핵심 비즈니스 로직 보관(모든 계층에서 참조)

### 3.2 도메인 모델 패턴과 핵심 비즈니스 로직

비즈니스 로직 대부분을 서비스가 아니라 **엔티티 안**에 모아 두고 서비스 계층은 요청을 위임만 하는 구조를 **도메인 모델 패턴(Domain Model Pattern)** 이라 한다.

```java
// Item 엔티티: 재고 증가/감소 비즈니스 로직
public void addStock(int quantity) {
    this.stockQuantity += quantity;
}

public void removeStock(int quantity) {
    int restStock = this.stockQuantity - quantity;
    if (restStock < 0) {
        throw new NotEnoughStockException("need more stock");
    }
    this.stockQuantity = restStock;
}
```

```java
// Order 엔티티: 생성 메서드 & 주문 취소 로직
public static Order createOrder(Member member, Delivery delivery, OrderItem... orderItems) {
    Order order = new Order();
    order.setMember(member);
    order.setDelivery(delivery);
    for (OrderItem orderItem : orderItems) {
        order.addOrderItem(orderItem);
    }
    order.setStatus(OrderStatus.ORDER);
    order.setOrderDate(LocalDateTime.now());
    return order;
}

public void cancel() {
    if (delivery.getStatus() == DeliveryStatus.COMP) {
        throw new IllegalStateException("이미 배송완료된 상품은 취소가 불가능합니다.");
    }
    this.setStatus(OrderStatus.CANCEL);
    for (OrderItem orderItem : orderItems) {
        orderItem.cancel(); // 각 주문상품의 재고 원복
    }
}
```

> [!TIP]
> **동시성 이슈 방지**
> `MemberService.validateDuplicateMember()`처럼 애플리케이션에서 중복 회원을 검사해도 멀티 쓰레드 환경에서는 동시에 통과할 수 있으므로 DB 테이블의 회원명 컬럼에 **유니크(UNIQUE) 제약 조건**을 함께 걸어야 한다.

### 3.3 동적 쿼리의 한계

* **JPQL 문자열 조합**: `where`, `and`를 조건문으로 이어 붙이는 방식은 번거롭고 오타 버그가 나기 쉽다.
* **JPA Criteria**: JPA 표준이지만 코드가 지나치게 복잡하고 읽기 어려워 유지보수가 힘들다.
* **실무 해결책**: **Querydsl**로 컴파일 시점에 타입을 검증하는 자바 코드로 동적 쿼리를 작성한다.

---

## 4. 웹 계층 개발과 변경 감지 vs 병합(`merge`)

### 4.1 폼 객체(DTO)와 엔티티 분리

화면 요구사항이 늘수록 엔티티에 화면 전용 검증(`@NotEmpty` 등)이 침투해 지저분해진다. **화면이나 API 스펙에 맞는 전용 폼 객체(`MemberForm`, `BookForm`)와 DTO를 분리**하고 엔티티는 순수하게 유지해야 한다.

### 4.2 준영속 엔티티를 수정하는 2가지 방법

컨트롤러에서 폼 데이터를 받아 임의로 만든 엔티티(`new Book()`에 `id`만 넣은 객체)는 DB 식별자를 갖고 있지만 영속성 컨텍스트가 관리하지 않는 **준영속 엔티티**다. 값을 바꿔도 변경 감지(Dirty Checking)가 동작하지 않는다.

![준영속 엔티티 수정: 변경 감지 vs 병합(merge)](./images/jpa_app_03_merge_vs_dirty.svg)

#### 방법 1: 변경 감지(Dirty Checking) — 실무 권장

트랜잭션이 있는 서비스 계층에서 식별자(`id`)로 영속 상태 엔티티를 다시 조회한 뒤 필요한 필드만 수정한다. 커밋 시점에 `UPDATE` SQL이 자동 실행된다.

```java
@Service
@RequiredArgsConstructor
public class ItemService {
    private final ItemRepository itemRepository;

    @Transactional
    public void updateItem(Long id, String name, int price, int stockQuantity) {
        Item item = itemRepository.findOne(id); // 영속 상태 엔티티 조회
        item.setName(name);
        item.setPrice(price);
        item.setStockQuantity(stockQuantity);
    }
}
```

#### 방법 2: 병합(`em.merge()`) — 주의

1. 준영속 엔티티의 식별자로 1차 캐시(없으면 DB)에서 영속 엔티티를 찾는다.
2. 조회한 영속 엔티티의 모든 값을 준영속 엔티티의 값으로 **통째로 교체(덮어쓰기)** 한다.
3. 변경된 영속 엔티티를 반환한다(인자로 넘긴 객체는 여전히 준영속 상태다).

> [!WARNING]
> **병합(`merge`)의 위험성**
> 변경 감지는 원하는 속성만 골라 바꿀 수 있지만 병합은 **모든 속성을 통째로 덮어쓴다.** 수정 폼에서 일부 필드가 빠져 `null`로 넘어오면 DB 값도 **`null`로 바뀌는 장애**가 난다. 엔티티를 수정할 때는 항상 변경 감지를 쓴다.

---

## Part 2. API 개발과 성능 최적화 (활용 2편)

## 5. API 개발 기본 원칙

* **엔티티 직접 노출(V1)의 문제점**:
  1. 엔티티에 프레젠테이션 계층의 검증(`@NotEmpty`)이나 응답 제어(`@JsonIgnore`)가 섞인다.
  2. API 스펙이 엔티티에 묶여 필드 하나만 바꿔도 API 스펙이 깨진다.
  3. 엔티티 하나로는 다양한 API 요구사항을 모두 맞추기 어렵다.
  4. 리스트(`List<Member>`)를 그대로 반환하면 JSON 배열이 되어 나중에 `count` 같은 메타 필드를 추가할 수 없다.
* **DTO 분리(V2) 해결책**:
  * 요청(`CreateMemberRequest`)과 응답(`MemberDto`) 모두 **별도 DTO**를 쓴다.
  * 컬렉션 응답은 `Result<T>` 같은 **래퍼(Wrapper) 클래스**로 감싸 확장성을 지킨다.
  * 부분 수정 API는 `PUT`(전체 교체)보다 **`PATCH`나 `POST`** 가 REST 스타일에 맞다.

---

## 6. 지연 로딩과 조회 성능 최적화 (`xToOne` 관계)

`Order -> Member`(`@ManyToOne`), `Order -> Delivery`(`@OneToOne`) 같은 `ToOne` 관계를 조회할 때의 최적화 단계다.

| 버전 | 방식 | 쿼리 수 | 특징 및 장단점 |
| :--- | :--- | :--- | :--- |
| **V1** | 엔티티 직접 노출 | `1 + N + N` | 양방향 무한 루프(`@JsonIgnore` 필수), 별도 Hibernate Jackson 모듈 필요. **사용 금지.** |
| **V2** | 엔티티 조회 후 DTO 변환 | `1 + N + N` | 엔티티 노출은 막았지만 지연 로딩으로 N+1 쿼리 발생. |
| **V3** | **페치 조인(`join fetch`) 최적화** | **`1`번** | `ToOne` 관계를 페치 조인으로 한 번에 조회. 리포지토리 재사용성 높음. |
| **V4** | JPA에서 DTO로 바로 조회 (`new`) | `1`번 | `SELECT` 절에서 필요한 컬럼만 조회. 특정 API 스펙에 묶여 재사용성 낮음. |

```java
// V3: 페치 조인 최적화 (OrderRepository)
public List<Order> findAllWithMemberDelivery() {
    return em.createQuery(
        "select o from Order o" +
        " join fetch o.member m" +
        " join fetch o.delivery d", Order.class)
        .getResultList();
}
```

```java
// V4: DTO 직접 조회 (OrderSimpleQueryRepository 별도 분리 권장)
public List<OrderSimpleQueryDto> findOrderDtos() {
    return em.createQuery(
        "select new jpabook.jpashop.repository.order.simplequery.OrderSimpleQueryDto(" +
        "o.id, m.name, o.orderDate, o.status, d.address)" +
        " from Order o" +
        " join o.member m" +
        " join o.delivery d", OrderSimpleQueryDto.class)
        .getResultList();
}
```

> [!TIP]
> **쿼리 방식 선택 순서**
> 1. 우선 **엔티티를 DTO로 변환(V2)** 한다.
> 2. 필요하면 **페치 조인(V3)** 으로 최적화한다(대부분의 성능 문제가 여기서 끝난다).
> 3. 그래도 부족하면 **DTO로 직접 조회(V4)** 한다.
> 4. 최후에는 네이티브 SQL이나 스프링 `JdbcTemplate` / `JdbcClient`를 쓴다.

---

## 7. 컬렉션 조회 최적화 (`OneToMany` 관계)

`Order -> OrderItem -> Item`처럼 **일대다(컬렉션) 관계**가 섞이면 데이터 뻥튀기(row 증가)와 페이징 문제가 생긴다.

### 7.1 V1–V6 단계별 비교

| 버전 | 전략 | 쿼리 수 | 페이징 | 핵심 특징 |
| :--- | :--- | :--- | :--- | :--- |
| **V1** | 엔티티 직접 노출 | `1 + N + N + ...` | 가능 | 무한 루프 및 엔티티 노출 문제. |
| **V2** | 엔티티 조회 → DTO 변환 | `1 + N + N + ...` | 가능 | 지연 로딩으로 SQL이 과도하게 실행됨. |
| **V3** | 컬렉션 페치 조인 (`distinct`) | `1`번 | **불가능** | 중복 제거. 단 **메모리 페이징(OOM 위험)** 발생 및 컬렉션 2개 이상 페치 조인 불가. |
| **V3.1** | **`ToOne` 페치 조인 + `batch_fetch_size`** | **`1 + 1` (+1)** | **가능** | **실무 최우선 권장.** `ToOne`은 페치 조인, 컬렉션은 지연 로딩 + `IN` 쿼리 배치 조회. |
| **V4** | DTO 직접 조회 (컬렉션 별도) | `1 + N` | 가능 | 단건 조회에는 유용. 다건 조회 시 N+1 발생. |
| **V5** | DTO 직접 조회 (`IN` + `Map` 최적화) | `1 + 1` | 가능 | `orderIds`를 모아 `IN` 절로 한 번에 조회한 뒤 메모리에서 `Map`으로 조립. |
| **V6** | DTO 직접 조회 (플랫 데이터 `JOIN`) | `1`번 | **불가능** | 조인 결과를 한 번에 받아 애플리케이션에서 `groupingBy`로 재조립. 중복 전송량 증가. |

### 7.2 V3.1: 페이징과 한계 돌파

컬렉션을 페치 조인하면 `다(N)` 기준으로 row가 늘어나 DB 페이징(`LIMIT`, `OFFSET`)이 불가능해진다. 하이버네이트는 경고 로그를 남기고 **전체 데이터를 DB에서 읽어 메모리에서 페이징**하므로 장애로 이어질 수 있다.

1. **`ToOne`(`OneToOne`, `ManyToOne`) 관계는 모두 페치 조인**한다(row 수를 늘리지 않으므로 페이징에 영향 없음).
2. **컬렉션(`OneToMany`)은 지연 로딩**으로 둔다.
3. **`hibernate.default_batch_fetch_size`**(글로벌) 또는 **`@BatchSize`**(개별)를 적용한다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 1000 # 100–1000 사이 권장
```

```java
// V3.1: ToOne만 페치 조인 + DB 페이징 적용
public List<Order> findAllWithMemberDelivery(int offset, int limit) {
    return em.createQuery(
        "select o from Order o" +
        " join fetch o.member m" +
        " join fetch o.delivery d", Order.class)
        .setFirstResult(offset)
        .setMaxResults(limit)
        .getResultList();
}
```

* 쿼리 호출 수가 `1 + N`에서 **`1 + 1`** 수준(`IN (?, ?, ...)`)으로 줄어든다.
* 조인 중복 데이터가 없어 네트워크 전송량이 V3보다 오히려 감소하고 **DB 단에서 정확한 페이징**이 된다.

---

## 8. OSIV와 아키텍처 분리

### 8.1 OSIV ON vs OFF

`spring.jpa.open-in-view` 설정(기본값 `true`)에 따라 영속성 컨텍스트와 DB 커넥션이 살아 있는 범위가 달라진다.

![OSIV ON vs OFF DB 커넥션 생존 범위](./images/jpa_app_04_osiv_comparison.svg)

* **OSIV ON (`true`, 기본값)**: DB 커넥션 획득 시점부터 API 응답이 끝날 때까지 영속성 컨텍스트와 커넥션을 붙잡아 **컨트롤러나 뷰에서도 지연 로딩이 된다.** 다만 외부 API 호출 등으로 응답이 늦어지면 **커넥션 풀 고갈 장애**로 이어질 수 있다.
* **OSIV OFF (`false`)**: 트랜잭션이 끝날 때 영속성 컨텍스트를 닫고 **DB 커넥션을 즉시 반환**한다. 트랜잭션 밖에서는 엔티티가 준영속 상태라 지연 로딩이 안 되므로 모든 지연 로딩과 DTO 변환을 트랜잭션 안에서 끝내야 한다.

### 8.2 Command와 Query 분리

OSIV를 끈 상태(`false`)에서 복잡도를 관리하려면 **핵심 비즈니스 로직(Command)** 과 **화면·API 조회(Query)** 를 나눈다.
* **`OrderService`**: 핵심 비즈니스 로직(등록, 수정, 취소)
* **`OrderQueryService`**: 화면·API 맞춤 조회 전용(`@Transactional(readOnly = true)` 안에서 지연 로딩 및 DTO 변환 완료)

> [!TIP]
> 실시간 트래픽이 몰리는 고객용 API는 **OSIV를 끄고(`false`)**, 커넥션 사용량이 적은 관리자(Admin) 백오피스 등에서는 생산성을 위해 **OSIV를 켜는(`true`)** 식으로 상황에 맞게 선택한다.

### 8.3 스프링 데이터 JPA와 Querydsl 확장

* **스프링 데이터 JPA**: `JpaRepository<Member, Long>` 상속만으로 기본 CRUD와 메서드 이름 기반 쿼리(`findByName`)를 프록시로 자동 구현한다.
* **Querydsl**: JPQL을 자바 코드로 작성해 컴파일 시점 오류 검출, 자동완성, 조건 재사용(`BooleanExpression`), 동적 쿼리를 깔끔하게 해결한다.

---

## 9. 최신 스프링 부트(3.x–4.x / Hibernate 6.x–7.x)와의 차이점

| 구분 | 기존 강의 기준 (Boot 2.x / Hibernate 5.x) | 최신 환경 (Boot 3.x–4.x / Hibernate 6.x–7.x) |
| --- | --- | --- |
| **패키지 & Java 표준** | `javax.*`, Java 8–11 | **`jakarta.*`**, Java 17+(Boot 4는 최신 LTS 권장) |
| **바인딩 파라미터 로깅** | `org.hibernate.type: trace` | **`org.hibernate.orm.jdbc.bind: trace`** (Hibernate 6+) |
| **Jackson Hibernate 모듈** | `Hibernate5Module` (`jackson-datatype-hibernate5`) | Hibernate 6은 **`Hibernate6Module`**, Hibernate 7은 **`Hibernate7Module`**(`jackson-datatype-hibernate7`) 사용 |
| **컬렉션 페치 조인 `distinct`** | JPQL에 `distinct` 수동 명시 | **Hibernate 6+**부터 컬렉션 페치 조인 시 엔티티 중복 자동 제거 |
| **Querydsl 의존성** | 원본 `com.querydsl:querydsl-jpa` | 보안·호환성 유지를 위해 커뮤니티 포크 **`io.github.openfeign.querydsl`** (`7.x`) 권장 |
| **`default_batch_fetch_size` 위치** | `spring.jpa.properties.hibernate.default_batch_fetch_size` | 동일하게 반드시 `properties.hibernate` 하위에 선언(`spring.jpa.hibernate.*`에 두면 무시됨) |

---

## 10. 최종 요약

1. **엔티티 설계 원칙**: Setter를 닫고 비즈니스 메서드를 두며 **모든 연관관계는 지연 로딩(`LAZY`)** 으로 설정하고 컬렉션은 필드에서 초기화한다.
2. **도메인 모델 패턴**: 재고 차감, 주문 취소 같은 핵심 로직을 엔티티에 모아 두고 서비스는 위임과 트랜잭션 경계만 맡는다.
3. **변경 감지 vs 병합**: `em.merge()`는 `null` 덮어쓰기 위험이 있으므로 엔티티를 수정할 때는 반드시 **트랜잭션 안에서 조회 후 변경 감지**를 쓴다.
4. **API와 엔티티 분리**: 요청·응답 모두 **별도 DTO**를 쓰고 컬렉션은 `Result` 객체로 감싸 반환한다.
5. **조회 성능 최적화**: `ToOne`은 **페치 조인**, 컬렉션(`ToMany`) 페이징은 **`ToOne` 페치 조인 + `default_batch_fetch_size`(V3.1)** 로 `1 + 1` 최적화를 맞춘다.
6. **OSIV 전략**: 실시간 API는 `open-in-view: false`로 두고 `Command`와 `Query` 서비스를 분리해 트랜잭션 안에서 조회와 DTO 변환을 끝낸다.
