# 3단계_서비스_아키텍처_모듈화_성향기반_익명닉네임_생성

## ✅ 전체 시스템 아키텍처

![스크린샷 2025-04-21 134322](https://github.com/user-attachments/assets/235bc1b1-4fa2-4347-a693-f2b5c5a558df)


---

## 2. 각 모듈의 책임(Domain) 및 기능 설명

| 모듈명 | 주요 역할 및 책임 |
|--------|------------------|
| **Frontend (Web/App)** | 사용자가 MBTI 및 취미를 입력할 수 있는 인터페이스 제공 |
| **Backend Server (FastAPI)** | 입력 검증, 라우팅, API 호출 제어, 응답 처리 |
| **API Gateway** | 인증, 요청 분산, 내부 모듈과의 보안 연결 |
| **Input Parsing** | 사용자의 입력(MBTI, 취미 등)을 구조화하여 프롬프트 구성에 맞게 정리 |
| **LangChain** | 프롬프트 템플릿 구성, LLM 호출 흐름 제어, RAG/MCP 연결 |
| **MCP (Model Control Pipeline)** | 요청 특성에 따라 최적의 모델 자동 선택 (예: LLaMA 2 3B, Gemma 2B 등) |
| **RAG (Retrieval-Augmented Generation)** | 유사 사용자 또는 닉네임 데이터를 벡터 검색해 생성 품질 보조 |
| **LLM Invocation** | 실제 대형 언어 모델 호출로 익명 닉네임 생성 수행 |
| **Filtering / Deduplication** | 욕설 필터링, 중복 제거, 길이 제한 등 후처리 |
| **Dataset (Log DB)** | 사용자의 입력 및 결과 기록, 성향 학습용 로그 저장 |
| **Semantic Similarity** | 사용자 문장을 기반으로 의미적 유사도로 MBTI 자동 추론 수행 |
| **Processing** | 추론된 MBTI를 LLM 입력용 포맷(ChatML 등)으로 정제 |

---

## 3. 모듈 간 인터페이스 설계

| 출발 → 도착 | 방식 | 포맷 | 설명 |
|-------------|------|------|------|
| Frontend → Backend | REST | JSON | 사용자 입력 전달 |
| Backend → Gateway | 내부 REST | JSON | 보안 인증 후 라우팅 |
| Gateway → Input Parser | 내부 호출 | Dict | 구조화된 입력 가공 |
| Parser → LangChain | Chain API | PromptTemplate | 템플릿 기반 LLM 호출 구성 |
| LangChain ↔ MCP | 설정 객체 | Dict | 모델 선택 및 파라미터 전달 |
| LangChain ↔ RAG | 벡터 검색 | 문장 리스트 | 유사 닉네임 데이터 제공 |
| LangChain → LLM | Prompt 호출 | 텍스트 | 닉네임 생성 요청 |
| LLM → Filter | 문자열 리스트 | 문자열 배열 | 결과 정제 |
| Filter → LangChain | 상태 코드 | Bool | 재생성 여부 전달 |
| Backend → Dataset | 로그 저장 | JSON | 전체 요청/응답 기록 |
| Dataset → Semantic Similarity | 검색 + 비교 | 벡터 | 입력 문장 기반 MBTI 예측 |
| Semantic Similarity → Processing | 내부 호출 | ChatML 포맷 | 추론 결과 정제 |

---

## 4. 모듈화로 기대되는 효과

| 항목 | 효과 |
|------|------|
| 🔧 유지보수성 | 각 기능이 독립되어 수정 및 테스트가 용이함 |
| 🧪 실험 유연성 | 모델, 프롬프트, 필터링 등 개별 실험 가능 |
| 🔁 재사용성 | LangChain, MCP, Filtering 모듈은 다른 AI 프로젝트에서도 사용 가능 |
| 📈 확장성 | 추후 감정 기반 추천, 스타일 필터 기능 추가 용이 |
| 🔐 보안성 | Gateway 중심 구조로 인증/트래픽 관리 강화 |
| 🧠 학습 고도화 | Dataset 로그 기반 사용자 행동 분석 가능 |

---

## 5. 모듈화 구조가 시나리오에 적합한 이유

- 사용자 성향 기반 익명 닉네임 생성이라는 목적은 다양한 입력(MBTI, 취미, 문장)을 다루며, 프롬프트 구성·LLM 호출·후처리 등 복잡한 처리 과정이 요구됨  
- 따라서 각 처리 단계를 독립 모듈로 나눠야 **확장성**과 **실험 유연성**이 확보됨  
- 모델(MCP), 추천 맥락(RAG), 필터링 등은 서로 영향을 주기 때문에 모듈화 없이 복잡도가 높아짐  
- 이 구조는 실시간 응답, 자동 성향 분석, 생성 품질 개선 등 복합 목적에 모두 대응 가능한 구조임

---
