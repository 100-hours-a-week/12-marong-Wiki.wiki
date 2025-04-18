# 1. API 엔드포인트 목록 작성
## 유저행동기반 성향분석
| method     | 경로             | 설명                               
|---------------------------------------------------|------|------------------------------------------|
| POST          | mbti/update                | 사용자 피드 기반으로 MBTI 점수 업데이트       | 
| GET(예정)      | mbti/history/{user_id}                 | 사용자별 성향 업데이트 히스토리 조회       | 

## 성향기반 장소추천
| method     | 경로             | 설명                               
|---------------------------------------------------|------|------------------------------------------|
| POST          | /recommend/place                | 사용자 및 사용자의 MBTI(추후 좋아하는 음식, 싫어하는 음식 추가 반영 예정) 기반 장소 추천 |
| GET(예정)          | /recommend/history/{user_id}               | 사용자 장소 추천 히스토리 조회 | 

## 성향기반 익명닉네임 생성
| method     | 경로             | 설명                               
|---------------------------------------------------|------|------------------------------------------|
| POST          | mbti/anonymous_name                | 사용자 성향기반 익명 닉네임 생성      | 
| GET(예정)      | mbti/history/{user_id}                 | 사용자 익명 닉임 업데이트 히스토리 조회       | 

# 2. API 입/출력 형식 명세서 작성
## 유저행동기반 성향분석
**Request**
> Method
```
POST /mbti/update
```

> Headers
```
Content-Type: application/json
```
> Body
```
{
  "user_id": "user123",
    "mbti_scores": {"e": 40, "s": 60, "t": 45, "j": 70}, 
    "hobby": "운동",
    "user_feed": "친구들이랑 노는게 제일 좋아"
}
```

| 필드명                 | 타입 | 필수여부        | 설명          |
|---------------------------------------------------|------|------------------------------------------|--------|
| user_id                         | string   | 필수  | 사용자 고유 ID |
| mbti_scores                | object   | 필수   | MBTI 점수 (0~100, 5단위, value는 정수형) |
| hobby   | string    | 선택   | 사용자 취미 |
| user_feed             | string    | 필수   | 분석 대상 텍스트 피드 |



**Response**
> 200
```
{
  "user_id" : "user123",
  "message" : "update_success",
  "data" : {
    "mbti_scores": {"e": 80, "s": 60, "t": 45, "j": 70}, 
    "hobby": "운동",
    "user_feed": "친구들이랑 노는게 제일 좋아"
   }
}
```
> 400
```
{
    "message" : "invalid_request",
    "data" : null
}
```

> 500
```
{
    "message" : "internal_server_error",
    "data" : null
}
```
## 성향기반 장소추천
**Request**
> POST /recommend/place
```
{
  "user_id": "user123",
    "mbti_scores": {"e": 40, "s": 60, "t": 45, "j": 70}, 
    "hobby": "운동",
    "favorite_food": "치킨",
    "dislike_food": "갈치조림"
}
```

| 필드명                 | 타입 | 필수여부        | 설명          |
|---------------------------------------------------|------|------------------------------------------|--------|
| user_id                         | string   | 필수  | 사용자 고유 ID |
| mbti_scores                | object   | 필수   | MBTI 점수 (0~100, 5단위, value는 정수형) |
| hobby   | string    | 선택   | 사용자 취미 |
| favorite_food             | string    | 선택   | 사용자가 선호하는 음식 |
| dislike_food             | string    | 선택   | 사용자가 선호하지 않는 음식|



**Response**
> 200
```
{
  "user_id": "user123",
    "mbti_scores": {"e": 40, "s": 60, "t": 45, "j": 70}, 
    "hobby": "운동",
    "favorite_food": "치킨",
    "dislike_food": "갈치조림"
}
```
> 400
```
{
    "message" : "invalid_request",
    "data" : null
}
```

> 500
```
{
    "message" : "internal_server_error",
    "data" : null
}
```

# 3. 서비스 전체 구조 내 역할·연동 관계 설명 작성
## 유저행동기반 성향분석

| 단계 | 구성요소              | 설명 | 
-----|-----------------------|------|
| 1 | FastAPI 서버(/mbti/update) | DB로부터 피드와 기존 MBTI 점수를 전달받아 분석 결과를 반환 | 
| 2 | LLM 모델(google/gemma-3-4b)     |사용자 피드 + 유사 피드를 받아 MBTI 각 축 (E/S/T/J) 의 점수 및 설명을 생성함 | 
| 3 | FAISS + 임베딩 모델 (sentence-transformers/all-MiniLM-L6-v2)  | 사용자 피드에 가장 유사한 기존 문장 k개를 검색하여 프롬프트 강화용 예시 문장으로 사용  | 
| 4 | 프롬프트 생성기 | 피드, 유사 예시, 기존 점수를 기반으로 LLM에게 전달할 자연어 프롬프트를 구성  |
| 5 | LLM 응답 파서 | LLM의 출력으로부터 점수, 변동(상승/하락/유지), 이유를 추출하여 structured 데이터로 변환  |
| 6 | MBTI 점수 갱신 | 기존 MBTI 점수를 LLM 결과에 따라 조정하고 각 축별 변경사항을 저장  |
| 7 | 결과 저장 | 최종 결과를 JSON으로 저장 |



## 성향기반 장소추천
1. FastAPI 서버 (/recommend/place)
2. LLM (snunlp/KR-SBERT-V40K-klueNLI-augSTS) 기반 리뷰 벡터 임베딩
3. MBTI 벡터와 식당의 리뷰 벡터 간 평균 유사도 계산
4. 해당 식당 별점, 거리, 유사도 정규화 및 가중치 적용하여 최종 점수 환산
5. 최종 점수의 내림차순으로 정렬 후 상위 10위까지 사용자에게 출력
6. 상기 Flow를 '식당', '카페' Query 순서대로 반복
7. 추천된 식당, 카페에 대해 최종 응답 반환 (상호명, 주소, 별점, 사용자 위치 기준 식당 및 카페까지 직선 거리)

# 4. API 호출 예시 및 예시 응답 정리
## 유저행동기반 성향분석
test를 위해 전부 MBTI 4가지 전부 50으로 설정 후 진행
```
{
  "user_id": "user123",
    "mbti_scores": {"e": 50, "s": 50, "t": 50, "j": 50}, 
    "hobby": "운동",
    "user_feed": "친구들이랑 노는게 제일 좋아"
}
```
'e 상승, s/t/j 유지' 를 예측

**실제결과**

<img width="208" alt="model" src="https://github.com/user-attachments/assets/13719ff8-cd86-46b6-a557-f5062554f013" />

## 성향기반 장소추천
test를 위해 전부 MBTI 4가지 전부 50으로 설정 후 진행
```
{
  "user_id": "user123",
    "mbti_scores": {"e": 50, "s": 50, "t": 50, "j": 50}, 
    "hobby": "운동",
    "favorite_food": "치킨",
    "dislike_food": "갈치조림"
}
```
면식당 분당서현점 등 사용자 추천 점수 기준 상위 5위 식당 추천

**실제결과**

<img width="829" alt="스크린샷 2025-04-17 오후 5 40 25" src="https://github.com/user-attachments/assets/cd62088c-28ff-4e26-be04-8a37fc3ef9f3" />
