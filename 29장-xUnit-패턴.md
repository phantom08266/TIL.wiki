## 화이트 박스 테스트 vs 블랙박스 테스트

- 화이트 박스 테스트
  - 응용 프로그램의 내부 구조와 동작을 검사하는 것을 말한다.
- 블랙박스 테스트
  - 내부 구조나 작동 원리를 모르는 상태에서 소프트웨어의 동작을 검사하는 방법

### 🤔그렇다면 단위테스트는 블랙박스 테스트일까요 아니면 화이트 박스 테스트일까요?

이에 대해 다양한 정보를 조사해 보고 나름의 결론은 블랙박스일 수도 있고 화이트 박스 테스트일 수도 있다는 것입니다. <br>
다만 대부분의 단위테스트를 **블랙박스 테스트**로 작성해야 한다!<br>
그 이유는 화이트박스 테스트로 단위테스트를 작성하면 서비스 로직과 테스트 코드가 강하게 의존하기 때문에 약간의 기능변경에 따른 테스트 코드 수정이 많아질 수 있습니다.<br>
(참고자료 : https://softwareengineering.stackexchange.com/questions/362746/what-is-black-box-unit-testing, https://softwareengineering.stackexchange.com/questions/64362/does-tdd-formally-use-black-box-testing-to-supplement-unit-tests)

## xUnit 패턴

### Assertion을 사용하여 테스트 결과 검증

### 픽스처
공통으로 사용하는 객체, 값들을 셋팅하는 코드를 픽스처라고 하며, 보통 setup메서드에서 이를 처리한다. <br>
jUnit5에서는 @BeforeEach 애노테이션이 붙은 메서드를 말한다. <br>

### 외부 픽스처
외부 자원이 있을 경우 모든 테스트들은 각각의 독립성을 보존해야 하기 때문에 반드시 이전에 설정된 외부 자원들은 해제 해야한다. 

### 테스트 메서드
메서드 이름은 명시적으로 잘 작성하거나 Junit5의 @DisplayName 애노테이션을 적극 활용한다.
 
### 예외 테스트

### 전체 테스트

