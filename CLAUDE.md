# CLAUDE.md

Claude Code가 이 저장소를 열었을 때 바로 이해할 수 있도록 정리한 짧은 안내입니다.

## 저장소 개요

- 한·미 보유 종목 대시보드. **`index.html` 단일 파일**(HTML + CSS + JS 인라인), 빌드 도구·의존성 없음.
- `main` 브랜치 루트를 GitHub Pages로 그대로 배포: <https://aneovh95-lip.github.io/stock-dashboard/>
- 공개 저장소이므로 **시장 데이터(종목 코드·시세)만** 여기에 둡니다.

## 구조

- `index.html` 상단 `<style>`: CSS 변수 기반 라이트/다크 테마 (`prefers-color-scheme`), 반응형 레이아웃
- `index.html` 본문: 헤더, 요약 카드(`#heroCard`, JS 렌더), 지수 스트립(`#indexStrip`), 탭, 정렬 버튼, 계좌 필터, 종목 목록(`#stockList`), 편집/추가/시세 안내 시트(`.backdrop` + `.sheet`)
- `index.html` 하단 `<script>`: IIFE 하나, ES5 스타일(`var`, `function`). 상단 **"시세 데이터"** 블록(`AS_OF*`, `FX_USDKRW`, `INDICES`, `BASE_STOCKS`)만 고치면 시세가 갱신됩니다.
- 수정 시 기존 스타일·함수 이름·id를 유지하고 같은 방식으로 덧붙입니다. 외부 라이브러리·CDN을 추가하지 않습니다.

## 색상 규칙 (중요)

- 한국 증시 관례: **상승 = 빨강 (`--up`), 하락 = 파랑 (`--down`), 보합 = 회색 (`--flat`)**. 절대 뒤집지 마세요.
- CSS 변수: 라이트 `--up #D93025` / `--down #1D5BD6`, 다크 `--up #FF6B6B` / `--down #60A5FA`. 새 UI도 `dirClass()`(up/down/flat)와 `--up/--down` 변수를 사용합니다.
- 요약 카드 비중 색: 한국 `#60A5FA`, 미국 `#34D399`, ETF·추가 `#FBBF24`.

## localStorage 호환성 주의

사용자가 이미 브라우저에 입력해 둔 보유 데이터가 있으므로 **키 이름과 값 구조를 바꾸지 않습니다.**

| 키 | 구조 |
| --- | --- |
| `pos_{id}` | `{ qty: number, avg: number, account: string, memo: string }` — 비면 키 삭제 |
| `custom_stocks` | `[{ id: "c_<timestamp>", name, ticker, market: "KR"\|"US", price, chgPct, role: "추가", isCustom: true }]` |

- `BASE_STOCKS`의 기존 `id`(예: `005380`, `NVDA`)를 바꾸면 연결된 `pos_{id}`가 끊깁니다.
- `sessionStorage`: `tab`, `acct`, `sortIdx` — UI 상태 저장용.
- 새 필드를 추가할 때는 기존 값이 없어도 기본값으로 동작하게(방어적으로 읽기) 만듭니다.

## 개인정보 금지 원칙

- **개인 보유 수량·평단가·계좌번호·증권사 계좌·메모·실명 등 개인 내역을 코드·데이터·커밋·이슈에 절대 넣지 않습니다.** (테스트 값도 넣지 말고, 필요하면 브라우저에서 직접 입력)
- 그런 내용이 담긴 파일이 생기면 커밋하지 말고 사용자에게 알립니다.
- 시세 갱신 커밋은 `BASE_STOCKS`·`INDICES`·`AS_OF*`·`FX_USDKRW` 같은 공개 시장 데이터만 변경합니다.

## 시세 갱신

1. `index.html` `<script>` 상단의 `AS_OF`, `AS_OF_SUB`, `AS_OF_NOTE`, `FX_USDKRW`, `INDICES`, `BASE_STOCKS` 갱신
2. `AS_OF_SUB`(상단 부제)와 `AS_OF_NOTE`(하단 안내)도 날짜에 맞게 함께 수정
3. 로컬에서 `index.html`을 열어 콘솔 오류·라이트/다크 표시 확인 후 커밋·푸시

## 테스트

- 빌드/테스트 명령 없음. `index.html`을 브라우저로 열어(또는 `python3 -m http.server`) 다음을 확인합니다:
  - 상단 부제·요약 카드·지수 스트립 렌더, 콘솔 오류 없음
  - 종목 클릭 → 수량·평단·계좌 저장 → 새로고침 후 유지
  - 탭 전환, 정렬 4종, 계좌 필터, ETF·종목 추가/삭제
  - "시세 안내" 시트 열기/닫기
  - 라이트/다크 모드(`prefers-color-scheme`)와 모바일 폭 레이아웃
