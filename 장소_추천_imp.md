
## Basic Architecture

<img width="900" height="500" alt="461369318-f5e8871a-8a31-40b8-b6d5-7714946e1891" src="https://github.com/user-attachments/assets/88fa8c2f-8805-41d7-af6a-eb92a15e28aa" />

- MBTI, 선호 음식 정보, 현재 위치 등 사용자 프로필 기반으로 마니또와 마니띠가 함께 방문할 장소를 추천하는 시스템
- Chroma DB 내 Dense Vector(Vibe Embedding vector, Menu Vector) 및 MetaDatas 활용
- 추천 결과는 Backend DB(MySQL DB)에 삽입하여 사용자에게 표시

---

## Improvments

<details>
<summary><b>V1</b></summary>

  - [Data Crawling 및 Vector DB ETL Pipeline 설계](Data-Crawling-및-Vector-DB-설계)

</details>

<details>
<summary><b>V2</b></summary>

  - [Multi-Threading 적용 및 사용자 피드백 기반 유지 보수](Multi-Threading-적용-및-사용자-피드백-기반-유지-보수)

</details>

<details>
<summary><b>V3</b></summary>

  - [User Feedback Loop 설계 및 개발](User-Feedback-Loop-설계-및-개발)

</details>

---
## Trouble Shooting

<details>
<summary><b>V1</b></summary>

  - [장소 추천 프로그램 속도 저하 문제](장소-추천-프로그램-속도-저하-문제)
  - [Chroma DB HTTPClient 방식 연결](Chroma-DB-HTTPClient)
  - [멀티스레딩 관련 트러블 슈팅](멀티스레딩-트러블-슈팅)
  - [.env 경로 설정 트러블 슈팅](환경변수-트러블-슈팅)
  - [Chroma DB Nohup 방식 실행](Chroma-DB-Nohup)

</details>

<details>
<summary><b>V2</b></summary>

  - [Chroma DB INSERT, SELECT 인자 관련 트러블 슈팅](Chroma-DB-트러블-슈팅)

</details>

<details>
<summary><b>V3</b></summary>

  - [서비스 안정성을 위해 완전 동기 방식으로 전환](장소추천-동기방식-전환)

</details>

---

## 단계별 과제

| 항목 | 문서 링크 |
|------|-----------|
| 장소 추천: API 설계 | [API 설계]([AI]1단계_모델_API_설계) |
| 장소 추천: 모델 성능 비교 | [모델 추론성능 최적화]([AI]2단계_모델_추론성능_최적화_성향기반_장소추천) |
| 장소 추천: 서비스 아키텍처 모듈화 | [서비스 아키텍처 모듈화]([AI]3단계_서비스_아키텍처_모듈화_성향기반_장소추천) |
| 장소 추천: LangChain 기반 멀티스텝 설계 검토 | [LangChain 기반 멀티스텝 설계 검토]([AI]4단계_LangChain_기반_멀티스텝_AI_구현_검토_성향기반_장소추천) |
| 장소 추천: RAG 설계 검토 | [RAG 적용 설계 검토]([AI]5단계_RAG_적용_설계_성향기반_장소추천) |
| 장소 추천: MCP 설계 검토 | [MCP 적용 설계 검토]([AI]6단계_MCP_(모델_컨텍스트_프로토콜)_활용_설계) |

---