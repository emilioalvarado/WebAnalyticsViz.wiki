! [Uniandeslogo] (http://www.uniandes.edu.co/templates/tmpl_uniandes/images/logo.png)
### Systems Engineering and Computing
### Course: ISIS 4822-VISUAL ANALYTICS
### Final project
* Adriana López a.lopezs@uniandes.edu.co
* William Rojas w.rojas@uniandes.edu.co
* Emilio Alvarado ea.alvarado67@uniandes.edu.co

Content

### 1. Knowing the customer
#### 1.1. Who?
#### 1.2. What is his job
#### 1.3. What instruments do you use?
### 2. Identification of the need
#### 2.1. What tasks do you like to solve?
#### 2.2. What are the tasks that have the greatest impact on the organization?
#### 2.3. What kind of tasks can you not do with the current tools?
### 3. Understanding the data
#### 3.1. Nature of the data
#### 3.2. origins
#### 3.3. Structure
#### 3.4. Confidentiality
### 4. Analysis What, Why and How
#### 4.1. Abstraction of data (WHAT)
#### 4.2. Abstraction of tasks (WHY)
#### 4.3. Modism (HOW)
### 5. Mockup proposed
### 6. References and Bibliography
### 7. Event Log

## 1. Knowing the customer
 
### 1.1. Who?
Voicebunny.com is a digital content generation company framed in the segment of audio recordings of professional speakers. Its goal is to connect customers who require high quality professional voices with the owners of such voices. Among its services are: the search and hiring of speakers, the request for hearing and selection of speakers, the postulation of short-term projects and the postulation of large-scale recording projects.

This business is developed through the web site https://es.voicebunny.com/, from which the client obtains large amount of information from visits through web analytics tools, and represent the analysis opportunity for this project.

We had the opportunity to interview Carlos Rodríguez (Chief Data Scientist) and Abelardo Duarte (Chief of Bunny Fulfillment). Abelardo is the implementer of the company's analytics solution, and one of the main stakeholders in gaining insights from the volume of data the company has at the moment. Carlos is the chief of data scientists, a key player in understanding the tasks, data, and processing challenges they represent.
### 1.2. What is your job?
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

### 2.3. What kind of tasks can you do with current tools?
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
It is a data table with ordered quantitative attributes such as the date and time of the visit of each user, the user identifier, the session identifier and the type of event; And categorical categorical attributes such as the identification of web pages. The arrangement of the data is static, taking into account that it will be taken from a database at an established cut-off date.

### 4.2. Abstraction of tasks (WHY) ... in process ....

** Task 1: ** ** Submit ** the ** distribution ** of user visits on the company's website over time.

** Task 2: ** ** Identify ** the visitors' conversion rate to the company's web site (the% of those users who arrive at the acquisition of one of the products).

** Task3: ** ** Derive ** a set of data from the filter made, generating a dataset of type tree where the navigation path of the user becomes important.

** Task4: ** ** Compare ** the behavior of the sales funnel (_feature_) of website visitors between two user-defined periods of time.

** Task 5: ** ** Navigate ** through the website visitors data to ** discover ** correlation ** and impact (_feature) on visitor conversion rate Based on a change applied on the company's website.

** Task6: ** ** Identify ** on which pages (_feature_) of the sales funnel users quit the search more frequently.

### 4.3. Modism (HOW)

The suggested visualization is composed of several idioms, which are described below:

In the first instance a general visualization of the traffic of the website that uses the concept of _overview_ is presented, it is used as a mark the point and as channels the horizontal position (which represents the time on the X axis, from left to right) the Vertical position (which represents the number of visits in a given day-time), the color (which identifies the web page analyzed). Additionally these points are grouped through the connection by means of lines, indicating that the connected points correspond to the number of visits of the same page in different moments in the time. In this display (** visualization # 1 **) the quantitative data (time and number of visits) are expressed (_express_) and are sorted temporarily on the horizontal axis; And categorical data are separated (_separate_) by differentiating them with lines (connected points) that use different color tones. In this way, Task ** ** is supported.

This first idiom is chained with the other elements of the visualization, so that the result of the interaction produces changes in the other visualizations.

The next part consists of the visualization of two sales funnel (** visualization # 2 **), which represent the '_embudo_' that relates the behavior of the number of visits received through the website and how they are directed By means of different web pages towards the site of final purchase by the user, including the count of visits at each point of the process.

Before describing the display of the funnel we must mention that it is accompanied by a table with the detail of the behavior of the same, which contains the page visited ( 'type of visit'), the number of visits and the percentage of each one over the total. This table supports ** Task 2 **.

The _funnel _ visualization tries to represent the sales funnel, which is why the bars in the diagram are centered, to take advantage of a preattentive characteristic associated with the user's understanding of a funnel (in this visualization we are going to frame the Bars in a frame illustrating a funnel). Here the line is used as a mark and as a channel the vertical position (indicating the pages visited in the route of the purchase process), downwards from top to bottom; And length (indicating the% of visits per page). The color saturation channel is also used to represent the advance on the pages towards the point of purchase. In this visualization the quantitative data of percentage of visits are expressed, and they are ordered according to the pages that represent the process of navigation and purchase.

As indicated above, the interaction in the first visualization generates modifications in the others. This is how the first one supports the filter by time ranges, so that the traffic data belonging to the filter conform (_derivan_) a new dataset where the sequence of visits to the pages that make up the purchase process, Reason the generated dataset has tree characteristics, given the hierarchy and order of pages leading to the final purchase point (tree leaves). These elements support the Task 3 **.

From the selection of two time periods using the display filter # 1, it is possible to obtain two data sets to generate the second funnel display of the second part (display # 2). In this it is possible to compare the conversion rate of each period of time, as well as the behavior of each funnel in each of the pages of the sales process (diagram bars). These elements support ** Task 4 **.

In the lower left part, the display # 3 **, which corresponds to the behavior of the visits in the web pages that participate in the sales process (only those belonging to the funnel) appears in the lower left. This graph is updated from the previously described filters, and allows the user to navigate on these specific data to discover insights associated with funnel behavior and page visits, in relation to adjustments made to the website in A period of time determined and that the customer knows (these changes are not reflected in the data). These elements support the Task 5 **. This visualization uses the idiom described in visualization # 1, except that it only contains the pages that are involved in the sales process.

Finally, in the lower right is the ** display # 4 **, which contains those pages that represent the leaves of the tree, that is, the final page where the user browsing process ended. This visualization uses the barchart fad, where the mark is the line, and the channels the length (which indicates the number of hits) and the color tone (which indicates the categorical attribute of the page last visited in the purchase). The data are expressed and ordered from lowest to highest number of visits. The purpose is to identify the page or pages other than the purchase page where the user ends their search and browsing the site, without ending an effective purchase. These elements support the Task 6 **.


###5. Mockup proposed

The mockup of the proposed visualization is published in the following path: https://drive.google.com/file/d/0B4YkS5NdSeRHUVhuTENSTTc4bmc/view

### 6. References and Bibliography

https://www.voicebunny.com/
* https://es.wikipedia.org/wiki/Embudo_de_ventas
* http://snowplowanalytics.com/
* https://github.com/snowplow/snowplow
* https://github.com/snowplow/snowplow/wiki/canonical-event-model
* https://www.crcpress.com/Visualization-Analysis-and-Design/Munzner/p/book/9781466508910

### 7. Event Log

The log of the project is published in the following link: https://drive.google.com/file/d/0B4YkS5NdSeRHMU9xclRBNzVWRTg/view?usp=sharing

