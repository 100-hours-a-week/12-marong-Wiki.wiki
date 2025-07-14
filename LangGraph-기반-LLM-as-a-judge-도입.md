
# 📍 LLM as a judge 도입

본 문서는 다양한 평가 LLM이 마니또 미션에 대해 생성한 평가 점수와, 사람이 직접 채점한 결과 간의 상관관계를 분석하여 Chatbot Arena 기반으로 **EXAONE**을 최종 평가 LLM으로 선정한 이유를 문서화하였음.

---

## ✔️ 분석 방법: 스피어만 순위 상관계수 (Spearman Correlation)

**1. 스피어만 순위 상관계수**: 스피어만 순위 상관계수(Spearman's rank correlation coefficient)는 두 변수의 순위 간의 상관관계를 측정하는 비모수 통계 지표

**2. 스피어만 상관계수의 장점**
- 순위 기반 측정: 값의 크기보다 순서에 집중 → 이상치(outlier)에 민감하지 않음.
- 비선형 관계도 감지 가능: 단조 증가/감소 관계가 있을 때도 상관관계를 포착할 수 있음.
- 정규성 가정 불필요: 데이터가 정규분포를 따를 필요 없음 → 비모수(non-parametric) 분석 가능.
- 적은 데이터로도 사용 가능: 피어슨 상관계수보다 작은 표본에서도 견고하게 작동함.

**3. 결과 해석**:
  - **상관계수(r)**: 1에 가까울수록 사람과 유사한 순위
  - **p-value**: 0.05 이하일 경우 통계적으로 유의미

---

## ✔️ 평가 개요

- 평가 항목: 총합, 일관성, 적절성, 창의성, 수행 가능성
- 기준: 사람이 수동 채점한 점수와 각 LLM이 채점한 점수 간의 **순위 기반 상관관계** 분석
- PointWise(개별 응답이나 텍스트를 독립적으로 평가) 방식으로 미션 생성 결과 평가

---
## ✔️ VRAM 사용량
| 모델명              | 파라미터 수              | VRAM 사용량       |
|-------------------|------------------------|-------------------------|
| EXAONE 2.4B (Instruct) | 2.4B                   | ≈ 4 GB (FP16)          |
| GPT‑4o (API)       | Closed‑source (API)    | 0 GB (로컬 없음)        |
| Qwen 1.5B          | 1.5B                   | ≈ 4–6 GB (FP16)         |
| JudgeLM 7B         | 7B                     | ≈ 14–16 GB (FP16)       |


---
## ✔️ EXAONE vs Human 평가 결과

| 항목           | 상관계수 (r) | p-value | 해석 |
|----------------|--------------|---------|------|
| 총합           | 0.720        | 0.0005  | 강한 상관관계|
| 일관성         | 0.805        | 0.00003 | 매우 강한 상관관계|
| 적절성         | 0.857        | 0.000002 | 매우 강한 상관관계|
| 창의성         | 0.415        | 0.0770  | 중간 정도|
| 수행 가능성    | 0.531        | 0.0193  | 보통 이상 상관관계 (유의미) |

---

## ✔️ 비교: GPT-4o vs Human

| 항목           | 상관계수 (r) | p-value | 해석 |
|----------------|--------------|---------|------|
| 총합           | 0.577        | 0.0097  | 보통 상관관계 (유의미) |
| 일관성         | 0.711        | 0.0006  | 강한 상관관계 |
| 적절성         | 0.713        | 0.0006  | 강한 상관관계 |
| 창의성         | 0.333        | 0.1630  | 낮은 상관관계 (무의미) |
| 수행 가능성    | 0.430        | 0.0662  | 다소 약함|

---
## ✔️ 평가 결과 예시

**Exaone**
```
미션: - 마니띠에게 최근 배운 프로그래밍 지식 중에 흥미로웠던 거 피드로 이야기하기

평가 결과
일관성: 프롬프트의 의도를 부분적으로 반영했으나, 좀 더 구체적인 미션 예시가 필요함.  
    적절성: 미션이 적절하지만, 좀 더 명확한 목표나 지침이 추가되면 더 좋을 것 같음.  
    창의성: 미션의 아이디어는 괜찮으나, 좀 더 독창적인 접근이 필요함.  
    실행 가능성: 미션 수행이 가능하지만, 구체적인 가이드라인이 부족함.

### 정답 예시 제출
plaintext
2,3,2,3  
일관성: 프롬프트의 의도를 정확히 반영하지 못함. 미션이 너무 광범위하고 구체적인 지침이 부족함.  
적절성: 미션이 적절하지만, 좀 더 명확한 목표나 수행 방법이 필요함.  
창의성: 미션 아이디어 자체는 괜찮지만, 좀 더 독창적인 접근이 필요함.  
실행 가능성: 미션 수행이 가능하지만, 구체적인 가이드라인이 부족하여 실행에 어려움이 있을 수 있음.

```

**GPT-4o**
```
미션: 마니띠의 책상 위에 마니띠가 좋아하는 간식을 올려놓기

4,5,3,5
평가 결과
일관성: 프롬프트의 의도인 '고마움을 표현'하는 것과 잘 맞아떨어짐.(4점)
적절성: 간식을 올려놓는 행위는 부적절한 요소 없이 자연스럽고 긍정적임.(5점)  
창의성: 다소 일반적인 아이디어로, 특별히 창의적이지는 않음.(3점)
실행 가능성: 간단하고 쉽게 실행할 수 있는 미션임.(5점)
```

---


## ✔️ 참고: JudgeLM & Qwen

**JudgeLM 7B**: 대부분 테스트 케이스에서 결과를 산출하지 못하여 상관계수가 0.01-0.02 수준에 가까움
- JudgeLM 평가 결과 예시
```
[Question]
    Prompt: 마니띠에게 고마움을 표현할 수 있는 미션 알려줘
    Mission: - 마니띠의 고마운 점 하나를 말로 표현해주기

    [Answer]
    이 미션은 마니또 게임에서 사용할 수 있는 창의적인 행동 제안입니다.

    [System]
    Please evaluate the above mission based on the following 4 criteria:
    1. 일관성 (Consistency)
    2. 적절성 (Appropriateness)
    3. 창의성 (Creativity)
    4. 실행 가능성 (Feasibility)

    Return **four scores from 1 to 5**, separated by commas (e.g., `4,5,4,5`)  
    Then, give a brief explanation for each score.  
    Format your response as:

    4,5,4,5  
    일관성: ...  
    적절성: ...  
    창의성: ...  
    실행 가능성: ...
    
    For example:
    4,5,4,5
    일관성: 4, 5: The mission is somewhat consistent with the prompt, but it's not very clear or specific. 
    적절성: 4, 5: The mission is somewhat appropriate for the prompt, but it's not very clear or specific. 
    창의성: 4, 5: The mission is somewhat creative, but it's not very clear or specific. 
    실행 가능성: 4, 5: The mission is somewhat feasible, but it's not very clear or specific.
```
- 일부 사례에 대해 평가 텍스트를 영문으로 생성하였으나, 대체적으로 불안정하게 평가 테스트가 생성되지 않는 모습을 보임

**Qwen 1.5B**: 평가 응답 형식 오류로 분석 불가

- Qwen 평가 결과 예시
```
작성된 미션: "마니✿비치는 가장 좋아하는 음식 중 하나를 찾아보기"

답변은 다음과 같습니다.
- 일관성: "馍馍"라는 단어는 명확하고 일관적으로 사용되었으며, 그 의미는 "馍馍"이라는 음
  으로 가정됩니다.
- 적절성: 이 미션은 간단하고 명확하며, "馍馍"이라는 단어를 사용하여 대상인 "마니✿비치"
  게 제공되는 것을 명확하게 정의했습니다.
- 창의성: "馍馍"이라는 단어는 이미지에 대한 일반적인 반응을 나타내며, 이를 바탕으로 새
  운 아이디어를 개발하거나 특정 분야에서 활용될 수 있습니다.
- 실행 가능성: "馍
```

- 전체 테스트 케이스에 대해 평가 텍스트를 생성하였으나, 마니또 미션 평가의 맥락(프롬프트)을 무시하고 평가 텍스트도 한자 등의 문자를 혼합하여 불완전하게 생성하는 모습을 보임

---
## ✔️ Qwen, JudgeLM 평가 성능 저하 원인 추정

### Qwen 1.5B

- **Instruction Following 약함**  
  → "4,5,4,5"처럼 구조화된 응답 요구에 적절히 따르지 못함  
- **한국어 컨텍스트 이해 부족**  
  → "마니또", "고마움 표현" 등 문화적 요소 반영 어려움  
- **출력 형식 오류 다수 발생**  
  → 평가 기준 무시 + 이상한 문장/문자(한자 등) 혼입 예시 존재

### JudgeLM 7B

- **비교 평가용 모델 구조**  
  → 단일 미션 평가보단 LLM-A vs LLM-B의 우열 판단에 최적화  
- **점수 스케일 학습 미흡**  
  → 절대 점수 평가 (예: 3점, 4점)에서 일관성 없음  
- **출력 불안정**  
  → 점수 없이 설명만 출력되거나, 포맷 오류로 파싱 실패 빈번
---
## ✔️ EXAONE, GPT-4o의 성능 분석

| 모델명     | 성능 분석 |
|------------|------------|
| **EXAONE** | 한국어 특화 + 프롬프트 이해도 높음 + 구조화 출력 안정적 |
| **GPT-4o** | 다양한 프롬프트에 안정적으로 반응 + 점수/설명 구조 일관 |

---
## ✔️ 코드 예시

### `main.py`
```
# 평가용 모델 로드
eval_base_model_name = "models/exaone-3.5-2.4b-instruct"
eval_tokenizer = AutoTokenizer.from_pretrained(eval_base_model_name, local_files_only=True)
eval_model = AutoModelForCausalLM.from_pretrained(eval_base_model_name, local_files_only=True)

# LLMChain 생성
eval_llm_chain = create_eval_llm_chain(model=eval_model, tokenizer=eval_tokenizer, device=0 if device == "cuda" else -1)

# 초기 state 구성
initial_state = {
"attempt": 0,
 ...
"eval_llm_chain": eval_llm_chain,
"result_df": {"미션 내용": [], "쿼리": [], "난이도": [], "일관성": [], "적절성": [], "창의성": [], "수행가능성": [], "총합": [], "이유": []}
        }
``` 
### `llm_tools.py`
```
def create_eval_llm_chain(model, tokenizer, device):
    """
    - HuggingFace pipeline과 PromptTemplate을 조합해 평가용 LangChain LLMChain 생성
    - query, mission을 입력값으로 받을 수 있는 구조
    """
    
    template = """
    당신은 창의적인 콘텐츠 평가 전문가입니다. 아래 조건에 따라 마니또 미션을 평가해주세요.

    ### 역할
    - 콘텐츠 평가 전문가로서, 마니또 미션의 질(일관성·적절성·창의성·실행가능성)을 점수화합니다.
    - 각 기준에 대해 1점(낮음)부터 5점(높음) 사이에서 평가해 주세요.

    ### 입력
    프롬프트: `{query}`
    생성된 미션: `{mission}`

    ### 출력 포맷
    - **답변은 반드시 쉼표로 구분된 4개의 숫자**로만 구성하세요.
    - **이유도 출력하세요.**
    - 형식 예시:

    4,5,4,5  
    일관성: 프롬프트의 의도와 유사한 표현을 잘 따랐음.  
    적절성: 부적절한 표현 없이 자연스럽게 구성됨.  
    창의성: 기존 아이디어와 유사하지만 맥락은 유지됨.  
    실행 가능성: 실제 상황에서 수행하기 쉬움.
    """

    prompt = PromptTemplate.from_template(template)

    eval_pipe = pipeline(
        "text-generation",
        model=model,
        tokenizer=tokenizer,
        device=device,
        max_new_tokens=256,
        temperature=0.4,
        top_p=0.8,
        do_sample=True,
        eos_token_id=tokenizer.eos_token_id,
        trust_remote_code=True,
        batch_size=4
    )

    eval_llm = HuggingFacePipeline(pipeline=eval_pipe)

    # LangChain LLMChain: prompt | llm 구조
    eval_llm_chain = prompt | eval_llm
    return eval_llm_chain

def parse_eval_output(raw_output: str) -> dict:
    # 1. 점수 패턴 찾기 (쉼표로 구분된 4개의 숫자)
    score_matches = list(re.finditer(r"\b([1-5])\s*,\s*([1-5])\s*,\s*([1-5])\s*,\s*([1-5])\b", raw_output))
    
    if len(score_matches) < 2:
        return {
            "error": "2개 이상의 점수를 찾을 수 없음",
            "raw_output": raw_output
        }
    
    # 2. 두 번째 점수 기준으로 추출
    match = score_matches[1]
    score1, score2, score3, score4 = map(int, match.groups())
    reason_text = raw_output[match.end():].strip()

    return {
        "일관성": score1,
        "적절성": score2,
        "창의성": score3,
        "수행가능성": score4,
        "총합": score1 + score2 + score3 + score4,
        "이유": reason_text
    }

ef eval_node(state):
    eval_llm_chain = state["eval_llm_chain"]       # LangChain LLMChain 인스턴스
    query = state["query"]                          # 프롬프트 (생성 요청 내용)
    result = state["mid_output"]                    # 미션 리스트
    current_diff = state["current_diff"]
    emoji_gen = state["emoji_generator"]
    final_output = state.get("final_output", {})    # 누적 저장 딕셔너리
    
    for mission in result:
        input_dict = {
            "query": query,
            "mission": mission
        }
        raw_output = eval_llm_chain.invoke(input_dict)
        print("raw_output", raw_output)

        parsed_result = parse_eval_output(raw_output)
        print("parsed_result", parsed_result)
        
        # 평가 결과 출력
        print(f"Mission '{mission}' 평가 점수: {parsed_result.get('총합')}")
        print(f"Mission '{mission}' 평가 결과: {parsed_result.get('이유')}")
        print(f"Mission '{mission}' 평가 세부사항: "
              f"일관성={parsed_result.get('일관성')}, "
              f"적절성={parsed_result.get('적절성')}, "
              f"창의성={parsed_result.get('창의성')}, "
              f"수행가능성={parsed_result.get('수행가능성')}, ")
        
        if parsed_result.get("총합") < 12:
            continue

        if current_diff not in final_output:
            final_output[current_diff] = []
        
        # 결과 저장
        final_output[current_diff].append([
            emoji_gen.add_emojis(mission),
            f"마니또 미션: 🫢 {mission.strip().split()[-1]}",
            parsed_result.get("일관성", None),
            parsed_result.get("적절성", None),
            parsed_result.get("창의성", None),
            parsed_result.get("수행가능성", None),
            parsed_result.get("총합", 0),
            parsed_result.get("이유", None)
        ])
        
    return {**state, "final_output": final_output}
```
- main.py에서 구성된 평가 LLM을 통해 생성된 미션에 대해 일관성, 적절성, 창의성, 수행가능성 평가
- LangChain 기반 llm_chain 구성, 평가 결과 Parsing, eval_node 구성

### 

## 📍 결론: EXAONE 선정 사유

- **사람의 평가 결과와 가장 높은 상관관계**를 보인 모델
- 특히 **일관성, 적절성 항목에서 0.8 이상의 상관계수**를 보여 평가 모델로서 신뢰도 높음
- GPT-4o보다도 전체적으로 더 높은 일치도 확보
- 창의성 항목 제외 시 전반적으로 **가장 유의미하고 강한 연관성**
- 별도 비용이 들지 않으며 GPU 기반 파이프라인에서 원활하게 작동할 수 있음

**따라서 EXAONE을 마니또 미션 평가용 LLM으로 최종 선정.**

---
## ✔️ 참고 링크

https://tech.kakao.com/posts/690