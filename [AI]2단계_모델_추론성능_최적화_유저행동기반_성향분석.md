# 1.기존 모델 추론의 성능 지표 수집 및 문서화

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


# 2.식별된 성능 병목 요소 및 원인 분석

| 모델명            | 병목요소 | 주요 원인 분석 | 
|-------------------------------------------------------|------|----------|
| Gemini API| 수치 해석 한계  | 수치 추론보다 설명 생성에 집중 |
| recoilme/gemma-2-9B  | - | - |
| llama3.1_korean-8B   | 추론 지연 | 파라미터 수 및 모델 아키텍처 복잡성 | 
| llama3.2 3B   | 품질저하 + 느림 | 한국어 지원 미흡 + 응답 편향 |
| gemma-2-4b  | 정확도 분산 | 판단은 하지만 축 선택 정확도가 낮음 |
| deepseek-7b   | 품질저하 + 느림 | 한국어 지원 미흡 + 응답 편향 |
| ktdsbaseLM v0.12   | 품질저하 | 경량화로 인한 추론 능력 저하 |



# 3.적용할 최적화 기법 구체 계획 수립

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



# 4.최적화 적용 후 기대 성능 지표 정의

| 지표 항목 | 목표 수치 | 설명
| -- | -- | -- |
| Top-K 정밀도 (Precision) | 0.5 이상 | 사용자의 피드에 대해 유사 문장 Top-K를 FAISS로 검색한 결과 중, 실제로 해당 축의 MBTI 성향과 일치하는 문장의 비율 |
| Top-K 재현율 (Recall) | 0.7 이상 | 특정 MBTI 축(E/S/T/J)에 대해 실제 성향과 관련된 문장이 얼마나 검색 결과 안에 포함되었는지를 측정 |
| Average Precision (AP) | 0.6 이상 | 유저 피드에 대해 FAISS로 검색한 유사 문장들이 얼마나 상위에 잘 랭크되었는지를 평균 정밀도로 평가 |
| 의미 있는 축 변화 비율 | 75% 이상 | 유저 피드와 관련 있는 축이 주로 변화한 비율 (LLM 응답 기준) |
| 불필요한 축 변화 억제율 | 80% 이상 | 무관한 축이 함께 변한 경우를 제어한 비율 |
| 평균 추론 시간 | 5분 이하 | FAISS 검색 + LLM 추론까지 전체 평균 처리 시간 |
| GPU 사용량 (최대) | 24GB 이하 | gemma-3-4b-it 기준, A100 환경에서 최대 피크 기준 |