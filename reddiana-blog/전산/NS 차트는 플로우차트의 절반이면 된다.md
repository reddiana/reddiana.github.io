---
title: NS 차트는 플로우차트의 절반이면 된다
description: 사람들이 잘 짚지 않는 NS 차트의 장점, 그리고 그 덕에 8,000줄짜리 배치 프로그램을 읽어 낸 이야기
categories:
  - NS차트
  - 플로우차트
  - AriadneNSD
publish: true
permalink: 2026.1213.1826.40
date: 2026-12-13
---
> [!info] 이 글은
> Medium에 영어로 올린 글 [Same Logic, Half the Page](https://medium.com/@reddiana/same-logic-half-the-page-d1394c9e1ee0)의 한국어판이다. 처음엔 한국어로 쓰고 AI의 도움을 받아 영어로 옮겼는데, 영어판을 다듬으면서 그쪽이 원문이 되었다. 이 글은 그 영어 원문을 다시 한국어로 옮긴 것이다.

**요약** goto만 빼면 NS 차트와 플로우차트는 같은 로직을 똑같이 표현할 수 있다. 그런데 NS 차트는 대개 플로우차트의 3분의 1에서 절반 크기면 된다. 20여 년 전, 이 작은 크기 덕분에 8,000줄짜리 배치 프로그램을 한눈에 보고 마침내 이해할 수 있었다. NS 차트는 교육용에 그치지 않는다. 코드가 크고 얽힐수록 더 쓸모가 있다. 그리고 이제는 브라우저에서 바로 쓰는 무료 오픈소스 편집기로 쉽게 그릴 수 있다.

NS 차트를 권할 때 흔히 드는 이유는 세 가지다. 로직이 상자 안에 가지런히 중첩되어 있고, goto가 없고, 따라갈 화살표가 없다. 다 맞는 말이고, 아마 한 번쯤 들어 봤을 것이다. 그러니 그 이야기는 넘어가자.

여기서는 다른, 좀 더 실용적인 이야기를 하려고 한다. **같은 로직이라면 NS 차트는 플로우차트보다 지면을 훨씬 적게 차지한다.**

goto를 빼면 두 표기법의 표현력은 같다. 플로우차트로 그릴 수 있는 것은 NS 차트로도 그릴 수 있고, 그 반대도 마찬가지다. 다른 것은 크기다. 병합 정렬처럼 작은 알고리즘도 플로우차트로 그리면 옆으로, 아래로 퍼진다. 문서에 넣으면 한 페이지를 통째로 잡아먹기도 한다. 같은 로직을 NS 차트로 그리면 대개 그 3분의 1에서 절반이면 된다.

말로만 할 게 아니라 직접 보자. 예제 세 개를 두 방식으로, 같은 축척으로 그렸다.

**병합 정렬**

<div style="display:flex;gap:16px;align-items:flex-start">
<img src="../asset/AriadneNSD/2026-12-13-medium-merge-sort.ns.svg" alt="병합 정렬: NS 차트" style="width:calc((100% - 16px) * 318 / 828);height:auto;margin:0">
<img src="../asset/AriadneNSD/2026-12-13-medium-merge-sort-flowchart.png" alt="병합 정렬: 플로우차트" style="width:calc((100% - 16px) * 510 / 828);height:auto;margin:0">
</div>

*병합 정렬. 왼쪽은 NS 차트, 오른쪽은 같은 로직의 플로우차트(같은 축척).*

[왼쪽 NS 차트를 AriadneNSD 편집기에서 열기](https://ariadnensd.com/#ns1.d.rZRNjtpAEIWvUqoVIxoUw0x-LJgLZDlLZEUNXeAm_WN1N8wg5G3WOWNOkpTBmGEmVhbZWa1636t6VfIRnbSEOVoKGxpFH9LYxXHcb1Cg9YoM5kdc-2Blwhxl0FI5GrmoUOCeQtTeYT4VGCkl7TaRyxO9pK_aKcyxMlI7FJhKamwUreXOJBRYklRP6WD4NelkCAUav5LNAzmsBSotN0HaiPniiJpxKjsr2eb7ycJSKj23w7btJN94koEUYLyAUt8xbunVoUMtGXVG6HUnLzWMwHiYwQQFHqiZqFEEVtxAJh2EXnTqMIHSLjisi1qg8x1j8pYx7RhV8CuKscMwoBZt5X1PpdUK5jAwHoY8MDw-Qoad9KGTrqQxrJNhQ-kqyCZ9vMR-irsWKAOvFc9hWs1ZB4q8Rm7wYvHxf1hYrXhhf7H41BOAFrAVkGwF87ZRAYviSv25Uz-Xurm4VgszrgfpFGxhdmrgZk1f3r8XudAFzOYgF9vi9mCmbynZh54Rkq3GsqrIqQFj7656z7K-0WE4523fHtv9O_6Tf_Xfvvbvu9LtxZ9buEj6zpX3NOTUdG61KmDIAealvt5X9tADkAvjuR7mvHP2LgTuNT2fflhGkcJ8UQj0Fbn2eymdipinsKP2wJ4OdunNH7tfP35iXde_AQ) · [.ns.svg 파일 받기](https://ariadnensd.com/gallery/files/merge-sort.en.ns.svg)

**다익스트라 최단 경로**

<div style="display:flex;gap:16px;align-items:flex-start">
<img src="../asset/AriadneNSD/2026-12-13-medium-dijkstra.ns.svg" alt="다익스트라 최단 경로: NS 차트" style="width:calc((100% - 16px) * 333 / 830);height:auto;margin:0">
<img src="../asset/AriadneNSD/2026-12-13-medium-dijkstra-flowchart.png" alt="다익스트라 최단 경로: 플로우차트" style="width:calc((100% - 16px) * 497 / 830);height:auto;margin:0">
</div>

*다익스트라 최단 경로를 두 방식으로.*

[왼쪽 NS 차트를 AriadneNSD 편집기에서 열기](https://ariadnensd.com/#ns1.d.hZTNbtswEIRfZbEnGWUDO3b_hLrHAkWBXnIUdKDNtcVGImmSkmMYuvbcZ-yTtKQcS6gS-SYQnG92OAudUfGKMEUhfz46b_mdcneu2SPDSgsqMT3jTtuKe0yRW8mForfKCWTYkHVSK0yXDB15L9Xeheuenvx3qQSmaEouFTL0BXUmtON16ZFhQVw8-FMZTr30JSHDUm95PCCFLUMh-d7yymGanVEGnFhclMHmsbOoyBc6jBNsBzmSveWmYOBmgbXR4tRzNoFz0Rurt-TcEOA8rOHcpPDtx1fYaQsNSAWR12LLniH3NyCZy2EN84FiOaEwB1hDlszDxPlAs-o1x0LGd7oqcBTs3dRMDGpYQ0HcGG0Sc5gNbN73QrkbaOALxCx1jgxPFAuOCrsYu3_oIfQkfY_ZauWlqgnbvGWodE-5H1M-TmQIgH7oT6--TWyNwfFaXBfg_zWYv5K6Swxv4Aifu_zNKP_yBd6tvcqasBID_KCBxdQ-GUtNJ66HkqmFij3XrkjMgUFycWfQzGbjFlYvZFndqiEPmOv1qc2z5GurYm4GIUrQ5wwbScfuB1MKEphmOUNtSD1_b7gSDlNva2JoydWlfzhVG13-c_zz6ze2bfsX) · [.ns.svg 파일 받기](https://ariadnensd.com/gallery/files/dijkstra.en.ns.svg)

**자판기**

<div style="display:flex;gap:16px;align-items:flex-start">
<img src="../asset/AriadneNSD/2026-12-13-medium-vending-machine.ns.svg" alt="자판기: NS 차트" style="width:calc((100% - 16px) * 946 / 1714);height:auto;margin:0">
<img src="../asset/AriadneNSD/2026-12-13-medium-vending-machine-flowchart.png" alt="자판기: 플로우차트" style="width:calc((100% - 16px) * 768 / 1714);height:auto;margin:0">
</div>

*자판기: 이벤트 핸들러 둘과 메서드 하나. 왼쪽에는 화살표가 하나도 없고, 오른쪽에는 41개다.*

[왼쪽 NS 차트를 AriadneNSD 편집기에서 열기](https://ariadnensd.com/#ns1.d.jZbPbtNAEMZfZTVC4uJWiUNpsQSogMoBxIEicYAe1t5JdhV71todJ0RVrki98RDwYn0StJukdmvX6i2xMr_5983nXAPJCiGDFZIytDiqZKEN4TH5Y79aQAKVVVhCdg1z6yrJkIF0RirCI_IKElih88YSZLMEPDIbWvjwc8Zf_MmQggzqUhqCBFhjzKVwLpuSIQGNUl3ypgxP2XCJkEBpCxkfIME2AWXkwsnKQ_bjGkzAqek-MqRZ7lLgCikAQ1bI4LtGElIU1pAwXhjy6BhV4OVWbVpWHlh7Ru1sgd63lAtDStiGxVqbQu9pLIyHbXKIT9t4M29Dz4sCa0YVg95CAhuMU4lBLiR9UMdspI5zpQRrjKznXqxk2aBgG5_lspRUYKeiFyOkS23X3TBhKX5Vxtel3HQoJy2lkGUZENItkDszj4uCuw2FzczChKULCgBIwKEPe84AtlfbBMi2I0j7I3g5VjhSOwORy2J5GIBDbhwJX1oOWUKig07Sp-pEOUNLkTfMNuqlduj9oFxOu2Px2JLea-uRdiQIM-gq1oXtljIPhwTv7XyO2G__bKT92pkCxWvxbHqcTqDTo3vRIX90iCQYZR_-6mnwyX34SQf-XTK6Png6eQp5cnwWyVcJWNbo1sZjq4WXA9ixu3yHWHekOk3HhMO2jrpofz4bPtnDSdze_BOx8N7Zng7UOXZtH4yvkTzuTiwqo1PGyVjVTc5OFhwjd1OcO1s9cvHTzuWstSmx39QbMRko_nSkhI9mhaLQkhYo1oZ1zF0GD_Acr7BbwJh2O71Ivu9h_Z6uOtAxzX5Fj3zfuh46zFm_4XRMrNEbf8IXywLJNgstKku4-QkPbWXWt5UKWVvVsj6bhWbR1O3mvdjYRhSSRN5sBowlnT66wwvrBMpC7w1qoK1HXkI74dze_L2ze0lKGBKebbHsyfvVAHnstbRrMq5vV1hvBdMB0aVjF_MtWHlLFHY-308_esfK4Hr3V6RUqCD7EfykRjp8ziUpDxm7Bg8vn8tNldvgX7e__8B2u_0P)

# "교육용으로는 좋은데 실무에선 못 쓴다"?

NS 차트는 간단한 로직에나 어울려서 교육용으로는 괜찮지만 실무에 쓰기엔 한계가 있다는 말을 흔히 듣는다. 내 경험은 정반대였다.

20여 년 전, 퇴직연금 시스템의 야간 배치를 인수인계 받았다. 50개쯤 됐는데, 그중 열 개쯤이 5,000줄을 넘었고 가장 큰 것은 8,000줄 가까이 됐다.

누군가에게는 8,000줄이 대수롭지 않은, 늘 보는 크기일 수도 있다. 나한테는 읽는 것 자체가 고역이었고, 이유는 중첩이었다. 루프 안에 루프, if 안에 if, 그 if 안에 또 루프. 몇 단계만 내려가면 지금 내가 어느 루프의 어느 조건 안에 있는지 놓치곤 했다. 코드 속에서 길을 잃은 것이다.

원래 개발자는 프로그램 사양서를 성실하게 남겨 두었다. 자연어로 쓴 의사코드 같은 것이었다. 세부 로직은 덜어 내고, 흐름을 위에서부터 큰 덩어리로 적어 둔 문서였다. 사양서만 읽을 때는 술술 읽혔고, 프로그램을 이해했다고 믿었다. 그런데 실제 코드와 나란히 놓고 보니 둘의 상세 수준이 너무 달랐다. 사양서의 한 줄이 코드의 어디에 해당하는지 짚어 내기가 생각보다 훨씬 어려웠다.

그래서 로직을 *눈으로* 봐야겠다고 생각했다. 처음 떠올린 건 플로우차트였는데, 답이 안 나왔다. 엄청나게 큰 캔버스가 필요했을 테고, 다 그린다 해도 한눈에 들어오지 않았을 것이다. 코드에서 잃은 길을 화살표 사이에서 또 잃었을 것이다.

그때 NS 차트를 그리는 상용 도구 easyCODE를 알게 됐다. 이걸로 8,000줄짜리 프로그램을 NS 차트로 바꿔서 출력했다. A4 네 장을 테이프로 이어 붙여야 했지만, 처음으로 프로그램 전체를 한 번에 볼 수 있었다. 깊은 중첩이 상자 안의 상자가 되니, 어느 조건이 어느 루프 안에 있는지가 모양만 봐도 보였다. 그렇게 수천 줄짜리 배치를 하나씩 이해해 나갔다.

이해하는 데서 끝나지도 않았다. 말도 안 되게 깊은 중첩이 눈앞에 펼쳐지니, **그걸 풀어낼 방법**도 자연스럽게 보였다.

그런 프로그램이면 차라리 새로 짰어야 한다고 생각할 수도 있다. 작은 함수로 쪼개고, 요즘 아키텍처로 옮기고, 테스트로 감싸서. 그랬어야 했을지도 모른다. 하지만 새로 짠다고 옛 코드를 건너뛸 수 있는 건 아니다. 오히려 먼저 이해해야 한다. 중첩된 루프 깊숙이 묻힌 업무 규칙을 하나하나 찾아서 옮기지 않으면, 새 시스템은 누군가의 연금을 조용히 틀리게 계산한다. 8,000줄을 새로 짜려면 먼저 그 8,000줄을 읽어야 하고, 읽으려면 그걸 볼 방법이 필요하다.

그래서 하고 싶은 말은 이거다. NS 차트는 교실에서나 쓰는 도구가 아니라 실무에서 제 몫을 한다. NS 차트가 실무에서 쓸모없다면, 같은 걸 표현하는 플로우차트도 쓸모없어야 한다. 실제로는 둘 중 NS 차트가 더 쓸모 있고, 로직이 크고 복잡할수록 그 차이가 커진다.

# 걸림돌, 그리고 해법

걸림돌은 NS 차트를 손으로 그리기가 어렵다는 점이다. 종이와 연필로는 작은 알고리즘 하나에도 그리고, 지우고, 다시 그리기를 반복해야 한다. 도구가 필요하다.

easyCODE 같은 상용 도구도 있지만, 이제는 무료 오픈소스인 AriadneNSD도 있다. 설치도 가입도 없이 브라우저에서 돌아가고, 키보드만으로 블록을 넣고, 옮기고, 감쌀 수 있다. 저장한 `.ns.svg` 파일은 문서, 위키, GitHub 어디에 넣어도 그냥 그림으로 보이면서, 편집기에서 다시 열면 그대로 고칠 수 있다.

이 글의 NS 차트는 모두 AriadneNSD로 그렸다. 그림마다 공유 링크를 달아 두었는데, 누르면 웹 편집기에서 그 차트가 열리고 바로 고칠 수 있다. 블록 한두 개를 옮겨 보시라. 차이를 직접 느끼는 가장 빠른 방법이다.

- AriadneNSD: https://ariadnensd.com/
- 알고리즘 갤러리: https://ariadnensd.com/gallery/ko/
- 소스 코드: https://github.com/reddiana/AriadneNSD

# 맺으며

그리스 신화에서 크레타의 공주 아리아드네는 미궁에 들어가는 테세우스에게 실타래를 건넸다. 테세우스는 입구에 실 끝을 묶고 실을 풀면서 들어갔고, 미노타우로스를 쓰러뜨린 뒤 그 실을 따라 밖으로 나왔다. 그 뒤로 "아리아드네의 실"은 미궁을 빠져나오게 해 주는 길잡이를 뜻하게 되었고, AriadneNSD라는 이름도 여기서 왔다.

깊이 중첩된 코드는 그 자체로 하나의 미궁이다. 플로우차트는 모든 통로를 화살표로 그려 내려 하고, NS 차트는 방들이 서로 어떻게 들어 있는지를 그대로 보여 준다. 20여 년 전 내게는 테이프로 이어 붙인 A4 네 장이 그 실이었고, 그 실 덕분에 다른 방법으로는 따라갈 수 없었던 8,000줄을 빠져나올 수 있었다.

그러니 다음에 머릿속에 다 안 들어오는 코드를 만나거나, 문서에 알고리즘을 설명하면서 한 페이지를 통째로 내주고 싶지 않을 때, NS 차트를 한 번 다시 떠올려 주면 좋겠다. NS 차트는 처음부터 교실만을 위한 것이 아니었다.

여러분의 이야기도 듣고 싶다. 깊이 중첩된 코드에서 어떻게 길을 찾는지, NS 차트나 플로우차트가 도움이 된 적이 있는지 들려주시라.

# 덧붙임: 규모가 커지면

차이가 얼마나 벌어지는지 궁금하다면, 분산 합의 알고리즘 Raft를 역시 같은 축척으로 두 방식으로 그린 그림이 있다. NS 차트 10개에는 화살표가 하나도 없고, 플로우차트 10개에는 116개가 있다.

<div style="display:flex;gap:16px;align-items:flex-start">
<img src="../asset/AriadneNSD/2026-12-13-medium-raft.ns.svg" alt="Raft 합의: NS 차트" style="width:calc((100% - 16px) * 1970 / 3310);height:auto;margin:0">
<img src="../asset/AriadneNSD/2026-12-13-medium-raft-flowchart.png" alt="Raft 합의: 플로우차트" style="width:calc((100% - 16px) * 1340 / 3310);height:auto;margin:0">
</div>

*Raft 합의. 왼쪽은 NS 차트 10개, 오른쪽은 같은 10개를 플로우차트로.*

[왼쪽 NS 차트들을 AriadneNSD 편집기에서 열기](https://ariadnensd.com/#ns1.d.tVlNb-M2EP0rBC9JUHURS_5IjO0WafcStNgWm6I9rHNgxLHNXYp0SdqJsfC15_7G_pJ2KNmSLYp2UuSWGOYjhzNv3uP4K1WsADqmhk3dG2Xf2NWMJrTQHCQdf6VTbQrm6JgyIxhX8K2ynCZ0BcYKreg4S6gF54SaWfy6gyf3k1CcjulCMqFoQt0c_AYcpmwpHU3oHBi_c2uJnzrhJNCESp0z_wEoukkoF2xmWGHp-NNXKhCO96qVuM2XcgtYgUJA3JWO6R9zUMTNgYCE3AmtiBMFGGKWyhK9dAj8oPm6Bn1A0ApMTGukm4LceiQJjIP5niZ0DT5Av8zgsgOktEZaGJ2DtTUc3dxvEqp0DZC2AbIIwA-Q6wIIIzlTXHDmgG6S7cJ-ZOGtyg0wCz4YB6YgD2uiVXP5ILL8d-2ATLUhxdqCnE7U-Uo7sOQ70rtoQAwjEB_BggtlxWnCiGGK68J_0sAbRfDuQHHCCJ6DGPhzCdYhFKzArMkCwEzUOQaaEKE4PBGmeBm4npJiTSSzjoByZn2BWcHEbAssPa3ADvZmxogV2EBtXYVr6-P20Hiod3gm_KtVYlm7Qq5rwJxJiZDMzMA1DuxpRHf88by5xLMxgwSlNKEGLNIwVJX99p69yyN1XWet10GmvYDfdgY8CGweI9VHWMj1mBj4DLkD3o5mGADMwkf8oJ3PKidrcERgFxHWHzOZKG0IkwYYX1ffQUL4L-zY2ApmFNi7H9771np27LDOLJF6RpglywVWNn6G_xVCtfe5CuwTI_QHLF03Z47cdgbTIGLvJcxuro8xuUqgZ9PMMBVM4nUgwKvnVUUL09f0Iej1s0GbvSN7Zu9YyHWkc6SXXUzCdUcaRy8kTr3Xbh29gKKlaTiMOyekbIpZ4rt0eTkT5fUG9ljYDjLQHtOYgt5wjrqHhMKK9TLWKNS0g5zvG18nBfuCGlywz9oIt24fKtA_0xgbK1mvjUbzRDHq3YEjwPK5F7wzSxQ8uVLvJsrpnc6VCvgN6TVxRy8qhavTKyHQyNMYZcMcDXTvNMbRACn7pzvGOTDjHoC545Yx6yDnUc8Y0ITsZbx8RjICApEds6rNOxyc2thyKUC5E2xR1qHBR-8vIAVZzPveLBboFb246qLwRrCks9SziWKWMKLgsXSDaA937aZBl2zwyhlKA2KUxbj_G0hZBlXeeH1lZ5Ywzg1--yCLw1OziM4D1UnkzAv6Cekc_S_XlwbUKjtB4KdMyKWBiTp_FG6-hb8I3G_oqXX9HGteWUAsTxaxfGlAkvqXr627aUBz-r2TPXs_7rCPGrx-B5kr3VwYWAm9tCXHzuzhm6xgLvfJk3rWvtCAkPRjhH8PEhwgHG4nwJKpwcflHMhUGOtIrtVUitwRrZoxxCS60US2vQKB60bSBBqGL-PnLTuxDYmtLL8LO_o0IHz9qI1mwvqgm-j4CC6PaAsmJZiyvzU6xf63MSN7rqH5vO9fvaiKr08v4oA09o-KfT3BiL1Rq35hl3leNcaDvQMKOYgRaL8BBWzH6OXNNv4sGHT46ZOeBWlAPgfZa7enLKBugw6vfVemqD0JCUjEIMbZkhG-_5T2uGwzde-p7XJzDtbB3ltLmAqYBDIHyXGcVr8IJkppVzGrGia0owno0eA4v7cuZtc-yuGAcM0IXpunWUDiBieY8gOUgGQNYxT-WT_ivLDOZ52_apw5Ued4MZZYdERsxoQizFVd-8nV9v4iwNerNl8LcHPND4aOVcPfnzYGaDpsdI_HufDj7R3xhcQnJK7E40qY-uml9fg6cC8xff5V5F9Ked7KnZ_lMLedg3r5E27vwipZAMVLX6PwVYwL2d4t1bPd2Ku6GsZ2uMbdJHZnA_blP5mo6uTJXm37JDUSdH08QTcLbIE18w502jocohUsnws_-25dc78zZWyxkAJ4dfS3ewcN5CvWl_aG8fu4ran8MPYEKKP1md4aq4MXzmHAO9gOt37s8ZUFvNjwqE3fnqZ6qXinjv9XLabdGQLeZ3hCf2nUip_tHWOzgwXh-lHh-aZaSuwvgaoYdbz0f3FzMMQKjrPaY2P8gLUZRe3F1s554OoC9eGOzR9LYi3iRwkMf70p5467WW8J0br-gBUaxei_b8NGMW---wWrvu_7zX1CVwIey98ZJQdOx5_uE6oXoLZ_PzDFLR07s4StNN2tiwct_9vxn7_-ppvN5l8) · [.ns.svg 파일 받기](https://ariadnensd.com/gallery/files/raft.en.ns.svg)
