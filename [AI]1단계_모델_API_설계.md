# 1. API 엔드포인트 목록 작성
## joy
| method     | 경로             | 설명                               
|---------------------------------------------------|------|------------------------------------------|
| POST          | mbti/update                | 사용자 피드 기반으로 MBTI 점수 업데이트       | 
| GET(예정)      | mbti/history/{user_id}                 | 사용자별 성향 업데이트 히스토리 조회       | 


# 2. API 입/출력 형식 명세서 작성
## joy
**Request**
> POST /mbti/update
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
| mbti_scores                | object   | 필수   | MBTI 점수 (0~100, 5단위) |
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

# 3. 서비스 전체 구조 내 역할·연동 관계 설명 작성
## joy
1. 사용자 입력
2. FastAPI 서버 (/mbti/update)
3. LLM (recoilme/recoilme-gemma-2-9B-v0.4)
4. 응답 파싱 및 점수 조정
5. 최종 응답 반환 (MBTI 점수)

# 4. API 호출 예시 및 예시 응답 정리
## joy
test를 위해 전부 mbti 4가지 전부 50으로 설정 후 진행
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

