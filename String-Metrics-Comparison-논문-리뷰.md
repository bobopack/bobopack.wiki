### "A Comparison of String Metrics for Matching Names and Records"
논문 링크 : https://www.cs.utexas.edu/~ai-lab/pubs/kdd03.pdf

#### Abstract
본 논문은 names과 record를 매칭하는 방법을 다루는 오픈소스 자바 툴킷에 대해 서술함.

-> entity name을 매칭하는 다양한 string distance function을 포함함.

* edit-distance metrics
* fast heuristic string comparators 
* token-based distance metrics
* hybrid methods

이를 기반으로 하는 레코드-매칭 알고리즘들을 이용한 결과를 제시한다.

#### Introduction
이전 실험에서는, 엔티티 이름의 일치와 클러스터링에 대해서 여러 string distance들을 비교했음,

-> 기존의 방법 외에도 코사인 유사도와 Jaro-Winkler의 hybrid 방법을 포함해서 새로운 방법들을 제시함.

(개별 스트링을 매칭하는 이전 실험에 대해 검토한 후, 구조화된 레코드로 툴킷을 확장하는 몇 가지의 실험에 대해 소개한다.

### The SecondString Toolkit

#### Overall Architecture
SecondString은 name-matching methods의 오픈소스 툴킷, 이를 구성하는데 distance function이 기초가 됨.

> **distance function : s,t -> r** _(smaller r means greater similarity btw s and t)_

SecondString이 learnable distance function을 서포트하도록 디자인되어, distance function을 만들기 위한 distance function learner가 존재하고, 이것은 두 가지의 방법으로 학습된다.
1. **string observation - 일치시킬 스트링의 분포를 관찰**
2. **active learning (distance function teacher)** - 라벨되지 않은 스트링들을 매칭시키는 과정에서, learner가 teacher에게 쿼리를 하여 라벨링함 -> 실험 환경에서는 pre-labeled set을 이용하여 쿼리에 답하지만, 현실에서는 사용자가 답하게 됨.

*** SecondString은 learning을 위해 설계되었지만, 단순한 non-adaptive matching의 방법들도 지원한다.

#### Implemented Distance Function
SecondString은 많은 non-adaptive distance function을 제공함.


* edit-distance
  * Levenstein distance
  * Monge-Elkan distance
  * well-tuned Smith-Waterman distance 
  * Jaro metric (widely used in record-linkage) 
  * +) Winkler variant modifies it

<img width="400" alt="스크린샷 2021-08-04 오후 2 04 05" src="https://media.oss.navercorp.com/user/25774/files/eceb1c80-f606-11eb-9a0e-5a55cc00d380">

* token-based distance
  * Jaccard similarity
  * TFIDF (or cosine similarity)
  * +) Jensen-Shannon distance with smoothing methods
  * +) simplified Fellegi and Sunter's methods

* hybrid methods (= token-based + string-based)
  * SoftTFIDF - similar tokens are considered in S*T (* 논문 식 참조)

:<img width="530" alt="스크린샷 2021-08-05 오후 4 09 23" src="https://media.oss.navercorp.com/user/25774/files/06d92f00-f608-11eb-9b9a-b8b5b789e327">
\
<img width="470" alt="스크린샷 2021-08-05 오후 4 10 20" src="https://media.oss.navercorp.com/user/25774/files/10fb2d80-f608-11eb-9c09-61f0f199c2a2">

#### Experiments with SecondString
위에서 다룬 distance function의 결과를 보여줌. 사용된 데이터셋은 총 11개. 

<img width="340" alt="스크린샷 2021-08-05 오후 4 18 18" src="https://media.oss.navercorp.com/user/25774/files/d940b580-f608-11eb-97c8-e7778f93a8a6">

```
< Performance >
* edit-distance : (1)Monge-Elkan
* token-based   : (1)TFIDF
* hybrid        : (1)SoftTFIDF 
```
<img width="1028" alt="스크린샷 2021-08-05 오후 4 18 26" src="https://media.oss.navercorp.com/user/25774/files/ed84b280-f608-11eb-9239-6e4d306d9a24">

-> distance function들의 결과를 기반으로, 몇 가지의 방법을 콤바인하는 learning scheme을 사용함. 

Monge-Elkan, Jaro-Winkler, TFIDF, SFS, SoftTFIDF의 점수를 feature vector로 사용하여, 이를 SVM classifier에 학습시킴. 

-> 결과는 기존의 단일 결과에서 조금 향상된 정도. 또한, SoftTFIDF는 특히 사용하기 위해서 라벨링된 트레이닝 데이터가 필요

### Record Matching

#### Extending the Architecture
Secondstring은 스트링을 재계산하는 퍼포먼스의 문제를 피하기 위해서, string wrapper를 이용함. 또한 레코드 매칭을 위해 multi-string wrapper를 도입하였음. (wrapper가 스트링을 콤마와 같은 특정한 기준을 이용해 서브-필드로 나눈다.)

추가로, 각각의 필드에 접근하기 위해, multi-string distance function을 이용

#### Properties of the Datasets
레코드-매칭에 대한 SecondString의 실험에 앞서서, 데이터셋의 부족으로 앞서 진행한 11개의 데이터셋 중, Cora와 Census의 단 두 개의 데이터셋에 대해서만 실험을 진행함. (공개된 정보의 부족)

각각의 데이터셋은 조금의 오류를 포함한다. -> Census는 특히, 기존 다른 10개의 데이터들과 비교하면 아웃라이어에 가깝다. (여러 명의 성을 공유하는 가족이 있음)

<img width="436" alt="스크린샷 2021-08-05 오후 4 22 17" src="https://media.oss.navercorp.com/user/25774/files/bca57d00-f60a-11eb-8d86-ff051a14a2ea">

```
< Performances in Census Dataset >

in token-based)
* average precision -> Jaccard > TFIDF
** has lower performance overall.

in hybrid methods)
* average precision -> (1)SoftTFIDF
* max-F1 value      -> (1)Level2 Jaro-Winkler
```

표에서, Jaro method가 이 데이터셋에서 좋은 결과를 보일거라 예상하지 않았음에도 불구하고 거의 가장 좋은 결과를 보였다.

-> 이러한 결과를 기반으로, Jaro method에 기반한 두 가지 variation을 도입했음.

스트링을 비교할 떄, 유사도가 높을수록 사각행렬에서 대각선에 가까워지는 것에 기반해, (1)wide라는 개념을 도입하고, (2)얼마나 각각의 단위 스트링이 겹치는지 overlap을 계산하여, (* 식 논문 참조)
1. AvgOverlap
2. NaiveOverlap (wide를 고려하지 않음)

<img width="425" alt="스크린샷 2021-08-05 오후 4 22 27" src="https://media.oss.navercorp.com/user/25774/files/bf07d700-f60a-11eb-9b3d-f77a174428cf">

-> Jaro metric의 성능을 향상시킴.

+) 이와는 별개로 Census 데이터셋에 대한 가장 뛰어난 퍼포먼스를 보이는 방법은 Levenstein method이었음. -> Census 데이터셋의 특성으로, Levenstein method에서 높은 코스트를 나타내는 comparison을 줄여준다고 예상했지만 아니었고, 여러 개의 빈칸을 하나의 빈칸으로 대체하는 trimming의 과정이 Levenstein과 Jaro의 퍼포먼스 모두를 향상시켰다.

#### Record Matching Results
record의 field structure를 다루기 위한 익스텐션으로 두 가지가 있음.

<img width="458" alt="스크린샷 2021-08-05 오후 4 22 38" src="https://media.oss.navercorp.com/user/25774/files/c29b5e00-f60a-11eb-8c03-6bf98751e24b">

1. AVG - 대응하는 필드 사이의 평균 거리를 이용함.
2. SVM - 대응하는 필드 사이의 거리를 binary SVM classifier를 이용하여 콤바인함. 
    * (record pairs를 feature vector로 사용)

위의 두 익스텐션을 사용하면, Levenstein에서는 큰 향상이 나타나지 않지만, Jaro variant들에서는 큰 향상을 만든다.

결과적으로, Winkler와 Levenstein을 조합한 distance가 가장 높은 퍼포먼스를 보였다. 

-> Winkler는 0과 1 사이의 distance metric을 요구하지만, Levenstein은 edit operation의 수를 따르는데, 이 둘의 조합을 위해서는, Monge-Elkan에서 사용한 동일한 기술을 적용하여 Levenstein distance를 re-scaling 할 수 있다.

### +) Concluding Remarks (잡설)
이전 실험에서는 string distance들의 여러 방법을 도입했는데, 이 방법들은 엔티티를 비교하는데에는 적절하지 않다. (데이터베이스는 더 구조화됨)

그래서 이번 실험을 진행하였고, 이번 실험에서는 데이터셋에 부족에 관한 이슈가 있어 아쉬움.

가장 좋은 방법은 Levenstein edit-distance에 Jaro distance metric을 수정한 Winkler의 방법을 적용해 조합한 방법임. (= Levenstein-Winkler)

또한 이를 가지고 SVM을 이용한 익스텐션은 이전 실험에서 가장 좋은 퍼포먼스를 가졌던, SoftTFIDF를 이김.