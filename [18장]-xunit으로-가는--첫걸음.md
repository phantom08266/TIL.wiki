TDD를 마스터 하기 위해서는 필요할 때 작은 단계를 작업하는 법을 배워야 한다.
<br>
<br>

플러거블 셀렉터(Pluggable Selector)
각각 단일 메서드를 구현하는 많은 클래스들이 있는 경우 이를 관리하는데 더 많은 유지 비용이 발생할 수 있다.
(예제 참고 : https://rubypatterns.dev/general/pluggable_selector.html)

따라서 이를 해결하는 방법 중 하나의 클래스에 if-else, switch문을 사용하여 처리하는 방법이 있을 수 있겠지만,
이는 추가가 발생할 경우 계속 코드를 수정해야하는 문제가 있다. <br>
이때 사용할 수 있는 방법이 리플렉션이다.!
```java
private void runMethod() {
    try {
        Class<WasRun> wasRun = WasRun.class;
        Method method = wasRun.getMethod(name);
        method.invoke(this);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
이처럼 외부에서 전달받은 메서드 이름으로 런타임 시간에 동적으로 호출되도록 사용할 수 있으며, 
스프링에서 내부에서 컨테이너 등록이나 AOP 등을 설정할때 주로 사용한다.