# DDD와 비즈니스 로직 배치 전략

<br />
<br />

* Transaction Script, Entity(Rich Domain Model), Value Object, Domain Service(DI) 비교 및 실무 주의사항

---

```
백엔드(특히 Spring 기반) 애플리케이션을 개발하다 보면
비즈니스 로직을 Service에 둘지, Entity에 둘지, 별도 도메인 클래스로 분리할지 고민하게 된다.

Microsoft Azure Architecture Center의 Tactical DDD에서는
비즈니스 로직(검증, 상태 변경, 규칙)을 Entity와 Value Object에 두고,
Service 클래스에 로직을 몰아넣는 빈약한 도메인 모델(Anemic Domain Model)을 안티패턴으로 지적한다.

다만 실무에서는 도메인의 복잡도와 성격, 그리고 사용하는 ORM 특성에 따라
Transaction Script, Entity 중심 모델, 별도 도메인 클래스(DI)를 적절히 조합해 사용한다.

세 가지 패턴의 구조와 예시, 그리고 실무에서 발생할 수 있는 문제점을 정리해 본다.
```

<br />
<br />
<br />
<br />

1. Transaction Script (Service 중심 처리)

```
하나의 유스케이스를 처리하는 절차를 Service 메서드 안에 순차적으로 작성하는 방식이다.

Entity는 데이터를 담는 역할만 하고, 실제 처리 흐름과 조건 판단이 Service 레이어에 위치한다.

복잡한 상태 전이나 도메인 규칙이 없는 단순 CRUD(ex 공지사항 등록/수정, 단순 목록 조회 등)에서는
불필요한 추상화와 보일러플레이트를 줄일 수 있어 실용적이다.
```

```java
@Entity
public class Notice {
    @Id @GeneratedValue
    private Long id;
    private String title;
    private String content;

    public Notice(String title, String content) {
        this.title = title;
        this.content = content;
    }

    public void setTitle(String title) { this.title = title; }
    public void setContent(String content) { this.content = content; }
}

@Service
public class NoticeService {
    private final NoticeRepository noticeRepository;

    public NoticeService(NoticeRepository noticeRepository) {
        this.noticeRepository = noticeRepository;
    }

    @Transactional
    public void updateNotice(Long id, String title, String content) {
        Notice notice = noticeRepository.findById(id).orElseThrow();
        notice.setTitle(title);
        notice.setContent(content);
    }
}
```

<br />
<br />
<br />

2. Entity와 Value Object에 비즈니스 로직 배치 (Rich Domain Model)

```
검증, 상태 변경, 단일 도메인의 비즈니스 규칙을 Entity 내부에 두는 방식이다. (Tactical DDD 핵심 원칙)

Application Service는 트랜잭션 관리, Repository 호출, 인증, 알림 등 유스케이스의 흐름만 조율하며,
직접적인 비즈니스 판단 로직은 가지지 않는다.

예를 들어 배송을 취소할 수 있는지 여부는 외부 Service가 아니라 Delivery Entity 스스로 판단한다.

또한 금액(음수 불가), 기간(startDate <= endDate), 수량처럼 값 자체의 규칙은
식별자(ID)가 없는 불변 Value Object(VO, Java에서는 record 활용)로 분리하면 여러 도메인에서 안전하게 재사용할 수 있다.

* Aggregate와 트랜잭션 경계
- Aggregate Root는 하나의 일관성·트랜잭션 경계를 의미한다.
- 한 트랜잭션에서는 가급적 하나의 Aggregate를 수정하고, 다른 Aggregate는 객체 직접 참조 대신 ID로 참조해 결합도와 락 경합을 낮춘다.
```

```java
// 값 자체의 불변식을 보장하는 불변 Value Object (VO)
public record DeliveryWindow(LocalDateTime startAt, LocalDateTime endAt) {
    public DeliveryWindow {
        if (startAt == null || endAt == null || endAt.isBefore(startAt)) {
            throw new IllegalArgumentException("종료 시각은 시작 시각보다 빠를 수 없음");
        }
    }
}

public class Delivery {
    private Status status;
    private DeliveryWindow window;

    public void cancel() {
        if (status != Status.READY) {
            throw new IllegalStateException("집기 전에만 취소할 수 있음");
        }
        this.status = Status.CANCELED;
    }
}

@Service
public class DeliveryApplicationService {
    private final DeliveryRepository repository;

    public DeliveryApplicationService(DeliveryRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void cancel(Long deliveryId) {
        Delivery delivery = repository.findById(deliveryId).orElseThrow();
        delivery.cancel();
        repository.save(delivery); // JPA 사용 시 영속 상태 엔티티는 변경 감지(Dirty Checking)로 생략 가능
    }
}
```

<br />
<br />
<br />

3. 도메인 비즈니스 클래스 분리 + DI (Domain Service / Policy)

```
하나의 Entity에 자연스럽게 속하지 않는 규칙이나,
외부 의존성이 필요한 정책/계산 로직을 별도의 순수 도메인 클래스로 분리하는 방식이다.

Entity와 도메인 클래스의 책임 분리 기준은 다음과 같다.
- 값 자체의 형식·범위·계산 불변식 (ex 금액, 기간) -> Value Object (VO)
- 자기 필드만으로 판단 가능한 상태 전이 불변식 (ex status != READY) -> Entity 내부
- 여러 Entity/Aggregate에 걸친 규칙 (ex 배송과 드론을 함께 보는 스케줄링) -> Domain Service
- 현재 시간(Clock), 설정값, 회원 등급 등 외부 의존성이 필요하거나 변경이 잦은 정책 -> Policy 클래스

이런 도메인 서비스/정책 클래스는 내부에 요청마다 변하는 데이터(가변 상태)가 없는 Stateless(무상태) 객체이므로,
요청마다 new로 인스턴스화하지 않고 DI(싱글톤 빈)로 주입해 사용한다.

생성 시 한 번 주입되어 바뀌지 않는 final 의존성(ex Clock)은 변하는 상태가 아니므로 안전하며,
테스트 시 가짜 구현체나 고정된 시간(Clock)으로 교체하기 쉬워진다.

* 도메인 계층의 프레임워크 독립성을 지키고 싶다면 클래스에 @Component를 직접 붙이지 않고
  @Configuration의 @Bean으로 등록해 주입하는 방식을 사용한다.

* JPA 외 ORM(NestJS + Drizzle, MyBatis 등)에서의 실무 변형
- 영속성 컨텍스트나 Dirty Checking 없이 순수 데이터 객체(Row)를 반환하는 환경에서는
  억지로 Rich Entity를 흉내 내기보다 Stateless Business / Domain Service 클래스와 순수 함수에
  검증·상태 전이·계산 규칙을 모으는 방식(Functional DDD)이 테스트와 유지보수에 훨씬 실용적이다.
```

```java
// 1) 여러 Entity(Aggregate)에 걸친 규칙 -> Domain Service
public class Scheduler {
    public void schedule(Delivery delivery, Drone drone) {
        if (!drone.isAvailable(delivery.getWindow())) {
            throw new IllegalStateException("그 시간에 드론이 없음");
        }
        delivery.assign(drone.getId());
    }
}

// 2) 외부 의존성(Clock)과 정책 규칙 분리 -> Policy (Stateless)
public class CancelPolicy {
    private final Clock clock; // 생성 시 주입되는 불변(final) 의존성

    public CancelPolicy(Clock clock) {
        this.clock = clock;
    }

    public void validate(Delivery delivery) {
        LocalDateTime now = LocalDateTime.now(clock);
        if (now.isAfter(delivery.getPickupAt().minusMinutes(30))) {
            throw new IllegalStateException("출발 30분 전까지만 취소할 수 있음");
        }
    }
}

// 3) Application Service에서 DI로 주입받아 유스케이스 조율
@Service
public class DeliveryApplicationService {
    private final DeliveryRepository deliveryRepository;
    private final DroneRepository droneRepository;
    private final CancelPolicy cancelPolicy;
    private final Scheduler scheduler;

    public DeliveryApplicationService(
            DeliveryRepository deliveryRepository,
            DroneRepository droneRepository,
            CancelPolicy cancelPolicy,
            Scheduler scheduler
    ) {
        this.deliveryRepository = deliveryRepository;
        this.droneRepository = droneRepository;
        this.cancelPolicy = cancelPolicy;
        this.scheduler = scheduler;
    }

    @Transactional
    public void cancel(Long deliveryId) {
        Delivery delivery = deliveryRepository.findById(deliveryId).orElseThrow();
        cancelPolicy.validate(delivery); // 시간/정책 검증 (Policy)
        delivery.cancel();               // 상태 전이 및 불변식 검증 (Entity)
    }

    @Transactional
    public void assignDrone(Long deliveryId, Long droneId) {
        Delivery delivery = deliveryRepository.findById(deliveryId).orElseThrow();
        Drone drone = droneRepository.findById(droneId).orElseThrow();
        scheduler.schedule(delivery, drone); // 다중 Entity 규칙 (Domain Service)
    }
}
```

<br />
<br />
<br />

4. 패턴별 비교

<br />

|패턴|비즈니스 로직 위치|객체 생성 방식|적합한 상황|
|-|-|-|-|
|Transaction Script|Service|DI (싱글톤)|규칙이 거의 없는 단순 CRUD, 단순 조회|
|Rich Domain Model|Entity 내부|`new` / DB 조회 (Stateful)|단일 Entity의 상태 전이, 자체 불변식 검증|
|Value Object (VO)|불변 값 객체 (`record` 등)|`new` (Immutable)|금액·기간·코드 등 값 자체의 검증과 계산 재사용|
|Domain Service / Policy|별도 도메인 클래스|DI (Stateless 싱글톤)|여러 Entity에 걸친 규칙, 외부 의존성(`Clock` 등)이 필요한 정책, 비-JPA(Drizzle 등) 도메인 규칙 분리|

<br />
<br />
<br />

5. 실무에서 발생할 수 있는 문제점 및 주의사항

```
1) Service·Repository 레이어에 비즈니스 로직이 몰릴 때의 문제 (Anemic Model & 높은 결합도)
- Service와 Repository는 DB 쿼리, 외부 API 클라이언트, 트랜잭션 등 인프라 의존성이 모이는 계층이다.
- 여기에 복잡한 비즈니스 규칙까지 섞이면 결합도가 급격히 높아지고 거대한 God Service / God Repository가 된다.
- Service 간 상호 호출(순환 참조)이 생기기 쉽고, 순수한 규칙 하나를 검증하려고 수많은 Mock 객체를 만들어야 한다.
- 따라서 조건 분기, 상태 전이, 금액 계산 같은 비즈니스 규칙이 생기는 순간
  인프라 계층 밖(Entity, VO 또는 순수 도메인/Business 클래스)으로 분리하는 것이 좋다.
```

```
2) DI(싱글톤) 객체에 상태를 두었을 때의 문제 (동시성 버그)
- Spring과 NestJS에서 DI로 관리하는 객체(Bean / Provider)는 기본적으로 애플리케이션 전체에 1개만 생성되는 싱글톤(Singleton)이다.
- Java/Spring은 멀티 스레드 환경에서 여러 요청이 동시에 그 단 1개의 객체를 공유해 호출한다.
- Node.js/NestJS 역시 싱글 스레드이지만 async/await 비동기 대기 시점에 다른 요청이 끼어들어(Interleaving) 동일한 덮어쓰기가 발생한다.
- 생성 시 한 번 주입되고 변하지 않는 final / readonly 의존성은 괜찮지만,
  요청마다 값이 바뀌는 가변 필드(Mutable Field)를 DI 객체에 두면
  다른 사용자의 데이터가 덮어써지는 Race Condition(경쟁 상태)이 발생한다.
- DI 객체는 반드시 Stateless(무상태)로 유지해야 하며,
  요청마다 달라지는 데이터는 Entity, VO, 메서드 파라미터, 지역 변수로만 다뤄야 한다.
```

```java
// 잘못된 예시 -> 싱글톤 DI 객체에 가변 필드를 둔 경우
@Component
public class BadCancelPolicy {
    private Delivery currentDelivery; // ❌ 멀티 스레드(Spring) 또는 async/await(NestJS) 환경에서 요청 A와 B가 서로 덮어씀

    public void validate(Delivery delivery) {
        this.currentDelivery = delivery;
        // ... 다른 요청이 currentDelivery를 변경하면 엉뚱한 배송을 검증하게 됨
    }
}
```

```
3) 모든 곳에 Rich Domain Model(Entity)을 강요할 때의 문제 (오버엔지니어링 & ORM 마찰)
- 규칙이 거의 없는 단순 CRUD나 목록 조회에까지 무리하게 DDD 구조를 적용하면
  보일러플레이트만 늘어나고 개발 생산성이 떨어진다.
- JPA 같은 ORM Entity에 모든 도메인 로직을 억지로 넣다 보면
  지연 로딩(Lazy Loading), 프록시, 양방향 연관관계, 대량 배치 처리 성능 문제와 충돌하기 쉽다.
- 실무에서는 핵심 도메인(Core Domain)에는 Entity + VO + Domain Service(DDD)를 적용하고,
  단순 CRUD나 조회 기능은 Transaction Script나 별도 조회 쿼리(CQRS)로 처리하는 혼합 전략이 현실적이다.
```

<br />
<br />
<br />
<br />

```
* 참고
Microsoft Azure Architecture Center - Tactical DDD
```
