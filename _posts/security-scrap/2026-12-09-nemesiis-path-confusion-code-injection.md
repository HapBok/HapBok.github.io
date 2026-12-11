---
layout: post
title: "2026-12-09 | NemesIIS에서 URL 해석 차이가 ASP.NET 코드 실행으로 이어진 이유"
nav_title: "12.09 · NemesIIS 경로·코드 주입"
date: 2026-12-09
timeline_date: "2026-12-09"
categories: [security-scrap]
tags: [보안이슈, IIS, ASPNET, 코드주입, NemesIIS, CVE-2026-142748]
description: "IIS와 ASP.NET의 경로 해석 불일치, 동적 VB.NET 소스 생성이 결합한 NemesIIS의 원인과 패치 범위를 정리했다."
published: true
---

같은 URL을 여러 구성 요소가 다르게 해석하면 접근 제한을 통과한 입력이 코드 생성 단계까지 흘러갈 수 있다. NemesIIS는 IIS와 ASP.NET Framework의 요청 처리·경로 정규화·동적 컴파일이 연결된 사례다. 복잡한 요청을 그대로 복사하기보다 각 단계가 전제한 경계에 집중했다.

**대상일은 2026-12-09, 실제 조사·작성일은 2026-12-10 (Asia/Seoul)**이다. 당시 수행한 기록으로 소급하지 않았다. 선정 X는 **12월 9일 04:41 KST** 게시물이다. 대상일의 패치 해설을 출발점으로 삼았으며, 10일 조사 중 확인한 상세 분석·후속 악용 보고를 별도로 구분한다.

- **분야:** 웹 취약점 · IIS · 코드 주입
- **선정 이유:** 웹 서버와 런타임의 입력 해석 차이가 코드 주입으로 이어지는 원인을 이해하고 패치·노출 점검으로 연결하기 위해 선정했다.
- **한 줄 요약:** NemesIIS는 IIS·ASP.NET의 경로 해석과 동적 VB.NET 코드 생성의 결함이 결합한 인증 전 RCE이며, 영향받는 .NET Framework 보안 업데이트와 재시작이 필요하다.
- **X 출처:** TrendAI Zero Day Initiative @thezdi, **2026-12-09 04:41 KST**, [개별 게시물](https://x.com/thezdi/status/2130387202639286454). ZDI 공식 사이트의 X 링크와 계정을 대조했다. 월간 패치 글 중 CVE-2026-142748 한 건만 선정했다.
- **원문 출처:** X 연결 원문은 Dustin Childs / ZDI의 [*The December 2026 Security Update Review*](https://www.zerodayinitiative.com/blog/2026/12/8/the-december-2026-security-update-review), **12월 8일 공개 표기**다. 원인 검증에는 발견자 Adam Kues / Searchlight Cyber의 [*NemesIIS: The Path to RCE in Microsoft IIS*](https://www.slcyber.io/research/nemesiis-writeup), **12월 9일 표기**, [MSRC 공지](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748), **현재 화면 12월 9일 공개·10일 수정 표기**를 함께 읽었다.

## 핵심 내용

- **경로를 해석하는 규칙이 달랐다.** 발견자 분석은 ASP.NET의 레거시 경로 처리와 cookieless URL 재작성 과정의 경로·쿼리 구분 오류를 연결한다. IIS가 검사한 경로와 ASP.NET이 실제 사용한 파일 경로의 의미가 어긋날 수 있다.
- **파일 이름이 생성 코드의 입력이 됐다.** ASP.NET의 VB.NET 소스 생성에서 파일 이름이 디버그 지시문에 삽입된다. 허용된 Unicode 문자가 VB 구문으로 해석되는 조건과 경로 오류가 결합해, 신뢰하지 않은 URL의 일부가 실행 코드가 되는 구조를 설명한다.
- **설치 버전과 호환 설정을 구분한다.** 최신 .NET Framework를 설치했더라도 애플리케이션의 호환 대상에 따라 레거시 경로 처리가 켜질 수 있다. MSRC는 런타임 컴파일을 사용하는 영향 애플리케이션을 설명하며, .NET Core·.NET 5+는 영향받지 않는다고 명시한다.

## 공격과 방어 관점

**공격자 관점:** 요청 검증·파일 경로·컴파일 입력의 경계가 연속으로 어긋난다. 성공 시 권한은 영향받는 웹 애플리케이션의 권한이며 곧바로 SYSTEM·도메인 관리자 권한을 얻는다고 쓰지 않는다. 공격 요청·PoC는 실행하지 않았다.

**방어 관점:** MSRC는 영향받는 Windows·Windows Server에 해당 .NET Framework 보안 업데이트를 설치하고 재시작하도록 안내한다. IIS만 업데이트했는지 또는 .NET 4.8이 설치됐는지로 끝내지 말고 제품·OS별 공지의 수정 패키지를 확인해야 한다. ZDI는 같은 컴파일 경로를 쓰는 Exchange·SharePoint도 기반 .NET 수정 범위에 포함될 수 있다고 설명한다. 내 후속 조사 방향은 비정상 요청과 IIS 작업 프로세스의 자식 실행·설정 접근을 연결하는 것이며, WAF 문자열 하나를 패치 대체책으로 제시하지 않는다.

## 확인 상태

- **확인:** CVE·보안 업데이트·상세 분석 공개. 발견자 글은 공개 PoC와 GreyNoise의 실제 악용 관찰을 후속 정보로 인용한다. 이는 **12월 10일 확인한 상태**이며 9일 선정 X 자체가 그 악용을 확인한 것으로 쓰지 않는다.
- **미확인·한계:** 원공개 시점 MSRC 평가는 Exploited: No / More Likely이고 후속 발견자 글은 악용 관찰을 인용한다. 서로 다른 시점의 평가를 구분했다. 최초 악용의 정확한 한국 날짜·전체 피해 규모는 이번 읽은 자료만으로 확정하지 않았다.
- **수행 범위:** X 게시물과 연결 원문·보완 1차 자료를 읽었다. 공격 코드·악성코드·진단 도구를 실행하거나 실제 시스템을 변경하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-10 (대상 12-09) | 웹 취약점 · IIS · 코드 주입 | **NemesIIS에서 URL 해석 차이가 ASP.NET 코드 실행으로 이어진 이유:** NemesIIS는 IIS·ASP.NET의 경로 해석과 동적 VB.NET 코드 생성의 결함이 결합한 인증 전 RCE이며, 영향받는 .NET Framework 보안 업데이트와 재시작이 필요하다. | [TrendAI Zero Day Initiative @thezdi · 2026-12-09](https://x.com/thezdi/status/2130387202639286454) | [Searchlight 원인 분석](https://www.slcyber.io/research/nemesiis-writeup) |

심층 분석 주제: 허가된 실습 환경에서 동일 요청의 IIS 경로·ASP.NET 경로·생성 코드가 각각 어떻게 달라지는지 비교하기.
