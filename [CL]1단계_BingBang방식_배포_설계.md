## 📌 개요

- **서비스 구성**: React (Vite) 프론트엔드 + Spring Boot 백엔드 + Python 기반 AI 추론 로직 + MySQL DB
- **인프라 환경**: Google Cloud Platform(GCP) - 단일 VPC 내 단일 Compute Engine 인스턴스 구성
- **배포 방식**: CI/CD 미사용, 수동 SFTP 업로드 및 SSH 접속을 통한 직접 실행 (Big Bang 수작업 방식)

---

## 📈 0. Bing Bang 배포 Architecture Diagram

![image](https://github.com/user-attachments/assets/9a5a5954-ad46-465c-a4f4-8bf979a97222)

---

## 🔧 1. 인스턴스 초기 환경 세팅 (최초 1회)

> 신규 인스턴스 생성 후 필수적으로 수행해야 할 기본 환경 설치 및 설정 절차입니다.

```bash
# 시스템 업데이트
sudo apt update && sudo apt upgrade -y

# Java 설치 (Spring Boot 실행용)
sudo apt install openjdk-21-jdk -y

# Python 및 패키지 설치 (AI 추론 로직 실행용)
sudo apt install python3 python3-pip -y
pip3 install -r /home/ubuntu/ai/requirements.txt

# MySQL 설치
sudo apt install mysql-server -y

# Tomcat 설치
sudo apt install tomcat9 -y

# Nginx 설치 (정적 파일 서빙용)
sudo apt install nginx -y

# SFTP (OpenSSH 서버 기반으로 활용)
sudo apt install openssh-server -y

# 방화벽 설정 (필요시)
sudo ufw allow OpenSSH
sudo ufw allow 22/tcp    # SFTP
sudo ufw allow 80/tcp    # 프론트엔드 접근
sudo ufw allow 8080/tcp  # 백엔드 API 접근
```

---

## 🚀 2. 수작업 배포 절차

| 단계 | 작업 내용 | 담당자 | 사용 도구 | 명령어/경로 | 예상 시간 | 다운타임 |
|------|----------|--------|-----------|-------------|------------|-----------|
| 1 | 프론트엔드(Vite) 빌드 | 개발자 | 로컬 터미널 | `npm run build` | 1분 | ❌ |
| 2 | 백엔드(Spring WAR) 빌드 | 개발자 | 로컬 터미널 | `./gradlew build` | 1~2분 | ❌ |
| 3 | SFTP로 파일 업로드 | 개발자 | CLI | WAR → `/opt/tomcat/webapps/`<br>React → `/var/www/html/` | 3분 | ⭕️ (프론트 단기 중단 가능) |
| 4 | 백엔드 서비스 재시작 | 운영 담당자 | SSH | `sudo systemctl restart tomcat` | 10초 | ⭕️ (api 단기 중단 가능) |
| 5 | 프론트엔드 배포 확인 | 운영 담당자 | 브라우저 | - | 1분 | ❌ |
| 6 | AI 추론 파이프라인 테스트 | 개발자 | SSH + Python | `python3 ai_executor.py` | 1분 | ❌ |
| 7 | API / DB 연동 점검 | 개발자 | Postman or 브라우저 | GET/POST 요청 테스트 | 2분 | ❌ |
| 8 | 로그 점검 및 마무리 | 운영 담당자 | SSH | `tail -f /var/log/nginx/access.log`<br>`tail -f /var/log/tomcat9/catalina.out` | 2분 | ❌ |

---

## ✅ 배포 체크리스트

- [ ] React build 수행 완료 (`vite`)
- [ ] Spring Boot WAR 파일 빌드 완료
- [ ] SFTP를 통한 파일 업로드 완료
- [ ] Tomcat 재시작 수행
- [ ] Nginx 정적 파일 배포 확인
- [ ] AI 추론 로직 정상 작동 확인
- [ ] DB 저장 및 API 응답 정상 확인
- [ ] 주요 로그에 에러 없음

## 🛠️ 3. 도입 배경 및 한계 분석

### ✅ 도입 배경: 왜 수작업 Big Bang 배포를 선택했는가?

이번 프로젝트는 ‘마니또 커뮤니티 서비스’의 MVP(Minimum Viable Product) 버전을 초기 출시하는 단계로, 다음과 같은 환경적 판단에 따라 **수작업 Big Bang 배포 방식을 전략적으로 선택**하였습니다.

1. **MVP 중심의 단기 배포 전략**
   - 현재는 마니또 서비스의 초기 사용자 확보 및 시장 반응 확인이 목표이므로, **복잡한 자동화 파이프라인 없이 빠르게 배포**하는 것이 더 중요했습니다.
   - 기능 구현 완료 후 SFTP를 통해 단일 인스턴스에 수작업으로 배포하는 구조는 MVP 환경에 적합했습니다.

2. **리소스 제약 속 최소 비용 배포**
   - 예산과 인력이 제한된 상황에서, CI/CD 시스템을 구축하거나 멀티 인프라를 구성하는 대신, **GCP Compute Engine 단일 인스턴스에 프론트/백엔드/AI 모델을 모두 통합** 운영하는 방식으로 비용을 절감했습니다.

3. **낮은 변경 빈도와 단일 인스턴스 구조**
   - 서비스 구조상 MVP 단계에서는 **수시 업데이트보다는 초기 버전을 안정적으로 올려두는 것이 핵심**이었으며, 버전 변경이 적을 것이라는 가정 하에 반복 배포 부담도 크지 않았습니다.

4. **기술 복잡도 최소화**
   - React(Vite), Spring Boot, Python 기반 AI 추론 등은 빌드 결과물이 명확하고 SFTP로 업로드하기 용이하여, 굳이 Docker나 배포 자동화를 도입하지 않아도 운영이 가능했습니다.

---

## ⚠️ 수작업 배포의 한계

| 항목 | 내용 |
|------|------|
| 운영 자동화 부족 | 버전이 올라가고 기능이 추가될수록 **CI/CD 없이 수작업 배포 유지가 어려움** (예: v2, v3 등) |
| 코드 통합 오류 위험 | 여러 명이 동시에 개발하다 보니 **코드 병합 과정에서 충돌이 발생**하며, 수동 조정 중 실수가 생길 가능성 존재 |
| 예상 외 다운타임 | 사람이 직접 SFTP로 파일을 올리고 서비스를 재시작하는 구조상, 예상보다 배포 시간이 길어지거나 중단 시간이 길어질 수 있음 |
| 배포 후 확인 부담 | 로컬에서는 정상 동작하던 코드가 병합 후 서버에 배포되면 에러가 발생할 수 있음에도, **배포 전에는 이를 자동으로 검증할 수단이 없음** |
| 롤백 어려움 | 배포 후 문제가 발생해도 **이전 상태로 빠르게 롤백할 방법이 마땅치 않음**, 별도 버전 관리나 백업 없이 진행되는 경우 위험 증가 |

---

### 📌 정량적 예시

- 현재 예상 사용자 수는 수십 명 수준으로, 일일 배포 빈도는 **1회 미만**임
- 수작업 배포 소요 시간은 약 **10~15분**, 평균 **다운타임 30초~1분 내외**
- 테스트 자동화 부재로, 배포 전후의 기능 점검은 **전적으로 개발자의 수동 확인에 의존**

---

### 📈 향후 개선 방향

| 제안 | 설명 |
|------|------|
| CI/CD 도입 | GitHub Actions 등을 활용한 테스트 및 자동 빌드, 배포 체계 마련 |
| 코드 통합 자동 검증 | PR 병합 시 Lint/Build/Test 수행으로 병합 안정성 확보 |
| Docker 컨테이너화 | 백엔드, 프론트, AI 파이프라인을 개별 이미지로 분리 가능 |
| 롤백 체계 마련 | 버전된 아티팩트를 저장하고, 실패 시 빠르게 이전 버전으로 복구할 수 있는 환경 구성 |
| 무중단 배포 구조 | 추후 사용자 수 증가에 대비한 Blue/Green 또는 Rolling 배포 전략 도입 검토 |

---

### 🧩 요약

Big Bang 수작업 배포는 **MVP 단계에서 빠르고 단순한 출시를 위한 현실적인 전략**이었으며, 제한된 리소스로도 안정적인 초기 운영을 가능하게 했습니다.  
하지만 서비스가 점차 성장하고 협업 인원, 기능 변화, 사용자 요구가 증가함에 따라 **보다 체계적이고 신뢰성 있는 자동화 배포 시스템(CI/CD)**의 도입이 필수적인 과제로 떠오르고 있습니다.
