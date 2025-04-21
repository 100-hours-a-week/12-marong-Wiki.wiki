## 1. 서비스 아키텍처 다이어그램
![아키텍처-페이지-3 drawio](https://github.com/user-attachments/assets/c4e4c995-a780-454d-ba00-f96f852cf559)


## 2. 각 모듈의 책임(domain) 및 기능 설명
| 모듈 | 역할 | 핵심 기능 |
|------|-----------|-----------|
| BE | 사용자 서비스 통신 | 프론트엔드와 API 통신, 피드 입력 요청 처리 |
| FastAPI Gateway | 요청 수신 | 요청을 Feed Loader로 전달 |
| Feed Loader | 입력 처리 | 불용어(stopwords)만 제거 후 그대로 사용 |
| Embedding Generator | 입력 처리 | user feed 벡터화, MiniLM 모델 사용 |
| Retriever | 유사 문장 검색 | Chroma 사용하여 유사 피드 검색, MCP 기준 필터링 |
| PromptTemplate | 프롬프트 구성 | 검색된 문장과 사용자 피드(원문)을 결합, MBTI 성향 업데이트를 위한 입력 구성 |
| MBTI Score Loader | 기존 점수 불러오기 | MCP에서 사용자 MBTI 점수를 불러와 LLM 프롬프트에 포함 |
| LLM Chain | 추론 수행 | LangChain 기반 LLM 실행, 프롬프트를 기반으로 MBTI 성향 예측 |
| Score Parser | 응답 결과 해석 | LLM 응답으로부터 MBTI 점수 추출 |
| AI DB | 결과 저장 | 추론 결과를 저장, MCP 갱신에 사용됨 |
| MCP | 데이터 관리 | MBTI 점수, 취미, 히스토리 저장/조회, Retriever 필터 조건 제공, Score Loader의 기준 데이터 제공, Retriever 필터 조건 제공 |


`/ai/user/initialize`

## 3. 모듈 간 인터페이스 설계 (API 명세, 데이터 포맷, 통신 방식 등)

### API 명세
| API | Method |  설명 |
|----------------|------|--------------|
| `/api/feed` | POST | 사용자 피드 입력(user_id, feed_text) | 
| `/mcp/get` | POST | 유저 MBTI 점수 및 취미 조회 | 
| `/mcp/update` | POST | 새로운 MBTI 점수 반영 | 
| `/embedding/generate` | POST | 문장 + 유저 정보 -> 임베딩 요청 | 
| `/chroma/query` | POST | Chroma에서 조건 기반 유사 피드 검색 | 
| `/llm/generate` | POST | 구성된 프롬프트 기반 응답 생성 | 
| `/score/parse` | POST | 응답 결과에서 MBTI 점수 추출 | 

### 데이터 포맷 예시
> `/api/feed` 입력
```
{
  "user_id": "user123",
  "feed_text": "요즘 혼자 있는 게 제일 좋아요."
}
```

> `mcp/get` 응답
```

{
  "mbti_score": {
    "ei_score": 35, "sn_score": 50, "tf_score": 65, "jp_score": 60
  },
  "hobby": "혼자 카페가기, 독서"
}
```

> `score/parse` 출력
```
{
  "mbti_update": {
    "ei_score": 25
  }
}
```

## 4. 모듈화로 기대되는 효과 및 장점 정리
| 구분 | 기대 효과 |
|------|-----------|
| 재사용성 | 각 모듈을 독립적으로 재사용 가능 |
| 개인화 정확도 향상 | MCP 기반 검색 + 프롬프트 구성으로 LLM 맞춤 응답 가능 |
| 유지보수성 용이 | 모듈 단위 디버깅 및 테스트 용이 |


## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시

#### 예시1: 일반 사용자 피드 분석
1. 사용자가 `마니또와 함께 벚꽃을 보러 가서 좋았어요ㅎㅎ` 입력
2. Feed Loader 는 불용어 제거 후 "마니또와 함께 벚꽃을 보러 가서 좋았어요" 로 전달
3. MCP에서 기존 성향 E=40 -> 외향성 기반 문장만 검색
4. PromptTemplate: 유사 피드+ 현재 피드 조합
5. LLMChain -> 추론 결과 E=40
6. Score Parser -> AI DB + MCP 반영

#### 예시2: 피드에 불용어만 있는 경우
1. 사용자가 `ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ` 입력
2. LLM 호출 생략
3. 기존 MBTI 점수 그대로 DB 저장