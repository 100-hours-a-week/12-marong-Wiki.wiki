# 🐳 Docker 도입 전략 설명서 for '마롱' 서비스

## 0. Docker 도입 아키텍처


![Mallong-diagram drawio](https://github.com/user-attachments/assets/31740c63-c4c6-4fd6-b604-f0b23d0f2cfb)

---

## 1. Docker 도입 배경 및 필요성

### 📌 기존 문제점 (SFTP 기반 수동 배포 시스템)
- 배포 환경이 로컬 또는 EC2 서버에 종속되어 있어 환경 설정 불일치 문제가 자주 발생함
- 수작업으로 서버에 접근 후 빌드 및 실행 → 오류 발생 시 원인 파악 어려움
- CI/CD 구축 이후에도, 서버 구성과 실행이 수동으로 이뤄지는 병목 존재

### 💡 Docker 도입 필요성
- **환경 일관성** 확보: 로컬/CI/서버 모두 동일한 환경 보장
- **배포 효율성 향상**: 컨테이너 기반 배포로 무중단 배포 및 롤백 용이
- **확장성 고려**: 향후 EKS 기반 MSA로의 전환 시 필수 인프라 기술

---

## 2. Docker 도입 범위 및 구성 계획

| 도입 대상 | 설명 |
|------------|------|
| Backend(Spring) | Gradle 빌드 후 JAR 패키지를 포함한 컨테이너 이미지 생성 |
| Database (개발환경) | Docker 기반 MySQL/PostgreSQL 로컬 컨테이너 운영 |
| Frontend (향후 추가 시) | React/Next.js 앱 컨테이너화 고려 |
| Nginx Reverse Proxy | Static 파일 서빙 + HTTPS 종단점 구성 (향후 도입) |

---

## 3. 정량적 근거를 통한 기대 효과

| 항목 | 수치 기반 효과 |
|------|----------------|
| 배포 시간 단축 | 평균 15분 → 2분 이내 (컨테이너 빌드 후 교체 배포 시) |
| 오류율 감소 | 환경 불일치 이슈 80% 이상 제거 |
| 개발 속도 향상 | 팀원 간 환경 차이 제거 → 개발 환경 세팅 시간 30분 → 1분 |

---

## 4. 컨테이너 이미지 빌드 및 관리 방안

- **Dockerfile 작성 표준화**
  - 멀티스테이지 빌드 적용 (build / run stage 분리)
  - 보안 취약점 방지를 위한 최소 OS 기반 이미지 사용 (예: `openjdk:17-jdk-slim`)

- **이미지 버전 관리**
  - `marong-backend:dev-<commit-hash>`
  - `marong-backend:release-<version>`

- **이미지 저장소**
  - 개발: GitHub Container Registry (GHCR)
  - 운영: AWS ECR (향후 이관 고려)

---

## 5. 컨테이너 간 연동 및 네트워크 구성

- **docker-compose 기반 로컬 환경 구성**
  - Backend + DB + Redis 등 연결된 서비스 로컬에서 통합 실행

```yaml
db:
  image: mysql:8.0
  environment:
    MYSQL_ROOT_PASSWORD: secret
    MYSQL_DATABASE: marong

backend:
  build: .
  depends_on:
    - db
  environment:
    SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/marong
```

- **Bridge 네트워크 구성**을 통해 내부 DNS 기반 접근 (ex. `db:3306`)

---

## 6. Dev / Prod 환경의 Docker 활용 방안

### 🧪 Dev 환경
- `docker-compose up` 명령으로 로컬 개발자도 즉시 환경 구성 가능
- 테스트 데이터 포함된 DB와 함께 올인원 실행
- GitHub Actions에서 `dev` 브랜치 push 시 이미지 빌드 및 GHCR에 저장

### 🚀 Prod 환경
- Github Actions → EC2 서버로 SSH 전송
- 기존 `jar` 방식에서 `docker run` 방식으로 전환
- 향후 ECS or EKS 환경 전환을 고려하여 이미지 기반 배포 체계 유지
- 환경변수는 `.env` 파일 또는 GitHub Secrets로 주입

---

## 7. Docker 도입의 리스크 및 대응 전략

| 리스크 요인 | 설명 | 대응 전략 |
|------|------|------|
| 이미지 용량 증가 | 불필요한 의존성 포함 시 이미지가 비대해질 수 있음  | 멀티 스테이지 빌드 활용, Alpine 기반 경량 이미지 사용 |
| 보안 취약점 | 이미지에 포함된 라이브러리에서 CVE 취약점 발생 가능 | Trivy 등 취약점 스캐너로 정기 검사, 이미지 서명 활용 |
| 상태 저장 서비스와의 연동 | DB 등 상태 기반 서비스 연결이 복잡해질 수 있음 | DB는 외부 관리형 서비스(RDS 등), 데이터는 Docker Volume 활용 |
| 환경 차이 | 로컬 Docker와 k8s 환경 차이로 발생하는 문제 존재 | docker-compose -> Helm 기반으로 점진적 전환 계획 수립 |

## 8. Docker 도입 전후 성능 및 운영 지표
| 항목 | 도입 전 | 도입 후(예상) | 개선 효과 |
|------|------|------|------|
| 배포 소요 시간 | 약 15분(SFTP 수동 배포) | 약 3분 (CI -> Docker & Build & Run) | 약 80% 단축 |
| 환경 일관성 | 개발/운영 간 환경 차이 존재 | Docker로 완전 동일 환경 구성 | QA 품질 및 디버깅 효과율 향상 |
| 장애 원인 분석 효율성 | 환경별 차이로 원인 추적 어려움 | 구성 일치로 빠른 로그 분석 가능 | 운영 안정성 향상 |
| 테스트 환경 구성 | EC2 직접 설정 필요 | docker-compose up으로 1분 이내 구성 | 개발 효율 및 협업 속도 개선 |

## 9. Docker 보안 전략 (Overview + Details)

### 핵심 보안 고려사항
- Dockerfile 내에 민감 정보 저장 금지 (예: DB 비밀번호)
- 이미지 최소화 및 취약점 스캐닝 도구 활용 (Grype, Trivy)
- 컨테이너는 반드시 제한된 권한 (non-root user)로 실행

### 권한 및 시크릿 관리 방안
- 이미지 무결성 검증: cosign, notary 등 활용
- 비공개 이미지 레지스트리(GCR, GitHub Packages 등) 사용
- `USER nobody` 등 Dockerfile 내 root 권한 제거
- 환경변수는 `.env` 또는 CI/CD 시크릿 환경에서 주입
- 운영 환경에서는 GCP Secret Manager 연동 고려

## 11. 향후 계획 및 확장

| 단계 | 계획 |
|------|------|
| 1단계 | 기존 배포 방식 → Docker 기반 단일 인스턴스 배포로 전환 |
| 2단계 | docker-compose + CI/CD 통합 배포 구성 완료 |
| 3단계 | AWS ECS / GCP Cloud Run 도입 검토 (서버리스로 확장) |
| 4단계 | EKS 기반 MSA 아키텍처 구축 + Helm + GitOps (ArgoCD) |

---

