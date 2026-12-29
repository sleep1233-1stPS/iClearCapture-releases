# iClearCapture 배포 파일

Windows 7 SP1부터 11까지 쓸 수 있는 화면 캡쳐 프로그램의 설치 파일입니다. 설치된 프로그램은 이 저장소에서 새 버전을 받아 스스로 업데이트합니다.

## 설치

1. 이 저장소에서 버전이 가장 높은 `iClearCapture-Setup-*.exe`를 눌러 내려받습니다.
2. 실행하고 안내를 따릅니다. 관리자 권한은 필요 없습니다.

.NET Framework 4.8이 필요합니다. Windows 10 1903 이상과 11에는 들어 있고, 7 SP1과 8.1에는 [따로 설치](https://dotnet.microsoft.com/download/dotnet-framework/net48)해야 합니다.

## 파일

- `latest.txt`: 최신 버전 정보. 지우거나 이름을 바꾸면 자동 업데이트가 멈춥니다.
- `iClearCapture-ocr.zip`: Windows 7과 8.1의 글자 추출에 쓰는 파일. 필요할 때 프로그램이 받습니다. Tesseract(Apache 2.0)와 Leptonica(BSD 2조항)가 들어 있고, 고지문은 압축 파일 안에 있습니다.
