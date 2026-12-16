# 2026 KW OSS 다른 팀 기여

다른 팀 저장소에 **이슈 1개**와 **그 이슈를 해결하는 PR 1개**를 보내고, 이 저장소에 **기여 보고서**를 이슈로 올립니다. 각자 하는 개인 과제입니다.

> **마감: 12/19(토) 23:59** 이슈, PR, 보고서를 모두 올립니다.

## 할 일

| 순서 | 어디에 | 무엇을 |
|---|---|---|
| 1 | 아래 표에서 | 기여할 팀을 고릅니다. **자기 팀만 아니면 자유입니다.** |
| 2 | 그 팀 저장소 | **이슈**를 올립니다. 무엇이 문제인지(또는 무엇이 있으면 좋은지), 어떻게 고칠지 적습니다. |
| 3 | 그 팀 저장소 | fork 해서 고친 뒤 **PR**을 보냅니다. PR 본문에 `Closes #이슈번호` 를 적습니다. |
| 4 | 이 저장소 | [**기여 보고서**](https://github.com/kw-hdi-lab/oss2026-contribution/issues/new/choose)를 이슈로 올립니다. |

- **오타·공백만 고치는 것은 기여로 보지 않습니다.** 배포된 앱을 직접 써 보고 찾은 버그, 빠진 입력 검사, 테스트 추가, README 실행 방법 보강처럼 실제로 쓸모 있는 변경을 고릅니다.
- 이슈를 올리기 전에 그 팀의 열린 이슈를 훑어보고, 같은 내용이 이미 있으면 다른 것을 고릅니다.
- `.env` 나 API 키는 커밋하지 않습니다.

## 팀 목록

| 조 | 주제 | 저장소 | 배포 |
|---|---|---|---|
| 1 | 커리트리: 나만의 전공 설계 도우미 | [central324/CurriTree](https://github.com/central324/CurriTree) | [열기](https://curritree-oregon.onrender.com) |
| 2 | 만날지도: 약속 조율 플랫폼 | [bagjibin011-max/mannalZIDO](https://github.com/bagjibin011-max/mannalZIDO) | [열기](https://mannalzido.onrender.com) |
| 3 | 할래말래: 팀 프로젝트 역할 분배 서비스 | [Heetaeeee/hallae-mallae](https://github.com/Heetaeeee/hallae-mallae) | [열기](https://hallaemallae.duckdns.org) |
| 4 | 줍줍: 자연어 기반 분실물 매칭 서비스 | [lym0309/zupzup](https://github.com/lym0309/zupzup) | [열기](https://zupzup-ten.vercel.app) |
| 5 | 속닥: AI 기반 익명 의견 수렴·의사결정 서비스 | [Eine0322/oss-team5-sokdak](https://github.com/Eine0322/oss-team5-sokdak) | [열기](https://sokdak.onrender.com) |
| 6 | 모임 장소 추천: 조별과제 공강·장소 추천 웹 앱 | [rlaxodlf/oss-Service-for-Recommending-Meeting-Locations](https://github.com/rlaxodlf/oss-Service-for-Recommending-Meeting-Locations) | [열기](https://oss-service-for-recommending-meeting.onrender.com) |
| 7 | 대식이: 광운대 주변 밥집 기록 지도 | [cjs1004ounds/oss-team07-daesik](https://github.com/cjs1004ounds/oss-team07-daesik) | [열기](https://daesik.duckdns.org) |
| 8 | ROUTE: 등굣길 경로 퍼즐 게임 | [Gyu-MinKim/ROUTE](https://github.com/Gyu-MinKim/ROUTE) | [열기](https://startech1.kro.kr) |
| 9 | 모아씀: 룸메이트 공동 비용 정산·냉장고 관리 | [leejhy0542/oss-team09](https://github.com/leejhy0542/oss-team09) | [열기](https://oss-team09.onrender.com) |
| 10 | 카페인 수면 다이어리: 오늘 밤 남을 카페인 계산 | [windstar1478/Caffeine_Diary](https://github.com/windstar1478/Caffeine_Diary) | [열기](https://caffeine-diary.onrender.com) |

onrender.com 주소는 처음 열 때 30초쯤 걸릴 수 있습니다.

## fork로 PR 보내기

다른 팀 저장소에는 push 권한이 없으므로, 내 계정에 복사본(fork)을 만들어 거기에 push 한 뒤 원래 저장소로 PR을 보냅니다. 6주차 PR과 다른 점은 이것뿐입니다.

1. 그 팀 저장소 오른쪽 위 **Fork** → **Create fork**
2. 내 fork 를 clone 하고 브랜치를 만듭니다.
   ```
   git clone https://github.com/<내 아이디>/<저장소 이름>.git
   cd <저장소 이름>
   git checkout -b fix-empty-input
   ```
3. 고치고, 실행해서 확인한 뒤 커밋하고 push 합니다.
   ```
   git add .
   git commit -m "빈 입력일 때 오류 메시지 표시"
   git push origin fix-empty-input
   ```
4. 내 fork 페이지에 뜨는 **Compare & pull request** 를 누릅니다. **base repository 가 원래 팀 저장소**인지 확인하고 PR 을 만듭니다.

## 기여 보고서

[Issues → New issue → 기여 보고서](https://github.com/kw-hdi-lab/oss2026-contribution/issues/new/choose)에서 양식대로 씁니다. 한 사람이 하나만 올립니다.

- 제목: `[기여] 3조 → 7조` 처럼 내 조와 기여한 조
- 내용: 이슈 링크, PR 링크, 무엇을 왜 바꿨는지 몇 줄
- 이름과 학번은 적지 않습니다. GitHub 아이디로 확인합니다.

## 판정

- 마감까지 **이슈, PR, 보고서가 모두 있으면** 기여 1건으로 인정합니다.
- **머지 여부는 보지 않습니다.** 받는 팀이 머지하지 않아도 불이익은 없습니다.

## 기여를 받는 팀에게

받은 이슈와 PR에 댓글로 의견을 남겨 주세요. 머지할지는 팀이 정합니다.
