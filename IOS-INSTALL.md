# iPhone 설치: iLoader → LiveContainer + SideStore

2026-11-29 확인. [사용자가 지정한 안내](https://gall.dcinside.com/mgallery/board/view/?id=vanced&no=28269)의 설치 흐름을 따릅니다. 버튼·버전·갱신 조건은 아래 공식 문서로 다시 확인했습니다.

QuietScroll은 iOS 16 이상용 미서명 IPA입니다. App Store 설치 링크가 아니므로 파일만 내려받아 바로 실행할 수 없습니다. 무료 Apple 계정 서명은 7일마다 갱신해야 합니다. 이 방식은 최초 설정 후 PC 없이 아이폰에서 갱신하는 방법입니다. [SideStore FAQ](https://docs.sidestore.io/docs/faq)

## 처음 한 번 Windows에서 설정

1. [공식 iLoader](https://iloader.app/)와 iTunes를 설치합니다. 기존 Apple 드라이버로 기기가 인식된다면 드라이버를 다시 설치할 필요가 없습니다. [Windows 요구사항](https://docs.sidestore.io/docs/installation/prerequisites)
2. 아이폰을 USB로 연결하고 잠금을 풀어 이 PC를 신뢰합니다.
3. iLoader에서 본인이 직접 Apple 계정으로 로그인하고 기기를 선택합니다. 비밀번호·2단계 인증 코드·페어링 파일·서명 인증서는 GitHub나 QuietScroll에 올리지 않습니다.
4. **LiveContainer + SideStore**를 선택해 설치합니다. 원문은 특정 시점의 Nightly를 권하지만, 무조건 Nightly가 필수인 것은 아닙니다. 현재 공식 안내에 맞는 최신 iLoader와 공식 LiveContainer 빌드를 사용합니다. [공식 설치 절차](https://livecontainer.github.io/docs/installation/lc_sidestore)
5. 아이폰 **설정 → 일반 → VPN 및 기기 관리**에서 개발자 앱을 신뢰하고, **개인정보 보호 및 보안 → 개발자 모드**를 켭니다. iOS 버전에 따라 재시동·확인 절차가 다릅니다. [SideStore의 iOS별 절차](https://docs.sidestore.io/docs/installation/install)

기존에 Apple 계정이 잠긴 이력이 있다면 복구·보안 지연이 끝나 정상 로그인할 수 있을 때 본인이 진행합니다. SideStore 공식 FAQ에도 오래된 공용 Anisette 서버에 따른 계정 잠금 사례가 있습니다. 잠금·인증 오류가 나면 반복 로그인하지 말고 공식 문제 해결 안내를 확인합니다. iCloud에서 로그아웃하거나 기기의 계정을 바꿀 필요는 없습니다. [계정 잠금 설명](https://docs.sidestore.io/docs/faq#why-is-my-account-getting-locked-when-i-use-sidestore)

## 아이폰에서 갱신 설정

1. App Store에서 [LocalDevVPN](https://apps.apple.com/kr/app/localdevvpn/id6755608044)을 설치하고 연결합니다. 설치·갱신 때는 Wi-Fi와 이 VPN 연결이 필요합니다. PC와 같은 Wi-Fi일 필요는 없지만 모바일 데이터만으로 되는 방식으로 안내하지 않습니다. [네트워크 조건](https://docs.sidestore.io/docs/installation/prerequisites)
2. LiveContainer의 **Apps → SideStore 버튼**을 눌러 내장 SideStore를 열고 설치 때 사용한 계정으로 로그인합니다.
3. **My Apps → Refresh All**로 첫 갱신을 완료합니다.
4. LiveContainer로 돌아와 **Settings → Import Certificate from SideStore**를 선택합니다. 버튼이 **Remove Certificate**로 바뀌고 **JIT-Less Mode Diagnose**가 정상인지 확인합니다. [인증서 가져오기](https://livecontainer.github.io/docs/installation/lc_sidestore#setup-after-installing)
5. 단축어 자동 갱신을 설정할 수 있습니다. 합본판에서는 LiveContainer의 **Refresh All Apps** 동작을 사용합니다. 자동화 실행 실패나 만료일을 가끔 확인해야 하며 무기한 서명이 되는 것은 아닙니다. [공식 자동 갱신 안내](https://livecontainer.github.io/docs/installation/lc_sidestore#auto-refresh-shortcut)

페어링 파일 선택 오류가 실제로 발생하면 [공식 idevice_pair](https://github.com/jkcoxson/idevice_pair)로 이 기기의 페어링을 다시 만듭니다. 원문에는 **Remote pairing → Create → Send to an app → LiveContainer**와 내장 SideStore의 **ALTPairingFile.mobiledevicepairing** 선택 절차가 있습니다. 정상 설치에서는 오류가 나기 전에 이 단계를 반복할 필요가 없습니다. 페어링 파일은 기기 접근 정보이므로 공개하거나 다른 사람의 파일을 사용하지 않습니다.

## QuietScroll 가져오기

1. 아이폰 Safari에서 [QuietScroll 개인 서명용 IPA 받기](https://github.com/lowshot31/quietscroll-downloads/releases/latest/download/QuietScroll-iOS-unsigned.ipa)를 눌러 파일 앱에 저장합니다. 현재 파일은 iOS 0.13.1 빌드 19입니다. 네이티브 코드는 0.13.0과 같고 뒤로 가기를 고친 화면 리소스와 버전 정보만 갱신한 미서명 IPA입니다. 새 Xcode 빌드·이번 iOS 실행 검사는 GitHub 결제·사용 한도 차단으로 진행하지 못했습니다.
2. LiveContainer **Apps → +**에서 IPA를 선택하고 QuietScroll을 실행합니다. 이 가져오기 절차는 [LiveContainer 공식 사용법](https://github.com/LiveContainer/LiveContainer#installing-apps)에 따른 것이며 **QuietScroll의 실제 LiveContainer 호환 성공을 뜻하지 않습니다**.
3. 초기 화면·YouTube 재생·Music 검색과 재생·앱 재실행을 순서대로 확인합니다. 릴스 로그인과 재생도 아이폰에서 별도로 확인해야 합니다.
4. LiveContainer 안에서 실행되지 않으면 같은 IPA를 SideStore의 **My Apps → +**에서 직접 서명·설치해 비교합니다. 직접 설치는 별도 앱 슬롯을 사용합니다. [공식 호환성 문제 확인 방법](https://livecontainer.github.io/docs/faq#fast-triage)

개인 테스트의 다른 앱 데이터와 LiveContainer를 공유할 때는 주의가 필요합니다. 공식 프로젝트는 게스트 앱끼리 데이터가 완전히 격리되지 않는다고 설명합니다. [LiveContainer의 제한](https://github.com/LiveContainer/LiveContainer#limitations)

## 확인한 범위

- GitHub의 iOS 빌드·시뮬레이터 검사를 통과한 IPA를 배포합니다. LiveContainer에 가져오기·실기기 재생·실기기 갱신은 아직 미확인입니다.
- iOS 0.13.0은 네이티브 Music 대기열과 백그라운드 오디오 설정을 포함합니다. 시뮬레이터의 실제 AAC 재생·홈 이동·다음 곡 검사는 통과했습니다. 실제 YouTube 네트워크 재생은 CI의 재생 확인 요구로 보류됐으며, iPhone 화면 잠금·LiveContainer 재생은 미확인입니다.
- 설치 후 Music에서 목록 전체 재생을 선택하고, 곡 끝 약 10초 전으로 이동한 뒤 화면을 잠가 다음 곡을 확인합니다. 이후 두 곡 이상을 화면이 꺼진 채 유지해 봅니다. LiveContainer에서 문제가 나면 같은 IPA를 SideStore에 직접 설치해 비교합니다. 설치 방식만으로 검증이 완료되지는 않습니다.
- 이 문서를 추가하며 Apple 계정 인증, 인증서 변경, 기기 서명·설치를 자동으로 실행하지 않았습니다.
