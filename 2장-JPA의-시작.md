### **EntityManagerFactory**

- **EntityManagerFactory**는 JPA를 사용하기위한 공장이라고 생각하면된다.
- 동작방식은 xml 혹은 yml로 설정한 설정값을 토대로 JPA를 동작시키기 위한 기반을 다진다. 즉 JPA 구현체에 따라 필요하다면 DB 커넥션 풀도 생성함으로 초기 로딩하는 비용이 크다. 그래서 보통 프로그램 시작 시 한번만 생성하고 이를 공유해서 사용한다.(프로그램 종료 시 해제해야 한다.)
- EntityManagerFactory는 **Thread safe**하기 때문에 여러 Thread에서 접근하여도 **동시성 문제가 발생하지 않는다.**

### **EntityManager**

- **EntityManager**는 JPA의 대부분의 기능들을 제공한다.(CRUD)
- 내부적으로 DB와의 커넥션을 유지하고 있으므로 여러 Thread가 접근하여 사용하면 **동시성 문제가 발생**한다. 즉 **Thread safe하지 않다**.
- 생성한 EntityManager는 반드시 종료해야 한다.

## **JPQL vs SQL**

JPQL

- Entity객체를 대상으로 쿼리
- 대소문자를 명확히 구분한다.

SQL

- DB테이블 대상으로 쿼리
- 관례상 대소문자를 구분하지 않는다.