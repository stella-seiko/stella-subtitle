# STELLA SUBTITLE

![STELLA SUBTITLE mascot](stella-subtitle.png)

**External subtitle overlay for Android TV and compatible Android-based projectors.**  
해외 블루레이나 외부 HDMI 영상 위에 개인 소장 SRT·SMI 자막을 표시하는 앱입니다. 영상 원본을 수정하거나 별도의 영상 플레이어를 설치하지 않습니다.

**현재 버전 v0.8 (베타)** · [APK 다운로드](https://github.com/stella-seiko/stella-subtitle/releases/tag/v0.8) · [한국어 전체 설치 및 사용 설명서](INSTALL-C3U-KO.md)

## 이 앱이 필요한 이유

해외판 디스크에는 한국어 자막이 없는 경우가 있습니다. STELLA SUBTITLE은 프로젝터 위에 별도의 자막을 얹고, 같은 집 Wi-Fi의 아이폰 또는 컴퓨터에서 자막을 제어합니다. 영상은 원래 플레이어에서 그대로 재생합니다.

HDMI 영상과 자막의 시계는 서로 독립적이므로, 정확하게 만들어진 자막도 두 리모컨의 재생 버튼을 서로 다른 순간에 누르면 시작부터 어긋날 수 있습니다. v0.8의 **5초 필름 카운트다운**은 두 동작을 같은 기준 시각에 맞추도록 돕습니다.

## 주요 기능 / Features

- SRT/SMI (UTF-8, UTF-16 BOM, CP949 fallback).
- HDMI 위의 자막 오버레이 및 내장 사용설명서 자막.
- 재생·일시정지·경과 시간 이동·이전/다음 대사.
- 5초 필름 리더 (5 → 4 → 3 → 2 → 1 → PLAY) 및 재생 지연 조절, 0.0–3.0초.
- ±0.1초, ±1초, 웹 리모컨의 ±10초 수동 싱크 보정.
- 자막 크기, 하단 위치, 테두리 두께, 색상, 서체 조절.
- TV 리모컨 방향키로 이동할 때 선택된 버튼의 황금색 빛·테두리·확대 효과.
- 8자리 PIN으로 보호되는 로컬 웹 리모컨. 아이폰에 별도 앱 설치 불필요.
- 표시 권한 상태 및 VIDAA 권한 복구 화면 안내.
- No video/audio capture, microphone, camera, external AI service, telemetry, or DRM modification.

## 지원 환경 / Compatibility

- Android 8.0(API 26) 이상, target Android 14(API 34).
- 실제 확인: 중국 내수용 Vidda C3 Ultra의 Android 환경 및 Sony UBP-X800M2 블루레이 HDMI 입력. 카운트다운은 실기기에서 테스트되었으며 v0.8의 TV 선택 강조는 사용자가 확인했습니다.
- 글로벌 VIDAA OS 기기와 다른 Android TV/펌웨어의 설치·표시 호환은 보장하지 않습니다.
- **외부 영상의 재생 시간이나 상태를 자동으로 읽거나 제어하지 않습니다.** 특정 플레이어 전용 자동 연동은 포함하지 않습니다.
- 카운트다운은 동시 시작을 돕는 시각 신호이며, 무조건 완벽한 싱크를 보장하지 않습니다. 재생 중 일시정지·탐색·챕터 이동 또는 자막 판본 차이는 수동 보정이 필요합니다.

## 처음 사용하기

1. [v0.8 Release](https://github.com/stella-seiko/stella-subtitle/releases/tag/v0.8)의 Assets에서 `StellaSubtitle-0.8.apk`를 설치합니다. 소스 ZIP은 개발용으로, 설치에 필요하지 않습니다.
2. 앱을 열고 표시 권한을 허용합니다. 중국 내수용 C3U의 USB 설치 및 권한 복구는 [전체 한국어 매뉴얼](INSTALL-C3U-KO.md)을 따릅니다.
3. STELLA에서 **아이폰 리모컨 시작**을 선택합니다. 같은 집 Wi-Fi에 연결된 Safari 또는 컴퓨터 브라우저에서 화면의 주소와 8자리 PIN을 입력합니다.
4. SRT/SMI를 불러오고, 프로젝터를 HDMI 입력으로 바꿉니다. 영상과 자막을 같은 초기 위치에서 일시정지합니다.
5. 웹 리모컨에서 **5초 카운트다운 시작**을 누릅니다. 화면 중앙에 숫자가 나타나고 **PLAY**가 보이는 순간 외부 플레이어의 재생 버튼을 누릅니다. 자막은 설정된 재생 지연(기본 0.3초) 후 시작합니다.
6. 자막이 먼저 나오면 재생 지연을 늘리고, 늦으면 줄여 다음 시작에 적용합니다. 현재 재생 중인 자막의 오차는 싱크 ±버튼으로 수정합니다.
7. 감상이 끝나면 표시 및 원격 연결을 종료합니다. ADB 디버깅은 일반 재생에 필요하지 않습니다.

## 표시 권한 복구

C3 Ultra의 일부 펌웨어에서는 전원 복귀 또는 앱 업데이트 후 표시 권한이 풀릴 수 있습니다. STELLA의 **표시 권한 복구**를 눌러 제조사 VIDAA 권한 관리 화면에서 STELLA SUBTITLE을 선택한 뒤 `其他应用的用户界面` (다른 앱 위에 표시)만 허용하고 돌아오세요. 일반 Android에서는 표준 설정 화면을 사용합니다.

앱은 스스로 권한을 부여하지 않습니다. 이 화면이 없는 경우에만 [매뉴얼의 ADB 복구 방법](INSTALL-C3U-KO.md#5-adb로-설치하거나-표시-권한-복구하기)을 참고하세요.

## Network and data / 보안 및 데이터

- The optional remote binds a private IPv4 address on TCP 8787 when requested, uses a random eight-digit session PIN and limits repeated failed attempts.
- **Local HTTP is not encrypted.** Use only a trusted home LAN. Do not forward port 8787 to the Internet or use public Wi-Fi. Other parties on the same network may observe traffic.
- Uploaded subtitles and preferences stay in the projector's private app storage. No external service is used. Loading another subtitle replaces the active private copy, not the original source file. Keep your original files.
- End the overlay and remote session after use. Disable ADB debugging after installation or repair. Do not root the device or disable system security.

## Build and test

Download the [complete source archive](StellaSubtitle-0.8-source.zip) or the release asset. Independent original Java implementation (no Gradle or external runtime library). Android SDK platform 34/ext12, build tools 34.0.0, Java 21 and Eclipse ECJ 3.38.0. Use a developer-owned signing keystore; never commit private signing files.

Set absolute paths `ANDROID_JAR`, `BUILD_TOOLS`, `ECJ_JAR`, `SIGNING_KEYSTORE`, `SIGNING_PASSWORD_FILE`, then run `bash build.sh`. Tests: `EngineTest.java`, `CountdownTest.java`, `GuideTest.java`, `node tests/remote-test.cjs`.

## Acknowledgements

- [PremiereSubtitle](https://github.com/bgn-tae/PremiereSubtitle): external subtitle display feature reference.
- [HyperTizen](https://github.com/iceteaSA/HyperTizen): local web remote idea reference.
- This Android implementation was independently written; no implementation code from these projects is bundled. The mascot incorporates outlined DejaVu Sans lettering; see `DejaVu-font-notice.txt`.
- All brand names identify hardware only. This project is not endorsed by or affiliated with the manufacturers.

## License / 라이선스

[PolyForm Noncommercial License 1.0.0](LICENSE). 개인 및 허용되는 비상업적 이용·수정·배포만 가능합니다. 상업적 사용은 허가되지 않습니다. This is a source-available project, not an OSI-approved open-source license. See [NOTICE](NOTICE).
