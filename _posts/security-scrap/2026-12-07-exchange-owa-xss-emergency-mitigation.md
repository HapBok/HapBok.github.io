---
layout: post
title: "2026-12-07 | Exchange OWA XSS와 응급 완화책의 적용 조건"
nav_title: "12.07 · Exchange OWA XSS 완화"
date: 2026-12-07
timeline_date: "2026-12-07"
categories: [security-scrap]
tags: [보안이슈, Exchange, OWA, XSS, CVE-2026-145693]
description: "악성 메일이 OWA의 사용자 세션에서 스크립트로 실행되는 문제와, 응급 완화책을 실제로 적용했는지 확인해야 하는 이유를 정리했다."
published: true
---

이메일을 여는 행위가 공격자의 스크립트 실행으로 이어질 수 있다. 이번 Exchange 문제의 실행 위치는 메일 서버 자체가 아니라 Outlook on the web(OWA)을 사용하는 브라우저 세션이다. 서버 원격 코드 실행과 구분하고, 응급 완화책이 어느 환경에서 작동하는지 읽었다.

**대상일은 2026-12-07, 실제 조사·작성일은 2026-12-10 (Asia/Seoul)**이다. 당시 수행한 기록으로 소급하지 않았다. 선정 X는 **12월 7일 10:33 KST** 게시물로 대상일 24시간 안에 해당한다. 10일에 확인한 원문의 이후 수정 내용은 별도로 표시했다.

- **분야:** 웹 보안 · Exchange · 침해대응
- **선정 이유:** 저장형 XSS가 사용자의 세션 권한에 미치는 영향과 응급 방어의 적용 조건·한계를 연결하기 위해 선정했다.
- **한 줄 요약:** Exchange OWA에서 조작된 메일을 열면 사용자 세션에 스크립트가 실행될 수 있어, 실제 악용이 확인된 CVE-2026-145693의 응급 완화 적용과 브라우저 지원 조건을 확인해야 한다.
- **X 출처:** Microsoft Exchange @MSFTExchange, **2026-12-07 10:33 KST**, [개별 게시물](https://x.com/MSFTExchange/status/2129750995676835958). Exchange 제품 계정이 연결한 공식 Exchange Team Blog와 MSRC 공지를 대조했다.
- **원문 출처:** The Exchange Server Team, *Addressing the Exchange Server December 2026 vulnerability CVE-2026-145693*, **12월 6일 공개 표기 / 12월 8일 수정 표기**, [공식 공지](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588). [MSRC](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693)의 현재 화면은 공개일을 **12월 7일**로 표시한다. 출처별 날짜를 그대로 구분했다.

## 핵심 내용

- **실행되는 보안 문맥이 중요하다.** 공격자가 조작한 메일을 보내고 피해자가 OWA에서 열어 특정 상호작용 조건을 충족하면 사용자 브라우저 세션에서 JavaScript가 실행될 수 있다. MSRC는 사용자를 대신한 메일 읽기·보내기 영향을 설명한다.
- **온프레미스와 클라우드를 구분한다.** 공지는 Exchange Server SE의 모든 업데이트 수준을 대상으로 설명하고 Exchange Online은 영향받지 않는다고 명시한다. 지원이 끝난 Exchange 2016·2019를 안전하다고 간주해서는 안 된다.
- **자동 완화도 적용 여부를 확인해야 한다.** EM Service가 켜져 있고 2026년 6월 이후 버전인 조건을 확인해야 한다. 사용이 불가능한 환경은 EOMT를 통한 적용을 안내하며, 7일 업데이트에서 정의 파일 전파와 도구 갱신을 설명했다.

## 공격과 방어 관점

**공격자 관점:** 외부에서 받은 메일 내용이 신뢰된 OWA 화면의 실행 가능한 스크립트가 되면서 경계를 넘는다. 공격자에게 사전 인증이 필요 없다는 설명과 사용자 상호작용이 필요하다는 조건은 함께 성립한다. 이를 사용자 클릭이 전혀 필요 없는 서버 RCE로 바꾸지 않았다.

**방어 관점:** EM Service의 설정만 보지 말고 Health Checker와 적용된 완화 목록으로 결과를 확인하도록 공급사가 안내한다. CSP라는 브라우저의 스크립트 실행 제한에 의존하므로 Internet Explorer·Edge의 IE 모드에는 효과가 없다. 일정 인쇄·인라인 이미지 등 기능 제약도 공지됐다. 10일 확인한 공지와 MSRC 표에서 영구 수정 패키지는 확인되지 않았으며 응급 완화를 최종 패치로 쓰지 않았다. EOMT 인자는 MSRC FAQ와 갱신된 블로그의 표기에 차이가 있어 여기서는 실행 명령을 재작성하지 않았다.

## 확인 상태

- **확인:** CVE 공개·공급사 실제 악용 확인·응급 완화책 공개. 현재 확인한 MSRC는 Exploited: Yes이며 악용 규모는 공개하지 않는다.
- **미확인·한계:** 전체 피해·공격자와 공개 PoC 여부. EOMT 버전별 인자·환경별 적용 성공은 직접 검증하지 않았다. 원문의 8일 수정 내용을 7일에 이미 확인했다고 소급하지 않는다.
- **수행 범위:** X 게시물과 연결 원문·보완 1차 자료를 읽었다. 공격 코드·악성코드·진단 도구를 실행하거나 실제 시스템을 변경하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-10 (대상 12-07) | 웹 보안 · Exchange · 침해대응 | **Exchange OWA XSS와 응급 완화책의 적용 조건:** Exchange OWA에서 조작된 메일을 열면 사용자 세션에 스크립트가 실행될 수 있어, 실제 악용이 확인된 CVE-2026-145693의 응급 완화 적용과 브라우저 지원 조건을 확인해야 한다. | [Microsoft Exchange @MSFTExchange · 2026-12-07](https://x.com/MSFTExchange/status/2129750995676835958) | [Exchange Team 공지](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588) |

심층 분석 주제: 허가된 테스트 메일 환경에서 응급 완화 전후의 브라우저 CSP·기능 제약과 적용 상태 확인 방법을 비교하기.
