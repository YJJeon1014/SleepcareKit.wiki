일상생활 중 실시간으로 수면 중 생체 신호를 측정 및 분석할 수 있는 Embedded Wearable Cyber-physical Systems(CPSs)이다. 이와 더불어 Smart Pillow를 통하여 수면 중 Abnormal한 상황을 실시간으로 개선하는 연구도 진행 중에 있다. 본 단말 들은 Real-Time System Laboratory에서 직접 설계 및 개발을 진행하였다.

An embedded wearable Cyber-Physical Systems that can analyze sleep disorders in real time by measuring biosignals during sleep in daily life. It is developed by Real-Time system laboratory 

Real-Time System Laboratory: https://sites.google.com/view/knu-rtlab/

## Accomplishment: 
1. IEEE Access publication(2019.04, https://ieeexplore.ieee.org/document/8703103 ) 
: Wearable Sleepcare Kit: Analysis and Prevention of Sleep Apnea Symptoms in Real-Time

2. IEEE Access Best Multimedia Award Winner 2019 Part 1 (2020.07) 
: Wearable Sleepcare Kit: Analysis and Prevention of Sleep Apnea Symptoms in Real-Time

3. Percom 2020 ( 2020.03 Perhealth session, https://ieeexplore.ieee.org/document/9156119 ) 
: Wearable Sleepcare Kit : Real-Time Sleep Apnea Diagnosis Method Using Wearable Device without External Sensors.

4. IEMEK ( 202202, https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002813303 ) 
: A Method for Detecting Movement and Posture During Sleep Using an Acceleration Sensor of a Wearable Device 


## Sleepcare Kit 
 <img src="https://user-images.githubusercontent.com/68573143/162673338-dcb892c3-52a7-4c0e-87d4-26e9929b35fc.jpg" width="400" height="300"/>

Including all 4 of the above, it is called Sleepcare-Kit. And 1,2, and 3 are developed by ours. 
1: PAAR Band
2: Bio-Cradle
3: PPG Sensor
4: Nasal Tube


# 1. PAAR Band
 >  The PAAR Band has built-in ble, accelerometer, and PPG sensors, and perfoms a role similar to that of a general smart watch.
It can measure bio-signals in daily life and can logging these data.
It can communicate with smartphones and Bluetooth-enabled terminals, and its role in Sleepcare Kit is as follows:
> 1) Reservation 
> 2) Real-time Monitoring
> 3) Start and End of measurement
> 4) Communicate with other devices

> In general, it may be seen that it is responsible for the start and end of measurement and scheduling functions, but communication with an external terminal is a very important role.

> This enables real-time monitoring by communicating with apps on smartphones and tablets, and when dangerous situations occur during sleep, it can communicate with external terminals in real time to alleviate them.

# 2. Bio-Cradle
 >  Bio-Cradle plays the most important role in Sleepcare Kit. It measures vital signs necessary during sleep, analyzes it in real time, and even saves the data to the sd-card.
Bio-Cradle was designed and developed as an EFM32 based MCU. It has a built-in module that can measure acceleration and gyro, and can measure and analyze various biosignals by connecting the Nasal Tube and PPG sensor shown in the figure, and the data are as follows:
> 1) Breathing : Apnea
> 2) Photoplethysmography : SpO2, HeartRate
> 3) 3axis-Acceleration : Moving
> 4) Temperature

> In general, based on the data of 1, 2, and 3, it is analyzed in real time whether there are abnormal situations such as sleep apnea or desaturation. When an abnormal situation occurs, it transmits the situation to the PAAR Band.

> The measured data is continuously stored on the sd-card so that it can be analyzed later.

# 3. PPG Sensor ( AFE4404: reflective type // AFE4490: Transmission type )
> <img src="https://user-images.githubusercontent.com/68573143/162893142-f6d08a24-e30c-4b40-9799-697f36c76215.png" width="150" height="220"/>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <img src="https://user-images.githubusercontent.com/68573143/162893151-5b3b5ecf-7f1c-4f95-946b-3a84a06ab274.png" width="150" height="220"/>
> <br>AFE4404 - Reflective type&nbsp; &nbsp; &nbsp; &nbsp; AFE4490 - Transmission type 

> We designed both reflective type and transmission type to be measurable, and we also finished testing the actual accuracy measurement. The results of this were explained in detail in a paper published in IEEE Access.
> However, since reflective types are convenient to wear in everyday life, most of the measurements were made through this.

# 4. Nasal Tube
> The Nasal Tube is also used in hospitals and can measure the intensity of respiration as an analogue.
