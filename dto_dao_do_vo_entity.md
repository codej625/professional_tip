# DTO, DAO, DO, VO, Entity

<br />
<br />

* 계층 간 데이터 전달 및 처리에 사용되는 여러 객체들

---

```
웹 애플리케이션(특히 Spring 기반 백엔드)을 개발하다 보면
Controller, Service, Repository(DB) 같은 각 계층 간에 데이터를 주고받거나
비즈니스 로직과 데이터베이스 테이블을 표현하기 위해 다양한 객체를 사용하게 된다.

겉보기에는 모두 데이터를 담는 클래스처럼 비슷해 보이지만,
각 객체는 맡고 있는 역할과 책임, 사용되는 계층이 다르다.

목적에 맞게 객체를 분리하면 계층 간 결합도를 낮추고 유지보수성을 높일 수 있다.

대표적으로 자주 쓰이는 DTO, DAO, DO, VO, Entity의 개념과 차이를 정리해 본다.
```

<br />
<br />
<br />
<br />

1. DTO (Data Transfer Object)

```
DTO는 데이터 전송 객체로,
주로 계층 간 데이터를 전달하기 위해 사용된다.

별도의 비즈니스 로직을 가지지 않으며,
순수하게 데이터를 담기 위한 필드와 getter/setter(또는 불변 객체 구성을 위한 생성자, Java record 등)로 구성된다.

주로 서비스 계층(Service Layer)과 웹 계층(Controller Layer) 간 데이터 교환에 사용된다.
(상세 분류 시 Request / Response로 나눌 수 있다.)
```

<br />
<br />
<br />

2. DAO (Data Access Object)

```
데이터베이스와의 상호작용을 추상화하고 데이터베이스에 접근하는 데 사용된다.

DAO는 주로 CRUD(Create, Read, Update, Delete) 연산을 수행하는 메서드들을 포함한다.

* 아래 표를 참고하여 패키지명 분류 확인 (일반적으로 많이 쓰이는 패키지 분류)
* MyBatis를 사용하는 프로젝트는 dao(또는 mapper) 패키지와 model(또는 dto/vo) 패키지로 분류하는 경우가 많음
* JPA를 사용하는 프로젝트는 domain 패키지에 entity, repository를 넣어 분류하는 경우가 많음
```

<br />

|역할|Package (일반/JPA)|MyBatis|JPA|
|-|-|-|-|
|Table (데이터 모델)|model / domain (entity)|VO / DTO (`UserVO`)|Entity (`User`)|
|Data Access (DB 접근)|dao / domain (repository)|DAO / Mapper (`UserDAO`, `UserMapper`)|Repository (`UserRepository`)|

<br />
<br />
<br />

3. DO (Domain Object)

```
비즈니스 도메인의 핵심 개념과 규칙을 표현하는 객체이다.

단순히 데이터를 담는 용도를 넘어, 해당 도메인이 가져야 할 상태(데이터)와 행위(비즈니스 로직)를 함께 포함한다.

넓은 의미에서 Entity와 VO를 모두 포함하는 개념으로 쓰이며,
실무에서는 DB 테이블과 매핑되는 Entity 자체를 도메인 객체로 사용하거나,
영속성 모델(Entity)과 순수 도메인 모델(DO)을 분리해 사용하기도 한다.
```

<br />
<br />
<br />

4. VO (Value Object)

```
값 그 자체를 표현하는 객체이다. (예: Money, Address, Email 등)
데이터 전달 객체(DTO)와 달리 단순 전달 목적이 아니라,
비즈니스 로직에서 의미 있는 값의 단위로 사용되며 필요에 따라 값 검증이나 계산 같은 도메인 로직을 포함할 수 있다.
```

```
불변성 (Immutable)
- 값을 가지고 있지만 한 번 생성되면 내부 상태가 변경되지 않는다. (setter를 두지 않음)
  이는 객체의 상태를 안정적으로 유지하고 예측 가능하게 만든다.

동등성 (Equality)
- Value Object는 내부 속성 값이 같으면 동등하다고 간주한다.
  즉, 주소값이 달라도 값이 같으면 같은 객체로 취급한다. (equals / hashCode 재정의)

식별성 (Identity)이 없음
- Value Object는 고유한 식별자(ID)보다 값 자체가 중요한 경우에 사용된다.
  (고유 키로 구분하지 않고 오직 값으로만 비교한다.)
```

<br />
<br />
<br />

5. Entity

```
Entity는 데이터베이스의 테이블(엔티티)과 매핑되는 객체이다.

테이블의 각 열(Column)을 객체의 필드로 매핑하며,
VO와 달리 고유한 식별자(ID/PK)를 가져 내부 속성 값이 변하더라도 식별자가 같으면 같은 객체로 취급한다.

스프링부트에서 Entity는 주로 JPA(Java Persistence API)를 사용하여 정의되고,
@Entity 어노테이션을 클래스 위에 붙여서 JPA에게 이 클래스가 엔티티임을 알린다.

Entity는 DB 스키마와 밀접하게 연관되어 있으므로,
Controller의 요청/응답 객체로 직접 노출하지 않고 DTO로 변환해 사용하는 것이 권장된다.
```
