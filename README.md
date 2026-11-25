# 안녕하세요, 정우진입니다 👋

**Linux 서버를 직접 구축·운영하고, 장애가 나면 로그로 원인을 추적해 해결한 뒤 기록으로 남기는 시스템·인프라 엔지니어**를 지향합니다.
가상 망분리 기업망에서는 Linux 기반 SIEM을 구축하고, AWS에서는 SQS·Lambda 알림 모듈과 IAM 권한을 다뤘고,
문제를 "증상 → 가설 → 검증"으로 쪼개 원인을 끝까지 찾는 방식으로 일합니다.

- 🎓 청주대학교 디지털보안학과 졸업 (학점 4.35/4.5)
- 📜 네트워크관리사 2급 · 리눅스마스터 1급 필기 합격 (실기 결과 대기)

---

### 🛠 Tech Stack

**OS · Network · Virtualization**

![Linux](https://img.shields.io/badge/Rocky_Linux-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-2E7D32?style=for-the-badge&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

**Log · Monitoring · Security**

![Elasticsearch](https://img.shields.io/badge/ELK_Stack-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![ElastAlert](https://img.shields.io/badge/ElastAlert-343741?style=for-the-badge&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

**Cloud · Container · IaC**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

**Application · Data**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

---

### 🛡 프로젝트 1 — 엔터프라이즈 환경 APT 탐지 SIEM 구축

**외부망·DMZ·내부망을 분리한 가상 기업망에서 흩어진 로그를 한곳에 모아 공격을 탐지하는 SIEM** (졸업작품 4인, 2025.03 – 2025.11)

> **담당: ELK 기반 SIEM 서버 구축, Slack 알림 연동**

- **SIEM 구축** — Rocky Linux 8.10에 Elasticsearch·Kibana 8.17(바이너리 수동 설치)과 Logstash 8.18을 구성하고, JVM 힙·커널 파라미터(`vm.max_map_count`)·파일 디스크립터 설정
- **통신 암호화** — Elasticsearch HTTP·노드 간 통신에 TLS 적용, Kibana에 CA 인증서를 등록해 서버 인증서 검증
- **로그 수집** — Filebeat(SSH 인증·메일·syslog)와 Winlogbeat(Windows 이벤트)를 Logstash로 모으고 Grok으로 파싱
- **탐지 룰** — 웹쉘 탐지 룰 4종 작성 (의심 파라미터 / POST + 실행 확장자 / GET 명령 실행 / 의심 User-Agent)
- **알림** — ElastAlert가 1분 주기로 로그를 조회해 Slack Webhook으로 알림을 보내도록 연동, 테스트 룰로 수신 확인
- **트러블슈팅** — ElastAlert 설치 실패를 단계별로 추적해 `setuptools_rust` → `gcc` → Rust 컴파일러 누락 순으로 해결

**팀 결과**

- GNS3·VMware·pfSense로 3개 구간을 나누고 구간별 방화벽 정책 적용
- 격리된 VMnet 간 통신 불가 → pfSense를 중앙 라우터로 두어 구간 라우팅 구성
- Host-only 환경의 외부 접속 불가 → NAT 어댑터 추가 후 `route-metric`으로 경로를 조정하고, 작업 뒤 다시 격리
- 웹쉘·이터널블루(MS17-010)·메일 피싱 시나리오 3종을 재현하고 Kibana에서 관련 로그 확인 (이터널블루·메일 피싱은 사이버 킬체인 7단계로 정리)

---

### 🎫 프로젝트 2 — Q-KET (대용량 트래픽 대응 공연 예매 플랫폼)

**예매 오픈 시 접속이 몰려도 멈추지 않는 대기열 기반 예매 시스템, AWS EKS 기반** (부트캠프 5인, 2026.07 – 2026.09)

**담당한 작업**

- **네트워크·EKS·ECR** — 팀 설계에 참여하고, 설정은 팀원 1명과 함께 진행
- **알림** — 팀원 1명과 알림을 메시지별로 나눠 개발, 회원가입 이메일 인증과 예매 확정·취소 알림의 SQS 발행을 구현
- **구조 통합** — 알림별로 나뉜 구성을 범용 SQS·Lambda Terraform 모듈로 합치고, Lambda 하나가 메시지 종류별 템플릿을 고르도록 확장, 백엔드의 SQS 발행 권한 정리
- **트러블슈팅 (EKS)** — EKS를 만든 팀원이 아닌 사용자로 `kubectl` 접근 시 나던 권한 오류를, 사용자 접근 설정이 빠진 것이 원인임을 찾아 해결
- **트러블슈팅 (SES)** — SES 발송 거부가 발신 주소 ARN과 도메인 ARN 사이를 오가는 원인을 찾아, 두 identity만 허용하는 최소 권한 정책으로 수정
- **애플리케이션** — 이메일 인증 화면, 공연 화면 SSR 캐싱, 관리자 보고서·검색 기능
- **문서** — EKS·Auto Scaling 구성도, ERD 등 아키텍처 산출물 정리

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
