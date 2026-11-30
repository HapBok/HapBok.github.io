---
layout: post
title: "버전 태그를 믿었는데 코드가 바뀌었다: tj-actions 공급망 침해 발표 리뷰"
nav_title: "tj-actions 공급망 침해 리뷰"
date: 2026-11-30
timeline_date: "2026-11-30"
categories: [analysis-conference]
tags: [컨퍼런스리뷰, Black-Hat-USA-2025, GitHub-Actions, 공급망공격, CI-CD]
description: "Black Hat USA 2025의 tj-actions 침해 발표를 바탕으로, 버전 태그 변경이 빌드 로그의 비밀 정보 노출로 이어진 과정과 대응을 살펴봤다."
published: true
---

GitHub Actions 워크플로에 외부 도구를 추가할 때는 보통 이름과 버전을 적는다. `tj-actions/changed-files@v35`처럼 말이다. `changed-files`는 변경된 파일을 찾는 도구인데, 2025년 3월에는 이 Action을 실행한 일부 워크플로에서 비밀 정보가 빌드 로그에 출력됐다.

취약점 분석과 레드팀에 관심이 있어, 공격자가 이미 신뢰받던 Action을 어떻게 악용했는지 살펴보려고 이 발표를 골랐다. Black Hat USA 2025의 **When ‘Changed Files’ Changed Everything**에서 Varun Sharma와 Ashish Kurmi는 침해를 발견한 과정과 악성 코드의 동작, 사고 대응을 설명한다. **워크플로 파일은 그대로인데 어떻게 다른 코드가 실행됐을까?** 이 질문을 중심으로 발표를 봤다. [[1]](https://www.youtube.com/watch?v=-BCngzJC1Rc) [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf)

공식 영상을 끝까지 재생하고 화면과 영어 자동 자막으로 내용을 확인했다. 기술적인 부분은 발표 자료와 사고 분석에 대조했다. 공격을 직접 재현하지는 않았다.

## 버전 번호처럼 보이는 `@v35`

GitHub Actions는 코드 변경 같은 이벤트가 생기면 테스트나 배포 작업을 자동으로 실행한다. 작업은 **러너**라는 실행 환경에서 진행된다. 개발자는 다른 저장소의 Action을 가져와 작업에 넣을 수 있다. `changed-files`는 바뀐 파일의 목록을 알려준다. 발표 속 예시에서는 Terraform 설정 파일이 바뀌었을 때만 배포 단계를 실행하는 데 이 목록을 쓴다.

`@v35`는 버전처럼 보이지만, 여기서는 실행할 코드를 가리키는 **태그**다. 태그가 어느 커밋을 가리키는지 바뀌면 워크플로의 한 줄은 그대로여도 다음 실행에서 가져오는 코드가 달라질 수 있다. GitHub의 보안 문서도 태그가 이동하거나 삭제될 수 있음을 위험 요소로 설명한다. [[5]](https://docs.github.com/en/actions/reference/security/secure-use)

워크플로 작성자는 Action 이름과 태그를 선택한다. 태그가 가리키는 커밋은 Action 저장소 쪽에서 바꿀 수 있다. 공격자가 그 참조를 바꿀 권한을 얻으면 사용자의 워크플로를 수정하지 않고도 실행 코드를 바꿀 수 있다.

## 평소와 다른 연결이 알려준 것

발표팀인 StepSecurity는 2025년 3월 14일, `changed-files`가 실행된 러너에서 평소 보지 못한 `gist.githubusercontent.com` 연결을 탐지했다고 보고한다. 변경 파일을 찾는 Action이 메모리 덤프 스크립트를 내려받을 이유가 없으니 조사할 만한 신호였다. 조사 결과 여러 버전 태그가 같은 악성 커밋을 가리키고 있었다. 발표의 [9~12분 탐지와 조사](https://www.youtube.com/watch?v=-BCngzJC1Rc&t=540s)는 네트워크 연결에서 태그 변경을 확인하는 흐름을 보여준다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf) [[3]](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)

태그가 가리킨 커밋은 더 특이했다. [12~15분 분석](https://www.youtube.com/watch?v=-BCngzJC1Rc&t=720s)에 따르면 악성 커밋은 원본 저장소의 브랜치가 아니라 포크에 있었다. 발표자는 이를 *imposter commit*이라고 불렀다. 포크는 누구나 만들 수 있지만, **원본 저장소의 태그를 그 커밋으로 옮기려면 원본에 대한 쓰기 권한이 필요하다.** 원본의 브랜치 기록만 훑어서는 악성 코드를 놓칠 수 있다는 점이 이 장면의 핵심이다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf)

여기서 연결의 의미를 구분해야 한다. 확인된 `gist.githubusercontent.com` 접속은 악성 스크립트를 **내려받는 동작**이었다. 그것만으로 비밀 정보가 그 주소로 전송됐다고 말할 수는 없다. 실제 노출 경로로 발표팀이 지목한 곳은 **빌드 로그**다. StepSecurity는 비밀 정보가 별도의 외부 네트워크 목적지로 전송됐다는 증거는 없다고 밝혔다. [[3]](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)

## 비밀 정보가 남은 곳은 빌드 로그였다

발표 자료의 악성 코드 분석에 따르면, 바뀐 Action은 러너에서 `memdump.py`를 받아 실행했다. 이 스크립트는 GitHub Actions의 `Runner.Worker` 프로세스를 찾아 메모리 내용을 읽어 저장했다. 악성 Action은 그 내용에서 비밀 정보에 해당하는 값을 골라 두 번 Base64로 인코딩한 뒤 로그에 출력했다. **Base64는 암호화가 아니라 표현 방식을 바꾸는 인코딩**이다. 로그에 원래 값이 그대로 나타나지 않는다고 안전한 것은 아니다. GitHub도 변형·인코딩된 비밀 정보의 자동 가리기를 보장하지 않는다고 안내한다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf) [[5]](https://docs.github.com/en/actions/reference/security/secure-use)

변경 파일 목록을 얻으려고 불러온 코드가 같은 작업 환경에서 동작하며 프로세스와 비밀 정보에 접근했다. 공개 저장소의 빌드 로그에 값이 남으면 저장소 밖에서도 읽힐 수 있다. Action에 맡긴 작은 작업이 러너의 비밀 정보와 로그의 공개 범위에까지 닿은 셈이다.

[19분대 시연](https://www.youtube.com/watch?v=-BCngzJC1Rc&t=1180s)에서는 정상 실행과 악성 코드 실행을 비교한다. 발표팀은 복제한 저장소에서 공격을 재현했다. 실제 피해 저장소의 실행 기록을 보여준 것은 아니다. 이 시연은 코드가 어떻게 동작하는지 보여주지만, 피해 규모까지 입증하지는 않는다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf)

## 23,000개라는 숫자의 의미

발표팀은 당시 `changed-files`가 **23,000개가 넘는 공개 저장소**에서 사용됐다고 설명한다. 그 수가 곧 피해 저장소 수는 아니다. 실제 영향을 확인하려면 침해 기간에 해당 태그를 실행했는지, 작업에 비밀 정보가 제공됐는지, 로그에 값이 남았는지 따져야 한다. 발표 자료의 악성 코드는 Linux 러너에서 실행되도록 작성돼 있었다. 로그가 공개돼 있었는지에 따라 외부에서 그 값을 읽을 수 있는지도 달라진다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf) [[3]](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)

발표의 [21~27분 침해 경로](https://www.youtube.com/watch?v=-BCngzJC1Rc&t=1260s)는 `reviewdog` Action을 거쳐 SpotBugs 쪽으로 거슬러 올라간다. 발표자는 이 부분에서 독립 연구자와 Unit 42의 조사를 인용한다. 한 프로젝트에서 얻은 권한이 다른 프로젝트의 자동화와 관리 토큰을 거쳐 전파될 수 있다는 분석이다. 발표가 코드와 시연으로 직접 보여준 것은 **태그 변경, 러너의 악성 동작, 로그 노출**이다. 선행 침해 경로는 발표가 인용한 외부 조사와 함께 읽어야 한다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf) [[4]](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)

## 실행할 코드와 실행 중인 러너를 함께 본다

발표자는 러너 감시, 허용할 Action 목록 관리, 외부 Action의 커밋 고정, 침해 시 대응 절차를 제안한다. [33분대 권고 화면](https://www.youtube.com/watch?v=-BCngzJC1Rc&t=2010s)에는 러너 감시에 활용할 수 있는 도구들도 나온다. [[2]](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf)

실행 **전**에는 태그 대신 검토한 전체 커밋 SHA를 지정하면 태그 이동 때문에 다음 실행 코드가 바뀌는 위험을 줄일 수 있다. 이때 SHA가 원래 Action 저장소의 커밋인지 확인해야 한다. 필요한 권한과 비밀 정보만 작업에 제공하는 것도 노출 범위를 줄인다. SHA로 고정했더라도 업데이트할 때 새 코드를 다시 검토해야 한다. [[5]](https://docs.github.com/en/actions/reference/security/secure-use)

[39분대 질의응답](https://www.youtube.com/watch?v=-BCngzJC1Rc&t=2330s)에서는 커밋 서명으로 이 공격을 막을 수 있느냐는 질문이 나왔다. 발표자는 브랜치 병합에 서명을 요구하는 정책이 있어도, 이미 신뢰한 태그의 대상이 바뀌면 실행 시점에 자동으로 차단되지는 않는다고 답했다. **서명 여부뿐 아니라 워크플로가 실제로 어떤 커밋을 실행하는지** 확인해야 한다는 뜻으로 이해했다. [[1]](https://www.youtube.com/watch?v=-BCngzJC1Rc)

실행 **후**에는 예상하지 못한 네트워크 연결이나 프로세스 동작이 조사 출발점이 된다. 이 사고처럼 침해가 알려졌다면 어떤 워크플로가 해당 Action을 사용했고 언제 실행됐는지 찾고, 로그에 노출된 값이 있는지 확인해야 한다. 노출된 비밀 정보는 교체하고, 그 자격 증명으로 이어진 활동도 살펴봐야 한다. 연결 하나가 곧 침해의 확증은 아니지만, 평소 동작을 알고 있어야 무엇이 달라졌는지 물을 수 있다. [[3]](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)

이 사례에서 공격자는 **개발자가 이미 실행하도록 허용한 자동화**를 노렸다. 워크플로에 적힌 Action 이름만 봐서는 실제 실행된 커밋과 그 코드가 접근할 수 있는 비밀 정보를 알기 어렵다. 남는 질문은 작업에 제공한 권한과 비밀 정보를 얼마나 줄일 수 있느냐는 것이다. GitHub Actions의 권한 설정과 태그·SHA 참조 방식을 작은 예제로 비교해 볼 문제다. 이번 글에서는 실습이나 공격 재현까지 수행하지 않았다.

## 발표와 참고 자료

- 컨퍼런스: **Black Hat USA 2025**. 발표 연도는 2025년이며, 공식 영상의 업로드일은 **2026년 4월 1일**이다.
- 발표: **When ‘Changed Files’ Changed Everything: Uncovering and Responding to the tj-actions Supply Chain Breach**
- 발표자: **Varun Sharma, Ashish Kurmi**
- [1] [Black Hat 공식 발표 영상](https://www.youtube.com/watch?v=-BCngzJC1Rc)
- [2] [Black Hat 공식 발표 자료](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Sharma-When-Changed-Files-Changed-Everything-Uncovering-and-Responding-to-the-tj-actions-Supply-Chain-Breach-Wednesday.pdf)
- [3] [StepSecurity 사고 분석](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)
- [4] [Unit 42 후속 조사](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)
- [5] [GitHub Actions 보안 안내](https://docs.github.com/en/actions/reference/security/secure-use)
