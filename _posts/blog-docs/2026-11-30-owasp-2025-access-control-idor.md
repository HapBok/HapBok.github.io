---
layout: post
title: "로그인했는데 남의 주문이 보인다면: OWASP Top 10:2025 A01과 IDOR"
nav_title: "A01 접근 통제 실패와 IDOR"
date: 2026-11-30
timeline_date: "2026-11-30"
categories: [blog-docs]
tags: [OWASP-Top-10, 접근통제, IDOR, 보안학습, KNIGHTS-FRONTIER]
description: "주문 내역을 예로 들어 접근 통제 실패와 IDOR가 생기는 지점, 서버의 권한 확인과 검증 방법을 설명한다."
published: true
---

쇼핑몰에 로그인하면 내 주문 내역을 볼 수 있다. 이때 주소에 들어 있는 주문 번호를 다른 사람의 번호로 바꾸면 어떻게 될까? 그 주문이 보이지 않아야 정상이다. 그런데 서버가 로그인 여부만 확인하고 주문의 주인까지 확인하지 않으면, 다른 사람의 주문이 열릴 수 있다.

KNIGHTS FRONTIER 미션 #30에서 OWASP Top 10:2025의 주제 하나를 골라 공부하게 됐다. 취약점 분석에 관심이 있어 **A01: 접근 통제 실패(Broken Access Control)**를 택했다. OWASP Top 10은 웹 애플리케이션의 주요 보안 위험을 정리한 문서다. 2025년 목록에서 A01은 첫 번째 항목이다. 범위가 넓어서 이 글에서는 먼저 접근 통제가 무엇인지 살펴보고, **IDOR**라는 한 사례에 집중한다. [OWASP Top 10:2025 A01](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)

아래 주문 서비스와 번호는 원리를 설명하기 위한 가상의 예시다. 실제 서비스에 요청을 보내 취약점을 확인한 기록은 아니다.

## 내 주문을 보는 것과 남의 주문을 보는 것

사용자 A의 주문 번호가 `101`, 사용자 B의 주문 번호가 `102`라고 해 보자. A가 로그인해 자기 주문인 101번의 상품과 배송지를 보는 것은 정상이다. 반면 B의 비공개 주문은 A에게 보이면 안 된다. 고객 지원 담당자처럼 업무상 다른 사람의 주문을 볼 권한이 있는 경우라면 별도의 규칙이 적용될 수 있다.

이 규칙을 이해할 때는 두 질문을 나눠야 한다.

- **인증:** 지금 요청한 사람이 누구인가? 로그인은 이를 확인하는 방법 중 하나다.
- **인가:** 확인된 사람이 *이 주문*을 조회하거나 수정해도 되는가? 인가는 흔히 권한 확인이라고 부른다.

A가 로그인했다는 사실은 A의 신원을 알려 줄 뿐, 모든 주문에 대한 권한을 주지는 않는다. 서버는 요청한 사람뿐 아니라 **어떤 대상에 어떤 행동을 하려는지** 함께 판단해야 한다. OWASP는 접근 통제를 사용자가 허용된 권한 밖에서 행동하지 못하게 하는 정책으로 설명한다. [OWASP Top 10:2025 A01](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)

## 주문 번호를 바꿨을 때 경계가 깨진다

A가 자기 주문을 보는 주소가 `/orders/101`이라고 하자. 브라우저는 이 주소를 열면서 서버에 101번 주문을 보여 달라는 **요청**을 보낸다. 여기서 A가 번호를 바꿔 `/orders/102`를 요청한다. 서버가 102번 주문을 찾아 B의 배송 정보를 돌려준다면, 주문을 *찾는 일*은 했지만 A에게 *보여줘도 되는지*는 확인하지 않은 것이다.

이런 문제를 **IDOR(Insecure Direct Object Reference, 안전하지 않은 직접 객체 참조)**라고 한다. 여기서 *객체*는 주문 한 건, 게시글 한 편, 프로필이나 파일처럼 서비스가 다루는 개별 대상이다. *참조*는 그 대상을 가리키는 주문 번호나 파일 이름 같은 값이다. 사용자가 참조 값을 바꿔 원래 접근할 수 없는 대상까지 읽거나 수정할 수 있을 때 IDOR가 된다. MITRE의 [CWE-639](https://cwe.mitre.org/data/definitions/639.html)는 사용자가 바꿀 수 있는 식별자로 다른 사람의 기록에 접근하는 약점을 구체적으로 정의한다. PortSwigger는 데이터베이스 기록뿐 아니라 파일도 이런 대상이 될 수 있다고 설명한다. [PortSwigger IDOR 설명](https://portswigger.net/web-security/access-control/idor)

중요한 것은 **번호가 주소에 보이거나 바뀐다는 사실만으로 취약점이 되지는 않는다**는 점이다. A가 102번을 요청해도 서버가 권한을 확인하고 B의 주문을 반환하지 않는다면, 위 예시의 IDOR는 성립하지 않는다. 주문 번호도 꼭 연속된 숫자일 필요는 없다. 주소 외에 앱이 서버로 보내는 요청의 다른 부분에 들어갈 수도 있다. [OWASP IDOR 예방 지침](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

## IDOR가 A01 전체를 뜻하지는 않는다

A01은 접근 통제가 실패한 여러 상황을 묶는다. OWASP의 2025년 문서는 다른 사용자의 계정을 식별자로 열어 보는 IDOR 외에도, 일반 사용자가 관리자 기능에 접근하거나 API의 수정·삭제 요청에 권한 검사가 빠진 경우 등을 예로 든다. 그러니 IDOR는 A01을 이해하기 위한 사례이지, A01의 다른 문제를 모두 대신하는 이름은 아니다. [OWASP Top 10:2025 A01](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)

주문 사례에서 문제가 실제로 드러나려면 다른 주문을 가리키는 값을 알아내거나 얻을 수 있어야 하고, 서버가 그 주문에 대한 권한을 확인하지 않아야 한다. `101`, `102`처럼 이어지는 번호는 추측하기 쉽다. 하지만 추측하기 어려운 긴 번호로 바꿔도 권한 검사를 생략할 수는 없다. 다른 경로에서 그 번호가 알려졌을 때도 서버는 접근을 거부해야 한다. [OWASP IDOR 예방 지침](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

피해 범위는 어느 기능의 검사가 빠졌느냐에 따라 달라진다. 조회 기능이라면 상품·배송 정보가 노출될 수 있다. 수정이나 삭제 기능에도 같은 실수가 있다면 주문 내용이 바뀌거나 삭제될 수 있다. IDOR라는 이름만 보고 모든 행동이 가능하다고 단정해서는 안 된다.

## 화면에서 숨겼는데도 왜 문제가 생길까

화면에는 A의 주문만 목록으로 보여 주면서, 서버는 전달받은 번호로 **전체 주문 중 하나를 바로 찾도록** 만들 수 있다. 사용자가 목록의 버튼만 누를 것이라고 생각하면 서버의 권한 확인을 빠뜨리기 쉽다. 하지만 브라우저에서 보내는 값은 사용자가 바꿀 수 있다. 화면에 B의 주문 버튼이 없는 것과 서버가 B의 주문 요청을 거부하는 것은 다른 일이다. MITRE도 사용자가 고를 수 있는 청구서 목록을 제한했지만, 실제 조회에서는 해당 청구서에 대한 권한을 확인하지 않은 예시를 제시한다. [MITRE CWE-639](https://cwe.mitre.org/data/definitions/639.html)

서버에서는 주문을 조회할 때 **현재 사용자에게 허용된 주문 범위 안에서** 찾거나, 주문을 찾은 뒤 해당 사용자의 권한을 검사할 수 있다. 조회와 수정·삭제처럼 주문을 다루는 각 요청에서 이 판단이 이루어져야 한다. 허용된다는 근거가 없으면 주문 내용을 보내거나 변경하지 않는다. 단순히 주문 번호를 숨기거나 복잡하게 만드는 것은 이 검사를 대신하지 못한다. [OWASP IDOR 예방 지침](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

수정 후 검증에는 권한이 다른 테스트 계정 두 개가 유용하다. A와 B에게 각각 주문을 만든 뒤, A로 로그인해 A의 주문은 정상적으로 열리고 B의 주문은 열리지 않는지 확인한다. 수정·삭제 기능이 있다면 A의 요청으로 B의 주문이 바뀌지 않는지도 별도로 살펴야 한다. 이때 화면에 정보가 안 보이는지만 확인하지 말고, 서버의 응답에 B의 주문 내용이 실려 오지 않는지도 확인한다. 이는 [OWASP Web Security Testing Guide의 IDOR 테스트 방법](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/)을 주문 예시에 적용해 정리한 **검증 계획**이며, 이 글에서 직접 실행한 결과는 아니다.

주문 번호는 서버에 *어떤 주문을 원하는지* 알려 준다. *그 주문을 보여줘도 되는지*까지 증명하지는 않는다. 접근 통제를 살펴볼 때 로그인 화면의 유무만 볼 게 아니라, 서버가 요청자와 대상 주문 사이의 권한을 매번 확인하는지 살펴야 하는 이유다. 여러 사람이 함께 볼 수 있는 주문이나 문서라면 소유자 한 명만 확인하는 규칙으로 충분하지 않을 것이다. 그런 서비스에서 권한을 어떻게 표현하고 검증할지는 더 살펴볼 질문으로 남겨 둔다.

## 참고 자료

- OWASP, [A01:2025 Broken Access Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/) — A01의 범위와 예방 원칙.
- MITRE, [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — 식별자 변경으로 발생하는 권한 우회의 정의와 예시.
- PortSwigger Web Security Academy, [Insecure direct object references](https://portswigger.net/web-security/access-control/idor) — 기록과 파일에서 나타나는 IDOR 사례.
- OWASP Web Security Testing Guide, [Testing for Insecure Direct Object References](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/) — 서로 다른 계정으로 권한을 확인하는 방법.
- OWASP Cheat Sheet Series, [Insecure Direct Object Reference Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — 객체별 권한 검사와 수정 방법.
