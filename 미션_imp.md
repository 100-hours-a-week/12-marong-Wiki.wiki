
## Basic Architecture

<img width="500" height="700" alt="465342904-ab85cb83-a091-4663-b90d-dd8512781296" src="https://github.com/user-attachments/assets/714c0551-0561-423a-93ed-f63835f5e522" />

- LangGraph 및 RAG 기반 마니또 SNS에서 수행할 수 있는 미션 생성 시스템
- Chroma DB 내 미션 예시 및 그룹 설명 텍스트를 활용하여 LLM이 그룹별, 난이도별 맞춤 미션 생성
- 생성 결과는 Backend DB(MySQL DB)에 삽입하여 사용자가 선택할 수 있음

---

## Improvments

<details>
<summary><b>V1</b></summary>

  - [사용자 피드 및 그룹 설명 LLM 반영](사용자-피드-및-그룹-설명-LLM-반영)

</details>

<details>
<summary><b>V2</b></summary>

  - [LangGraph 기반 Refactoring](LangGraph-기반-Refactoring)

</details>

<details>
<summary><b>V3</b></summary>

  - [Chatbot Arena 실험 및 LLM as a judge 도입](LangGraph-기반-LLM-as-a-judge-도입)

</details>

---
## Trouble Shooting

<details>
<summary><b>V1</b></summary>

  - [DB 커넥션 풀 문제 해결](Connection-Pool-문제해결)
  - [tokenizer, peftmodel 설정 트러블 슈팅](tokenizer-peftmodel-설정-트러블슈팅)


</details>

<details>
<summary><b>V2</b></summary>

  - [Langgraph 노드 관련 트러블 슈팅](langgraph-노드-트러블슈팅)

</details>

<details>
<summary><b>V3</b></summary>

  - [VRAM 초과 문제 관련 트러블 슈팅](VRAM-초과-트러블슈팅)

</details>

---

## 단계별 과제

| 항목 | 문서 링크 |
|------|-----------|
| 미션 생성: API 설계 | [API 설계]([AI]1단계_모델_API_설계_미션_생성) |
| 미션 생성: 모델 성능 비교 | [모델 추론성능 최적화]([AI]2단계_모델_추론성능_최적화_미션_생성)|
| 미션 생성: 서비스 아키텍처 모듈화 | [서비스 아키텍처 모듈화]([AI]3단계_서비스_아키텍처_모듈화_미션_생성) |
| 미션 생성: LangChain 기반 멀티스텝 설계 검토 | [LangChain 기반 멀티스텝 설계 검토]([AI]4단계_LangChain_기반_멀티스텝_AI_구현_검토_미션_생성)|
| 미션 생성: RAG 설계 검토 | [RAG 적용 설계 검토]([AI]5단계_RAG_적용_설계_미션_생성)|
| 미션 생성: MCP 설계 검토 | [MCP 적용 설계 검토]([AI]6단계_모델_컨텍스트_프로토콜)|

---