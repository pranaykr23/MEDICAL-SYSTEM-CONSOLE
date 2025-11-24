Hospital Management System – Java Project
This is a console application in Java, designed to handle different operational activities of a hospital: adding doctors, registering patients, booking appointments, canceling appointments, and generating appointment slips.
The following project uses Object-Oriented Programming, Java File Handling through CSV, and Java Time API.
Features
✔ Add Doctor

Stores doctor details like name, specialization, phone, timing, room in doctors.csv.

✔ Register Patient

Stores information of patients in patients.csv: name, gender, age, phone, problem.

✔ Book Appointment

Select a patient → doctor → date → timeslot.

prevents slot duplication and saves to appointments.csv.

✔ Cancel Appointment

Shows all appointments and allows cancellation-stat-us updated in CSV.

✔ View Appointments by Doctor

Displays all appointments booked for a selected doctor.

✔ Generate Appointment Slip

Displays details of the patient and the doctor with date, time, and room details in a formatted slip.

Technologies Used

Java (Core Programming)

OOP Concepts - Classes, Objects, and Encapsulation

Java I/O (File Handling) – CSV storage

Java Time API – Date and time calculations

Collections (ArrayList) – Dynamic record storage

✔ Loading Animation + Logo

Uses UIEffects class for better console experience.
├── MedicalSystem.java
├── doctors.csv
├── patients.csv
├── appointments.csv

├── (Screenshots/images)

└── README.md
Data Flow Diagram
User → Main Menu → Hospital System → File Storage
User → Add Doctor → doctors.csv

User → Add Patient → patients.csv

User → Book Appointment → appointments.csv
User → Cancel Appointment → appointments.csv User → View Lists → Read CSV files Purpose of the Project This project is designed to demonstrate the use of Object-Oriented Programming, file handling, and real-world system design in Java. It simulates basic hospital operations in a structured and automated manner.