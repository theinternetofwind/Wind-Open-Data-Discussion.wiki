*Challenges in scada architecture evolved from real-time data to tackle performance yields and to steer, to a combined bidirectional real-time data to predict power, failures and allow control. A more and more smart wind turbine will require automated, integrated, control data exchange and distributed data handling to enable intercompany interaction.*

# 1.0 EXISTING STANDARDS

Please find here a [[general list of the standards related to wind turbine data exchange|Existing-standards-on-Wind-turbine-data-exchange]]

# 2.0 WINDFARM DATA

Windfarm 
* Unique ID 
* General infos 
    * Turbine 1
    * Turbine 2
    * Turbine 3
    * …..
    * Substation

**TO BE DONE** 
* *standard wind farm components taxonomy* [[ref. existing standards|Existing-standards-on-Wind-turbine-data-exchange]]
* Unique ID - https://www.ietf.org/rfc/rfc4122.txt



# 3.0 TURBINE DATA

Each wind turbine has:
* Unique ID
* WindFarm ID
* Coordinates
* Turbine characteristics (to be exploded - manufacturer - power curve etc.) 
* DATA ACQUISITION SYSTEMS
    * SCADA
        * Sensors data
        * Status data
    * Structural health monitoring
    * Continuous monitoring of vibrations
    * Rotor health monitoring

**TO BE DONE** 
* *standard wind turbine components taxonomy* [[ref. existing standards|Existing-standards-on-Wind-turbine-data-exchange]]
* Unique ID - https://www.ietf.org/rfc/rfc4122.txt

# 4.0 WIND TURBINE DATA ACQUISITION SYSTEMS

Data acquisition systems installed on the wind turbines continuously monitor the parameters from all the sensors. These systems work at a defined sampling frequency and store the data every given sampling time period.
In the table below most common values encountered.

| Type of monitoring  | Rotor health monitoring | Continuos monitoring of vibrations | Structural health monitoring | SCADA |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Sampling Frequency  | > 100 Hz  | < 50 Hz | < 5 Hz | < 0.002 Hz |
| Sampling time period  | < 0.01 sec  | > 0.02 sec | > 0.2 sec | > 500 sec |

Output data from these systems are regular time series, indeed measurements are taken over regular sampling time period.

**TO BE DONE** *standard wind turbine DAQ taxonomy* [[ref. existing standards|Existing-standards-on-Wind-turbine-data-exchange]]

## 4.1 SCADA 

### 4.1.1 SENSORS DATA

Each series of sensors data has:

* **Turbine id**: Unique id that identify the turbine into the wind farm
* **Sampling Frequency**: Frequency the data acquisition system sample the data
* **Sampling time period**: Length of the interval on which the scada system average data samples and store statistics.

* **Series of parameter statistics**: Statistics relative to the averaging period are stored as rows of a table usually indexed by a time stamp. On SCADA Systems, based on the wind turbine manufacturer and model we can have up to hundreds of parameters sampled into this way (usually for each parameter average, min , max and standard deviation are stored).

* **Time-stamp Position**: Each sample time-stamp may refer to the beginning, the end or the center, of the sampling time period (this info often is not contained into the files metadata but can be provided by manufacturers or found on data acquisition system manuals.

---

#### Example 1 - Time-stamp Position:

A sample from a scada system with sampling period of 10 minutes has the time-stamp "13/03/2011 0:30:00".

*Timestamp position at the beginning of the sampling time period* it means that the sample's statistics refer to the recording time lapse ["13/03/2011 0:30:00”,"13/03/2011 0:30:00+10min" ]

*Timestamp position at the end of the sampling time period* it means that the sample's statistics refer to the recording time lapse ["13/03/2011 0:30:00-10min”,"13/03/2011 0:30:00" ]

*Timestamp position at the center of the sampling time period* it means that the sample's statistics refer to the recording time lapse ["13/03/2011 0:30:00-5min”,"13/03/2011 0:30:00+5min" ]

---

#### Example 2 - Series of parameter statistics:

Please see table below as example of series of parameters statistics, taken from an ENERCON wind turbine scada system (Only rpm parameter in the example):

*Sampling frequency:* 0.002 Hz
*Sampling time period:* 10 minutes
*Time-stamp Position:* Beginning of the interval
```
"PlantNo"	"DateTime"                       "Min Rpm"	"Avg Rpm"	"Peak Rpm"	
"2";		"13/03/2011 0:00:01";		"21,62";	"25,44";	"27";
"2";		"13/03/2011 0:10:00";		"22,1";		"25,89";	"26,97";
"2";		"13/03/2011 0:20:00";		"18,9";		"22,7";		"26,73";	
"2";		"13/03/2011 0:30:00";		"22,03";	"26,07";	"26,96";	
….….
```
Each row is representative of an interval of the length of the averaging interval. Timestamp in the example refers to the beginning of the interval, so we can read the second row of the above table in this way:

On the turbine n. 2 in the interval between "13/03/2011 0:10:00" and "13/03/2011 0:20:00" , Rpm (Rotation per Minute, in this case of the wind turbine main shaft) has been sampled with a sampling frequency of 0.002Hz and its average value has been calculated of 25.89 rpm, further in the given period Rpm peaked to the value of 26.97 rpm and the lowest recorded value has been 22.1 rpm.

---

**TO BE DONE** *standard wind turbine sensors taxonomy* [[ref. existing standards|Existing-standards-on-Wind-turbine-data-exchange]] 

### 4.1.2 ALARM DATA

Scada systems records also the status of the machine, alarms etc. Tables are provided by the manufacturers to explain status codes.

These values are usually stored into a database where each row contain an event with its duration.
A record from the status databases usually has the following infos:

* **Turbine id**: Unique id that identify the turbine into the wind farm
* **Event Start Time-stamp**: Time-stamp identifying the moment when the event start
* **Event End Time-stamp / Event Duration**: Time-stamp identifying the moment when the event stops. Some manufacturers instead of the end time-stamp provide the duration in seconds (or minutes) from the starting point.
* **Status Code**: Unique code that identify the status description.
* **Other**: Other infos, based on the manufacturer such as an Alarm text description, main and secondary alarm, alarm categories etc.

*Note. Alarms may not have a duration In these cases only the Start Time-stamp is given (In the example 3 below the manufacturer distinct these events with the “LogType” equal to 1.)*

---

#### Example 3 - Series of status data, databases extracts:
```
StationNr;	TimeOn;				TimeOff;			      Alarmcode;	LogType
n7;		2012-11-06 02:45:08.000;	2012-11-06 02:45:10.000;	4109;		0
n7;		2012-11-06 02:45:14.000;	2012-11-06 02:45:15.000;	4109;		0
n7;		2012-11-06 03:24:54.000;	2012-11-06 03:36:22.000;	50346;		0
n7;		2012-11-06 04:41:59.000;	2012-11-06 04:42:00.000;	4109;		0
n7;		2012-11-06 09:38:08.000;	NULL;				13;		1
n7;		2012-11-06 09:38:21.000;	2012-11-06 17:41:32.000;	1015;		0
n7;		2012-11-06 09:38:21.000;	NULL;				115;		1
n7;		2012-11-06 09:38:25.000;	NULL;				14;		1
n7;		2012-11-06 09:38:36.000;	NULL;				25;		1
n7;		2012-11-06 09:40:54.000;	NULL;				97;		1
```

---


**TO BE DONE** *standard wind turbine Alarms taxonomy* [[ref. existing standards|Existing-standards-on-Wind-turbine-data-exchange]]

### 4.1.3 SCADA DATA ANALYSTS QUERIES

A list of the most used data queries and statistics for scada data analysis follows:

| QUERY CATEGORY / OPERATION | QUERY | NOTES |
| --- | --- | --- |
| SENSOR DATA | SELECT SENSORS DATA IN A GIVEN TIME RANGE | |
| SENSOR DATA / ALARMS | SELECT SELECT SENSORS DATA WITH A SPECIFIC MACHINE STATE/ ALARM | |
| SENSORS DATA | SELECT SENSORS DATA ABOVE/BELOW THRESHOLD | |
| SENSORS DATA | GROUP BY / RESAMPLING / DOWNSAMPLING | AGGREGATE FUNCTIONS: Count, Max , Min, Average, Stddev, percentile, hIstogram |
| ALARMS | STATISTICS ON FREQUENCY AND DURATION | Frequency, duration. Anomalies on the historical trend, first appearance | 


**TO BE DONE** *standard wind turbine data queries taxonomy* [[ref. existing standards|Existing-standards-on-Wind-turbine-data-exchange]]


This wiki is provided under the linked [License and Terms of Use|LICENSE-WIKI].
