<img src="https://github.com/user-attachments/assets/8c4f41ab-994d-4d39-8544-12c2aafb5f67" width=100%>

## 목차
- [들어가며](#들어가며)

# 들어가며

최근 머니몽 프로젝트의 구조 개편이 이루어지고 있다. 앱이 배포된 후 새로운 기능도 추가되고, 화면 구조도 개편되면서 프로젝트 구조적으로 아쉬운 점이 보여 이번 기회에 개선하는 방향으로 의사결정이 이뤄졌다.

이번에 개선해야 할 아쉬운 점은 클라이언트에게 사용하지 않는 인터페이스까지 제공된다는 것이다.

때문에 가장 먼저 시도한 것은 **Domain Layer 도입**이다.

# Domain Layer 도입

머니몽은 모듈화를 통해 역할에 따라 모듈이 분리되어 있지만, 설계 단계에서 **클린 아키텍처**를 참고하였다. 

<img src="https://github.com/user-attachments/assets/5c5e7522-dc28-42d6-b375-8f0092fcfeec" width=100%>

> 출처: https://tech.olx.com/clean-architecture-and-mvvm-on-ios-c9d167d9f5b3

개발 초기엔 `UseCase`의 필요성을 느끼지 못했다. 왜냐하면 `Repository`만으로도 모든 동작을 수행할 수 있었으며, 그 만큼 개발 시간이 늘어나기 때문이다. 즉, 머니몽의 `Repository`는 `Repository + UseCase`의 역할을 수행했다.

하지만, API와 기능들이 확장되면서 Repository의 사이즈가 커지고, 이로 인해 클라이언트가 필요로 하지 않는 인터페이스까지 노출되는 문제가 발생했다. 이는 객체지향 설계 관점에서 SOLID 원칙 중 ISP(Interface Segregation Principle, 인터페이스 분리 원칙)를 위반하는 행위이며, 불필요한 인터페이스가 제공될 경우 객체의 역할을 벗어나는 동작을 수행할 가능성이 있다.

# 문제

Domain Layer를 도입함으로써 다음과 같은 문제를 해결하려고 한다.

1. 클라이언트에게 불필요한 인터페이스 최소화
2. Presentation Layer와 Data Layer 의존 관계 제거

## 클라이언트에게 불필요한 인터페이스 최소화

### 기존 구조

<img src="https://github.com/user-attachments/assets/dd4fb884-c082-4f30-9fd5-1aad47065ce6" width=300>

기존 의존 관계는 다이어그램과 같이 클라이언트가 Repository에 직접 접근해 데이터를 가져오거나, 네트워크 통신을 하였다. Repository는 많은 인터페이스를 제공하지만, MyPage에서 필요한 인터페이스는 `user()`와 `logout()`뿐이다. 다른 인터페이스는 사실 제공될 필요가 없는 것이다.

### 개선한 구조

<img src="https://github.com/user-attachments/assets/ae07e25a-8588-45ad-bf6a-77044e76496f" width=600>

위와 같이 인터페이스를 분리하기 위해 UseCase를 도입하였다.

MyPage는 Repository 대신 GetMyInfoUseCase와, LogoutUseCase를 통해 동작을 처리한다. 이로 인해 MyPage는 더 이상 불필요한 인터페이스가 제공되지 않으며, 각 객체가 역할에 맞는 동작만 수행할 수 있도록 있다.

## Presentation Layer와 Data Layer 의존 관계 제거

Presentation Layer(머니몽에선 Feature)에 해당하는 MyPage는 Data Layer(머니몽에선 Core)에 해당하는 Repository에 접근하기 위해 Core를 import 해야했다. Core에는 Repository 외에도 Network, LocalStorage 등 클라이언트 뒤에서 동작하는 객체들이 포함되어 있다. 

Feature와 Core 두 모듈이 물리적으로 연결되어 있기 때문에 Feature는 언제든 Core에 있는 Network, LocalStorage 등에 접근할 수 있었다. 이와 같이 계층이 확실하게 나눠져 있지 않아 개발을 하다보면 MyPage에서 Network를 직접 접근하는 등 혼란이 발생할 수 있다.

Domain Layer를 도입해 두 모듈 의존성을 물리적으로 분리시킬 수 있었다.



