---
layout: post
title: "2026-12-18 | Manticore 공개와 프로토콜 동작을 기준으로 보는 탐지"
nav_title: "12.18 · Manticore·프로토콜 탐지"
date: 2026-12-18
timeline_date: "2026-12-18"
categories: [security-scrap]
tags: [보안이슈, Manticore, SpecterOps, SMB, 탐지검증]
description: "Manticore 공개를 계기로 같은 작업의 패킷 차이와 탐지가 의존하는 구현 특징을 정리했다."
published: true
---

같은 공유 폴더 목록을 조회해도 도구마다 패킷은 다를 수 있다. 새로 공개된 Manticore 소개를 읽으며 도구 이름에 의존하는 탐지와 실제 행위를 보는 탐지의 차이를 생각했다.

**대상일은 2026-12-18, 실제 조사·작성일은 2026-12-24(KST)**다. X는 **12월 18일 07:25 KST**, 원문은 **12월 17일** 공개다. 새 소식은 보안 도구 개발용 라이브러리 공개이며 새로운 취약점이나 침해사고 발표와 구분한다.

- **분야:** 레드팀 · 네트워크 프로토콜 · 탐지 검증
- **선정 이유:** 도구의 네트워크 동작을 CS 개념과 연결하고 탐지가 어떤 관측값에 의존하는지 설명하는 데 적합하다.
- **한 줄 요약:** Manticore는 일반 작업용 클라이언트와 세부 프로토콜 제어를 제공해 구현 선택이 남기는 네트워크 흔적을 분석할 수 있도록 설계됐다.
- **X 출처:** SpecterOps `@SpecterOps`, **2026-12-18 07:25 KST**, [개별 게시물](https://x.com/SpecterOps/status/2133689951501885869). 계정의 BloodHound 개발사 소개와 회사 원문을 대조했다.
- **원문 출처:** Remi GASCOU, *Introducing Manticore, a Go library for Building Security Tools*, **2026-12-17**, [공식 소개](https://specterops.io/blog/2026/12/17/introducing-manticore-a-go-library-for-building-security-tools/).

## 핵심 내용

- **같은 작업도 다른 흔적을 남긴다.** 원문은 SMB 버전 제안·인증·요청 순서가 클라이언트 구현에 따라 달라질 수 있다고 설명한다.
- **명세와 캡처를 대조한다.** 저자는 여러 Windows 환경의 패킷 캡처로 구현 오류를 추적했다고 밝힌다. 이 검증을 내가 수행한 것으로 쓰지 않았다.
- **지원 소개와 실제 검증을 구분한다.** 원문은 SMB·LDAP·Kerberos·DCE/RPC 등을 다루는 Go 라이브러리라고 소개한다. 모든 기능의 완전성·상호운용성을 확인한 것은 아니다.

## 공격과 방어 관점

**공격자 관점:** 도구가 선택한 인증 방식·요청 흐름이 어떤 신뢰 경계를 통과하는지 이해해야 한다. 라이브러리 공개 자체가 새로운 권한 획득을 보장하지는 않는다.

**방어 관점:** 같은 작업을 수행하는 구현이 달라도 탐지가 유지되는지 확인하는 학습 방향으로 연결했다. 패킷의 특징 하나를 도구·공격의 확정 증거로 쓰기보다 작업 목적과 계정·호스트 활동을 함께 봐야 한다. 이는 원문을 읽고 정리한 내 해석이며 검증된 탐지 성과는 아니다. [분석 근거](https://specterops.io/blog/2026/12/17/introducing-manticore-a-go-library-for-building-security-tools/)

## 확인 상태

- **확인:** 공식 공개 소개와 설계·검증 방식 설명. 새 CVE·패치·실제 악용 발표는 아니다.
- **미확인:** 코드의 전체 품질·배포물 무결성·환경별 동작·탐지 효과. 도구를 설치하거나 실행하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-24 조사·작성 / 대상 12-18 | 프로토콜 · 탐지 검증 | **Manticore 공개:** 같은 네트워크 작업에서도 클라이언트의 구현 선택이 남기는 흔적을 구분해 탐지를 검토한다. | [SpecterOps · 12/18](https://x.com/SpecterOps/status/2133689951501885869) | [공식 소개](https://specterops.io/blog/2026/12/17/introducing-manticore-a-go-library-for-building-security-tools/) |

심층 분석 주제: 허가된 SMB 실습망에서 동일한 조회 작업의 패킷 차이를 비교하고 탐지 조건이 무엇을 보는지 설명하기.
