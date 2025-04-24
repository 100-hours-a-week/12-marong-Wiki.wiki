# LangChain 기반 멀티스텝 AI 구현 검토

> 익명 닉네임 생성 서비스에 적용된 LangChain 멀티스텝 AI 추론 파이프라인

---

## 1. AI 추론 흐름도 설계

```
flowchart TD
  A[사용자 입력<br/>(MBTI + Hobby)] -->|1. 전처리| B[InputParserChain]
  B -->|2. 임베딩 매칭| C[RetrievalChain<br/>(Vector DB)]
  C -->|3. 예시 수집| D[ContextBuilderChain]
  D -->|4. 닉네임 생성| E[GenerationChain<br/>(LLM 호출)]
  E -->|5. 중복·부적합 필터링| F[FilterChain]
  F -->|6. 랭킹·재검토| G[RerankChain]
  G -->|7. 결과 반환| H[OutputChain]
```
**InputParserChain**

- MBTI·취미 정규화 (소문자, 띄어쓰기 통일)

- 예시: photography → 사진_촬영

**RetrievalChain**

- Chroma/FAISS 벡터 검색으로 유사 닉네임 예시, MBTI별 키워드 추출

**ContextBuilderChain**

- 검색 결과를 바탕으로 PromptTemplate 조합

- “당신은 ENTP이며 사진_촬영을 즐깁니다. 아래 예시를 참고해…”

**GenerationChain**

- OpenAI API(gpt-3.5/4) 호출

- 3–5개 후보 닉네임 생성

**FilterChain**

- re 기반 부적절 단어 제거

- SQLAlchemy로 DB 중복 체크

**RerankChain**

- Scikit-learn pairwise로 적합도·재미 점수 계산

- 상위 n개 선택

**OutputChain**

- JSON 포맷으로 최종 결과 반환


## 2. 체인 내 사용된 도구/외부 리소스

## 사용된 도구·라이브러리 요약

| 단계                  | 도구 / 라이브러리            | 역할                                          |
|-----------------------|------------------------------|-----------------------------------------------|
| InputParserChain      | LangChain PromptTemplate     | 입력 정규화 및 포맷팅                         |
| RetrievalChain        | Chroma / FAISS               | 벡터 인덱스 검색                              |
| ContextBuilderChain   | LangChain PromptTemplate     | 동적 컨텍스트 조립                            |
| GenerationChain       | OpenAI (gpt-3.5/4)           | 닉네임 생성 LLM 호출                          |
| FilterChain           | Python `re`, SQLAlchemy      | 부적절어 필터링, DB 중복 확인                 |
| RerankChain           | Scikit-learn                 | 후보군 랭킹                                   |
| **옵션: 외부 API**    | WikipediaAPI Wrapper         | 취미 키워드 확장(위키 검색)                   |
| **옵션: 계산기 Tool** | LangChain Calculator Tool    | 숫자 기반 닉네임 지원 (예: `Pixel_360`)        |

## 3. 코드 샘플
```python
from langchain.chains import SequentialChain, LLMChain, RetrievalQA
from langchain.prompts import PromptTemplate
from langchain.vectorstores import Chroma
from langchain.llms import OpenAI

# 1) 전처리 체인
parser_prompt = PromptTemplate(
    input_variables=["mbti","hobby_raw"],
    template="""
    아래 입력을 표준화하세요:
    - MBTI: {mbti}
    - 취미: {hobby_raw}
    → 출력: mbti:ENTP, hobby:사진_촬영
    """
)
parser_chain = LLMChain(llm=OpenAI(temperature=0), prompt=parser_prompt)

# 2) 유사 예시 검색 체인
vectordb = Chroma(...)
retriever = vectordb.as_retriever(search_kwargs={"k":5})
retrieval_chain = RetrievalQA(llm=OpenAI(), retriever=retriever)

# 3) 닉네임 생성 체인
gen_prompt = PromptTemplate(
    input_variables=["context"],
    template="""
    창의적인 닉네임 생성기입니다.
    사용자 정보를 고려해 3개 닉네임 추천:
    {context}
    """
)
generation_chain = LLMChain(llm=OpenAI(temperature=0.8), prompt=gen_prompt)

# 4) 체인 연결
multi_step_chain = SequentialChain(
    chains=[parser_chain, retrieval_chain, generation_chain],
    input_variables=["mbti","hobby_raw"],
    output_variables=["text"]
)

# 실행 예시
result = multi_step_chain.run({
    "mbti":"ENTP",
    "hobby_raw":"photography"
})
print(result)  # ["사진작가_天才", "빛추적자_ENTP", ...]
```

## 4. 멀티스텝 도입의 장점 & 서비스 연관성

| 장점                | 서비스 연관성                                          |
|---------------------|--------------------------------------------------------|
| 정확도 향상         | 전처리→검색→생성→필터→재검토 단계별 검증으로 오류 최소화 |
| 모듈화·유연성       | 단계별 체인 교체·확장 용이 (새 필터·벡터 DB 교체 등)    |
| 실시간 RAG 통합     | 사용자 피드백·히스토리 즉시 반영                      |
| 외부 리소스 확장성  | 위키·계산기·커스텀 API 연동으로 컨텍스트 다채화       |
| 성능 최적화         | 벡터 검색 활용 시 대용량에서도 빠른 유사도 매칭        |


