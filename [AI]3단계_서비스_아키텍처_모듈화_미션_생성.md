## 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램 작성

### 마니또 미션 생성 서비스 아키텍처 다이어그램

```
사용자 쿼리 or 그룹 피드 기반 콘텐츠
    + 그룹 설명 텍스트
        ↓
ChromaDB 유사 예시 검색
        ↓
LLM 미션 생성 (LangChain + HuggingFace)
        ↓
문장 정제 및 난이도 분류
        ↓
중복 제거 (SBERT + DBSCAN)
        ↓
이모지 부착 및 필터링
        ↓
최종 미션 DB 저장
```

---

## 2. 각 모듈의 책임(domain) 및 기능 설명

### main.py (MVP: 마니또 미션 생성 메인 실행 파일)
---
- 명시된 난이도 비율에 따라 쿼리를 구성하고,
- 그룹 설명 및 피드 콘텐츠 기반으로 LLM Prompt 구성
- 전체 파이프라인을 호출하고, 결과를 DB에 저장

---

### core/clova_inference.py (MVP: 미션 생성 핵심 파이프라인)

- `ClovaInference` 클래스
- ChromaDB 기반 유사 예시 검색 수행
- Prompt 생성 → LangChain 기반 LLM 호출
- 미션 후처리 전단계까지 통합 관리

---

### postprocess/clean_mission.py

- `CleanMission` 클래스
- 부적절 표현, 규칙 위반 미션 제거
- 마니띠 방/집 언급, 구체 정보 포함 문장 필터링

---

### postprocess/difficulty_classify.py

- `DiffiClassify` 클래스
- SBERT 임베딩 → Logistic Regression 기반 난이도 분류기
- 미션을 상/중/하 중 하나로 자동 태깅

---

### postprocess/emoji_gen.py

- `EmojiGen` 클래스
- 각 미션 문장에 랜덤 이모지 부착
- 난이도에 따라 이모지 세트 차등 적용

---

### postprocess/dbscan.py (내부)

- SBERT 임베딩 기반 DBSCAN 군집화
- 미션 간 유사도 계산 후 **중복 제거**

---

### LangChain + HuggingFace Pipeline

- 프롬프트 기반 LLM 생성 수행
- HyperCLOVA-X 또는 Polyglot 기반 사전 학습 모델 활용

---

## 3. 모듈 간 인터페이스 설계 (실행 흐름 및 데이터 포맷)

### 전체 흐름 요약

```
main.py 실행
    └▶ 그룹 설명 + 쿼리 → Prompt 구성
        └▶ ClovaInference(유사 예시 검색 + LLM 생성)
            └▶ CleanMission(부적절 필터링)
            └▶ DiffiClassify(난이도 분류)
            └▶ DBSCAN(중복 제거)
            └▶ EmojiGen(이모지 부착)
                ↓
            DB 저장
```

---

### 실행 입력 예시

```python
query_config = {
    "상": 0,
    "중": 5,
    "하": 5
}
group_id = 1
```

---

### 결과 저장 예시

```python
[
  {
    "group_id": 1,
    "week": 3,
    "content": "마니띠에게 프로그래밍 관련 이모지 보내기 💻🎯",
    "difficulty": "중"
  },
  ...
]
```

---

## 4. 모듈화로 기대되는 효과 및 장점 정리

### 유지보수 용이성
- 각 기능이 모듈로 분리되어 있어 특정 기능 수정 시 전체 영향 최소화
- 예: DiffiClassify만 교체해도 난이도 판단 개선 가능

### 재사용성 향상
- ClovaInference, CleanMission 등은 다른 생성 시스템에도 재활용 가능
- ChromaDB + SBERT 구조는 장소 추천, FAQ 응답 등 다용도 가능

### 🧪 테스트 및 디버깅 편의성
- 각 모듈 단위로 테스트 가능
- 필터링 실패/과적합 문제 발생 시 해당 모듈만 점검 가능

### 협업 효율성
- Prompt 구성 / 후처리 / DB 저장을 모듈로 분리하여 팀 내 병렬 개발 용이

---

## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시

### 그룹별 주차별 맞춤형 미션 자동화
- 매주 새로운 피드 및 설명 기반으로 맞춤 미션 생성 가능

### 쿼리 세트 변경 대응
- config.py에서 쿼리 키워드 집합만 수정하면 자동 반영

### 유저 피드백 기반 구조 확장
- 향후 미션 성공률/선호도 DB 저장 시, 각 모듈을 강화 또는 교체 가능

### 생성 품질 개선 실험 용이
- Prompt 조정 / SBERT 교체 / 이모지 세트 조정 등 실험별 분리 테스트 가능