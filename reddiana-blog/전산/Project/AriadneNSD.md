---
title: AriadneNSD - NS 차트 편집기
description: 코드라는 미궁을 지나는 실, Claude Code와 함께 만든 NS 차트 편집기
categories:
  - NS차트
  - Claude Code
  - 프로젝트
publish: true
permalink: 2026.1213.1306.37
date: 2026-12-13
---
<p align="center" style="text-align:center">
<img src="../../asset/AriadneNSD/2026-10-10-logo-aegean-lady-rounded.svg" width="144" style="display:block;margin:0 auto 12px">
<img src="../../asset/AriadneNSD/2026-10-11-wordmark-n1-warm-grey.svg" width="390" style="display:block;margin:0 auto">
</p>

**[AriadneNSD](https://ariadnensd.com/)** 는 NS 차트([Nassi–Shneiderman Diagram](https://en.wikipedia.org/wiki/Nassi%E2%80%93Shneiderman_diagram))를 그리는 편집기다. 2026년 10월에 빈 저장소에서 시작해 지금은 웹 베타, Claude 스킬, Obsidian 플러그인까지 나왔다.

- 바로 써 보기: **https://ariadnensd.com/** (설치 없음, 무료)
- 사용법: https://ariadnensd.com/manual/ko/
- 알고리즘 갤러리: https://ariadnensd.com/gallery/ko/
- 소스: https://github.com/reddiana/AriadneNSD
- 문서: https://ariadnensd.com/about/ko 

<img src="../../asset/AriadneNSD/2026-11-02-readme-dijkstra.ns.svg" width="300"> <img src="../../asset/AriadneNSD/2026-11-02-readme-merge-sort.ns.svg" width="286">

*AriadneNSD로 그린 NS 차트: 다익스트라 최단 경로(왼쪽)와 병합 정렬(오른쪽)*

# NS 차트란 무엇인가

순서도처럼 알고리즘을 그림으로 나타내는 방법인데, 화살표가 없다. 순차 · 분기 · 반복을 상자 안에 상자를 넣는 식으로 그린다. 그래서 `goto` 같은 흐름은 아예 그릴 수가 없고, 그려진 그림은 저절로 구조적 프로그래밍이 된다. 코드의 뼈대를 한눈에 보여 주기 좋다.

말로 하는 것보다 보는 게 빠르다. 오래된 아스키아트 순서도 "Does the Darn Thing work?"를 AriadneNSD에서 키보드로 NS 차트로 옮겨 본 43초짜리 쇼츠다. 화살표가 얽혀 복잡해 보이던 순서도가 NS 차트로 옮기니 정리가 됐다.

![](https://www.youtube.com/watch?v=1ayU9sVtmKw)

*영상이 안 보이면: [YouTube Shorts에서 보기](https://youtube.com/shorts/1ayU9sVtmKw)*

무엇보다 플로우차트보다 지면을 작게 차지하기 때문에 복잡하고 커다란 로직을 표현하는데 훨씬 적합하다.
[Same Logic, Half the Page. The overlooked case for… | by Seil Suh | Dec, 2026 | Medium](https://medium.com/@reddiana/same-logic-half-the-page-d1394c9e1ee0)
# 무엇이 다른가

## Claude가 NS 차트를 그려 준다

다른 NS 차트 도구와 가장 크게 다른 점이다. AriadneNSD는 **Claude 스킬**을 함께 낸다. 스킬을 설치해 두면 Claude와 대화하다가 이렇게 말하기만 하면 된다.

- "이 함수를 NS 차트로 그려 줘" → 코드를 읽고 NS 차트로 옮긴다.
- "퀵 정렬을 NS 차트로 설명해 줘" → 알고리즘을 다이어그램으로 그려 준다.
- `.ns.svg` 파일이나 공유 링크를 건네며 "이거 설명해 줘", "여기에 예외 처리 넣어 줘" → 받은 다이어그램을 읽고, 설명하고, 고친다.

결과는 `.ns.svg` 파일과 공유 링크로 준다. 파일은 저장소나 문서에 바로 넣으면 그림으로 보이고, 링크를 누르면 웹 편집기에서 열려서 손으로 더 다듬을 수 있다. 한 번 설치하면 따로 부르지 않아도 NS 차트 이야기가 나오면 Claude가 알아서 쓴다.

그리기 귀찮아서 미뤄 두던 설계 문서의 다이어그램, 남이 짠 복잡한 함수의 흐름 파악을 이제 대화 한 줄로 끝낼 수 있다. 설치 방법은 아래 [[#Claude 스킬 (베타)]]에 있다.

## 저장 파일은 다이어그램 데이터를 품은 SVG다

보통 다이어그램 도구는 파일이 둘로 나뉜다. 편집기에서 여는 원본 파일과, 문서에 붙이려고 따로 내보낸 PNG · SVG 그림. 원본을 고치면 그림을 다시 내보내야 하고, 그러다 보면 둘이 어긋난다.

AriadneNSD의 저장 파일(`.ns.svg`)은 이 둘을 한 파일에 담는다.

- **겉은 평범한 SVG 그림이다.** 브라우저, GitHub README, 블로그, Obsidian 어디에 넣어도 그대로 그림으로 보인다. 위의 두 그림도 저장 파일을 이 블로그에 그대로 넣은 것이다.
- **속에는 다이어그램 데이터가 들어 있다.** SVG의 `<metadata>` 요소 안에 블록 구조를 JSON으로 넣어 둔다. 그림을 보여 주는 쪽은 이 부분을 무시하니 화면에는 영향이 없다.
- **그래서 같은 파일을 편집기로 열면 다시 고칠 수 있다.** 편집기는 그림을 해석하는 게 아니라 `<metadata>`의 JSON을 읽어 다이어그램을 되살린다.

```xml
<svg xmlns="http://www.w3.org/2000/svg" ...>
  <metadata>
    <ans:document xmlns:ans="https://github.com/reddiana/AriadneNSD" version="3"><![CDATA[
{ "format": "ariadne-nsd", "version": 3, "diagrams": [ ... 블록 구조 ... ] }
    ]]></ans:document>
  </metadata>
  <g class="ans-render"> ... 화면에 보이는 그림 ... </g>
</svg>
```

그림 따로, 편집용 원본 따로 챙길 필요가 없다. draw.io의 Obsidian 플러그인이 SVG 안에 다이어그램 정보를 넣는 방식을 보고 마음에 들어서 가져왔다.

그 밖에

- 서버 없이 내 컴퓨터의 파일에 바로 저장한다 (Chrome · Edge. Firefox · Safari는 내려받기)
- 공유 URL로 다이어그램을 링크 하나로 보낼 수 있다
- Structorizer 파일(`.nsd`)을 열고, 그 형식으로 내보낼 수도 있다
- 접기, Method로 빼기, 호출 블록 펴 보기, 구문 강조, 테마, 고대비 화면을 지원한다
- PNG · PDF로 내보내고 인쇄할 수 있다

## 다양한 방법으로 편집한다

마우스로도, 키보드로도 편집할 수 있다. 편한 걸 골라 쓰면 된다.

- **마우스 드래그:** 툴바의 블록 아이콘을 블록 위에 끌어다 놓으면 그 블록을 감싼다.
- **우클릭 메뉴:** 블록에서 우클릭하면 그 자리에서 할 수 있는 명령이 뜬다.
- **툴바 아이콘:** 아이콘을 클릭하면 아래에 삽입, `Shift`+클릭하면 위에 삽입, `Ctrl`+클릭하면 감싸기.
- **Vi 키:** Vi에 익숙한 사람이면 마우스에 손을 댈 필요 없이 키보드만으로 아주 빠르게 다이어그램을 그릴 수 있다. 머릿속에 있는 흐름이 손가락을 거쳐 그대로 화면에 그려진다. 키를 정할 때마다 "Vim에서 이 키가 실제로 어떻게 움직이나"를 먼저 보고 맞췄다.

| 하고 싶은 것 | 키 |
| --- | --- |
| 이동 | `h` `j` `k` `l`, `gg` / `G`, `{` `}` |
| 아래 / 위에 처리 블록 넣고 바로 입력 | `o` / `O` |
| 다른 종류 블록 넣기 | `a` / `A` + 종류 글자 |
| 텍스트 고치기 / 새로 쓰기 | `i` / `cc` |
| 영역 선택 | `v`, `V` |
| 복사 / 잘라내기 / 붙여넣기 | `yy` / `dd` / `p` `P` |
| 감싸기 / 풀기 (vim-surround처럼) | `s` + 종류 글자 / `ds` |
| 접기 · 펴기 | `za`, `zo`, `zc` |
| 호출하는 Method로 가기 | `gd` |
| 실행 취소 / 다시 하기 | `u` / `Ctrl`+`R` |

Vi를 모르는 사람을 위해 표준 키(방향키, `Ctrl`+`C` · `Ctrl`+`V` · `Ctrl`+`Z` 같은)도 그대로 다 된다. 전체 키 목록은 편집기에서 `?`를 누르면 나온다.

같은 힙 정렬을 두 방법으로 그려 본 쇼츠다. 키보드로는 44초, 마우스로는 1분 13초 걸렸다.

**키보드(Vi 키)로 작성하기**

![](https://www.youtube.com/watch?v=3GU7OnKvWCo)

**마우스로 작성하기**

![](https://www.youtube.com/watch?v=5xz39CizJhE)

*영상이 안 보이면: [키보드](https://youtube.com/shorts/3GU7OnKvWCo) · [마우스](https://youtube.com/shorts/5xz39CizJhE) 쇼츠에서 보기*

# 어디서 쓸 수 있나

## 웹 (베타)

https://ariadnensd.com/ 에서 바로 쓴다. 사이트는 쿠키 없이 방문 수만 센다.

## Claude 스킬 (베타)

Claude에게 "이 함수를 NS 차트로 그려 줘"라고 하면 `.ns.svg` 파일과 공유 링크를 만들어 준다. 코드를 다이어그램으로 옮기고, 받은 다이어그램을 읽고 고치기도 한다. 한 번 설치하면 따로 부르지 않아도 Claude가 알아서 쓴다.

Claude Code에서는

```sh
claude plugin marketplace add reddiana/AriadneNSD
claude plugin install ariadne-nsd@ariadne-nsd
```

claude.ai에서는 플러그인 화면에서 추가 › 마켓플레이스 추가 › 저장소에서 추가를 고르고 `reddiana/AriadneNSD`를 넣는다. 자세한 건 [사용법의 AI 꼭지](https://ariadnensd.com/manual/ko/#claude-skill)에 있다.

## Obsidian 플러그인 (베타)

볼트의 `.ns.svg` 파일을 웹과 똑같은 편집기로 열고, 고치면 알아서 저장한다. 노트에 새 다이어그램을 넣을 수도 있다. 데스크톱 Obsidian 1.8.7 이상.

1. 커뮤니티 플러그인에서 [BRAT](https://github.com/TfTHacker/obsidian42-brat)를 설치하고 켠다.
2. 명령 팔레트에서 "BRAT: Add a beta plugin for testing"을 실행하고 `reddiana/AriadneNSD`를 넣는다.
3. 버전은 `0.1.0`을 고른다. (버전을 안 정하면 웹 Release를 골라 설치에 실패한다)
4. 커뮤니티 플러그인 목록에서 AriadneNSD를 켠다.

## 앞으로

웹 1.0을 다듬은 뒤 Obsidian 커뮤니티 플러그인 등록, 데스크톱 앱, 그 뒤로 Google Drive 연동, Confluence 앱, IDE 플러그인(VSCode · IntelliJ)까지 생각하고 있다. 유료는 Confluence 앱 하나뿐이고 나머지는 1.0 뒤에도 계속 무료다.

# Claude Code 초보자가 만들었다

나는 20년 넘게 백엔드를 해 온 아키텍트지만, 프론트엔드는 처음이고 Claude Code도 이 프로젝트로 처음 써 봤다. 그래서 이 프로젝트는 앱이기도 하지만 **AI와 함께 처음 해 보는 일을 끝까지 해 본 기록**이기도 하다.

- 요구사항부터 UX · 아키텍처 · 기본 설계까지 문서로 먼저 썼다. 첫날은 요구사항 약 60개, ADR 11건, 코드 0줄이었다.
- 말로 견주기 어려운 건 시안을 여러 개 그려 놓고 골랐고, 버릴 프로토타입으로 요구사항을 시험해 봤다.
- 그 설계대로 코드를 새로 짜서 11월 2일에 첫 판(v0.1)을 냈고, 11월 21일 웹 베타, 11월 22일 Claude 스킬, 12월 9일 Obsidian 플러그인을 냈다.

결정마다의 근거(ADR · DR), 세션마다 나눈 대화, 겪은 실수까지 저장소에 다 남겨 두었다. 누구라도 따라가 보며 "나도 해 볼 수 있겠다" 싶으면 좋겠다.

- 설계 문서와 배운 것: https://ariadnensd.com/about/ko
- 여정 타임라인과 Claude Code 배움 기록: 저장소의 [`diary/`](https://github.com/reddiana/AriadneNSD/tree/main/diary)

# 문서와 애플리케이션은 서로의 더블

이 프로젝트에서 가장 공들인 건 사실 편집기가 아니라 **문서**다.

요구사항, 아키텍처, UX와 기본 설계를 먼저 작성하고, 그 뒤로 애플리케이션이 바뀔 때마다 문서도 같이 현행화 했다. 문서는 지금의 애플리케이션을 그대로 적고, 애플리케이션은 문서에 적힌 그대로 움직인다. 둘은 서로의 더블이다. 이것을 처음부터 끝까지 지킨 가장 큰 기준으로 삼았다.

## 상세 설계가 아니라 기본 설계

스펙 주도 개발(Spec-Driven Development)을 두고 우려하는 목소리가 많다. 그 우려는 대부분 상세 설계까지 스펙으로 쓰는 데서 나온다. 클래스 하나, 함수 하나까지 문서에 적어 두면 코드를 조금만 고쳐도 문서를 고쳐야 하고, 결국 문서가 코드를 따라가지 못한다. 그때부터 스펙은 짐이 된다.

내가 이번에 택한 건 상세 설계가 아니라 **기본 설계**다. 기본 설계는 요구사항과 상세 설계의 중간쯤에 있다. **요구사항을 구체화**한 것으로 볼 수도 있다. 화면이 어떻게 반응하는지, 파일이 어떤 모양인지, 어떤 키가 어떤 명령인지처럼 바깥에서 보이는 약속을 적고, 그 약속을 코드 안에서 어떻게 지키는지는 코드에 맡긴다.

이 기본 설계를 기준으로 **문서와 애플리케이션이 서로의 더블**이 된다. **회계 장부의 차변과 대변**처럼, 한쪽에 적은 것은 다른 쪽에도 대응되는 내용이 있어야 하고, 둘이 맞지 않으면 어딘가 틀린 것이다. 그래서 둘은 언제나 동기화돼 있다.

## 어떻게 맞춰 두었나

- **문서가 먼저다.** 기능을 바꿀 때는 요구사항과 설계를 먼저 고치고 코드를 짠다. 설계와 코드가 다르면 둘 중 하나가 틀린 것으로 보고 바로 맞춘다.
- **`docs/`에는 지금의 모습만 적는다.** 왜 그렇게 정했는지(ADR · DR)와 지나온 기록은 다른 폴더에 따로 둔다. 그래서 `docs/`만 읽으면 지금의 애플리케이션을 알 수 있다.
- **같은 사실은 한 곳에만 적는다.** 테스트 목록, 모델 JSON 스키마 문서처럼 다른 곳에도 필요한 건 원본에서 스크립트로 만들어 낸다.
- **문서 속 예제는 테스트가 실제로 열어 본다.** 파일 형식 명세에 든 예제 JSON이 진짜 파서로 열리지 않으면 테스트가 깨진다.
- **함께 바뀌어야 할 곳을 기계가 지킨다.** "이 코드가 바뀌면 이 문서도 확인한다"는 짝을 표로 정해 두고, 코드만 바뀌고 문서는 그대로인 커밋을 훅과 CI가 잡아낸다. 키맵 코드를 고쳤는데 단축키 문서가 그대로면 Claude의 커밋이 막힌다. 문서를 고칠 필요가 없을 때는 그 이유를 커밋 메시지에 남겨야 지나간다.

사람이라면 지쳐서 놓쳤을 일을 Claude는 지치지 않고 매번 했다. 덕분에 지금도 AriadneNSD의 설계 문서는 오늘의 애플리케이션과 같은 이야기를 한다.

## 신념을 확인하는 실험

그래서 AriadneNSD는 내게 **신념을 확인하는 실험**이기도 하다. 문서와 애플리케이션을 끝까지 같게 유지하는 일은 가능하고, 그럴 만한 가치가 있다는 것. 경력 내내 옳다고 믿었지만 한 번도 끝까지 해 보지 못한 그 일을, 이번에 처음으로 실제로 해 봤다.

그 문서들은 https://ariadnensd.com/about/ko 에서 누구나 읽을 수 있다.

# 이름과 로고

그리스 신화에서 아리아드네는 미궁에 들어가는 테세우스에게 실타래를 건네 되돌아 나올 수 있게 했다. 코드라는 미궁을 지나는 실이 NS 차트라는 생각으로 **AriadneNSD**, "아리아드네의 NS 차트"라고 지었다.

로고는 크노소스 궁전 벽화 "푸른 옷의 여인들"의 가운데 여인을 옮겨 그린 것이다. 아리아드네가 크노소스의 공주라서. 바탕 그림은 메트로폴리탄 미술관이 CC0로 공개한 Emile Gilliéron의 모사화 사진이다.

# 써 보고 알려 주세요

코드는 Apache 2.0, 글은 CC BY 4.0이라 누구나 가져다 쓰고 고치고 팔 수 있다. 가져다 썼다고 알려만 주면 된다. 써 보고 불편한 점이나 버그는 [GitHub Issues](https://github.com/reddiana/AriadneNSD/issues)에 남겨 주면 고맙겠다.
