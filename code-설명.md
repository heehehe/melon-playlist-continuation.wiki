### 기본 함수 code
- basic_utils.py : 데이터 입출력 및 전처리 관련 기본 함수
- modeling_utils.py : 모델링 관련 기본 함수

### 전처리 code
- preprocess_utils.py : train, val, test 압축
- pivot_utils.py : autoencoder 위한 song*id matrix 생성

### 모델링 code
- modeling_autoencoder.py : 오토인코더를 이용한 song 추천
- modeling_cosinesim.py : 코사인 유사도를 이용한 song 추천
- modeling_khaiii.py : 형태소 분석기 khaiii를 이용한 플레이리스트 제목에서 tag 추천

### 결과물 생성 code
- make_result.py : 결과물 제출 형식으로 생성
