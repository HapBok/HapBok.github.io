---
layout: post
title: "2026-12-22 | Movable Type 보안 업데이트와 Data API 정보 노출의 실제 악용"
nav_title: "12.22 · Movable Type Data API"
date: 2026-12-22
timeline_date: "2026-12-22"
categories: [security-scrap]
tags: [보안이슈, MovableType, DataAPI, 접근통제, 패치]
description: "네 CVE의 영향을 구분하고 실제 악용이 보고된 정보 노출, 계열별 수정과 임시 조치의 범위를 확인했다."
published: true
---

한 공지에 여러 CVE가 있으면 영향과 악용 상태를 각각 구분해야 한다. Movable Type의 관리 화면·Data API 관련 네 취약점과 긴급 대응을 읽었다.

**대상일은 2026-12-22, 실제 조사·작성일은 2026-12-24(KST)**다. X는 **12월 22일 17:14 KST**, JPCERT 권고와 Six Apart의 수정 공지는 **22일** 공개다. 최초 공격일·피해 규모는 미확인이다.

- **분야:** 웹 보안 · 접근통제 · 패치·침해 대응
- **선정 이유:** 기능별 영향과 실제 악용을 나누고 임시 접근 제한과 근본 수정을 연결하기 위해 골랐다.
- **한 줄 요약:** Movable Type의 프레임워크·Data API 취약점이 수정됐으며, 정보 노출 CVE-2026-144980은 실제 악용이 보고돼 업데이트와 침해 점검이 필요하다.
- **X 출처:** JPCERT/CC `@jpcert_en`, **2026-12-22 17:14 KST**, [개별 게시물](https://x.com/jpcert_en/status/2135287816221610383).
- **원문 출처:** JPCERT/CC, *Alert Regarding Multiple Vulnerabilities … in Movable Type*, **2026-12-22**, [보안 권고](https://www.jpcert.or.jp/english/at/2026/at260042.html). Six Apart / Daiji Hirata, *Movable Type 9.3.3 / 9.0.13 / 8.8.9 Released*, **같은 날**, [공급사 수정 공지](https://movabletype.org/news/2026/12/mt-933-released.html).

## 핵심 내용

- **네 CVE의 영향은 같지 않다.** Listing Framework의 코드 실행(CVE-2026-139968), 콘텐츠 필드 목록의 SQL 삽입(CVE-2026-154040), Data API의 숨겨진 정보 노출(CVE-2026-144980), 비밀번호 재설정 메일 본문의 문자열 삽입(CVE-2026-150519)을 구분한다.
- **실제 악용 보고는 특정 항목에 해당한다.** JPCERT는 공급사 정보를 인용해 CVE-2026-144980 악용을 안내한다. 네 취약점 모두가 실제 공격에 쓰였다고 확대하지 않았다.
- **지원 계열의 수정 릴리스가 제공됐다.** 공급사는 9.3.3·9.0.13·8.8.9를 안내한다. JPCERT는 Cloud Edition의 22일 유지보수 수정과 Premium·지원 종료 계열도 별도 언급한다. 설치 제품·계열을 확인해 해당 공지를 따라야 한다.

## 공격과 방어 관점

**공격자 관점:** 관리 화면과 API가 공유하는 목록 처리 기능, 숨긴 데이터의 반환 범위가 중요하다. 인터넷에서 해당 스크립트에 접근 가능한지와 애플리케이션 내부 권한 검사가 각각 경계가 된다. 공지에 없는 세부 인증 조건이나 공격 문자열은 추정하지 않았다.

**방어 관점:** 업데이트 전 임시로 Data API를 비활성화하거나 `mt.cgi`·`mt-data-api.cgi` 접근을 신뢰한 주소로 제한할 수 있다. JPCERT는 관리 화면에서 API를 꺼도 인증된 시스템 관리자는 여전히 접근할 수 있다고 경고한다. 임시 조치가 모든 경로의 수정 완료를 뜻하지 않으므로 해당 릴리스 적용과 공급사의 침해 점검 안내를 함께 확인해야 한다. [임시 조치의 범위](https://www.jpcert.or.jp/english/at/2026/at260042.html)

## 확인 상태

- **확인:** 네 CVE·수정 릴리스 공개, CVE-2026-144980 실제 악용에 대한 공급사·기관 안내.
- **미확인:** 나머지 CVE의 실제 악용, 공개 PoC 실행 가능성, 피해 규모·개별 환경의 패치 효과. 전체 피해가 Perl 코드 실행으로 이어졌다고 단정하지 않는다.
- **수행 범위:** X·기관 권고·공급사 공지를 읽었다. 서버 접근·패치·API 설정 변경은 하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-24 조사·작성 / 대상 12-22 | 웹 · 접근통제 | **Movable Type 긴급 수정:** 네 취약점 중 Data API 정보 노출의 실제 악용이 보고돼 계열별 업데이트와 침해 점검이 필요하다. | [JPCERT · 12/22](https://x.com/jpcert_en/status/2135287816221610383) | [권고](https://www.jpcert.or.jp/english/at/2026/at260042.html) · [공급사](https://movabletype.org/news/2026/12/mt-933-released.html) |

심층 분석 주제: 허가된 웹 실습 환경에서 UI의 숨김 처리·API 응답·서버 권한 검사가 각각 무엇을 보장하는지 비교하기.
