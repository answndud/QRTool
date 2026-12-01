# 📱 QR Tool - 기술 문서

이 문서는 QR 코드 생성 및 스캔 도구의 기술적 구현 세부사항을 설명합니다. QR 코드의 구조와 인코딩 원리, 카메라 API를 통한 스캔, URL 안전 검사 알고리즘 등 핵심 기술들을 다룹니다.

---

## 📚 목차

1. [QR 코드 기초](#1-qr-코드-기초)
2. [QR 코드 생성](#2-qr-코드-생성)
3. [데이터 인코딩 형식](#3-데이터-인코딩-형식)
4. [QR 코드 스캔](#4-qr-코드-스캔)
5. [URL 안전 검사](#5-url-안전-검사)
6. [히스토리 관리](#6-히스토리-관리)
7. [보안 고려사항](#7-보안-고려사항)

---

## 1. QR 코드 기초

### 1.1 QR 코드란?

**QR 코드 (Quick Response Code)**는 1994년 일본 덴소 웨이브(Denso Wave)가 개발한 2차원 바코드입니다.

```
QR 코드 구조:
┌─────────────────────────────────┐
│ ■■■■■■■ □□□□□ ■■■■■■■ │ ← 위치 탐지 패턴
│ ■ □□□ ■ □□□□□ ■ □□□ ■ │
│ ■ ■■■ ■ □□□□□ ■ ■■■ ■ │
│ ■ ■■■ ■ □□□□□ ■ ■■■ ■ │
│ ■ ■■■ ■ □□□□□ ■ ■■■ ■ │
│ ■ □□□ ■ □□□□□ ■ □□□ ■ │
│ ■■■■■■■ □■□■□ ■■■■■■■ │ ← 타이밍 패턴
│ □□□□□□□ □□□□□ □□□□□□□ │
│ □■□□□□□ □□□□□ □□□□□□□ │ ← 데이터 영역
│ ...                           │
│ □□□□□□□ ■■■■■             │
│ ■■■■■■■ □□□□□             │ ← 위치 탐지 패턴
└─────────────────────────────────┘
```

### 1.2 QR 코드 버전

QR 코드는 버전 1부터 40까지 있으며, 버전이 높을수록 더 많은 데이터를 저장할 수 있습니다.

| 버전 | 모듈 수 | 최대 문자 (L) |
|------|---------|--------------|
| 1 | 21×21 | 25 |
| 5 | 37×37 | 154 |
| 10 | 57×57 | 395 |
| 20 | 97×97 | 1,249 |
| 40 | 177×177 | 4,296 |

### 1.3 오류 정정 레벨

| 레벨 | 복구 능력 | 용도 |
|------|----------|------|
| L (Low) | ~7% | 일반 사용 |
| M (Medium) | ~15% | 권장 |
| Q (Quartile) | ~25% | 로고 삽입 |
| H (High) | ~30% | 극한 환경 |

### 1.4 인코딩 모드

```javascript
const ENCODING_MODES = {
    NUMERIC: {
        pattern: /^[0-9]+$/,
        bitsPerChar: 3.33,  // 10비트당 3자리
        description: '숫자만 (0-9)'
    },
    ALPHANUMERIC: {
        pattern: /^[0-9A-Z $%*+\-./:]+$/,
        bitsPerChar: 5.5,   // 11비트당 2자
        description: '숫자, 대문자, 일부 특수문자'
    },
    BYTE: {
        pattern: /.*/,
        bitsPerChar: 8,     // 문자당 8비트
        description: 'UTF-8 인코딩'
    },
    KANJI: {
        bitsPerChar: 13,    // 한자당 13비트
        description: '일본어 한자'
    }
};
```

---

## 2. QR 코드 생성

### 2.1 라이브러리와 로딩

생성에는 [qrcode-generator 1.4.4](https://github.com/kazuhikoarase/qrcode-generator)(`qrcode(typeNumber, ecLevel)` API)를 사용합니다. 이전에 쓰던 qrcodejs 1.0.0은 한글 등 멀티바이트 문자 뒤에 ASCII가 오면 UTF-8 바이트를 잘못 만들어 QR이 깨지는 버그가 있어 교체했습니다. 스캔 라이브러리와 함께 `defer`로 로드하므로 렌더링을 막지 않습니다.

```html
<script defer src="https://cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4/qrcode.min.js" integrity="sha384-..." crossorigin="anonymous"></script>
<script defer src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
```

CDN 로드에 실패하면(`typeof qrcode === 'undefined'`) 생성 버튼을 눌렀을 때 오류 토스트를 보여 주고, 나머지 기능은 계속 동작합니다.

### 2.2 생성 흐름

1. `buildQRPayload(type, fields)`가 데이터 유형별로 필수 값을 검사하고 `{ data }` 또는 `{ error }`를 돌려줍니다.
2. 생성 시점의 크기, 전경/배경 색, 오류 복원 수준(L/M/Q/H, 기본 M)을 읽고, `qrcode.stringToBytesFuncs['UTF-8']`로 UTF-8 인코딩한 뒤 `qrcode(0, level)`(가장 작은 버전 자동 선택)로 모델을 만듭니다.
3. 모델의 `getModuleCount()`, `isDark(r, c)`로 모듈 행렬을 읽어 `generatedQR = { matrix, size, color, bgColor }` 스냅샷으로 저장하고, 이 행렬로 미리보기 캔버스(4모듈 여백 포함)를 직접 그립니다.

생성 후 색상이나 크기를 바꿔도 다운로드 결과는 스냅샷 기준이라 미리보기와 같습니다. 데이터 유형을 바꾸면 미리보기와 스냅샷을 비웁니다. 데이터가 선택한 오류 복원 수준의 용량을 넘으면 오류 토스트를 보여 줍니다.

### 2.3 SVG 다운로드

SVG는 캔버스 픽셀을 샘플링하지 않고 모듈 행렬에서 직접 만듭니다. 사방에 4모듈의 여백(quiet zone)을 두고, 어두운 모듈 하나를 `M{x} {y}h1v1h-1z` 경로 조각 하나로 그립니다.

```javascript
function buildSvg(matrix, { size, color, bgColor }) {
    const quiet = 4;
    const dim = matrix.length + quiet * 2;
    // <svg width=size height=size viewBox="0 0 dim dim" shape-rendering="crispEdges">
    //   <rect fill=bgColor/> <path d=... fill=color/>
}
```

### 2.4 PNG 다운로드

미리보기 캔버스를 `canvas.toBlob()`으로 저장합니다. SVG와 같은 4모듈 여백(quiet zone)이 포함됩니다.

다운로드는 공통 `downloadBlob()`이 처리합니다. 일부 브라우저에서 다운로드가 취소되지 않도록 object URL은 클릭 직후가 아니라 30초 뒤에 해제합니다.

---

## 3. 데이터 인코딩 형식

모든 빌더는 DOM에 접근하지 않는 순수 함수이며, `index.html` 스크립트 안의 `PURE-START`/`PURE-END` 구간에 모여 있습니다.

### 3.1 텍스트 / URL

- 텍스트: 공백만 있는 입력은 거부하고, 입력한 그대로 인코딩합니다.
- URL: `scheme://`이 없으면 `https://`를 붙입니다(`example.com` → `https://example.com`). `new URL()`로 파싱되는 http/https 주소만 허용합니다.

### 3.2 vCard (연락처)

이름은 필수이고 전화번호, 이메일, 조직은 값이 있을 때만 넣습니다. 줄바꿈은 CRLF이고, 값 안의 `\` `,` `;`와 줄바꿈은 RFC 6350 규칙대로 이스케이프합니다. `N:`은 구조화 필드입니다. 이름에 공백이 있으면 마지막 단어를 성으로 쓰고(`John Smith` → `N:Smith;John;;;`), 공백이 없으면 이름 전체를 성 자리에 넣습니다(`홍길동` → `N:홍길동;;;;`).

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

### 3.3 WiFi

```
WIFI:T:<WPA|WEP|nopass>;S:<ssid>;P:<password>;;
```

SSID와 비밀번호 안의 `\ ; , : "`는 앞에 `\`를 붙여 이스케이프합니다. 보안 유형이 `nopass`이면 `P:` 필드를 넣지 않습니다. SSID는 필수이고, WPA/WEP에서는 비밀번호도 필수입니다. 숨김 네트워크(`H:true`)는 지원하지 않습니다.

### 3.4 이메일 (mailto)

받는 사람은 필수이며 `x@y` 형식인지 확인합니다. 주소는 `encodeURIComponent`로 인코딩하되 `@`는 그대로 두고, 제목과 본문은 값이 있을 때만 `encodeURIComponent`로 넣습니다. 본문의 줄바꿈은 RFC 6068에 따라 `%0D%0A`로 바꿉니다.

```
mailto:a%2Bb@example.com?subject=%EB%AC%B8%EC%9D%98&body=line1%0D%0Aline2
```

---

## 4. QR 코드 스캔

### 4.1 html5-qrcode 설정

`new Html5Qrcode('reader').start({ facingMode: 'environment' }, { fps: 10, qrbox: { width: 250, height: 250 } }, onScanSuccess, () => {})`로 후면 카메라를 우선 사용합니다. 카메라를 고르거나 전환하는 UI는 없습니다.

### 4.2 상태 관리

스캐너 상태는 `idle → starting → scanning → stopping → idle` 순서로 바뀝니다.

- 시작 버튼은 클릭 즉시 비활성화되므로, 여러 번 눌러도 스캐너 인스턴스와 카메라 스트림은 하나만 생깁니다.
- `starting` 중에 중지를 요청하면(중지 버튼, 생성 탭으로 전환, 페이지 숨김) 플래그만 세워 두었다가 `start()`가 끝나는 즉시 카메라를 끕니다.
- `visibilitychange`(hidden)나 `pagehide`가 발생해도 카메라를 끕니다.
- `stop()`이 실패하면 오류 토스트를 보여 주고 상태를 초기화합니다.

### 4.3 오류 메시지

`describeCameraError()`가 오류 이름이나 메시지에 따라 안내 문구를 고릅니다.

| 원인 | 안내 |
|------|------|
| `NotAllowedError` | 권한 거부 |
| `NotFoundError` / `OverconstrainedError` | 카메라 없음 |
| `NotReadableError` | 다른 앱이 사용 중 |
| 보안 컨텍스트 아님 | HTTPS 필요 |
| 라이브러리 미로드 | 네트워크 확인 후 새로고침 |

### 4.4 결과 처리

라이브러리는 같은 코드를 매 프레임(약 10fps) 보고합니다. 앱은 첫 결과 하나만 처리하고 스캔을 멈추므로, 진동이나 토스트가 반복되지 않습니다. 결과는 화면에 표시하고 히스토리에 자동 저장합니다(6장 참고).

`detectContentType()`은 `http(s)://` 링크를 `url`로, `BEGIN:VCARD`, `WIFI:`, `mailto:`, `tel:`로 시작하는 값을 각각 해당 유형으로 분류하고, 나머지는 `text`로 처리합니다. 생성 탭에서는 `tel:` 유형을 만들 수 없고, 스캔 결과 분류에만 쓰입니다.

---

## 5. URL 안전 검사

`checkUrlSafety(url)`은 `{ level: 'safe' | 'warning' | 'danger', title, details[] }`를 돌려주는 단순한 휴리스틱입니다. 평판 DB나 네트워크 조회는 쓰지 않습니다.

| 검사 | 기준 | 결과 |
|------|------|------|
| 프로토콜 | `http:` | 주의 |
| 단축 URL | 호스트가 `bit.ly`, `tinyurl.com`, `t.co`, `goo.gl`과 같거나 그 하위 도메인(`*.t.co`) | 주의 |
| IP 주소 | 호스트 자체가 IPv4 주소이거나 `[IPv6]` | 주의 |
| 민감 키워드 | 호스트 또는 경로에 `login`, `signin`, `account`, `password`, `bank` 포함(쿼리는 제외) | 주의 |
| 사용자 정보 | `user@host` 형태(`urlObj.username`/`password`) | 주의 |
| 길이 | 200자 초과 | 주의 |
| 위험 TLD | `.tk`, `.ml`, `.ga`, `.cf`, `.gq` | 위험 |
| 파싱 실패 / http(s) 외 프로토콜 | | 위험 |

모든 검사를 호스트명 기준으로 하므로, `microsoft.com`처럼 이름에 `t.co`가 들어가는 도메인이나 경로·쿼리에 들어 있는 IP·`@`는 경고 대상이 아닙니다. 유니코드 유사 문자(호모그래프) 검사는 하지 않습니다.

"URL 열기"는 http/https 결과에만 표시되며, `window.open(url, '_blank', 'noopener,noreferrer')`로 엽니다. 결과가 `danger`이면 열기 전에 확인 창을 띄웁니다.

---

## 6. 히스토리 관리

### 6.1 저장

- 키: `localStorage['qr-scan-history']`. 형식은 `{ id, content, type, timestamp }` 배열이고 최대 50개까지 보관합니다.
- 스캔에 성공하면 자동으로 저장합니다. 같은 내용이 이미 있으면 새로 추가하지 않고 맨 위로 옮깁니다(`addToHistory`).
- 읽기는 `parseHistory()`가 맡습니다. JSON이 손상되었거나 배열이 아니면 빈 목록으로 시작하고, 앱은 정상적으로 뜹니다.
- 쓰기는 try/catch로 감쌉니다. 저장소가 가득 찼거나 차단된 경우 오류 토스트를 보여 줍니다.

### 6.2 CSV 내보내기

열은 `Type,Content,Timestamp`입니다. Excel이 UTF-8로 읽도록 BOM을 붙이고, 줄 끝은 CRLF입니다. 모든 셀을 따옴표로 감싸고 `"`는 `""`로 이스케이프하며, 셀 안의 줄바꿈은 그대로 둡니다. 수식 주입을 막기 위해 `=`, `+`, `-`, `@`, 탭, CR로 시작하는 값 앞에는 `'`를 붙입니다.

---

## 7. 보안 고려사항

- **XSS**: 스캔 결과는 `textContent`로 표시하고, 히스토리 목록은 `escapeHtml()`을 거쳐 렌더링합니다. 히스토리 버튼은 인라인 `onclick` 대신 이벤트 위임을 씁니다.
- **링크 열기**: http/https만 허용하고 `noopener,noreferrer`로 엽니다. 위험 등급이면 확인 창을 띄웁니다.
- **CSV**: 수식 주입 방지 접두사를 붙입니다(6.2).
- **카메라**: 탭 전환, 페이지 숨김, 페이지 이탈 시 스트림을 끕니다(4.2).

### 테스트

순수 함수(WiFi/vCard/mailto 빌더, 입력 검증, URL 안전 검사, CSV 이스케이프, 히스토리 파싱/중복 제거, SVG 생성)는 `PURE-START`~`PURE-END` 구간을 node에서 불러와 단위 테스트할 수 있습니다.

---

## 부록: QR 코드 사양

### A. 문자 용량 표

| 버전 | 오류 정정 | 숫자 | 영숫자 | 바이트 | 한자 |
|------|----------|------|--------|--------|------|
| 1 | L | 41 | 25 | 17 | 10 |
| 5 | L | 154 | 93 | 64 | 39 |
| 10 | L | 395 | 240 | 165 | 101 |
| 20 | L | 1,249 | 758 | 520 | 320 |
| 40 | L | 4,296 | 2,606 | 1,789 | 1,100 |

### B. 모듈 크기 권장

```
인쇄물:
- 스캔 거리 10cm: 최소 2mm 모듈
- 스캔 거리 30cm: 최소 5mm 모듈

화면:
- 일반 스마트폰: 최소 3px 모듈
- 고해상도 디스플레이: 최소 6px 모듈
```

---

## 참고 자료

1. **ISO/IEC 18004** - QR Code 국제 표준
2. **qrcode-generator** - https://github.com/kazuhikoarase/qrcode-generator
3. **html5-qrcode** - https://github.com/mebjas/html5-qrcode
4. **RFC 6350** - vCard 형식
5. **RFC 6068** - mailto URI 스키마

---

*이 문서는 QR Tool 프로젝트의 기술적 구현 세부사항을 설명합니다.*

