# Day 4 - 미션

## 1. 코드 리팩토링

### Origin Code(리팩토링 전)
```java
public boolean validateOrder(Order order) {
    if (order.getItems().size() == 0) {
        log.info("주문 항목이 없습니다.");
        return false;
    } else {
        if (order.getTotalPrice() > 0) {
            if (!order.hasCustomerInfo()) {
                log.info("사용자 정보가 없습니다.");
                return false;
            } else {
                return true;
            }
        } else if (!(order.getTotalPrice() > 0)) {
            log.info("올바르지 않은 총 가격입니다.");
            return false;
        }
    }
    return true;
}
```
###
### 문제 진단
1. if 조건에 수식이 들어가 집중을 분산시킨다.
2. 불필요한 else 문이 존재해 가독성을 떨어뜨린다.
##
### Refactored Code(리팩토링 후)
```java
public boolean validateOrder(Order order) {
        if (order.isEmpty()) {
            log.info("주문 항목이 없습니다.");
            return false;
        }

        if (order.isInvalidPrice()) {
            log.info("올바르지 않은 총 가격입니다.");
            return false;
        }

        if (!order.hasCustomerInfo()) {
            log.info("사용자 정보가 없습니다.");
            return false;
        }

        return true;
    }
```
###
### 리팩토링 해설
1. 엔티티로 추정되는 Order 안에 Order의 각종 상태를 알 수 있는 메서드를 만들어 가독성을 향상시켰다.
2. 가독성을 해치는 중첩 if 문과 불필요한 else 조건들을 제거하였다.


***

## 2. SOLID 정리(JAVA)
S(단일 책임 원칙): 클래스는 단 하나의 책임만 가져야 한다.
O(개방-폐쇄 원칙): 확장에는 열려 있어야 하고, 수정에는 닫혀 있어야 한다.  
L(리스코프 치환 원칙): 자식 클래스는 부모 클래스를 대체하여 사용할 수 있어야 한다.  
I(인터페이스 분리 원칙): 특정 클라이언트를 위한 인터페이스를 분리하여, 불필요한 의존성을 줄여야 한다.  
D(의존 역전 원칙): 고수준 모듈은 저수준 모듈에 의존하지 않고, 둘 다 추상화에 의존해야 한다.  