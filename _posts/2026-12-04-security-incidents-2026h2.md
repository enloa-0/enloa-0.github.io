---
title: "2026 하반기 보안 사고 3건 분석: 패치 공백을 노린 공격들"
date: 2026-12-04 17:00:00 +0900
categories: [블로그/기술문서]
tags: [incident, vulnerability, PeopleSoft, PHP2Shell, Java4Shell, HSKF 3기]
---

> Knights Frontier 3기 「최신 보안 사고 사례 분석」 미션 글입니다. 동아리(CodeCure) 단톡방에서 선배들이 공유한 이슈를 출발점으로, 최근 1년 안에 일어난 사고 3건을 골라 **사건마다 글 하나씩** 자세히 정리했고, 이 글은 세 사고를 묶어 비교하는 목차 글입니다.
{: .prompt-tip }

## 사건별 분석 글

1. [보안 사고 분석 ① ShinyHunters의 FBI 침투 (Oracle PeopleSoft)](/posts/incident-1-fbi-peoplesoft/)
2. [보안 사고 분석 ② PHP2Shell로 방화벽을 장악한 공격](/posts/incident-2-php2shell-firewall/)
3. [보안 사고 분석 ③ 국내 웹 취약점 해킹 개인정보 유출 (대교, 영훈의료재단)](/posts/incident-3-kr-web-breach/)

## 0. 왜 이 사례들인가

2026년 하반기 보안 뉴스를 보면 같은 패턴이 반복됩니다.

1. 널리 쓰이는 소프트웨어(ERP, PHP, Java)에서 **인증 없이 원격 코드 실행(Pre-auth RCE)** 이 가능한 취약점이 나온다.
2. 패치가 나와도 **실제로 서버에 적용되기까지 시간이 걸린다.**
3. 공격자는 그 사이를 노린다.

그래서 이번 글은 "공백"을 하나의 축으로 잡고 사고를 비교해 봤습니다. 다만 공백에는 두 층이 있습니다.

- **시간적 패치 공백 (1-day / N-day):** 패치는 나왔지만 실제 서버에 적용되고 재시작될 때까지의 시간 차이 → 사례 1, 2
- **구조적·운영적 관리 공백:** 패치와 상관없이 웹 방화벽, 취약점 점검, 탐지 후 대응 같은 기본 통제가 비어 있는 상태 → 사례 3

새 취약점만 위험한 게 아니라, 오래된 기본 취약점도 "관리가 비어 있으면" 똑같이 뚫린다는 점을 같이 보려고 사례 3을 넣었습니다.

| # | 사례 | 시기 | 성격 |
|---|---|---|---|
| 1 | [ShinyHunters의 FBI 침투 (Oracle PeopleSoft)](/posts/incident-1-fbi-peoplesoft/) | 2026년 9월 | 데이터 탈취, FBI가 침해 인정 |
| 2 | [PHP2Shell을 악용한 방화벽 장악](/posts/incident-2-php2shell-firewall/) | 2026년 10월 | 실제 침해 확인 |
| 3 | [국내 웹 취약점 해킹 유출 (대교, 영훈의료재단)](/posts/incident-3-kr-web-breach/) | 2026년 10월 처분 | 개인정보 유출, 과징금 |
| 비교 | Java4Shell | 2026년 11월 | 공격 시도만 있고 침해 미확인 |

---

## 1. 비교 사례: Java4Shell, "잘 막은" 경우

- 2026년 11월 17일, 보안기업 Calif가 OpenJDK Base64 디코더의 힙 오버플로 **CVE-2026-114938(Java4Shell)** 을 공개했습니다. 오라클과 OpenJDK가 **같은 날 패치**를 배포했습니다.
- AVX-512 VBMI를 지원하는 x86-64 서버에서 Java 17.0.6+, 21, 25, 27이 영향을 받고, Calif는 Jira, Confluence, Jenkins, Keycloak 등의 기본 설정에서 로그인 없이 코드 실행을 시연했습니다.
- 흥미로운 점은 **AI를 활용해 1~3시간 만에 취약점 분석과 익스플로잇을 만들었다**는 것입니다. 단톡방에서 선배가 공유한 기사도 이 부분을 짚었습니다.
- 그런데 12월 초까지 **실제 침해는 확인되지 않았습니다.** GreyNoise, CrowdSec 등이 스캔·공격 시도는 관측했지만 성공 사례는 없었습니다. 이유를 보면,
  1. 공개와 패치가 같은 날 이뤄졌고, CISA·KISA가 바로 권고를 냈다.
  2. 애플리케이션마다 공격 체인을 따로 만들어야 해서 범용 익스플로잇이 없다. 힙 오버플로를 RCE로 바꾸려면 덮어쓴 버퍼 바로 옆에 어떤 객체가 있는지까지 맞춰야 하는데, 이건 제품마다 다르다.
  3. 국내외 보안 업체들이 점검 도구와 WAF 탐지 규칙을 빠르게 배포했다.

#### 왜 AVX-512 VBMI 조건이 붙을까?

JVM(HotSpot)은 Base64 디코딩을 빠르게 하려고 CPU 전용 명령어로 짠 가속 경로(intrinsic)를 쓰는데, 버그는 바로 그 경로에 있습니다. 그래서 이 명령어가 없는 CPU(ARM64나 구형 x86)에서는 취약한 코드가 아예 실행되지 않습니다.

#### 당장 패치를 못 할 때는?

JVM 실행 옵션에 `-XX:-UseBASE64Intrinsics`를 넣고 재시작하면 가속 경로를 끄고 일반 자바 디코더로 돌아갑니다. Jenkins, Red Hat, Calif 모두 이 임시 조치를 안내했습니다. 적용됐는지는 이렇게 확인할 수 있습니다.

```bash
java -XX:+PrintFlagsFinal -version | grep UseBASE64Intrinsics   # 기본값 true
pgrep -a java   # 실행 중인 JVM 명령줄에 플래그가 들어갔는지 확인
```

PHP2Shell(공개 이틀 만에 침해)과 비교하면, **취약점의 심각도보다 "공개·패치·탐지 규칙이 얼마나 함께 움직였는가"** 가 결과를 갈랐다고 생각합니다.

---

## 2. 정리: 세 사고에서 배운 것

| | 1. FBI (PeopleSoft) | 2. PHP2Shell 방화벽 | 3. 국내 웹 해킹 |
|---|---|---|---|
| 진입점 | 외부 노출 ERP의 인증 전 RCE | 방화벽 관리 서버의 PHP | 홈페이지 웹 취약점 (SQLi 등) |
| 핵심 실패 | 같은 제품·같은 그룹에 재차 당함 | 보안 장비 구성 요소 미관리, 낮은 패치율 | 탐지 경보 무시, 과다 수집, 점검 미이행 |
| 교훈 | 고가치 시스템은 외부 노출 최소화 | 내 장비 안의 소프트웨어까지 자산 관리 | 기본기(점검·최소 수집·대응 절차) |

1. **패치는 "배포"가 아니라 "적용"으로 끝난다.** 패키지를 업데이트해도 이미 떠 있는 `php-fpm`, `java` 프로세스는 옛 바이너리를 메모리에 그대로 들고 있습니다. 리눅스에서는 `lsof +L1`이나 `ls -l /proc/<PID>/exe`에 `(deleted)`가 보이는지로 재시작이 빠진 프로세스를 찾을 수 있습니다. 또 Jira, Jenkins 같은 제품은 자기만의 JDK를 내장하고 있어서, OS의 자바만 올리면 그 안의 자바는 그대로 남습니다.
2. **보안 장비도 공격 표면이다.** 방화벽, ERP처럼 "중요하니까 안전하겠지" 싶은 시스템이 오히려 표적이 됩니다.
3. **AI가 공격 속도를 올리고 있다.** 취약점 공개부터 공격까지 걸리는 시간이 시간 단위로 줄었습니다. 방어 쪽도 자동화된 자산 파악과 패치가 필요합니다.

## 참고 자료

- [BleepingComputer - ShinyHunters claims FBI hack, data theft in PeopleSoft zero-day breach (2026.09.22)](https://bleepingcomputer.com/news/security/shinyhunters-claims-fbi-hack-data-theft-in-peoplesoft-zero-day-breach)
- [SC Media - ShinyHunters targets Oracle PeopleSoft in new campaign amid FBI attack claims](https://www.scworld.com/news/shinyhunters-targets-oracle-peoplesoft-in-new-campaign-amid-fbi-attack-claims)
- [CSO Online - Despite ShinyHunters arrests after FBI jobs data breach... (2026.10.05)](https://www.csoonline.com/article/4230892/despite-shinyhunters-arrests-after-fbi-jobs-data-breach-enterprises-still-have-no-answers-about-peoplesoft-risks.html)
- [Google Cloud(Mandiant) - Oracle PeopleSoft 취약점을 악용해 교육 부문을 겨냥한 ShinyHunters의 공격 (2026.06)](https://cloud.google.com/blog/ko/topics/threat-intelligence/shinyhunters-targets-education-sector-oracle-exploit)
- [바이라인네트워크 - PHP 취약점 공격 현실화…긴급 패치에도 업데이트 어려운 이유 (2026.10.30)](https://byline.network/2026/10/30-619/)
- [스페셜타임즈 - 드림 리서치 PHP2Shell 방화벽 공격 보도 (2026.10.29)](https://www.specialtimes.co.kr/news/articleView.html?idxno=479584)
- [KDI 경제정보센터 - 개인정보위, 안전조치 의무 위반 2개 사업자에 38억 8,500만 원 과징금 부과 (2026.10.29)](https://eiec.kdi.re.kr/policy/materialView.do?num=288720&topic=P)
- [TuxCare - Java4Shell(CVE-2026-114938)](https://tuxcare.com/ko/blog/java4shell-cve-2026-114938/)
- [SecurityWeek - Java4Shell Exploitation Attempts Begin as Vendors Rush Out Advisories](https://securityweek.com/java4shell-exploitation-attempts-begin-as-vendors-rush-out-advisories)
- [CrowdSec - Java4Shell 위협 보고서](https://www.crowdsec.net/vulntracking-report/java4shell-cve-2026-114938)
- [Jenkins - Jenkins and Java4Shell (2026.11.18)](https://www.jenkins.io/blog/2026/11/18/mitigating-java4shell/)
- [연합뉴스(한국센터 전재) - 프로그램에 내장된 자바까지 확인…업데이트 후 재시작 필수 (2026.11.18)](https://www.koreancenter.or.kr/news/articleView.html?idxno=1441438)
