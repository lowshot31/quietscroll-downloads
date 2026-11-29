# QuietScroll

YouTube 일반 영상, 쇼츠, Instagram 릴스를 앱 안에서 볼 수 있습니다. 쇼츠·릴스는 하단 중앙의 **자동 스크롤**을 켜면 영상이 끝날 때 다음 영상으로 넘어갑니다.

[다운로드 및 설치](#다운로드-및-설치) · [화면으로 보는 전체 기능](FEATURES.md) · [일반 영상 광고 테스트 결과](FEATURES.md#일반-영상-광고-확인-결과)

[![QuietScroll 0.8.1 실제 화면. 자동 스크롤을 켠 쇼츠와 일반 유튜브 영상](images/watch.jpg)](FEATURES.md)

**유튜브 광고 차단**은 기본으로 켜져 있습니다. 배너와 쇼츠 피드의 광고 카드를 걸러내고, 일반 영상에서는 플레이어에 전달되는 광고 배치 정보를 제거합니다. Android에서는 차단을 껐을 때 재생된 15.86초짜리 중간 광고가 차단을 켰을 때 사라진 사례를 확인했습니다. **⋯ → 유튜브 광고 차단**에서 설정을 바꿀 수 있습니다. 영상 자체에 포함된 협찬은 재생됩니다.

## 개인정보와 앱 권한

**QuietScroll에는 회원가입과 자체 분석·광고 SDK가 없습니다.** 자동 스크롤은 기기에서 현재 영상의 재생 위치와 종료 상태를 확인해 동작합니다.

- **시청 기록과 설정** — 이어보기를 위해 서비스별 마지막 영상 주소와 재생 위치를 앱 저장 공간에 저장합니다. 배속, 자동 넘김 설정, 테마도 기기에 저장합니다. QuietScroll 개발자에게 이 정보를 전송하는 코드는 없습니다.
- **로그인과 쿠키** — 로그인 정보는 앱 안에 열린 Google·Instagram 등 해당 서비스의 로그인 화면에 입력합니다. QuietScroll은 비밀번호나 쿠키를 개발자에게 전송하지 않습니다. 사이트는 재생 요청을 받고 쿠키를 사용할 수 있으며, 사이트에서 처리하는 로그인·시청 활동에는 해당 서비스의 개인정보처리방침이 적용됩니다.
- **기기 접근과 원격 제어** — 배포한 Android APK가 선언한 권한은 인터넷 연결(`INTERNET`) 하나입니다. 자동 스크롤에 접근성 서비스 권한을 요구하지 않습니다. iOS 설치 파일에도 연락처·사진·마이크·카메라 접근 권한 요청 항목이 없습니다. 재생 제어 코드는 설치 파일에 포함되어 있으며, 검토한 앱 코드에서 개발자가 외부 명령으로 사용자 기기를 조작하는 기능은 확인되지 않았습니다.

**확인 범위**는 0.8.1 앱 소스와 공개 APK·IPA의 권한 및 구성입니다. 배포한 파일과 같은지 직접 확인하려면 [0.8.1 릴리즈의 ‘파일 확인’](https://github.com/lowshot31/quietscroll-downloads/releases/tag/v0.8.1)에서 SHA-256 값을 대조하세요. Android 배포 인증서 지문도 함께 공개합니다.

## 다운로드 및 설치

| 기기 | 최신 버전 받기 | 설치 방법 |
|---|---|---|
| Android 8.0 이상 | [Android APK 다운로드](https://github.com/lowshot31/quietscroll-downloads/releases/latest/download/QuietScroll-Android.apk) | Android에서 APK를 열고 설치합니다. 설치 권한을 요청하면 파일을 열 때 사용한 앱에 ‘이 출처 허용’을 선택하세요. |
| iPhone · iOS 16 이상 | [개인 서명용 IPA 다운로드](https://github.com/lowshot31/quietscroll-downloads/releases/latest/download/QuietScroll-iOS-unsigned.ipa) | iPhone의 ‘파일’에 저장한 뒤 AltStore Classic의 **My Apps → +**에서 IPA를 선택해 개인 서명하고 설치합니다. |

Android에서 이후 버전은 기존 공개판 위에 설치할 수 있습니다. 개인 테스트용 디버그 APK를 이미 설치한 경우에는 서명이 달라 공개판으로 덮어쓸 수 없습니다. 테스트 앱을 삭제하면 그 앱의 설정과 로컬 데이터도 지워집니다.

iPhone에서 무료 Apple 계정으로 설치한 앱은 7일마다 갱신이 필요합니다. iPhone과 AltServer가 실행 중인 PC가 같은 Wi-Fi에 연결되어 있으면 AltStore Classic이 자동 갱신을 시도합니다. [AltStore Classic Windows 설치 안내](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) · [갱신 방법](https://faq.altstore.io/altstore-classic/altserver)

[버전별 설치 파일과 변경 사항](https://github.com/lowshot31/quietscroll-downloads/releases)
