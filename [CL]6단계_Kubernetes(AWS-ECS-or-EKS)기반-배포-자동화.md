# ☸️ Kubernetes(EKS 기반) 배포 자동화 - 도입 배경 및 필요성

## ✅ 왜 EKS로 넘어가는가?

`마롱(Marong)` 서비스는 다음과 같은 진화를 거쳤습니다:

- 초기: 단일 EC2 + 수작업 빅뱅 배포
- → CI/CD 자동화 (GitHub Actions) 구축
- → Docker 기반 컨테이너화
- → Kubeadm으로 Kubernetes 자체 클러스터 구성
- → [현재] EKS 기반 관리형 Kubernetes로 **운영 최적화 및 확장성 확보** 필요

**Kubeadm 기반 수동 클러스터 운영**은 개발 초기단계에서는 유효했지만, 서비스가 성장하면서 다음과 같은 한계에 직면했습니다:

| 문제점 | 세부 내용 |
|-------|-----------|
| 클러스터 관리 오버헤드 | 직접 노드 모니터링, 패치 관리, 스케일링, 보안 설정을 해야 했음 |
| 운영 자동화 부족 | 장애 대응, 노드 추가/삭제 시 수작업 필요 |
| 업그레이드/패치 어려움 | Kubernetes 버전 업그레이드가 수동 + 다운타임 발생 위험 |
| 가용성 한계 | 마스터 노드 HA 구성 복잡, etcd 관리까지 부담 |
| 확장성 제약 | 워커 노드 추가/삭제가 수동이고 느림 |
| 관측성 부족 | 자체 Prometheus, Grafana, Alertmanager 구축 및 운영 부담 |

---

## ✅ EKS 도입의 핵심 이유

> **"Kubernetes는 직접 운영하지 말고, 관리형 서비스를 활용하라."** — 업계 표준 방향

| 기존(Kubeadm) | 개선(EKS) |
|---------------|-----------|
| 수작업 운영 | AWS가 Control Plane 관리 (APIServer, etcd, Controller HA) |
| 수동 업그레이드 | 관리형 Kubernetes 버전 업그레이드 지원 |
| 보안 직접 구성 | IAM 연동, 인증/권한 관리 쉽게 설정 가능 |
| 클러스터 확장 직접 구성 | AutoScaling Group + Cluster Autoscaler 자동 확장 지원 |
| 노드 장애 수동 복구 | 헬스 체크 및 장애 시 자동 복구 |
| 부하 분산 수작업 설정 | ALB Ingress Controller 기본 지원 |
| 모니터링 구축 필요 | CloudWatch, Container Insights 기본 연동 가능 |
| 추가 스택 직접 설치 | Istio, Prometheus도 Helm 차트로 쉽게 설치/업데이트 |

---

## ✅ 마롱 서비스의 AWS 기반 최종 아키텍처 전환 방향

- 프론트엔드 → `React` 빌드 후 **S3 + CloudFront** 배포 (K8s 밖으로 분리)
- 백엔드 → `Spring Boot JAR` → **EKS Deployment**에 배포
- AI 서버 → `Python 모델 추론 서버` → **EKS Deployment**에 배포
- DB → `AWS RDS` (Aurora MySQL)로 외부 관리
- Ingress → `ALB Ingress Controller` 사용해 로드밸런싱
- 서비스 메쉬 → `Istio` 도입해 트래픽 제어 및 관측성 강화
- 모니터링 → `Prometheus + Grafana`, `CloudWatch` 연동

---

## ✅ 요약

| 항목 | 내용 |
|------|------|
| 운영 관리 최소화 | EKS가 Kubernetes Control Plane을 운영 |
| 서비스 확장성 확보 | 자동 스케일링 기반 부하 대응 |
| 무중단 배포 강화 | Rolling Update, Canary 지원 |
| 트래픽 집중 대응 | HPA + ALB Ingress로 탄력적 부하 분산 |
| 관측성 강화 | Istio, Prometheus 기반 실시간 모니터링 체계 구축 |

---

> **결론:**  
> 단순히 Kubernetes를 "쓸 줄 아는" 수준을 넘어서,  
> **EKS + Istio + Prometheus** 조합을 통해  
> **서비스 가용성, 확장성, 운영 자동화, 관측성까지 체계화하는 것이 이번 6단계의 목표입니다.** 🚀
