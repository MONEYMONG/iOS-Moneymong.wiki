## 문제 상황

Tuist를 사용하면서 `xcodeproj` 파일을 원격에서 관리하지 않다보니 자동화를 통한 배포 시에 Signing을 처리해줘야 하는 문제가 있었다. 

기존에는 Tuist에서 제공하는 Signing 방식을 사용해 인증서 파일을 암호화하여 원격에 올리고, 원본을 메시저 등을 통해 원본을 공유하는 식으로 진행했다.

하지만, 로컬의 `master.key` 파일과 github 시크릿에 등록된 key 값이 불일치 했던 탓인지 싱크가 맞지 않는 문제가 있었고, **인증서를 업데이트 할 때 마다 원본을 팀원들과 공유해야하는 문제**가 있었다.

추가로, Widget 기능을 도입하면서 Widget의 경우 별로의 인증서로 처리해야하는 문제가 있었는데 Tuist에서 제공하는 Signing 기능으론 **Widget Target이 인증 처리가 되지 않는 문제**가 발생했다.

## 해결 방법

Tuist와 Fastlane을 함께 사용할 때 Signing을 처리할 수 있는 방법은 두 가지였다.

1. **Tuist Signing** (기존 방식)
2. **match**

사전 조사를 통해 **match**를 도입하면 앞서 언급했던 두 가지 문제를 한 번에 해결할 수 있을 것이라고 판단되었다.

### Match 도입

> [!NOTE]
> match란, 프로젝트 서명을 위한 Fastlane에서 제공하는 도구
>
> match를 사용하면 인증서를 로컬에서 관리하는 것이 아닌 원격으로 관리할 수 있고, 
> 
> 때문에 팀 전체가 하나의 인증서를 공유해 사용할 수 있다.
>
> 또한, 인증서가 만료될 경우 자동으로 갱신해주는 기능도 제공한다.

match 도입을 위한 단계는 다음과 같다.

1. [인증서를 관리할 비공개 저장소 생성](#비공개-저장소-생성)
2. [비공개 저장소에 인증서 등록](#인증서-등록)
3. [수동으로 인증서 적용](#Tuist에서-수동으로-인증서-등록)
4. [Fastlane에 match 적용](#fastlane-match-적용)
5. [SSH Key 생성](#SSH-Key-생성)

### 비공개 저장소 생성

match는 원격 저장소를 통해 인증서를 관리하는 시스템이기 때문에 가장 먼저 인증서를 보관할 비공개 저장소를 만들어야한다.

![스크린샷 2024-12-11 오후 1 11 15](https://github.com/user-attachments/assets/f0fba393-126d-4eee-9911-2d1e5217e4dd)

저장소를 만들었다면, 팀원이 저장소에 접근할 수 있도록 초대해줘야한다.

### 인증서 등록

저장소를 만들었다면, 인증서 생성 및 저장소에 해당 인증서를 등록해줘야한다.

> [!WARNING]  
> 인증서 등록 전에 이미 인증서가 존재한다면, 삭제하고 진행하는 것이 좋다.
>
> `fastlane match nuke distribution` 명령어를 통해 기존 인증서를 삭제할 수 있고, 직접 apple developer에서 삭제해도 무방하다.

```zsh
fastlane match init
```

위 명령어를 입력하면 어떤 저장소에 인증서를 저장할지 묻는 메시지가 나타나는데 git에 저장할 것이기 때문에 git을 선택 후 저장소의 url을 입력하면,

fastlane 디렉토리에 `Matchfile`이 생성된다.

```zsh
git_url("https://github.com/MONEYMONG/iOS-Moneymong-Match.git")

storage_mode("git")

type("development") # The default type, can be: appstore, adhoc, enterprise or development

app_identifier(["com.yapp.moneymong", "com.yapp.moneymong.WidgetExtension"])
username("xxx@xxx.com")

# For all available options run `fastlane match --help`
# Remove the # in the beginning of the line to enable the other options

# The docs are available on https://docs.fastlane.tools/actions/match
```

위와 같이 `Matchfile`을 편집하고, 

```zsh
fastlane match development
```

명령어를 통해 개발 인증서를 등록한다.

배포 인증서를 등록해야하는 경우 `Matchfile`에서 type을 appstore로 변경 후 

```zsh
fastlane match appstore
```

위 명령어를 입력하면 배포 인증서를 등록할 수 있다.

개발, 배포 인증서를 모두 등록했다면, 애플 디벨로퍼와 match 저장소에 인증서가 등록된 것을 확인할 수 있었다.

원격에 저장된 인증서를 로컬로 가져오려면,

```zsh
fastlane match development --readonly
fastlane match appstore --readonly
```

두 명령어를 통해 **읽기 전용**으로 다운받을 수 있다.

### Tuist에서 수동으로 인증서 등록

Tuist에서 제공하는 Signing 기능을 사용할 경우에는 `Tuist/Signing` 폴더에 인증서를 위치하면 자동으로 프로젝트 생성 시 인증을 처리해주었지만,

더 이상 해당 기능을 사용하지 않기 때문에 수동으로 등록해줘야 한다.

```swift
  targets: [
    .init(
      name: "WidgetExtension",
      // .. 중략
      settings: .settings( // 요기서 부터 중요
        base: [
          "DEVELOPMENT_TEAM[sdk=iphoneos*]": "{TEAM ID}", // 팀 ID 입력
          "CODE_SIGN_STYLE": "Manual" // 수동으로 인증서를 입력하겠다는 뜻
        ],
        configurations: [
          .debug(name: "Debug", settings: [
            "CODE_SIGN_IDENTITY": "Apple Development: XXX (XXX)",
            "PROVISIONING_PROFILE_SPECIFIER": "match Development com.yapp.moneymong.WidgetExtension"
          ]),
          .release(name: "Release", settings: [
            "CODE_SIGN_IDENTITY": "Apple Distribution: XXX (XXX)",
            "PROVISIONING_PROFILE_SPECIFIER": "match AppStore com.yapp.moneymong.WidgetExtension"
          ])
        ]
      )
    )
```

`settings`에서 `팀 ID`를 기재해야한다. `팀 ID`의 경우 `애플 디벨로퍼`에서 `계정`에 들어가면 확인할 수 있다.

`CODE_SIGN_STYLE`을 `Manual`로 설정해 수동으로 인증서를 등록하겠다고 명시한다.

`debug`, `release` 환경에 따른 인증서를 등록해주면 끝이다.

### fastlane match 적용

인증서 등록이 끝이 났으니 `Fastfile`에서 match를 적용시키면 로컬 환경에서 fastlane을 통해 배포가 가능해진다.

```ruby
  desc "Push to TestFlight"
  lane :tf do |options|

    // .. 중략

    match(
      git_url: "git@github.com:MONEYMONG/iOS-Moneymong-Match.git",
      storage_mode: "git",
      type: "appstore",
      app_identifier: "com.yapp.moneymong",
      force_for_new_devices: true,
      readonly: true,
      keychain_name: "#{KEYCHAIN_NAME}",
      keychain_password: "#{KEYCHAIN_PASSWORD}"
    )

    match(
      git_url: "git@github.com:MONEYMONG/iOS-Moneymong-Match.git",
      storage_mode: "git",
      type: "appstore",
      app_identifier: "com.yapp.moneymong.WidgetExtension",
      force_for_new_devices: true,
      readonly: true,
      keychain_name: "#{KEYCHAIN_NAME}",
      keychain_password: "#{KEYCHAIN_PASSWORD}"
    )

    // .. 중략
  end
```

match를 사용하면 배포할 때 마다 인증서를 갱신 시킬 수 있다. 머니몽의 경우 App과 Widget 두 가지의 인증서를 관리해야한다.

또한, `git_url`의 경우 원격에서 ssh를 통해 접근해야하기 때문에 https url이 아닌 ssh url을 전달하고, keychain에 대한 name과 password를 전달한다.

여기까지 완료됐다면, 로컬 환경에서 fastlane을 통해 배포가 가능해진다.

<img src="https://github.com/user-attachments/assets/81683641-3535-4935-91b4-ca028b0a5e57" width=800>


### SSH Key 생성 

최종 목적은 Github Action을 통해 원격 환경에서 자동화 배포 환경을 만드는 것이다.

그러기 위해선 원격 컴퓨터가 비공개 저장소에 접근할 수 있어야하고, 그때 필요한 것이 SSH Key 이다.

#### STEP 1

```zsh
 ssh-keygen -t rsa -b 4096 -f ~/.ssh/{임의의 파일 이름}
```
위 명령어를 통해 ssh 파일 생성

#### STEP 2

```zsh
ssh-keygen -p -m PEM -f ~/.ssh/{임의의 파일 이름}
```
위 명령어를 통해 PEM 형식으로 키값 변경

#### STEP 3

```zsh
pbcopy < {임의의 파일 이름}.pub  # 공개키를 가져와 `match` 저장소에 배포 키(Deploy key)로 업로드하기
```
공개키를 가져와 `match` 저장소에 배포 키(Deploy key)로 업로드

#### STEP 4

```zsh
pbcopy < {임의의 파일 이름}  # 개인키를 가져와 “SSH_KEY” secret 환경변수로 업로드
```
 개인키를 가져와 “SSH_KEY” secret 환경변수로 업로드

#### STEP 5

```zsh
ssh-keyscan github.com | pbcopy
```
깃허브의 공개키를 가져와 “KNOWN_HOSTS” 라는 이름으로 secret 환경변수에 추가

#### STEP 6

```yml
jobs:
  upload_testflight:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v2
      - uses: maxim-lobanov/setup-xcode@v1

        with:
          xcode-version: 15.4.0
      - uses: shimataro/ssh-key-action@v2
        with: 
          key: ${{ secrets.SSH_KEY }}
          known_hosts: ${{ secrets.KNOWN_HOSTS }}



      - name: Install Tuist
```

원격 컴퓨터가 비공개 저장소에 접근할 수 있도록 설정

여기까지 완료했다면, 배포 자동화 세팅 완료이다.

<img src="https://github.com/user-attachments/assets/a2f03114-3386-4c45-b51c-0591cb5a3f4a" width=800>

## 관련 PR

- [Tuist Signing -> Match 인증 방식 변경(527)](https://github.com/MONEYMONG/iOS-Moneymong/pull/79)

## 참고

- [match 공식문서](https://docs.fastlane.tools/actions/match/)
- [fastlane match를 통해 팀원들과 인증서 공유하기](https://green1229.tistory.com/478)
- [[CI/CD] fastlane + Github Actions을 이용한 iOS 배포 자동화 구축](https://medium.com/@kyuchul2/ci-cd-fastlane-github-actions%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-ios-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EA%B5%AC%EC%B6%95-6c777a63aa13)
