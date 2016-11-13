# Ambulatory System for Human Motion Analysis Using a Kinematic Sensor: Monitoring of Daily Physical Activity in the Elderly

#### Authors
 - Bijan Najafi* 
 - Kamiar Aminian
 - Anisoara Paraschiv-Ionescu
 - François Loew 
 - Christophe J. Büla 
 - Philippe Robert

#### Issue
 IEEE Transactions on Biomedical Engineering  
 Vol 50, NO. 6, June 2003


### Abstract
_A new method of physical activity monitoring is presented, which is able to detect body postures (sitting, standing, and lying) and periods of walking in elderly persons using only one kinematic sensor attached to the chest._

## 1. Introduction

_... In the past, ambulatory measurement of physical activity was based on various motion sensors such as pedometers, actometers [11], or accelerometers strapped onto the waist, wrist, or ankle [12]–[18]. However, these methods provide no information on the type of activity..._

_...The purpose of this study was to test the performance of a new ambulatory measurement system, based on only one miniature kinematic sensor, in categorizing body postures..._

_...Specifically, we hypothesized that the information provided by a single kinematic sensor attached to the chest will accurately detect postural transitions (PTs) between standing, sitting, and lying, as well as locomotion activity when standing...._

## 2. Methods
### A. Experimental Design
_Three different studies were conducted with subjects older than 65 years._

_... subjects wore an ambulatory system that included a kinematic sensor attached to their chest..._

Wearable Kinematic sensor
 - Piezoelectric Gyroscope : trunk angular velocity (신체 각속도) + Coriolis acceleration(코리올리)
 - 2 Accelerometer : Vertical/Frontal trunk acceleration
 - Sampling rate : 40 Hz
 - Size : 25 * 25 * 15 mm

Gyroscope : Corilolis acceleration

#### 1st Study
#### 2nd Study
#### 3rd Study


### B. Signal Processing: Wavelet Transform

> Wavelet: 웨이블릿

_...A time-frequency analysis (wavelet transform) [25] was used to detect PT) from the kinematic sensor ..._

_...Body postures are identified by estimating the nature of the movement transitions between the postures..._

_We used a similar technique based on multiresolution **discrete wavelet transform (DWT)** to approximate the signal with different resolutions_

### C. Lying Detection

_Distinguishing the lying posture from sitting and standing was performed by considering the orientation of the accelerometer with respect to the direction of gravitational acceleration_

### D. Sitting and Standing Detection

_Sitting occurs at the end of an StSi transition, while standing occurs at the end of an SiSt transition. As a result, the identification of these two transitions is sufficient to recognize sitting and standing postures._

### E. Walking Detection

_Walking state was identified by analyzing every 5 s [Fig. 2(e)]._

### F. Physical Activity Classification

_Using the above algorithms, physical activity can be categorized as lying, sitting, standing, and walking._


## 3. Results
### A. 1st Study
### B. 2nd Study
### C. 3th Study

## 4. Discussion and Conclusion

_Our results demonstrate that a new system, based on only one kinematic sensor attached to the chest, performs very well in monitoring activities in elderly subjects._

_Although several systems have been proposed in the past to monitor physical activities, this system appears especially promising in several regards._
 1. performance compares favorably with previously proposed systems 
 1. this system is based on several innovative features of kinematic signal (or biomechanics) analysis

_From a methodological standpoint, our results also demonstrate that the new method of SiSt and StSi detection, based on estimation of vertical displacement (see Section II-D) rather than vertical acceleration pattern only._

_The improved accuracy of the system is also related to the application of explicit decision rules to classify contradictory states in preferential order (lying down, walking, and, finally, transitions)_

_Third, another unique feature of this system is its potential for real-time processing of information._

_Finally, this new system expands our capabilities of activity monitoring. Prolonging calculation of the variance of the accelerometers signals every 1 s provides additional information about the activities’ intensities._

_This new monitoring device interferes minimally with the usual activity of the subjects_

_There are several limitations of this study._
 - Small number of subjects
 - Second, these subjects were volunteers and probably not representative of all elderly subjects.
 - We cannot exclude that their activity was influenced by the fact they were participating in a study. 

_Despite these limitations, we believe this system has the potential for extended clinical as well as research applications_

## References
 1. (Later update required)
 1. (Later update required)'

