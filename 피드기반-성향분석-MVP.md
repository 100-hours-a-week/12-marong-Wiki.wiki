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


## 📍 모델 선정 및 사용 이유
- 사용 모델: `hyperclovax-1.5b-instruct`
- 이유: 타 모델과 비교해보았을 때, 적은 파라미터로 높은 한국어 이해도와 빠른 추론 성능



## 📍 주요 흐름
- 사용자가 업로드한 피드 텍스트를 RAG 기반으로 분석해, 현 MBTI 점수를 보정 및 업데이트 진행
> - RAG 모듈 (문서로딩 -> Splitting -> Embedding -> Retriever -> Top-k
> - PromptTemplate -> LLM Chain -> Score Parser -> mbti 업데이트

## 📍 서비스 아키텍처 다이어그램
 <img width="600" alt="스크린샷 2025-04-29 오후 8 25 00" src="https://github.com/user-attachments/assets/ad186ffa-ea3a-4889-b7f0-aa1d1650e3cd" />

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
- ChromaDB에서 사용자의 피드와 유사한 피드(top-k)를 검색
- few-shot 예시로 LLM에게 전달됨

### ✔️ LLM Chain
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