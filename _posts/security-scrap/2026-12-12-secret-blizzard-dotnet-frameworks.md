---
layout: post
title: "2026-12-12 | Secret Blizzard의 .NET 백도어는 실행과 통신을 어떻게 나누는가"
nav_title: "12.12 · Secret Blizzard .NET"
date: 2026-12-12
timeline_date: "2026-12-12"
categories: [security-scrap]
tags: [보안이슈, 악성코드, NET, SecretBlizzard, 침해분석]
description: "ShadowWraith와 FrostyStash의 메모리 내 코드 실행·프로세스 역할 분담을 탐지 관점에서 정리했다."
published: true
---

악성 파일 하나를 찾았다고 침해 흐름 전체를 본 것은 아닐 수 있다. 12월 12일 대상으로는 Microsoft의 ShadowWraith·FrostyStash 분석을 골랐다. 메모리에서 코드를 실행하는 방식과 여러 프로세스가 역할을 나누는 구조를 탐지 관점에서 읽었다.

**대상일은 2026-12-12, 실제 조사·작성일은 2026-12-14(KST)**다. X는 **12월 12일 02:24 KST**, 분석은 사이트 기준 **12월 11일** 공개다. 대상일 안에 올라온 게시물을 골랐으며, 당시 페이지 상태를 복원한 것은 아니다. 최초 침해일·전체 피해 규모는 미확인이다. 새 소식은 기존 공격 조직의 도구에 대한 구현 분석이며, 새로운 .NET 취약점 공개가 아니다.

- **분야:** 악성코드 분석 · 침해사고 · Windows/.NET
- **선정 이유:** 코드 실행·프로세스 간 통신·외부 통신을 연결해 백도어의 동작을 설명하고 탐지 근거를 구분하는 연습에 적합하다.
- **한 줄 요약:** Microsoft는 Secret Blizzard가 사용하는 .NET 도구에서 메모리 내 코드 실행, 다중 프로세스 역할 분담, 통신 암호화·난독화 구조를 분석해 공개했다.
- **X 출처:** Microsoft Threat Intelligence `@MsftSecIntel`, **2026-12-12 02:24 KST**, [개별 게시물](https://x.com/MsftSecIntel/status/2131439923844583633). Microsoft 위협 분석 계정의 소개와 연결된 공식 연구 보고서를 대조했다.
- **원문 출처:** Microsoft Threat Intelligence, *ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard’s .NET arsenal*, **2026-12-11 공개**, [기술 보고서](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/).

## 핵심 내용

- **ShadowWraith는 받은 코드를 메모리에서 컴파일한다.** 공격자가 전달한 .NET 소스를 즉시 실행하거나 모듈로 유지할 수 있다. 분석 샘플의 C2, 즉 공격자 명령 서버와의 통신에는 AES·RSA를 사용하는 암호 계층과 별도 전송 난독화 계층이 있다. 이를 .NET 자체의 취약점으로 해석하지 않았다.
- **FrostyStash는 기능을 세 구성요소에 나눈다.** 네트워크 구성요소는 WebSocket 통신, 시스템 구성요소는 명령 실행·파일 수집 등을 담당한다. 중앙 브리지는 Windows 메시지와 SQLite 상태·작업 큐를 통해 둘을 조정한다. 통신 프로세스만 보면 실행 기능이 보이지 않을 수 있다.
- **FrostyMorph는 실행 시점에 값을 복원한다.** .NET 모듈 메타데이터의 GUID를 복호화 재료로 사용한다. Microsoft는 분석을 돕는 난독화 해제 도구 링크도 제공한다. FrostyStash는 이미 6월에 공개된 도구이며, 이번 보고서는 구성요소의 연결과 구현 세부를 보완한다. [위 내용의 근거](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)

## 공격과 방어 관점

**공격자 관점:** 이미 실행된 백도어가 외부에서 받은 코드를 호스트 권한으로 수행하는 지점이 중요하다. 내가 주목한 경계는 외부 입력이 실행 가능한 코드가 되는 과정과 프로세스 사이의 작업 전달이다. 이 보고서만으로 최초 침투 취약점이나 관리자 권한 획득을 확정할 수는 없다.

**방어 관점:** 원문은 샘플 해시, Defender 악성코드 탐지명, `Secret Blizzard actor activity detected` 알림과 보호 설정을 제시한다. 내 조사 방향은 의심스러운 .NET 실행·모듈 로드와 같은 시간대의 외부 연결·연관 프로세스·SQLite 파일을 함께 보는 것이다. 이는 보고서에서 도출한 조사 방향이며 직접 검증한 탐지 규칙은 아니다. 정상 프로그램도 같은 기술을 쓰므로 단일 행위로 감염을 확정할 수 없고, 알려진 해시만으로 변종까지 포괄할 수도 없다. [탐지·보호 지침](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/#mitigation-and-protection-guidance)

## 확인 상태

- **확인:** 공급사의 악성코드 기술 분석·침해 지표 공개. 취약점 PoC나 패치 발표와 구분한다. Storm-2453을 Secret Blizzard 하위 집단으로 보는 것은 Microsoft의 **중간 신뢰도 판단**이다.
- **미확인:** 특정 피해 장비의 최초 침투 경로·권한·피해 규모, 모든 변종의 동일 동작 여부. 연결된 난독화 해제 도구의 코드·실행 결과는 검증하지 않았다.
- **수행 범위:** X 원게시물과 연결된 공식 보고서를 읽었다. 악성 샘플이나 도구를 내려받아 실행하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-14 조사·작성 / 대상 12-12 | 악성코드 · 침해 분석 | **Secret Blizzard의 .NET 도구 분석:** 메모리 내 코드 실행과 통신·실행 프로세스의 역할 분담을 함께 봐야 백도어 동작을 추적할 수 있다. | [Microsoft · 12/12 KST](https://x.com/MsftSecIntel/status/2131439923844583633) | [공식 분석](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/) |

심층 분석 주제: 안전한 모의 .NET 프로그램으로 메모리 내 모듈 로드와 프로세스 간 작업 전달이 어떤 관측 자료에 남는지 확인하기.
