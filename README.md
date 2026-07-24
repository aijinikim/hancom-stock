# hancom-stock

Claude Code 플러그인 마켓플레이스.

## 포함 플러그인

| 플러그인 | 설명 |
| --- | --- |
| [`korea-stock-brief`](./korea-stock-brief-plugin) | 전날(직전 거래일) 코스피·코스닥·나스닥 지수를 수집·교차 검증해 카카오톡 '나에게 보내기'로 전송 |

## 설치

Claude Code에서:

```
/plugin marketplace add aijinikim/hancom-stock
/plugin install korea-stock-brief@hancom-stock
/reload-plugins
```

## 사용

```
/korea-stock-brief:korea-stock-brief
```

또는 자연어로: "전날 증시 요약해서 카카오톡으로 보내줘"

> 카카오톡 전송에는 PlayMCP(kakao) 커넥터 연결이 필요합니다.
