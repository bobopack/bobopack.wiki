## BoW 기반 Baseline Model
- 두 DB의 모든 value들을 album_id를 기준으로 카운팅한 Bag of Words 형태로 저장해, 가장 높은 카운팅을 기준으로 linkage 예측
- Going Merry Ho 와의 "Baseline" 모델 성능 비교 위함

### 모델생성
- input arguments
   - input1,2 : db1(naver)에서 db2(other)로의 linkage를 진행함
   - output : baseline model 생성 script에 의해 만들어진 json, tsv 파일의 name
   - demand1,2 : 각 db1,2에서 분석을 진행할 column을 선택하여 column filtering을 진행하게 함
      - col_name을 '::'으로 나누어 `col1::col2::col3::~` 와 같이 구분됨
- run model
   - `model_create.sh` 내 demand1,2 option 수정 (default의 경우 전체 칼럼의 밸류를 가져옴)
   - `./model_create.sh [DB1 경로] [DB2 경로] [OUTPUT 파일명(확장자 포함 X)]`

### Linkage 진행과정
1. Processing
   - DB1와 DB2를 받아 두 bsddb가 가지고 있는 value를 탐색하여, 해당하는 value를 가지는 db1_id, db2_id를 가져옴
   - json의 형태로 value를 key로, 해당하는 db1_id와 db2_id를 [db1_id_list, db2_id_list]의 형태로 value로 저장함
   - `baseline_bow_model_prcess.py` 에서 진행되는 과정

2. Creating
   - Processing 과정에서 생성된 json 파일을 input으로 그대로 받아 BoWs 방식으로 value 카운팅
   - `db1_id -> db2_id` 에서 가장 높은 카운팅을 가진 pair를 linkage 되었다고 판단함
   - `baseline_bow_model_create.py` 에서 진행되는 과정

---

## Linkage Toolkit Model
- python Record Linkage Toolkit을 이용한 모델 생성 - [link](https://recordlinkage.readthedocs.io/en/latest/index.html)
- Going Merry Ho 와의 성능 비교 위함

### 모델생성
- input arguments
   - data1,2 : db1(naver)에서 db2(other)로의 linkage를 진행함
   - alias1,2 : 각 db의 연결 대상 목록에 대한 json 형태의 목록
   - output : linkage가 진행된 tsv 형태의 output name
   - id_cols : 각 db1,2의 id를 갖는 column name1,2
      - col_name1,2를 '::'으로 나누어 `db1's_id_column::db2's_id_column` 와 같이 구분됨
   - comp_cols : toolkit에서 유사도 분석을 진행할 각 칼럼의 정보를 비교하고자 하는 column1,2와 column의 type, type에 맞는 method를 정하여 입력함
      - 하나의 비교를 진행할 column pair를 입력하기 위해서 '|'로 나눈 `type|col1|col2|method` 와 같이 구분하고, 다른 column pair들을 추가하기 위해서는 '::'로 구분지어 `col_pairs1::col_pairs2::~`와 같이 추가함
      - ex)`string|artist1|artist2|levenshtein::numeric|tracks1|tracks2::~`
      - 단, release date 칼럼은 toolkit 진행과정에서 preprocessing 과정이 필요하여 numeric으로 계산하지만 date로 input_type을 설정해주어야 함 - `::date|release1|release2`
- run model
   - `model_create.sh` 내 DATA_DIR 경로 변경
      - ID_COLS, COMP_COLS 인풋 입력
   - `./model_create.sh [DB1 파일명(확장자명 포함 X)] [DB2 파일명(확장자명 포함 X)] [OUTPUT 파일명(확장자 tsv)]`

### data 준비
- 데이터 목록
   (파일명 job에 따라 다름)
   - [DB1|DB2].db : 연결 대상 목록이 담긴 db
   - [DB1|DB2].alias.json : 연결 대상 목록에 대한 alias 목록
- db 파일 tsv로 변환
   - `modules/bsddb2tsv.sh` 내 FILEPATH 경로 변경
   - `./bsddb2tsv,sh [파일명(확장자명 포함 X]` 으로 db 변환 실행

### Linkage 진행과정
0. Preprocessing
   - 데이터 전처리 (alias json을 dataframe 형식으로 변환, data 형식 일치 등의 processing)
1. Indexing
   - blocking 진행 (<- 이부분은 기존 README.md 파일에서 복사 부탁드립니다 ㅠㅠ)
   - json 기반, 후보군 pair 생성
2. Comparing 
   - feature 별 유사도 측정 (input_type|method)
      - input_type_list : string / numeric / exact / geo / date
      - string_method_list : jaro(=default) / jarowinkler / levenshtein / damerau_levenshtein / qgram / cosine
3. Classification 
   - Unsupervised 방식의 Kmeans classifier 이용
   - 연결 pair 목록 생성 (M:N 방식)
4. Evaluation (Modeling)
   - Classification에서 연결된 pair 중, 가장 처음 link된 x->y 를 예측값으로 모델에 추가함
  