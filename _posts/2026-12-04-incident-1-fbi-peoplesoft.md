---
title: "보안 사고 분석 ① ShinyHunters의 FBI 침투"
date: 2026-12-04 17:10:00 +0900
categories: [블로그/기술문서]
tags: [incident, PeopleSoft, ShinyHunters, HSKF 3기]
---

> 2026년 하반기 보안 사고 분석 시리즈 (Knights Frontier 3기 「최신 보안 사고 사례 분석」)
> - [① ShinyHunters의 FBI 침투 (Oracle PeopleSoft)](/posts/incident-1-fbi-peoplesoft/)
> - [② PHP2Shell로 방화벽을 장악한 공격](/posts/incident-2-php2shell-firewall/)
> - [③ 국내 웹 취약점 해킹 개인정보 유출 (대교, 영훈의료재단)](/posts/incident-3-kr-web-breach/)
> - [시리즈 목차와 비교·정리](/posts/security-incidents-2026h2/)
{: .prompt-tip }

2026년 9월, 해킹 그룹 ShinyHunters가 Oracle PeopleSoft 취약점으로 FBI 채용 시스템에 침투했습니다. 외부에 노출된 ERP 한 대가 어떻게 기관 전체의 약점이 되는지, 그리고 왜 같은 그룹에게 두 번 당했는지를 정리했습니다.

## 무슨 일이 있었나

- 2026년 9월 22일, 해킹 그룹 ShinyHunters가 **Oracle PeopleSoft의 새로운 제로데이**로 FBI 시스템에 들어가 직원과 지원자 정보를 가져갔다고 주장했습니다. FBI 채용 사이트(FBIJobs.gov)도 변조됐습니다.
- 처음엔 "주장"이었지만, 이후 FBI 내부 메모에서 침해를 인정했고 PeopleSoft 기반 채용 포털은 한동안 내려갔습니다.

## 근본 원인

- **인터넷에 노출된 ERP(PeopleSoft) 웹 애플리케이션의 인증 전 RCE 취약점.** 계정 탈취 없이 소프트웨어 취약점 하나로 서버에 발판을 마련하고 내부로 이동했습니다.
- Google 위협 인텔리전스(GTIG)에 따르면, 이 그룹은 패치되지 않은 PeopleSoft를 뚫은 뒤 **웹셸을 심었고, 그와 별도로 추가 악성 파일을 디스크에 남기지 않고 POST 요청만으로 명령을 실행(fileless)** 하기도 했습니다. ERP 서버 하나가 내부로 들어가는 발판이 되는 구조입니다.
- 같은 그룹은 이미 2026년 5~6월에 PeopleSoft 취약점 **CVE-2026-35273**(인증 없는 RCE)으로 대학 등 100곳 넘는 조직을 털었습니다. FBI 침투에 쓴 것이 새 제로데이인지, 기존 취약점(또는 그 패치를 우회한 것)인지는 아직 공식 확인되지 않았습니다.

## 대응

- FBI: 조사 착수, 채용 포털 차단, 제3자 공급업체와 함께 피해 완화.
- Google(Mandiant/GTIG): PeopleSoft를 노리는 캠페인을 분석해 공개하고, 6월 캠페인 때는 노출된 100여 개 조직에 조기 경보를 보냈습니다.

## 미흡했던 점 (내 생각)

- **같은 제품, 같은 공격 그룹이 두 번째로 성공했다.** 6월에 이미 PeopleSoft가 표적이 된 것이 알려졌는데도, 인사·지원자 정보가 모인 ERP가 외부에 노출된 채로 있었습니다.
- ERP는 인사, 급여, 지원자, 건강 정보가 한곳에 모이는 시스템입니다. **"한 번 뚫리면 전부 나간다"** 는 구조라서 외부 노출 최소화와 망 분리가 더 엄격했어야 합니다.
- 공격 경로가 공개되지 않아 다른 PeopleSoft 사용 기관은 무엇을 점검해야 할지 여전히 불확실합니다.

## 이 사고에서 배운 것

- **진입점:** 외부에 노출된 ERP의 인증 전 RCE 취약점
- **핵심 실패:** 이미 알려진 표적 제품을 같은 그룹에게 재차 뚫렸다
- **교훈:** 인사·지원자 정보처럼 가치가 큰 데이터가 모이는 시스템일수록 외부 노출을 최소화하고 망을 분리해야 한다. 같은 제품을 노린 공격이 공개되면 "우리도 대상"이라고 보고 바로 점검해야 한다.

## 참고 자료

- [BleepingComputer - ShinyHunters claims FBI hack, data theft in PeopleSoft zero-day breach (2026.09.22)](https://bleepingcomputer.com/news/security/shinyhunters-claims-fbi-hack-data-theft-in-peoplesoft-zero-day-breach)
- [SC Media - ShinyHunters targets Oracle PeopleSoft in new campaign amid FBI attack claims](https://www.scworld.com/news/shinyhunters-targets-oracle-peoplesoft-in-new-campaign-amid-fbi-attack-claims)
- [CSO Online - Despite ShinyHunters arrests after FBI jobs data breach... (2026.10.05)](https://www.csoonline.com/article/4230892/despite-shinyhunters-arrests-after-fbi-jobs-data-breach-enterprises-still-have-no-answers-about-peoplesoft-risks.html)
- [Google Cloud(Mandiant) - Oracle PeopleSoft 취약점을 악용해 교육 부문을 겨냥한 ShinyHunters의 공격 (2026.06)](https://cloud.google.com/blog/ko/topics/threat-intelligence/shinyhunters-targets-education-sector-oracle-exploit)
