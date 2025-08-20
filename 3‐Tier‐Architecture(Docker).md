# ☁ Jemyeonso-(3-Tier-Architecture)
<img width="877" height="678" alt="스크린샷 2025-08-20 오전 11 04 42" src="https://github.com/user-attachments/assets/29876218-452f-4ca4-8a92-d5fd96a1995c" />

## 아키텍처 설명

### 1. 전체 개요
- **CI/CD 파이프라인(GitHub Actions + Docker + ECR + S3)** 과  
- **AWS 클라우드 인프라(VPC, ALB, EC2, DB, S3, CloudFront, Route53)** 가 결합된 구조입니다.  
- 프론트엔드는 **S3 + CloudFront** 를 통해 정적 웹 사이트 호스팅되어 배포되고, 백엔드는 **ALB + EC2(WAS) + DB** 구조로 운영됩니다.  

---

### 2. CI/CD Pipeline
1. **Developer → GitHub**  
   개발자가 GitHub에 소스코드를 푸시합니다.  

2. **GitHub Actions**  
   - 소스 변경 시 GitHub Actions가 빌드를 실행합니다.  
   - 프론트엔드 빌드 결과물을 **S3 버킷(`/jemyonso-front-builds`)** 에 저장합니다.  
   - Docker 이미지를 빌드하여 **ECR(Amazon Elastic Container Registry)** 에 업로드합니다.  

3. **Parameter Store**  
   빌드 및 배포 시 필요한 민감 정보(DB 연결 정보, API Key 등)를 안전하게 관리합니다.  

---

### 3. 프론트엔드 배포 경로
1. GitHub Actions에서 빌드된 프론트엔드 결과물이 **S3 버킷(`jemyonso-static-s3`)** 에 업로드됩니다.  
2. **CloudFront** 가 S3 버킷을 오리진으로 두고 전 세계 엣지 로케이션에서 캐싱합니다.  
3. **Route53** 에서 도메인을 관리하며, 사용자가 접속하면 CloudFront를 통해 정적 리소스를 제공합니다.  

### 4. 백엔드 배포 경로
1. GitHub Actions에서 Docker 이미지를 빌드하여 **ECR(Amazon Elastic Container Registry)** 에 업로드합니다.  
   - 이미지 태그는 GitHub SHA 또는 입력값(`image_tag`)을 사용합니다.  
   - `spring-latest` 태그도 함께 push 되어 최신 버전으로 관리됩니다.  

2. GitHub Actions가 **SSH 키**를 이용해 **OpenVPN 서버**에 접속합니다.  

3. OpenVPN 서버에서 다시 **웹 서버(EC2, Private Subnet)** 로 SSH 접속합니다.  

4. 웹 서버에서 다음 작업이 수행됩니다.  
   - AWS ECR에 로그인 (`aws ecr get-login-password`)  
   - 최신 Docker 이미지(`spring-latest`) Pull  
   - `/home/ubuntu/deploy/scripts/deploy.sh` 실행  
     → 기존 컨테이너를 중지하고 새 이미지를 기반으로 Spring Boot 애플리케이션을 실행  

5. 최종적으로 **사용자 요청 → Route53 → CloudFront → ALB → 웹 서버(새로운 컨테이너)** 경로로 서비스가 제공됩니다.  

---

### 5. AWS Cloud 인프라 (백엔드)
- **리전: ap-northeast-2 (서울 리전)**  

#### (1) VPC & 서브넷
- **VPC CIDR: 10.110.0.0/16**
- **Public Subnet (10.110.110.0/24)**  
  - NAT, ALB, OPENVPN 서버 배치  
- **Private Subnet (10.110.130.0/24)**  
  - WAS 서버(EC2) 배치, WAS Security Group 적용  
- **Private Subnet (10.110.150.0/24)**  
  - DB 서버 배치, DB Security Group 적용  

#### (2) 트래픽 흐름
1. 사용자가 웹 요청 → **Route53 → CloudFront → ALB**  
2. ALB에서 **웹 서버(EC2)** 로 트래픽 전달  
3. 웹 서버는 필요 시 **DB** 에 접근  

#### (3) 보안
- **Web Security Group**: 웹서버만 외부에서 접근 가능  
- **DB Security Group**: 오직 웹 서버에서만 접근 가능  

---

### 5. 로그 및 데이터 저장소
- **S3 버킷**
  - `/alb-logs` → ALB 로그 저장
  - `/profile`, `/documents/resumes` → 서비스 데이터 저장
  - `/db` → 데이터 백업 저장
  - `/jemyeonso-static-s3` → 정적 웹 사이트 호스팅 용
  - `/jemyeonso-front-builds` → 프론트엔드 빌드 결과물 저장

---

### 📌 요약
- **프론트엔드**: GitHub Actions → S3 → CloudFront  
- **백엔드**: GitHub Actions → Docker → ECR → ALB → EC2(WAS) → DB  
- **보안**: VPC 내 Public/Private Subnet 구분 + Security Group 적용  
- **운영 관리**: CI/CD 자동화, Parameter Store로 환경변수 보호, S3에 ALB 로그 및 리소스 저장  

---

## 주요 구성요소
| 영역             | 설명 |
|------------------|------|
| Developer        | 코드 작성 및 GitHub에 Push |
| GitHub           | 소스코드 저장소, GitHub Actions 트리거 |
| GitHub Actions   | CI/CD 파이프라인, Gradle 빌드(Spring Boot), Docker 이미지 빌드 및 배포 |
| Docker           | 애플리케이션 컨테이너화 (Spring Boot / FastAPI) |
| Amazon ECR       | Docker 이미지 저장소 |
| AWS S3           | 프론트엔드 정적 파일, 로그, 업로드된 사용자 문서 저장 |
| CloudFront       | S3 정적 파일 배포 (CDN) |
| Route53          | 도메인 관리 및 트래픽 라우팅 |
| OpenVPN          | VPC 내부 EC2(WAS, DB) 접속을 위한 중간 게이트웨이 |
| ALB (로드밸런서)    | 사용자 요청을 WAS 서버(Spring Boot, FastAPI 컨테이너)에 분산 처리 |
| EC2 (WAS)        | Spring Boot 및 FastAPI 컨테이너 실행 서버 |
| EC2 (DB)         | 데이터베이스 서버 (Private Subnet 배치) |
| Parameter Store  | 애플리케이션 환경변수 및 보안 설정 관리 |
| User             | 최종 사용자, 브라우저를 통해 서비스 이용 |

---

### 배포 프로세스

```text
Developer
    │
    ▼
GitHub (Push)
    │
    ▼
GitHub Actions (CI/CD)
    │
    ├──> Amazon ECR (Docker Image)
    │
    ├──> AWS S3 (Frontend Builds)
    │
    ▼
OpenVPN (Gateway to Private Subnet)
    │
    ▼
AWS EC2 (WAS, Private Subnet)
    ├──> Spring Boot Container
    └──> FastAPI Container
    │
    ▼
ALB (Load Balancer)
    │
    ▼
CloudFront (CDN, Static Assets from S3)
    │
    ▼
Route53 (Domain)
    │
    ▼
User (Browser Access)
