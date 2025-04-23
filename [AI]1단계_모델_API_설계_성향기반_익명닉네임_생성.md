# 1. API 엔드포인트 목록 작성

| method     | 경로             | 설명                               
|---------------------------------------------------|------|------------------------------------------|
| POST          | mbti/anonymous_name                | 사용자 성향기반 익명 닉네임 생성      | 
| GET(예정)      | mbti/history/{user_id}                 | 사용자 익명 닉임 업데이트 히스토리 조회       | 


# 2. API 입/출력 형식 명세서 작성

## 2-1. `POST /ai/nickname/generate`

> 사용자 입력 정보를 기반으로 AI가 창의적인 익명 닉네임을 생성합니다.

###  Request Body

```json
{
  "user_id": "user123",
  "mbti": "ENFP",
  "hobby": "여행"
}
```
### Request Fields

| 필드명    | 타입    | 필수여부 | 설명                 |
| --------- | ------- | -------- | -------------------- |
| user_id   | string  | 필수     | 사용자 고유 ID       |
| mbti      | string  | 필수     | MBTI 유형 (예: ENFP) |
| hobby     | string  | 선택     | 사용자 취미          |



###  Response
```json

{
  "user_id": "user123",
  "nicknames": [
    "생각여행자",
    "호기심탐험가",
    "감성노마드"
  ]
}
```


## 2-2. `오류 응답 예시`
###  400 Bad Request

```json
{
  "message": "invalid_request",
  "data": null
}
```

###  500 Internal Server Error

```json
{
  "message": "internal_server_error",
  "data": null
}
```
# 3. 서비스 전체 구조 내 역할·연동 관계 설명<br>
## 성향기반 익명닉네임 생성<br>
1. FastAPI 서버 (/ai/nickname/generate)<br>
2. LangChain 기반 프롬프트 템플릿 구성 및 모델 호출 파이프라인 실행<br>
3. 입력된 MBTI + 취미 정보를 구조화(Parsing)하여 프롬프트에 삽입<br>
4. MCP(Model Control Pipeline)를 통해 GPT-3.5 / GPT-4 / LLaMA 등 최적의 LLM 자동 선택<br>
5. 선택된 모델에서 닉네임 생성 후, 욕설/중복 필터링 및 유효성 검증 수행<br>
6. 결과가 부족하거나 중복될 경우 RAG(Retrieval-Augmented Generation)를 활용하여 보강 생성<br>
7. 최종 결과 닉네임 리스트를 사용자에게 응답으로 반환<br>
8. 상기 Flow는 하나의 입력당 3개 닉네임을 생성하며, 조건 미달 시 최대 2회까지 재생성 로직 포함

# 4. API 호출 예시 및 예시 응답 정리

## 4.1 익명 닉네임 생성 요청
### 'Request'
```bash
POST /ai/nickname/generate
Content-Type: application/json
```

```json
{
  "user_id": "user123",
  "mbti": "ENTP",
  "hobby": "등산"
}
```

### 'Response'
```json
{
  "user_id": "user123",
  "nicknames": [
    "산책하는아이디어쟁이",
    "등산연구가",
    "창의탐험러"
  ]
}
```

## 4.2 오류 응답 예시
### 'Response (400)'

```json
{
  "message": "invalid_request",
  "data": null
}

```

### 'Response (500)'
```json
{
  "message": "internal_server_error",
  "data": null
}

```

## 4.3 실제 테스트 결과 예시
### '입력'
```json
{
  "user_id": "test001",
  "mbti": "INFP",
  "hobby": "독서"
}
```

### '모델 응답 예시'
```json
{
  "nicknames": [
    "조용한책방러",
    "사색하는잉크",
    "감성연필"
  ]
}
```
