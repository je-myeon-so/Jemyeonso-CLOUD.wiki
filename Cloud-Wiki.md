# ☁ Jemyeonso-CLOUD Wiki

[![GitHub](https://img.shields.io/badge/GitHub-Jemyeonso--Cloud--Repository-black?logo=github)](https://github.com/je-myeon-so/Jemyeonso-CLOUD)

---

### 👉 [서비스 바로가기](https://jemyeonso.com)
<img width="563" height="524" alt="스크린샷 2025-08-10 오후 10 31 18" src="https://github.com/user-attachments/assets/5672bb36-d4f2-4602-815d-e065e3bdacb8" />

---

## 📚 목차
- [클라우드 WHY? 문서](#cloud-why)
- [아키텍처 (Architecture)](#아키텍처-architecture)
- [단계 별 설계 문서](#단계-별-설계-문서)
- [단계 별 결과 문서](#단계-별-결과-문서)
- [트러블슈팅 (Troubleshooting)](#트러블슈팅-troubleshooting)
- [핵심 기술 (Core Technologies)](#핵심-기술-core-technologies)

---

<h2 id="cloud-why">📘 클라우드 WHY? 문서</h2>
💡 이 프로젝트를 진행하면서 했던 모든 결정에는 이유가 있었습니다.
이 문서는 질문하고, 시도하고, 경험하며 쌓아온 선택의 근거를 담았습니다.

- [클라우드 WHY? 문서 - MVP](https://github.com/je-myeon-so/Jemyeonso-CLOUD/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C-%E2%80%90-MVP)
- [클라우드 WHY? 문서 - 운영](#)

---

<h2 id="아키텍처-architecture">☁ 아키텍처 (Architecture)</h2>
단계별로 클라우드 아키텍처를 설계하고 발전시킨 과정을 정리했습니다.

1. [해커톤 당시 아키텍처](https://github.com/je-myeon-so/Jemyeonso-CLOUD/wiki/%ED%95%B4%EC%BB%A4%ED%86%A4-%EB%8B%B9%EC%8B%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
2. [3-Tier-Architecture(Docker)](https://github.com/je-myeon-so/Jemyeonso-CLOUD/wiki/3%E2%80%90Tier%E2%80%90Architecture(Docker))

---

<h2 id="단계-별-설계-문서">📌 단계 별 설계 문서</h2>
각 단계는 설계 의도와 구현 방법을 포함하고 있으며, 실제 배포 환경에 적용 가능한 형태로 작성되었습니다.

1. [CI 파이프라인 구축 설계](#)
2. [CD 파이프라인 구축 설계](#)
3. [Docker 컨테이너화 배포](#)

---

<h2 id="단계-별-결과-문서">📌 단계 별 결과 문서</h2>
단계별로 구축했던 결과를 문서로 정리하였습니다.

1. [CI 파이프라인 구축 결과](#)
2. [CD 파이프라인 구축 결과](#)
3. [Docker 컨테이너화 배포 결과](#)

---

<h2 id="트러블슈팅-troubleshooting">🛠 트러블슈팅 (Troubleshooting)</h2>
문제 해결 과정을 기록하였습니다.

- [제목](#)

---

<h2 id="핵심-기술-core-technologies">💡 핵심 기술 (Core Technologies)</h2>
사용했던 핵심 기술들입니다.

- **클라우드 (Clouds):** AWS
- **컨테이너 (Containers):** Docker
- **IaC (Infrastructure as Code):** Terraform
- **CI/CD:** GitHub Actions
- **데이터베이스 (Databases):** MySQL (EC2)
- **모니터링 & 로깅:** Prometheus / Grafana
- **VPN:** OpenVPN
- **로드밸런싱 & CDN:** ALB | CloudFront
- **DNS & 인증서:** Route 53 | ACM
- **스토리지:** S3