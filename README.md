# BARIPADA  HOSPITAL PROJECT
Baripada Hospital Project using MySQL, Php and Bootstrap

## Need to work on:

1. Ability to accept the appointment by the doctor to acknowledge the patient that their appointment has been approved.
2. User should not be allowed to register if he/she tries to provide the already registered email ID.
3. The password should be encrypted and the password field shouldn't be displayed in the admin panel.
4. Implementation of pagination for all the list view across the application.
5. Bug fix - Bill payment receipt contains multiple record if the patient has associated with the same doctor multiple times.
6. Addition of more fields in the prescription statement to make it more specific one.
7. Addition of more details on payment - such as date of the payment made, amount paid, etc.
8. Implementation of export button in admin module to export all details to an excel sheet.

## Prerequisites
1. Install XAMPP web server
2. Any Editor (Preferably VS Code or Sublime Text)
3. Any web browser with latest version

## Languages and Technologies used
1. HTML5/CSS3
2. JavaScript (to create dynamically updating content)
3. Bootstrap (An HTML, CSS, and JS library)
4. XAMPP (A web server by Apache Friends)
5. Php
6. MySQL (An RDBMS that uses SQL)
7. TCPDF (to generate PDFs)

## Steps to run the project in your machine
1. Download and install XAMPP in your machine
2. Clone or download the repository
3. Extract all the files and move it to the 'htdocs' folder of your XAMPP directory.
4. Start the Apache and Mysql in your XAMPP control panel.
5. Open your web browser and type 'localhost/phpmyadmin'
6. In phpmyadmin page, create a new database from the left panel and name it as 'myhmsdb'
7. Import the file 'myhmsdb.sql' inside your newly created database and click ok.
8. Open a new tab and type 'localhost/foldername' in the url of your browser
9. Hurray! That's it!
    
### SOFTWARES USED
  - XAMPP was installed on the Ubuntu 19.04 machine and APACHE2 Server and MySQL were initialized. And, files were built inside opt/xampp/htdocs/myhmsp
  - Sublime Text 3.2 was used as a text editor.
  - Google Chrome Version 77.0.3865.90 was used to run the project ( was used as the url).
  

### Starting Apache And MySQL in XAMPP:
  The XAMPP Control Panel allows you to manually start and stop Apache and MySQL. To start Apache or MySQL manually, click the ‘Start’ button under ‘Actions’.
  

## GETTING INTO THE PROJECT:
1.Baripada Hospital project is created in php and mysql. This system has a ‘Home’ page from where the patient, doctor & administrator can login into their accounts by toggling the tabs accordingly.

2. 'About Us' page allows us to get some more information about the quality and the services of the hospital.

3. ‘Contact’ page allows users to provide feedback or queries about the services of the hospital.

The ‘Home’ page consists of 3 modules:
1. Patient Module
2. Doctor Module
3. Admin Module

### Patient Module:

This module allows patients to create their account, book an appointment to see a doctor and see their appointment history.
The registration page(in the home page itself) asks patients to enter their First Name, Last Name, Email ID, Contact Number, Password and radio buttons to select their gender.
  
Once the patient has created his/her own account after clicking the ‘Register’ button, then he will be redirected to his/her Dashboard.

The Dashboard page allows patients to perform four operations:

**1. Book his/her appointment:**

Here, the patients can able to book their appointments to see a doctor. The appointment form requires patients to select the doctor that they want to see, Date and Time that they want to meet with the doctor. The consultancy fee will be shown accordingly to the patient as it was already determined by the doctor.

After clicking on the ‘Create new entry’ button, the patient will receive an alert that acknowledges the successful appointment of the patient.

**2. View patients’ Appointment History:**

Here, the patient can see their appointment history which contains Doctor Name, Consultancy Fee, Appointment Date and Time.
	
Once the patient has logged out of his account, if he wants to go into his account again, he can login his account, instead of register his account again. Already have an account button will show the login page.

Clicking on ‘Login’ button will redirect the patient to his dashboard page which we have seen earlier.

This is how the patient module works. On the whole, this module allows patients to register their account or login their account(if he/she has one), book an appointment and view his/her appointment history.

**3. Get Diagnostic Report:**

This Button will show all the Diagnostic Report of the patients. But this is Under developmental stage.

**4. Other Services:**

This Button will show all Other services Available in The Baripada Hospital. But this also in developmental stage.

### Doctor Module:

The doctors can login into their account which can be done by toggling the tab from ‘Patient’ to ‘Doctor’. Registration of a doctor account can be done only by admin. We will discuss more about this in Admin Module.

Once the doctor clicks the ‘Login’ button, they will be redirected to their own dashboard.

In this page, doctors can view their appointments which have been booked by the patients.

### Admin Module:
   
This module is the heart of our project where an admin can see the list of all patients, doctors, appointments, and the feedback/queries received from the ‘Contact’ page. Also, the admin can add doctors.

## Updates

### 1. Cancel Appointments
	
Patients and doctors can delete their appointments.

### 2. Remove Doctors by Admin

Admin can also delete the doctors from the system. This allows admin to have more control over the system.

## Copyright  

© 2025 Ramkrushna Mohanta. All rights reserved.  
  
This Baripada Hospital project is developed for educational and project purposes. Unauthorized distribution or modification of this software without permission is prohibited. Strict legal action can be taken against violators.

