Welcome to the com.castsoftware.labs.spring.integration wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **Spring Integration** as well as **Spring JMS**.
It manages the following aspects:
* Create objects and links for the following annotations (as well as suppress JEE log warnings for these annotations):
  - @ServiceActivator 
  - @Transformer, 
  - @Filter, 
  - @Splitter, 
  - @Gateway, 
  - @Router, 
  - @Aggregator, 
  - @InboundChannelAdapter, 
  - @Publisher
* Parse **jmscontext.xml** XML file
  - generates XYZ (to be completed)


# In what situation should you install this extension?
When your JEE application uses **Spring Integration**, especially any annotation listed above and/or jmscontext.xml XML configuration file for JMS, and you want to compute transactions.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

# Spring Integration versions compatibility

This extension is compatible with following versions of Spring Integration:

| Spring Integration version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| Spring Integration 2.0.x          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Spring Integration 2.1.x          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Spring Integration 2.2.x          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Spring Integration 3.0.x          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Spring Integration 4.0.x          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| **Spring Integration 4.1.x**      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Spring Integration 4.2.x          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |


# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.7, 8.3.0 and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension is integrated to the normal process of a JEE analysis.
In order to enable the Environment profile part of the extension, you need to perform the following steps:
* Edit Application
* Select Analysis tab
* In JEE tab, Frameworks pane:
** Add custom Environment profile named **Spring Integration annotation managed by SDK**
![Add env profile](https://github.com/CAST-Extend/com.castsoftware.labs.spring.integration/blob/master/Add%20Spring%20Integration%20AEX.png)

results in CAST Management Studio:
![Resulting pane](https://github.com/CAST-Extend/com.castsoftware.labs.spring.integration/blob/master/Add%20Spring%20Integration%20AEX%20-%20result%20in%20CMS.png)

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
none.       
the extension will work both at analysis level (during JEE analysis) as well as at application level (after all analyzers)


## Analysis processing

Analysis will be conducted as follow:       
* The JEE analyzer will run on the selected source code, and Spring Integration extension will be called to process the annotation.
  * This task writes in the JEE log file, important to check.          
* The application level part will run on the selected source code, and it will process the JMS XML configuration file(s).
  * This task writes in the log file "ApplicationExtensions.castlog" from LISA folder. This log is important to check.   
     

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	<a message ...>         

* Check Analysis Unit content
  * Objects created will be reported in the log. The AU content will also reflect this.
    
Sample AU content:

<insert screen-shot of CMS AU content with specific object types created>


# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
| ID              | icon     | Custom object type                | 
| ----------------|:--------:|:----------------------------------|
| **_2035001_**   |          | Spring Integration Input Channel  |
| _**2035002**_   |          | Spring Integration Output Channel |
| _**2035006**_   |          | Spring Integration Discard Channel|
| _**2035012**_   |          | Spring Integration Request Channel|
| _**2035013**_   |          | Spring Integration Reply Channel  |
| _**2035014**_   |          | Spring Integration Channel        |


## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | <aType>         |  <aType>        |  <explain the criteria for link creation >                      |

## Sample graphical view in Enlighten

<Insert here a representative GV depicting the custom objects created and their links with Java methods>


## List of quality rules 

none


# Known issues

- none reported


# Limitations and potential enhancements

- add any if known enhancement


# Versions

## Version 1.4.0 Release Notes
*  First public version

## Version 1.4.1 Release Notes
* Added .aex file for annotation warning removal. Automatically installed, but need to be selected for each application in CMS.

## Version 1.5.0 Release Notes
* JMS XML file support 

## Version 1.8.0 Release Notes
* Performance fix

## Version 1.8.1 Release Notes
* aex file rename to copy Envprofs folder and file  

## Version 1.8.2 Release Notes
* Fix to search  & analyze all xml files.   