# Semester Report

#### Author
 Team: **Olive-Old**
   - 김 민지. Dongguk Univ. 
   - 김 서빈. Dongguk Univ. 
   - 박 동하. Dongguk Univ. luncliff@gmail.com
   - 윤 태연. Dongguk Univ. 
   - 정 초록. Dongguk Univ. 

### Abstract


### Key Terms
Ambulatory Monitoring, Pet, Movement Classification

## 1. Background

### 1.1. Motivation
### 1.2. Feasibility


## 2. Related Works

### 2.1. Researches
 1. Ambulatory System for Human Motion Analysis Using a Kinematic Sensor: Monitoring of Daily Physical Activity in the Elderly   
   Bijan Najafi, Kamiar Aminian, Anisoara Paraschiv-Ionescu, François Loew, Christophe J. Büla, Philippe Robert.  
   IEEE Transactions on Biomedical Engineering. June 2003 
 1. Implementation of a Real-Time Human Movement Classiﬁer Using a Triaxial Accelerometer for Ambulatory Monitoring   
   Dean M. Karantonis, Michael R. Narayanan, Merryn Mathie, Nigel H. Lovell, Branko G. Celler.    
   IEEE Transactions on Information Technology in Biomedicine. January 2006 
 1. Experiments of Canine Behavior Cognition using Wearable Device based on IMU   
   안준영.    
   건국대학교 대학원. August 2016


### 2.2. Patents/Products
> Patents + Products



## 3. Requirement Analysis
> What is requirement, and constraint of the system? + Analysis about it

강아지의 하루 행동 패턴을 웨어러블 기기를 이용하여 수집하고, 이를 블루투스 통신을 통해 스마트폰으로 전송받아 데일리 리포트로 표현하여 사용자에게 제공하는 것을 목적으로 한다


### 3.1. Requirements
#### Service Interface
> How service should like. Look & Feel

1) 웨어러블 기기
   - 가속도, 자이로 센서를 통하여 강아지의 움직임을 측정 할 수 있어야 한다.
   - GPS를 통하여 움직인 경로를 기록 할 수 있어야 한다.
   - 블루투스를 통하여 위의 데이터를 스마트폰 어플리케이션에 전송할 수 있어야 한다.
   - 작은 크기와 가벼운 무게로 반려견에서 무리를 주지 않아야 한다.
   - 웨어러블 기기는 배터리를 사용하여 편리성을 제공해야 한다.


2) 스마트폰 어플리케이션
    강아지 관리
   - 강아지에 대한 기본적인 데이터(이름, 사진, 성별, 나이, 체중)을 기록하고 수정할 수 있어야 한다.
    데일리 리포트
   - 웨어러블 기기에서 전송받은 강아지 움직임 데이터를 분석하여 특정한 패턴으로 나타낼 수 있어야 한다.
   - 해당 패턴을 기반으로 하루 동안의 리포트를 작성하여 사용자에게 시각적으로 보여주어야 한다.
   - 데일리 리포트는 웨어러블 기기로부터 데이터를 받아 올 때 마다 작성되며 지난 날짜의 데일리 리포트도 확인할 수 있어야 한다.    
    산책 리포트
   - 웨어러블 기기로부터 움직인 경로 데이터를 받아 지도에 이동 경로를 시각적으로 표시해야 한다.
   - 오늘의 총 산책 시간 표시
    활동량 리포트
   - 활동량 리포트는 그동안의 활동량 데이터를 기반으로 주간, 월간, 년간의 총 활동량을 제공할 수 있어야 한다.

### 3.2. Constraints
#### Performance
> Precision


#### Device
> Battery life, Weight

#### Environment
> Exterior, Interior


### 3.3. Specification
#### Functionality
> With the service, what are the benefits for the users?

#### Data
> Security? or Properties like ACID?


## 4. Project Contents

### 4.1. Design
> About service itself

#### User Interface
> Human + Pet

### 4.2. Structure
#### Components
> Sensors and their purpose

#### Algorithm
> Which kinds of algorithms are required? Why?

### 4.3. Development
#### Environment
> Target Platform, Programming Language, IDE, Library or Framework

#### Instrumentation
> Board, Sensors

#### Goal & Objectives
> Goal + Objectives

#### Milestones
> Goal + Objectives in Milestones

#### Gantt Chart
> Diagram...


## 5. Anticipated Results
### 5.1. Academical
> Paper

### 5.2. Program 
> Program as a project result, License


## 6. Budget
> Where the money came from? LINQ


## 7. Reference
> Paper, Documents, URLs

#### Background
#### Related Works
#### Requirements
#### Project Contents


## Appendix
> Any supplements


