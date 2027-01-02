# STELLA SUBTITLE — Vidda C3 Ultra 처음 설치하기

이 안내는 중국 내수용 Vidda C3 Ultra의 Android 환경을 기준으로 작성했습니다. 테스트한 기기에서는 HDMI 영상 위 자막 표시가 작동했습니다. 글로벌 VIDAA OS 기기나 다른 펌웨어에서는 메뉴와 권한 동작이 다를 수 있습니다. 루팅, OS 교체, 초기화, 기본 런처 삭제는 필요하지 않습니다.

## 1. 준비물 및 다운로드

- 컴퓨터(Mac 또는 Windows), USB 메모리, USB 마우스
- 컴퓨터와 C3 Ultra를 연결할 같은 집 Wi-Fi 또는 유선 네트워크
- STELLA SUBTITLE APK: [GitHub Releases](https://github.com/stella-seiko/stella-subtitle/releases)에서 Assets의 `StellaSubtitle-0.5.apk` 다운로드.
- QuickShortcutMaker 2.4.0: [APKMirror — 개발자 sika524](https://www.apkmirror.com/apk/sika524/quickshortcutmaker/quickshortcutmaker-2-4-0-release/quickshortcutmaker-2-4-0-android-apk-download/)에서 Download APK 선택. 공식 스토어가 아닌 보관 사이트이며 오래된 앱입니다. 개발자와 패키지(com.sika524.android.quickshortcut), 서명·파일 해시를 확인하고, 광고나 개조 버전은 받지 마세요. 기기가 설치를 차단하면 보안 보호를 우회하지 마세요.
- ADB: [Google 공식 Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)에서 Mac 또는 Windows용 ZIP을 내려받으세요. Android Studio 전체를 설치할 필요는 없습니다.

## 2. USB로 앱 설치

1. USB 메모리에 두 APK 파일(QuickShortcutMaker와 STELLA SUBTITLE)을 복사합니다. ZIP 파일은 압축을 푼 뒤 APK만 복사합니다. USB를 C3 Ultra에 꽂습니다.
2. C3 Ultra 기본 홈 화면에서 보라색 재생(▶) 아이콘의 Media Player 앱을 열고 USB 저장장치 안의 APK를 선택합니다. 설치 안내를 확인합니다.
3. APK가 보이지 않거나 설치할 수 없다면, 중국 내수용 C3 Ultra의 `Settings → General → Retail Mode`를 켜고 다시 시도합니다. 이 메뉴는 사용자 커뮤니티에서 확인한 경로이고 펌웨어에 따라 다를 수 있습니다. 이미 설치가 가능하면 켜지 않아도 됩니다.
4. 우선 STELLA SUBTITLE을 설치하고 실행합니다. 앱의 표시 권한 안내에서 '다른 앱 위에 표시' 권한을 정상적으로 허용할 수 있다면, 아래 ADB 단계는 생략해도 됩니다.

## 3. QuickShortcutMaker로 개발자 옵션 열기

테스트한 중국 내수용 C3 Ultra에는 Android 표준 권한 화면은 없지만 제조사 VIDAA 권한 관리 화면이 있습니다. v0.5의 표시 권한 복구 버튼에서 이 화면을 열고 왼쪽 STELLA SUBTITLE을 선택한 뒤 오른쪽 첫 스위치(其他应用的用户界面 / This app can appear on top of other apps)만 켜세요. 뒤로 돌아와 권한 상태를 재확인합니다. 이 화면이 없는 펌웨어에서만 아래 ADB 복구 단계를 사용하세요. 일부 C3U에서는 전원 복귀 후 권한이 초기화될 수 있으므로 앱의 실제 권한 상태를 확인하세요. 실제 테스트에서 전원 복귀 후 권한 해제가 재현됐지만, v0.5의 제조사 화면 연결을 통해 컴퓨터 없이 권한을 다시 허용한 것을 확인했습니다. 평소에는 앱에서 표시 권한 복구 버튼을 이용하세요.

1. USB 마우스를 프로젝터에 연결합니다. 리모컨만으로는 설정 화면이 열리지 않을 수 있습니다.
2. 설치한 QuickShortcutMaker를 실행하고 Activities 탭을 선택합니다.
3. 목록에서 **System Settings** 또는 **SystemSettings**를 찾고 펼칩니다.
4. **Developer Option Activity**(DeveloperOptionsActivity와 유사한 이름)를 선택합니다.
5. **Try**를 마우스로 누르면 Android 개발자 옵션 화면이 열립니다.
6. Debugging 항목의 **USB debugging**을 ON으로 설정합니다. 그 외 개발자 설정은 변경하지 않습니다.
7. C3 Ultra 네트워크 설정에서 현재 IP 주소를 확인합니다. 아래에서는 예시로 `192.168.0.23`을 사용하므로 반드시 자신의 기기 IP로 바꿉니다.

개발자 옵션 항목이 없거나 USB 디버깅이 열리지 않으면 무리하게 진행하지 말고 모델 및 펌웨어 정보를 확인하세요.

## 4. 컴퓨터에서 ADB 실행

다운로드한 Platform-Tools ZIP을 압축 해제하면 `platform-tools` 폴더가 생깁니다. ADB는 별도의 프로그램 설치 과정 없이 이 폴더 안에서 실행됩니다.

**Mac:** 응용 프로그램 → 유틸리티 → 터미널을 실행합니다. `cd `를 입력한 뒤 Finder에서 압축을 푼 `platform-tools` 폴더를 터미널로 끌어 넣고 Enter를 누릅니다. 다음 명령을 차례로 입력합니다.

```sh
./adb version
./adb connect 192.168.0.23:5555
./adb devices
```

**Windows:** 파일 탐색기에서 압축을 푼 `platform-tools` 폴더로 이동하고, 주소 표시줄에 `powershell`을 입력한 뒤 Enter를 누릅니다. 아래 명령을 차례로 입력합니다.

```powershell
.\adb.exe version
.\adb.exe connect 192.168.0.23:5555
.\adb.exe devices
```

프로젝터에 `Allow USB debugging?` 창이 뜨면 자신이 연결한 컴퓨터인지 확인하고 Allow를 선택하세요. `devices` 목록에 자신의 IP:5555와 `device`가 표시되면 연결된 상태입니다. `unauthorized`라면 C3 Ultra 화면의 승인 창을 확인합니다. 연결 실패 시 IP, 같은 공유기 연결 여부, USB 디버깅 상태를 다시 확인하세요. 펌웨어에 따라 네트워크 ADB 방식이 다를 수 있습니다.

## 5. STELLA SUBTITLE의 자막 표시 권한 부여 (ADB 대체 방법)

이미 USB로 STELLA SUBTITLE을 설치했다면 다음 권한 부여 명령만 실행하면 됩니다.

Mac:

```sh
./adb -s 192.168.0.23:5555 shell cmd appops set --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW allow
./adb -s 192.168.0.23:5555 shell cmd appops get --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW
```

Windows PowerShell:

```powershell
.\adb.exe -s 192.168.0.23:5555 shell cmd appops set --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW allow
.\adb.exe -s 192.168.0.23:5555 shell cmd appops get --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW
```

출력에 `SYSTEM_ALERT_WINDOW: allow`가 표시되면 오버레이 권한이 부여된 것입니다. 이 명령은 STELLA SUBTITLE 한 앱에만 권한을 주며 다른 앱이나 시스템 설정은 변경하지 않습니다.

앱을 USB로 설치하지 못했는데 ADB가 연결된 상태라면 APK를 `platform-tools` 폴더에 복사하고, Mac은 `./adb -s 192.168.0.23:5555 install -r StellaSubtitle-0.5.apk`, Windows는 `.\adb.exe -s 192.168.0.23:5555 install -r StellaSubtitle-0.5.apk`를 실행한 뒤 위 권한 명령을 실행합니다. 앱은 일반 앱 목록에서 열 수 있습니다. 앱 목록에 보이지 않는 경우 연결된 동안 `adb shell am start -n org.stellasubtitle.overlay/.MainActivity`를 해당 운영체제의 ADB 명령 형식 및 기기 IP에 맞춰 실행할 수 있습니다.

## 6. 처음 사용하기

1. STELLA SUBTITLE에서 아이폰 리모컨 시작을 누릅니다.
2. 같은 집 Wi-Fi의 아이폰 Safari 또는 컴퓨터 브라우저에서 프로젝터 화면에 표시되는 주소로 접속합니다. 화면의 8자리 PIN을 입력합니다.
3. SRT/SMI 자막을 불러오거나 내장 사용설명서 자막을 선택하여 표시 테스트를 합니다.
4. 프로젝터를 HDMI 입력으로 바꾸고 영상의 경과 시간에 맞춰 자막 시간을 수동 입력한 뒤 함께 재생합니다. 싱크는 ±0.1초 단위로 조절할 수 있습니다.

사용이 끝나면 표시 및 원격 연결을 종료합니다. 설치 완료 후 QuickShortcutMaker로 개발자 옵션에 다시 들어가 USB 디버깅을 끕니다. 설치를 위해 Retail Mode를 켰다면 원래 설정으로 돌리고 앱이 정상 작동하는지 확인합니다. ADB를 꺼도 자막 앱은 사용할 수 있습니다. 원격 리모컨은 신뢰할 수 있는 집 네트워크에서만 사용하고, 포트 8787을 인터넷에 개방하지 마세요.

## 참고 자료

- [C3 Ultra 사이드로딩 사용자 가이드 (Reddit)](https://www.reddit.com/r/projectors/comments/1mqpna0/) — Retail Mode, USB Media Player 및 숨은 개발자 설정 접근 방법 참고. 제조사 공식 매뉴얼은 아닙니다.
- [Google Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [Google Android Debug Bridge](https://developer.android.com/tools/adb)
- [QuickShortcutMaker 2.4.0 다운로드 보관 페이지](https://www.apkmirror.com/apk/sika524/quickshortcutmaker/quickshortcutmaker-2-4-0-release/quickshortcutmaker-2-4-0-android-apk-download/)
