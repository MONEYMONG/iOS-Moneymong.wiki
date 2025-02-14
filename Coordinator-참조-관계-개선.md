<img src="https://github.com/user-attachments/assets/ad322f6c-4cfd-433a-b379-a5e18783ffc1" width=100%>

## 문제 상황
- 관련 PR: [#96](https://github.com/MONEYMONG/iOS-Moneymong/pull/96)

Moneymong에서 채택한 Coordinator Pattern의 경우 다음과 같은 구조의 참조 관계를 띄고 있다.

<img width=400 src="https://github.com/user-attachments/assets/06b2b9ea-bd2c-4804-82f0-e083fb69e5b4">

즉, Coordinator는 Parent Coordinator에 의해 참조 카운팅을 유지하고, 만약 ViewController가 메모리에서 해지되더라도 Coordinator는 별도의 처리를 하지 않으면, 메모리에 남아있게 된다.

기존에는 Coordinator를 메모리에서 해제시키기 위해 아래 코드와 같이 `remove()` 메서드를 통해 Coordinator를 메모리에서 해제시켰다.

```swift
public protocol Coordinator: AnyObject {
  var navigationController: UINavigationController { get set }
  var parentCoordinator: Coordinator? { get set }
  var childCoordinators: [Coordinator] { get set }

  func remove() // 자기자신을 부모의 childCoordinators 스택에서 제거
}

public extension Coordinator {
  func remove() {
    parentCoordinator?.childCoordinators.removeAll { $0 === self }
  }
}
```

여기서 문제는, 
1. 현재 Moneymong의 경우 Coordinator와 ViewController의 관계가 1:N 관계로 이루어져있기 때문에 올바른 시점에 `remove()`를 호출해야한다.
2. 개발자가 직접 `remove()`를 호출해 Coordinator를 메모리에서 해제시켜야하기 때문에 잠재적으로 메모리 누수 혹은 버그 발생 가능성이 있다.

실제로, 8개의 Coordinator 중 4개의 Coordinator만 `remove()` 메서드를 호출하고 있었고, 1:N 관계로 인해 코드 리뷰를 통한 문제를 파악하기 어려웠다.

## 해결 방법

해결 방법은 Coordinator를 필요로하는 ViewController가 없을 때 함께 Coordinator를 해제시키는 것이다.

<img width=400 src="https://github.com/user-attachments/assets/1239ec05-f176-4eaf-971c-f2fffc0c8add">

위와 같은 구조로 참조 관계를 수정하면, Coordinator를 참조하는 ViewController가 메모리에세 모두 해제되면 자연스럽게 Coordinator도 함께 메모리에서 해제된다.

그러기 위해 Coordinator를 다음과 같이 수정하였다.

```swift
public protocol Coordinator: AnyObject {
  var navigationController: UINavigationController? { get set }
  var parentCoordinator: Coordinator? { get set }
}
```

더 이상 필요하지 않은 `childCoordinators: [Coordinator]` 변수와 `remove()` 메서드를 제거하고, Coordinator를 ViewController가 강한참조하도록 만들어 ViewController가 메모리에서 해제되는 시점에 Coordinator 또한 함께 해제되도록 개선했다.
