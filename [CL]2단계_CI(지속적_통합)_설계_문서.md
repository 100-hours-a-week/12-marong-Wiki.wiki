# 📚 목차

- [1. CI 도구 선택 및 도입 배경](#1-CI-도구-선택-및-도입-배경)
- [2. CI 도입 필요성 및 효과](#2-CI-도입-필요성-및-효과)
- [3. CI 파이프라인 설계](#3-CI-파이프라인-설계)
- [4. GitHub Actions 설정 구조 ](#4-GitHub-Actions-설정-구조)

# 1. CI 도구 선택 및 도입 배경

## 선택 도구: GitHub Actions

## 도입 배경

우리 팀은 **마니또 기반 SNS 서비스 `마롱(Marong)`** 을 개발하며, 초기에는 **EC2 단일 인스턴스에서 SFTP 기반 수동 배포** 방식으로 서비스를 운영해왔습니다.
이 방식은 2주간의 짧은 스프린트 기간동안 개발을 완료하고 빠르게 서비스를 배포하는 데에 적합했지만, 실제 운영 과정에서는 다음과 같은 문제들이 발생했습니다:

### 기존 빅뱅 배포 방식의 문제점

- SFTP 수동 업로드로 인해 **작은 실수도 전체 서비스 중단** 위험 및 시간 소모
- 배포 과정에서 휴먼 에러로 인한 시스템 중단 혹은 손상 가능성
- 빅뱅 배포 이후 예정되어있는 버전 4까지의 배포 과정까지 많은 기능 추가가 이뤄질 예정
  - api 테스트, 점검 등 배포를 여러 번 해야함
  - 그때마다 **파일을 하나씩 수동으로 선택하고 업로드**하기에는 너무 비효율적
- 각자의 로컬에서 개발하고 난 후 테스트 없이 실시간 반영되어 **버그 발생률 증가**
- 배포는 특정 인원만 가능, **협업이나 지식 공유 어려움**
- **불규칙한 배포 주기**로 인해 빠른 피드백 루프 형성 어려움

---


## GitHub Actions 선택 이유

| 이유 | 설명 |
|------|------|
| 낮은 진입 장벽 | 환경 설정에 많은 시간이 들지 않아 빠르게 기능을 배포하려 하는 `마롱`의 서비스 성격과 잘 맞음 |
| GitHub과의 자연스러운 연동 | Push, PR, 브랜치 이벤트 기반 워크플로우 |
| 별도 인프라 불필요 | 외부 CI 서버 없이 Actions만으로 자동화 가능 |
| YAML 기반 구성 | 직관적인 설정 방식, 낮은 진입 장벽 |
| 다양한 커뮤니티 액션 | 테스트/빌드/배포 단계별 서드파티 지원 풍부 |
| EC2 호환성 우수 | SSH, SCP 등을 통해 기존 EC2와 쉽게 연결 가능 |

---

## 결론

본 프로젝트에서는 CI 도입을 통해 기존 SFTP 기반 수동 배포 방식에서 발생하던 **안정성 저하, 협업 비효율, 릴리즈 지연** 등의 문제를 해소하였습니다.
이를 기반으로 자동화된 테스트-빌드-배포 파이프라인을 구축하여 `마롱`의 기능 개발 및 배포 주기를 단축시켰으며 
특히, 수동 오퍼레이션에서 발생하던 오류 가능성을 줄이고 개발자 간의 협엽 효율을 높여 **기능 출시의 민첩성**을 확보할 수 있을것으로 예상

---

# 2. CI 도입 필요성 및 효과

마롱(Marong) 서비스는 프론트엔드, 백엔드, 그리고 AI 로직 등 다양한 기술 스택이 결합된 형태로 병렬 개발이 진행되고 있습니다. 이러한 환경에서는 수작업에 의존한 테스트 방식만으로는 각 영역의 품질을 효율적으로 보장하기 어려운 한계에 직면하게 됩니다.

또한 PR 병합 이후 빌드 실패나 테스트 오류가 배포 직전에야 발견되는 사례가 발생하면서, 전체 릴리즈 일정을 지연시키는 원인이 되었습니다. 이는 실시간 사용자 피드백을 바탕으로 빠르게 개선 사항을 반영해야 하는 마롱 서비스의 특성상 큰 제약이 되었습니다.

이에 따라 기능별 테스트가 자동으로 수행되는 CI 파이프라인의 도입이 필수적으로 요구되었고, 이를 통해 QA 품질의 일관성을 유지하면서 개발 속도 역시 향상시킬 수 있었습니다. 린트, 빌드, 테스트, 배포에 이르는 반복적인 개발 작업을 자동화함으로써 개발자의 생산성을 높이고, 안정적인 기능 제공 기반을 마련하게 되었습니다.

| 구분 | 설명 |
|------|------|
| 📈 변경 사항 증가 | 프론트엔드, 백엔드, AI 로직 등 다양한 영역의 코드가 병렬로 개발되며, 수작업 테스트만으로 품질 확보에 한계 도달 |
| ⌛ 통합 후 오류 지연 발견 | PR 병합 후 빌드 실패나 테스트 오류가 **배포 단계에서야 발견**되는 경우 존재 |
| 🤖 테스트 자동화 필요성 | 기능별 테스트 수행 여부를 **자동으로 검증**하여 QA 품질 및 안정성 확보 필요 |
| 🔄 반복 작업 자동화 | 빌드, 테스트, 린트, 배포 등 반복되는 작업을 자동화하여 개발 효율성 향상 |

---

# 3. CI 파이프라인 설계
### CI 아키텍처
![ci drawio (1)](https://github.com/user-attachments/assets/4972aff6-1208-4d81-9f3d-82e9690a56ae)



### 트리거 조건

- `dev` 브랜치로 Push 발생 시 자동 실행
- `main` 브랜치로 Pull Request 생성 시 자동 실행 (병합 전 검증)

### 파이프라인 단계

| 단계 | 설명 | 주요 도구 |
|------|------|-----------|
| 1. **CI Trigger** | PR 또는 Push 이벤트 발생 시 워크플로우 시작 | GitHub Events |
| 2. **Dependency Install** | React, Spring Boot, Python 의존성 설치 | `npm ci`, `./gradlew`, `pip install` |
| 3. **Build** | 프론트엔드(Vite), 백엔드(Spring Boot WAR 빌드) | `npm run build`, `./gradlew build` |
| 4. **Test** | 유닛 및 통합 테스트 수행 | Jest (React), JUnit (Spring), pytest (AI) |
| 5. **Lint / Quality Check** | 코드 스타일 검증 및 정적 분석 | ESLint, Checkstyle, flake8 등 |
| 6. **Artifact 저장** (선택) | 빌드 결과물 저장 (WAR, static files 등) | `upload-artifact`, JFrog 등 |
| 7. **Notification** | Discord 또는 GitHub badge로 빌드 상태 알림 | `action-discord`, shields.io |

---

# 4. GitHub Actions 설정 구조 

###(`.github/workflows/ci.yml`)

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "dev" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Install Python dependencies
        run: |
          pip install -r requirements.txt

      - name: Install & Test (Frontend)
        run: |
          cd frontend
          npm ci
          npm run lint
          npm test
          npm run build

      - name: Build & Test (Backend)
        run: |
          cd backend
          ./gradlew build
          ./gradlew test

      - name: Run Python Tests
        run: |
          cd ai
          pytest

      - name: Upload Build Artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-artifacts
          path: |
            backend/build/libs/*.war
            frontend/dist

      - name: Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          args: '{{ EVENT_PAYLOAD.repository.full_name }} - 빌드 상태: ${{ job.status }}'
        env:
          DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK_URL }}
```

# 6. Branch Strategy

---

<aside>
📌

Git-Flow를 기반으로 진행하며, 다음과 같은 브랜치를 사용함

</aside>

![gitflow](https://github.com/user-attachments/assets/e69ad70b-cd1d-403c-8358-0092aa3d149f)


- **main**
    - 배포 가능한 상태의 코드를 유지
    - 모든 배포는 `main`에서 이루어짐
- **develop**
    - 다음 출시 버전을 대비하여 개발
- **feature**
    - 추가 기능 개발
    - `develop`에서 분기
- **release**
    - 다음 버전을 준비
    - `develop` → `release` 로 옮긴 후 QA, 테스트 진행 완료 시 `main`으로 merge
- **hotfix**
    - `main`에서 발생한 버그를 수정

# 7. 스크립트 단계별 설명

## 🔹 Checkout & 환경 구성

| 단계 | 설명 | 명령 또는 액션 |
|------|------|----------------|
| 코드 체크아웃 | 현재 커밋된 소스코드 가져오기 | `actions/checkout@v3` |
| Node.js 설정 | 프론트엔드 빌드용 Node.js 18 설치 | `actions/setup-node@v3` |
| JDK 설정 | 백엔드 빌드용 Java 17 설치 | `actions/setup-java@v3` |
| Python 설치 | AI 테스트용 Python 및 패키지 설치 | `apt install`, `pip install` |

---

### 🔹 프론트엔드 처리

| 작업 | 명령어 | 설명 |
|------|--------|------|
| 의존성 설치 | `npm ci` | 빠르고 일관된 패키지 설치 |
| 린트 검사 | `npm run lint` | ESLint 기반 코드 스타일 검사 |
| 유닛 테스트 | `npm test` | Jest 기반 테스트 수행 |
| 빌드 | `npm run build` | Vite 기반 정적 파일 빌드 (`dist/` 생성) |

---

### 🔹 백엔드 처리

| 작업 | 명령어 | 설명 |
|------|--------|------|
| 빌드 | `./gradlew build` | Spring Boot WAR 패키징 |
| 테스트 | `./gradlew test` | JUnit 기반 유닛 테스트 수행 |

---

### 🔹 AI 모델 테스트

| 작업 | 명령어 | 설명 |
|------|--------|------|
| 테스트 실행 | `pytest` | Python 기반 모델 추론 테스트 수행 |

---

## 산출물 및 알림

### 저장되는 빌드 결과물

| 경로 | 설명 |
|------|------|
| `frontend/dist/` | React 앱의 정적 파일 결과물 |
| `backend/build/libs/*.war` | Spring Boot 빌드된 WAR 파일 |

> 이 결과물은 `actions/upload-artifact`를 통해 GitHub Actions 워크플로우 실행 결과로 저장됩니다.

---

### Discord 알림 설정

- 빌드 성공/실패 결과를 Discord으로 전송
- Webhook 주소는 GitHub Secrets에 저장

```yaml
env:
  DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
```

## GitHub Secrets

CI 파이프라인 내에서 민감한 정보를 안전하게 관리하기 위해, 다음 항목을 GitHub의 `Settings > Secrets and variables > Actions` 경로에서 등록해야 합니다.

| Secret Key | 용도 |
|------------|------|
| `DISCORD_WEBHOOK_URL` | Discord 알림 전송에 사용할 Webhook 주소 |

## 빌드 실패 조건

CI 파이프라인은 아래 조건 중 **하나라도 실패**할 경우 전체 워크플로우를 즉시 중단하며, Slack 알림 또는 GitHub Actions UI를 통해 오류 상황이 전달됩니다.

| 항목 | 실패 조건 | 처리 방식 |
|------|-------------|----------------------------|
| ✅ 린트 오류 | `npm run lint` 실행 중 오류 발생 | 즉시 실패 (`exit 1`), 이후 단계 미수행 |
| ✅ 프론트엔드 테스트 실패 | `npm test` 실패 | Job 실패로 간주, 빌드 중단 |
| ✅ 백엔드 테스트 실패 | `./gradlew test` 실패 | Job 실패로 간주, 빌드 중단 |
| ✅ AI 테스트 실패 | `pytest` 테스트 실패 | Job 실패로 간주, 결과물 생성 생략 |
| ✅ 빌드 실패 | 프론트 또는 백엔드 빌드 오류 | 결과물 미생성, 워크플로우 중단 |
| ✅ 아티팩트 누락 | 지정된 산출물 경로에 파일 없음 | Slack 알림 전송, CD 단계로 전달 차단 |

> 실패가 발생하면 전체 워크플로우는 **`job.status != success`** 상태로 종료되며, Slack 알림에는 실패 원인이 포함됩니다.

## 향후 발전 방향

현재 구성된 CI 파이프라인은 빌드, 테스트, 린트, 산출물 생성까지를 자동화하지만, 향후 확장성과 품질 관리를 위해 다음과 같은 개선 사항을 단계적으로 도입할 계획입니다.

| 개선 항목 | 설명 |
|------------|------|
| ✅ 테스트 커버리지 리포트 수집 | `Codecov`, `Coveralls` 등과 연동하여 각 모듈의 테스트 커버리지 시각화 및 품질 지표 추적 |
| ✅ 정적 분석 도구 도입 | `SonarQube`, `reviewdog`, `pylint`, `checkstyle` 등을 사용하여 코드 품질을 정량적으로 평가 |
| ✅ CD(지속적 배포) 연동 | 워크플로우가 성공하면 자동으로 배포가 이루어지도록 GitHub Actions + SSH 배포 또는 ArgoCD 등과 연계 |
| ✅ PR 리뷰 자동화 | `danger.js`, `reviewdog` 등을 도입하여 PR 단계에서 코드 규칙 위반이나 위험 패턴 자동 감지 |
| ✅ 병렬 테스트 실행 | 프론트엔드, 백엔드, AI 테스트를 별도 Job으로 분리하여 전체 실행 시간을 단축 |
| ✅ 알림 고도화 | Discord 알림에 테스트 커버리지 변화, 주요 통계, 최근 실패 이력 등을 포함하여 피드백 품질 향상 |

> 위 항목들은 팀의 운영 규모 및 프로젝트 복잡도 증가에 따라 점진적으로 적용할 수 있으며, CI/CD 자동화 체계의 완성도를 높이는 핵심 전략입니다.

