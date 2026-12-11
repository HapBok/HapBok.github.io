---
layout: post
title: "2026-12-03 | SoftwareOK 설치 파일 변조와 두 단계 백도어"
nav_title: "12.03 · SoftwareOK 공급망 침해"
date: 2026-12-03
timeline_date: "2026-12-03"
categories: [security-scrap]
tags: [보안이슈, 공급망보안, Windows, 악성코드, 침해대응, SoftwareOK]
description: "Q-Dir·DesktopOK 변조 파일에서 Python RAT와 추가 백도어로 이어지는 공격 경로를 살펴보고, 자동 시작 흔적과 배포 캐시까지 확인해야 하는 이유를 정리했다."
published: true
---

공식 사이트에서 받은 프로그램이 정상적으로 실행된다면 설치 파일도 안전하다고 볼 수 있을까. 이번에는 Q-Dir과 DesktopOK의 변조된 설치 파일이 정상 유틸리티와 백도어를 함께 실행한 사례를 읽었다. 특히 프로그램을 삭제해도 별도로 설치된 백도어와 자동 시작 설정은 남을 수 있다는 점을 중심으로 정리했다.

선정한 X 게시물은 **2026-12-03 11:43 KST**에 올라와 조사 시점인 3일 오후 기준 최근 24시간 안에 해당한다. 연결된 Microsoft 보고서의 공개 날짜 표기는 **12월 2일**이다. 원문은 **11월 9일 기준 이 공급망 침해를 조사했다**고 설명하지만, 이를 최초 변조일이나 최초 피해 발생일로 단정할 수는 없다. 오늘 새로 접한 내용은 이미 알려진 사건에 대한 Microsoft의 상세 분석과 탐지·복구 지침이다.

- **분야:** 공급망 보안 · Windows 악성코드 · 침해사고 대응
- **선정 이유:** 신뢰하던 배포 파일의 실행이 별도 백도어 설치로 이어지는 경계를 이해하고, 프로세스·자동 시작·네트워크 기록을 복구 검증에 연결하기 위해 선정했다.
- **한 줄 요약:** Microsoft는 공식 SoftwareOK 배포·업데이트 경로의 변조된 Q-Dir·DesktopOK 파일이 Python RAT를 설치하고 일부 장비에는 추가 백도어까지 배포한 것을 조사했으며, 유틸리티 교체만으로는 감염을 제거할 수 없다고 설명했다.
- **X 출처:** Microsoft Threat Intelligence `@MsftSecIntel`, **2026-12-03 11:43 KST**, [개별 게시물](https://x.com/MsftSecIntel/status/2128319121188147678). 프로필 소개와 공식 보안 블로그의 계정 링크를 대조했다. 이 게시물이 연결한 보고서를 직접 읽었다.
- **원문 출처:** Microsoft Security Blog, Parth Jomadkar·Sagar Patil·Ivan Macalintal·Asutosha Panigrahi / Microsoft Security Research, *Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor*, **2026-12-02 공개 표기**, [직접 조사 보고서](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/). 본문 날짜에는 공개 시각·시간대가 표시되지 않았다.

## 핵심 내용

- **정상 실행과 악성 설치가 함께 진행됐다.** Q-Dir은 파일 관리자이고 DesktopOK는 바탕화면 아이콘 배치를 저장·복원하는 도구다. 변조된 설치 파일은 정상 프로그램을 실행하면서 별도 구성 요소를 내려받았다. Microsoft는 Q-Dir **12.83.0 업데이트 실행 사례**와 기존 설치본의 업데이트 경로를 관찰했다. 동기화 폴더·공유 위치 등에 놓인 복사본도 조사 대상이며, 이 관찰만으로 패키지 관리자나 저장소 서비스 자체가 침해됐다고 결론 내릴 수는 없다. [배포와 초기 실행 분석](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/#activity-overview)
- **Python 실행 환경까지 함께 설치해 원격 제어를 유지했다.** 설치 구성 요소는 Python 3.9 런타임과 스크립트가 담긴 압축 파일을 받아 `C:\ProgramData\Microsoft\DeviceSync\b2` 아래에 풀었다. DeviceSync RAT는 공격자가 장비를 원격 제어하는 악성 프로그램이다. 사용자 Run 레지스트리 값이나 예약 작업으로 로그인 때 다시 실행됐으며, Microsoft는 이 Python에서 명령 셸이 실행돼 시스템·계정·네트워크 정보를 조회한 것을 관찰했다. Python을 원래 설치하지 않은 장비도 패키지에 포함된 런타임으로 실행될 수 있다. [설치와 지속성 분석](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/#technical-analysis)
- **일부 장비에는 독립적인 추가 백도어가 있었다.** `winhost.exe`·`backgroundTask.exe`는 Python RAT와 별개로 공격자의 명령 서버에 연결됐다. 이 백도어는 `KKKD.PluginHost.`로 시작하는 자식 프로세스를 띄우고 named pipe라는 로컬 프로세스 간 통신 경로로 플러그인과 명령·결과를 주고받았다. 따라서 Python RAT 하나를 찾았다고 후속 구성 요소까지 확인한 것은 아니다. [추가 백도어와 플러그인 분석](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/#stage-3-a-separate-backdoor-runs-native-plugins)

## 공격과 방어 관점

**공격자가 이용한 신뢰는 공식 배포 경로와 정상 프로그램의 실행에 대한 신뢰다.** 설치 파일 안에 들어 있는 정상 유틸리티의 게시자 서명이, 바깥 설치 파일이나 그 파일이 나중에 내려받는 구성 요소까지 인증해 주지는 않는다. 내가 이해한 핵심은 사용자가 기대한 기능이 동작하느냐와 설치 과정 전체가 신뢰할 수 있느냐를 따로 확인해야 한다는 것이다. 실행 파일 이름도 바뀔 수 있으므로 이름만으로 같은 파일인지 판단하기 어렵다.

**방어는 재배포 차단 → 실행 장비 격리·조사 → 두 백도어와 자동 시작 흔적 제거 → 복구 검증으로 이어져야 한다.** Microsoft는 내부 배포 공유·미러·패키지 캐시·동기화 폴더에서 영향 파일을 회수하고, 별도로 신뢰할 수 있는 릴리스와 대조한 뒤 배포를 재개하도록 권고한다. 백도어 실행이 확인된 장비는 격리하고 설치 파일 해시, 부모·자식 프로세스 관계, 예약 작업 정의, Run 값, 프로세스별 통신 기록을 보존해야 한다. 장비의 무결성을 확인할 수 없다면 신뢰할 수 있는 이미지로 재구축하는 방안도 제시한다. [공식 대응 지침](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/#mitigation-and-protection-guidance)

탐지 예시로 원문은 DeviceSync 경로의 `python.exe`·`pythonw.exe`와 에이전트 스크립트 실행, `DeviceSyncUpdate_b2` Run 값, `\UPnp\MicrosoftEdge_dcntel` 예약 작업, 추가 백도어의 플러그인 작업자를 찾는 Defender XDR 쿼리를 공개했다. 나는 이 단서들을 프로세스와 통신 기록을 연결하는 출발점으로 보았다. 예약 작업이 등록됐다는 사실만으로 실행을 입증할 수 없고, 일반적인 Python 사용이나 파일 이름 하나만으로 감염을 확정해서도 안 된다. [공개 헌팅 쿼리](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/#advanced-hunting-queries)

복구 때는 Python 패키지와 Run 값·예약 작업뿐 아니라 추가 백도어·작업자도 별도로 확인해야 한다. 노출이 확인된 자격 증명과 세션은 깨끗한 시스템에서 교체·폐기하고, 통제된 재시작이나 로그인 뒤 재실행·명령 서버 연결이 다시 나타나는지 점검한다. 유틸리티 재설치나 외부 주소 차단만으로 이 과정을 대신할 수는 없다. 탐지 제품의 설정·보안 정보 버전에 따라 수집과 탐지 범위가 달라지며, Python 인터프리터 실행 허용이 그 안의 모든 스크립트를 통제한다는 뜻도 아니다.

## 확인 상태

- **확인:** 실제 변조 파일 실행, Python RAT의 지속성·정찰 명령, 일부 장비의 추가 백도어 실행·통신에 대한 조사 보고서가 공개됐다. 파일 해시·통신 지표·헌팅 쿼리와 대응 지침도 공개됐다. 특정 CVE나 공개 PoC를 다룬 기록은 아니다.
- **미확인:** 공급 경로에서 파일이 처음 변조된 정확한 방식·시점, 전체 피해 규모, 공격자 신원, 공급사 차원의 복구 완료 여부와 안전한 버전의 전체 범위. Q-Dir 12.83.0은 관찰 사례이며, 그 밖의 버전이 모두 안전하다는 뜻은 아니다.
- **해석의 한계:** AI·머신러닝 패키지를 찾는 명령은 관찰됐지만, 이것만으로 모델·학습 데이터 탈취나 AI를 사용한 공격을 입증하지는 못한다. 스크립트에 있는 파일 전송·화면 캡처·중계 기능도 모두 실제 사용됐다고 쓰지 않았다. 나는 X와 보고서를 읽었으며 악성 파일·RAT·헌팅 쿼리를 직접 실행하지 않았다.

## 한 줄 기록

| 기록일 | 분야 | 이슈와 한 줄 요약 | X 게시물 | 원문 |
|---|---|---|---|---|
| 2026-12-03 | 공급망 · Windows · 침해대응 | **SoftwareOK 설치 파일 변조:** 정상 유틸리티와 함께 Python RAT·추가 백도어가 실행돼, 배포 파일 회수와 두 단계 악성 구성 요소·자동 시작 흔적의 제거가 필요하다. | [Microsoft Threat Intelligence · 12/03](https://x.com/MsftSecIntel/status/2128319121188147678) | [Microsoft 조사 보고서](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/) |

심층 분석에서는 허가된 격리 환경에서 Run 값·예약 작업과 부모·자식 프로세스·named pipe 기록을 연결해, 최초 설치와 로그인 후 재실행을 구분하는 방법을 살펴보고 싶다.
