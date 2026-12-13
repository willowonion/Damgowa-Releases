# FromCard

Wi-Fi SD 카드에 저장된 사진, 영상, 일반 파일을 Android 휴대폰으로 옮기는 비공식 앱입니다. 별도 계정 없이 카드의 Wi-Fi에 직접 연결합니다.

**[Android용 APK 다운로드](https://github.com/willowonion/FromCard-Releases/releases/download/v1.0.0/FromCard-1.0.0-build29.apk)** · [한국어 가이드](https://willowonion.github.io/fromcard/) · [English](https://willowonion.github.io/fromcard/en/) · [日本語](https://willowonion.github.io/fromcard/ja/)

## 설치와 연결

1. Android 10 이상에서 위 APK를 내려받아 열고 설치 안내를 따르세요.
2. 카드를 장착한 기기의 전원을 켜고 앱에서 **Wi-Fi 카드 연결**을 누르세요. 이미 카드 Wi-Fi에 연결했다면 **이미 연결된 카드 열기**를 선택하세요.
3. **사진**, **영상**, **파일** 탭에서 항목을 선택해 다운로드하세요. 휴대폰의 `Download/FromCard/` 아래에 형식별로 저장됩니다.

같은 이름의 RAW와 JPEG는 한 촬영분으로 표시됩니다. 두 파일을 함께 받거나 원하는 형식만 고를 수 있습니다. 카드별 초기 설정 방법은 앱의 **설정 → 사용 가이드**에서 확인하세요.

## FlashAir에서 파일 관리하기

**OLYMPUS PEN mini E-PM2와 FlashAir W-04** 조합에서 연결, 사진 탐색, 같은 이름의 일반 파일 덮어쓰기가 검증되었습니다. 다른 카드의 지원 범위는 [카드별 지원 현황](https://willowonion.github.io/fromcard/#cards)에서 확인하세요.

지원되는 FlashAir에서 파일을 보내거나 삭제하려면 카드에 `UPLOAD=1`이 설정되어 있어야 합니다. FromCard는 카드 설정을 변경하지 않습니다.

- **일반 파일**은 양방향으로 전송할 수 있습니다. 휴대폰에서 카드로 보낼 때는 카드 루트나 기존 폴더를 선택하세요. 사진·RAW·영상은 카드에서 휴대폰으로만 전송할 수 있습니다.
- **같은 이름의 파일**은 건너뛰거나, `notes (1).txt`처럼 이름을 바꿔 둘 다 유지하거나, 덮어쓸 수 있습니다. 덮어쓰기 전에 카드의 기존 파일을 휴대폰의 `Download/FromCard/Backups/`에 백업하고 검증합니다.
- **원본 삭제**는 사진·RAW·영상·일반 파일에 적용되며 기본적으로 꺼져 있습니다. **설정 → SD 카드 원본 삭제 허용**을 켜고 대상을 확인하세요. 휴대폰 사본은 유지됩니다. **다운로드한 파일만 선택**을 누르면 현재 탭과 형식에서 저장이 확인된 파일만 선택됩니다. 직접 선택하면 아직 받지 않은 파일도 삭제할 수 있습니다.
- **사진 형식**에서 JPEG만 선택하면 같은 촬영분의 RAW는 남습니다. RAW만 선택하면 JPEG가 남습니다. 원본 삭제는 실기 검증 전이며 되돌릴 수 없습니다.

> **쓰기와 삭제 전에는 백업을 확인하고 기기의 카드 사용을 멈추세요.** 작업이 끝날 때까지 전원을 유지하세요. 오류가 발생하거나 작업이 중단된 경우에도 다음 사용 전에는 반드시 카드를 장착한 기기의 전원을 껐다 켜세요. 이 안내를 지키지 않아 발생한 데이터 손실이나 파일 손상은 사용자 책임입니다.

## 문의

문제가 발생하면 기기와 카드 모델, Android 버전, 재현 방법을 [개발자에게 알려주세요](mailto:willowonion.contact@gmail.com). Wi-Fi 암호나 인증 키는 보내지 마세요.

[WillowOnion](https://willowonion.github.io/) · [개인정보처리방침](https://willowonion.github.io/fromcard/privacy/) · [라이선스와 상표](https://willowonion.github.io/fromcard/#licenses)
