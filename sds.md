# SDS - Software Design Specification
The SDS document is the guideline for the implementation of my product. This document will serve me during the process of implementing software solutions to the up-coming problems in this software project.

## Document Goals


* According to the use cases and the user stories I described on the SRS page before, I'll build a guideline scheme for my project.

* On this page I'll describe the structure of the project, the classes and the "basic" pages of the system itself.

* On the class diagram I'll describe the classes and the connection between them.

The main goals of these design pages are:

a. Preparation for the realization of our software.

b. Checking correctness of software design.

### Main Product Features
This document purpose is to design the implementation of "Artop" in terms of architecture and data storage.


## UML Diagrams

### Deployment Diagrams
![](https://github.com/ayalaka/Artop/blob/master/img/deployment.png)

### CRC Cards 
![](https://github.com/ayalaka/Artop/blob/master/img/Crc%26Class%20diagram.png)

### Class Diagrams


![](https://github.com/ayalaka/Artop/blob/master/img/class%20diagram.png)

### Behaviour : Sequence and/or State Diagrams

![](https://github.com/ayalaka/Artop/blob/master/img/sequence%20diagram.png)


### Persistence

I check for a good database which will serve me in a best way:

 **Graphic designer**

### Non-functional Requirements

* There are none...

### Initial Test Plan
* After saving a project or patient, it will be send to the DB.

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]

## UML Modeling

### Deployment Diagrams

I divided the server to web application and database. 
The project's and patient's tables are in the database.

### CRC Cards & Class Diagrams

I have some functions that component all the site.

### Behaviour : Sequence and/or State Diagrams

The client enter a patient details and want to update it. There is a connection to the database and the database is updated too.

