# QuietScroll

YouTube 일반 영상·쇼츠와 Instagram 릴스를 앱 안에서 보고, 영상이 끝나면 자동으로 넘길 수 있습니다. **0.9.2는 음악 재생 화면을 이미지와 동영상으로 전환할 수 있습니다.** YouTube·Spotify·Apple Music 플레이리스트 공유 링크 가져오기도 지원합니다. 앱 자체 광고·회원가입·구독은 없습니다.

[다운로드 및 설치](#다운로드-및-설치) · [화면으로 보는 기능과 사용법](FEATURES.md) · [광고 차단 확인 결과](FEATURES.md#일반-영상-광고-확인-결과)

[![Windows용 QuietScroll Music 실제 화면](images/music-windows.jpg)](FEATURES.md#music으로-음악-듣기)

## Music

모바일 상단 **Music**을 누르거나 Windows 앱을 실행하세요. 한국·미국·일본·영국·독일·프랑스·캐나다·호주 차트, 곡·아티스트 검색, 보관함, 셔플·반복·취침 예약을 사용할 수 있습니다. 곡 목록을 붙여넣으면 재생할 때 YouTube에서 같은 곡을 찾습니다. 연결된 버전이 마음에 들지 않으면 **재생 버전**에서 바꾸고 기억할 수 있습니다.

![Android와 iPhone의 Music 실제 화면](images/music-mobile.jpg)

차트는 Apple의 공개 지역별 Top 50, 검색은 iTunes 곡 정보와 YouTube 결과를 사용합니다. 공개 플레이리스트의 공유 링크를 붙여넣으면 이름·순서를 유지해 별도 목록에 저장합니다. 계정 연결과 비공개 목록 가져오기는 지원하지 않습니다. 보관함·대기열·설정은 각 기기에 저장되며 기기 간 동기화는 없습니다.

음악은 YouTube 웹 플레이어로 재생하고 추가 인코딩을 하지 않습니다. 모바일 화면 잠금·백그라운드 음악 재생과 오프라인 음원 저장은 이번 버전에서 지원하지 않습니다. iPhone 실기기의 재생은 아직 확인하지 못했으며 iOS 빌드·시뮬레이터 화면과 네이티브 검사를 통과한 상태입니다.

음악 재생 화면은 **이미지**가 기본입니다. 앨범 표지나 유튜브 썸네일 위의 **이미지 / 동영상**으로 표시를 바꾸세요. 선택은 기기에 저장하며 곡·재생 위치·소리·일시정지 상태를 유지합니다. 앨범 표지가 없는 곡은 선택된 YouTube 영상의 썸네일을 사용합니다.

이번 기능은 화면 표시 전환입니다. 이미지 모드에서도 소리는 YouTube 웹 플레이어에서 재생되므로 영상 데이터가 사용될 수 있습니다. 오디오 전용 스트림이나 데이터 절약 모드로 안내하지 않습니다.

[이미지·동영상 전환 실제 화면](FEATURES.md#이미지와-동영상-바꾸기)

### 공유 링크로 플레이리스트 가져오기

**Music → 상단 + → 공유 링크 붙여넣기 → 목록 불러오기 → 미리보기 → 저장** 순서입니다. 로그인이나 API 키 입력은 필요하지 않습니다. 저장한 목록은 **보관함 → 플레이리스트**에서 다시 열 수 있고 이름 변경·전체 재생·다시 가져오기·기기에서 삭제를 지원합니다. 원본 플랫폼의 목록은 변경하지 않습니다.

| 공유 링크 | 가져오는 범위 |
|---|---|
| YouTube·YouTube Music | 공개·일부 공개 고정 플레이리스트. 긴 목록은 다음 페이지도 읽습니다. 자동 생성 믹스·비공개 목록은 제외합니다. |
| Spotify | 공개 페이지에 표시된 곡명·가수 목록. open.spotify.com/playlist/로 시작하는 전체 주소를 사용하세요. 전체 곡 수를 제공하지 않아 일부 누락 가능성을 미리보기에 표시합니다. |
| Apple Music | 공개 웹 페이지에 제공된 곡 목록. 표시된 전체 곡 수와 읽은 곡 수가 다르면 미리보기에 안내합니다. |

한 목록은 최대 500곡, 기기별 최대 20개 목록을 저장합니다. 읽기 실패나 저장 상한으로 일부만 가져오면 저장 전에 표시합니다. Spotify·Apple Music 곡은 재생할 때 YouTube에서 같은 곡을 찾습니다. 서비스 웹 페이지 구조·지역·공개 상태에 따라 가져오기가 실패할 수 있습니다.

[공유 링크 가져오기 실제 화면과 사용법](FEATURES.md#공유-링크로-플레이리스트-가져오기)

## 유튜브 광고 차단과 자동 스크롤

**유튜브 광고 차단은 기본으로 켜져 있습니다.** 홈의 Sponsored 카드, 배너와 쇼츠 피드 광고를 걸러내며 일반 영상의 광고 배치 정보도 제거합니다. 0.9.0에서 누락됐던 홈 광고 카드 규칙을 추가했습니다. 실제 응답의 광고 카드가 숨겨지고 일반 카드가 유지되는 것을 Android에서 확인했습니다.

Android 일반 영상에서는 차단을 껐을 때 재생된 15.86초짜리 중간 광고가 차단을 켰을 때 사라진 사례를 확인했습니다. 시작 전 광고는 실제 광고가 나오는 조건을 확보하지 못해 미확인입니다. 모든 영상·계정에서 광고 제거를 보장하지 않으며 영상 안에 포함된 협찬은 재생됩니다. **⋯ → 유튜브 광고 차단**에서 설정을 바꿀 수 있습니다.

상단 **Shorts** 또는 **Reels**에서 영상을 연 뒤 하단 중앙의 **자동 스크롤**을 켜세요. 끝을 감지하면 다음 영상으로 넘어갑니다. 배속, 위치 이동, 넘김 여유, 반복, 시간·영상 개수 종료, 다크·라이트와 강조색도 설정할 수 있습니다.

[![자동 스크롤을 켠 쇼츠와 일반 유튜브 영상](images/watch.jpg)](FEATURES.md)

## 개인정보와 앱 권한

QuietScroll에는 자체 분석·광고 SDK나 사용자 데이터를 수집하는 개발자 서버가 없습니다.

- 이어보기 주소·재생 위치·설정, 음악 보관함·가져온 플레이리스트·대기열·곡 연결 버전·차트 캐시는 기기에 저장합니다. Windows도 앱 데이터 폴더에 보관합니다. 이 정보를 개발자에게 전송하는 코드는 없습니다.
- 음악 검색어와 차트 요청은 Apple·YouTube에 전달되고, 공유한 플레이리스트 주소의 목록을 읽기 위해 YouTube·Spotify·Apple Music 공개 페이지에 요청합니다. 앨범 이미지는 해당 이미지 서버에서 받습니다. YouTube·Instagram 웹 재생과 쿠키에는 해당 서비스의 개인정보처리방침이 적용됩니다.
- 로그인은 해당 서비스의 화면에서 처리합니다. QuietScroll이 비밀번호나 쿠키를 개발자에게 전송하는 코드는 없습니다. Windows 음악 앱의 계정 로그인은 지원 범위에 포함하지 않습니다.
- Android APK가 선언한 권한은 인터넷 연결 `INTERNET` 하나입니다. 접근성 서비스 권한을 요구하지 않습니다. IPA에도 연락처·사진·마이크·카메라 권한 요청 항목이 없습니다. 재생 제어 코드는 설치 파일에 포함돼 있습니다.

확인 범위는 0.9.2 소스와 공개 파일의 권한·구성입니다. 독립적인 외부 보안 감사나 모든 제삼자 웹 코드의 검증을 뜻하지 않습니다. [0.9.2 릴리즈](https://github.com/lowshot31/quietscroll-downloads/releases/tag/v0.9.2)에 파일별 SHA-256과 Android 인증서 지문을 공개합니다. 소스는 개발자 개인 비공개 저장소에서 관리하며 이 저장소에는 설치 파일·설명·화면만 공개합니다.

## 다운로드 및 설치

| 기기 | 최신 버전 받기 | 설치 방법 |
|---|---|---|
| Windows 10/11 · x64 | [Music EXE 다운로드](https://github.com/lowshot31/quietscroll-downloads/releases/latest/download/QuietScroll-Music-Windows.exe) | 포터블 파일을 실행합니다. 별도 설치 프로그램이 없는 음악 전용 앱입니다. 코드 서명 인증서는 없습니다. |
| Android 8.0 이상 | [Android APK 다운로드](https://github.com/lowshot31/quietscroll-downloads/releases/latest/download/QuietScroll-Android.apk) | APK를 열고 설치합니다. 설치 권한을 요청하면 파일을 열 때 사용한 앱에 ‘이 출처 허용’을 선택하세요. |
| iPhone · iOS 16 이상 | [개인 서명용 IPA 다운로드](https://github.com/lowshot31/quietscroll-downloads/releases/latest/download/QuietScroll-iOS-unsigned.ipa) | AltStore Classic의 **My Apps → +**에서 IPA를 골라 본인 계정으로 개인 서명하고 설치합니다. 미서명 파일을 바로 실행할 수는 없습니다. |

Windows는 음악 기능을 제공합니다. YouTube 일반 영상·쇼츠·릴스용 QuietScroll은 Android·iPhone 앱에 포함돼 있습니다. macOS·Linux용 실행 파일은 제공하지 않습니다.

Android 공개판은 같은 서명으로 기존 공개판 위에 업데이트할 수 있습니다. 개인 테스트용 디버그 APK는 서명이 달라 덮어쓸 수 없습니다. 앱을 삭제하면 그 앱의 로컬 데이터도 지워집니다.

iPhone에서 무료 Apple 계정으로 설치하면 7일마다 갱신해야 합니다. AltServer가 실행 중인 PC와 iPhone이 같은 Wi-Fi에 연결돼 있으면 AltStore Classic이 자동 갱신을 시도합니다. [AltStore Classic Windows 설치 안내](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) · [갱신 방법](https://faq.altstore.io/altstore-classic/altserver)

[버전별 설치 파일과 변경 사항](https://github.com/lowshot31/quietscroll-downloads/releases)
