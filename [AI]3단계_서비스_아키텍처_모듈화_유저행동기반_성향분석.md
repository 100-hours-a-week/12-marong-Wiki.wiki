## 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램 작성
> 임베딩: sentence-transformers-MiniLM  
> 벡터DB: Chroma  
> 추론 모델: mvp: gemini api / 이후: gemma2-4b 


## 2. 각 모듈의 책임(domain) 및 기능 설명
| 모듈 | 책임/역할 | 핵심 기능 |
|------|-----------|-----------|
| **BE** | 사용자 피드 수집 | 유저가 작성한 게시글 수집 (user_id, content) |
| **FastAPI Gateway** | 요청 수신 및 전처리 | 피드 전달, 결과 응답 전달 |
| **Feed Loader** | 피드 로딩 | 전달받은 content를 내부 처리용으로 로딩 |
| **Feed Embedding Generator** | 문장 임베딩 생성 | MiniLM 기반 sentence embedding 생성 |
| **Answer Embedding Generator** | 정답 후보 벡터 생성 | Korean-MBTI-Dataset의 answer를 벡터화 |
| **Chroma Search Engine** | 유사도 검색 | feed_embedding vs answer_embedding Top-k 검색 |
| **Prompt Generator** | 추론용 프롬프트 생성 | LLM에 전달할 축별 프롬프트 생성 |
| **LLM** | 성향 추론 | 축(EI, SN, TF, JP)별 프롬프트 반복 호출로 점수 추론 |
| **Score Adjuster** | 기존 점수와 비교해 가중치 반영 | 업데이트 정책에 따라 점수 조정 |
| **AI DB** | 사용자 MBTI/취미 저장 | 최종 성향 결과 저장 및 관리 |



## 3. 모듈 간 인터페이스 설계 (API 명세, 데이터 포맷, 통신 방식 등)
| 송신자 → 수신자 | 방식 | 데이터 포맷 | 설명 |
|----------------|------|--------------|------|
| BE → Gateway | HTTP POST | JSON | user_id, content 포함 피드 전송 |
| Gateway → Embedding Generator | internal call | string | 텍스트 임베딩 수행 |
| Feed Embedding → Chroma Search | internal vector call | numpy array | 벡터 유사도 검색 |
| Chroma DB → prompt generator | internal | id, content, a_mbti | 검색 결과 기반으로 프롬프트 구성 |
| Prompt → LLM | 내부 API 호출 or 직접 | string | 축별 프롬프트 반복 요청 |
| LLM → Score Adjuster | dict | 축별 점수 | 예: `{"E": 45, "S": 50, ...}` |
| Score Adjuster → AI DB | DB INSERT/UPDATE | JSON | 업데이트된 MBTI, 취미 저장 |


## 4. 모듈화로 기대되는 효과 및 장점 정리
| 구분 | 기대 효과 |
|------|-----------|
| **유지보수성 향상** | 각 기능이 독립된 모듈로 구성되어 변경 영향 최소화 |
| **확장성 증가** | 임베딩 모델, 검색 방식, 프롬프트 템플릿 등 교체 용이 |
| **성능 최적화 가능** | 병렬처리(임베딩 + 검색 + 추론) 및 캐싱 구조로 개선 가능 |
| **역할 분리 명확화** | BE/AI 서버 간 책임 분리로 팀 간 협업 용이 |
| **데이터 재사용 용이** | feed embedding, answer embedding 재사용하여 효율 향상 |


## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시
| 항목 | 설명 |
|------|------|
| **사용자 피드 기반의 실시간 분석** | 사용자의 텍스트 기반 피드(content)가 반복적으로 들어오고, 이 피드를 분석해서 성향을 갱신해야 함 |
| **4가지 MBTI 축 점수 기반 가중치 업데이트** | 단순 분류가 아니라, 기존 점수와 비교해 점진적 조정이 필요한 구조 |
| **검색 + 생성(RAG) 조합 구조에 최적화** | 피드 → 유사 문장 검색 → LLM 생성 → 점수로 변환하는 RAG 기반 흐름에 맞춰 설계 |