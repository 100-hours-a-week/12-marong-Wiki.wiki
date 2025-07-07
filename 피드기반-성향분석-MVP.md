## 📍 피드기반 성향분석
> 유저의 피드 텍스트를 받아 유저의 mbti 수치를 보정시켜주는 기능


## 📍 파일 구조
```
├── core/              
│   ├── llm.py       # LLM 체인 (축별 프롬프트 구성)
│   ├── prompts.py     # 각 축별 PromptTemplate
│   └── update_mbti.py # 최종 점수 정리 및 API 호출 함수
├── db/               
│   ├── chroma_check.py # ChromaDB 내용 확인
│   ├── chroma_client.py # 실행시 연결되는 ChromaDB
│   ├── chroma_runner.py # ChromaDB 실행
│   └── delete.py # ChromaDB 초기화
├── models/            
│   └── clova_download.py # 모델 다운로드
├── main.py            # 메인 실행 파일
└── requirements.txt   # Python 패키지 목록
```

## 📍 데이터 관리
### ✔️ 기존/신규 유저 구분 방법
`recs = self.user_latest_col.get(where={"user_id": int(user_id)}, limit=1, include=["metadatas"])`
- ChromaDB의 `user_latest` collection에 해당 `user_id`로 저장된 메타데이터가 존재하면 -> 기존 유저
- 해당 메타데이터가 존재하지 않으면 -> 신규 유저

### ✔️ 기존유저
- ChromaDB의 user_latest collection에서 
  - `ei_score`, `sn_score`, `tf_score`, `jp_score`: 직전 저장된 MBTI 점수
  - `hobby_name`: 취미
- `is_new = False` 로 반환하여 기존 유저임을 명시

### ✔️ 신규유저
- ChromaDB에 기록이 없다면, 설문 결과를 조회해서 초기값으로 사용
- `SurveyMBTI` 테이블에서 해당 `user_id`의 최신 설문 결과를 불러옴
  -  `ei_score`, `sn_score`, `tf_score`, `jp_score` 를 초기 점수로 사용
- `SurveyHobby` 테이블에서 취미 정보도 함께 조회
- `is_new = True` 로 반환하여 신규 유저임을 명시함



## 📍 모델 선정 및 사용 이유
- 사용 모델: `hyperclovax-1.5b-instruct`
- 이유: 타 모델과 비교해보았을 때, 적은 파라미터로 높은 한국어 이해도와 빠른 추론 성능


## 📍 주요 흐름
- 사용자가 업로드한 피드 텍스트를 RAG 기반으로 분석해, 현 MBTI 점수를 보정 및 업데이트 진행
> - RAG 모듈 (문서로딩 -> Splitting -> Embedding -> Retriever -> Top-k
> - PromptTemplate -> LLM Chain -> Score Parser -> mbti 업데이트

### ✔️ 유저 피드 입력
- 사용자가 마니떠 미션 수행 후 작성한 피드(텍스트) 를 DB에서 가져옴
```
{
  "id": "user123",
  "eiScore": 50,
  "snScore": 55,
  "tfScore": 60,
  "jpScore": 45,
  "hobbies": ["여행", "사진"],
  "content": "오늘도 마니또에게 따뜻한 말을 건넸어요 ☀️"
}
```

### ✔️ RAG 기반 유사 피드 검색
1. user_feed 입력 받기
2. retriever 유사 피드 검색 (ChromaDB)
3. 예시 피드 리스트 생성
4. prompt 에 전달

### ✔️ LLM Chain
1. 프롬프트 템플릿 선택
2. 입력값 삽입하여 프롬프트 생성
3. LLM에 프롬프트 전달
4. LLM 응답 수신
5. 응답 파싱(추론된 점수 및 이유 추출)
6. 최종 결과 반환
- core/chain.py에서 축별로 get_axis_chain() 함수가 정의
```
def get_axis_chain(axis: str) -> Runnable:
    prompt = axis_prompt_templates[axis]
    return (
        prompt
        | llm
        | MBTIOutputParser(axis)
    )
```

- PromptTemplate -> 유저 피드와 예시를 기반으로 prompt 생성
- llm -> 생성된 prompt를 llmd에게 전달
- MBTIOutputParser -> 결과 파싱하여 점수/변화/이유 추출


## 📍 결과 예시
```
{
  "score": 60,
  "change": "상승",
  "reason": "밝은 인사를 건넸다는 표현은 외향적인 성향을 나타냅니다."
}
```