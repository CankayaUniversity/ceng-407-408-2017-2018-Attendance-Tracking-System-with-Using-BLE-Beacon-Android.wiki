# **Test Plan, Test Design Specifications and Test Cases**

# **Attendance Tracking System with Using BLE Beacon and Android Platform**

**Melihsah Akin, Berkan Gurel and Mertcan Kokcur**

**Department of Computer Engineering, Cankaya University**

**14,03,2018, Version 1.1**


# **TABLE OF CONTENTS**

[1. INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#1introduction)

[1.1. Version Control](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#11-version-control)

[1.2. Overview](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#12-overview)

[1.3. Scope](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#13-scope)

[1.4. Terminology](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#14-terminology)

[2. FEATURES TO BE TESTED](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#2features-to-be-tested)

[2.1. Graphical User Interface](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#21-graphical-user-interface-gui)

[2.2. Regular Mode Attendance Tracking System](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#22-regular-mode-attendance-tracking-system-rm)

[2.3. Secure Mode Attendance Tracking System](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#23-secure-mode-attendance-tracking-system-sm)

[2.4. Reporting System](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#24-reporting-systemrs)

[3. ITEM PASS/FAIL CRITERIA](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#3item-passfail-criteria)

[3.1. Exit Criteria](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#31-exit-criteria)

[4. REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#4references)

[5. TEST DESIGN SPECIFICATIONS](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#5test-design-specifications)

[5.1. Graphical User Interfaces](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#51-graphical-user-interfaces)

[5.1.1. Subfeatures to be tested](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#511-subfeatures-to-be-tested)

[5.1.2. Test Cases](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#512-test-cases)

[5.2. Regular Mode Attendance Tracking System](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#52-regular-mode-attendance-tracking-system-rm)

[5.2.1. Subfeatures to be tested](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#521-subfeatures-to-be-tested)

[5.2.2. Test Cases](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#522-test-cases)

[5.3. Secure Mode Attendance Tracking System](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#53-secure-mode-attendance-tracking-system-sm)

[5.3.1. Subfeatures to be tested](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#531-subfeatures-to-be-tested)

[5.3.2. Test Cases](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#532-test-cases)

[5.4. Reporting System](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#54-reporting-system-rs)

[5.4.1. Subfeatures to be tested](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#541-subfeatures-to-be-tested)

[5.4.2. Test Cases](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#542-test-cases)

[6. DETAILED TEST CASES](https://github.com/CankayaUniversity/ceng-407-408-Attendance-Tracking-System-with-Using-BLE-Beacon-Android/wiki/Test-Plan,-Test-Design-Specifications-and-Test-Cases#6detailed-test-cases)
# **1.	INTRODUCTION**

## **1.1 	Version Control**

| Version No | Description of Changes | Date |         
| --- | --- | --- |
| 1.0 | First Version | April 19, 2018 |
| 1.1 | Second Version | April 26, 2018 |
| 1.2 | Third Version | May 02, 2018 |

## **1.2 	Overview**

Our three modes which are Regular and Secure Attendance Tracking System and Reporting System and all interfaces will be tested.

## **1.3 	Scope**

This document gives a brief description about what will be our test cases when we are testing our system.

## **1.4 	Terminology**

| Acronym | Definition |
| --- | --- |
| GUI | Graphical User Interface |
| RM | Regular Mode |
| SM | Secure Mode |
| RS | Reporting System |

# **2.	FEATURES TO BE TESTED**

This section provides a brief description about our components that will be tested during and after the development.

## **2.1 	Graphical User Interface (GUI)**

This feature mainly contains all the buttons, check boxes and similar interface attributes that ease the usage of our application

## **2.2 	Regular Mode Attendance Tracking System (RM)**

This feature mainly contains the attendance tracking with the Beacon device and updating the attendance status of each student. 

## **2.3 	Secure Mode Attendance Tracking System (SM)**

This feature is designed with the idea that attendances can be tracked more secure in the exams. Students should take and upload the pictures to be marked as attended.

## **2.4 	Reporting System(RS)**

This feature provides daily, weekly, monthly and semester report for both lecturers and students with their own needs. 

# **3.	ITEM PASS/FAIL CRITERIA**

## **3.1 	Exit Criteria**

•	100% of the test cases are executed
•	100% of the test cases passed
•	All High, Medium and Low Priority test cases passed

# **4.	REFERENCES**

[1] 	Group17_SRS_V0.6, December 10, 2017

[2] 	Group17_SDD_V0.7, December 31, 2017  

# **5.	TEST DESIGN SPECIFICATIONS**

## **5.1 	Graphical User Interfaces**

### **5.1.1 Subfeatures to be tested**

**5.1.1.1	Login Page Button (GUI.LGNP_BTN)**

All participants have to login to the system. After selecting “Login” button, login interface shall be shown.

**5.1.1.2	Register Page Button (GUI.RGSP_BTN)**

Register interface shall be displayed with selecting “Register” button.

**5.1.1.3	Student Login Button (GUI.SLGN_BTN)**

Student must login by a valid student ID number and password for using the system.

**5.1.1.4	Lecturer Login Button (GUI.LLGN_BTN)**

Lecturer must login by a valid e-mail address and password for tracking and monitoring attendance information of students.

**5.1.1.5	Admin Login Button (GUI.ALGN_BTN)**

Admin must login by a valid username and password for managing the both lecturers’ and students’ account.

**5.1.1.6	Logout Button (GUI.LOUT_BTN)**

All participants should be logged out successfully after selecting the “Logout” button.

**5.1.1.7	Show Report Button (GUI.SR_BTN)**

After selecting “Show Report” button from the navigation bar which should be placed the left-side of the welcome page, reporting interface shall be appeared.

**5.1.1.8	Settings Button (GUI.SB_BTN)**

After selecting “Settings” button from the navigation bar which should be placed left-side of the welcome page, settings panel should be appeared.

**5.1.1.9	Initiate Services Button (GUI.INITS_BTN)**

After selecting “Initiate Services” button, Bluetooth Detection Services shall be initiated for the regular attendance tracking mode.

**5.1.1.10	Course Assignment Button (GUI.CAS_BTN)**

After selecting “Course Assignment” button, “Course Assignment” interface should be displayed according to the account type.

**5.1.1.11	Change Password Button (GUI.CP_BTN)**

After selecting “Change Password” button, an interface which includes the necessary text boxes should be appeared and an e-mail which includes a random generated code should be sent the participant’s e-mail. 

**5.1.1.12	Delete Student Button (GUI.DS_BTN)**

Admin can delete a student by selecting “Delete Student” button.

**5.1.1.13	Delete Lecturer Button (GUI.DL_BTN)**

Admin can delete a lecturer by entering validation code and selecting “Delete Lecturer” button.

**5.1.1.14	Show List of Students Button (GUI.SLS_BTN)**

After selecting “Show List of Students” button, a list of registered students shall be displayed.

**5.1.1.15	Search Student Button (GUI.SS_BTN)**

After selecting “Search Student” button, a text box should be displayed and all results that includes the searching parameter should be displayed.

**5.1.1.16	Search Lecturer Button (GUI.SL_BTN)**

After selecting “Search Lecturer” button, a text box should be displayed and all results that includes the searching parameter should be displayed.

**5.1.1.17	Add Course Assignment Button (GUI.ACA_BTN)**

Admin can add a relationship between student or lecturer and the courses with selecting “Add Course Assignment” from the administration menu.

**5.1.1.18	Update Course Assignment Button (GUI.UCA_BTN)**

Admin can update relationship between student or lecturer and a course or section with selecting “Update Course Assignment” from the administration menu.

**5.1.1.19	Delete Course Assignment Button (GUI.DCA_BTN)**

Admin can delete relationship between student or lecturer and a course or section with selecting “Delete Course Assignment” from the administration menu.

**5.1.1.20	Add Admin Button (GUI.AD_BTN)**

Admin can create a new admin record with selecting “Add Admin” from the administration menu.

**5.1.1.21**	Delete Admin Button (GUI.DA_BTN)

Admin can delete admin from the system with selecting “Delete Admin” from the administration menu.

### **5.1.2 Test Cases**

|                 |              |          |                                                                                | 
|-----------------|--------------|----------|--------------------------------------------------------------------------------| 
| TC ID           | Requirements | Priority | Scenario Description                                                           | 
| GUI.LGNP_BTN.01 | 3.2.1        | H        | Select “Login” button. After the selection, login interface will be displayed. | 


|                 |              |          |                                                                                      | 
|-----------------|--------------|----------|--------------------------------------------------------------------------------------| 
| TC ID           | Requirements | Priority | Scenario Description                                                                 | 
| GUI.RGSP_BTN.01 | 3.2.2        | H        | Select “Register” button. After the selection, register interface will be displayed. | 


|                 |              |          |                                                 | 
|-----------------|--------------|----------|-------------------------------------------------| 
| TC ID           | Requirements | Priority | Scenario Description                            | 
| GUI.SLGN_BTN.01 | 3.2.1        | L        | Enter a valid student ID number and password.   | 
| GUI.SLGN_BTN.02 | 3.2.1        | L        | Enter an invalid student ID number or password. | 




|                 |              |          |                                                       | 
|-----------------|--------------|----------|-------------------------------------------------------| 
| TC ID           | Requirements | Priority | Scenario Description                                  | 
| GUI.LLGN_BTN.01 | 3.2.1        | L        | Enter a valid lecturer e-mail address and password.   | 
| GUI.LLGN_BTN.02 | 3.2.1        | L        | Enter an invalid lecturer e-mail address or password. | 


|                 |              |          |                                              | 
|-----------------|--------------|----------|----------------------------------------------| 
| TC ID           | Requirements | Priority | Scenario Description                         | 
| GUI.ALGN_BTN.01 | 3.2.1        | L        | Enter a valid admin username and password.   | 
| GUI.ALGN_BTN.02 | 3.2.1        | L        | Enter an invalid admin username or password. | 


|                 |              |          |                                                                                                                      | 
|-----------------|--------------|----------|----------------------------------------------------------------------------------------------------------------------| 
| TC ID           | Requirements | Priority | Scenario Description                                                                                                 | 
| GUI.LOUT_BTN.01 | 3.2.1        | M        | Select “Logout” button. After the selection, actor will logout from the system and main interface will be displayed. | 

|               |              |          |                                                                                   | 
|---------------|--------------|----------|-----------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                              | 
| GUI.SR_BTN.01 | 3.2.5        | H        | Select “Show Report” button. After the selection, report interface will be shown. | 
  

|               |              |          |                                                                                                                                                        | 
|---------------|--------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                                                                                   | 
| GUI.SB_BTN.01 | 3.2.1        | M        | Select “Settings” button. After the selection, an editable panel that contains information of the actor who logged in to the system will be displayed. | 




|                  |              |          |                                                                                                                                                 | 
|------------------|--------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------| 
| TC ID            | Requirements | Priority | Scenario Description                                                                                                                            | 
| GUI.INITS_BTN.01 | 3.2.3        | H        | Give permission to the system to access Bluetooth Services of the mobile device.                                                                | 
| GUI.INITS_BTN.02 | 3.2.3        | H        | Select “Initiate Services” button. After the selection, Bluetooth Detection Service of the mobile phone will be initiated for the Regular Mode. | 


|                |              |          |                                                                                                        | 
|----------------|--------------|----------|--------------------------------------------------------------------------------------------------------| 
| TC ID          | Requirements | Priority | Scenario Description                                                                                   | 
| GUI.CAS_BTN.01 | 3.2.6-3.2.7  | H        | Select “Course Assignment” button. After the selection, course assignment interface will be displayed. | 


|               |              |          |                                                                                                                    | 
|---------------|--------------|----------|--------------------------------------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                                               | 
| GUI.CP_BTN.01 | 3.2.1        | M        | Select “Change Password” button. After the selection, the password of the logged in to the system will be changed. | 


|               |              |          |                                                                  | 
|---------------|--------------|----------|------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                             | 
| GUI.DS_BTN.01 | 3.2.8        | L        | Delete one of the student by entering a valid student ID number. | 


|               |              |          |                                                                                            | 
|---------------|--------------|----------|--------------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                       | 
| GUI.DL_BTN.01 | 3.2.8        | L        | Delete one of the lecturer by entering a valid lecturer name, surname and validation code. | 


|                |              |          |                                                      | 
|----------------|--------------|----------|------------------------------------------------------| 
| TC ID          | Requirements | Priority | Scenario Description                                 | 
| GUI.SLS_BTN.01 | 3.2.8        | L        | A list of the registered students will be displayed. | 


|               |              |          |                                                                                                    | 
|---------------|--------------|----------|----------------------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                               | 
| GUI.SS_BTN.01 | 3.2.8        | L        | Search and display a registered student by entering a valid student ID number or name and surname. | 


|               |              |          |                                                                                                  | 
|---------------|--------------|----------|--------------------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                             | 
| GUI.SL_BTN.01 | 3.2.8        | L        | Search and display a registered lecturer by entering a valid e-mail address or name and surname. | 

|                |              |          |                                                                   | 
|----------------|--------------|----------|-------------------------------------------------------------------| 
| TC ID          | Requirements | Priority | Scenario Description                                              | 
| GUI.ACA_BTN.01 | 3.2.8        | M        | Select course and section to add a relationship with found actor. | 


|                |              |          |                                                                | 
|----------------|--------------|----------|----------------------------------------------------------------| 
| TC ID          | Requirements | Priority | Scenario Description                                           | 
| GUI.UCA_BTN.01 | 3.2.8        | M        | Update a course and section relationship with the found actor. | 


|                |              |          |                                                                | 
|----------------|--------------|----------|----------------------------------------------------------------| 
| TC ID          | Requirements | Priority | Scenario Description                                           | 
| GUI.DCA_BTN.01 | 3.2.8        | M        | Delete a course and section relationship with the found actor. | 


|               |              |          |                                                                                                     | 
|---------------|--------------|----------|-----------------------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                                | 
| GUI.AD_BTN.01 | 3.2.8        | L        | Select “Add Admin” button. After selecting, new admin information will be registered to the system. | 


|               |              |          |                                                                                         | 
|---------------|--------------|----------|-----------------------------------------------------------------------------------------| 
| TC ID         | Requirements | Priority | Scenario Description                                                                    | 
| GUI.DA_BTN.01 | 3.2.8        | L        | Select “Delete Admin” button. After selecting, delete the admin record from the system. | 


## **5.2 	Regular Mode Attendance Tracking System (RM)**

### **5.2.1. Subfeatures to be tested**

**5.2.1.1	Scan Beacon (RM.SCANB)**

The system shall scan nearby beacons on background. For that reason mobile device should have Bluetooth Services and Bluetooth Detection Services on that mobile device must be initialized before scanning. 

**5.2.1.2	Capture Time Log Entry (RM.CTLE)**

In regular mode, if there is an interaction between the mobile device of the student and beacon, system shall store record of time log entries to decide whether the student is attended to the class activity or not.  

**5.2.1.3	Show Attendance Log (RM.SAL)**

Lecturer can list of the attended and absent students in the current class. 




### **5.2.2 Test Cases**


|             |              |          |                                                                                              | 
|-------------|--------------|----------|----------------------------------------------------------------------------------------------| 
| TC ID       | Requirements | Priority | Scenario Description                                                                         | 
| RM.SCANB.01 | 3.2.3        | H        | Do not give necessary permissions to the application                                         | 
| RM.SCANB.02 | 3.2.3        | H        | Give permission to the system for accessing Bluetooth Detection Services                     | 
| RM.SCANB.03 | 3.2.3        | H        | Scan nearby beacons in the classroom continuously.                                           | 
| RM.CTLE.01  | 3.2.3        | H        | If there is a connection between the mobile device and the beacon, capture time log entries. | 
| RM.CTLE.02  | 3.2.3        | H        | Store capture time log entries on the database.                                              | 



|            |              |          |                                                                                                          | 
|------------|--------------|----------|----------------------------------------------------------------------------------------------------------| 
| TC ID      | Requirements | Priority | Scenario Description                                                                                     | 
| RM.SAL.01 | 3.2.3        | M        | After selecting “Show Attendence Log” button, a list of attended and absent students shall be displayed. | 


## **5.3 	Secure Mode Attendance Tracking System (SM)**

### **5.3.1. Subfeatures to be tested**

**5.3.1.1	Take Image (SM.TI)**

Student’s phone camera shall be opened and student shall be able to take a photograph of himself with selecting “Take Image” button.

**5.3.1.2	Upload Image (SM.UI)**

Students can upload image to the remote server, if he/she took image already.

**5.3.1.3	Show Image (SM.SI)**

Lecturer can see uploaded images which are on the remote server as a list of images. 

**5.3.1.4	Take Attendance (SM.TA)**

Lecturer can mark the student as attended the class activity by checking checkboxes near the images. If the lecturer do not mark the student as attended, student shall be absent for that class.

### **5.3.2. Test Cases**

|          |              |          |                                                                                                                       | 
|----------|--------------|----------|-----------------------------------------------------------------------------------------------------------------------| 
| TC ID    | Requirements | Priority | Scenario Description                                                                                                  | 
| SM.TI.01 | 3.2.4        | H        | Give permission to the application for accessing the camera of the mobile device and then select “Take Image” button. | 
| SM.TI.02 | 3.2.4        | H        | Take a face photograph. After taking, the location of the photograph will be recorded.                                | 
| SM.UI.01 | 3.2.4        | H        | Select “Upload Image” button. If there is not any taken photograph, a dialog message should be appearred.             | 
| SM.UI.02 | 3.2.4        | H        |  If there is taken photograph, it will be uploaded remote server properly.                                            | 



|          |              |          |                                                                                                                                                           | 
|----------|--------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------| 
| TC ID    | Requirements | Priority | Scenario Description                                                                                                                                      | 
| SM.SI.01 | 3.2.4        | H        | Select “Show Images” button. After selecting, all uploaded images will be listed from the remote server.                                                  | 
| SM.TA.01 | 3.2.4        | H        | Students will be marked as attended and recorded on the database with selecting the checkboxes near the images. Otherwise, they will be marked as absent. | 


### 5.4 	Reporting System (RS)

### **5.4.1 Subfeatures to be tested**

**5.4.1.1	Select Course (RS.SC)**

Student or lecturer can select a course from a dropdown list of courses that has a relationship with the participant who logged in to the system.

**5.4.1.2	Show Daily Report (RS.SDR)**

After selecting “Show Daily Report”, an appropriate interface that should include the check box to input the date. According to the selected check boxes displayed report shall be changed.

**5.4.1.3	Show Weekly Report (RS.SWR)**

After selecting “Show Weekly Report”, an appropriate interface that should include the check box to input the week. According to the selected check boxes displayed report shall be changed.

**5.4.1.4	Show Monthly Report (RS.SMR)**

After selecting “Show Monthly Report”, an appropriate interface that should include the check box to input the month. According to the selected check boxes displayed report shall be changed.

**5.4.1.5	Show Semester Report (RS.SR)**

After selecting “Show Semester Report”, a report should be generated for the whole semester related with the selected course.

**5.4.1.6	Report for Lecturer (RS.RFL)**

After selecting “Report for Lecturer” button, a report that includes the information of courses that lecturer gives should be generated.

**5.4.1.7	Report for Student (RS.RFS)**

After selecting “Report for Student” button, a report that includes the information of courses that student takes should be generated.

### **5.4.2 Test Cases**

|           |              |          |                                                                                                         | 
|-----------|--------------|----------|---------------------------------------------------------------------------------------------------------| 
| TC ID     | Requirements | Priority | Scenario Description                                                                                    | 
| RS.SC.01  | 3.2.5        | M        | Select a course related with the participant logged in to the system from dropdown list.                | 
| RS.SDR.01 | 3.2.5        | M        | Select “Show Daily Report”. After selecting, report interface will be displayed with a callender.       | 
| RS.SDR.02 | 3.2.5        | M        | Select check boxes on the calander to update the reporting table according to the selected check boxes. | 
| RS.SWR.01 | 3.2.5        | M        | Select “Show Weekly Report”. After selecting, report interface will be displayed with a callender.      | 
| RS.SWR.02 | 3.2.5        | M        | Select check boxes on the calander to update the reporting table according to the selected check boxes. | 
| RS.SMR.01 | 3.2.5        | M        | Select “Show Monthly Report”. After Selecting, report interface will be displayed with a callender.     | 
| RS.SMR.02 | 3.2.5        | M        | Select check boxes on the calander to update the reporting table according to the selected check boxes. | 


|           |              |          |                                                                                                | 
|-----------|--------------|----------|------------------------------------------------------------------------------------------------| 
| TC ID     | Requirements | Priority | Scenario Description                                                                           | 
| RS.RFL.01 | 3.2.5        | H        | Generate a report that includes attendance information of the courses that the lecturer gives. | 
| RS.RFL.02 | 3.2.5        | M        | Generated report will be displayed on the report interface.                                    | 


|           |              |          |                                                                                               | 
|-----------|--------------|----------|-----------------------------------------------------------------------------------------------| 
| TC ID     | Requirements | Priority | Scenario Description                                                                          | 
| RS.RFS.01 | 3.2.5        | H        | Generate a report that includes attendance information of the courses that the student takes. | 
| RS.RFS.02 | 3.2.5        | M        | Generated report will be displayed on the report interface.                                   | 

# **6.	Detailed Test Cases**

## **6.1 	GUI.LGNP_BTN.01**

|                       |                                                                                                          | 
|-----------------------|----------------------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.LGNP_BTN.01                                                                                          | 
| Purpose               | Opens login interface correctly                                                                          | 
| Requirements          | 3.2.1                                                                                                    | 
| Priority              | High                                                                                                     | 
| Estimated Time Needed | 1 Minute                                                                                                 | 
| Dependency            | Application is executed                                                                                  | 
| Setup                 | Application should setup on the mobile phone                                                             | 
| Procedure             | [A01] Click “Login” button.                                                                              | 
|                       | [V01] Observe that the login interface that includes “Login as Lecturer” and “Login as Student” buttons. | 
| Cleanup               | Go back to the main page                                                                                 | 


## **6.2 	GUI.RGSP_BTN.01**

|                       |                                                                                                     | 
|-----------------------|-----------------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.RGSP_BTN.01                                                                                     | 
| Purpose               | Opens registration interface correctly.                                                             | 
| Requirements          | 3.2.2                                                                                               | 
| Priority              | High                                                                                                | 
| Estimated Time Needed | 1 Minute                                                                                            | 
| Dependency            | Application is executed                                                                             | 
| Setup                 | Application should setup on the mobile phone                                                        | 
| Procedure             | [A01] Click “Registration” button.                                                                  | 
|                       | [V01] Observe that the registration interface that includes “Lecturer” and “Student” radio buttons. | 
| Cleanup               | Go back to the main page                                                                            | 




## **6.3 	GUI.SLGN_BTN.01**

|                       |                                                                       |  |  
|-----------------------|-----------------------------------------------------------------------|--| 
| TC_ID                 | GUI.SLGN_BTN.01                                                       |  | 
| Purpose               | Enter a valid student number and password.                            |  | 
| Requirements          | 3.2.1                                                                 |  | 
| Priority              | Low                                                                   |  | 
| Estimated Time Needed | 2 Minute                                                              |  |
| Dependency            | -                                                                     |  | 
| Setup                 | A student user should be created.                                     |  |
| Procedure             | [A01] Go to the Login page                                            |  | 
|                       | [A02] Enter a valid student number and password.                      |  | 
|                       | [A03] Click on the “Login” button.                                    |  | 
|                       | [V01] Observe that login is successful and student page is displayed. |  | 
| Cleanup               | Logout                                                                |  | 



## **6.4 	GUI.SLGN_BTN.02**

|                       |                                                                     |  |  
|-----------------------|---------------------------------------------------------------------|--| 
| TC_ID                 | GUI.SLGN_BTN.02                                                     |  |
| Purpose               | Enter a invalid student number or password.                         |  | 
| Requirements          | 3.2.1                                                               |  | 
| Priority              | Low                                                                 |  |
| Estimated Time Needed | 2 Minute                                                            |  |
| Dependency            | -                                                                   |  |
| Setup                 | A student user should be created.                                   |  |
| Procedure             | [A01] Go to the Login page.                                         |  |
|                       | [A02] Enter an invalid student number or password.                  |  |
|                       | [A03] Click on the “Login” button.                                  |  |
|                       | [V01] Observe that “Student number or password is invalid” message. |  |
| Cleanup               | Close login interface                                               |  |


## **6.5 	GUI.LLGN_BTN.01**

|                       |                                                                        |  |  
|-----------------------|------------------------------------------------------------------------|--|
| TC_ID                 | GUI.LLGN_BTN.01                                                        |  |
| Purpose               | Enter a valid e-mail and password.                                     |  |
| Requirements          | 3.2.1                                                                  |  |
| Priority              | Low                                                                    |  |
| Estimated Time Needed | 2 Minute                                                               |  |
| Dependency            | -                                                                      |  | 
| Setup                 | A lecturer user should be created.                                     |  | 
| Procedure             | [A01] Go to the Login page.                                            |  | 
|                       | [A02] Enter a valid lecturer e-mail and password.                      |  | 
|                       | [A03] Click on the “Login” button.                                     |  |
|                       | [V01] Observe that login is successful and lecturer page is displayed. |  | 
| Cleanup               | Logout                                                                 |  | 


## **6.6 	GUI.LLGN_BTN.02**

|                       |                                                                     |  |  
|-----------------------|---------------------------------------------------------------------|--| 
| TC_ID                 | GUI.LLGN_BTN.02                                                     |  | 
| Purpose               | Enter an invalid e-mail or password.                                |  |
| Requirements          | 3.2.1                                                               |  |
| Priority              | Low                                                                 |  | 
| Estimated Time Needed | 2 Minute                                                            |  | 
| Dependency            | -                                                                   |  | 
| Setup                 | A lecturer user should be created.                                  |  | 
| Procedure             | [A01] Go to the Login page.                                         |  | 
|                       | [A02] Enter an invalid lecturer e-mail or password.                 |  | 
|                       | [A03] Click on the “Login” button.                                  |  | 
|                       | [V01] Observe that “E-mail or password is invalid” message appears. |  | 
| Cleanup               | Close login interface                                               |  | 



## **6.7 	GUIALGN_BTN.01**

|                       |                                                                 |  | 
|-----------------------|-----------------------------------------------------------------|--|
| TC_ID                 | GUI.ALGN_BTN.01                                                 |  |
| Purpose               | Enter a valid username and password.                            |  | 
| Requirements          | 3.2.1                                                           |  |
| Priority              | Low                                                             |  |
| Estimated Time Needed | 2 Minute                                                        |  |
| Dependency            | -                                                               |  | 
| Setup                 | An admin user should be created.                                |  | 
| Procedure             | [A01] Go to the Login page.                                     |  | 
|                       | [A02] Enter a valid admin username and password.                |  | 
|                       | [A03] Click on the “Login” button.                              |  | 
|                       | [V01] Observe that login is successful and admin panel appears. |  | 
| Cleanup               | Logout                                                          |  | 


## **6.8 	GUI.ALGN_BTN.02**

|                       |                                                                       |  | 
|-----------------------|-----------------------------------------------------------------------|--| 
| TC_ID                 | GUI.ALGN_BTN.02                                                       |  | 
| Purpose               | Enter an invalid username or password.                                |  | 
| Requirements          | 3.2.1                                                                 |  | 
| Priority              | Low                                                                   |  | 
| Estimated Time Needed | 2 Minute                                                              |  | 
| Dependency            | -                                                                     |  | 
| Setup                 | An admin user should be created.                                      |  | 
| Procedure             | [A01] Go to the Login page.                                           |  | 
|                       | [A02] Enter an invalid admin username or password.                    |  | 
|                       | [A03] Click on the “Login” button.                                    |  |
|                       | [V01] Observe that “Username or password is invalid” message appears. |  |
| Cleanup               | Close login interface                                                 |  | 


## **6.9 	GUI.LOUT_BTN.01**

|                       |                                              | 
|-----------------------|----------------------------------------------| 
| TC_ID                 | GUI.LOUT_BTN.01                              | 
| Purpose               | Terminate the session.                       | 
| Requirements          | 3.2.1                                        | 
| Priority              | Medium                                       | 
| Estimated Time Needed | 1 Minute                                     | 
| Dependency            | An actor should login the system.            | 
| Setup                 | One of the actor accounts should be created. | 
| Procedure             | [A01] Click on the “Logout” button.          | 
|                       | [V01] Observe that main interface appears.   | 
| Cleanup               | Close the application                        | 


## **6.10 	GUI.SR_BTN.01**

|                       |                                                                   | 
|-----------------------|-------------------------------------------------------------------| 
| TC_ID                 | GUI.SR_BTN.01                                                     | 
| Purpose               | Open report interface correctly.                                  | 
| Requirements          | 3.2.5                                                             | 
| Priority              | High                                                              | 
| Estimated Time Needed | 2 Minute                                                          | 
| Dependency            | A lecturer or student should login the system.                    | 
| Setup                 | A lecturer or student account should be created.                  | 
| Procedure             | [A01] Go to the navigation menu from the left-side of the screen. | 
|                       | [A02] Click “Show Report” button                                  | 
|                       | [V01] Observe that reporting interface appears.                   | 
| Cleanup               | Close report interface                                            | 


## **6.11 	GUI.SB_BTN.01**

|                       |                                                                              | 
|-----------------------|------------------------------------------------------------------------------| 
| TC_ID                 | GUI.SB_BTN.01                                                                | 
| Purpose               | Open Settings Panel correctly.                                               | 
| Requirements          | 3.2.1                                                                        | 
| Priority              | Medium                                                                       | 
| Estimated Time Needed | 2 Minute                                                                     | 
| Dependency            | A lecturer or student should login the system.                               | 
| Setup                 | A lecturer or student account should be created.                             | 
| Procedure             | [A01] Go to the navigation menu from the left-side of the screen.            | 
|                       | [A02] Click “Settings” button                                                | 
|                       | [V01] Observe that settings panel appears with the information of the actor. | 
| Cleanup               | Close settings panel                                                         | 


## **6.12 	GUI.INITS_BTN.01**

|                       |                                                                                    | 
|-----------------------|------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.INITS_BTN.01                                                                   | 
| Purpose               | Taking permission from the student for accsessing Bluetooth Services.              | 
| Requirements          | 3.2.3                                                                              | 
| Priority              | High                                                                               | 
| Estimated Time Needed | 1 Minute                                                                           | 
| Dependency            | Mobile device should have Bluetooth Service. Student login test cases should pass. | 
| Setup                 | Login to the system as student.                                                    | 
| Procedure             | [A01] Click “Allow” button on the appeared permission dialog.                      | 
|                       | [V01] Observe that the application can reach Bluetooth Services.                   | 
| Cleanup               | Disable Bluetooth Services                                                         | 



## **6.13 	GUI.INITS_BTN.02**

|                       |                                                                                                                                                      | 
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.INITS_BTN.02                                                                                                                                     | 
| Purpose               | Initiate Bluetooth Services to communicate with the beacons.                                                                                         | 
| Requirements          | 3.2.3                                                                                                                                                | 
| Priority              | High                                                                                                                                                 | 
| Estimated Time Needed | 1 Minute                                                                                                                                             | 
| Dependency            | Mobile device should have Bluetooth Service. Student should allow the application to reach Bluetooth Services. Student login test cases should pass. | 
| Setup                 | Login to the system as student and select Initiate Services button.                                                                                  | 
| Procedure             | [A01] Click “Allow” button on the appeared permission dialog.                                                                                        | 
|                       | [V01] Observe that “Bluetooth services is running” message is displayed.                                                                             | 
| Cleanup               | Disable Bluetooth Services                                                                                                                           | 


## **6.14 	GUI.CAS_BTN.01**

|                       |                                                                                              | 
|-----------------------|----------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.CAS_BTN.01                                                                               | 
| Purpose               | Open course assignment interface correctly.                                                  | 
| Requirements          | 3.2.6-3.2.7                                                                                  | 
| Priority              | High                                                                                         | 
| Estimated Time Needed | 2 Minute                                                                                     | 
| Dependency            | Student login or lecturer login test cases should pass.                                      | 
| Setup                 | Login to the system as student or lecturer. Courses and secitons are added to the database.  | 
| Procedure             | [A01] Go to the navigation menu from the left-side of the screen.                            | 
|                       | [A02] Click “Course Assignment” button.                                                      | 
|                       | [V01] Observe that course assignment interface appears                                       | 
| Cleanup               | Close course assignment interface                                                            | 

## **6.15 	GUI.CP_BTN.01**

|                       |                                                                                                | 
|-----------------------|------------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.CP_BTN.01                                                                                  | 
| Purpose               | Password change request of the participant who is logged in to the system                      | 
| Requirements          | 3.2.1                                                                                          | 
| Priority              | Medium                                                                                         | 
| Estimated Time Needed | 1 Minute                                                                                       | 
| Dependency            | Student login or Lecturer login test cases should pass. Internet connection is required.       | 
| Setup                 | Login to the system as student or lecturer.                                                    | 
| Procedure             | [A01] Go to the navigation menu from the left-side of the screen.                              | 
|                       | [A02] Click “Settings” button.                                                                 | 
|                       | [A03] Click “Change Password” button.                                                          | 
|                       | [V01] Observe that “Change password link is send to your e-mail address” message is displayed. | 
| Cleanup               | Close the settings panel.                                                                      | 


## **6.16 	GUI.DS_BTN.01**

|                       |                                                                                 | 
|-----------------------|---------------------------------------------------------------------------------| 
| TC_ID                 | GUI.CP_DS_BTN.01                                                                | 
| Purpose               | Delete student record from the database properly.                               | 
| Requirements          | 3.2.8                                                                           | 
| Priority              | Low                                                                             | 
| Estimated Time Needed | 2 Minute                                                                        | 
| Dependency            | Admin login test case should pass.                                              | 
| Setup                 | Login to the system as admin.                                                   | 
| Procedure             | [A01] Click “Delete Student” button from the administration menu.               | 
|                       | [A02] Enter a valid student ID number                                           | 
|                       | [A03] Click “Delete” button.                                                    | 
|                       | [V01] Observe that “Student is deleted successfully from the database” message. | 
| Cleanup               | Close student deletion page                                                     | 


## **6.17 	GUI.DL_BTN.01**

|                       |                                                                                  | 
|-----------------------|----------------------------------------------------------------------------------| 
| TC_ID                 | GUI.DL_BTN.01                                                                    | 
| Purpose               | Delete lecturer record from the database properly.                               | 
| Requirements          | 3.2.8                                                                            | 
| Priority              | Low                                                                              | 
| Estimated Time Needed | 2 Minute                                                                         | 
| Dependency            | Admin login test case should pass.                                               | 
| Setup                 | Login to the system as admin.                                                    | 
| Procedure             | [A01] Click “Delete Lecturer” button from the administration menu.               | 
|                       | [V01] Observe that lecturer deletion page is opened.                             | 
|                       | [A02] Enter a valid lecturer name, surname and validation code.                  | 
|                       | [A03] Click “Delete” button.                                                     | 
|                       | [V01] Observe that “Lecturer is deleted successfully from the database” message. | 
| Cleanup               | Close lecturer deletion page                                                     | 


## **6.18 	GUI.SLS_BTN.01**

|                       |                                                                                            | 
|-----------------------|--------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.DL_BTN.01                                                                              | 
| Purpose               | List registered students on the system.                                                    | 
| Requirements          | 3.2.8                                                                                      | 
| Priority              | Low                                                                                        | 
| Estimated Time Needed | 1 Minute                                                                                   | 
| Dependency            | Admin login test case should pass.                                                         | 
| Setup                 | Login to the system as admin.                                                              | 
| Procedure             | [A01] Click “Show List of Students” button from the administration menu.                   | 
|                       | [V01] Observe that all of the registered students on the database is listed on the screen. | 
| Cleanup               | Go to administration panel                                                                 | 


## **6.19 	GUI.SS_BTN.01**

|                       |                                                                                                   | 
|-----------------------|---------------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.SS_BTN.01                                                                                     | 
| Purpose               | Search and display a registered student on the system.                                            | 
| Requirements          | 3.2.8                                                                                             | 
| Priority              | Low                                                                                               | 
| Estimated Time Needed | 1 Minute                                                                                          | 
| Dependency            | Admin login test case should pass.                                                                | 
| Setup                 | Login to the system as admin.                                                                     | 
| Procedure             | [A01] Click “Search Student” button from the administration menu.                                 | 
|                       | [V01] Observe that search student page is opened.                                                 | 
|                       | [A02] Enter a valid student ID number or student name and student surname.                        | 
|                       | [V01] Observe that information of the related student on the database is displayed on the screen. | 
| Cleanup               | Close search student page                                                                         | 



## **6.20 	GUI.SL_BTN.01**

|                       |                                                                                                    | 
|-----------------------|----------------------------------------------------------------------------------------------------| 
| TC_ID                 | GUI.SL_BTN.01                                                                                      | 
| Purpose               | Search and display a registered lecturer on the system.                                            | 
| Requirements          | 3.2.8                                                                                              | 
| Priority              | Low                                                                                                | 
| Estimated Time Needed | 1 Minute                                                                                           | 
| Dependency            | Admin login test case should pass.                                                                 | 
| Setup                 | Login to the system as admin.                                                                      | 
| Procedure             | [A01] Click “Search Lecturer” button from the administration menu.                                 | 
|                       | [V01] Observe that search lecturer page is opened.                                                 | 
|                       | [A02] Enter a valid lecturer e-mail or lecturer name and lecturer surname.                         | 
|                       | [V01] Observe that information of the related lecturer on the database is displayed on the screen. | 
| Cleanup               | Close search lecturer page                                                                         | 



## **6.21 	GUI.ACA_BTN.01**

|                       |                                                                                   | 
|-----------------------|-----------------------------------------------------------------------------------| 
| TC_ID                 | GUI.ACA_BTN.01                                                                    | 
| Purpose               | Add a course assignment to a student or a lecturer                                | 
| Requirements          | 3.2.8                                                                             | 
| Priority              | Medium                                                                            | 
| Estimated Time Needed | 1 Minute                                                                          | 
| Dependency            | Admin login, search student and search lecturer test cases should pass.           | 
| Setup                 | Login to the system as admin.                                                     | 
| Procedure             | [A01] Click “Course Assignment” button from the administration menu.              | 
|                       | [V01] Observe that course assignment panel is opened.                             | 
|                       | [A02] Click “Add Course Assignment” button.                                       | 
|                       | [A03] Search a student or lecturer                                                | 
|                       | [A04] Select a course and section information from dropdown lists.                | 
|                       | [V01] Observe that “Course assignment is done successfully” message is displayed. | 
| Cleanup               | Close add course assignment page                                                  | 


## **6.22 	GUI.UCA_BTN.01**

|                       |                                                                                   | 
|-----------------------|-----------------------------------------------------------------------------------| 
| TC_ID                 | GUI.UCA_BTN.01                                                                    | 
| Purpose               | Update a course assignment of a student or a lecturer                             | 
| Requirements          | 3.2.8                                                                             | 
| Priority              | Medium                                                                            | 
| Estimated Time Needed | 1 Minute                                                                          | 
| Dependency            | Admin login, search student and search lecturer test cases should pass.           | 
| Setup                 | Login to the system as admin.                                                     | 
| Procedure             | [A01] Click “Course Assignment” button from the administration menu.              | 
|                       | [V01] Observe that course assignment panel is opened.                             | 
|                       | [A02] Click “Update Course Assignment” button.                                    | 
|                       | [A03] Search a student or lecturer                                                | 
|                       | [V01] Observe that all course assignments of the searched participant is listed.  | 
|                       | [A05] Select a course assignment                                                  | 
|                       | [A06] Select new course and section from dropdown lists.                          | 
|                       | [V01] Observe that “Course assignment is updated” message is displayed.           | 
| Cleanup               | Close update course assignment page                                               | 

## **6.23 	GUI.DCA_BTN.01**

|                       |                                                                                   | 
|-----------------------|-----------------------------------------------------------------------------------| 
| TC_ID                 | GUI.DCA_BTN.01                                                                    | 
| Purpose               | Delete a course assignment of a student or a lecturer                             | 
| Requirements          | 3.2.8                                                                             | 
| Priority              | Medium                                                                            | 
| Estimated Time Needed | 1 Minute                                                                          | 
| Dependency            | Admin login, search student and search lecturer test cases should pass.           | 
| Setup                 | Login to the system as admin.                                                     | 
| Procedure             | [A01] Click “Course Assignment” button from the administration menu.              | 
|                       | [V01] Observe that course assignment panel is opened.                             | 
|                       | [A02] Click “Delete Course Assignment” button.                                    | 
|                       | [A03] Search a student or lecturer                                                | 
|                       | [V01] Observe that all course assignments of the searched participant is listed.  | 
|                       | [A05] Select a course assignment                                                  | 
|                       | [V01] Observe that “Course assignment is deleted” message is displayed.           | 
| Cleanup               | Close delete course assignment page                                               | 


## **6.24 	GUI.AD_BTN.01**

|                       |                                                                               | 
|-----------------------|-------------------------------------------------------------------------------| 
| TC_ID                 | GUI.AD_BTN.01                                                                 | 
| Purpose               | Create a new admin record for the system                                      | 
| Requirements          | 3.2.8                                                                         | 
| Priority              | Low                                                                           | 
| Estimated Time Needed | 1 Minute                                                                      | 
| Dependency            | Admin login test case is passed.                                              | 
| Setup                 | Login to the system as admin.                                                 | 
| Procedure             | [A01] Click “Add Admin” button from the administration menu.                  | 
|                       | [V01] Observe that create a new admin page is opened.                         | 
|                       | [A02] Enter username, password, name, surname and e-mail address information. | 
|                       | [V01] Observe that “A new admin is added successfully” message is displayed.  | 
| Cleanup               | Close create a new admin page                                                 | 



## **6.25 	GUI.DA_BTN.01**

|                       |                                                                           | 
|-----------------------|---------------------------------------------------------------------------| 
| TC_ID                 | GUI.DA_BTN.01                                                             | 
| Purpose               | Delete an admin from the system                                           | 
| Requirements          | 3.2.8                                                                     | 
| Priority              | Low                                                                       | 
| Estimated Time Needed | 1 Minute                                                                  | 
| Dependency            | Admin login test case is passed.                                          | 
| Setup                 | Login to the system as admin.                                             | 
| Procedure             | [A01] Click “Delete Admin” button from the administration menu.           | 
|                       | [V01] Observe that delete admin page is opened and all the admins listed. | 
|                       | [A02] Select an admin                                                     | 
|                       | [V01] Observe that “Admin is deleted” message is displayed.               | 
| Cleanup               | Close delete admin page                                                   | 


## **6.26 	RM.SCANB.01**

|                       |                                                                                           | 
|-----------------------|-------------------------------------------------------------------------------------------| 
| TC_ID                 | RM.SCANB.01                                                                               | 
| Purpose               | Do not give any permission to the application                                             | 
| Requirements          | 3.2.3                                                                                     | 
| Priority              | High                                                                                         | 
| Estimated Time Needed | 1 Minute                                                                                  | 
| Dependency            | Student login test case passed.                                                           | 
| Setup                 | Login to the system as student. “Initiate Service” button is selected.                    | 
| Procedure             | [A01] Disallow the application to reach Bluetooth Services of mobile device.              | 
|                       | [V01] Observe that the system informs the student about regular mode within in a message. | 
| Cleanup               | Go to welcome page                                                                        | 


## **6.27 	RM.SCANB.02**

|                       |                                                                           | 
|-----------------------|---------------------------------------------------------------------------| 
| TC_ID                 | RM.SCANB.02                                                               | 
| Purpose               | Give permission to the system for accessing Bluetooth Services            | 
| Requirements          | 3.2.3                                                                     | 
| Priority              | High                                                                         | 
| Estimated Time Needed | 1 Minute                                                                  | 
| Dependency            | Student login test case passed.                                           | 
| Setup                 | Login to the system as student. “Initiate Service” button is selected.    | 
| Procedure             | [A01] Allow the application to reach Bluetooth Services of mobile device. | 
|                       | [V01] Observe that “Bluetooth services is running” message is displayed.  | 
| Cleanup               | Go to welcome page                                                        | 


## **6.28 	RM.SCANB.03**

|                       |                                                                                | 
|-----------------------|--------------------------------------------------------------------------------| 
| TC_ID                 | RM.SCANB.03                                                                    | 
| Purpose               | Scan nearby beacons continuously                                               | 
| Requirements          | 3.2.3                                                                          | 
| Priority              | High                                                                              | 
| Estimated Time Needed | 40 Minute                                                                      | 
| Dependency            | Student login test case passed. Bluetooth services is working.                 | 
| Setup                 | Student should login the system.                                               | 
| Procedure             | [A01] Scanner is working on background.                                        | 
|                       | [V01] Observe that “scanning” message is displayed on top of the welcome page. | 
| Cleanup               | Bluetooth services is switched off.                                            | 


## **6.29 	RM.CTLE.01**

|                       |                                                                                                   | 
|-----------------------|---------------------------------------------------------------------------------------------------| 
| TC_ID                 | RM.CTLE.01                                                                                        | 
| Purpose               | Caputering time log entry every 10 seconds.                                                       | 
| Requirements          | 3.2.3                                                                                             | 
| Priority              | High                                                                                                | 
| Estimated Time Needed | 40 Minute                                                                                         | 
| Dependency            | Student login, Scan beacon test cases passed. Bluetooth services is running.                      | 
| Setup                 | Student should login the system.                                                                  | 
| Procedure             | [A01] Scanner is working on background.                                                           | 
|                       | [A02] System should capture time log entry every 10 seconds if there is a connection with beacon. | 
|                       | [V01] Latest captured time entry is displayed on the screen.                                      | 
| Cleanup               | Exit                                                                                              | 


## **6.30 	RM.CTLE.02**

|                       |                                                                                                   | 
|-----------------------|---------------------------------------------------------------------------------------------------| 
| TC_ID                 | RM.CTLE.02                                                                                        | 
| Purpose               | Store the captured time enry on the dabase                                                        | 
| Requirements          | 3.2.3                                                                                             | 
| Priority              | High                                                                                                 | 
| Estimated Time Needed | 40 Minute                                                                                         | 
| Dependency            | Student login, Scan beacon test cases passed. Bluetooth services is running.                      | 
| Setup                 | Student should login the system.                                                                  | 
| Procedure             | [A01] Scanner is working on background.                                                           | 
|                       | [A02] System should capture time log entry every 10 seconds if there is a connection with beacon. | 
|                       | [A03] Store time logs on the system.                                                              | 
|                       | [V01] Observe that latest captured time entry is displayed on the screen.                         | 
| Cleanup               | Exit                                                                                              | 


## **6.31 	RM.SAL.01**

|                       |                                                                               | 
|-----------------------|-------------------------------------------------------------------------------| 
| TC_ID                 | RM.SAL.01                                                                     | 
| Purpose               | Show attendance logs of the classroom                                         | 
| Requirements          | 3.2.3                                                                         | 
| Priority              | High                                                                             | 
| Estimated Time Needed | 40 Minute                                                                     | 
| Dependency            | Lecturer login, Scan beacon test cases passed. Bluetooth services is running. | 
| Setup                 | Lecturer should login the system.                                             | 
| Procedure             | [A01] “Show Attendance Log” button is selected.                               | 
|                       | [V01] Observe that a list of absent and attended student list displayed.      | 
| Cleanup               | Go to welcome page                                                            | 



## **6.32 	SM.TI.01**

|                       |                                                                                                | 
|-----------------------|------------------------------------------------------------------------------------------------| 
| TC_ID                 | SM.TI.01                                                                                       | 
| Purpose               | Open the camera                                                                                | 
| Requirements          | 3.2.4                                                                                          | 
| Priority              | High                                                                                           | 
| Estimated Time Needed | 2 Minute                                                                                       | 
| Dependency            | Student login test case should pass.                                                           | 
| Setup                 | Login to the system as student.                                                                | 
| Procedure             | [A01] Give a permission to the application for using the camera and click “Take Image” button. | 
|                       | [V01] Observe that the phone’s camera is opened.                                               | 
| Cleanup               | Logout from the system                                                                         | 


## **6.33 	SM.TI.02**

|                       |                                                                                                                       | 
|-----------------------|-----------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | SM.TI.02                                                                                                              | 
| Purpose               | Take a picture                                                                                                        | 
| Requirements          | 3.2.4                                                                                                                 | 
| Priority              | High                                                                                                                     | 
| Estimated Time Needed | 2 Minute                                                                                                              | 
| Dependency            | Open camera test case should pass.                                                                                    | 
| Setup                 | Login to the system as student and select secure mode.                                                                | 
| Procedure             | [A01] Take a picture.                                                                                                 | 
|                       | [V01] Observe that “Photo is taken successfully. Photograph and its location records is saved.” message is displayed. | 
| Cleanup               | Logout from the system                                                                                                | 



## **6.34 	SM.UI.01**

|                       |                                                                                                              | 
|-----------------------|--------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | SM.UI.01                                                                                                     | 
| Purpose               | Upload a picture                                                                                             | 
| Requirements          | 3.2.4                                                                                                        | 
| Priority              | High                                                                                                            | 
| Estimated Time Needed | 2 Minute                                                                                                     | 
| Dependency            | Login test case should pass.                                                                                 | 
| Setup                 | Login to the system as student and select secure mode.                                                       | 
| Procedure             | [A01] Click “Upload Image” button.                                                                           | 
|                       | [V01] Observe that if there is no taken photograph, “You must take a photo first.” message should displayed. | 
| Cleanup               | Logout from the system                                                                                       | 


## **6.35 	SM.UI.02**

|                       |                                                                                                                             | 
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | SM.UI.02                                                                                                                    | 
| Purpose               | Upload a picture                                                                                                            | 
| Requirements          | 3.2.4                                                                                                                       | 
| Priority              | High                                                                                                                           | 
| Estimated Time Needed | 2 Minute                                                                                                                    | 
| Dependency            | Login test case should pass.                                                                                                | 
| Setup                 | Login to the system as student and select secure mode.                                                                      | 
| Procedure             | [A01] Click “Upload Image” button.                                                                                          | 
|                       | [V01] Observe that if there is a taken photograph, “Your photograph is uploaded successfully.” message should be displayed. | 
| Cleanup               | Logout from the system                                                                                                      | 



## **6.36 	SM.SI.01**

|                       |                                                                               | 
|-----------------------|-------------------------------------------------------------------------------| 
| TC_ID                 | SM.SI.01                                                                      | 
| Purpose               | See the taken images.                                                         | 
| Requirements          | 3.2.4                                                                         | 
| Priority              | High                                                                             | 
| Estimated Time Needed | 2 Minute                                                                      | 
| Dependency            | Login lecturer test case should pass.                                         | 
| Setup                 | Login to the system as lecturer.                                              | 
| Procedure             | [A01] Click “Show Images” button.                                             | 
|                       | [V01] Observe that all the taken images for appropriate lecture is displayed. | 
| Cleanup               | Logout from the system                                                        | 


## **6.37 	SM.TA.01**

|                       |                                                                                                   | 
|-----------------------|---------------------------------------------------------------------------------------------------| 
| TC_ID                 | SM.TA.01                                                                                          | 
| Purpose               | See the taken images.                                                                             | 
| Requirements          | 3.2.4                                                                                             | 
| Priority              | High                                                                                                 | 
| Estimated Time Needed | 2 Minute                                                                                          | 
| Dependency            | Show images test case should pass.                                                                | 
| Setup                 | Login to the system as lecturer.                                                                  | 
| Procedure             | [A01] Click the check boxes beside the photographs.                                               | 
|                       | [V01] Observe that for each student, “Student is marked as attended” message should be displayed. | 
| Cleanup               | Logout from the system                                                                            | 



## **6.38 	RS.SC.01**

|                       |                                                                                              | 
|-----------------------|----------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SC.01                                                                                     | 
| Purpose               | Select a course from the dropdown list.                                                      | 
| Requirements          | 3.2.5                                                                                        | 
| Priority              | Medium                                                                                       | 
| Estimated Time Needed | 2 Minutes                                                                                    | 
| Dependency            | Login test case should pass.                                                                 | 
| Setup                 | Login to the system either as a lecturer or as a student.                                    | 
| Procedure             | [A01] Click the “Show Report” button from the navigation bar at the left-side of the screen. | 
|                       | [V01] Observe that a dropdown list appears.                                                  | 
|                       | [A02] Select a course from the dropdown list.                                                | 
|                       | [V01] Observe that an interface is displayed which including the reporting options.          | 
| Cleanup               | Logout from the system                                                                       | 


## **6.39 	RS.SDR.01**

|                       |                                                                                                                    | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SDR.01                                                                                                          | 
| Purpose               | Show daily report.                                                                                                 | 
| Requirements          | 3.2.5                                                                                                              | 
| Priority              | Medium                                                                                                             | 
| Estimated Time Needed | 2 Minutes                                                                                                          | 
| Dependency            | Login test case should pass.                                                                                       | 
| Setup                 | Login to the system either as a lecturer or as a student and click “Select Course” button from the reporting menu. | 
| Procedure             | [A01] Select a course from the dropdown list.                                                                      | 
|                       | [V01] Observe that an interface is displayed with a calendar.                                                      | 
| Cleanup               | Logout from the system                                                                                             | 


## **6.40 	RS.SDR.02**

|                       |                                                                                                                    | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SDR.02                                                                                                          | 
| Purpose               | Update the attendance table.                                                                                       | 
| Requirements          | 3.2.5                                                                                                              | 
| Priority              | Medium                                                                                                             | 
| Estimated Time Needed | 2 Minutes                                                                                                          | 
| Dependency            | Show daily report test case should pass                                                                            | 
| Setup                 | Login to the system either as a lecturer or as a student and click “Select Course” button from the reporting menu. | 
| Procedure             | [A01] Select a course from the dropdown list and select the check boxes for the date.                              | 
|                       | [V01] Observe that an attendance report table is updated for the given date.                                       | 
| Cleanup               | Logout from the system                                                                                             | 


## **6.41 	RS.SWR.01**

|                       |                                                                                                                    | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SWR.01                                                                                                          | 
| Purpose               | Show weekly report.                                                                                                | 
| Requirements          | 3.2.5                                                                                                              | 
| Priority              | Medium                                                                                                             | 
| Estimated Time Needed | 2 Minutes                                                                                                          | 
| Dependency            | Login test case should pass                                                                                        | 
| Setup                 | Login to the system either as a lecturer or as a student and click “Select Course” button from the reporting menu. | 
| Procedure             | [A01] Select a course from the dropdown list.                                                                      | 
|                       | [V01] Observe that an interface is displayed with a calendar.                                                      | 
| Cleanup               | Logout from the system                                                                                             | 


## **6.42 	RS.SWR.02**

|                       |                                                                                                                    | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SWR.02                                                                                                          | 
| Purpose               | Update the attendance table.                                                                                       | 
| Requirements          | 3.2.5                                                                                                              | 
| Priority              | Medium                                                                                                             | 
| Estimated Time Needed | 2 Minutes                                                                                                          | 
| Dependency            | Show weekly report test case should pass                                                                           | 
| Setup                 | Login to the system either as a lecturer or as a student and click “Select Course” button from the reporting menu. | 
| Procedure             | [A01] Select a course from the dropdown list and select the check boxes for the date.                              | 
|                       | [V01] Observe that an attendance report table is updated for the selected date from the check boxes.               | 
| Cleanup               | Logout from the system                                                                                             | 


## **6.43 	RS.SMR.01**

|                       |                                                                                                                    | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SMR.01                                                                                                          | 
| Purpose               | Show monthly report.                                                                                               | 
| Requirements          | 3.2.5                                                                                                              | 
| Priority              | Medium                                                                                                             | 
| Estimated Time Needed | 2 Minutes                                                                                                          | 
| Dependency            | Login test case should pass                                                                                        | 
| Setup                 | Login to the system either as a lecturer or as a student and click “Select Course” button from the reporting menu. | 
| Procedure             | [A01] Select a course from the dropdown list.                                                                      | 
|                       | [V01] Observe that an interface is displayed with a calendar.                                                      | 
| Cleanup               | Logout from the system                                                                                             | 


## **6.44 	RS.SMR.02**

|                       |                                                                                                                    | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.SMR.02                                                                                                          | 
| Purpose               | Update the attendance table.                                                                                       | 
| Requirements          | 3.2.5                                                                                                              | 
| Priority              | Medium                                                                                                             | 
| Estimated Time Needed | 2 Minutes                                                                                                          | 
| Dependency            | Show monthly report test case should pass                                                                          | 
| Setup                 | Login to the system either as a lecturer or as a student and click “Select Course” button from the reporting menu. | 
| Procedure             | [A01] Select a course from the dropdown list and select the check boxes for the date.                              | 
|                       | [V01] Observe that an attendance report table is updated for the selected date from the check boxes.               | 
| Cleanup               | Logout from the system                                                                                             | 

## **6.45 	RS.RFL.01**

|                       |                                                                                                            | 
|-----------------------|------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.RFL.01                                                                                                  | 
| Purpose               | Generate a report that includes the attendance information.                                                | 
| Requirements          | 3.2.5                                                                                                      | 
| Priority              | High                                                                                                       | 
| Estimated Time Needed | 4 Minutes                                                                                                  | 
| Dependency            | A lecturer must be assigned for at least one course and at least one lecture’s attendance must be tracked. | 
| Setup                 | Login to the system as lecturer.                                                                           | 
| Procedure             | [A01] Select a course from the dropdown list and select the check boxes for the date.                      | 
|                       | [V01] Observe that “Report generated successfully” message is displayed.                                   | 
| Cleanup               | Close report interface                                                                                     | 



## **6.46 	RS.RFL.02**

|                       |                                                                                                                                                               | 
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.RFL.02                                                                                                                                                     | 
| Purpose               | Display generated report                                                                                                                                      | 
| Requirements          | 3.2.5                                                                                                                                                         | 
| Priority              | Medium                                                                                                                                                         | 
| Estimated Time Needed | 4 Minutes                                                                                                                                                     | 
| Dependency            | Generate report test case should pass.                                                                                                                        | 
| Setup                 | Login to thte system as lecturer.                                                                                                                             | 
| Procedure             | [A01] Select a course from the dropdown list.                                                                                                                 | 
|                       | [V01] Observe that a report that includes all the students’ names, surnames, student IDs and the number of hours that each of student attended to the course. | 
| Cleanup               | Close report interface                                                                                                                                        | 



## **6.47 	RS.RFS.01**

| TC_ID                 | RS.RFS.01                                                                                                 | 
|-----------------------|-----------------------------------------------------------------------------------------------------------| 
| Purpose               | Generate a report that includes the attendance information of the student.                                | 
| Requirements          | 3.2.5                                                                                                     | 
| Priority              | High                                                                                                      | 
| Estimated Time Needed | 4 Minutes                                                                                                 | 
| Dependency            | A student must be assigned for at least one course and at least one student’s attendance must be tracked. | 
| Setup                 | Login to the system as student.                                                                           | 
| Procedure             | [A01] Select a course from the dropdown list                                                              | 
|                       | [V01] Observe that “Report generated successfully” message is displayed                                   | 
| Cleanup               | Close report interface                                                                                    | 



## **6.48 	RS.RFS.02**

|                       |                                                                                                                     | 
|-----------------------|---------------------------------------------------------------------------------------------------------------------| 
| TC_ID                 | RS.RFS.02                                                                                                           | 
| Purpose               | Display generated report                                                                                            | 
| Requirements          | 3.2.5                                                                                                               | 
| Priority              | Medium                                                                                                                | 
| Estimated Time Needed | 4 Minutes                                                                                                           | 
| Dependency            | Generate report test case should pass.                                                                              | 
| Setup                 | Login to thte system as student.                                                                                    | 
| Procedure             | [A01] Select a course from the dropdown list and select the check boxes for the date.                               | 
|                       | [V01] Observe that a report that includes the number of hours that the student attended, absent and attended dates. | 
| Cleanup               | Close report interface                                                                                              | 

