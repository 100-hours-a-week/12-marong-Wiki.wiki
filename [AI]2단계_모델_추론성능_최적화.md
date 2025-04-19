# 1.기존 모델 추론의 성능 지표 수집 및 문서화
## joy
### 동일한 사용자 피드 "나는 친구들이랑 노는게 재밌어" 입력 후, 아래 5개 모델의 MBTI 4축 (E, S, T, J) 예측 결과를 비교
### 프롬프팅 기반 모델 비교표

| 모델명            | 추론시간 | 의미있는 축(E) 변화 | 불필요한 축 변화 |
|-------------------------------------------------------|------|----------|--------|
| Gemini API| 약 7초  | 있음  | 거의없음 | 
| recoilme/gemma-2-9B  | 약 1분  | 있음 | 있음 | 
| llama3.1_korean-8B   | 약 5분  | 있음 | 없음 | 
| llama3.2 3B   | 약 23분 | 없음 | 있음 |
| gemma-2-4b  | 약 2분 | 없음 | 있음 |
| deepseek-7b   | 약 4분 | 없음 | 없음 | 
| ktdsbaseLM v0.12   | 약 1분 20초 | 없음 | 없음 | 

| Gemini API | recoilme/gemma-2-9B | llama3.1_korean-8B   |   llama3.2 3B   |
|:-------:|:-------:|:-------:|:-------:|
| <img width="128" alt="image" src="https://github.com/user-attachments/assets/72668b09-1af5-40ab-8a42-5816385d7b5d" /> | <img width="141" alt="image" src="https://github.com/user-attachments/assets/d14d5b34-4dfd-4261-bdad-a7a038d73ae5" /> | <img width="145" alt="image" src="https://github.com/user-attachments/assets/84cfdcb0-836a-429a-bbcc-a218f08c4b71" /> | <img width="146" alt="image" src="https://github.com/user-attachments/assets/dfc45e9f-70f9-48c8-bc78-34c63aef0073" /> |

| gemma-3-4b | deepseek-7b |  ktdsbaseLM v0.12   |
|:-------:|:-------:|:-------:|
| <img width="135" alt="image" src="https://github.com/user-attachments/assets/83356911-5dc8-4cb6-b902-67f6c487c2e6" /> | <img width="141" alt="image" src="https://github.com/user-attachments/assets/b378b983-2c38-4c05-8f34-e2809ff0fe44" /> | <img width="128" alt="image" src="https://github.com/user-attachments/assets/f3c6ca44-dcb9-4e35-9876-28e03bc3f995" /> |


## aiden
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
## joy
| 모델명            | 병목요소 | 주요 원인 분석 | 
|-------------------------------------------------------|------|----------|
| Gemini API| 수치 해석 한계  | 수치 추론보다 설명 생성에 집중 |
| recoilme/gemma-2-9B  | - | - |
| llama3.1_korean-8B   | 추론 지연 | 파라미터 수 및 모델 아키텍처 복잡성 | 
| llama3.2 3B   | 품질저하 + 느림 | 한국어 지원 미흡 + 응답 편향 |
| gemma-2-4b  | 정확도 분산 | 판단은 하지만 축 선택 정확도가 낮음 |
| deepseek-7b   | 품질저하 + 느림 | 한국어 지원 미흡 + 응답 편향 |
| ktdsbaseLM v0.12   | 품질저하 | 경량화로 인한 추론 능력 저하 |

## aiden
- 초기 MVP 단계에서 데이터셋 수집의 한계로 인한 사용자에게 개인화된 서비스 제공의 어려움
- 사용자의 MBTI와 더불어 좋아하는 음식, 싫어하는 음식, 취미, 기타 행동 기반 요소(예시: 해당 장소 방문 횟수, 유사 성향의 사용자가 방문하는 장소 등)에 대한 데이터 부재




# 3.적용할 최적화 기법 구체 계획 수립
## joy
### 선정 모델
- recoilme-gemma-2-9B
- google/gemma-3-4b (최종 채택 예정)
- ktdsbaseLM (성능은 좋지 못했지만 비교한 모델중 가장 "경량화된", "한국어모델" 이기에 RAG 과정에 채택)

### RAG 생성 후 성능 비교 (FAISS + MiniLM 기반)
| 모델명            | 평균 추론 시간  |의미있는 축 변화|불필요한 축 변화|GPU 예약 메모리|
|-------------------------------------------------------|------|----------|--------|--------|
| recoilme-gemma-2-9B| 약 1분 | 있음 |있음|38792.58 MB |
| google/gemma-2-4b  | 약 1분 | 있음 | 있음 |22380.0 MB|
| ktdsbaseLM  | 약 1분 | 없음 | 없음 |16474.0 MB|

| recoilme-gemma-2-9B | google/gemma-3-4b | ktdsbaseLM  |
|:-------:|:-------:| :-------:|
| <img width="131" alt="image" src="https://github.com/user-attachments/assets/27b3cbe6-beef-4155-8773-f147972941a0" /> | <img width="136" alt="image" src="https://github.com/user-attachments/assets/580fabaf-93e6-4976-a07e-18c15b629f44" /> | <img width="155" alt="image" src="https://github.com/user-attachments/assets/18b3fd24-e6f1-4da9-99ba-978fd52c15bb" /> |


> GPU 사용률과 성능 모두 고려해 google/gemma3-4b 채택


### 추후 계획
- 의미있는 축 1개 위주로 변경되도록 조정하고, 나머지 축은 기존 점수에서 큰 변화 없도록 미세조정되는 방식 도입


## aiden
### 추가 데이터 수집
- 1차적으로 '판교역' 주변 식당과 카페의 상호명, 주소, 판매 음식, 영업 시간, 별점, 리뷰 데이터 수집 예정
- '판교역' 인근에서 확장하여 경기도 성남시, 서울특별시 내 데이터를 수집하는 것으로 확장 예정

### 개인화된 서비스 제공을 위한 Rule 기반 Model에서 Deep-Learning Model로 고도화
- 현재 Model은 MBTI 임베딩 벡터와 리뷰 기반 분위기 임베딩 벡터의 코사인 유사도, 해당 식당의 평균 별점, 해당 식당까지의 거리를 가중치를 적용하여 환산한 Rule 기반 Model
- 하지만 이는 사용자에게 개인화된 맞춤 장소를 추천하는 데 한계가 있으며, 사용자 선호를 더욱 비선형적으로 추론하기 위해서 Deep-Learning 기반 Model이 필요함
- 따라서 상기 계획에서 제안된 데이터 수집 상황에 따라 Deep-Learning 기반 Model이 원활하게 적용될 수 있다고 판단되면 Model 전환 예정





# 4.최적화 적용 후 기대 성능 지표 정의
## joy

| 지표 항목 | 목표 수치 | 설명
| -- | -- | -- |
| Top-K 정밀도 (Precision) | 0.5 이상 | 사용자의 피드에 대해 유사 문장 Top-K를 FAISS로 검색한 결과 중, 실제로 해당 축의 MBTI 성향과 일치하는 문장의 비율 |
| Top-K 재현율 (Recall) | 0.7 이상 | 특정 MBTI 축(E/S/T/J)에 대해 실제 성향과 관련된 문장이 얼마나 검색 결과 안에 포함되었는지를 측정 |
| Average Precision (AP) | 0.6 이상 | 유저 피드에 대해 FAISS로 검색한 유사 문장들이 얼마나 상위에 잘 랭크되었는지를 평균 정밀도로 평가 |
| 의미 있는 축 변화 비율 | 75% 이상 | 유저 피드와 관련 있는 축이 주로 변화한 비율 (LLM 응답 기준) |
| 불필요한 축 변화 억제율 | 80% 이상 | 무관한 축이 함께 변한 경우를 제어한 비율 |
| 평균 추론 시간 | 5분 이하 | FAISS 검색 + LLM 추론까지 전체 평균 처리 시간 |
| GPU 사용량 (최대) | 24GB 이하 | gemma-3-4b-it 기준, A100 환경에서 최대 피크 기준 |

## aiden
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