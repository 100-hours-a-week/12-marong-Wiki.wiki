# RAG 적용 설계

익명 닉네임 생성 서비스에 Retrieval-Augmented Generation(RAG)을 도입했을 때의 설계안을 정리합니다.

---

## 1. 전체 데이터 흐름도

```
flowchart TD
  U[사용자 질의<br/>(MBTI + Hobby)] -->|1. 쿼리 임베딩 생성| QE[QueryEncoder]
  QE -->|2. 유사도 검색| RET[RetrievalChain<br/>(벡터 DB)]
  RET -->|3. 관련 문서 Top-K| CB[ContextBuilder]
  CB -->|4. 강화된 프롬프트 조합| LM[LLM 호출]
  LM -->|5. 모델 응답 생성| RESP[Response]
  RESP -->|6. 후처리 & 반환| UI[사용자에게 응답]
```
**QueryEncoder**
- 사용자 질의를 임베딩 모델로 384차원 벡터로 변환

**RetrievalChain**
- Chroma/FAISS에서 Top-K(예: k=5) 문서 검색

**ContextBuilder**
- 검색된 문서를 프롬프트 템플릿에 삽입

**LLM 호출**
- OpenAI GPT-3.5/4에 강화된 프롬프트 전송

**응답 후처리**
 불필요 토큰 제거, 포맷팅

## 2. 외부 지식 소스 및 선택 이유

| 소스 유형        | 예시                           | 역할 및 선택 이유                                          |
|-----------------|--------------------------------|-----------------------------------------------------------|
| 문서 데이터베이스 | PostgreSQL / MongoDB           | • 닉네임 사용 사례, MBTI별 히스토리 저장<br>• 메타데이터 관리를 위해 안정적인 RDB/NoSQL |
| 벡터 DB          | Chroma / FAISS                 | • 사전 계산된 문서 임베딩 저장<br>• 수백만 건 문서도 초저지연 유사도 검색 지원         |
| 외부 API         | Wikipedia API, 커스텀 REST API | • 희귀 취미·MBTI 문화 정보 보강<br>• 최신성·공신력 확보                                |

## 3. 검색 구현 & 모델 통합

### 3.1 임베딩 생성 및 인덱싱
```python
from sentence_transformers import SentenceTransformer
from langchain.vectorstores import Chroma

encoder = SentenceTransformer("all-MiniLM-L6-v2")
documents = load_documents_from_db()  # [{ "id":..., "text":... }, ...]
embeddings = [encoder.encode(doc["text"]) for doc in documents]

vectordb = Chroma.from_documents(
    documents=[doc["text"] for doc in documents],
    embeddings=embeddings,
    persist_directory="chroma_index/"
)
vectordb.persist()
```

### 3.2 검색 쿼리 예시
```python
query_embedding = encoder.encode(user_query)
results = vectordb.similarity_search_by_vector(
    query_embedding,
    k=5
)  # top-5 문서 반환

```

### 3.3 강화된 프롬프트 예시
```jinja
당신은 친절한 닉네임 생성기입니다.
아래 문서들을 참고하여, 사용자 MBTI와 취미에 맞는 닉네임 3개를 추천하세요.

{% for doc in docs %}
--- 문서 {{ loop.index }} ---
{{ doc.page_content }}
{% endfor %}

질문: {{ user_query }}

```

LLM 호출
```python
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

template = PromptTemplate(
    input_variables=["docs","user_query"],
    template=above_template
)
rag_chain = LLMChain(llm=OpenAI(temperature=0.7), prompt=template)
response = rag_chain.run({"docs": results, "user_query": user_query})
```

## 4. RAG 적용 전후 예상 효과 & 검증 계획

| 구분   | 적용 전                   | 적용 후 예상                  | 검증 방법                          |
|--------|---------------------------|-------------------------------|------------------------------------|
| 정확도 | ~88% (모델 단독)          | ~95% (문서 기반 보강)         | 정답률 측정(A/B 테스트)           |
| 다양성 | 1단계 호출 결과 편중      | 다양한 사례 기반 후보 생성    | 닉네임 유니크도·사용자 만족도 설문 |
| 최신성 | 파인튜닝 시점 고정 정보   | 외부 API·DB 실시간 반영       | 신선도 지표(콘텐츠 날짜) 모니터링 |

## 5. RAG 미적용 시 근거 & 대안

### 근거
- 닉네임 생성자가 사전에 정의된 패턴 기반 규칙으로도 90% 이상 품질 확보  
- 서비스 초기에는 단일 모델 호출만으로 개발·운영 복잡도 최소화  

### 추가 데이터 최신성 확보
- **분기별 소규모 파인튜닝**: 신규 닉네임·히스토리 반영  
- **사용자 로그 기반 피드백 루프**: 자주 사용된 닉네임 상시 학습 데이터로 수집  

## 6. 서비스 목표 부합성

- **정확도 향상**: RAG로 관련 사례·히스토리 명시적 제공 → 답변 신뢰도 강화  
- **최신 정보 반영**: 벡터 DB 인덱스·외부 API 연동으로 즉시 최신 문서 활용  
- **확장성·유연성**: 문서 소스 교체·추가, 벡터 DB 스케일 아웃 용이 → 서비스 성장 대비  

