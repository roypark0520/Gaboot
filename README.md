# Gaboot (가붓)

**맥을 가볍게, 맥 정리 앱**

가붓은 '조금 가벼운 듯하다'는 뜻의 우리말 '가붓하다'에서 따온 이름입니다.

Gaboot은 내 맥에서 무엇이 자리를 차지하는지 보여 주고, 필요 없는 파일과 앱을 직접 골라 정리할 수 있게 도와줍니다.

**Apple 칩이 들어 있는 맥과 macOS 14 이상이 필요합니다. Intel 맥에서는 열리지 않습니다.**

![Gaboot 시작 화면](docs/screenshots/start.png)

## 할 수 있는 일

- **내 맥 검사하기** — 앱이 다시 만들 수 있는 임시 파일과 직접 살펴볼 파일을 찾습니다. 검사하는 동안에는 파일을 옮기지 않습니다.
- **저장공간 보기** — 맥에 얼마나 자리가 남았는지 보고, 어떤 종류의 파일과 폴더가 공간을 많이 쓰는지 확인합니다.
- **큰 파일 보기** — 검사에서 찾은 큰 파일을 크기순으로 봅니다.
- **앱 지우기** — 옮길 수 있는 앱을 고르고, 함께 옮길 파일을 확인한 뒤 휴지통으로 옮깁니다.
- **되돌리기** — Gaboot으로 옮긴 항목이 휴지통에 남아 있으면 앱의 **되돌리기**에서 원래 자리로 돌려놓을 수 있습니다. 휴지통을 비운 뒤에는 되돌릴 수 없습니다.

관리자 소유 앱은 Gaboot에서 지울 수 없습니다.

## 설치하기

Apple 칩이 들어 있는 맥과 macOS 14 이상이 필요합니다. Intel 맥에서는 열리지 않습니다.

1. 받은 `Gaboot-0.3.0-apple-silicon.dmg` 파일을 엽니다.
2. 열린 창에서 **Gaboot**을 **응용 프로그램** 폴더 바로가기로 끌어 놓습니다.
3. **응용 프로그램** 폴더에서 **Gaboot**을 엽니다.

설치한 버전은 메뉴 막대의 **Gaboot → Gaboot에 관하여**에서 확인할 수 있습니다. 새 버전이 나오면 이 저장소의 **Releases**에서 새 DMG를 내려받아 같은 순서로 설치하세요. 문의와 문제 제보는 이 저장소의 **Issues**에서 받습니다.

## 전체 디스크 접근

macOS에는 앱이 기본으로 읽을 수 없는 폴더가 있습니다. **전체 디스크 접근**을 켜면 Gaboot이 더 많은 곳을 검사할 수 있습니다. 전체 디스크 접근을 허용하지 않아도 Gaboot을 쓸 수 있고, 읽을 수 있는 곳은 검사할 수 있습니다.

권한을 켜려면 **시스템 설정 → 개인정보 보호 및 보안 → 전체 디스크 접근**에서 **Gaboot**을 켜고 앱을 다시 엽니다. 목록에 Gaboot이 없으면 **+** 버튼으로 추가할 수 있습니다.

## 휴지통과 되돌리기

Gaboot에서 정리하면 확인한 항목은 macOS 휴지통으로만 옮겨집니다. Gaboot은 파일을 영구 삭제하거나 네트워크로 보내지 않습니다. 휴지통에 남아 있는 동안에는 그만큼 공간이 늘어나지 않습니다. 휴지통을 비우기 전에 필요한 항목이 있다면 **되돌리기**를 사용하세요.

## 화면 보기

### 검사 결과

![Gaboot 검사 결과](docs/screenshots/results.png)

### 저장공간 보기

![Gaboot 저장공간 보기](docs/screenshots/storage.png)

### 앱 지우기

![Gaboot 앱 지우기 목록](docs/screenshots/apps.png)

## English

Gaboot is a cleanup app for Apple silicon Macs running macOS 14 or later. Scan your Mac, see what uses storage, find large files, and choose apps to remove. Gaboot moves items to the Trash so you can restore them while they are still there. Full Disk Access is optional and lets Gaboot scan more folders. Gaboot does not permanently delete files or send them over the network. It cannot remove administrator-owned apps.

The app interface is available in Korean only. Intel Macs are not supported. Open the `Gaboot-0.3.0-apple-silicon.dmg` file, drag **Gaboot** to **Applications**, then open it from Applications. Download updates from this repository’s **Releases** and use **Issues** for questions or bug reports.
