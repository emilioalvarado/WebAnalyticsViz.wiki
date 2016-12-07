![Uniandeslogo] (http://www.uniandes.edu.co/templates/tmpl_uniandes/images/logo.png)
### Systems Engineering and Computing
### Course: ISIS 4822-VISUAL ANALYTICS
### Final project
* Adriana Lopez a.lopezs@uniandes.edu.co
* William Rojas w.rojas@uniandes.edu.co
* Emilio Alvarado ea.alvarado67@uniandes.edu.co

Content

### 1. Knowing the customer
#### 1.1. Who is?
#### 1.2. What is his job?
#### 1.3. What instruments does he use?
### 2. Identifying the need
#### 2.1. What tasks does he like to solve?
#### 2.2. What are the tasks that have the greatest impact on the organization?
#### 2.3. What kind of tasks can not he do with the current tools?
### 3. Understanding the data
#### 3.1. Nature of the data
#### 3.2. Origins
#### 3.3. Structure
#### 3.4. Confidentiality
### 4. Analysis What, Why and How
#### 4.1. Abstraction of data (WHAT)
#### 4.2. Abstraction of tasks (WHY)
#### 4.3. Idiom (HOW)
### 5. Demo video
### 6. References and Bibliography
### 7. Event Log

## 1. Knowing the customer
 
### 1.1. Who is?
Voicebunny.com is a digital content generation company framed in the segment of audio recordings of professional speakers. Its goal is to connect customers who require high quality professional voices with the owners of such voices. Among its services are: the search and hiring of speakers, the request for hearing and selection of speakers, the postulation of short-term projects and the postulation of large-scale recording projects.

This business is developed through the web site https://es.voicebunny.com/, from which the client obtains large amount of information from visits through web analytics tools, and represent the analysis opportunity for this project.

We had the opportunity to interview Carlos Rodríguez (Chief Data Scientist) and Abelardo Duarte (Chief of Bunny Fulfillment). Abelardo is the implementer of the company's analytics solution, and one of the main stakeholders in gaining insights from the volume of data the company has at the moment. Carlos is the chief of data scientists, a key player in understanding the tasks, data, and processing challenges they represent.
### 1.2. What is him job?
Our client is in charge of the analysis of the organization's website, in order to identify opportunities for improvement through the analysis of the navigation data of its users.
### 1.3. What tools do you use?
The tools used are: Google Analytics and Snowplow. With Google Analytics they get site traffic information and standard information; With Snowplow can additionally store the browsing data for further analysis, taking into account historical data analysis.

## 2. Identifying the need

### 2.1. What are the tasks you would like to solve?
* Analysis of the data of navigation of the users, steps given between a point and another.
* Response of the users to the different changes made on the platform, which changes are better accepted.
* How many people moved from one step to the next, how many were returned, how many people went out at a specific point, and at which point they leave more frequently (rates of advance and exit).
* Mapping the information of the previous point and visualization of the traffic in general.
* Points of greater influx of users and points of low concurrency.
* Classification of information given the type of user: anonymous or registered.
* Number of visits before a purchase.
* Behavior of the sales funnel in different periods of time.
* Discovery of relevant features in the navigation data that with the current tools and visualizations could not identify.


### 2.2. Which of these tasks represent the greatest impact for the organization?
Among the tasks socialized by the client, the following two were emphasized:
I. To discover relevant features in the navigation data, which allows them to learn from the behavior of the clients in their interaction with the website, in order to obtain an added value on the current tools in their analysis tasks for the Addressing efforts in improving the sales funnel and user experience.
II. Make comparisons of the navigation data and the sales funnel in two periods of time, allowing the identification of differences in relevant aspects (user conversion rate, patterns and navigation behaviors) of the interaction in each of these periods.

### 2.3. What kind of tasks can not he do with the current tools?
With the tools that the client currently has, it has not been possible to make comparisons over time of the information it has, it has had limitations in order to be able to work with the historical information it stores, since each time it makes a new configuration in the tool (Google analytics), the information log starts at that instant, which prevents the use of historical data for the new configuration.

##3. Understanding the data

### 3.1. Nature of the data
The data with which we will work and for which we will propose a visualization are basically records of navigation traffic on a specific web page (https://es.voicebunny.com) with detailed information of this, such as pages viewed by a user, Connection times, source url, session, id, time, date, type of event, etc.
### 3.2. Origin
The information comes from a relational database, whose data is generated by SnowPlow, an open source library for capturing and storing traffic data on a website. This database contains historical records of approximately 8 months of navigation on the website of es.voicebunny.com.
### 3.3. Structure
The stored data follow the SnowPlow canonical event model, the details of which can be found at https://github.com/snowplow/snowplow/wiki/canonical-event-model.
In general and given the nature of the information we will have data with different types of formats: timestamp as the connection time, varchar as the url, integers as the user id, among others.
In future communications with the client we will be given access to the database containing the information, in order to initiate a first phase of knowledge and analysis of the data.
An important point expressed by the client has to do with the normalization of the information in relation to the time, ie, the events are stored in the hourly use of each client, therefore it is necessary to position them all in the same coding (GMT, for example).
### 3.4. Confidentiality
In a first instance and in consensus with the customer, the identification data of the users will be the object of obfuscation or masking, without affecting the input that is required for the tasks of analysis of the same.
###4. What, Why and How Analysis
### 4.1. Abstraction of data (WHAT)
** Dataset Type: ** Table, where each item (row) represents a visit record, and each attribute (column) represents the different data that is stored from that visit.

**Type of data:**
* User identifier: quantitative, sequential
* Page visited: categorical
* Date of the visit: quantitative, sequential
* Session identifier: quantitative, sequential
There is a data table with ordered quantitative attributes such as the date and time of the visits of each user, the user identifier, the session identifier and the type of event; and categorical attributes such as the identification of web pages. The arrangement of the data is static, taking into account that it will be taken from a database at an established cut-off date.

### 4.2. Abstraction of tasks (WHY)

** Task 1: To present the distribution of the pages visited by the users in a given period of time.

** Task 2: To discover characteristics of interest – as the quantity of users with similar navigation behaviors per session or the different routes and conversion funnels that were found.

** Task3: To compare the behaviour of browsing routes of site visitors without a previously established goal.


### 4.3. Idiom (HOW)

The suggested visualization is composed of several idioms, which are described below:

Sunburst: this visualization lets the client gain a general understanding of the distribution of the different browsing routes followed by the users. The interaction with the visualization lets to know the percentage of users in a specific step of the route or in the complete route. A legend is provided at the right of the sunburst in order to know the different steps found in the data. On the top of the sunburst you can see a breadcrumb representing all the steps followed by a specific group of users.

After the selection of a specific route on the sunburst, a barchart visualization is presented in order to know the distribution of this route over the time. The x-axis represents the time (in days) and the y-axis represents the number of users who followed the same route on a given day.

Finally, you can get the details of the data corresponding to a selected bar on the barchart. This data is presented in table format, which shows detailed information as the session id, the timestamp and the complete url of the pages visited.


###5. Demo video

The demo of the proposed visualization is published in the following url: 
https://drive.google.com/file/d/0B4YkS5NdSeRHQnJvWUxILWktT28/view

### 6. References and Bibliography

https://www.voicebunny.com/
* https://en.wikipedia.org/wiki/Conversion_funnel
* http://snowplowanalytics.com/
* https://github.com/snowplow/snowplow
* https://github.com/snowplow/snowplow/wiki/canonical-event-model
* https://www.crcpress.com/Visualization-Analysis-and-Design/Munzner/p/book/9781466508910

### 7. Event Log

The log of the project is published in the following link: https://drive.google.com/file/d/0B4YkS5NdSeRHMU9xclRBNzVWRTg/view?usp=sharing

