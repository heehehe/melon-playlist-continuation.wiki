### data 분할
val, test 내의 데이터 중 노래가 누락되어 있거나, 태그가 누락되어 있는 경우가 존재하여 다음과 같이 4종류로 분할
- v1 : 노래 O 태그 X
- v2 : 노래 X 태그 O
- v3 : 노래 O 태그 O
- v4 : 노래 X 태그 X

### data별 처리한 모델링 방식
- autoencoder (v1, v3 예측)
  - tag 예측 : song_tag_dict 활용
  - song 예측 : autoencoder로 압축 후 cosine similarity 적용
- khaiii (v2, v4 예측)
  - tag 예측 : khaiii를 활용하여 제목에서 태그 추출 + song_tag_dict 활용
  - song 예측 : tag_song_dict 활용
