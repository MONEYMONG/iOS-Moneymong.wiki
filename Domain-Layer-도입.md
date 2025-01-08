<img src="https://github.com/user-attachments/assets/8c4f41ab-994d-4d39-8544-12c2aafb5f67" width=100%>

## 목차
- [들어가며](#들어가며)
- [Domain Layer 도입](#Domain-Layer-도입)
- [문제](#문제)
  - [클라이언트에게 불필요한 인터페이스 최소화](#클라이언트에게-불필요한-인터페이스-최소화)
  - [Presentation Layer와 Data Layer 의존 관계 제거](#Presentation-Layer와-Data-Layer-의존-관계-제거)
- [마무리](#마무리)


# 들어가며

최근 머니몽 프로젝트의 구조 개편이 이루어지고 있다. 앱 배포 후 새로운 기능이 추가되고, 화면 구조가 개편되면서 프로젝트 구조적으로 아쉬운 점이 보여 이번 기회에 개선하는 방향으로 의사결정이 이뤄졌다.

이번에 개선해야 할 아쉬운 점은 클라이언트에게 사용하지 않는 인터페이스까지 제공된다는 것이다.

때문에 가장 먼저 시도한 것은 **Domain Layer 도입**이다.

# Domain Layer 도입

머니몽은 모듈화를 통해 역할에 따라 모듈이 분리되어 있지만, 설계 단계에서 [**클린 아키텍처**](https://siwon-code.tistory.com/39)를 참고하였다. 

<img src="https://github.com/user-attachments/assets/5c5e7522-dc28-42d6-b375-8f0092fcfeec" width=100%>

> 출처: https://tech.olx.com/clean-architecture-and-mvvm-on-ios-c9d167d9f5b3

개발 초기엔 `UseCase`의 필요성을 느끼지 못했다. 왜냐하면 `Repository`만으로도 모든 동작을 수행할 수 있었으며, UseCase를 추가로 구현해야하는 만큼 개발 시간이 늘어나기 때문이다. 즉, 머니몽의 `Repository`는 `Repository + UseCase`의 역할을 수행했다.

하지만, API와 기능들이 확장되면서 `Repository`의 사이즈가 커지고, 그 결과 클라이언트에게 필요하지 않은 인터페이스까지 노출되는 문제가 발생했다. 이는 객체지향 설계 관점에서 SOLID 원칙 중 **ISP(Interface Segregation Principle, 인터페이스 분리 원칙)를 위반하는 행위**이며, 불필요한 인터페이스가 제공될 경우 객체의 역할을 벗어나는 동작을 수행할 가능성이 있다.

# 문제

Domain Layer를 도입함으로써 다음과 같은 문제를 해결하려고 한다.

1. 클라이언트에게 불필요한 인터페이스 최소화
2. Presentation Layer와 Data Layer 의존 관계 제거

## 클라이언트에게 불필요한 인터페이스 최소화

### 기존 구조

<img src="https://github.com/user-attachments/assets/dd4fb884-c082-4f30-9fd5-1aad47065ce6" width=300>

기존 의존 관계는 다이어그램과 같이 클라이언트가 `Repository`에 직접 접근해 데이터를 가져오거나, 네트워크 통신을 하였다. `Repository`는 많은 인터페이스를 제공하지만, `MyPage`에서 필요한 인터페이스는 `user()`와 `logout()`뿐이다. 다른 인터페이스는 사실 불필요한 인터페이스였다.

### 개선한 구조

<img src="https://github.com/user-attachments/assets/ae07e25a-8588-45ad-bf6a-77044e76496f" width=600>

위와 같이 인터페이스를 분리하기 위해 `UseCase`를 도입하였다.

`MyPage`는 `Repository` 대신 `GetMyInfoUseCase`와, `LogoutUseCase`를 통해 동작을 처리한다. 이로 인해 `MyPage`는 더 이상 불필요한 인터페이스가 제공되지 않으며, 각 객체가 역할에 맞는 동작만 수행할 수 있도록 있다.

## Presentation Layer와 Data Layer 의존 관계 제거

Presentation Layer(머니몽에선 Feature)에 해당하는 `MyPage`는 Data Layer(머니몽에선 Core)에 해당하는 `Repository`에 접근하기 위해 Core를 `import` 해야했다. Core에는 `Repository` 외에도 `Network`, `LocalStorage` 등 클라이언트 뒤에서 동작하는 객체들이 포함되어 있다. 

![image](https://github.com/user-attachments/assets/ad6ae3b4-3f97-4e73-9c5c-c2209d652dd4)

`Feature`와 `Core` 두 모듈이 물리적으로 연결되어 있기 때문에 `Feature`는 언제든 `Core`에 있는 `Network`, `LocalStorage` 등에 접근할 수 있었다. 이와 같이 계층이 명확히 분리되지 않아 개발을 하다보면 `MyPage`에서 `Network`를 직접 접근하는 등 혼란이 발생할 수 있다.

Domain Layer를 도입해 두 모듈 **의존성을 물리적으로 분리**시킬 수 있었다.

![image](https://github.com/user-attachments/assets/f92f3641-4907-4207-9dfe-2a666c74c521)

Domain Layer에 해당하는 모듈들은 `Interface`를 가지고 있다. `Feature`는 이제 `Domain`의 `Interface`만 의존하면 되기 때문에 더 이상 `Core`를 직접적으로 의존할 필요가 없다.

# 마무리

Domain Layer를 도입하면서 2가지 문제를 해결할 수 있었다. 하지만, 장점만 있는 것은 아니었다. 동작이 많은 멤버 관리 탭의 경우, 

![스크린샷 2025-01-07 오후 9 25 09](https://github.com/user-attachments/assets/1ee81143-18ca-499f-8b31-d325ac94a598)

무려 8개의 `UseCase`를 의존해야 했다. 이처럼 한 화면에서 많은 동작을 처리하는 경우, 그만큼 많은 `UseCase`가 필요하다. 또한, 많은 `UseCase`를 의존해야하기 때문에 의존성을 관리하기 어렵다는 단점이 있었다. 때문에 앞으로 추가적으로 발생한 문제를 어떻게 해결할지 고민할 계획이다.


