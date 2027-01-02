# STELLA SUBTITLE v0.8 — 처음부터 따라 하는 설치 및 사용 설명서

**대상:** 중국 내수용 Vidda C3 Ultra(Android 기반)와 외부 HDMI 영상. 일반 Android TV/프로젝터는 권한·설치 메뉴가 다를 수 있습니다. 글로벌 VIDAA OS 기기에는 설치가 보장되지 않습니다.

이 앱은 중국 OS 변경, 런처 삭제, 루팅 없이 별도의 자막만 화면 위에 표시합니다. 영상 플레이어는 기존대로 사용합니다.

## 1. 준비하기

**처음부터 필요한 것**

- C3 Ultra와 외부 HDMI 재생 기기 (예: Sony UBP-X800M2 블루레이 플레이어).
- 자막 파일 SRT 또는 SMI. 영상과 동일한 판본의 자막을 준비하세요.
- [v0.8 GitHub Release](https://github.com/stella-seiko/stella-subtitle/releases/tag/v0.8)의 Assets에서 `StellaSubtitle-0.8.apk` 다운로드. 소스 ZIP은 개발용이며 설치할 필요가 없습니다.
- USB 메모리, 컴퓨터(다운로드 및 복사용). 일상 사용에는 컴퓨터가 필요하지 않습니다.
- 아이폰 또는 컴퓨터 브라우저와 C3U가 연결된 같은 신뢰할 수 있는 집 Wi-Fi. USB 마우스는 설정 화면 조작에 도움이 됩니다.

**설치에 문제가 있을 때만 필요한 것**

- [Google 공식 Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools): Mac/Windows용 ZIP을 압축 해제하면 ADB가 들어 있습니다. Android Studio 전체 설치는 불필요합니다.
- [QuickShortcutMaker 2.4.0 보관 페이지](https://www.apkmirror.com/apk/sika524/quickshortcutmaker/quickshortcutmaker-2-4-0-release/quickshortcutmaker-2-4-0-android-apk-download/): 개발자 sika524, 패키지 `com.sika524.android.quickshortcut`. 오래된 앱이며 공식 스토어가 아닌 보관 사이트입니다. 출처·서명 및 다운로드 파일을 확인하세요. 변조 APK나 광고 링크는 피하고, 보안 경고를 억지로 우회하지 마세요. 일반 설치 및 권한 화면이 작동하면 설치할 필요가 없습니다.

## 2. USB로 앱 설치하기 (우선 권장)

1. 다운로드한 APK를 USB 메모리에 복사합니다. ZIP은 설치 파일이 아닙니다.
2. C3 Ultra에 USB를 연결합니다. 중국 기본 홈 화면의 Media Player(보라색 ▶ 아이콘)에서 USB 저장장치를 열어 APK를 선택합니다. 설치 안내를 확인합니다.
3. APK가 보이지 않거나 설치 메뉴가 없다면 해당 펌웨어의 `Settings → General → Retail Mode`를 확인하세요. 이 경로는 사용자 커뮤니티에서 보고되었으며 펌웨어마다 다릅니다. 필요할 때만 사용하고 원래 값을 기록하세요.
4. 앱 목록에서 **STELLA SUBTITLE**을 실행합니다.
5. 이미 설치된 이전 버전을 새 APK로 업데이트할 경우 삭제하지 말고 업데이트 설치하세요. 설치 파일과 원본 자막은 따로 보관합니다.

## 3. 표시 권한 허용하기 (중요)

다른 앱 위에 자막을 표시하려면 표시 권한이 필요합니다. 이 권한은 자막을 그리는 데 사용하며 카메라나 마이크 권한이 아닙니다.

1. STELLA 화면에서 표시 권한 상태를 확인합니다.
2. `표시 권한 복구` 또는 `표시 권한` 버튼을 누릅니다. 일반 Android에서는 표준 설정 화면, C3U에서는 가능한 경우 VIDAA 권한 관리 화면으로 이동합니다.
3. C3U 화면의 왼쪽 앱 목록에서 **STELLA SUBTITLE**을 선택하세요. 오른쪽 첫 스위치 `其他应用的用户界面` (This app can appear on top of other apps / 다른 앱 위에 표시)만 켭니다.
4. 뒤로 돌아와 **✓ 표시 권한 허용됨**인지 확인합니다.
5. 전원 복귀 후 또는 APK 업데이트 후 권한이 풀릴 수 있습니다. 그때 위 단계를 다시 진행하면 되고, 컴퓨터 없이 해당 화면에서 복구할 수 있습니다. 영구적인 권한 유지는 확인되지 않았습니다.

**표시 권한이 허용되면 4~5장은 건너뛰고 6장으로 이동하세요.** 앱이 스스로 권한을 부여하지 않으며, 다른 앱 권한은 불필요하게 켜지 마세요.

## 4. QuickShortcutMaker로 개발자 옵션 열기 (ADB가 필요한 경우만)

1. 위 1장의 QuickShortcutMaker APK를 USB에 복사해 설치합니다. 필요하면 USB 마우스를 연결합니다.
2. 앱의 **Activities** 탭에서 `System Settings` 또는 `SystemSettings`를 찾고 펼칩니다.
3. **Developer Option Activity** (이름은 펌웨어에 따라 다름)를 선택합니다.
4. 마우스로 **Try**를 눌러 Android 개발자 옵션을 엽니다.
5. Debugging의 **USB debugging**만 ON으로 합니다. 다른 개발자 설정은 변경하지 않습니다.
6. 프로젝터의 네트워크 설정에서 IP 주소를 확인합니다. 아래 예시 IP인 `192.168.0.23`은 반드시 자신의 프로젝터 주소로 바꿔야 합니다.

ADB가 필요 없거나 개발자 옵션이 열리지 않을 때는 무리하게 진행하지 마세요.

## 5. ADB로 설치하거나 표시 권한 복구하기

Google Platform-Tools ZIP을 압축 해제하고 Mac은 터미널, Windows는 PowerShell로 해당 `platform-tools` 폴더를 엽니다.

Mac: 터미널에 `cd ` (공백 포함)를 입력하고 Finder의 platform-tools 폴더를 창으로 끌어 넣어 Enter.

```sh
./adb version
./adb connect 192.168.0.23:5555
./adb devices
```

Windows: 파일 탐색기에서 platform-tools 폴더를 열고 주소 표시줄에 `powershell`을 입력하여 Enter.

```powershell
.\adb.exe version
.\adb.exe connect 192.168.0.23:5555
.\adb.exe devices
```

프로젝터의 **Allow USB debugging?** 창에서 자신이 연결한 컴퓨터인지 확인한 후 Allow. 목록에 기기 IP와 `device`가 나와야 합니다. `unauthorized`라면 프로젝터에 승인 창이 있는지 확인하세요. `offline`이나 연결 오류라면 같은 네트워크, IP, 디버깅 상태를 확인합니다. 일부 펌웨어는 네트워크 ADB 방식과 포트가 다를 수 있습니다.

**앱 설치가 필요한 경우**: APK를 platform-tools 폴더에 복사하고 다음 명령을 실행하세요. `-r`는 기존 앱 데이터를 보존하는 업데이트 설치 옵션입니다.

Mac:
```sh
./adb -s 192.168.0.23:5555 install -r StellaSubtitle-0.8.apk
```

Windows:
```powershell
.\adb.exe -s 192.168.0.23:5555 install -r StellaSubtitle-0.8.apk
```

**표시 권한 화면이 없는 경우에만** 다음 명령으로 STELLA 한 앱의 표시 권한을 허용합니다.

Mac:
```sh
./adb -s 192.168.0.23:5555 shell cmd appops set --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW allow
./adb -s 192.168.0.23:5555 shell cmd appops get --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW
```

Windows:
```powershell
.\adb.exe -s 192.168.0.23:5555 shell cmd appops set --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW allow
.\adb.exe -s 192.168.0.23:5555 shell cmd appops get --user 0 org.stellasubtitle.overlay SYSTEM_ALERT_WINDOW
```

`SYSTEM_ALERT_WINDOW: allow`가 나오면 앱을 다시 열어 확인합니다. 기기에 맞는 방법으로 USB 디버깅을 끕니다. ADB는 일상적인 사용에 필요하지 않습니다. Retail Mode를 설치 목적으로 켰다면 원래 값으로 돌리고 정상 작동 여부를 확인합니다.

## 6. 아이폰 리모컨 연결 및 자막 불러오기

1. C3U의 STELLA 화면에서 **아이폰 리모컨 시작**을 누르세요. 주소(예: `http://192.168.0.23:8787`)와 8자리 PIN이 표시됩니다.
2. 같은 집 Wi-Fi에 연결된 아이폰 Safari에서 그 주소를 입력합니다. 아이폰 앱을 따로 설치하지 않아도 됩니다. Mac/Windows 브라우저에서도 가능.
3. PIN을 입력해 연결합니다. 앱을 종료하거나 업데이트한 뒤 재연결할 때 PIN이 바뀔 수 있습니다.
4. **자막 파일 선택** → 파일 앱에서 SRT·SMI 선택 → **선택한 자막 보내기**. iCloud Drive/Dropbox 등 파일 앱에서 접근 가능한 자막도 선택할 수 있습니다. 파일이 프로젝터의 앱 내부로 복사되므로 전송 후 컴퓨터가 켜져 있을 필요는 없습니다.
5. 자막이 없을 때는 **스텔라 사용설명서 자막 불러오기**로 표시 테스트가 가능합니다. 이 기능은 현재 활성 자막 사본을 바꾸므로 나중에 영화 자막을 다시 불러오세요. 원본 자막은 삭제되지 않습니다.

## 7. 왜 카운트다운이 필요한가요?

외부 영상과 STELLA는 별도의 시계로 움직입니다. 영상이 00:00:00부터 시작하고 자막도 정확히 그 영상의 시간에 작성되어 있어도, 소니 리모컨과 아이폰 재생 버튼을 서로 다른 순간에 누르면 자막은 그 차이만큼 빠르거나 늦게 표시됩니다.

5초 카운트다운은 옛날 영화의 필름 리더처럼 화면 한가운데 **5 → 4 → 3 → 2 → 1 → PLAY**를 표시합니다. PLAY는 외부 리모컨의 재생 버튼을 누를 타이밍을 알려줍니다. 자막 시계는 설정된 지연 후 동작합니다.

이것은 자동 재생 제어가 아닙니다. 외부 플레이어에서 읽을 수 없는 재생 신호를 가정하지 않고, 사용자가 같은 기준 시각을 보고 맞추는 방식입니다.

## 8. 카운트다운으로 처음 시작하기 (권장)

1. STELLA의 아이폰 리모컨을 연결하고 자막을 불러옵니다. 자막의 **일시정지**를 누른 다음 **처음**을 눌러 자막 시간을 00:00:00에 맞춥니다.
2. C3U를 HDMI 입력으로 바꿉니다. 블루레이는 영화 본편 시작 위치에서 일시정지합니다. 디스크 메뉴를 시작점으로 삼지 마세요.
3. 아이폰 웹 리모컨에서 **5초 카운트다운 시작**을 누릅니다. 자막 **재생** 버튼은 따로 누르지 않습니다.
4. 화면 중앙에 흑백 필름 리더 숫자가 나타납니다. **PLAY**가 표시되는 순간 소니 등 외부 플레이어 리모컨의 재생 버튼을 누릅니다.
5. 자막 타이머는 PLAY 후 설정된 재생 지연만큼 기다렸다 시작합니다. 숫자와 PLAY는 사라지고 일반 자막만 표시됩니다.
6. 시기를 놓쳤다면 **카운트다운 취소** 또는 **일시정지**를 누른 뒤 영상과 자막의 위치를 다시 맞추고 재시도하세요.

### 재생 지연과 싱크 보정의 차이

| 상황 | 조절 방법 |
| --- | --- |
| PLAY를 본 뒤 리모컨을 누르면 영상이 자막보다 늦게 시작 | **재생 지연**을 늘린 후 다시 카운트다운 |
| 자막 타이머가 영상보다 늦게 시작 | **재생 지연**을 줄인 후 다시 카운트다운 |
| 이미 재생 중인데 자막이 늦게 나타남 | 싱크 **+** (0.1초 또는 1초) |
| 이미 재생 중인데 자막이 너무 일찍 나타남 | 싱크 **−** |
| 여러 초가 차이남 | 웹 리모컨의 ±10초 또는 경과 시간 이동 |

재생 지연 기본값은 0.3초, 조절 범위는 0.0–3.0초입니다. 한 번 맞춘 값은 앱이 기억합니다. 이 값은 다음 카운트다운에만 적용되며 현재 재생 위치를 직접 변경하지 않습니다. 기기와 리모컨 사용 습관마다 지연은 다릅니다.

## 9. 이어서 보기 · 일시정지 · 챕터 이동

- 영화를 중간부터 볼 때는 외부 플레이어 화면의 경과 시간을 확인하고 자막을 일시정지한 뒤 웹 리모컨의 시간 입력란(예 `01:23:45.5`)과 **이 시간으로 이동**을 이용합니다. 같은 위치에서 카운트다운을 시작하여 재개할 수 있습니다.
- 영상 일시정지, 탐색, 챕터 이동, 빨리 감기 후에는 자막도 일시정지하거나 시간이동을 해야 합니다. STELLA는 외부 기기의 재생 상태를 자동 감지하지 않습니다.
- 앞부분에서는 잘 맞는데 뒷부분에서 점점 어긋나면 다른 판본/프레임레이트의 자막일 수 있습니다. 동일 판본 자막을 사용하세요. 현재는 자동 판본 보정 기능이 없습니다.
- 기본 수동 재생 방식도 계속 사용할 수 있습니다.

## 10. 자막 디자인 및 TV 리모컨

아이폰 리모컨의 **자막 디자인** 또는 C3U 앱 화면에서 다음 설정을 조절할 수 있습니다.

- 크기: 화면 높이의 0.8–7%.
- 하단 위치: 화면 하단에서 0–30%.
- 테두리 두께: 글자 크기의 0–18%.
- 크기·위치·테두리는 단계 버튼 또는 숫자 입력, 소수점 한 자리. 웹 리모컨에서 색상(흰색/부드러운 노랑)과 서체도 선택 가능.
- 테스트 자막 표시/숨기기로 설정을 확인할 수 있습니다.
- C3U 리모컨 방향키로 버튼 사이를 이동하면 현재 선택된 버튼의 밝은 황금색 테두리·빛·약간의 확대 효과가 나타납니다. OK로 선택합니다.
- 앱 상단의 **사용설명서 ?** 버튼 및 내장 사용법 자막을 활용하세요.

## 11. 문제 해결 및 안전

- **영상 위에 자막이 안 보임:** 표시 권한 상태와 자막 표시 서비스 실행 상태를 확인하세요. HDMI에서 작동 여부는 기기·펌웨어에 따라 다릅니다. 3장 권한 복구 안내를 먼저 따릅니다.
- **PIN이 맞지 않음:** 현재 프로젝터 화면의 새 PIN인지 확인합니다. 반복적인 잘못된 입력은 일시적으로 제한됩니다.
- **카운트다운이 시작되지 않음:** 표시 서비스가 실행되어 있고, 자막이 불러와져 있으며, 자막이 일시정지된 상태인지 확인하세요.
- **자막이 흐리거나 너무 큼:** 자막 크기와 테두리, 하단 위치를 조절하세요.
- **원격 리모컨이 접속되지 않음:** 같은 집 Wi-Fi인지, 주소와 PIN이 현재 정보인지, 원격 표시 서비스를 시작했는지 확인합니다.
- 사용 후 **표시 및 원격 연결 종료**를 누릅니다. USB 디버깅은 끄세요. 로컬 HTTP 연결은 암호화되지 않으므로 공유기 포트 8787을 인터넷에 열지 말고 공용 Wi-Fi에서 사용하지 마세요.
- 이 앱은 음성·영상 캡처, 카메라/마이크, 외부 AI, 외부 플레이어 자동 제어를 포함하지 않습니다. 앱은 자신에게 표시 권한을 자동 부여하지 않습니다.

## 12. 참고 자료 및 이용 조건

- [C3 Ultra 사이드로딩 사용자 가이드 (Reddit)](https://www.reddit.com/r/projectors/comments/1mqpna0/) — Retail Mode 및 개발자 설정 접근 참고. 제조사 공식 매뉴얼은 아닙니다.
- [Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools) · [Android Debug Bridge](https://developer.android.com/tools/adb)
- [QuickShortcutMaker 다운로드 보관 페이지](https://www.apkmirror.com/apk/sika524/quickshortcutmaker/quickshortcutmaker-2-4-0-release/quickshortcutmaker-2-4-0-android-apk-download/)
- 프로젝트 참고: [PremiereSubtitle](https://github.com/bgn-tae/PremiereSubtitle), [HyperTizen](https://github.com/iceteaSA/HyperTizen). 독립 구현으로 해당 프로젝트의 코드가 포함되지 않습니다.

STELLA SUBTITLE은 [PolyForm Noncommercial License 1.0.0](LICENSE)에 따라 허용되는 비상업적 이용·수정·배포를 할 수 있습니다. 상업적 사용은 허가되지 않습니다. 자막 파일은 이용 권한이 있는 자료만 사용하세요.
