# TTML → SRT 자막 변환기 개발 보고서

## 1. 프로젝트 개요

**프로젝트명:** Subtitle-converter
**목적:** TTML(Timed Text Markup Language) 자막 파일을 SRT 포맷으로 변환
**스택:** 단일 HTML 파일 (서버 불필요, 순수 클라이언트 사이드)
**배치 위치:** `Subtitle-converter/` 또는 `subtitle-compare/public/tools/`

---

## 2. TTML 파일 분석

### 2.1 샘플 파일 구조

| 항목 | 값 |
|------|-----|
| 파일명 | `NCIS_002_FULL_2398_ko.ttml` |
| 언어 | `ko-KR` |
| 자막 수 | 약 895개 (`<p>` 태그 기준) |
| frameRate | `24` |
| frameRateMultiplier | `1000 1001` |
| **실제 FPS** | **24 × 1000/1001 = 23.976 fps** |
| timeBase | `media` |
| 타임코드 형식 | `HH:MM:SS:FF` (프레임 기반) |

### 2.2 TTML 핵심 요소

```xml
<tt ttp:frameRate="24" ttp:frameRateMultiplier="1000 1001" ttp:timeBase="media">
  <body>
    <div>
      <p begin="00:00:02:22" end="00:00:03:23">지미, 싫어</p>
      <p begin="00:00:28:18" end="00:00:30:06">- 어서<br/>- 지미</p>
    </div>
  </body>
</tt>
```

**주요 특징:**
- 타임코드가 **프레임 단위** (`HH:MM:SS:FF`) — 마지막 필드가 프레임 번호
- `<br/>` 태그로 줄바꿈 표현
- `region` 속성으로 자막 위치 지정 (after=하단, before=상단)
- XML 네임스페이스 `http://www.w3.org/ns/ttml` 사용 — **getElementsByTagNameNS() 필수**

### 2.3 SRT 출력 형식

```
1
00:00:02,918 --> 00:00:03,961
지미, 싫어

2
00:00:05,172 --> 00:00:06,214
지미
```

---

## 3. 핵심 로직: 프레임 기반 타임코드 → 밀리초 변환

### 3.1 FPS 결정 방식

**하이브리드: 자동 감지 + 사용자 오버라이드**

1. TTML 헤더의 `frameRate` / `frameRateMultiplier` 를 파싱하여 FPS 자동 감지
2. 감지된 FPS를 드롭다운 기본값으로 설정
3. 사용자가 언제든 수동으로 변경 가능
4. 헤더에 FPS 정보가 없으면 드롭다운에서 직접 선택

**이유:** 자동 감지만으로는 잘못된 메타데이터 대응 불가. 수동만으로는 24/23.976 혼동 시 43분 기준 ~1.5초 드리프트 발생. 하이브리드가 안전.

**지원 FPS 목록:**

| FPS | 용도 |
|-----|------|
| **23.976** | NTSC Film (가장 흔함) |
| **24.000** | True Film |
| **25.000** | PAL |
| **29.970** | NTSC Video |
| **30.000** | — |
| **60.000** | — |

### 3.2 타임코드 형식 자동 감지

| 패턴 | 형식 | 처리 |
|------|------|------|
| `HH:MM:SS:FF` | 프레임 기반 | FF / FPS → 밀리초 |
| `HH:MM:SS.mmm` | 밀리초 기반 | mmm 그대로 사용 |
| `HH:MM:SS;FF` | Drop-frame | FF / FPS → 밀리초 (DF 보정) |

### 3.3 타임코드 변환 공식

**프레임 기반 입력:** `HH:MM:SS:FF`
**출력:** `HH:MM:SS,mmm`

```
총 밀리초 = (HH×3600 + MM×60 + SS) × 1000 + round((FF / FPS) × 1000)
```

**예시 (23.976fps 기준):**

| TTML 타임코드 | 계산 과정 | SRT 타임코드 |
|--------------|----------|-------------|
| `00:00:02:22` | 22/23.976 = 0.9176s → 918ms | `00:00:02,918` |
| `00:01:22:19` | 19/23.976 = 0.7925s → 792ms | `00:01:22,792` |
| `00:43:34:21` | 21/23.976 = 0.8759s → 876ms | `00:43:34,876` |

### 3.4 변환 시 주의사항

- **프레임 번호 범위 검증:** FF 값이 `0 ≤ FF < ceil(FPS)` 범위인지 확인
  - 23.976fps → FF는 0~23
  - 29.97fps → FF는 0~29
- **범위 초과 시** 클램핑 + 경고 메시지
- **반올림 처리:** 밀리초 변환 시 `Math.round()` 사용
- **경계값:** 변환 후 밀리초가 999를 초과하면 초 단위로 올림 처리
- **XML 네임스페이스:** `getElementsByTagNameNS('http://www.w3.org/ns/ttml', 'p')` 사용 필수

---

## 4. 기능 명세

### 4.1 MVP 기능

| 기능 | 설명 |
|------|------|
| TTML 파일 업로드 | 드래그앤드롭 + 클릭 업로드, **복수 파일 벌크 임포트 지원** |
| FPS 자동 감지 + 수동 선택 | TTML 헤더에서 자동 감지 → 기본값 설정, 사용자가 오버라이드 가능 |
| TC 형식 자동 감지 | 프레임/밀리초/드롭프레임 자동 판별 |
| 프레임→밀리초 변환 | 위 공식 적용, 정밀 변환 |
| SRT 생성 및 다운로드 | 단일 파일: SRT 직접 다운로드 / 복수 파일: **ZIP으로 일괄 다운로드** |
| 미리보기 | 변환 결과 실시간 프리뷰 (자막 번호, 시간, 텍스트) |
| 메타 정보 표시 | 파일별 언어, 감지 FPS, 자막 수, TC 범위 등 표시 |

### 4.2 벌크 처리 UX

- 여러 TTML 파일을 한번에 드래그앤드롭 또는 파일 선택
- 선택한 FPS를 전체 파일에 일괄 적용
- 파일 목록에 각 파일의 자막 수, 감지 FPS 표시
- 개별 다운로드 + 전체 ZIP 다운로드 버튼 제공
- JSZip CDN 차단 시 개별 다운로드로 자동 폴백

### 4.3 자막 텍스트 처리

- `<br/>` → SRT 줄바꿈 (`\n`)으로 변환
- HTML 엔티티 디코딩
- 스타일링 태그 무시 (텍스트만 추출)
- 빈 자막 행 스킵
- region 정보는 SRT에서 지원하지 않으므로 무시 (하단 기본)

---

## 5. 기술 아키텍처

### 단일 HTML 파일 구조

```
ttml-to-srt-converter.html (단일 파일)
├── <style>       — UI 스타일 (gts-excel-converter.html 패턴 참고)
├── <body>        — 업로드 영역, FPS 선택, 파일 목록, 미리보기, 다운로드
└── <script>
    ├── parseTtmlFile(xmlString)    — TTML XML 파싱 (NS 처리)
    ├── detectTcFormat(tcString)    — TC 형식 자동 감지
    ├── extractFpsFromTtml(doc)     — TTML 헤더에서 FPS 추출
    ├── frameTcToMs(tc, fps)        — 프레임 TC → 밀리초
    ├── msTcToMs(tc)                — 밀리초 TC → 밀리초
    ├── msToSrtTc(ms)               — 밀리초 → SRT TC 문자열
    ├── generateSrt(subtitles, fps) — SRT 전체 문자열 생성
    ├── handleBulkDownload(files)   — ZIP 생성 + 다운로드
    └── selfTest()                  — console.assert() 검증
```

### 의존성

- **JSZip** (CDN) — 벌크 ZIP 다운로드용. CDN 차단 시 개별 다운로드로 폴백.

### 핵심 함수 설계

```javascript
// TTML 네임스페이스 처리
const TTML_NS = 'http://www.w3.org/ns/ttml';
const TTP_NS = 'http://www.w3.org/ns/ttml#parameter';

function parseTtmlFile(xmlString) {
  const parser = new DOMParser();
  const doc = parser.parseFromString(xmlString, 'text/xml');
  const pElements = doc.getElementsByTagNameNS(TTML_NS, 'p');
  // ...
}

// FPS 자동 감지
function extractFpsFromTtml(doc) {
  const tt = doc.getElementsByTagNameNS(TTML_NS, 'tt')[0];
  const frameRate = parseInt(tt?.getAttributeNS(TTP_NS, 'frameRate'));
  const multiplier = tt?.getAttributeNS(TTP_NS, 'frameRateMultiplier');
  if (frameRate && multiplier) {
    const [num, den] = multiplier.split(' ').map(Number);
    return frameRate * (num / den); // 24 * 1000/1001 = 23.976
  }
  return frameRate || null;
}

// TC 변환
function frameTcToMs(tc, fps) {
  const [hh, mm, ss, ff] = tc.split(/[:;]/).map(Number);
  return (hh * 3600 + mm * 60 + ss) * 1000 + Math.round((ff / fps) * 1000);
}

function msToSrtTc(ms) {
  const h = Math.floor(ms / 3600000);
  const m = Math.floor((ms % 3600000) / 60000);
  const s = Math.floor((ms % 60000) / 1000);
  const mil = ms % 1000;
  return `${pad(h)}:${pad(m)}:${pad(s)},${pad3(mil)}`;
}
```

---

## 6. 개발 계획

| 단계 | 내용 | 비고 |
|------|------|------|
| 1 | HTML 기본 구조 + CSS (gts-excel-converter 패턴) | UI 프레임 |
| 2 | TC 변환 핵심 함수 + selfTest() | **최우선** |
| 3 | TTML XML 파서 (NS 처리, FPS 감지) | getElementsByTagNameNS |
| 4 | SRT 생성기 | |
| 5 | 파일 업로드 + 벌크 처리 + ZIP 다운로드 | JSZip CDN |
| 6 | 미리보기 테이블 + 메타 정보 표시 | |
| 7 | 엣지케이스 처리 + 샘플 TTML 검증 | |

---

## 7. 리스크 및 고려사항

1. **TTML 포맷 다양성:** EZConvert 외 다른 도구에서 생성된 TTML은 타임코드 형식이 다를 수 있음. 프레임/밀리초/드롭프레임 3가지 형식 자동 감지로 대응.
2. **XML 네임스페이스:** TTML은 NS를 사용하므로 `getElementsByTagNameNS()` 필수. `querySelector('p')`는 NS 문서에서 실패할 수 있음.
3. **Drop-frame TC:** 29.97fps에서 DF TC(`HH:MM:SS;FF`)는 프레임 번호 건너뛰기 체계. 기본 공식으로 처리하되, DF 특유의 프레임 번호 스킵은 실무에서 드물어 우선 기본 변환 적용.
4. **UTF-8/BOM:** TTML은 UTF-8, SRT도 UTF-8로 출력.
5. **JSZip CDN 차단:** 방송국 내부망 등 제한 환경에서 CDN 접근 불가 시, 개별 SRT 다운로드로 자동 폴백.
6. **대용량 파일 처리:** 전부 클라이언트 사이드 처리. 900개 자막 XML 파싱 + 변환 ~수십ms. 수천 개 자막, 벌크 수십 파일도 문제없음.

---

## 8. NOT in scope

| 항목 | 이유 |
|------|------|
| SRT → TTML 역변환 | 현재 요구사항 아님 |
| 서버사이드 처리 | 클라이언트 전용 충분 |
| 스타일링(italic/bold) 보존 | 텍스트만 추출으로 결정 |
| tickRate / offset time 형식 | EZConvert에서 사용 안 함 |
| span 레벨 별도 타이밍 | 샘플에 없음, 필요시 추가 |
| Vercel 배포 | 단일 HTML로 불필요 |

---

## GSTACK REVIEW REPORT

| Review | Trigger | Why | Runs | Status | Findings |
|--------|---------|-----|------|--------|----------|
| CEO Review | `/plan-ceo-review` | Scope & strategy | 0 | — | — |
| Codex Review | `/codex review` | Independent 2nd opinion | 0 | — | — |
| Eng Review | `/plan-eng-review` | Architecture & tests (required) | 1 | CLEAR | 2 issues, 0 critical gaps. Scope reduced: 12 files → 1 file |
| Design Review | `/plan-design-review` | UI/UX gaps | 0 | — | — |

**OUTSIDE VOICE:** Claude subagent ran. 7 findings, 2 adopted (FPS auto-detect hybrid, XML namespace handling). 5 noted for reference.
**UNRESOLVED:** 0
**VERDICT:** ENG CLEARED — ready to implement
