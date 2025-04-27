## 1. 서비스 아키텍처 다이어그램
![아키텍처-페이지-4 drawio (2)](https://github.com/user-attachments/assets/b300e3a1-8ac4-4512-9473-bcc15ffeb1cb)



## 2. 각 모듈의 책임(domain) 및 기능 설명
| 모듈 | 역할 | 핵심 기능 |
|------|-----------|-----------|
| BE | 사용자 서비스 통신 | 유저 ID, MBTI 점수, 취미, 피드 등 기본 데이터 전달 |
| FastAPI Gateway | API Gateway | MCP 결과를 반환 |
| MCP Server | 데이터 분기 및 전달 | user_feed를 RAG 모듈에 넘기고, 결과를 받아 전환 |
| Embedding | user_feed 임베딩 처리 | sentence-Transformer 모델을 사용해 user_feed를 벡터화 |
| Retriever | 유사 문장 검색 | Chroma Vector DB에서 user_feed 벡터와 cosine similarity top-k 검색 |
| PromptTemplate | LLM 입력 포맷 생성 | 검색된 문장/MBTI 결과를 조합하여 LLM 입력용 프롬프트 생성 |
| LLM Model | MBTI 점수 예측 | Prompt를 기반으로 MBTI 점수 변화량 예측 |
| Score Parser | 결과 파싱 및 변환 | LLM 출력 텍스트를 파싱하여 MBTI 점수로 변환 |
| Chroma Vector DB | 임베딩 저장소 | Korean-MBTI-Dataset 기반 답변 임베딩 및 검색 대상 벡터 저장 |
| DB | 최종 저장소 | 업데이트된 유저 MBTI 점수 저장 |


## 3. 모듈 간 인터페이스 설계 (API 명세, 데이터 포맷, 통신 방식 등)

### API 명세
> [POST] `/mbti/update`
#### Request Body:
```
{
  "user_id": "string",
  "user_feed": "string",
  "mbti_score": {
    "E": 40, "S": 60, "T": 55, "J": 70
  },
  "hobby": ["음악", "영화"]
}
```

#### Response Body:
```
{
  "updated_mbti": {
    "E": 60, "S": 55, "T": 55, "J": 65
  }
}
```

### 모듈 간 통신 포맷
| A -> B | 데이터 형식 | 내용 |
|------|-----------|-----------|
| BE -> FastAPI | JSON | user_id, mbti_score, hobby, user_feed 전달 |
| FastAPI -> MCP Server | JSON | tool 선택 |
| MCP Server -> Embedding | String | user_feed, hobby 텍스트 전달 |
| Embedding -> Retriever | numpy array | 임베딩된 벡터 전달 |
| Chroma Vector DB -> Retriever | numpy array | 임베딩된 벡터 전달 |
| Retriever -> PromptTemplate | JSON | 검색된 문장 및 MBTI 레이블 전달 |
| PromptTemplate -> LLM Model | String | LLM 입력용 프롬프트 전달 |
| LLM Model -> Score Parser | String | LLM 출력 결과 전달 |
| Score Parser -> DB | JSON | 최종 MBTI 점수 업데이트 |

## 4. 모듈화로 기대되는 효과 및 장점 정리
| 구분 | 기대 효과 |
|------|-----------|
| 재사용성 | 각 모듈을 독립적으로 재사용 가능 |
| 개인화 정확도 향상 | 프롬프트 구성으로 LLM 맞춤 응답 가능 |
| 유지보수성 용이 | 모듈 단위 디버깅 및 테스트 용이 |



## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시
| 시나리오 | 적합한 이유 |
|------|-----------|
| 실시간 성향 분석 | 사용자 피드 입력 후 빠르게 점수 추론 가능(End-to-End flow 구성) |
| 축별 성향 판단 | LLM 프롬프트 구조를 통해 E/I, S/N 등 축별 추론 가능 |
| MBTI 점수 업데이트 관리 | Score Parser 결과 기반 DB에 정량적 기록 가능 (변동 이력 추적) |
| 사용자별 성향 트래킹 | 우저 ID 기반으로 결과 누적 가능 |
