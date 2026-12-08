<div align="center">

# 안녕하세요, 정우진입니다 👋

**Linux 서버를 직접 구축·운영하고, 장애가 나면 로그로 원인을 추적해 해결한 뒤 기록으로 남기는<br>시스템·인프라 엔지니어**를 지향합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-Notion-000000?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/3e4df36169b181d197fad3a8ecd0bc81)
[![Q-KET](https://img.shields.io/badge/Q--KET-Team_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/qKet)
![Linux Master](https://img.shields.io/badge/리눅스마스터-1급-10B981?style=flat-square&logo=linux&logoColor=white)
![Network Manager](https://img.shields.io/badge/네트워크관리사-2급-2E7D32?style=flat-square)

</div>

---

### 🙋 About Me

- 🎓 청주대학교 디지털보안학과 졸업 (학점 4.35/4.5)
- 📜 리눅스마스터 1급 · 네트워크관리사 2급
- ☁️ 멋쟁이사자처럼 AWS 기반 DevOps 엔지니어 교육 (2026.03 – 2026.09)
- 🖥 가상 망분리 기업망에서 Linux 기반 SIEM을 구축했고, AWS에서는 SQS·Lambda 알림 모듈과 IAM 권한을 다뤘습니다
- 🔍 문제를 "증상 → 가설 → 검증"으로 쪼개 원인을 끝까지 찾는 방식으로 일합니다

---

### 🛠 Tech Stack

| 분야 | 기술 |
| :-- | :-- |
| **OS · Network** | ![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-10B981?style=flat-square&logo=rockylinux&logoColor=white) ![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white) ![GNS3](https://img.shields.io/badge/GNS3-2E7D32?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) |
| **Log · Monitoring** | ![ELK Stack](https://img.shields.io/badge/ELK_Stack-005571?style=flat-square&logo=elasticsearch&logoColor=white) ![ElastAlert](https://img.shields.io/badge/ElastAlert-343741?style=flat-square) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **Cloud · IaC** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white) |
| **App · Data** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |

---

### 📌 프로젝트 한눈에 보기

| | 🛡 APT 탐지 SIEM | 🎫 Q-KET |
| :-- | :-- | :-- |
| **구분** | 졸업작품 · 4인 · 2025.03 – 2025.11 | 부트캠프 · 5인 · 2026.07 – 2026.09 |
| **환경** | VMware·GNS3 가상 망분리 기업망 | AWS EKS |
| **내가 한 일** | ELK 서버 구축, 로그 수집·탐지 룰, Slack 알림 | 인증·예매 알림, 알림 구조 통합, SES·EKS 권한 오류 해결 |
| **팀 결과** | 공격 시나리오 3종 재현, Kibana에서 로그 확인 | 대기 시간 641초 → 8.2초 (2,000명) |

---

### 🛡 프로젝트 1 — 엔터프라이즈 환경 APT 탐지 SIEM 구축

**외부망·DMZ·내부망을 분리한 가상 기업망에서 흩어진 로그를 한곳에 모아 공격을 탐지하는 SIEM** (졸업작품 4인, 2025.03 – 2025.11)

> **담당: ELK 기반 SIEM 서버 구축, Slack 알림 연동**

**내가 한 일**

- **SIEM 구축** — Rocky Linux 8.10에 Elasticsearch·Kibana 8.17(바이너리 수동 설치)과 Logstash 8.18을 구성하고, JVM 힙·커널 파라미터(`vm.max_map_count`)·파일 디스크립터 설정
- **통신 암호화** — Elasticsearch HTTP·노드 간 통신에 TLS 적용, Kibana에 CA 인증서를 등록해 서버 인증서 검증
- **로그 수집** — nginx 접근 로그는 rsyslog, Linux SSH·sudo·메일 로그는 Filebeat, Windows 이벤트는 Winlogbeat로 Logstash에 모으고 Grok으로 파싱
- **탐지·시각화** — 웹쉘 탐지 룰 4종 작성 (의심 파라미터 / POST + 실행 확장자 / GET 명령 실행 / 의심 User-Agent), Kibana nginx 대시보드 구성
- **알림** — ElastAlert가 1분 주기로 로그를 조회해 Slack Webhook으로 알림을 보내도록 연동, 테스트 룰로 수신 확인

<details>
<summary><b>🔧 트러블슈팅 — ElastAlert 설치가 연달아 실패한 문제</b></summary>

<br>

- **증상** — 설치가 `setuptools_rust` → `gcc` → Rust 컴파일러 누락 순으로 계속 실패
- **해결** — 오류 메시지를 따라 Development Tools·`python3-devel`을 설치하고 `pip`·`setuptools`·`wheel`을 업그레이드해 빌드 해결
- **남은 과제** — Logstash가 붙인 공격 태그를 알림 룰에 연결하는 단계는 마치지 못함

</details>

**팀 결과**

- GNS3·VMware·pfSense로 3개 구간을 나누고 구간별 방화벽 정책 적용
- 격리된 VMnet 간 통신 불가 → pfSense를 중앙 라우터로 두어 구간 라우팅 구성
- Host-only 환경의 외부 접속 불가 → NAT 어댑터 추가 후 `route-metric`으로 경로를 조정하고, 작업 뒤 다시 격리
- 웹쉘·이터널블루(MS17-010)·메일 피싱 시나리오 3종을 재현하고 Kibana에서 관련 로그 확인 (이터널블루·메일 피싱은 사이버 킬체인 7단계로 정리)

---

### 🎫 프로젝트 2 — Q-KET (대용량 트래픽 대응 공연 예매 플랫폼)

**예매 오픈 시 접속이 몰려도 멈추지 않는 대기열 기반 예매 시스템, AWS EKS 기반** (부트캠프 5인, 2026.07 – 2026.09)

**내가 한 일**

- **알림** — 팀원 1명과 알림을 메시지별로 나눠 개발, 회원가입 이메일 인증과 예매 확정·취소 알림의 SQS 발행을 구현
- **구조 통합** — 알림별로 나뉜 구성을 범용 SQS·Lambda Terraform 모듈로 합쳐 Terraform 코드를 순 119줄 줄임(+123 / −242). Lambda 하나가 메시지 종류(`type`)로 템플릿을 고르도록 확장하고, `type`이 없는 기존 메시지도 처리
- **네트워크·EKS·ECR** — 팀 설계에 참여하고, 설정은 팀원 1명과 함께 진행
- **애플리케이션** — 이메일 인증 화면, 공연 화면 SSR 캐싱, 관리자 보고서·검색 기능
- **문서** — EKS·Auto Scaling 구성도, ERD 등 아키텍처 산출물 정리

<details>
<summary><b>🔧 트러블슈팅 — SES 발송 거부, EKS 접근 권한 오류</b></summary>

<br>

**SES 발송이 간헐적으로 거부됨**

- **증상** — IAM 정책이 있는데도 `AccessDeniedException`이 가끔 발생
- **원인** — SES identity 구성에 따라 검사 대상이 발신 주소 ARN과 도메인 ARN 사이를 오감
- **해결** — `identity/*`로 넓히지 않고 두 identity만 허용하는 최소 권한 정책으로 수정

**EKS 클러스터 접근 권한 오류**

- **증상** — EKS를 만든 팀원이 아닌 사용자로 `kubectl`에 접근하면 권한 오류
- **원인** — 클러스터에 다른 팀원의 접근 사용자가 등록되지 않음
- **해결** — EKS Access Entry로 접근 권한을 등록해 해결하고, 같은 문제로 막힌 팀원들에게 방법을 공유

</details>

**팀 결과**

- 2 AZ × 3중 서브넷(Public / Private 워크로드 / Private 데이터), SSH 없이 SSM으로 접근
- Terraform 레이어 분리, 비용이 드는 리소스는 매일 밤 삭제·아침 재생성, ArgoCD GitOps 배포
- 2,000명 부하 테스트: 대기 시간 641초 → 8.2초(78배), 전체 과정 11분 → 45초(15배), 실패율 0%
- 4,000명 부하 테스트: 중복 예매 0건

📄 [포트폴리오 자세히 보기](https://app.notion.com/p/3e4df36169b181d197fad3a8ecd0bc81)
📦 [프로젝트 저장소 (팀)](https://github.com/qKet)

---

### 📫 Contact

- Email: ojoj4055@gmail.com
- Portfolio: [Notion](https://app.notion.com/p/3e4df36169b181d197fad3a8ecd0bc81)
