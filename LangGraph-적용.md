## 📍 LangGraph 적용
ex. 이유 설명 예시
`'유저 피드에서 노아가 항상 화이팅 하라는 응원의 말을 해주셨기 때문에 감정(F)이 +5점 입니다.`

```
##📍 노드 연결
    graph.set_entry_point("ei_score")
    graph.add_edge("ei_score", "sn_score")
    graph.add_edge("sn_score", "tf_score")
    graph.add_edge("tf_score", "jp_score")
    graph.add_edge("jp_score", "final_update")
    graph.add_edge("final_update", END)
```

## 📍 prompt 수정
```
[분석 방식]
- 유저 피드와 행동을 기반으로 '{left} vs {right}' 중 어떤 성향이 더 두드러지는지를 판단하세요.
- **미션 성공 여부**는 고려하지 마세요.
- 각 축의 성향 설명은 다음과 같습니다:
    - {left}: {left_desc}
    - {right}: {right_desc}
- 이유에 따라서 논리에 맞게 변화를 판단해주세요
- {right} 로 판단되면 **상승**, {left} 로 판단되면 **하락** 입니다.

- 아래와 같은 형식으로 결과를 반드시 작성하세요:
    점수: (숫자)
    변화: (하락/유지/상승)
    이유: 유저의 행동 또는 문장 중 특정 표현이 어떤 성향을 드러냈는지 분석한 **단 하나의 문장**을 작성하세요.
```

## 📍 점수 및 이유 출력 방식
> 이유 생성 시 가장 길게 생성되는 문장이 가장 논리적이고, 변화량이 크다는 공통점 발견

-> 가장 긴 reason을 가진 축을 선택해서, 그 축의 점수만 변경


### `graph.py`
> 전체 MBTI 점수 예측 파이프라인 구성

✔️ `MBTIGraphRunner`
- NodeProcessor로 EI, SN, TF, JP 순서로 축별 분석 진행
- 마지막에 FinalScoreDecider로 점수 하나만 조정
- 전체 결과를 모아서 리턴


### `graph_result.py`
> 축 별 분석 결과를 조정/결정하는 로직

✔️ `NodeProcessor`
- 각 MBTI 축(EI, SN, TF, JP)에 대해 Chain을 실행하고, 결과를 parsed_outpus에 저장
- LangCahin을 실행해서 raw&parsed 결과 생성
- 현재 점수와 비교해서 상승/하락/유지 중 결정
- 그래프 각 노드에서 실행될 수 있도록 구성됨

✔️ `FinalScoreDecider`
- 4개 축 중 **가장 긴 reason**을 가진 축을 선택해서, **그 축의 점수만 변경**
- LLM에게 reason을 주고, "상승/하락" 판단 요청
- 해당 결과에 따라 점수를 조정(change_weight 만큼)
- 나머지 축은 무조건 "유지"
- 최종 결과(final_result)를 딕셔너리로 저장

## 📍 짧은 문장 예외처리
```
if len(post_content.strip()) <= 5:
                print(f" {post_content} 피드 내용이 너무 짧아 MBTI를 판단할 수 없습니다")
                updated = {
                    "mbti": prev_scores,
                    "final_reason": "피드 내용이 너무 짧아 MBTI를 판단할 수 없습니다."
                }
            else:
                mission_based_feed = f"유저는 '{mission_text}' 미션을 수행하며 아래 피드를 작성했습니다: \n{user_feed}"
                updated = self.updater.update_mbti(mission_based_feed, prev_scores, mission_text)
```

- 너무 짧은 문장은 MBTI 수치 보정이 되지 않고, 기존 점수를 가져가도록 변경

## 📍 main.py 모듈화
- 책임 분리
  - DB 연결 설정과 DB 모델 정의는 역할이 다르기 때문에 분리해서 관리하면 더욱 명확하고 깔끔
 - 재사용성 향상
   - db.py는 여러 모듈에서 세션(session) 이나 엔진을 가져다 쓸 수 있도록 공통 유틸로 활용 가능
- 변경에 강함
  - DB 연결 정보를 바꾸거나, 모델을 수정할 때 서로 영향을 최소화할 수 있음
 

### ✔️ `db.py`
> DB 연결 설정 및 SQLAlchmey 세션 객체 생성 담당
- Base: 모든 모델 클래스가 상속받을 SQLAlchemy의 declarative base 객체

### ✔️ `db_model.py`
> DB 테이블 구조 정의
- 테이블 간 관계(ForeignKey) 명확히 정의
- Base 를 상속함으로써 이 모델 클래스들이 SQLAlchemy의 테이블 메타데이터로 자동 등록됨