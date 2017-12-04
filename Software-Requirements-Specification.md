# **1.	INTRODUCTION**

## **1.1.	Purpose**

The purpose of this paper is explaining the application which is called Attendance Tracking and Monitoring System with Using BLE Beacon. This application has aims of tracking students’ attendance data on university lectures and monitoring it for both students and lecturers without using traditional way of taking attendance. Requirements of the project are mentioned in this paper. Moreover, it includes roles of the application and their proposed software functionalities. This document describes how students, teachers and admins interact with the application and explains how concerns of stakeholders are met.

## **1.2.	Scope of Project**

	In most universities, tracking the attendance in lectures is processed by sheets that includes students’ id numbers, names, surnames and signs but this method has many disadvantages. Mostly, students sign for their friends which do not attend to the lectures and if the lecturers do not count the class and compare the number of signs with the number of students in the class, students who not attend the lectures may be counted as they are in class. Additionally, if the attendance paper is lost, lecturer may have in trouble for deciding which student does not attend the lectures properly. Because of these reasons, our system has become necessary to develop.

	The purpose of the project is designing and implementing the system that will be used for attendance tracking using BLE Beacon devices as hardware device and an application for mobile phones in Android platform and a web application as software. This project aims to enhance the quality of tracking the attendances on lectures and decrease the workload on lecturers. To be able to do that, students’ phones and the system shall have an interaction. This interaction is going to be provided with BLE Beacon devices which are going to be placed in classes. To interpret this interaction, mobile and web application are going to be developed. A mobile application is going to be developed to decide which student is in the class and provide neat information for attendance status to the students. On the other hand, a web application is going to be developed for providing the three kinds of report; daily, weekly, and attendance % of each student in whole semester.
There are four actors in this system which are student, lecturer, admin, and BLE Beacon device and there are two modes in system which are regular and secure mode. Regular mode is related with the lectures that automatically tracks the attendances. Secure mode is related with the exams and it has an additional feature that students must take the picture of themselves and send it to the system. Our first type of actor is student and students shall register the system at the beginning of the semester, and choose the courses which they take. Additionally, students shall see total hours that they attend for each course and see the notifications from lecturers. Second type of actor is lecturer and lecturers also shall register to the system and enter the courses and the sections of the course which they give. Third type of actor is admin and admin shall maintain the system. Fourth type of the actor is BLE Beacon device and BLE Beacon device shall decide which phones is in the range, which phones stay in the range with the necessary time amount and which phone belongs to which student during the both lectures and exams. Then, BLE Beacons shall send this information to the system to be tracked for each student. 

# **2.	OVERALL DESCRIPTION**

## **2.1.	Product Perspective**

### **2.1.1. Development Methodology**

We have planned to use one of the agile software development methodology and we think that Scrum methodology is the most beneficial methodology for this project. Scrum has its own features which is dividing the workload into sprints and each sprint should be completed within the same period which is performed 30 days on average. After each sprint, a part of project has been done and every part of project has been certified by customer. Additionally, in Scrum, there are 15 minutes daily meetings before the work. In these meetings, team can have a chance to discuss about the sprint and its workload. 

Despite the disadvantages, Scrum provides to solve the most difficult issue which is the changing in the requirements and the complexity comes from changing in the requirements that the development teams and companies must always cope with. In every software project, requirements do not stay as they were at the beginning, stakeholders always try to change the requirements and this issue is the most difficult issue that companies and development teams deal with. In agile methodologies and in especially Scrum methodology, changing in the requirements can be easily handled because when the work is divided into sub-works, requirements that should be done also divided into the small parts. So, when a change should be done in some requirements, instead of changing the whole project’s process, changing the sprints’ workload does not provide a huge complexity in project. Thus, project can be easily handled and processed by development team with a small amount of complexity.

## **2.2. 	User Characteristic**

### **2.2.1. Students**

**2.2.1.1.** Student must be a student at Çankaya University. 

**2.2.1.2.** Student must take the related courses in the semester.

### **2.2.2. Teachers**

**2.2.2.1.** Teacher must be a lecturer at Çankaya University.

**2.2.2.2.** Teacher must give the related courses in the semester.

**2.2.2.3.** Teacher must know how to use the system.

### **2.2.3. Admin**

**2.2.3.1.** Admin must be employee at Çankaya University.

**2.2.3.2.** Admin must have knowledge of software maintenance process.

**2.2.3.3.** Admin must have enough authority to edit user data on the software.

**2.2.3.4.** Admin must have knowledge of Android operating system.

# **3.  	REQUIREMENTS SPECIFICATION**

## **3.1. External Interface Requirements**

### **3.1.1. User Interfaces**

	The user interface will be worked on mobile phones which has Android operating system version 5.1 or above.

### **3.1.2. Hardware Interfaces**

	Due to BLE beacon is a Bluetooth Technology, our application will require working Bluetooth hardware on the mobile phones of students.

### **3.1.3. Software Interfaces**

	There are not any external software interface requirements.

### **3.1.4. Communications Interfaces**

	There are not any external communications interface requirements.

## **3.2. Functional Requirements**

### **3.2.1. Login System Use Case**

//TODO

### **3.2.2. Registration System Use Case**

//TODO

### **3.2.3. Tracking Attendance Use Case**

//TODO

### **3.2.4. Secure Mode Use Case**

//TODO

### **3.2.5. Regular Mode Use Case**

//TODO

### **3.2.6. Course Validation Use Case**
