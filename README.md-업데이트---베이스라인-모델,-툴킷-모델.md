## BoW 기반 Baseline Model
- 두 DB의 모든 value들을 album_id를 기준으로 카운팅한 Bag of Words 형태로 저장해, 가장 높은 카운팅을 기준으로 linkage 예측
- Going Merry Ho 와의 "Baseline" 모델 성능 비교 위함

### 모델생성


---

## Linkage Toolkit Model
- python Record Linkage Toolkit을 이용한 모델 생성 - [link](https://recordlinkage.readthedocs.io/en/latest/index.html)
- Going Merry Ho 와의 성능 비교 위함

### 모델생성

### data 준비
- 데이터 목록
   (파일명 job에 따라 다름)
   - [DB1|DB2].db : 연결 대상 목록이 담긴 db
   - [DB1|DB2].alias.json : 연결 대상 목록에 대한 alias 목록
- db 파일 tsv로 변환
   - `modules/bsddb2tsv.sh` 내 FILEPATH 경로 변경
   - `./bsddb2tsv,sh [파일명(확장자명 포함 X]` 으로 db 변환 실행

### Linkage 진행 과정
0. Preprocessing
   - 데이터 전처리 (alias json을 dataframe 형식으로 변환, data 형식 일치 등의 processing)
1. Indexing
   - blocking 진행 (<- 이부분은 기존 README.md 파일에서 복사 부탁드립니다 ㅠㅠ)
   - json 기반, 후보군 pair 생성
2. Comparing 
   - feature 별 유사도 측정 (input_type|method)
      - ex1) string | default = jaro / jarowinkler / levenshtein / damerau_levenshtein / qgram / cosine
      - ex2) numeric / exact / geo / date
3. Classification 
   - Unsupervised 방식의 Kmeans classifier 이용
   - 연결 pair 목록 생성 (M:N 방식)
4. Evaluation (Modeling)
   - Classification에서 연결된 pair 중, 가장 처음 link된 x->y 를 예측값으로 모델에 추가함
  