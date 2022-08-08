예제 코드 : [Transactional 학습 코드](https://github.com/RedBlue-Labs/june_tech/tree/main/springboot/transactional)

## 트랜잭션이란?!

더 이상 쪼갤 수 없는 작업 단위를 말한다.

즉 ACID(원자성, 일관성, 고립성, 지속성)을 조건을 충족해야하는 성질을 말한다.

![Untitled (3)](https://user-images.githubusercontent.com/39672033/183318980-1804c827-7895-4fce-84fa-a9332f297cc9.png)

### 원자성 (Atomic)

원자성이란 데이터의 변경을 수반하는 **일련의 데이터 조작이 전부 성공할지 전부 실패할지를 보증**
하는 구조

### 일관성 (****Consistency****)

- 트랜잭션이 **안전하게 수행된다는 것을 보장**하기 위한 성질
- 데이터 조작 전후에 그 상태를 유지하는 것을 보증하는 것을 의미**.**

### 고립성(****Isolation****)

데이터 조작을 다수의 사용자가 동시에 실행해도 '각각의 처리가 모순없이 실행되는 것을 보증한다.'

### 지속성(****Durability****)

트랜잭션을 완료(COMMIT)하고 완료 통지를 사용자가 받는 시점에 그 트랜잭션이 영구적이 되어 그 결과를 잃지 않는 것(DB에 저장)

<br>

## 스프링에서 트랜잭션을 제공하는 방법

![Untitled (4)](https://user-images.githubusercontent.com/39672033/183319019-91eb3797-159e-4ba0-b829-fd893334a5c5.png)

![스크린샷 2022-08-07 오후 9 07 44](https://user-images.githubusercontent.com/39672033/183319045-9ba71e8b-d051-4a2b-a628-73ef99efc5b3.png)

## 격리수준

![Untitled (5)](https://user-images.githubusercontent.com/39672033/183319146-45c140c0-b8a6-4275-a89d-c546bd5ec692.png)



  | DIRTY READ | NON-REPEATABLE READ | PHANTOM READ
-- | -- | -- | --
READ UNCOMMITED | 발생 | 발생 | 발생
READ COMMITED | 발생하지 않음 | 발생 | 발생
REPEATABLE READ | 발생하지 않음 | 발생하지 않음 | 발생(InnoDB는 발생하지 않음)
SERIALIZABLE | 발생하지 않음 | 발생하지 않음 | 발생하지 않음


### Dirty Read

커밋되지 않는 데이터를 읽어오는 현상

![Untitled (6)](https://user-images.githubusercontent.com/39672033/183319259-5a38da76-bb08-40bf-aca6-78541c7b9aa2.png)

### NON-REPEATABLE READ

하나의 트랜잭션에서 같은 쿼리를 두번이상 호출 시 다른 결과가 나올 수 있다. (다른 트랜잭션에서 커밋을 한 경우)

![Untitled (7)](https://user-images.githubusercontent.com/39672033/183319281-c04f33e9-f8d3-46da-a99e-ea0780443150.png)

### PHANTOM READ

하나의 트랜잭션에서 일정 범위의 레코드를 두 번 이상 수행할 때 처음 수행할 때 없던 레코드가 나타나는 현상

![Untitled (8)](https://user-images.githubusercontent.com/39672033/183319293-861ba0d4-b6ef-4eb1-b211-37fc40fd9b66.png)

## **propagation - 전파레벨**

- **역할**
    - 트랜잭션 동작 도중 다른 트랜잭션을 호출할 때, 어떻게 할 것인지 지정하는 옵션이다
- **사용 - 전파속성**
    - **REQUIRED(DEFAULT)**
        - 이미 진행중인 트랜잭션이 있다면 해당 트랜잭션 속성을 따르고, 진행중이 아니라면 새로운 트랜잭션을 생성한다.
    - **REQUIRED_NEW**
        - 항생 새로운 트랜잭션을 생성한다. 이미 진행중인 트랜잭션이 있다면 잠깐 보류하고 해당 트랜잭션 작업을 먼저 진행한다
    - **SUPPORT**
        - 이미 진행 중인 트랜잭션이 있다면 해당 트랜잭션 속성을 따르고, 없다면 트랜잭션을 설정하지 않는다.
    - **NOT_SUPPORT**
        - 이미 진행중인 트랜잭션이 있다면 보류하고, 트랜잭션 없이 작업을 수행한다.
    - **MANDATORY**
        - 이미 진행중인 트랜잭션이 있어야만, 작업을 수행한다. 없다면 Exception을 발생시킨다.
    - **NEVER**
        - 트랜잭션이 진행중이지 않을 때 작업을 수행한다. 트랜잭션이 있다면 Exception을 발생시킨다.
    - **NESTED**
        - 진행중인 트랜잭션이 있다면 중첩된 트랜잭션이 실행되며, 존재하지 않으면 REQUIRED와 동일하게 실행된다.

### **noRollbackFor - 예외무시**

  - 특정 예외 발생 시 rollback하지 않는다

### **rollbackFor - 예외추가**

  - 특정 예외 발생시 강제로 rollback시키도록 추가한다.

### **timeout**

  - 지정한 시간 내에 메소드 수행이 완료되지 않으면 rollback한다

### 주의사항

@Transactional 에 private 메서드에 사용하면 트랜잭션이 적용되지 않는다.

## Reference

- [https://junhyunny.github.io/information/transcation-isolation/](https://junhyunny.github.io/information/transcation-isolation/)
- 토비의 스프링