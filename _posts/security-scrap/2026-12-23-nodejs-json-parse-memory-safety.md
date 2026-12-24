---
layout: post
title: "2026-12-23 | Node.js JSON.parse의 메모리 손상과 예외 처리의 한계"
nav_title: "12.23 · Node.js JSON.parse"
date: 2026-12-23
timeline_date: "2026-12-23"
categories: [security-scrap]
tags: [보안이슈, Nodejs, V8, 메모리안전성, CVE-2026-143945]
description: "예외 처리 후에도 남는 파서 메모리 손상, 공개 DoS와 조건부 RCE, 런타임 교체·재시작을 구분했다."
published: true
---

잘못된 JSON을 `try/catch`로 처리했더라도 런타임 메모리가 이미 손상됐다면 안전할까. Node.js의 CVE-2026-143945 분석과 프로젝트 공지를 읽었다.

**대상일은 2026-12-23, 실제 조사·작성일은 2026-12-24(KST)**다. X는 **12월 23일 11:51 KST**, Microsoft 분석은 **22일** 공개다. 수정 릴리스 26.15.1은 **17일** 배포됐으며, Node.js 공지는 현재 마지막 수정도 17일로 표시한다. 수정 릴리스·보안 안내·새 분석을 구분했다.

- **분야:** 취약점 분석 · Node.js/V8 · 메모리 안전성
- **선정 이유:** 문법 오류 처리와 메모리 안전성의 차이, 서비스 거부와 코드 실행의 악용 조건을 구분하기 위해 골랐다.
- **한 줄 요약:** 특정 비정상 JSON을 거부한 뒤에도 V8 파서의 메모리 손상이 남을 수 있어 Node.js 런타임 업데이트·프로세스 재시작·컨테이너 재배포가 필요하다.
- **X 출처:** Microsoft Threat Intelligence `@MsftSecIntel`, **2026-12-23 11:51 KST**, [개별 게시물](https://x.com/MsftSecIntel/status/2135568840683646999).
- **원문 출처:** Microsoft Security Research, *Defending against a critical JSON.parse vulnerability in Node.js*, **2026-12-22**, [기술 분석](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/). The Node.js Project, *Node.js 26.15.1 fixes a critical vulnerability in JSON.parse*, **현재 12월 17일 수정 표시**, [공식 보안 공지](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)로 대조했다.

## 핵심 내용

- **SyntaxError가 메모리 손상을 되돌리지는 않는다.** Microsoft는 V8 14.6 JSON 파서의 use-after-free로 설명한다. 해제된 메모리를 다시 사용하는 문제이며, Node.js 공지는 깊게 중첩된 비정상 입력을 거부한 뒤 내부 상태가 손상될 수 있다고 안내한다.
- **공개 DoS와 제한적인 RCE 재현을 나눠야 한다.** 공개 PoC는 프로세스 종료를 보여준다. 공급사가 재현한 비공개 RCE는 응답 크기 제어·정확히 일치하는 Node.js 빌드·HTTP 역방향 프록시 없는 직접 연결이 필요했다. 이는 그 재현의 조건이지 모든 잠재적 공격을 제한하는 보장은 아니다. nginx 뒤에서도 DoS 위험은 남는다.
- **런타임 교체가 필요하다.** Node.js 26은 26.15.1 이상, 27 alpha는 27.0.0-alpha.0.4.0 이상으로 수정된다. Node.js 22·24는 해당 취약 코드가 없는 V8을 사용해 영향을 받지 않는다고 프로젝트가 설명한다. 기존 프로세스와 오래된 기반 이미지의 컨테이너도 교체해야 한다.

## 공격과 방어 관점

**공격자 관점:** 인증 전 JSON이 런타임 파서에 도달하는 경계가 중요하다. 코드 실행이 성립해도 우선 Node.js 프로세스의 권한으로 동작하므로 서버 최고 권한 획득과 같은 뜻은 아니다.

**방어 관점:** 인터넷 노출 JSON 엔드포인트부터 수정 런타임으로 전환하고 모든 Node 프로세스를 재시작한다. 컨테이너 기반 이미지·CI 설정까지 갱신해 취약 버전 재배포를 막아야 한다. 역방향 프록시·WAF·예외 처리는 근본 수정이 아니다. 크래시·비정상 요청·Node의 예상 밖 자식 프로세스는 조사 단서이지만, 그 자체로 이 CVE의 실제 악용을 확정할 수 없다.

## 확인 상태

- **확인:** CVE·패치·공개 DoS PoC, 프로젝트 보안팀의 조건부 RCE 재현 설명.
- **실제 악용:** Microsoft는 **12월 22일 기준** 고객 침해·악용을 관측하지 않았고 Node.js도 야생 악용을 보고하지 않았다고 설명한다. 전 세계 악용 부재나 이후 상태까지 보장하는 말은 아니다.
- **미확인:** 다른 빌드의 RCE 안정성·실제 피해 규모. 원문의 잠재 공격 체인을 실제 사고 경로로 쓰지 않았다. PoC·진단·탐지 쿼리는 실행하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-24 조사·작성 / 대상 12-23 | 메모리 안전성 · Node.js | **JSON.parse CVE-2026-143945:** 예외 처리 뒤에도 메모리 손상이 남아 DoS·조건부 RCE가 가능하므로 런타임 수정과 실행 프로세스 교체가 필요하다. | [Microsoft · 12/23](https://x.com/MsftSecIntel/status/2135568840683646999) | [분석](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/) · [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) |

심층 분석 주제: 안전한 파서 실습에서 문법 예외·메모리 오류·프로세스 종료를 구분하고 런타임 교체 후 실행 버전 확인 방법을 정리하기.
