### 설계 과제 (내일 트렌트, 노아한테 물어보기)

1. 모델 서빙 모듈을 **Docker로 컨테이너화**
2. **수평적 스케일링** 구조를 위한 Kubernetes 환경 구성
3. **로드밸런서** 또는 **API 게이트웨이**(ex. Nginx, AWS ALB) 설정
4. **클라우드 오토스케일링** 정책 수립 (예: CPU 70% 초과 시 인스턴스 자동 증가)
5. **모니터링 지표** 정의: 응답 시간, 오류율, 리소스 사용률
6. **시각화 대시보드 구성**: Prometheus + Grafana
7. 예상 **트래픽 규모에 따른 리소스 설계**: 사용자 수 증가 대응 전략 포함

---

###  제출 항목 정리

### 1. 아키텍처 다이어그램

```
[User Request]
      ↓
[API Gateway / Load Balancer]
      ↓
[Model Service Pod 1]  [Model Service Pod 2]  [Model Service Pod 3]
      ↓
[Response]
```

### 2. 사용한 인프라 기술 및 환경

| 항목 | 기술 | 설명 |
|------|------|------|
| 컨테이너화 | Docker | API + 모델을 이미지화 |
| 오케스트레이션 | Kubernetes | Pod 확장, 복구, 배포 자동화 |
| 클라우드 플랫폼 | AWS / GCP / Azure | 탄력적 인프라 |
| 로드밸런서 | Nginx, ALB | 트래픽 분산 |
| 모니터링 | Prometheus + Grafana | 실시간 상태 시각화 |
| 로깅 | Loki / ELK Stack | 에러 추적, 성능 분석 |

### 3. 모니터링 지표 및 수집 방식

| 지표 | 설명 | 수집 도구 |
|------|------|-----------|
| 응답 시간 | 모델 예측에 걸리는 시간 | Prometheus |
| 오류율 | 4xx, 5xx 비율 | Loki / CloudWatch |
| CPU / GPU 사용률 | 리소스 상태 | Node Exporter, DCGM |
| 요청량 | 초당 트래픽 | Prometheus |
| 알림 시스템 | Slack, Email 등 | Alertmanager |

### 4. 부하 테스트 시뮬레이션

- 도구: Locust / k6 / Apache JMeter
- 시나리오: 사용자 100 → 1000명 증가에 따른 응답 시간 측정
- 예시 결과:
  - 100명 동시 접속 → 평균 0.3s
  - 1000명 동시 접속 → 평균 1.2s (3개 Pod로 대응)

### 5. 향후 확장 고려사항

- **GPU 기반 모델 스케일링 전략**: GPU 사용률 70% 이상 시 오토스케일
- **무중단 배포**를 위한 Blue/Green 배포 방식 도입
- 트래픽 급증 시 **자동 확장 → 안정적인 응답 보장**
- 팀 서비스 성장 대비, **클라우드 예산 계획 및 리소스 최적화 전략** 포함

---