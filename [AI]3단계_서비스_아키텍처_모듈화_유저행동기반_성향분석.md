## 1. 서비스 아키텍처 다이어그램
![아키텍처-페이지-4 drawio (1)](https://github.com/user-attachments/assets/71f56ff3-3c28-4c34-99d7-7ac07c1cf22f)



## 2. 각 모듈의 책임(domain) 및 기능 설명
| 모듈 | 역할 | 핵심 기능 |
|------|-----------|-----------|
| BE | 사용자 서비스 통신 | 프론트엔드와 API 통신, 피드 입력 요청 처리 |
| FastAPI Gateway | 요청 수신 | 요청을 Feed Loader로 전달 |
| Embedding Module | 문장 임베딩 생성 | MiniLM을 통해 user feed 및 데이터셋 문장을 벡터화 |
| Vector DB(Chroma) | 사전 벡터 저장소 | Korean-MBTI-Dataset을 벡터로 저장, 유저 정보도 메타데이터로 함께 저장 |
| Retriever | 유사 문장 검색 | 유저 피드 임베딩 → 벡터 DB → Top-k 검색 결과 반환 |
| MBTI matching | 검색 결과 정리 | Top-k 문장에 대응되는 mbti 매핑하여 `(문장, mbti)` 생성 |
| PromptTemplate | LLM 입력 구성 | 유사 피드 + 유사 문장 + 기존 점수 기반 프롬프트 구성 |
| MBTI Score Loader | 기존 점수 불러오기 | MCP에서 사용자 MBTI 점수를 불러와 LLM 프롬프트에 포함 |
| LLM Chain | 점수 추론 | 프롬프트 기반으로 MBTI 점수 및 변화 추론 |
| Score Parser | 추론 결과 파싱 | LLM 응답으로부터 MBTI 점수 추출 |
| MCP/DB | 결과 저장 및 유저데이터 저장 | 파싱된 결과를 저장하고, 업데이트된 점수를 유지 |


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
| BE -> FastAPI | JSON | user_id, mbti_score, hobby, user_feed |
| FastAPI -> Embedding | 문자열 | 전처리된 피드 |
| Embedding -> Retriever | numpy array | 쿼리 벡터 |
| Retriever -> Matching | list(str) | Top-k 문장 (ID 기반) |
| Matching -> PromptTemplate | list(tuple) | (문장, mbti) |
| PromptTemplate -> LLM | str | 완성된 프롬프트 |
| LLM -> Score Parser | str | 자연어 응답 |
| Score Parser -> MCP | dict | {"e": 70, ...} |

## 4. 모듈화로 기대되는 효과 및 장점 정리
| 구분 | 기대 효과 |
|------|-----------|
| 재사용성 | 각 모듈을 독립적으로 재사용 가능 |
| 개인화 정확도 향상 | MCP 기반 검색 + 프롬프트 구성으로 LLM 맞춤 응답 가능 |
| 유지보수성 용이 | 모듈 단위 디버깅 및 테스트 용이 |



## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시
| 시나리오 | 적합한 이유 |
|------|-----------|
| 실시간 성향 분석 | 사용자 피드 입력 후 빠르게 점수 추론 가능(End-to-End flow 구성) |
| 축별 성향 판단 | LLM 프롬프트 구조를 통해 E/I, S/N 등 축별 추론 가능 |
| MBTI 점수 업데이트 관리 | Score Parser 결과 기반 MCP에 정량적 기록 가능 (변동 이력 추적) |
| 사용자별 성향 트래킹 | 우저 ID 기반으로 결과 누적 가능 |
