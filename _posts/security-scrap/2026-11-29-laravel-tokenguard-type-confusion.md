---
layout: post
title: "2026-11-29 | Laravel TokenGuard 배열 입력과 인증 우회"
nav_title: "11.29 · Laravel TokenGuard 인증 우회"
date: 2026-11-29
timeline_date: "2026-11-29"
categories: [security-scrap]
tags: [보안이슈, Laravel, 인증, MySQL, 자료형, CVE-2026-114509]
description: "Laravel TokenGuard의 배열 입력이 DB 형 변환과 결합해 인증을 우회하는 원인과 조건, 수정 버전의 문자열 검사를 살펴봤다."
published: true
---

오늘은 Laravel의 **TokenGuard 인증 우회 취약점(CVE-2026-114509)**을 정리했다. 토큰을 확인하는 코드에서 입력이 비어 있는지만 검사하면 충분할까? 발견자의 설명을 보면, 비어 있지 않은 배열이 문자열 토큰처럼 다음 단계로 넘어가면서 사용자 조회의 의미가 달라졌다.

선정한 X 게시물은 **2026년 11월 28일 18:38 KST**에 올라와 조사 시점인 29일 오후 4시 기준 최근 24시간 안에 해당한다. 이번에 읽은 것은 이미 공개·수정된 취약점을 발견자가 구체적인 요청·응답과 원인으로 설명한 글이다. **공식 보안 공지는 10월 19일, 기술 분석은 11월 27일 표기**이며, 오늘 처음 공개된 취약점이나 실제 침해사고로 설명하지 않는다.

- **분야:** 웹 보안 · 인증 · 데이터베이스 형 변환
- **선정 이유:** 입력 자료형 검사와 데이터베이스 비교 규칙이 인증 경계를 어떻게 무너뜨리는지 연결해 보기 위해 선정했다.
- **한 줄 요약:** 특정 MySQL/MariaDB 기반 Laravel TokenGuard 구성에서 문자열 대신 배열로 받은 토큰이 정수 비교 조건으로 처리돼 기존 사용자의 토큰을 몰라도 인증될 수 있으며, 수정 버전은 12.68.0·13.29.0이다.
- **X 출처:** 발견자 Hristijan Manasijev `@kikomanasijev`, **2026-11-28 18:38 KST**, [개별 게시물](https://x.com/kikomanasijev/status/2126611756327792832). 같은 스레드의 [원문 연결 답글](https://x.com/kikomanasijev/status/2126611759431581921)까지 확인했다. 공식 공지의 제보자 `KIKOmanasijev`와 분석 사이트의 GitHub·X 링크를 대조했다.
- **원문 출처:** Hristijan Manasijev, *Bypassing Laravel’s TokenGuard on MySQL with {"api_token": [0]}*, **2026-11-27 표기**, [발견자의 기술 분석](https://www.hristijan.dev/posts/laravel-tokenguard-mysql-auth-bypass).
- **공식 자료:** Laravel, *Token-based API guard Auth Bypass*, **2026-10-19 공개**, [GHSA-f9x3-7vq9-cph6](https://github.com/laravel/framework/security/advisories/GHSA-f9x3-7vq9-cph6). 분석 글에서 연결한 이 공지는 CVE 번호·제보자·수정 버전을 함께 명시한다.

## 핵심 내용

- **어떤 구성인가:** 발견자의 재현은 MySQL/MariaDB와 Laravel 기본 `token` API guard를 사용하며 `hash => false`인 구성이다. guard는 요청에서 사용자를 인증하는 구성 요소다. 이 guard로 보호한 경로에 잘못된 문자열 토큰을 보내면 401로 거부되지만, 분석 글은 `{"api_token": [0]}` 요청으로 HTTP 200과 기존 사용자 식별자를 받은 예시를 제시한다. 이 결과는 발견자의 재현이며 내가 실행한 결과는 아니다. [발견자 분석](https://www.hristijan.dev/posts/laravel-tokenguard-mysql-auth-bypass)
- **왜 통과했나:** 기존 검사는 비어 있지 않은 배열 `[0]`을 통과시켰다. 사용자 조회 계층은 배열을 `whereIn` 조건으로 다루고, 정수 0을 바인딩하면서 `WHERE api_token IN (0)` 형태가 됐다. 발견자는 MySQL/MariaDB가 이 비교에서 숫자가 아닌 문자열 토큰을 0으로 변환해 일치하는 사용자 행을 반환한다고 설명한다. [원인 설명](https://www.hristijan.dev/posts/laravel-tokenguard-mysql-auth-bypass)
- **무엇을 수정했나:** 공식 공지의 수정 버전은 **12.x의 12.68.0, 13.x의 13.29.0**이다. 12.68.0의 `TokenGuard.php`를 읽어 보니 `user()`는 토큰이 문자열이고 비어 있지 않을 때만 사용자 조회로 넘기며, `validate()`도 문자열이 아닌 자격 증명을 거부한다. [공식 공지](https://github.com/laravel/framework/security/advisories/GHSA-f9x3-7vq9-cph6), [수정 버전 소스](https://github.com/laravel/framework/blob/v12.68.0/src/Illuminate/Auth/TokenGuard.php)

## 공격과 방어 관점

**공격자 관점에서 중요한 경계는 외부 요청의 토큰과 서버가 신뢰하는 사용자 행 사이에 있다.** 애플리케이션은 토큰을 검증한 뒤 사용자를 선택해야 한다. 입력 자료형 때문에 조회 조건이 바뀌고, DB가 다른 자료형끼리 비교하면서 의도하지 않은 행을 돌려주면 유효한 토큰을 제시하지 않은 요청이 인증 상태를 얻을 수 있다. 이는 공개 분석을 바탕으로 내가 정리한 신뢰 경계다.

공식 공지는 해당 guard를 쓰는 경로에서 다른 사용자로 인증될 수 있다고 설명한다. 다만 발견자의 예시가 사용자 ID 1을 반환했다고 해서 모든 환경에서 항상 관리자 계정이 선택되는 것으로 단정할 수는 없다. 실제 영향은 조회된 사용자의 권한과 이 인증 방식으로 보호된 경로에 따라 달라진다. Laravel을 사용한다는 사실만으로 재현 조건이 모두 충족된다고 판단하지 않는다. [공식 영향 설명](https://github.com/laravel/framework/security/advisories/GHSA-f9x3-7vq9-cph6)

**방어에서는 설치 버전과 실제 guard·DB 구성을 함께 확인하고 해당 분기의 수정 버전을 적용해야 한다.** 이번 패치에서 눈여겨본 부분은 요청의 자료형을 사용자 조회 계층에 넘기기 전에 제한한다는 점이다. 단순히 토큰 길이나 빈 값만 검사할 것이 아니라, 인증에 쓸 입력이 기대한 자료형인지도 보장해야 한다. [문자열 검사 코드](https://github.com/laravel/framework/blob/v12.68.0/src/Illuminate/Auth/TokenGuard.php)

내가 정리한 운영 점검 방향은 토큰 필드에 배열·객체가 들어온 요청과 그 직후의 인증 성공을 함께 살펴보는 것이다. 이는 공급사가 제공한 탐지 규칙이 아니며, 요청 본문이 로그에 남지 않는 환경에서는 과거 요청의 자료형을 확인하기 어렵다. 토큰 같은 인증 비밀을 새로 평문 로그에 수집하라는 뜻도 아니다. 공개 공지에는 실제 공격을 식별하는 전용 지표나 검증된 탐지 규칙이 제시돼 있지 않다.

## 확인 상태

- **확인:** 취약점·공식 수정 버전 공개, 발견자의 재현 요청·응답 공개, 수정된 문자열 검사 코드 확인. 공식 공지의 심각도는 **Critical, CVSS 4.0 9.2**다.
- **미확인:** 실제 악용·피해 사례, 최초 공격 시점, 피해 규모. 최초 제보일과 수정 릴리스의 정확한 배포 시각도 이번에 별도로 확인하지 않았다. 최신 X 설명 게시일을 취약점 최초 공개일로 대체하지 않는다.
- **정리 범위:** X 스레드·발견자 원문·공식 공지·수정 버전 소스 열람. 취약 버전에서의 공격 재현이나 패치 전후 실행 검증은 수행하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-11-29 | 인증 · DB 형 변환 | **Laravel TokenGuard 인증 우회(CVE-2026-114509):** 특정 MySQL/MariaDB 구성에서 배열 토큰이 정수 비교로 이어져 다른 사용자로 인증될 수 있으며 12.68.0·13.29.0에서 수정됐다. | [발견자 @kikomanasijev · 11/28](https://x.com/kikomanasijev/status/2126611756327792832) | [발견자 분석](https://www.hristijan.dev/posts/laravel-tokenguard-mysql-auth-bypass) · [공식 공지](https://github.com/laravel/framework/security/advisories/GHSA-f9x3-7vq9-cph6) |

심층 분석에서는 허가된 로컬 환경에서 입력 자료형이 PHP·쿼리 빌더·DB 비교를 거치며 어떻게 달라지는지 추적하고, 문자열 검사 전후의 동작을 비교해 보고 싶다.
