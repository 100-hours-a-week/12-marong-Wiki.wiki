## 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램 작성
### 장소 추천 서비스 아키텍처 다이어그램
<img width="1000" alt="스크린샷 2025-07-02 오후 2 56 04" src="https://github.com/user-attachments/assets/f5e8871a-8a31-40b8-b6d5-7714946e1891" />

## 2. 각 모듈의 책임(domain) 및 기능 설명

### main.py (장소 추천 메인 모듈)
---
이 모듈은 사용자와 마니띠의 성향, 선호/비선호 음식, 위치 정보를 기반으로 맞춤형 장소를 추천하는 주요 기능을 제공함  

#### 1. 입력 방식 (스크립트 파일 실행)

**실행 방식**
```
# ChromaDB HTTPClient 실행(Port: 8001)
python scripts/run_chroma.py
python main.py
```

#### 입력 파라미터

| 파라미터명        | 타입          | 설명 |
|-------------------|---------------|------|
| `id`              | `str`         | 사용자 식별자 |
| `eiScore`         | `float`       | MBTI의 E-I 차원 점수 |
| `snScore`         | `float`       | MBTI의 S-N 차원 점수 |
| `tfScore`         | `float`       | MBTI의 T-F 차원 점수 |
| `jpScore`         | `float`       | MBTI의 J-P 차원 점수 |
| `vibe_preference` | `str`         | 사용자의 분위기(분위기 선호도) 유형 (예: 조용한, 활기찬 등) |
| `menu_preference` | `str`         | 사용자의 메뉴 취향 키워드 |
| `latitude`        | `float`       | 사용자 위치의 위도 |
| `longitude`       | `float`       | 사용자 위치의 경도 |
| `likedFoods`      | `array[str]`  | 사용자가 선호하는 음식 이름 목록 |
| `dislikedFoods`   | `array[str]`  | 사용자가 비선호하는 음식 이름 목록 |
----

#### 2. 내부 모듈 및 모델 구성

다음과 같은 모듈 및 모델 로직을 활용:
- **main_tool**
  - `get_chroma_preference`: Chroma DB 내 장소 선호 정보가 저장된 컬렉션에서 장소 선호 정보 기반영 여부를 판단하고, 사용자의 장소 분위기 선호 벡터와 메뉴 선호 벡터를 반환
  - `build_user_input`: Chroma DB와 MySQL DB에 저장된 사용자 정보를 불러오고 추천에 활용하기 위한 데이터셋을 구축
  - `get_mbti_avg_vector`: 사용자와 마니띠의 MBTI 벡터를 산술평균
  - `process_pair`: 추천 결과 MySQL DB 및 Chroma DB 내 History Collection에 업로드
  - `run_batch_recommendation`: main.py 진입점: 마니또-마니띠에 대해 장소 추천이 원활하게 이루어지는지 로그로 추적 가능

- **`RecommendPlace`**  
  최종 추천 결과를 반환하는 메인 클래스

- **`AverageLatLng`**
  마니또와 마니띠의 거리를 평균하여 중간 위도, 경도를 도출하는 클래스

- **`ExtractMBTIKeywords`**  
  사용자 MBTI 벡터 → 자연어 키워드 생성

- **`ComputeSimilarityScore`**  
  사용자 성향 임베딩 vs 장소 감성 임베딩 → 유사도 계산

- **`GetWeekIndex`**
  장소 추천 결과 데이터의 관리 용이성을 위한 주차 인덱스 도출(최초 기준일: 2025년 1월 6일)

- **`Haversine`**  
  위도/경도 기반 거리 계산

- **`MBTIProjector`**  
  4D MBTI 벡터를 SBERT 문장 임베딩 공간으로 투영하는 PyTorch 모델

- **`ExtractMBTIKeywords`**
  MBTI 벡터를 임베딩하기 전 자연어 키워드로 변환하는 클래스

- **`run_chroma.py`**
  ChromaDB를 `localhost` 서버로 실행하기 위한 스크립트 파일
---

#### 3. 결과 반환

#### MySQL (SQLAlchemy 모델 기준)

| 테이블명                    | 필드명           | 타입         | 설명 |
|-----------------------------|------------------|--------------|------|
| `PlaceRecommendationSessions` | `id`             | `int (PK)`   | 세션 고유 ID (자동 생성) |
|                             | `manitto_id`     | `int`        | 추천을 수행한 마니또 ID |
|                             | `manittee_id`    | `int`        | 추천 대상 마니띠 ID |
|                             | `week`           | `int`        | 주차 정보 (예: 1주차) |
|                             | `created_at`     | `datetime`   | 생성 시간 (옵션 필드) |

| 테이블명                | 필드명           | 타입         | 설명 |
|-------------------------|------------------|--------------|------|
| `PlaceRecommendations`  | `id`             | `int (PK)`   | 장소 추천 고유 ID |
|                         | `session_id`     | `int (FK)`   | 연관된 추천 세션 ID |
|                         | `type`           | `str`        | 장소 타입 (`restaurant`, `cafe`) |
|                         | `name`           | `str`        | 장소 이름 |
|                         | `category`       | `str`        | 장소 카테고리 (예: 한식, 카페/디저트 등) |
|                         | `opening_hours`  | `str/list`   | 영업 시간 |
|                         | `address`        | `str`        | 장소 주소 |
|                         | `latitude`       | `float`      | 위도 |
|                         | `longitude`      | `float`      | 경도 |

---

#### ChromaDB (history 컬렉션 기준)

| 메타데이터 필드명   | 타입        | 설명 |
|---------------------|-------------|------|
| `week`              | `int`       | 주차 정보 |
| `user_id`           | `str`       | 현재 저장 중인 사용자 ID (manitto) |
| `manitto_id`        | `str`       | 마니또 ID (일치) |
| `manittee_id`       | `str`       | 마니띠 ID |
| `place_name`        | `str`       | 장소 이름 |
| `category`          | `str`       | 장소 카테고리 |
| `opening_hours`     | `str/list`  | 영업 시간 |
| `address`           | `str`       | 주소 |
| `latitude`          | `float`     | 위도 |
| `longitude`         | `float`     | 경도 |
| `timestamp`         | `str` (ISO8601) | 생성 시각 (예: `"2025-07-02T14:30:00"`)

| 문서 필드 | 설명 |
|-----------|------|
| `documents` | 장소 이름 텍스트 (예: "비눔", "마키아티 판교점" 등) |
| `ids`       | `history__UUID` 형식의 고유 ID |
---

### RecommendPlace (장소 추천 모듈)

1. 사용자 MBTI 벡터, 선호/비선호 음식, 장소/메뉴 선호 데이터 기반으로 Chroma DB에서 유사도가 높은 상위 5위 장소 리스트 반환  
2. 내부 주요 변수(요약):
   - `model`, `embedding_model`, `mbti_vector`, `vibe_vector`, `menu_vector`, `chroma_client`, `lat`, `lng`, `radius_km`, `top_k`, `like_foods`, `dislike_foods`

3. 모듈 활용:
   - `ExtractMBTIKeywords`: 사용자 MBTI 벡터 → 문장 생성
   - `CalculateScore`: 장소에 대해 개인 성향 벡터, 평균 별점, 거리, 선호 벡터 정보 등을 정규화하여 장소 추천 점수 계산
   - `haversine`: 거리 계산  
4. 추천 점수로 장소들을 정렬하여 상위 5위의 장소(식당, 카페) `result` 반환

---

### ExtractMBTIKeywords (MVP: MBTI 벡터 → 자연어 변환)
1. 4차원 MBTI 벡터를 분석하여 각 차원(E/I, S/N, T/F, J/P)에 대한 대표 성향 결정  
2. 각 차원에 대응되는 문장 생성  
3. 결과 예시:  
   - '매우 외향적이고 활발한, 다소 감각적이고 경험을 중시하는, 매우 논리적이고 사고를 중시하는, 계획적이고 절차를 중시하는/즉흥적이고 유연한 균형'

---

### CalculateScore (유사도 계산)

1. 사용자 성향 벡터와 장소 리뷰 벡터 간 유사도, 사용자 음식 선호/비선호 벡터와 장소 메뉴 벡터 간 유사도, 평균 별점, 거리에 대한 점수 계산  
2. 여러 리뷰 벡터일 경우 평균 유사도 산출  
3. 장소 추천 점수로 사용됨

---

### Haversine (거리 계산)

1. 위도, 경도를 라디안으로 변환  
2. Haversine 공식을 사용하여 사용자와 장소 간 거리 계산 (단위: 미터)  
3. `max_distance` 필터링에 활용됨

---

### mbti_projector.py (MBTI 벡터 → 문장 임베딩 공간 변환)

1. 사용자 MBTI 4차원 벡터를 입력으로 받아 768차원 문장 임베딩 벡터로 투영  
2. MLP 기반 모델 구조:  
   - `Linear → ReLU → Dropout → Linear → ReLU → Dropout → Linear`
3. PyTorch 기반 모델이며, `.pt` 파일로부터 가중치 로딩

---

## 3. 모듈 간 인터페이스 설계 (API 명세, 데이터 포맷, 통신 방식 등)

### 전체 처리 흐름 요약

```
1. Python 스크립트 실행 (ex. run_place_recommendation.py)
    └▶ 사용자 정보 로딩 (MBTI, 음식 선호도, 위도/경도 등)
    └▶ MBTIProjector: 4차원 MBTI 벡터 → 768차원 임베딩
    └▶ RecommendPlace 모듈:
        ├─ ChromaDB에서 유사 장소 검색
        ├─ SBERT 유사도 + 평점 + 거리 계산
        ├─ 엔트로피 기반 가중 평균 점수 산출
        └─ ThreadPoolExecutor로 병렬 처리
    ↓
2. 결과 저장
    ├─ MySQL: 추천 세션 및 추천 장소 저장
    └─ ChromaDB: 추천 히스토리 임베딩 저장
3. 결과 출력 (터미널 로그 또는 저장 경로 표시)
```

---

### 주요 DB 저장소

| 저장소       | 설명                             | 저장 데이터 종류 |
|--------------|----------------------------------|------------------|
| **MySQL**    | 추천 세션 및 장소 추천 내역 저장   | `PlaceRecommendationSessions`, `PlaceRecommendations` |
| **ChromaDB** | 추천 히스토리(벡터 및 메타데이터) 저장 | `vlikes_history_collections`, `mlikes_history_collections` 등 |

---

### MySQL 저장 테이블 구성

#### 1. `PlaceRecommendationSessions`

| 필드명         | 타입   | 설명               |
|----------------|--------|--------------------|
| `id`           | int    | 세션 ID (PK)       |
| `manitto_id`   | str    | 마니또 사용자 ID    |
| `manittee_id`  | str    | 마니띠 사용자 ID    |
| `week`         | int    | 주차 정보          |

#### 2. `PlaceRecommendations`

| 필드명         | 타입      | 설명                       |
|----------------|-----------|----------------------------|
| `session_id`   | int       | 추천 세션 ID (FK)          |
| `type`         | str       | 장소 유형 (`cafe` 또는 `restaurant`) |
| `name`         | str       | 장소 이름                  |
| `category`     | str       | 음식 카테고리              |
| `opening_hours`| list[str] | 운영 시간                  |
| `address`      | str       | 주소                       |
| `latitude`     | float     | 위도                       |
| `longitude`    | float     | 경도                       |

```

---

## 4. 모듈화로 기대되는 효과 및 장점 정리

### 유지보수 용이성
- 각 기능이 독립적인 모듈로 구현되어 있어, 특정 기능 수정 시 전체 서비스에 영향이 적음
- 예: `Recommend`

### 재사용성 향상
- 동일한 모듈을 다른 프로젝트나 API에서도 재사용 가능
- 예: MBTIProjector는 다른 추천 시스템에서도 사용 가능

### 테스트 및 디버깅 편의성
- 각 모듈 단위로 유닛 테스트 가능
- 오류 발생 시 해당 모듈에서 빠르게 문제 파악 가능

### 협업 효율성
- 여러 개발자가 모듈 단위로 역할 분담하여 병렬 개발 가능

---

## 5. 모듈화된 설계의 서비스 시나리오 적합성 근거 제시

### 사용자가 다양한 장소 카테고리를 요청하는 경우
- 사용자의 MBTI 성향과 장소의 리뷰 감성 유사도를 비교하여 개인 맞춤형 추천이 가능  
- 모듈화 구조 덕분에 카테고리별 세부 로직만 변경하면 범용 확장 가능

### 리뷰 데이터 추가/변경 대응
- 리뷰 처리(GetReviewEmbedding, ComputeSimilarityScore)가 분리되어 있어, 리뷰 데이터의 변화나 추가 필터링이 필요한 경우에도 유연하게 대응 가능

### 다른 입력 벡터 시스템과의 호환성
- MBTI 외에 Big Five, 사용자 클러스터링 벡터 등으로 확장 가능
- MBTIProjector 모듈만 교체하거나 병렬 사용 가능

### 실시간 처리 및 응답
- FastAPI 기반의 경량 REST 서버 구조로 실시간 응답이 가능하며, 병렬 처리 성능이 뛰어남
- 장소 탐색 시 위도, 경도 + 거리 계산(Haversine)으로 필터링 정확도 향상