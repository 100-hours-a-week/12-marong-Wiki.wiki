# 1.기존 모델 추론의 성능 지표 수집 및 문서화

MBTI 키워드 벡터 및 분위기 벡터 임베딩 후, 아래 4개 모델의 학습 결과를 비교함<br>평점이 높아질 수록 두 벡터의 유사도는 높게, 낮을 수록 두 벡터의 유사도가 낮아지도록 학습함<br>최적 평균 손실과 임베딩 벡터 공간 차원을 고려할 때 손실이 가장 낮고 차원 수가 비교적 적은 'snunlp/KR-SBERT-V40K-klueNLI-augSTS' Model을 초기 MVP에서 사용할 임베딩 모델로 선정

| 모델명            | 평균 학습 시간 | 최적 평균 손실(Optimal Avg Loss)     |학습 양상|임베딩 벡터 공간 차원|GPU 예약 메모리|
|-------------------------------------------------------|------|----------|--------|--------|--------|
| snunlp/KR-SBERT-V40K-klueNLI-augSTS| 약 1분 | 0.1148   |최적의 Avg Loss 값으로 적절하게 수렴|768|2.3GB|
| unsloth/llama-2-7b-bnb-4bit        | 약 1분  | 0.1153  | 최적의 Avg Loss 값으로 적절하게 수렴 |4096|7.2GB|
| google/gemma-2b-it   | 약 1분 | 0.1291 |최적의 Avg Loss 값으로 적절하게 수렴|2048|5.0GB|
| sentence-transformers/all-MiniLM-L6-v2        | 약 1분 | 0.1291   | 최적의 Avg Loss 값으로 적절하게 수렴  |384|1.2GB|

<br>

| Model 1 | Model 2 |
|:-------:|:-------:|
| <img src="https://github.com/user-attachments/assets/7c024daf-d3f3-4f0b-a0bb-2dc137367161" width="240" height="150" /> | <img src="https://github.com/user-attachments/assets/bfe3dc91-7aef-4898-a5a1-564795b047b8" width="240" height="150" /> |
| **'snunlp/KR-SBERT-V40K-<br>klueNLI-augSTS'** | **'unsloth/llama-2-7b-<br>bnb-4bit'** |

| Model 3 | Model 4 |
|:-------:|:-------:|
| <img src="https://github.com/user-attachments/assets/ef22729f-d666-4a59-a36f-3746e616a9a3" width="240" height="150" /> | <img src="https://github.com/user-attachments/assets/0d6df353-616e-40fb-bbed-3d916e9e195e" width="240" height="150" /> |
| **'google/gemma-2b-it'** | **'all-MiniLM-L6-v2'** |




# 2.식별된 성능 병목 요소 및 원인 분석


- 초기 MVP 단계에서 데이터셋 수집의 한계로 인한 사용자에게 개인화된 서비스 제공의 어려움
- 사용자의 MBTI와 더불어 좋아하는 음식, 싫어하는 음식, 취미, 기타 행동 기반 요소(예시: 해당 장소 방문 횟수, 유사 성향의 사용자가 방문하는 장소 등)에 대한 데이터 부재




# 3.적용할 최적화 기법 구체 계획 수립

### 추가 데이터 수집
- 1차적으로 '판교역' 주변 식당과 카페의 상호명, 주소, 판매 음식, 영업 시간, 별점, 리뷰 데이터 수집 예정
- '판교역' 인근에서 확장하여 경기도 성남시, 서울특별시 내 데이터를 수집하는 것으로 확장 예정

### 개인화된 서비스 제공을 위한 Rule 기반 Model에서 Deep-Learning Model로 고도화
- 현재 Model은 MBTI 임베딩 벡터와 리뷰 기반 분위기 임베딩 벡터의 코사인 유사도, 해당 식당의 평균 별점, 해당 식당까지의 거리를 가중치를 적용하여 환산한 Rule 기반 Model
- 하지만 이는 사용자에게 개인화된 맞춤 장소를 추천하는 데 한계가 있으며, 사용자 선호를 더욱 비선형적으로 추론하기 위해서 Deep-Learning 기반 Model이 필요함
- 따라서 상기 계획에서 제안된 데이터 수집 상황에 따라 Deep-Learning 기반 Model이 원활하게 적용될 수 있다고 판단되면 Model 전환 예정





# 4.최적화 적용 후 기대 성능 지표 정의

- 상위 K개 정밀도(Top K Precision): 모델이 추천한 상위 K개 중 실제로 사용자가 좋아한(클릭, 좋아요, 찜, 방문 리뷰 등) 장소가 몇 개나 포함되었는지를 평가
- 상위 K개 재현율(Top K Recall): 사용자가 좋아한 장소 중 모델이 추천한 장소가 몇 개나 포함되었는지를 평가
- AP(Average Precision): 모델이 추천한 항목 중에서 사용자가 좋아한 장소가 얼마나 위에 잘 나왔는지 평균낸 값
### Average Precision(AP) 계산 예시
#### 가정
- 유저 A에게 5개 장소 추천: `["a", "b", "c", "d", "e"]`
- 유저 A가 실제 좋아한 장소: `["b", "e"]`

| k | 장소 | rel(k) | P(k) = 정밀도 k | 누적합 |
|---|--------|--------|------------------|--------|
| 1 | `"a"`  | 0      | 0 / 1 = **0.00** | 0.00   |
| 2 | `"b"`  | 1      | 1 / 2 = **0.50** | 0.50   |
| 3 | `"c"`  | 0      | 1 / 3 = **0.33** | 0.50   |
| 4 | `"d"`  | 0      | 1 / 4 = **0.25** | 0.50   |
| 5 | `"e"`  | 1      | 2 / 5 = **0.40** | 0.90   |

- `rel(k)` : k번째 항목이 실제 관련(relevant) 항목이면 1, 아니면 0  
- `P(k)` : 추천 리스트 상위 k개까지 중 사용자가 좋아한 항목의 비율