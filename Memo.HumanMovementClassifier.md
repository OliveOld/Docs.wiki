# Implementation of a Real-Time Human Movement Classiﬁer Using a Triaxial Accelerometer for Ambulatory Monitoring

#### Authors
 - Dean M. Karantonis
 - Michael R. Narayanan
 - Merryn Mathie
 - Nigel H. Lovell
 - Branko G. Celler

#### Issue
IEEE Transactions on Information Technology in Biomedicine  
Vol. 10, No. 1, January 2006


### Abstract
_...This paper presents the implementation of areal-time classification system for the types of human movement associated with the data acquired from a single, waist-mounted triaxial accelerometer unit..._
_...the wearable unit using embedded intelligence..._
_...Results demonstrate **the feasibility** of implementing an accelerometry-based, real-time movement classiﬁer using embedded intelligence..._



## 1. Introduction
_The ability to record and classify the movements of an individual is essential when attempting to determine his or her degree of functional ability and general level of activity._

_The major advance proposed by the system under consideration is to perform the vast majority of such signal processing onboard the wearable unit using embedded intelligence_


## 2. Methods

### A. System Requirements
 - Real-time Classification
 - Wireless
 - Low-power consuming device
 - Limited computing resources
   - Classification limitation
 - On-board processing


### B. Instrumentation
 - TA unit : 22 * 50 * 50 mm
 - Microcontroller : 6 MHz
 - RAM : 2 KB
 - Signal Sampling Rate : ADC at 45 Hz
 - Wireless : ZigBee (IEEE 802.15.4 Standard)
   - Data rate : 250 kb/s
   - Frequency : ISM. 2.4 GHz
   - Range : 20~75 m



### C. Real-Time Constraints
 - Unknown future events
 - Limited buffering
 - Processing time limitation

_...With regard to the third constraint, we have attempted to avoid any types of processing that consume significant amounts of time..._


### D. Classification Algorithm

#### - Preliminary Processing on the TA Unit
#### - Activity and Rest
#### - Postural Orientation
#### - Falls
#### - Walking
#### - Metabolic Energy Expenditure
#### - Data Transmission


### E. Trial Experiment Protocol



## 3. Results
### A. Algorithm Performance
### B. Instrumentation Performance



## 4. Discussion

_Testing of the system revealed its ability to distinguish between activity and rest and to recognize sitting, standing, and lying postures with a high degree of accuracy._

_Despite the inherent limitations of the system, the experimental results achieved suggest that the implementation of a real-time movement classiﬁer is indeed feasible._

_Processor speed did not prove to be a constraint in our system development; however, this was simply because the memory constraint imposed itself first_

_An issue requiring further examination is in developing appropriate methods to deal with possible fall events and detection of recoveries from these events._

_In the current system, the local computer receives one classification keyword per second from the TA unit._

_...In this case, Mathieetal.[17] suggest the use of an overlay for validation of classiﬁcation sequences, which could be implemented using rule-based heuristics, fuzzy logic, or statistical behavioral modeling, such as Markov chaining._



## 5. Conclusion

_A human movement classiﬁcation system based on the data acquired from a single, waist-mounted triaxial accelerometer was developed for use in a real-time environment. 
The classification algorithm employed was designed specifically to perform the required signal processing using embedded intelligence. Despite the inherent limitations in implementing such a system, our experimental results demonstrate the technical feasibility of our approach in performing the task of long-term ambulatory monitoring in the home as a method of determining an individual’s functional status_



## References
 1. (Later update required)

