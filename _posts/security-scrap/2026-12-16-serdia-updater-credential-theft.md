---
layout: post
title: "2026-12-16 | SerDia 업데이트 공급망 공격과 자격 증명 노출 대응"
nav_title: "12.16 · SerDia 공급망 공격"
date: 2026-12-16
timeline_date: "2026-12-16"
categories: [security-scrap]
tags: [보안이슈, 공급망, SerDia, 자격증명, AI보안]
description: "SerDia 악성 업데이트의 전달·자동 실행·인증 자료 수집 경로를 읽고, AI 관여 판단과 확인된 관측·대응을 구분했다."
published: true
---

정상 업데이트 프로그램이 악성 파일을 내려주면 신뢰를 어디서 다시 확인해야 할까. SerDia 진단 소프트웨어의 업데이트 경로를 악용한 공격에 대한 Microsoft의 새 분석을 읽었다. AI 사용 여부보다 먼저, 업데이트 전달·자동 실행·자격 증명 접근이 어떻게 연결됐는지 정리했다.

**대상일과 실제 조사·작성일은 2026-12-16(KST)**다. 선정 X는 **12월 15일 04:03 KST**로, **16일 03:50 KST 조사 시작 기준 최근 24시간** 안이다. 보고서는 사이트 기준 **12월 14일** 공개됐다. Microsoft의 첫 관측은 **12월 2일 19:00 UTC(12월 3일 04:00 KST)**이며, 광범위 배포는 **12월 3일 01:00 UTC(같은 날 10:00 KST)**부터다. 이번 소식은 앞서 Field Effect가 보고한 공급망 공격의 실행 경로·수집 기능·대응과 AI 프레임워크 관여에 대한 추가 분석이다.

- **분야:** 공급망 보안 · 자격 증명 · AI 보안
- **선정 이유:** 신뢰된 배포 경로가 무너진 뒤 남는 자동 실행과 계정 위험을 연결하고, AI 관여에 대한 판단과 관측을 구분하기 위해 골랐다.
- **한 줄 요약:** Microsoft는 SerDia 업데이트 경로에서 악성 스크립트가 배포·반복 수정된 공격을 분석했으며, 장비 격리·배포 중단·지속성 제거와 자격 증명 교체·세션 폐기를 함께 권고했다.
- **X 출처:** Microsoft Threat Intelligence `@MsftSecIntel`, **2026-12-15 04:03 KST**, [개별 게시물](https://x.com/MsftSecIntel/status/2132552143601017020). Microsoft 위협 분석 계정 소개와 연결된 공식 연구를 대조했다.
- **원문 출처:** Microsoft Security Research·Suriyaraj Natarajan·Geoff McDonald·Caroline Royster, *Agentic offensive framework used in software supply chain attack affecting hundreds*, **2026-12-14 공개**, [공식 분석](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

## 핵심 내용

- **신뢰된 업데이트 경로가 파일 전달에 사용됐다.** Microsoft는 SerDia의 `DeutzUpdateTool.exe`가 악성 스크립트·실행 파일·바로가기·DLL을 기록한 것을 관측했다. 별도 업데이트 호스팅 경로가 공격에 이용됐으며, 공식 `deutz.com` 자체가 침해됐다는 징후와 구분한다. 특정 업데이트 PHP 파일의 침해 여부까지 직접 확인한 것은 아니라고 명시한다.
- **파일 수신과 실행 사이에 시차가 있었다.** 전체 사용자 Startup 폴더에 배치된 파일은 이후 로그인할 때 Explorer·Windows Script Host를 통해 실행된다. 스크립트는 브라우저·Windows·클라우드·개발 도구의 인증 자료 등을 수집 대상으로 삼았다. 코드에 적힌 수집 대상 목록은 각 장비에서 실제 유출된 정보 목록과 같지 않다.
- **AI 프레임워크 사용은 근거를 붙인 분석 판단이다.** 수집 스크립트 7개 버전이 2시간 안에 재배포된 사실과 작업별 명명 패턴 등을 근거로 Microsoft는 공격 자동화 프레임워크(AOF) 사용을 평가한다. ARTEX 파생 여부의 신뢰도는 더 낮다고 밝힌다. 파일명과 빠른 수정만으로 AI가 공격을 지휘했다고 독립적으로 확정할 수는 없다. [분석 근거](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)

## 공격과 방어 관점

**공격자 관점:** 업데이트 배포 주체에 부여한 신뢰가 사용자 장비의 자동 실행과 로컬 인증 자료 접근으로 이어진 경로가 핵심이다. 이미 확보한 업데이트 채널로 수집 로직을 다시 배포할 수 있어 매번 새 침투가 필요하지 않았다. 다만 이 보고서만으로 배포 호스팅을 처음 침해한 취약점이나 모든 실행 단계의 권한을 확정할 수는 없다.

**방어 관점:** Microsoft는 악성 실행 장비 격리와 영향받는 업데이트 경로 중단, 재배포 경로 확인을 권고한다. Startup과 다른 지속성 위치를 점검하고, 깨끗한 관리 장비에서 노출 가능 자격 증명을 교체하며 세션·토큰도 폐기해야 한다. 진단 프로그램을 재설치하는 것만으로 외부에 배치된 지속성 파일이 제거되지는 않는다. 실행이 관측되지 않은 수신 장비도 다음 로그인 때 실행될 수 있어 확인 대상이다.

탐지는 업데이트 프로그램의 자동 실행 위치 쓰기 → 로그인 후 스크립트 실행 → 자격 증명 관련 접근·외부 전송을 연결하는 방향으로 읽었다. 원문은 Defender 탐지와 헌팅 쿼리를 제공하지만, **파일 이벤트는 실행 증거가 아니며 도메인 접속은 유출 성공 증거가 아니다**. 정상 업데이트·Startup 스크립트도 있으므로 파일·프로세스·프록시 로그를 대조해야 한다. [대응·탐지 지침](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/#mitigation-protection-and-response-recommendations)

## 확인 상태

- **확인:** 조사기관이 관측한 악성 업데이트 전달·파일 배치·실행 경로와 스크립트 기능, 반복 배포 분석·침해 지표 공개. 새 CVE나 특정 제품 패치 발표와 구분한다.
- **연구자 판단:** AOF 사용과 ARTEX 파생 가능성. 특정 프레임워크 사용만으로 같은 공격 조직이라고 연결하지 않는다.
- **미확인:** 각 장비에서 실제 유출된 인증 자료의 전체 목록·전송 성공 범위, 배포 호스팅의 최초 침해 원인, 특정 ARTEX 파생 코드의 확정. 원문은 완료 파일이나 도메인 접촉만으로 데이터 손실을 판단하지 말라고 안내한다.
- **수행 범위:** X 원게시물과 연결 연구를 읽었다. 수집 스크립트·악성 파일·헌팅 쿼리·진단 명령을 실행하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-16 | 공급망 · 자격 증명 · AI 보안 | **SerDia 악성 업데이트 분석:** 신뢰된 배포 경로를 통한 수집 스크립트 공격으로, 파일 제거와 함께 자동 실행·자격 증명·세션 위험까지 조사해야 한다. | [Microsoft · 12/15 KST](https://x.com/MsftSecIntel/status/2132552143601017020) | [공식 분석 · 12/14](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/) |

심층 분석 주제: 무해한 모의 업데이트 파일로 배포·다음 로그인 실행·외부 통신 기록이 각각 무엇을 증명하는지 확인하기.
