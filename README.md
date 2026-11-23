# 안녕하세요, 정우진입니다 👋

**Linux 서버를 직접 구축·운영하고, 장애가 나면 로그로 원인을 추적해 해결한 뒤 기록으로 남기는 시스템·인프라 엔지니어**를 지향합니다.
온프레미스(망분리 기업망 + Linux SIEM)와 클라우드(AWS) 양쪽에서 서버·네트워크·권한을 직접 다뤄 봤고,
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
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

---

### 🛡 프로젝트 1 — 엔터프라이즈 환경 APT 탐지 SIEM 구축

**망분리 가상 기업망에 Rocky Linux 기반 ELK SIEM을 직접 구축한 졸업작품** (4인, 2025.03 – 2025.11)

- VMware·GNS3로 외부망·DMZ·내부망을 분리한 가상 기업망 구성 (팀)
- Rocky Linux 서버에 Elasticsearch·Logstash·Kibana 구성, Filebeat·Winlogbeat로 Linux·Windows 로그 수집 (본인)
- 웹쉘 탐지 룰 4종·ElastAlert 탐지 룰 구성, 웹쉘·이터널블루·메일 피싱 시나리오 3종 재현 및 탐지 확인
- 트러블슈팅: Host-only 환경의 외부 접속 불가를 NAT 어댑터·route-metric 조정으로 망분리를 유지한 채 해결, ElastAlert 의존성 오류(gcc·Rust) 해결

---

### 🎫 프로젝트 2 — Q-KET (대용량 트래픽 대응 공연 예매 플랫폼)

**예매 오픈 시 접속이 몰려도 멈추지 않는 대기열 기반 예매 시스템, AWS EKS 기반** (부트캠프 5인, 2026.07 – 2026.09)

- 2 AZ × 3중 서브넷(Public / Private 워크로드 / Private 데이터) 네트워크 설계, SSM으로 SSH 포트 없이 접근 (팀)
- SQS → Lambda → SES 비동기 알림 파이프라인 구축 (본인)
- 간헐적 SES 발송 거부를 로그로 추적해 IAM 정책의 대상 불일치를 찾아 최소 권한으로 수정 (본인)
- Terraform 5개 레이어로 인프라 코드화, 비용 리소스는 매일 밤 삭제·아침 재생성
- [팀 성과] 부하 테스트로 병목을 찾아 대기 시간 641초 → 8.2초(78배 단축), 4,000명 실측 요청 실패율 0%·중복 예매 0건

📄 [포트폴리오 자세히 보기](https://app.notion.com/p/3e4df36169b181d197fad3a8ecd0bc81)
📦 [프로젝트 저장소 (팀)](https://github.com/qKet)

---

### 📫 Contact

- Email: ojoj4055@gmail.com
- Portfolio: [Notion](https://app.notion.com/p/3e4df36169b181d197fad3a8ecd0bc81)
