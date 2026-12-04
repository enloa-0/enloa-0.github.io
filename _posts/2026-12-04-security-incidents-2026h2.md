---
title: "2026 하반기 보안 사고 3건 분석: 패치 공백을 노린 공격들"
date: 2026-12-04 17:00:00 +0900
categories: [블로그/기술문서]
tags: [incident, vulnerability, PeopleSoft, PHP2Shell, Java4Shell, HSKF 3기]
---

> Knights Frontier 3기 미션 #22 「최신 보안 사고 사례 분석」 정리 글입니다.
> 동아리(CodeCure) 단톡방에서 선배들이 공유한 이슈를 출발점으로, 최근 1년 안에 일어난 사고 3건과 비교용 사례 1건을 골랐습니다.
{: .prompt-tip }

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
| 1 | ShinyHunters의 FBI 침투 (Oracle PeopleSoft) | 2026년 9월 | 데이터 탈취, FBI가 침해 인정 |
| 2 | PHP2Shell을 악용한 방화벽 장악 | 2026년 10월 | 실제 침해 확인 |
| 3 | 국내 웹 취약점 해킹 유출 (대교, 영훈의료재단) | 2026년 10월 처분 | 개인정보 유출, 과징금 |
| 비교 | Java4Shell | 2026년 11월 | 공격 시도만 있고 침해 미확인 |

---

## 1. ShinyHunters의 FBI 침투 - Oracle PeopleSoft

### 무슨 일이 있었나

- 2026년 9월 22일, 해킹 그룹 ShinyHunters가 **Oracle PeopleSoft의 새로운 제로데이**로 FBI 시스템에 들어가 직원과 지원자 정보를 가져갔다고 주장했습니다. FBI 채용 사이트(FBIJobs.gov)도 변조됐습니다.
- 처음엔 "주장"이었지만, 이후 FBI 내부 메모에서 침해를 인정했고 PeopleSoft 기반 채용 포털은 한동안 내려갔습니다.

### 근본 원인

- **인터넷에 노출된 ERP(PeopleSoft) 웹 애플리케이션의 인증 전 RCE 취약점.** 계정 탈취 없이 소프트웨어 취약점 하나로 서버에 발판을 마련하고 내부로 이동했습니다.
- Google 위협 인텔리전스(GTIG)에 따르면, 이 그룹은 패치되지 않은 PeopleSoft를 뚫은 뒤 **웹셸을 심었고, 그와 별도로 추가 악성 파일을 디스크에 남기지 않고 POST 요청만으로 명령을 실행(fileless)** 하기도 했습니다. ERP 서버 하나가 내부로 들어가는 발판이 되는 구조입니다.
- 같은 그룹은 이미 2026년 5~6월에 PeopleSoft 취약점 **CVE-2026-35273**(인증 없는 RCE)으로 대학 등 100곳 넘는 조직을 털었습니다. FBI 침투에 쓴 것이 새 제로데이인지, 기존 취약점(또는 그 패치를 우회한 것)인지는 아직 공식 확인되지 않았습니다.

### 대응

- FBI: 조사 착수, 채용 포털 차단, 제3자 공급업체와 함께 피해 완화.
- Google(Mandiant/GTIG): PeopleSoft를 노리는 캠페인을 분석해 공개하고, 6월 캠페인 때는 노출된 100여 개 조직에 조기 경보를 보냈습니다.

### 미흡했던 점 (내 생각)

- **같은 제품, 같은 공격 그룹이 두 번째로 성공했다.** 6월에 이미 PeopleSoft가 표적이 된 것이 알려졌는데도, 인사·지원자 정보가 모인 ERP가 외부에 노출된 채로 있었습니다.
- ERP는 인사, 급여, 지원자, 건강 정보가 한곳에 모이는 시스템입니다. **"한 번 뚫리면 전부 나간다"** 는 구조라서 외부 노출 최소화와 망 분리가 더 엄격했어야 합니다.
- 공격 경로가 공개되지 않아 다른 PeopleSoft 사용 기관은 무엇을 점검해야 할지 여전히 불확실합니다.

---

## 2. PHP2Shell로 방화벽을 장악한 공격

### 무슨 일이 있었나

- 2026년 10월 21일, PHP 엔진 자체의 치명적 취약점 2건(**CVE-2026-109618, CVE-2026-109619**, 둘 다 CVSS 9.2)이 패치와 함께 공개됐습니다. 이름하여 PHP2Shell. 로그인 없이 원격으로 코드를 실행할 수 있습니다.
- 공개 이틀 만인 10월 23~24일, 이스라엘 보안기업 드림(Dream)의 연구조직이 실제 공격을 확인했습니다.
  - 공격자는 전 세계 방화벽 약 1만 9천 대를 탐색한 뒤, 한국·미국·일본·대만의 **240대를 표적으로 골랐습니다.**
  - **방화벽 24대의 최고 관리자 권한**이 탈취됐고, 미국 정부 관련 기관의 내부 관리 서버 1대까지 침해됐습니다.

### 근본 원인

- 방화벽 **관리 서버에 PHP가 탑재돼 있었고**, 그 PHP가 취약한 버전이었습니다.
- 공격자는 PHP2Shell로 들어간 뒤 리눅스 커널 권한 상승 취약점(**CVE-2026-46300**)을 이어 붙여 root 권한을 얻었습니다. 과정은 자동화돼 있었습니다.

```text
[외부 공격자]
   │ 1. 방화벽 관리 웹 서버(PHP) 대상 인증 전 RCE (PHP2Shell, CVE-2026-109618/109619)
   ▼
[웹 서버 프로세스 권한 획득]
   │ 2. 리눅스 커널 권한 상승 (CVE-2026-46300) 자동 연계
   ▼
[방화벽 root 탈취] ──▶ 내부 관리 서버 침투
```

### 대응

- PHP 개발팀이 8.2.35 / 8.3.36 / 8.4.27 / 8.5.12에서 수정 버전을 배포했습니다.
- KISA와 개인정보보호위원회가 긴급 보안 업데이트와 임시 완화 조치(WAF 규칙 등)를 권고했고, 국내 웹호스팅 업체들도 긴급 조치를 했습니다.

### 미흡했던 점 (내 생각)

- **방어 장비가 공격 통로가 됐다.** 외부 공격을 막아야 할 방화벽이 오히려 내부 관리 서버로 들어가는 문이 됐습니다. 보안 장비 자체의 구성 요소(PHP 같은)를 자산으로 관리하지 않으면 이런 일이 생깁니다.
- **패치 적용률이 너무 낮다.** 보도에 따르면 국내 인터넷에 공개된 PHP 서비스 중 수정 버전으로 전환이 확인된 곳은 3.9%뿐이었고, 지원이 끝난 PHP 8.1 이하 버전은 패치 전환율이 6.4%에 그쳤습니다. 오래된 버전을 그대로 두면 패치가 나와도 소용이 없습니다.
- 방화벽은 네트워크 맨 앞에 있는 장비라서 패치하고 재부팅하면 망 전체가 잠깐 끊길 수 있습니다. 그래서 점검 시간을 잡기 어렵고, "관리 페이지 포트는 막아 뒀으니 괜찮겠지" 하며 패치를 미루기 쉬운 구조라고 생각합니다.
- 패치 배포 전에 취약점 정보가 먼저 새어 나갔다는 점도 대응 시간을 줄였습니다.

---

## 3. 국내 웹 취약점 해킹으로 인한 개인정보 유출 (대교, 영훈의료재단)

### 무슨 일이 있었나

- 2026년 10월 28일, 개인정보보호위원회는 안전조치 의무를 위반한 2개 사업자에 **총 38억 8,500만 원의 과징금**과 시정명령, 공표명령을 의결했습니다.
  - **㈜대교:** 웹 취약점을 통한 해킹으로 약 **65만 명**의 이름, 생년월일, 휴대전화번호 등이 유출.
  - **영훈의료재단:** 홈페이지의 **SQL 인젝션** 취약점으로 약 **18만 8천 명**의 개인정보가 유출.

### 근본 원인

- 1, 2번처럼 최신 제로데이가 아니라 **기본적인 웹 취약점**(SQL 인젝션 등)이었습니다.
- 영훈의료재단은 웹 방화벽 운영과 취약점 점검을 하지 않았고, 암호화도 안전하지 않았으며, 필요 없는 개인정보까지 관행적으로 수집하고 있었습니다.

### 대응

- 개인정보위의 과징금·시정명령·공표명령.
- 개인정보위는 불필요한 정보 수집 최소화, 웹 취약점 점검, 이상행위 탐지·대응 강화 등 제도 개선을 예고했습니다.

### 미흡했던 점 (내 생각)

- **경보를 받고도 대응하지 않았다.** 대교는 보안 이상행위 탐지 통보를 받았는데도 대응과 내부 관리계획 점검이 미흡했습니다. 탐지 장비가 있어도 사람이 움직이지 않으면 의미가 없다는 걸 보여 줍니다.
- **가지고 있지 않은 정보는 유출될 수 없다.** 필요 없는 정보를 수집하지 않았다면 피해 규모 자체가 줄었을 것입니다.
- 관계사 서버나 운영 보조용 홈페이지처럼 관리가 느슨한 곳이 유출 경로가 될 수 있습니다.

---

## 4. 비교 사례: Java4Shell, "잘 막은" 경우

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

## 5. 정리: 세 사고에서 배운 것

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
