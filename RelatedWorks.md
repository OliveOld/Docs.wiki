## 2. [Related Works](/RelatedWorks.md)

>
>### 2.0. 제목/링크
>#### Authors
> 저자
>#### From
> 출처
>#### Reference/Impact
> 참고한 내용, 이 프로젝트에 영향을 미친 내용
>##### Target
> 실험 대상(Subject)은?
>##### Experiment
> 실험은 어떻게 수행되었나?
>##### Classification Model(Algorithm)
> 적용한 분류모델 혹은 알고리즘
>

### 2.1. [Behavior Recognition Based on Machine Learning Algorithms for a Wireless Canine Machine Interface](http://ieeexplore.ieee.org/document/6575505/)
#### Authors
 Rita Brugarolas, Robert T. Loftin, Pu Yang, David L. Roberts, Barbara Sherman, Alper Bozkurt   

#### From
 IEEE International Conference on Body Sensor Networks  
 May, 2013. 

#### Reference/Impact
 Overlapped Sliding Window, Experimental Protocol

 논문 전반의 구성이 명료함. 서술 구조를 참고하였음

##### Target(대상)
 Canine(반려견)

##### Experiment(실험)
 4개 부위에 장비를 착용.  
 가장 뛰어난 Prediction은 둔부 위쪽이었으며, 그 다음은 목걸이 형태의 착용이었음.  

 10 Hz. 20초.  
 10 Step sliding window(Overlapped) 방식 분석을 시도.

##### Classification Model(Algorithm)
 복합적. **Hidden Markov Model**을 기반으로 C4.5(Decision Tree)를 추가.


### 2.2. [Ambulatory System for Human Motion Analysis Using a Kinematic Sensor: Monitoring of Daily Physical Activity in the Elderly](http://ieeexplore.ieee.org/document/1203810)
#### Authors
 Bijan Najafi, Kamiar Aminian, Anisoara Paraschiv-Ionescu, François Loew, Christophe J. Büla, Philippe Robert

#### From
 IEEE Transactions on Biomedical Engineering  
 Vol. 50, Issue 6, June 2003

#### Reference/Impact
 Initial approach. Application for human behavior analysis

##### Target
 Human

### 2.3. [Implementation of a Real-Time Human Movement Classiﬁer Using a Triaxial Accelerometer for Ambulatory Monitoring](http://ieeexplore.ieee.org/document/1573717/)
#### Authors
 Dean M. Karantonis, Michael R. Narayanan, Merryn Mathie, Nigel H. Lovell, Branko G. Celler

#### From
 IEEE Transactions on Information Technology in Biomedicine   
 Vol. 10, Issue 1, Jan 2006

#### Reference/Impact
 **Highest Citation**. 각 자세에 대한 설명이 정리되어있음. 
 TA(Triaxial Accelerometer)-only apporach. Similar real-time constraints for this project.

 - Signal Magnitude Area  
 - Tilt(Gravitational Vector)  
 - Signal Magnitude Vector

##### Target
 Human

##### Experiment
 허리 부근(**벨트**정도 위치로 추정)에 고정. 한 축이 지표면 방향을 향함.  
 45 Hz.   

##### Classification Model
 Fixed control flow.   
 **Classification on TA Unit's Microcontroller**.


### 2.4. [Experiments of Canine Behavior Cognition using Wearable Device based on IMU](http://www.riss.kr/link?id=T14164955)
#### Authors
 안준영

#### From
 건국대학교 대학원. August 2016

#### Reference/Impact

##### Target
 Canine

### 2.5. [Knowledge Engineering for Unsupervised Canine Posture Detection from IMU Data](http://dl.acm.org/citation.cfm?id=2837015)
#### Authors
 Michael Winters, Rita Brugarolas, John Majikes, Sean Mealin, Sherrie Yuschak, Barbara L. Sherman, Alper Bozkurt, David Roberts 

#### From
 ACE '15 Proceedings of the 12th International Conference on Advances in Computer Entertainment Technology 
 Article No. 60 

#### Reference/Impact

##### Target
 Canine
##### Experiment
##### Classification Model


-----

## Additional References

### [Real-Time Human Ambulation, Activity, and Physiological Monitoring: Taxonomy of Issues, Techniques, Applications, Challenges and Limitations](https://www.ncbi.nlm.nih.gov/pubmed/24072027)
#### Authors
Rinat Khusainov, Djamel Azzi, Ifeyinwa E. Achumba, and Sebastian D. Bersch

### [An Online Algorithm for Segmenting Time Series](http://www.cs.ucr.edu/~eamonn/icdm-01.pdf)

### [Barometric Pressure and Triaxial AccelerometryBased Falls Event Detection](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5559476&tag=1)

### [Classiﬁcation of a known sequence of motions and postures from accelerometry data using adapted Gaussian mixture models](http://www.bsl.unsw.edu.au/docs/2006/pmea219134p17.pdf)

