Contact Management System (CMS)

The Contact Management System (CMS) is a desktop application built using Java Swing GUI and object-oriented programming to efficiently manage contacts. The main goal of this project is to add, edit, delete, and view contacts through a user-friendly interface.

🔹 Detailed Description

CMS is a standalone Java application that allows users to manage their personal or professional contacts. This project is an excellent example for beginners and intermediate Java learners to practically implement GUI programming and OOP concepts.

Key Features:

Add New Contact

Users can easily add contacts including name, phone number, email, and address.

Edit Existing Contact

Users can update contact details using a simple edit form.

Delete Contact

Outdated or incorrect contacts can be removed easily.

View Contacts

All contacts are displayed in an organized JTable.

Simple and Interactive GUI

Smooth user experience using buttons, forms, and tables.

Technical Highlights:

Java Swing GUI – Interactive forms and tables

Object-Oriented Programming – Contact class and ContactManager class

Event Handling – Handling button actions and events

File Handling / Serialization – Saving and loading contact data

Learning Outcomes:

Practical use of Java Swing and GUI components

Event-driven programming and handling button actions

Implementation of OOP concepts in a real-world scenario

File-based data persistence

📂 Project Structure (Example)
CMS/
│
├── src/
│   └── com/
│       └── myapp/
│           ├── Main.java           # Program entry point
│           ├── Contact.java        # Contact model class
│           └── ContactManager.java # CRUD logic
├── nbproject/                       # NetBeans project configuration
├── build/                           # Compiled files
├── docs/
│   └── ProjectReport.pdf            # Project documentation
├── images/
│   └── screenshot1.png              # Sample GUI screenshot
└── README.md                        # Project overview

How It Works:

The user starts the application by running Main.java.

The GUI window opens, allowing the user to Add, Edit, Delete, and View contacts.

Contact data is saved in a file, so data remains intact even after closing the application.

Future Enhancements:

Multiple user login with authentication

Search and filter contacts by name, email, or phone number

Use MySQL database for scalable data storage

Export contacts to CSV or PDF format

Advanced GUI design with themes and improved layout

👨‍💻 Author

Lakshy Kumar
Java Desktop Applications Learner | Student
