## 📍 repository
- `12-marong-post`: 피드기반 성향분석
- `12-marong-place`: 장소추천
- `12-marong-nic`: 닉네임 생성
- `12-marong-mission`: 미션 생성
- `12-marong-matching`: 매칭

## 📍 chromaDB 설정
### 가상환경 설정
`source place/bin/activate`

### place 기준 로컬 ChromaDB 실행
`cd 12-marong-AI-place``cd v2`

`python3 scripts/run_chroma.py`

## 📍 원하는 가상환경
### 가상환경 생성
`virtualenv (가상환경 이름)`
- post: `post-env`
- place: `place`
- mission: 
- nic: 
- matching

### 가상환경 실행
ex. `source post-env/bin/activate`

## 📍 라이브러리 설치 및 실행
`pip install -r requirements.txt`

## 📍 실행
> .env 입력되어있다고 가정

`python3 main.py`


