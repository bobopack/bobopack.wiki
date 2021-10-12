### 1. 칠월 셋째주 (7/19 ~ 7/23)
- 업무 배정 
- 추후 유사도 수정 관련 데모페이지를 만들기 위한, Django 웹 프레임 워크 사용법 익힘
    - 기존 데모페이지 수정
    - 경로가 존재하지 않을 때, 에러 처리
        - 새로운 sub.html을 만들어서 에러페이지를 대체했는데, 이를 error_check라는 새로운 변수를 만들고 넘겨 해결함
- 깃헙 사용법 익히기
    - 깃헙 사용법이 익숙하지 않아, 브랜치를 이용하는 법과 관련한 여러 명령어 배움
- tmux 사용법 익히기

### 2. 칠월 넷째주 (7/26 ~ 7/30) 
- DB join의 property_link 스크립트에서, left/ right join, outer join, exist join의 기능을 유지한 채로, 두 개의 스크립트를 옵션을 추가한 하나의 파일로 합침.
    - 기존 스크립트 파악 (args의 사용 등)
    - eval 함수 비사용 권장
    - property_link_merge 라는 스크립트로 병합함
- 논문조사 배정
    - https://www.cs.utexas.edu/~ai-lab/pubs/kdd03.pdf

### 3. 팔월 첫째주 (8/2 ~ 8/6)
- 논문 정리
    - name과 record를 매칭하기 위한 방법을, 기존 스트링의 유사도를 비교하기 위한 여러 메트릭들을 이용하여 새로운 방법을 제시함
        - 그저 내용 정리가 아니고, 여기에서 전달할 포인트를 위주로 핵심 내용 정리 필요
        - 새롭게 발견한 유사도 계산 metric 들에 대한 추가 조사 배정
- DB joining 병합 스크립트를 테스팅하기 위해 테스트코드 작성
    - unittest로 혼자 테스팅코드를 만드는 것에,  이해하는데에 시간을 많이 씀
    - 파일의 외부에서 기능이 되는 함수를 불러와 테스팅하기 위해, 기존 스크립트를 함수화함
- 고잉메리호의 성능 평가를 위한 베이스라인 모델 생성
    - 베이스라인 모델 생성을 위해, 기존 디비에서 밸류들만 스트링으로 뽑아오는 스크립트를 작성함

### 4. 팔월 둘째주 (8/9 ~ 8/13)
- 단위테스트 스크립트를 통한, DB joining 기능 개선
    - 주현님 단위테스트 기반으로 기존 디비 병합 스크립트 개선
        - exist join 이 제대로 작동하지 않아 outer join과 함께 새롭게 개선
        - exit는 컴파일 자체를 종료시켜 버리기 때문에, 이를 각각의 케이스에 맞는exception으로 변경하여 오류의 종류를 확인할 수 있게 함
        - sys 모듈을 이용해 컴파일 시에 인풋/아웃풋 경로가 존재하지 않을 경우, 경로를 추가해줌
    - unittest에 대한 사용법 익힘 
        + 서버에서 함부로 삭제하지 말자 (폴더와 파일 헷갈리면 큰일난다…)
- 베이스라인 모델 생성
    - 키에 따른 removing option을 추가해서, 기존 bsddb 디비의 데이터들을 key에 따른 value만을 뽑아와 하나의 스트링으로 새롭게 저장
    - vibe album db와 bugs album db를 이용하여, 둘의 유사도를 계산
        - 기존 similarity.py의 calculate_sim을 이용하여, string간의 유사도 측정
        - 바이브 앨범 디비의 한 id를 기준으로, 유사도가 가장 높은 벅스 앨범 디비의 top3 id를 출력하는 방식의 스크립트 구현
            1. 모든 key를 포함
            2. 두 디비 각각의 칼럼 key들을 가져와서, 유사도를 계산하는데에 유효하지 않을 칼럼들을 제거하여 컴파일
        - tsv 파일로 저장하는 코드를 작성하였으나, 소요되는 시간이 너무 김
- Similarity 객체를 확인하기 위한 장고 웹데모 구현
    - 새로운 장고 프로젝트를 만들어, Similarity 객체 내에서, 각각의 기능들을 선보일 수 있는 웹데모를 만들고자 함
    - 메인 페이지에서 인풋 두 개를 선택해 유사도 분석 결과를 볼 수 있게 하고 싶었지만, 속도가 전혀 나지 않음 
        + 원하는 인풋을 입력하여 인풋 리스트에 추가하고 싶었지만, 메인 기능 구현을 위해 취소

### 5. 팔월 셋째주 (8/16 ~ 8/20)
- 베이스라인 모델 생성
    -  기존에 진행했던 베이스라인 모델 생성방식이 아닌, bag of words 기반 모델로 개선 (많은 시간의 소요)
        - bag of words 기반 베이스라인 모델은, 각 앨범 db에서 value들을 하나의 스트링으로 합쳐서 유사도 비교를 하는 것이 아닌, value와 key(id)를 스왑하여, 각 value에 일치하는 id가 있으면 카운트 +1함
            - key와 value를 스왑한 bag of word dict를 json으로 저장
            - value key 스왑 json을 가져와, value가 겹치는 id를 카운팅하여, db1_id에 따른 top3 db2_id를 뽑아 tsv 파일로 저장함
            - 결과 확인 후, db1_id 당 top1 하나의 db2_id가 매칭된 tsv 파일 생성
                - top3, top1의 tsv 파일에서, 앞선 유사도 계산에서 칼럼 필터링한 tsv 생성
    - 생성한 모델의 성능 평가 진행
        - 바이브 앨범과 벅스 앨범을 링크하는데에, 모델이 예측하기 힘든 평가 셋을 준비하여, 모델 평가에 이용함 (지도학습 기반)
            - confusion matrix 기반 recall, precision 등 성능 지표 시각화
            - baseline model / filtered baseline model / Going Merry Ho의 세 가지 모델
- Similarity 객체 장고 웹데모 구현
    - 속도가 계속 나지 않음
- 주피터랩 서버 사용법 정리
    - confusion matrix 시각화 이용

### 6. 팔월 넷째주 (8/23 ~ 8/27)
- bag of words 기반 베이스라인 모델 생성 & 평가
    - 베이스라인 모델에서, 칼럼 필터링한 모델이 더 좋지 않은 결과를 보이지 못하는 원인에 대한 분석 진행
        - 생성한 모델을 인풋 데이터로 인식해서, python scikit learn 이용하여 모델을 새로 만들어 평가하려 했으나, 잘못된 방법이었음
        - 평가 데이터셋 기반, 모델 예측값의 데이터 확인
            - 임계값의 설정 없이 top1 밸류 카운팅을 link하는 기존 모델이 갖고 있는 문제점을 확인
            - 임계값 추가의 필요
    - (Top1 mean | Top1,2,3 mean of mean | Top1 median)의 세 가지 기준의 임계값 설정 후, 임계값보다 낮은 값을 blocking한 베이스라인 모델 재 평가
        - 기존 데이터셋 평가 결과, 칼럼 필터링 모델과 일반 모델의 성능이 동일하게 나옴
            - 데이터셋의 부족 & 추가 필요
- 8/27 금요일 그린팩토리 출근 + 점심 회식
    - 다음 회의 전, 완료 사항 정리 
        - 베이스라인 모델 데이터 추가 
        - 데모페이지 프로토타입 완성

### 7. 팔월 다섯째주, 구월 첫째주 (8/30 ~ 9/3)
- bag of words 기반 베이스라인 모델 재생성 & 평가
    - 데이터셋 추가를 위해 칼럼필터링 / 논필터링 모델의 예측값이 다른 데이터 확인 중, bag of words 기반 모델의 스트링 밸류 정규화 시에 특수문자로만 이루어져 있는 입력값은 None을 리턴하여, None끼리 모두 매칭되는 문제를 발견
        - 데이터셋 추가를 멈추고, 이 문제를 해결하는 스크립트를 추가 후, 베이스라인 모델 재생성
    - 재생성된 모델 기반, 모델 분포 분석 (임계값 설정, coverage 확인)
        - 두 모델의 예측값이 다른 데이터 기반, 평가 데이터셋 추가
        - 추가 데이터셋 기반, 모델 재평가 진행
            - 평가 결과 / 시사점 정리
            - 깃헙 baseline_model_creating 브랜치에 추가 및 추가 데이터셋 정리
- 유사도 객체 데모페이지 구현
    - 데모페이지 프로토타입 완성 이후, 유저 친화적 개선점 정리
        - 분석하고자 하는 인풋만 추가하여, 인풋의 타입에 맞는 여러 함수들의 결과를 한 눈에 확인 / 비교 가능하게
        - 인풋의 디폴트 타입은 메리호가 제공하는 type guessing에 따름, 아닌 경우 선택 가능하게
    - 데모페이지 완성 & 추가 개선점 정리
        - 유저 친화적 개선점 기반, 데모페이지 완성
            - Django request.GET / POST 사용
            - Html form의 input text, radio, select 등 사용법
            - Html div, table, graph / django template의 java script 사용법
        - 추후 사용시에 hard coding을 피하기 위한, 추가 개선점
            - 유사도 분석 인풋 값이 페이지 내에서 저장되어, 사용한 값을 재사용 가능하게
            - 인풋 타입별, 사용되는 함수를 하드코딩으로 함수명을 추가하는 것이 아닌, 자동으로 인식하여 추가할 수 있게
                - python decorator와 __qualname_ 이용

### 8. 구월 둘째주 (9/6 ~ 9/9) 
**- 9/10 금요일, 대전 내려오기 연차**
- 파이썬 오픈소스 linkage toolkit을 이용한 추가 모델 생성
   - Linkage Toolkit 기존 희선님 스크립트 기반으로 파악 (이해하는데 시간이 좀 걸림)
      - +) Python Record Linkage Documents - [Link](https://recordlinkage.readthedocs.io/en/latest/about.html)
   - Linkage Toolkit 이용 스크립트 작성 & 모델 생성
      - linkage toolkit은 연결하고자 하는 두 db를 pandas로 받아 linking하는데, bsddb db 파일에서 pandas로 정리하는 과정이 필요함 (기존 bsddb2tsv.sh 스크립트 사용 권장)
      - 기존 희선님은 bsddb -> json -> tsv 형식으로 바꿔주는 bsddb2tsv.sh 코드를 이용했는데, 이 쉘파일이 가지고 있는 db 파일에 적용이 안됨 (후에 알고보니 python2의 버전 문제였음)
      - 희선님께 도움 요청 후, 일단은 먼저 기존 사용한 데이터를 받아 툴킷 모델 생성 예정
- 유사도 객체 데모페이지 구현
   - UI 피드백 수정
      - default를 "guess" 대신, "---"으로 바꾸어서 혼동 주지 않기
      - 복잡한 결과 제시 대신에, 하나의 테이블로 정리하여 나타내기
   - 추후 사용시에 hard coding을 피하기 위한, 추가 개선점
      - 인풋 타입별로 사용되는 함수를 하드코딩으로 함수명을 추가하는 것이 아닌, 자동으로 인식하여 추가할 수 있게 - (python decorator와 qualname 이용)
      - 하나의 유사도 점수만 보여주는 것이 아니라, 인풋 타입에 맞는 가능한 모든 경우에서 결과를 비교하는 것을 목표로 하기 때문에 테이블에 possible functions 으로 가능한 메트릭에 대한 결과를 정리

### 9. 구월 셋째주, 넷째주 (9/13 ~ 9/16, 9/24) 
**- 9/17 금요일, 백신 공가 + 9/20 ~ 9/22 추석 + 9/23 네이버 창립기념일**
- 잡설
   - 휴일이 많아지니 속도가 조금 더뎌짐 (집중 잘 안됨)
   - 연휴에 일을 조금 함, 툴킷 결과를 급하게 뽑아냄
   - 9/23에 출근해서 일하다가 툴킷 관련해서 뒤늦게 희선님한테 질문했는데, 알고보니 창립기념일
- 유사도 객체 데모페이지 구현
   - 추후 사용시에 웹데모에서 스크립트를 수정하지 않고도 변경사항을 반영하여 출력할 수 있게 개선
      - similarity.py 스크립트 내에, func_name_decorater라는 데코레이터를 추가해, calculate_sim 등의 유사도 객체 내에 함수로 점수 산출 후에 get_func_name 을 이용하면 유사도 함수의 이름을 가져올 수 있음
      - 추가로, 유사도 객체 init에 self.FUNCTION_GROUP 의 dict를 선언해두어서, 인풋의 타입이 속해있는 카테고리 내에서 가능한 다른 함수들에 대해 유사도 값을 계산함
      - 또한 가능한 계산 결과에 따라 웹 데모 테이블이 인풋의 크기에 반응하여 조정됨
      - +) 현재는 Soft-TFIDF, Monge-Elkan 두 가지의 함수명만 스크립트에 추가해두었는데, 객체 내에서 함수의 이름(ex. get_soft_tfidf_score)과 self.FUNCTION_GROUP에 함수명을 추가만 해준다면 자동적으로 웹데모에 추가가 가능한 결과를 보여줌
- linkage toolkit을 이용한 추가 모델 생성
   - 기존 bsddb2tsv.sh 의 스크립트를 이용하여, bsddb db를 tsv 파일로 formatting
      - 희선님께 bsddb2tsv.sh 사용 질문드리고, 기존 python2로 작동되던 부분 python3로 수정 완료
   - record linkage 툴킷 기반 linkage 모델 구현
      - 기존 희선님 스크립트에서는 (가수명, 앨범 출시일자, 트랙수)의 세 가지 항목을 기준으로 linkage를 적용했는데, 이전에 baseline 모델에서 이용한 칼럼 필터링했던 정보들을 적용해 (앨범명, 트랙들의 제목)의 정보를 추가하여 linkage를 적용
         - 각 칼럼 별로 리턴하는 score의 단순 합 기준, top1 db를 link 되어있다고 판단
         - vibe_id + \t + 모델이 예측한 bugs_id 를 기준으로 linkage toolkit 모델의 예측 결과를 tsv 파일로 저장
         - +) 파이썬 코드로 코드 정리 필요
   - Record Linkage Toolkit 기반 생성 모델 평가
      - 이전 baseline 모델에서 적용했던 평가데이터 이용
      - 약 250개 중 125개의 테스트데이터에 대한 단순 결과는 이전 baseline 모델 결과보다 좋게 나왔지만, 툴킷으로서의 효율이 있는지?
   - 툴킷 모델 생성 방법에 대한 여러 고민
      - 기존 3 columns 방식 vs 앨범명, 트랙 제목을 더한 5 columns 방식 중 어떤 것이 높은 성과를 보일지
      - 다섯가지 메트릭의 결과를 단순히 더한 score를 기준으로 link를 판단하는데, 이것의 의미
      - -> 기존 희선님이 사용하던, 툴킷 내에 unsupervised 방식을 채택할까?
      - string 비교 메트릭을 디폴트인 레벤슈타인에서 다른걸 사용할지
   - +) 파이썬 코드로 코드 정리 필요

### 10. 구월 다섯째주, 시월 첫째주 (9/27 ~ 10/1)
**- 9/30 목요일, 졸업앨범 연차**
- 유사도 객체 데모페이지 구현
   - 유사도 분석 metric 추가 (기존 분석했던 논문 기반)
      - python string matching 이라는 모듈을 찾아, 논문에서 나왔던 soft-tfidf, monge-elkan, jaro-winkler의 스트링 비교 함수를 데모에 추가 -> [Module Link](https://anhaidgroup.github.io/py_stringmatching/v0.4.x/index.html)
   - monge-elkan과 jaro-winkler는 edit distance 기반 메트릭
   - Soft-tfidf는 tfidf에 edit distance 기반 metric을 더한 hybrid function에 속함
      - 선언 시에, threshold와 이에 맞는 secondary sim_func을 대입해주어야 함 
         - +) 인풋 corpus1/ corpus2에서, edit_distance 기반 sim_func을 통해 나온 결과가 threshold를 넘으면, matching 되어 있다고 판단하고 이에 대해 soft-tfidf를 진행함
            - 인풋을 corpus로 넣어주어야 해서, string을 tokenizing하는 과정이 필요 (whitespace, qgram, delimiter)
         - +) 조사 논문에서는, jaro-winkler와 threshold 0.9를 사용했지만, 디폴트인 jaro와 threshold 0.5를 사용함
   - UI 피드백 개선사항 반영
   - 현재 데모 표현 방식에 대한 확인
- linkage toolkit을 이용한 추가 모델 생성
   - 주현님께 새로운 db, alias 데이터와 평가 데이터를 받아, linkage toolkit과 baseline model에서 모델 재생성 & 평가 진행
      - str 비교 메트릭 default = levenshtein을 이용
         - [‘jaro’, ‘jarowinkler’, ‘levenshtein’, ‘damerau_levenshtein’, ‘qgram’, ‘cosine’, ‘smith_waterman’, ‘lcs’]
      - bsddb2tsv.sh를 통해 db에서 tsv로 바뀐 데이터를 alias와 함께 받아, tsv로 모델을 생성하는 toolkit model 생성 파이썬스크립트 정리 
         - toolkit 내에 unsupervised classifier로 제공하는 k-means classifier 기반 스크립트 정리
   - Record Linkage Toolkit 기반 생성 모델 평가
      - 새로운 데이터 : vibe/ bugs 각각 18,391/ 76,247의 db id length | 5,010개 테스트데이터 
      - toolkit 모델의 k-means classifier에서는 (앨범명, 트랙들 제목)을 추가한 결과와/ 추가하지 않은 결과 모두 동일한 linkage 결과를 보여, 5 columns 기준 한 개의 모델로 정리
         - +) k-means classifier에서 vibe_id 하나당 bugs_id 여러개를 linkage 진행하는 경우가 있어, 두 가지의 경우로 모델 생성을 나눔
            (1) Normal : 제일 먼저 link된 bugs_id를 에측값으로 모델에 추가 
            (2) Adjusted : 여러개의 bugs_id 값을 리스트로 예측값을 넘겨, 리스트에 포함되어 있으면 리스트 인덱스와 함께 예측했다고 판단 
      - 새로운 데이터 기반, 기존 베이스라인 모델/ 필터링된 베이스라인 모델을 새로 생성하여 새롭게 평가
         - 모든 모델이 예상보다 너무 높은 결과를 가짐 (우상향임을 감안해도, 유의미하지 않은 차이)
         - 이 원인에 대한 분석 필요

### 11. 시월 둘째주 (10/5 ~ 10/8)
**- 10/4 월요일, 개천절 대체공휴일**
- 유사도 객체 데모페이지 구현
   - 피드백 개선사항 최종 수정
      - 기존 데코레이터가 마지막으로 들린 함수명을 가져오는 대신에, 들린 모든 함수명을 글로벌 리스트에 저장
         - score를 가져오기 전에, 글로벌 리스트를 초기화(재선언)하는 reset_func_list 함수를 사용해야 함
      - 함수명을 저장한 글로벌 리스트 기반으로, 데모에 적절한 이름을 띄울 수 있게 세부 스크립트 수정
   - 이슈에 최종 내용정리 필요
- 파이썬 오픈소스 linkage toolkit을 이용한 추가 모델 생성
   - 고잉메리호 예측 데이터를 주현님께 받아 테스트데이터 기반 평가 진행 & 결과 정리
   - 각 linkage 모델들의 차이가 유의미하지 않은 원인에 대한 분석
      - 베이스라인 모델의 경우에는, 기존 구현시에는 threshold를 적용했던 것과는 별개로 value가 2개 내지 3개가 겹치는 top1 id들도 link가 잘 이루어짐
         - 어느정도 평가데이터 자체의 특수성이 존재
      - 기존 5,010개의 테스트데이터 중, True = 4,947 / False = 63 의 데이터를 가지고 있었음
         - confusion matrix에서도 확인할 수 있듯, 너무 true 한 데이터가 많아 지표가 true 쪽으로 너무 치우쳐짐
         - false 데이터의 추가 필요
      - 80개의 데이터 추가 -> 총 5,090개 데이터에서, True = 4,974 / False = 116
         - 추가된 데이터가 크지 않고 속하지 않는 경우도 많아, 평가 결과에 큰 변화가 일어나지는 않음
      - 그렇다면, 아예 기존 데이터를 사용해보는건 어떨지?
   - 스크립트 github push 필요
   - 이슈에 최종 내용정리 필요

### 12. 시월 셋째주 (10/12 ~ 10/15)
**- 10/11 월요일, 한글날 대체공휴일**
- 10/13 수요일, 인턴 성과발표회
- 10/14 목요일, 점심 팀 회식
- 10/15 금요일, 인턴 마지막날 / 기기 반납 위해 출근..?