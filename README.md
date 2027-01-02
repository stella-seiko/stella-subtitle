# STELLA SUBTITLE

![STELLA SUBTITLE mascot](stella-subtitle.png)

**External subtitle overlay for Android TV and compatible Android-based projectors.**  
Play your own SRT or SMI subtitle file over an HDMI source without modifying the video.

Android TV/프로젝터의 HDMI 입력 위에 별도 자막을 표시하는 앱입니다. 해외 블루레이나 외부 플레이어의 원본 영상은 그대로 두고, 아이폰 또는 컴퓨터의 로컬 웹 리모컨으로 자막만 조절할 수 있습니다.

**처음 설치하시는 분:** [Vidda C3 Ultra 초보자 설치 안내 (한국어)](INSTALL-C3U-KO.md)

## Features / 주요 기능

- SRT/SMI subtitles (UTF-8, UTF-16 BOM and CP949 fallback).
- Manual playback, seek, previous/next cue, and sync adjustments in 0.1-second increments.
- Size, vertical position, outline, font family, and color.
- PIN-protected local-network browser remote; no companion iPhone installation required.
- Built-in Korean tutorial available as a help page or timed SRT.
- No camera, microphone, audio/video capture, external AI service, or DRM modification.

## Supported devices / 지원 환경

- Android 8.0 (API 26) or later; target Android 14 (API 34).
- Tested on a China-market Vidda C3 Ultra Android-based projector with an external HDMI/Blu-ray source. Compatibility with other firmware, Android TV devices, and protected HDMI surfaces is **not guaranteed**.
- The app requires Android's display-over-other-apps permission. Some TV firmware does not offer the corresponding permission screen. Do not root a device or disable system security to force installation.
- Prototype v0.5: manual sync only. The app cannot read a physical Blu-ray player's playback time, and it does not control the external player.

## Install / 설치

1. Get the signed APK from the [v0.5 release](https://github.com/stella-seiko/stella-subtitle/releases/tag/v0.5).
2. Install it on a compatible Android-based projector/TV and grant only STELLA SUBTITLE its overlay permission using the device's supported settings.
3. Start subtitle display or the iPhone remote from the TV app.
4. On the same trusted home LAN, open the address shown by STELLA in a browser and enter its eight-digit session PIN. Choose your subtitle file.
5. Switch to HDMI. Set the subtitle clock to the player's displayed elapsed time, then resume the video and subtitle together. Adjust sync if needed; pause/seek the subtitle clock whenever you pause/seek the external player.
6. End the overlay/remote session after use.

### C3 Ultra 표시 권한 복구 (컴퓨터 없이)

전원을 껐다 켜면 표시 권한이 해제될 수 있습니다. 앱에서 **표시 권한 복구** → VIDAA 권한 관리 화면 왼쪽 **STELLA SUBTITLE** 선택 → 오른쪽 첫 스위치 **其他应用的用户界面** (This app can appear on top of other apps) 켜기 → 뒤로 돌아와 **✓ 표시 권한 허용됨** 확인 → 자막 표시 시작. 동일 기기에서 이 경로가 실제 권한을 복구하는 것을 확인했습니다. 제조사 앱을 비활성화하거나 매번 맥을 연결할 필요는 없습니다. 다른 펌웨어처럼 화면이 없는 경우에만 ADB를 사용하세요. 전원 복귀 후 권한 유지 자체는 아직 해결되지 않았습니다.

### 한국어 사용법
프로젝터에서 **아이폰 리모컨 시작** → 같은 Wi-Fi에 있는 브라우저에서 주소와 PIN 입력 → 자막 파일 불러오기 → HDMI 입력 선택 → 영상과 자막을 동일한 경과 시간에서 재생. 자막이 늦으면 +, 빠르면 −로 보정합니다. 자세한 설명은 앱의 ? 버튼에서 확인할 수 있습니다.

## Overlay permission recovery / 표시 권한 복구

Version 0.5 checks Android’s actual overlay permission when the app is opened and resumed, labels its current status, opens the manufacturer’s VIDAA permission manager if standard settings are unavailable, and otherwise provides recovery guidance. On C3 Ultra choose STELLA SUBTITLE and enable the first switch (其他应用的用户界面, “This app can appear on top of other apps”). This is a user-confirmed system setting, not an automatic privilege grant. It does not grant itself permissions. On China-market C3 Ultra firmware, the permission can be revoked after standby/wake; we reproduced this on the test C3 Ultra, even after enabling the overlay in VIDAA’s own settings. Version 0.5 restored the actual overlay permission through the app-linked VIDAA screen without an ADB permission command. A permanent fix for the firmware’s revocation is not established. If the device exposes no supported settings screen, a trusted ADB session can grant only the app's overlay permission: `adb shell cmd appops set org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW allow`. Reopen the app and recheck. Disable debugging after recovery. Do not disable system security or unrelated packages.

## Network and data / 네트워크 및 데이터

- The optional remote starts only when the user requests it. It binds a private IPv4 address on TCP 8787 and uses a random eight-digit session PIN with per-client failed-attempt throttling.
- **Local HTTP is not encrypted.** Use only on a trusted private LAN; do not expose this server via port forwarding, public Wi-Fi, VPNs with untrusted peers, or Internet reverse proxies. Other parties on the same network may be able to observe traffic.
- The selected subtitle file and its preferences are stored in the app's private storage. No files or telemetry are uploaded to an external service. A local browser upload transfers the subtitle to the TV.
- Selecting the built-in tutorial replaces the active private subtitle slot, not its original external source file.
- USB/network ADB debugging is not required for ordinary playback and should be disabled after development.

## Build and test

Download and extract [the complete source archive](StellaSubtitle-0.5-source.zip) first. Original Java implementation (no Gradle or external runtime library). Android SDK platform 34/ext12, build tools 34.0.0, Java 21 and Eclipse ECJ 3.38.0. Use a developer-owned signing keystore; never commit a private key.

Set absolute paths `ANDROID_JAR`, `BUILD_TOOLS`, `ECJ_JAR`, `SIGNING_KEYSTORE` and `SIGNING_PASSWORD_FILE`, then run `bash build.sh`. See the script for the precise build steps.

Unit tests: `tests/EngineTest.java`, `tests/GuideTest.java`; browser control simulation: `node tests/remote-test.cjs`.

## Acknowledgements
PremiereSubtitle (https://github.com/bgn-tae/PremiereSubtitle) was a feature reference for external subtitle display; this Android implementation is independently written. The mascot incorporates outlined DejaVu Sans lettering; its font notice is provided in `DejaVu-font-notice.txt`. Third-party brands are mentioned only to identify test hardware; this project is not endorsed by or affiliated with them.

[HyperTizen](https://github.com/iceteaSA/HyperTizen) was also a reference for the idea of a local web remote. No third-party implementation code from these projects is bundled.

## License / 라이선스

[PolyForm Noncommercial License 1.0.0](LICENSE). Source is available for permitted noncommercial use, modification, and distribution under the license; commercial use is not licensed. This is a source-available project, not an OSI-approved open-source license. Required notices are in [NOTICE](NOTICE).
