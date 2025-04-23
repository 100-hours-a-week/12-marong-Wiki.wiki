## 전체 데이터 흐름도

```
A[사용자 요청 (FastAPI)] --> B[MBTI 키워드 분석]
B --> C[임베딩 생성 (SBERT)]
C --> D[ChromaDB에서 유사도 검색]
D --> E[관련 텍스트 chunk 반환]
E --> F[LLM 입력 프롬프트 생성]
F --> G[최종 응답 생성 (LLM)]
G --> H[사용자에게 응답 반환]
```

## 외부 지식 소스 설명

| 데이터 소스 | 설명 | 선택 이유 |
|-------------|------|-----------|
| **벡터 DB (ChromaDB)** | 리뷰, 메뉴, 분위기 태그 등의 벡터 임베딩 저장소 | 성향-유사도 기반 장소 검색 |
| **크롤링 리뷰 DB** | 장소 주소, 위치, 평점 등의 메타정보 및 리뷰 텍스트 | 거리/위치 기반 추천 필터링, 최신 사용자 경험 반영 |

## 검색 및 통합 구현

- **임베딩 모델**: 'snunlp/KR-SBERT-V40K-klueNLI-augSTS'
- **인덱싱 방식**: FAISS (`IndexFlatIP`, `IndexIVF`)
- **검색 쿼리 예시**:

```python
self.keywords = ExtractMBTIKeywords().extract(mbti_vector)
keyword_vectors = [self.embedding_model.encode(k, convert_to_tensor=True) for k in self.keywords]
```

- **LLM 통합 프롬프트 예시(MCP 도입 가정)**:

```
prompt = """
You are a place recommendation assistant.
You must strictly follow the format below:

Question: (the user's request)  
Thought: (step-by-step thinking)  
Action: call_recommend_place  
Action Input: JSON string  
Observation: (result from the tool)  
Final Answer: (the summarized recommendation)

Begin!

Question: 판교역 근처 한식집 추천해줘.
Action: call_recommend_place
Action Input: "{\"user_id\": \"kimss\", \"mbti_vector\": [0.5, 0.5, 0.5, 0.5], \"category\": \"한식\", \"latitude\": 37.4011, \"longitude\": 127.1062}"
"""
```

## 적용 전후 기대 효과 및 검증 계획

| 항목 | 기존 방식 | RAG 도입 후 |
|------|-----------|--------------|
| 리뷰 반영 | Rule 기반 추천 | 동적 텍스트 유사도 기반 추천|
| 정보 최신성 | 제한적 | 웹 크롤링 기반 최신 정보 수집|
| 정확도 및 다양성 | 중간(문맥 기반 추천 가능) | 높음 (문맥 기반, 장소 정보 기반 추천 가능) |

**검증 방법**:
- 추천 클릭률 및 만족도 비교 (예시: Top K Precision, Top K recall, AP(Average Precision))
- 사용자 A/B 테스트

## RAG 미적용 선택 시 보완 전략

- 기존 구조:
  - MBTI 벡터 → Vibe 벡터 예측 → 유사도 기반 장소 필터링
- 보완 방안:
  - 주 1회 자동 크롤링 및 벡터 재인덱싱
  - GPT 기반 리뷰 요약 자동화로 대응
  - 모델 파인튜닝 없이도 안정적 추천 가능

## 선택한 방안의 적합성

- 마니또 서비스는 **개인 성향과 실시간 장소 데이터**의 결합이 핵심
- RAG는 리뷰/메뉴/분위기 등 **텍스트 기반 요소를 실시간으로 반영**할 수 있어 적합
- 향후 메뉴 벡터, 혼잡도, 날씨까지 **다양한 정보 확장** 시에도 유연하게 적용 가능함
- 성능 향상뿐 아니라 **추천의 신뢰도와 유저 경험 향상**에 직결