<img src="https://github.com/user-attachments/assets/8c4f41ab-994d-4d39-8544-12c2aafb5f67" width=100%>

## 목차
- [들어가며](#들어가며)

# 들어가며

최근 머니몽 프로젝트의 구조 개편이 이루어지고 있다. 앱이 배포된 후 새로운 기능도 추가되고, 화면 구조도 개편되면서 프로젝트 구조적으로 아쉬운 점이 보여 이번 기회에 개선하는 방향으로 의사결정이 이뤄졌다.

이번에 개선할 아쉬운 점은 클라이언트에게 사용하지 않는 인터페이스까지 제공되는 것이다.

때문에 가장 먼저 시도한 것은 **Domain Layer 도입**이다.

# Domain Layer 도입

머니몽은 모듈화를 통해 역할에 따라 모듈이 분리되어 있지만, 설계 단계에서 **클린 아키텍처**를 참고하였다. 

<img src="https://github.com/user-attachments/assets/5c5e7522-dc28-42d6-b375-8f0092fcfeec" width=100%>

> 출처: https://tech.olx.com/clean-architecture-and-mvvm-on-ios-c9d167d9f5b3

하지만, 개발 초기엔 `UseCase`의 필요성을 느끼지 못했다. 왜냐하면 `Repository`만으로도 모든 동작을 수행할 수 있었으며, 그 만큼 개발 시간이 늘어나기 때문이다. 즉, 머니몽의 `Repository`는 `Repository + UseCase`의 역할을 수행했다.

하지만, API와 기능들이 확장되면서 Repository의 사이즈가 커지고, 그로인해 클라이언트가 접근하지 않은 인터페이스까지 제공되는 문제가 발생했으며, 이는 객체지향적으로 봐라봤을 때 SOLID 원칙의 ISP(Interface Segregation Principle)에 위반된다.

# 문제

Domain Layer를 도입함으로써 다음과 같은 문제를 해결하려고 한다.

1. 클라이언트에게 불필요한 인터페이스 최소화
2. Presentation Layer와 Data Layer 의존 관계 제거

## 클라이언트에게 불필요한 인터페이스 최소화

### 기존 구조

<img src="https://github.com/user-attachments/assets/dd4fb884-c082-4f30-9fd5-1aad47065ce6" width=300>



![image](https://github.com/user-attachments/assets/ae07e25a-8588-45ad-bf6a-77044e76496f)
