## 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램 작성
### 장소 추천 서비스 아키텍처 다이어그램 (MVP Model)
<img width="1000" alt="스크린샷 2025-04-21 오후 2 25 26" src="https://github.com/user-attachments/assets/31b9af90-5148-417e-9fd5-a8ad233e12c2" />

### Advanced Model(다음 릴리스에 반영할 예정인 모델)
<img width="1000" alt="스크린샷 2025-04-21 오후 7 46 10" src="https://github.com/user-attachments/assets/8a54348f-d4c6-4ef7-a203-a9657fdaf010" />

## 2. 각 모듈의 책임(domain) 및 기능 설명

### location.py (MVP: 장소 추천 메인 API)
---
FastAPI 기반으로 구성된 이 모듈은 사용자 성향과 위치 정보를 기반으로  
맞춤형 장소를 추천하는 주요 API를 제공한다.  
단독 사용뿐만 아니라 **MCP 기반 LangChain 에이전트 시스템**과도 연동 가능하게 구현되어 있다.

#### 1. 입력 방식 (POST)

**엔드포인트:** `/recommend/place`  
**요청 방식:** `POST`

#### 입력 파라미터

| 파라미터명 | 타입 | 설명 |
|------------|------|------|
| `user_id` | `str` | 사용자 식별자 |
| `mbti_vector` | `List[float]` | 4차원 MBTI 성향 벡터 |
| `category` | `str` | 장소 카테고리 (예: 한식, 카페 등) |
| `latitude` | `float` | 현재 위도 |
| `longitude` | `float` | 현재 경도 |
| `max_distance` | `int` | 검색 반경 (기본값: 1000m)

---

#### 2. 내부 모듈 및 모델 구성

이 API는 다음과 같은 모듈 및 모델 로직을 활용한다:

- **`RecommendPlace`**  
  최종 추천 결과를 반환하는 메인 클래스

- **`ExtractMBTIKeywords`**  
  사용자 MBTI 벡터 → 자연어 키워드 생성

- **`GetReviewEmbedding`**  
  장소 리뷰 텍스트 → 감성 임베딩 벡터화 (SBERT)

- **`ComputeSimilarityScore`**  
  사용자 성향 임베딩 vs 장소 감성 임베딩 → 유사도 계산

- **`Haversine`**  
  위도/경도 기반 거리 계산

- **`MBTIProjector`**  
  4D MBTI 벡터를 SBERT 문장 임베딩 공간으로 투영하는 PyTorch 모델

---

#### 3. 결과 반환

**응답 형식: JSON**

```json
{
  "user_id": "kimss",
  "message": "recommend_success",
  "data": [
    {
      "name": "원조부안집",
      "address": "경기도 성남시 분당구 삼평동",
      "rating": 4.3,
      "distance": 123.1
    },
    ...
  ]
}
```

#### 4. MCP 기반 LangChain 연동 지원

`location.py`는 단순 REST API로 사용할 수 있을 뿐만 아니라,  
**LangChain Agent가 사용하는 MCP (Model Context Protocol)** 형식으로도 연동 가능<br>
이를 통해 사용자 자연어 입력을 바탕으로 LangChain이 추천 Tool을 호출하고,  
해당 결과를 기반으로 최종 응답을 생성할 수 있음

---

#### 연동 예시 흐름

1. **사용자 자연어 입력**
   ```
   MBTI가 0.4,0.6,0.3,0.7이고 판교역 근처 한식집 추천해줘
   ```

2. **LangChain Agent가 프롬프트 해석 → Tool 선택**
   ```
   Action: call_recommend_place
   ```

3. **Action Input (JSON)**
   ```json
   {
     "user_id": "kimss",
     "mbti_vector": [0.4, 0.6, 0.3, 0.7],
     "category": "한식",
     "latitude": 37.4011,
     "longitude": 127.1062
   }
   ```

4. **Agent가 MCP Tool 서버의 `/recommend/place` 호출**
   - FastAPI 기반 서버에서 이 요청을 받아 실제 추천 로직 수행

5. **결과 응답 (추천 결과 → Agent)**
   - Agent가 추천 결과를 Observation으로 받고, 자연어로 정리
   - 최종 사용자에게 대화형 추천 응답 출력

---
#### FastAPI vs dolphin-mcp (요약)

`dolphin-mcp`는 MCP 표준 구조를 쉽게 구현할 수 있게 도와주는 프레임워크지만,  
내부적으로는 FastAPI를 기반으로 동작하며, 기능 확장성과 속도 측면에서는  
FastAPI 단독 구현이 더 유연함

**FastAPI의 장점 (간략 요약):**
- 불필요한 MCP 포맷 파싱 없이 직접 API 호출로 속도 최적화
- 인증, 캐시, DB 연동 등 다양한 비즈니스 로직과 자연스럽게 통합 가능
- 구조와 라우팅 설계를 자유롭게 제어 가능
- LangChain 없이도 단독으로 운영 가능
---

#### Ollama 직접 호출 예시 (장소 추천 API)

#### FastAPI MCP Tool 내부에서 LangChain Agent 없이도 Ollama 로컬 모델을 직접 사용할 수 있음

예시 구조:
```python
from langchain_community.chat_models import ChatOllama

llm = ChatOllama(model="llama3", temperature=0.7)

response = llm.invoke("MBTI가 0.5,0.5,0.5,0.5인 사람에게 판교역 근처 한식집을 추천해줘")
print(response)
```

#### 테스트 실행 결과
<img width="600" alt="스크린샷 2025-04-20 오후 1 12 26" src="https://github.com/user-attachments/assets/31001a8d-a0e1-4c50-a318-3391128e4912" />
---

#### MCP 구조의 장점

- 다양한 LLM Agent (LangChain, Firebase Genkit 등)과 연동 가능
- 자연어 명령으로 Tool 선택 및 호출 가능
- Tool만 정의하면 대화형 에이전트가 유연하게 추천 기능을 사용할 수 있음
- LoRA 방식의 Fine-Tuning을 통한 Marong 서비스 맞춤의 다중 서비스 제공 All-in-one LLM으로 확장할 수 있음

> 이 MCP 연동 구조는 향후 추천 서비스 고도화 및 다중 도구 기반 에이전트 설계에 기반이 될 수 있으며,  
> FastAPI MCP 서버는 LangChain 에이전트의 Tool 호출을 빠르고 가볍게 처리하는 역할을 함
---
#### MVP 단계에서 장소 추천 서비스 MCP 구조화의 필요성 검토: 불필요한 것으로 판단됨

#### 1. 단일 기능 중심의 구조

- 장소 추천 기능 하나만을 수행하므로, LangChain Agent가 여러 Tool 중 선택할 필요가 없음
- LLM이 Tool을 골라주는 역할 자체가 필요하지 않음

> MCP는 "Tool 선택이 필요한 멀티툴 에이전트" 환경에 적합하지만,  
> 현재 장소 추천 서비스는 **단일 기능**에 특화되어 있어 **과도한 구조**가 될 수 있음

#### 2. FastAPI 기반 REST 구조만으로 충분

- `/recommend/place` API는 RESTful 설계로 직관적이고,
- 외부에서 직접 JSON 요청을 보내도 깔끔하게 작동
- 내부에서 직접 함수 호출도 가능하여 **빠르고 관리가 쉬움**

#### 3. LLM 없이도 기능 처리에 문제가 없음

- 추천은 단순히 입력값(MBTI, 위치, 카테고리)을 기반으로 계산되며,
- LangChain Agent나 LLM의 프롬프트 해석이 없어도 충분히 실행 가능
- 오히려 MCP 구조를 통해 추천이 진행되는 경우 LLM 추론 시간이 불필요하게 추가됨
---
### RecommendPlace.py (MVP: 장소 추천 모듈)

1. Google Maps API Key를 `.env`에서 로드
2. 내부 변수:
   - `model`, `embedding_model`, `mbti_vector`, `query`, `latitude`, `longitude`, `max_distance`, `cutoff_days`

3. 모듈 활용:
   - `ExtractMBTIKeywords`: 사용자 MBTI 벡터 → 문장 생성
   - `GetReviewEmbedding`: 장소 리뷰 → 벡터 변환
   - `ComputeSimilarityScore`: 리뷰 벡터 vs 사용자 문장 벡터 → 유사도 계산
   - `Haversine`: 거리 계산
4. 추천 점수로 장소들을 정렬하여 `recommendations_sorted` 반환
---
### ExtractMBTIKeywords.py (MVP: MBTI 벡터 → 자연어 변환)
1. 4차원 MBTI 벡터를 분석하여 각 차원(E/I, S/N, T/F, J/P)에 대한 대표 성향 결정
2. 각 차원에 대응되는 문장 생성
3. 결과 예시: '매우 외향적이고 활발한, 다소 감각적이고 경험을 중시하는, 매우 논리적이고 사고를 중시하는, 계획적이고 절차를 중시하는/즉흥적이고 유연한 균형'
---
### GetReviewEmbedding.py (MVP: 리뷰 임베딩 생성)
1. 장소의 리뷰 리스트를 받아 `SentenceTransformer` 모델을 사용해 벡터화
2. 리뷰 벡터들을 평균내어 대표 벡터 생성
3. 예외 상황에서 0벡터 대신 평균 사용 등 방어 로직 포함
---
### ComputeSimilarityScore.py (MVP: 유사도 계산)

1. 사용자 성향 벡터와 장소 리뷰 벡터 간 `cosine_similarity` 계산
2. 여러 리뷰 벡터일 경우 평균 유사도 산출
3. 장소 추천 점수로 사용됨
---
### Haversine.py (MVP: 거리 계산)

1. 위도, 경도를 라디안으로 변환
2. Haversine 공식을 사용하여 사용자와 장소 간 거리 계산 (단위: 미터)
3. `max_distance` 필터링에 활용됨

---
### mbti_projector.py (MVP: MBTI 벡터 → 문장 임베딩 공간 변환)

1. 사용자 MBTI 4차원 벡터를 입력으로 받아 768차원 문장 임베딩 벡터로 투영
2. MLP 기반 모델 구조:
- `Linear → ReLU → Dropout → Linear → ReLU → Dropout → Linear`
3. PyTorch 기반 모델이며, `.pt` 파일로부터 가중치 로딩
---

## 3. 모듈 간 인터페이스 설계 (API 명세, 데이터 포맷, 통신 방식 등)
### 전체 흐름 요약
```
사용자 요청 → FastAPI (/recommend/place)
    └▶ ExtractMBTIKeywords(MBTI → 키워드)
        └▶ MBTIProjector(MBTI → 768차원 벡터)
    └▶ 장소 검색 (Google Maps API)
        └▶ 각 장소 리뷰 추출
            └▶ GetReviewEmbedding(리뷰 리스트 → 평균 벡터)
                └▶ ComputeSimilarityScore(유사도 계산)
                    └▶ Haversine(거리 계산)
결과 리스트 → JSON 응답 반환

```



### API 명세 (FastAPI 기준)

| Method | Endpoint            | Description           |
|--------|---------------------|-----------------------|
| POST   | `/recommend/place`  | 사용자에게 장소 추천 |

###  예시 JSON (POST /recommend/place)
```json
{
"user_id": "KIMSS",
"mbti_vector": [0.5, 0.5, 0.5, 0.5],
"category": "한식",
"latitude": 37.401115170038,
"longitude": 127.10625450375,
"max_distance": 1000
}
```
### 테스트 실행 결과
<img width="1000" alt="스크린샷 2025-04-19 오전 11 35 26" src="https://github.com/user-attachments/assets/15bf4301-cac2-48a8-890c-9ed2a78699fe" />

## 4. 모듈화로 기대되는 효과 및 장점 정리
### 유지보수 용이성
- 각 기능이 독립적인 모듈로 구현되어 있어, 특정 기능 수정 시 전체 서비스에 영향이 적음
- 예: GetReviewEmbedding만 다른 임베딩 모델로 교체 가능

### 재사용성 향상
- 동일한 모듈을 다른 프로젝트나 API에서도 재사용 가능
- 예: MBTIProjector는 다른 추천 시스템에서도 사용 가능

### 테스트 및 디버깅 편의성
- 각 모듈 단위로 유닛 테스트 가능
- 오류 발생 시 해당 모듈에서 빠르게 문제 파악 가능

### 협업 효율성
- 여러 개발자가 모듈 단위로 역할 분담하여 병렬 개발 가능

## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시
### 사용자가 다양한 장소 카테고리를 요청하는 경우
- 사용자의 MBTI 성향과 장소의 리뷰 감성 유사도를 비교하여 개인 맞춤형 추천이 가능
- 모듈화 구조 덕분에 카테고리별 세부 로직만 변경하면 범용 확장 가능

### 리뷰 데이터 추가/변경 대응
- 리뷰 처리(GetReviewEmbedding, ComputeSimilarityScore)가 분리되어 있어, 리뷰 데이터의 변화나 추가 필터링이 필요한 경우에도 유연하게 대응 가능

### 다른 입력 벡터 시스템과의 호환성
- MBTI 외에 Big Five, 사용자 클러스터링 벡터 등으로 확장 가능
- MBTIProjector 모듈만 교체하거나 병렬 사용 가능

### 실시간 처리 및 응답
- FastAPI 기반의 경량 REST 서버 구조로 실시간 응답이 가능하며, 병렬 처리 성능이 뛰어남
- 장소 탐색 시 Google Maps API + 거리 계산(Haversine)으로 필터링 정확도 향상