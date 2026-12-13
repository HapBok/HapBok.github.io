---
layout: post
title: "2026-12-11 | IIS 긴급 패치와 패치 후에도 남을 수 있는 machine key 악용"
nav_title: "12.11 · IIS 긴급 패치·키 노출"
date: 2026-12-11
timeline_date: "2026-12-11"
categories: [security-scrap]
tags: [보안이슈, IIS, ASPNET, 접근통제, 침해대응, CVE-2026-105519]
description: "실제 악용이 확인된 IIS 취약점의 인증·접근 제한 조건을 살펴보고, 긴급 업데이트·재시작과 유출 키 조사를 구분했다."
published: true
---

IIS 패치를 적용했더라도 공격자가 이미 애플리케이션의 키를 가져갔다면 대응이 끝났다고 볼 수 있을까. 오늘은 Microsoft가 실제 악용을 확인하고 긴급 업데이트를 공개한 CVE-2026-105519를 읽었다. 9일 대상 글에서 정리한 NemesIIS(CVE-2026-142748)와는 다른 취약점이다. 새 접근 경로를 막는 패치와 이미 노출된 비밀정보를 정리하는 대응을 구분하는 데 집중했다.

X 게시 시각은 **2026-12-11 04:21 KST**로 조사 시점인 11일 저녁 기준 최근 24시간 안에 해당한다. 공식 블로그는 **12월 10일**, 현재 Security Update Guide 화면은 **12월 11일**을 공개 날짜로 표시한다. 출처별 표시를 구분했으며, 최초 공격·피해 발생일은 공개되지 않았다.

- **분야:** 웹 보안 · 접근통제 · IIS · 침해대응
- **선정 이유:** 경로 해석과 접근통제의 경계를 이해하고, 패치 적용을 자격 증명·후속 침해 조사까지 연결하기 위해 선정했다.
- **한 줄 요약:** Microsoft는 특정 ASP.NET 인증·접근 제한 구성을 사용하는 IIS에서 CVE-2026-105519의 실제 악용을 확인했으며, 긴급 업데이트·재시작과 함께 의심 장비의 machine key 노출 여부를 조사하도록 권고했다.
- **X 출처:** Microsoft Security Response Center `@msftsecresponse`, **2026-12-11 04:21 KST**, [개별 게시물](https://x.com/msftsecresponse/status/2131106968961991013). 공급사 보안 대응 계정이 연결한 공식 공지와 CVE 항목을 대조했다.
- **원문 출처:** MSRC, *Customer guidance for the out-of-band IIS security update CVE-2026-105519*, **2026-12-10 공개·같은 날짜의 수정 이력 표기**, [공식 고객 지침](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519). 기술 조건과 수정 대상은 [MSRC CVE 항목](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519), **현재 화면 12월 11일 공개 표기**로 확인했다.

> **2026-12-14 정정:** MSRC의 12월 12일 수정 지침을 확인해, 긴급 Windows 업데이트가 별도 .NET Framework 수정까지 포함한다는 기존 설명을 바로잡았다. 인증·접근 제한 조건과 서비스 거부 영향도 수정 지침에 맞춰 보완했다. [12월 13일 대상 후속 기록](https://hapbok.github.io/posts/iis-dotnet-update-scope-clarification/)에 변경 근거를 정리했다.

## 핵심 내용

- **영향은 인증·접근 제한 구성에 따라 달라진다.** 수정된 MSRC 지침은 ASP.NET Forms 인증 또는 URL 기반 권한 부여를 사용하는 애플리케이션에서 특정 접근 제한을 우회할 수 있다고 설명한다. 서비스 거부는 애플리케이션의 인증 방식과 무관하게 발생할 수 있다고도 명시한다. 모든 영향이 같은 설정 조건을 요구한다고 해석하지 않아야 한다. [수정된 공식 조건](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)
- **접근 제한 우회 이후의 영향은 구성에 따라 달라진다.** 보호된 기능 접근·정보 노출·서비스 거부가 가능하며 최악의 경우 원격 코드 실행으로 이어질 수 있다. CVE 제목이 RCE라고 해서 모든 영향 서버에서 즉시 같은 권한의 코드 실행이 성립한다고 확대하지 않았다. [공식 영향 설명](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)
- **Windows 업데이트와 별도 .NET 업데이트, 서버 재시작을 확인해야 한다.** 12월 10일 Windows 긴급 업데이트에는 8일 월간 Windows 수정이 포함되지만, CVE-2026-142748를 수정하는 8일 .NET Framework 업데이트는 포함되지 않는다. 두 업데이트가 적용되는 환경에서는 각각 설치해야 하며, IIS 재시작이나 애플리케이션 풀 재활용만으로는 충분하지 않다. 두 업데이트를 먼저 설치하면 한 번의 서버 재시작으로 함께 반영할 수 있다. [정정된 설치 지침](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)

## 공격과 방어 관점

**공격자 관점:** 지켜야 할 경계는 요청이 가리키는 경로와 그 경로에 대한 접근 제한이다. 경로 동등성 오류라는 분류는 같은 자원을 서로 다른 표현으로 처리할 때 권한 검사가 일관되는지 살펴봐야 한다는 의미로 이해했다. 이는 공개 분류에서 도출한 내 해석이다. 구체적인 내부 함수·우회 문자열·수정 코드가 이번 공지에 공개됐다고 쓰지는 않는다.

후속 대응에서는 ASP.NET의 **machine key**도 중요하다. 이 키는 Web Forms의 페이지 상태인 ViewState를 위·변조로부터 보호하는 검증·암호화에 사용될 수 있다. Microsoft의 [2025년 기술 설명](https://www.microsoft.com/en-us/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/)은 키를 아는 공격자가 악성 ViewState를 정상 검증에 통과시키는 위험을 설명한다. 이 과거 사례의 공격자·악성코드가 이번 IIS 공격과 같다는 뜻은 아니다.

**방어 관점:** 인터넷에 노출됐거나 민감·핵심 업무를 처리하는 서버부터 업데이트하고, 나머지 영향 시스템에도 배포한 뒤 설치 성공과 필요한 재시작을 확인한다. 침해가 의심되면 키와 다른 비밀정보가 노출됐는지 조사해야 한다. 공급사는 유출된 키가 패치 후 접근 유지에 쓰일 수 있다고 경고한다. 키 교체만으로 백도어나 기존 공격자 접근을 제거할 수도 없으므로 패치·장비 조사·복구가 함께 필요하다. 키 변경은 인증과 보호된 애플리케이션 데이터에 영향을 줄 수 있어 제품·웹팜 구성에 맞는 절차가 필요하다. [공식 대응 지침](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)

원문에는 IIS 작업 프로세스의 의심스러운 .NET 어셈블리 로드, 웹셸·후속 활동 등 Defender 탐지가 제시돼 있다. 내 조사 방향은 이런 알림을 웹 요청·프로세스·설정 접근 기록과 연결하는 것이다. 단일 알림을 이 CVE 악용의 확정 증거로 쓰거나, 알림이 없다는 이유로 안전하다고 판단하지 않는다. Azure Front Door를 이미 사용하는 환경의 WAF 보호도 임시 노출 감소 수단으로 안내하지만, 공급사는 이를 보안 업데이트의 대체책으로 인정하지 않는다.

## 확인 상태

- **확인:** CVE·긴급 업데이트 공개, 공급사의 실제 악용 확인. MSRC는 `Publicly disclosed: Yes`, `Exploited: Yes`로 표시한다. CVSS 3.1 기본 점수는 **8.1**이며 공급사 심각도 분류는 **Critical**이다. 점수와 제품의 심각도 분류를 구분했다.
- **미확인:** 최초 악용 시점·공격자·전체 피해 규모, 이번 공격에서 실제로 키를 탈취한 장비의 범위, 내부 수정 함수와 전체 공격 체인. 공개 여부 표기를 실행 가능한 공개 PoC를 직접 확인했다는 뜻으로 해석하지 않았다.
- **수행 범위:** X와 연결 공지, CVE 항목, 연결된 machine key 보완 자료를 읽었다. PoC·진단 도구를 실행하거나 서버·키·방화벽 설정을 변경하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-11 | 웹 · 접근통제 · 침해대응 | **IIS CVE-2026-105519:** 특정 인증·접근 제한 구성에서 실제 악용이 확인돼 긴급 업데이트·재시작과 노출 키·후속 침해 조사가 함께 필요하다. | [MSRC · 12/11](https://x.com/msftsecresponse/status/2131106968961991013) | [공식 고객 지침](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) |

심층 분석 주제: 허가된 IIS 실습 환경에서 경로별 권한 검사와 machine key 노출이 각각 어떤 신뢰 경계에 영향을 주는지 분리해 확인하기.
