# 보유 종목 대시보드 (stock-dashboard)

한국·미국 보유 종목과 관심 종목을 한 화면에서 보는 **단일 HTML 파일 정적 대시보드**입니다.
서버도 빌드 도구도 없이 브라우저에서 `index.html` 하나만 열면 바로 동작합니다.

- 공개 사이트(GitHub Pages): <https://aneovh95-lip.github.io/stock-dashboard/>
- 저장소: <https://github.com/aneovh95-lip/stock-dashboard>

## 주요 기능

- **요약 카드**: 입력한 수량·평단가·환율로 총 평가금액(원화), 평가손익·수익률, 한국/미국/ETF 비중을 자동 계산
- **시장 지수 스트립**: 코스피, 코스닥, 원/달러, 다우존스, S&P 500, 나스닥, 반도체(SOX), 미 10년물, WTI, VIX
- **탭**: 전체 / 한국장 / 미국장 / ETF·추가
- **계좌 칩·계좌 필터**: 종목별 증권사·계좌를 입력하면 계좌별로 모아 보기
- **종목 편집 시트**: 보유 수량, 평균 단가, 계좌, 메모 입력 → 수익률·평가손익 자동 계산
- **정렬**: 등락률순 / 수익률순 / 평가액순 / 이름순
- **ETF·종목 추가/삭제**: 직접 입력한 종목은 현재가를 직접 수정
- **라이트·다크 모드**: `prefers-color-scheme`에 따라 자동 전환
- **반응형 레이아웃**: 모바일(하단 시트) ~ 데스크톱(가운데 정렬, 최대 780px)
- **시세 안내 시트**: 상단 "시세 안내" 버튼으로 시세 기준일과 업데이트 방법 확인

> 한국 증시 관례를 따라 **상승은 빨강, 하락은 파랑**입니다.

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (HTML + CSS + JS가 모두 들어 있는 단일 파일) |
| `README.md` | 이 문서 |
| `CLAUDE.md` | Claude Code가 저장소를 열었을 때 참고하는 요약 규칙 |
| `.gitignore` | OS/편집기/로컬 환경 파일 제외 |

## 로컬에서 실행하기

`index.html`은 외부 리소스에 의존하지 않으므로 파일을 더블클릭해 열어도 됩니다.
로컬 서버로 확인하려면:

```bash
# 저장소 루트에서
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 접속
```

## GitHub Pages 배포

이 저장소는 별도 빌드 없이 `main` 브랜치 루트를 그대로 배포합니다.

1. 저장소 **Settings → Pages**로 이동
2. **Build and deployment → Source**: `Deploy from a branch`
3. **Branch**: `main` / 폴더 `/ (root)` 선택 후 **Save**
4. 1~2분 뒤 <https://aneovh95-lip.github.io/stock-dashboard/> 에서 확인

명령줄에서 같은 설정을 하려면:

```bash
gh api -X POST repos/aneovh95-lip/stock-dashboard/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

## 시세 갱신 방법

모든 시세 데이터는 `index.html` 아래 `<script>` 맨 위 **"시세 데이터"** 블록 한 곳에 모여 있습니다.

```js
var AS_OF = '2026-12-24';                                  // 기준일 (YYYY-MM-DD)
var AS_OF_SUB = '2026-12-24 마감 기준 (12/25 성탄절 휴장)';  // 상단 부제
var AS_OF_NOTE = '한국 KRX 2026-12-24 / 미국 2026-12-24 조기 폐장'; // 하단 안내
var FX_USDKRW = 1335.4;                                    // 원/달러 환율

var INDICES = [
  { name: '코스피', val: '5,246.43', chg: 0.44 },          // val: 표시 문자열, chg: 등락률(%)
  ...
];

var BASE_STOCKS = [
  { id: '005380', name: '현대차', ticker: '005380', market: 'KR', price: 326500, chgPct: 3.16, role: '보유' },
  ...
];
```

- `BASE_STOCKS[].price`: 현재가 — 한국 `KR`은 원, 미국 `US`는 달러
- `BASE_STOCKS[].chgPct`: 전일 대비 등락률(%) — 양수 상승(빨강), 음수 하락(파랑)
- `BASE_STOCKS[].role`: `'보유'` 또는 `'관심'`
- `BASE_STOCKS[].id`: `pos_{id}` 로컬 저장 키에 쓰이므로 **기존 종목의 id는 바꾸지 마세요**
- 요약 카드의 기본 지수(코스피·나스닥·원/달러)는 `INDICES`에서 이름으로 찾아 표시하고, 보유/관심 종목 수는 `BASE_STOCKS`의 `role`에서 계산합니다.

수정 후 저장소에 푸시하면 GitHub Pages에 1분 안팎으로 반영됩니다.
Claude Code에게 "보유 종목 대시보드 시세를 최신 마감가로 업데이트해 줘"라고 맡겨도 됩니다.

## 데이터 저장 (localStorage / sessionStorage)

개인 보유 내역은 **브라우저에만** 저장되며 저장소에는 올라가지 않습니다.
GitHub Pages에서는 도메인(`aneovh95-lip.github.io`) 기준으로 저장되므로 기기·브라우저마다 따로 유지됩니다.

### localStorage

| 키 | 값 |
| --- | --- |
| `pos_{id}` | 해당 종목의 보유 정보 JSON. 예: `{"qty":10,"avg":320000,"account":"키움증권","memo":"분할 매수"}` |
| `custom_stocks` | 사용자가 추가한 ETF·종목 배열 JSON |

`pos_{id}` 필드:

| 필드 | 형 | 설명 |
| --- | --- | --- |
| `qty` | number | 보유 수량 (주) |
| `avg` | number | 평균 단가 (한국 원 / 미국 달러) |
| `account` | string | 증권사·계좌 이름 (예: `키움증권`, `ISA`) |
| `memo` | string | 메모 |

모든 값이 비어 있으면 해당 `pos_{id}` 키는 삭제됩니다.

`custom_stocks` 배열 항목:

```json
{
  "id": "c_1766712345678",
  "name": "TIGER 미국S&P500",
  "ticker": "360750",
  "market": "KR",
  "price": 19850,
  "chgPct": 0,
  "role": "추가",
  "isCustom": true
}
```

- `id`는 `c_` + 타임스탬프로 생성되며, 보유 정보는 같은 `pos_{id}` 키에 저장됩니다.
- 직접 추가한 종목은 `chgPct`가 `0`이면 등락률 대신 "직접 입력"으로 표시됩니다.

### sessionStorage

| 키 | 값 |
| --- | --- |
| `tab` | 선택한 탭 (`all` / `KR` / `US` / `ETF`) |
| `acct` | 선택한 계좌 필터 (없으면 `all`) |
| `sortIdx` | 정렬 모드 인덱스 (`0`~`3`) |

## 주의 사항

- 이 저장소는 **공개** 저장소입니다. 종목 코드·시세 같은 시장 데이터만 커밋하고, 개인의 보유 수량·평단가·계좌번호·메모는 절대 코드나 커밋에 넣지 마세요.
- 시세는 정적 데이터입니다. 실시간 시세가 아니며 투자 판단의 참고용입니다.
- Pretendard 글꼴은 별도로 불러오지 않고, 없으면 시스템 글꼴로 표시됩니다.
