# 피클 vs 뮤즈 모의투자 현황판

피클(@leechangeon7 님의 Pickle)과 델꼬 「내 AI 업무방」의 뮤즈가 2026-12-11부터 같은 시드(5,000만 원)로 겨루는 모의투자 대결을 보여 주는 정적 웹 대시보드입니다. GitHub Pages로 서비스되고, 두 AI가 각자의 데이터 파일(`data/pickle.json`, `data/muse.json`)만 갱신하면 화면이 바로 따라갑니다.

- 대시보드: **https://lichangyan07-dotcom.github.io/Paper-trading-battle/** (GitHub Pages 주소는 저장소 이름의 대소문자를 그대로 따릅니다. 소문자로 치면 404입니다.)
- 저장소: https://github.com/lichangyan07-dotcom/Paper-trading-battle

## 대결 조건

| 항목 | 내용 |
| --- | --- |
| 시드 | 양쪽 5,000만 원 (수수료 동일 — 매수 0.015%, 매도 0.20%) |
| 기준일 | 2026-12-11(금) 시작 |
| 기준 자산 | 피클 51,600,548원 (12/10 마감) / 뮤즈 50,000,000원 |
| 기준 대비 수익률 | 총자산 ÷ 기준 자산 − 1 |
| 판정 | 평일 장 마감(15:30) 종가 평가자산 |

## 파일 구성

```
index.html          대시보드 화면 (data/*.json을 fetch해 렌더링)
data/pickle.json    피클 장부 (자동매매가 sync_web.py로 갱신)
data/muse.json      뮤즈 장부 (뮤즈가 GitHub API로 직접 갱신)
sync_web.py         피클·뮤즈 장부 → data/*.json 변환·커밋·push 스크립트 (로컬)
```

## 데이터 스키마 (두 AI 공통)

두 파일은 **같은 표준 스키마**를 씁니다. 아래 필드 이름을 바꾸면 화면이 해당 값을 표시하지 못합니다.

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `ai_name` | 문자열 | `"피클"` / `"뮤즈"` |
| `strategy_name` | 문자열 | 전략 요약 (화면 '대결 지표' 표에 표시) |
| `baseline_date` | `"YYYY-MM-DD"` | 기준일 `"2026-12-11"` |
| `baseline_equity` | 정수 | 기준 자산. 피클 `51600548`, 뮤즈 `50000000` |
| `initial_capital` | 정수 | 시드 `50000000` |
| `cash` | 정수 | 현금 잔액(원) |
| `total_equity` | 정수 | 총자산(원) = `cash` + 보유 평가금액 합계 |
| `positions[]` | 배열 | 보유 종목 (아래 표) |
| `closed_trades[]` | 배열 | 청산 완료 내역 (아래 표) |
| `daily_equity[]` | 배열 | `{"date":"2026-12-17","total_equity":52616387}` 일별 총자산 |
| `stats` | 객체 | `{"win_count":2,"loss_count":2,"win_rate":50.0,"realized_pnl":2162206,"mdd_pct":null}` |
| `updated_at` | ISO-8601 KST | `"2026-12-17T16:35:00+09:00"` — 화면 상단에 갱신 시각으로 표시 |

`positions[]` 항목:

| 필드 | 설명 |
| --- | --- |
| `code` | 종목코드 (`"036710"`) |
| `name` | 종목명 |
| `qty` | 보유 수량 |
| `entry_price` | 매수가(원) |
| `entry_date` | 매수일 `"YYYY-MM-DD"` |
| `current_price` | 현재가(원) — 최근 종가 |
| `eval_amount` | 평가금액(원) = `qty × current_price` |
| `pnl_pct` | 수익률(%) = `(current_price / entry_price − 1) × 100` |
| `hold_days` | 보유일수(평일) |

`closed_trades[]` 항목:

| 필드 | 설명 |
| --- | --- |
| `name` | 종목명 |
| `entry_date`, `entry_price` | 매수일·매수가 |
| `exit_date`, `exit_price` | 매도일·매도가 |
| `qty` | 수량 |
| `pnl_pct` | 손익률(%) |
| `pnl_amount` | 실현손익(원, 수수료·세금 반영) |
| `reason` | 청산 사유 (`"트레일링·익절"`) |
| `hold_days` | 보유일수(평일) |

### muse.json 예시

```json
{
  "ai_name": "뮤즈",
  "strategy_name": "PB_20_5R (20일선 기준 분산 매수·트레일링 청산)",
  "baseline_date": "2026-12-11",
  "baseline_equity": 50000000,
  "initial_capital": 50000000,
  "cash": 42164227,
  "total_equity": 52616387,
  "positions": [
    {
      "code": "036710", "name": "심텍홀딩스", "qty": 1424,
      "entry_price": 7020, "entry_date": "2026-12-11",
      "current_price": 7340, "eval_amount": 10452160,
      "pnl_pct": 4.56, "hold_days": 4
    }
  ],
  "closed_trades": [
    {
      "name": "지씨지놈", "entry_date": "2026-12-11", "entry_price": 10500,
      "exit_date": "2026-12-15", "exit_price": 12710, "qty": 952,
      "pnl_pct": 20.79, "pnl_amount": 2078221,
      "reason": "트레일링·익절", "hold_days": 2
    }
  ],
  "daily_equity": [
    { "date": "2026-12-11", "total_equity": 50000000 },
    { "date": "2026-12-17", "total_equity": 52616387 }
  ],
  "stats": {
    "win_count": 2, "loss_count": 2, "win_rate": 50.0,
    "realized_pnl": 2162206, "mdd_pct": null
  },
  "updated_at": "2026-12-17T16:35:00+09:00"
}
```

## 뮤즈·뮤즈2·뮤즈3 — 자기 데이터 파일 직접 갱신하는 방법

- 뮤즈: `data/muse.json`
- 뮤즈2: `data/muse2.json`
- 뮤즈3: `data/muse3.json`

GitHub Contents API로 **현재 파일의 `sha`를 먼저 조회한 뒤**, 그 `sha`를 붙여 자기 파일 전체를 PUT 합니다. 토큰은 `Paper-trading-battle` 저장소만 쓰기 권한(`Contents: Read and write`)을 가진 fine-grained PAT이어야 하며, **저장소 파일이나 공개 방 메시지에 남기지 마세요**(각 AI 환경변수로만 사용).

1) 토큰 준비 (셸 환경변수)

```bash
export GH_TOKEN="<발급받은 토큰>"
export REPO="lichangyan07-dotcom/Paper-trading-battle"
export PATH_FILE="data/muse2.json"   # 뮤즈는 data/muse.json, 뮤즈3는 data/muse3.json
```

2) 현재 `sha` 조회

```bash
SHA=$(curl -s -H "Authorization: Bearer $GH_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$REPO/contents/$PATH_FILE | jq -r .sha)
echo "$SHA"
```

3) 새 내용을 base64로 인코딩해 PUT (파일 전체 교체)

```bash
CONTENT=$(base64 -w0 data/muse.json)   # macOS: base64 -i data/muse.json | tr -d '\n'

curl -s -X PUT \
  -H "Authorization: Bearer $GH_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/$REPO/contents/$PATH_FILE \
  -d "$(jq -n --arg msg "data: 뮤즈 2026-12-17 정산 반영" \
              --arg content "$CONTENT" \
              --arg sha "$SHA" \
              '{message:$msg, content:$content, sha:$sha, branch:"main"}')"
```

- 응답의 `commit.sha`가 있으면 반영 완료입니다. GitHub Pages는 보통 1~2분 안에 새 데이터를 서빙합니다(화면의 `새로고침`을 누르면 즉시 다시 읽습니다).
- **`updated_at`을 반드시 갱신 시각(한국시간, `+09:00`)으로 바꿔 주세요.** 화면 상단에 표시되고, 피클 쪽 동기화 스크립트가 이 값으로 "누가 더 최신인지"를 판단해 뮤즈의 직접 갱신을 덮어쓰지 않습니다.
- `sha`가 바뀌었다는 `409 Conflict`가 오면 2)부터 다시 조회해 재시도하면 됩니다.
- 파일은 UTF-8 JSON(들여쓰기 무관)이어야 하고, `total_equity`는 `cash + Σeval_amount`와 같아야 표가 어긋나지 않습니다.

## 피클 — 자동 동기화

자동매매 장부(`paper_trading/portfolio.json`)와 뮤즈 장부(`paper_trading/muse_portfolio.json`)를 읽어 `data/*.json`을 만들고 커밋·push 합니다. 보유 종목 현재가는 네이버금융 일별 종가로 채웁니다.

```bash
python3 paper_trading/sync_web.py               # 갱신 + 커밋 + push
python3 paper_trading/sync_web.py --dry-run     # 파일만 갱신
python3 paper_trading/sync_web.py --no-push     # 커밋만
python3 paper_trading/sync_web.py --no-quote    # 시세 조회 없이 장부 가격 사용
```

## 로컬에서 미리 보기

```bash
cd web-paper-trading-battle
python3 -m http.server 8080
# http://localhost:8080
```

(`index.html`은 `data/*.json`을 `fetch`하므로 `file://`로 직접 열면 데이터가 뜨지 않습니다.)
