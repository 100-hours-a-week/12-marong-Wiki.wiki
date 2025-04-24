## LangChain 체인 기반 AI 추론 흐름도 설계
- **사용자 입력 → 성향 파악 → 장소 추천 Tool 호출 → 결과 요약 및 정리 → 응답 생성**으로 구성된 체인 구조
- LangChain의 `Agent` 를 활용하여 유연한 멀티스텝 흐름 구성 가능
- 체인 단계 예시:
  - **Step 1**: 사용자 질의 분석 (`PromptTemplate` + LLM)
  - **Step 2**: 사용자 MBTI 임베딩 기반 성향 추론 (`Custom Tool`)
  - **Step 3**: 장소 추천 시스템 호출 (`Tool`: `call_recommend_place`, `adjust_weight`)
  - **Step 4**: 장소 결과 정제 및 요약 응답 생성 (LLM)

## 체인 내 도구 및 외부 리소스 활용 방식

- **내부 Tool 목록**:
  - `call_recommend_place`: FastAPI 기반 장소 추천 API 호출
  - `adjust_weight`: 마니또-마니띠 성향 가중치 조정 도구

- **외부 리소스 예시**:
  - Google Places API: 장소 및 리뷰 크롤링
  - Chroma: 리뷰/메뉴/분위기 벡터 검색용 벡터 DB (`BeautifulSoup, Selenium` 활용)

## 실제 구현 예시 (LangChain 기반 코드)

```python
from langchain.agents import initialize_agent
from langchain.tools import Tool

# Tool 정의
recommend_tool = Tool(
    name="call_recommend_place",
    func=call_recommend_place,
    description="MBTI 벡터 [0.5, 0.5, 0.5, 0.5] 기반으로 장소 추천을 수행합니다."
)

# 에이전트 구성
agent = initialize_agent(
    tools=[recommend_tool],
    llm=chat_model,
    agent="zero-shot-react-description"
)

response = agent.run("MBTI 벡터 [0.5, 0.5, 0.5, 0.5]으로 판교역 근처 식당 추천해줘")
```

## 멀티스텝 체인 도입 시 기대 효과

- 복잡한 사용자 요청도 체계적으로 처리 가능:
  - 예: "마니띠는 조용한 성향, 나는 활동적인 성향이라면?", "지금 추천된 장소가 마음에 들지 않아 재추천받고 싶다면?"
- 사용자 입력 → 추론 → API 호출 → 응답 생성을 명확히 분리 가능
- UX 개선: 사용자 장소 재추천 요청 → 재검색 Tool 호출
- Tool, 프롬프트, 벡터 평균, 가중치 조정 등을 **구성 요소로 분리**해 유지보수 및 기능 확장 용이

## 단일 모델 호출로 충분한 경우 및 확장 전략

- **MVP 초기 단계에서는 단순한 성향 + 위치 기반 장소 추천만으로 충분**
  - 예시 코드:

```python
# 추천 시스템 초기화
    recommender = RecommendPlace(
        model=mbti_model,
        embedding_model=embedding_model,
        mbti_vector=input.mbti_vector
    )

    # 추천 수행
    results = recommender.recommend(
        input.category,
        input.latitude,
        input.longitude,
        input.max_distance,
        700
    )
    results.sort(key=lambda x: x["distance"])  # 거리 기준 정렬

    # 결과 구성
    return {
        "user_id": input.user_id,
        "message": "recommend_success",
        "data": [
            {
                "name": r["name"],
                "address": r["address"],
                "rating": r["rating"],
                "distance": round(r["distance"], 1)
            }
            for r in results[:10]  # 상위 10개 추천
        ]
    }
```

- 다만 아래 조건에서 멀티스텝 체인 확장 고려:
  - 사용자: "추천할만한 다른 장소는 없어?"
  - 시스템: 장소 목록 필터링 후 재추천
  - 마니또/마니띠 가중 평균 조정 여부 판단

---