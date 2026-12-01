# 📱 QR Tool - 생성 & 스캔

QR 코드를 생성하고 스캔하는 올인원 웹 도구입니다. 다양한 데이터 유형을 지원하며, URL 안전 검사와 스캔 히스토리 관리 기능을 제공합니다.

![QR Code](https://img.shields.io/badge/QR-Generator-8b5cf6)
![Scanner](https://img.shields.io/badge/QR-Scanner-22c55e)
![Client Side](https://img.shields.io/badge/Processing-Client--Side-orange)

## ✨ 주요 기능

### 📝 QR 코드 생성
- **텍스트**: 일반 텍스트 메시지
- **URL**: 웹사이트 링크
- **연락처**: vCard 형식의 연락처 정보
- **WiFi**: 네트워크 연결 정보
- **이메일**: mailto 링크

### 🎨 커스터마이징
- QR 코드 색상 선택
- 배경 색상 선택
- 크기 조절 (128px ~ 512px)
- 오류 복원 수준 선택 (L / M / Q / H, 기본 M)

### 📥 다운로드
- PNG 형식 다운로드 (미리보기 캔버스 그대로, 여백 없음)
- SVG 형식 다운로드 (QR 모듈 데이터로 만든 벡터, 4모듈 여백 포함, 생성 시점의 색상과 크기 사용)

### 📷 QR 코드 스캔
- 카메라를 통한 실시간 스캔 (후면 카메라 우선, 카메라 선택이나 전환은 없음)
- 코드를 처음 인식하면 스캔을 자동으로 멈춤
- 자동 데이터 유형 감지
- 진동 피드백 (지원 기기)
- 탭을 바꾸거나 페이지를 숨기면 카메라를 끔

### 🔒 URL 안전 검사
- HTTPS 프로토콜 확인
- 단축 URL 감지
- IP 주소 직접 사용 감지
- 의심스러운 키워드 확인
- 위험한 TLD 경고
- 위험 등급 URL은 열기 전에 확인 창 표시

### 📜 스캔 히스토리
- 스캔 결과 자동 저장 (같은 내용은 중복 저장하지 않고 맨 위로 이동)
- 최대 50개 기록 보관
- CSV 파일로 내보내기 (스프레드시트 수식 주입 방지 처리)
- 개별/전체 삭제

## 🚀 사용 방법

### QR 코드 생성
1. "생성" 탭을 선택합니다
2. 데이터 유형을 선택합니다 (텍스트, URL, 연락처 등)
3. 내용을 입력합니다 (URL은 `https://`를 생략해도 자동으로 붙습니다)
4. 원하는 색상, 크기, 오류 복원 수준을 설정합니다
5. "QR 코드 생성" 버튼을 클릭하거나, 입력란에서 Enter를 누릅니다
6. PNG 또는 SVG로 다운로드합니다

### QR 코드 스캔
1. "스캔" 탭을 선택합니다
2. "스캔 시작" 버튼을 클릭합니다
3. 카메라 권한을 허용합니다
4. QR 코드를 카메라에 비춥니다
5. 스캔 결과를 확인합니다 (히스토리에 자동 저장됩니다)
6. URL인 경우 안전 검사 결과를 확인합니다

## 🔐 URL 안전 검사 기준

| 상태 | 설명 |
|------|------|
| ✅ 안전 | HTTPS 사용, 의심 패턴 없음 |
| ⚠️ 주의 | HTTP 사용, 단축 URL, IP 주소, 민감 키워드, `user@host` 형태, 긴 URL |
| 🚨 위험 | 스팸 TLD, 잘못된 URL |

### 검사 항목
- 프로토콜 (HTTP vs HTTPS)
- 단축 URL 서비스 (호스트가 bit.ly, tinyurl.com, t.co, goo.gl이거나 그 하위 도메인)
- IP 주소 직접 사용 (호스트 기준)
- 민감한 키워드 (login, password, bank 등, 호스트와 경로만 검사)
- `https://google.com@evil.example`처럼 주소에 사용자 정보가 들어간 경우 (피싱 기법)
- URL 길이 (200자 초과)
- 위험 TLD (.tk, .ml, .ga 등)

## 📱 지원 데이터 형식

### 연락처 (vCard)
이름은 필수이고 나머지 항목은 입력한 경우에만 들어갑니다. 줄 끝은 CRLF이며 `\ , ;`와 줄바꿈은 이스케이프됩니다.
```
BEGIN:VCARD
VERSION:3.0
N:홍길동;;;;
FN:홍길동
TEL:010-1234-5678
EMAIL:hong@example.com
ORG:회사명
END:VCARD
```

### WiFi
SSID와 비밀번호 안의 `\ ; , : "`는 `\`로 이스케이프됩니다. 보안 유형이 "없음"이면 `P:` 항목을 넣지 않습니다.
```
WIFI:T:WPA;S:네트워크명;P:비밀번호;;
WIFI:T:nopass;S:Guest;;
```

### 이메일
주소, 제목, 본문은 URL 인코딩됩니다. 제목과 본문은 입력한 경우에만 들어갑니다.
```
mailto:email@example.com?subject=%EC%A0%9C%EB%AA%A9&body=%EB%B3%B8%EB%AC%B8
```

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **프론트엔드** | HTML5, CSS3, Vanilla JavaScript |
| **QR 생성** | qrcode-generator 1.4.4 (UTF-8) |
| **QR 스캔** | html5-qrcode |
| **폰트** | 시스템 UI 폰트, JetBrains Mono (결과/히스토리 표시) |
| **배포** | GitHub Pages |

## 📁 프로젝트 구조

```
QRTool/
├── index.html      # 메인 애플리케이션
├── README.md       # 프로젝트 문서
└── TECHNICAL.md    # 기술 상세 문서
```

## 🌐 브라우저 호환성

| 브라우저 | 생성 | 스캔 |
|----------|:----:|:----:|
| Chrome | ✅ | ✅ |
| Firefox | ✅ | ✅ |
| Safari | ✅ | ✅ |
| Edge | ✅ | ✅ |

> 📷 스캔 기능은 카메라 권한이 필요합니다

## ⚠️ 주의사항

- 스캔 기능은 HTTPS 환경에서만 작동합니다
- 카메라 권한을 허용해야 스캔이 가능합니다
- 히스토리는 브라우저 LocalStorage에 저장됩니다 (저장소가 손상되면 빈 기록으로 시작합니다)
- QR 라이브러리는 CDN에서 불러옵니다. 로드에 실패하면 생성/스캔 버튼을 눌렀을 때 안내 메시지가 표시됩니다
- 모든 처리는 클라이언트 측에서 이루어집니다

## 📜 라이선스

MIT License - 자유롭게 사용, 수정, 배포 가능합니다.

## 🔗 관련 링크

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)
- [html5-qrcode](https://github.com/mebjas/html5-qrcode)
- [QR Code - Wikipedia](https://en.wikipedia.org/wiki/QR_code)

---

Made with 📱 for convenience

