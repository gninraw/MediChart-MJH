# MediChart EMR 연동 자료 — 명지병원

명지병원 EMR(PowerBuilder)과 MediChart 를 연동하실 때 쓰시는 라이브러리 · 데모 · 실행 파일과 개발 가이드를 보관하는 저장소입니다.
이 저장소에는 소스 코드를 두지 않으며, 연동 자료는 **릴리스(Releases)** 와 안내 사이트로 제공해 드립니다.

## 안내 사이트

**<https://gninraw.github.io/MediChart-MJH/>**

개발 가이드와 최신 자료를 바로 받으실 수 있습니다.

## 최신 자료 받기

**<https://github.com/gninraw/MediChart-MJH/releases/latest>**

위 주소는 늘 가장 최근 릴리스를 가리킵니다. 릴리스 아래 **Assets** 에서 `MediChart-MJH-v<버전>.zip` 을 받아 주십시오.
새 버전이 나오면 이전 버전은 [전체 릴리스 목록](https://github.com/gninraw/MediChart-MJH/releases)에 남으며, 제목에 '(구버전)' 이 붙습니다.

## 구성

각 릴리스에는 다음 파일이 들어 있습니다.

| 파일 | 내용 |
|---|---|
| `MediChart-MJH-v<버전>.zip` | 연동 자료 전체 — 개발 가이드, `읽어보세요.txt`, `Lib/` · `Demo/` · `Bin/` · `samples/` |
| `MediChart-MJH-EMR-Guide-v<버전>.html` | 개발 가이드(zip 안의 가이드와 같은 파일). 누르시면 내려받기가 되며, 받으신 뒤 브라우저로 여시면 됩니다 |
| `SHA256SUMS.txt` | 위 두 파일의 SHA-256 체크섬 |

zip 안에는 다음이 들어 있습니다.

| 폴더 · 파일 | 내용 |
|---|---|
| `Lib/` | EMR 의 PBL 로 가져오실 라이브러리 소스 — 구조체 3개와 `n_medichart_client` |
| `Demo/` | 데모 소스 — `n_emr_sample` 의 `of_query` 를 병원 처방 조회로 바꾸시면 됩니다 |
| `Bin/` | 데모를 빌드한 실행 파일 `medichart_mjh.exe` 와 설정 예시 `medichart.ini` |
| `samples/` | 보내야 하는 JSON 의 기준 예시 |
| 개발 가이드 · `읽어보세요.txt` | 가져오기, 호출 방법, 요청 항목, 응답과 오류, 문제 해결 |

## 준비물

- Appeon PowerBuilder 2021 이상. 내장 객체 `HTTPClient` · `JSONGenerator` · `JSONParser` 만 쓰므로 따로 배포할 DLL 이 없습니다.
- 소스는 PowerBuilder 2022 R3 에서 컴파일과 실행을 확인하였으며, 2021 은 확인 전입니다.
- `Bin/medichart_mjh.exe` 는 PowerBuilder Runtime 2022 R3 (22.2.0.3487)이 설치된 PC 에서 실행됩니다.
- HTTPS(443)로만 연동합니다.

## 빠른 시작

1. zip 을 받아 압축을 풀고, 먼저 개발 가이드와 `읽어보세요.txt` 를 확인 부탁드립니다.
2. 개발 가이드 3장을 따라 `Lib` 과 `Demo` 의 소스를 PBL 로 가져와 빌드합니다.
3. 데모 화면에서 **JSON 보기** · **보내고 결과 열기** 로 서버 연결을 확인합니다.
4. `n_emr_sample` 을 병원 처방 조회로 바꿉니다.

## 받은 파일 확인 (선택)

받은 파일과 `SHA256SUMS.txt` 를 같은 폴더에 두고 확인하실 수 있습니다.

- macOS · Linux: `shasum -a 256 -c --ignore-missing SHA256SUMS.txt` (받으신 파일만 확인합니다)
- Windows PowerShell: `Get-FileHash .\MediChart-MJH-v<버전>.zip -Algorithm SHA256` 의 값이 `SHA256SUMS.txt` 와 같은지(대소문자 무시) 확인

## 문의

연동과 관련해 궁금하신 점은 연동 담당자에게 회신해 주시기 바랍니다.
