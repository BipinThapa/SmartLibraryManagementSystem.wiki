                                                             ABSTRACT

The purpose of Smart Library Management System is to automate the existing manual system by the help of computerized equipment’s to maintain all the daily work of library .It helps to store the valuable data, information for a longer period with easy accessing and manipulation of the same. This project has many features which are generally not available in normal library management system like facility of user login. It also has a facility of admin login through which the admin can monitor whole system. This system provide different interface and login for librarian, students.
When student login in their account, they can view the issue date and return date of any books and due they have to pay. The librarian after login into his account i.e. admin account can generate various reports such as student report, book report. This system is developed to help the students as well as staff of library to maintain the best way possible and also reduce the human efforts.

TABLE OF CONTENTS
ACKNOWLEDGEMENT ........................................................................................... III
ABSTRACT ................................................................................................................ IV
TABLE OF CONTENTS .............................................................................................. V
LIST OF FIGURES ................................................................................................... VII
LIST OF TABLE ........................................................................................................ IX
LIST OF ABBREVIATION ......................................................................................... X
Chapter 1 INTRODUCTION ......................................................................................... 1
1.1 Introduction………………………………………………………………………..1
1.2 Problem Statement………………………………………………………………...2
1.3 Objective…………………………………………………………………………..2
1.4 Scope and Limitations……………………………………………………………..2
1.4.1 Scope of the project……………………………………………………………...2
1.4.2 Limitations………………………………………………………………............3
1.5 Report Organization…………………………………………………………........3
1.5.1 Introduction……………………………………………………………..............3
1.5.2 Background Study and Literature Review……………………………………..3
1.5.3 System Analysis and Design…………………………………………………...3
1.5.4 Implementation and Testing……………………………………………….......3
1.5.5 Conclusion and Future Recommendation……………………………………..3
Chapter 2 BACKGROUND STUDY AND LITERATURE REVIEW …………4
2.1 Background Study…………………………………………………………….....4
2.2 Literature review………………………………………………………………...4
CHAPTER 3 SYSTEM ANALYSIS AND DESIGN………………………………..5
3.1 System Analysis………………………………………………………………….5
3.1.1 Requirement Analysis…………………………………………………………..6
Modeling (DFD)…………………………………………………12
3.2 System design………………………………………………………………14
3.2.1. Architectural Design…………………………………………………….16
3.2.2 System Flowchart………………………………………………………..16
3.2.3. Database Schema Design……………………………………………….17
3.2.4. Interface Design (UI Interface / Interface Structure Diagrams)…..........18
CHAPTER 4 IMPLEMENTATION AND TESTING………………………..25
4.1. Implementation…………………………………………………………..26
4.1.1Tools Used (CASE tools, Programming language, Database platforms)..27
4.1.2. Implementation details of modules…………………………………….27
4.2 Testing…………………………………………………………………….28
4.2.1 Test Cases for Unit Testing…………………………………………….29
CHAPTER 5 CONCLUSION AND FUTURE RECOMMENDATIONS ….31
5.1. Lesson Learnt / Outcome………………………………………………..34
5.2 Conclusion……………………………………………………………….34
Future Recommendations…………………………………………………….35
vii
LIST OF FIGURES
Figure3.1: Waterfall Methodology for Smart Library Management System ...................... 6
Figure3.2: UseCase Diagram of Smart Library Management System ................................ 7
Figure3.3: Gantt chart for Smart Library Management System ........................................ 10
Figure3.4: Entity Relational Diagram for Smart Library Management System ............... 11
Figure3.5: level 0 & 1 DFD for Smart Library Management System ............................... 12
Figure3. 6:Logical DFD for Smart Library Management System ..................................... 14
Figure3.7: Web Architectural Design of Smart Library Management System ................. 15
Figure3.8: Web Architectural Design of Smart Library Management System ................. 15
Figure3.9:Flow chart of Smart Library Management System for Admin ......................... 16
Figure 3.10: Database Schema Design of Smart Library Management System ................ 17
Figure3.11: UI Login page of Smart Library Management System .................................. 18
Figure3.12: UI view page of Smart Library management system .................................... 18
Figure3.13:UI search page of Smart Library Management System .................................. 19
Figure3.14: UI Book update page of Smart Library Management System ....................... 19
Figure3.15: UI Dashboard page of Smart Library Management System .......................... 20
Figure3.16: UI Update library member page of Smart Library Management System ...... 20
Figure3.17: UI Book conformation page of Smart Library Management System ............ 21
Figure3.18: UI Add library member page of Smart Library Management System ........... 21
Figure3.19: UI Add and update page of Smart Library Management System .................. 22
Figure3.20: UI Address Bookshelves page of Smart Library Management System ......... 22
Figure3.21: UI Fine page of Smart Library Management System..................................... 23
viii
Figure3.22: UI Add and update Author page of Smart Library Management System ...... 23
Figure3.23: UI Add and update Faculty member page ...................................................... 24
Figure3.24: UI Add and update publisher page ................................................................ 24
ix
LIST OF TABLES
Table3.1:Ganttchart Table for Smart Library Management System…………………………10
Table4.1: Test case for Smart Library Management System Public Panel……………..........29
Table4.2:Test case for Admin/Librarian Login panel……………………………...…......... 30
Table4.3: Test case for Course Panel………………………………………………………...31
Table4.4:TestCaseforCategory Panel ...................................................................................... 31
Table4.5: Test Case for student signup Mobile view .............................................................. 32
Table4.6: Test Case for Sign in mobile view ........................................................................... 32
Table4.7: Test Case for Book Panel ........................................................................................ 32
Table4.8: Test Case for Borrow Panel ..................................................................................... 33
Table4.9: Test Case for Return Panel ...................................................................................... 33
LIST OFABBREVIATION
CSS
CascadingStyleSheet
CRUD
Create, Read, Update and Delete
DFD
Data Flow Diagram
ERD
Entity Relationship Diagram
HTML
HyperText Markup Language
JS
JavaScript
MySQL
Microsoft Server Structured Query Language
1
CHAPTER: 1
INTRODUCTION
1.1 Introduction
Smart Library is a Software built to digitize the primary housekeeping function of a library System focuses on streamlining the process of managing and storing information. Smart library system can be used by both students and staff to store and track all the books, and transactions. This can facilitate the process of making the library process more efficient and effective for the students and staff. Library management systems help libraries keep track of the books and their checkouts, as well as student records and profiles. Smart Library systems also involve maintaining the database for entering new books and keeping track records of books that have been borrowed. The system also allows for the creation of new members and the ability to track the student’s books checkouts. The system can also track the transactions of the students. The system is designed to be user friendly and easy to use.
Student can remotely check out books for availability with desire author, subject or publication date and Reserve them in digital library card though application. Staff can register new members, add/edit books, and view transaction history. It is the most powerful tool that helps to solve the unnecessary issues of misplacing library card, lost card, damaged card, unaware about card renewal and other library related issues like mismatch entry,lost book, overdue book, and more.
This application will help the library staff to view books, to view students, to view transactions, to add books, to add students, to edit books, to edit students, to delete books, to delete students, to search books, to search students, to search transactions, to view overdue books, to view lost books, to view damaged books and to view overdue students. The system helps librarian to retrieve information like who took a particular book or what are the books checked-out by a specific Student. Each book will have a unique identification number, barcode.
2
1.2 Problem Statement
In the context of Manual systems are vulnerable to human error like Data Entry Errors. For instance, a librarian who misfiles a borrower’s records or indexes a book incorrectly slows down the process and wastes staff time. Manual systems are also slow to operate. Manual systems are unable to store large amounts of data efficiently. Students face problems like misplacing library card, unaware about book renewal or book return, types of books that are available, and so on.
1.3 Objective
The system will give remedies for the problem that are currently being faced by the users bounded to it. Some of the objectives of this system areas follow:
• To facilitate students to view books remotely before lending books.
• To acknowledge students, variety of book availability through their smart phone.
• To solve issue of misplacing of library card by digitizing it through app.
• To provide fusibility of keeping book record easily to library staff.
• To provide information about books issued, returned and renewed by students.
1.4 Scope and Limitations
1.4.1 Scope of the project
Library management system is a resource planning and enterprise management software, used to operate and manage the huge amount of data generated from libraries. It is also used to books, and customers who have borrowed books from the library.The system has a My SQL database to save all the data in the system including the borrower's information, books in the library, record of borrowing and returning books, the overdue books, and the reports of all transactions.
3
1.4.2 Limitations • Online Systems require high-speed internet connectivity. • Risk of computer virus. • The automation feature is not available in offline/ open source systems thus, requires manual action to perform operations • Unlike online systems that utilize cloud computing, Open-source systems store data on a computer hard drive. This increases the risk of data loss.
1.5 Report Organization
1.5.1 Introduction
This chapter deals with the introduction of the system with its objectives and limitations along with the reason why the system is made.
1.5.2 Background Study and Literature Review
This chapter summarizes the work that has been carried out in this field and also describes the features about some existing applications.
1.5.3 System Analysis and Design
This chapter focuses on the different requirement of the system, which describes about the functional, non-functional, feasibility analysis, Entity Relational diagram, Data Flow Diagram, design of the system with system architecture, database schema, and interface design.
1.5.4 Implementation and Testing
This chapter emphasizes tools used in system development, implementing details and result of Test Performed.
1.5.5 Conclusion and Future Recommendation
This chapter highlights brief summary of lesson learnt, outcome and conclusion of the whole project and explain what have been done and what further improvements could be done.
4
CHAPTER:2
BACKGROUNDSTUDYANDLITERATUREREVIEW
2.1 Background Study
According to Robertson (2004), Library management system known as an automated Library System is software that is developed to handle basic functions of a Library, and provides a complete solution for the administration of a library's technical functions and services to the public. It is made to have fast process transaction for searching book titles, borrowing books, returning books, reserve books and generating accurate report. The efficiency of a library lies on how books are arranged and how easily one can get the books of their choice. They can easily control all the students borrowing and returning the books.
2.2 Literature review
There are many system related to Library Management system. We recently had studied about different system which works as like this application. A number of studies have reported on the application of online Library Management System.
Shasha ,research on the library management system to upgrade the management to meet the need of the student demand [1].
Honghai, proposed a paper where he represents the wasting of investment in CD which is attached along with the books. To save the cost of the library, he suggested cloud computing for data transfer [2].
Bao ,presented a paper on constructing the prediction model for the library. He introduced two models for predicting the process such as the co-efficient of simple determination and t-test. This analysis explains the strong relationship between lending and the number of readers. They mainly concentrate on library lending for designing the construction of the model library [3].
Eraxiang ,launched a paper where he highlighted the disadvantage of the traditional library management systems. He provided a solution for the disadvantage by utilizing struts and hibernate framework in model-view-controller architecture. The model-view-controller architecture is also called a multilayer tier where presentation, business, data persistence and database layer are available. These extra features improve the maintainability and reuse of the system [4].
.
5
CHAPTER:3 SYSTEMANALYSISANDDESIGN
3.1 System Analysis
This system is designed with the series of processes starting with requirement analysis, design, implementation, testing and maintenance. During requirement analysis, all the functional and nonfunctional requirement are analyzed and system is developed according to the requirement then designing of the system is carried out. After the design process, coding and development part is started then after integrating the system there is testing of the system. If the testing is positive then system is implemented otherwise some maintenance is done and system come in operation.
Figure3.1:WaterfallMethodologyforSmart Library
6
3.1.1 Requirement Analysis
A. Functional Requirement
The requirements are to be collected before starting projects’ development life cycle. To design and develop system, functional as well as non-functional requirement of the system has been studied.
Different functional requirement of the system have been identified and are listed as below :
For Students:
• The system must only allow user with valid id and password to enter the system.
• The system should provide information about their account info.
• The system should allow student to view and search desire book.
• The system should allow student to lend book.
• The system should allow student to lend book through the SLS.
For Librarians:
• The system must only allow user with valid id and password to enter the system.
• The system should allow admin to add and manage students and library members.
• The system should allow librarians to add and manage book records.
• The system should allow librarians to view report of staff members and students.
USE CASE DIAGRAM
In Smart Library management system, there are two actors such as admin, student where admin can login, manage categories, and log out from the admin panel. Likewise, Student can register, login, search books, view book, reserve book, conform book, return book and logout from the system.
Figure3.2:Use Case Diagram of Smart Library Management System
8
B. Non-functional Requirement
Different non-functional requirement have been studied and identified and are listed as below:
Usability Requirement
The system shall allow the users to access the system from the Internet using HTML or it’s derivative technologies like XML/CSS. The system uses a web browser as an interface.Since all users are familiar with the general usage of browsers, no special training isrequired. The system is user friendly and online help makes using the system easy.
Availability Requirement
The system is available 100% for the user and is used 24 hrs. a day and 365 days ayear. The system shall be operational 24 hours a day and 7 days a week.
Accuracy
The system should accurately provide real time information taking into consideration various concurrency issues.
Performance Requirement
The information is refreshed at regular intervals depending upon whether some updates have occurred or not. The system shall respond to the member in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs. Responses to view information shall take no longer than 5 seconds to appear on the screen.
Reliability Requirement
The system has to be 100% reliable due to the importance of data and the damages that can because by incorrect or incomplete data.
Safety Requirements
The system should consist two servers one main server and one backup server.
Security Requirements
User authentication and validation of members using their unique member it. Proper accountability which includes not allowing a member to see other members account. Only administration will see and manage Accounts.
9
3.1.2 Feasibility Analysis
Technical Feasibility
The factors for proposed project’s technical feasibility are that the basic programming language which will be suitable for project is available and the libraries required for project will be capable of achieving the result that we are aiming for. All the existing resources can be used for the development and maintenance system.
Operational Feasibility
This system will include all the requirements used for Smart Library system and this system will be completely operational and can be successfully implemented and administration will feel easy to use this system as it will be user-friendly.
Economic Feasibility
Thesystemwhichwearegoingtodevelopiseconomicallyfeasibleandcosteffective.As all the tools and resources required are either open sources or free. After the completion of the system organization didn’t need to deploy any new hardware and software as the required software and hardware. The existing resource of the system can be used.
10
The system which we are going to develop will be completed within scheduled time and will not exceed the scheduled time.
Table3.1:Gantt chart Table for Smart Library Management System
Figure3.3:Gantt chart for Smart Library Management System
11
3.1.4 Process Modeling (DFD)
Data Flow Diagram of Smart library Management System consists of two levels of DFD0 levelandlevel1 DFD.
Level 0 DFD
In level 0 DFD, there are 2 entities as librarian and student where each user is provided with account to login. Figure below shown Smart library as a whole process, which allow users to register and manage books and users as well. Student can search for desired book and reserve it. librarian get notified about the book reservation. student can lend a book using their digital library card available in app with due date. on other behalf librarian can register a new book, add a new member and manage the library through system. librarian can also get a report of the books, students and members.
Figure3.5:level0 DFD for Smart library Management System
12
Level 1 DFD
In level 1 DFD, there are Nine process where 1.0 Login process allows users (librarian/student) to authorize into system according to their user login details.1.1 Registration process allow admin / librarian to register and manage users and books info. 1.2 Issue Book Process allow students to get book info,lend a due date. 1.3 Reserve Book Process allow students to reserve a book for finite time interval to lend it. Librarian get notified about the reservation of book.1.4 Notification Process provide student information about renewal date and book reservation information to both student and librarian. 1.5 Add Members Process allow Admin/Staff members to add new student or library member. 1.6 Add Book Process allow library staff to add new books. 1.7 Update Info Process allow librarians to manage student, staff members and book information. 1.8 Generate Reports Process allow librarians to view student, library member and book reports according to its property.
14
Figure3.5:Level1 DFD for Smart Library Management system
15
Logical DFD:
Figure3.6: Logical DFD for Smart Library Management system
16
3.2 System design
To realize the different functional requirement of the system in graphical form, different design diagram of the system has been prepared which areas follows:
3.2.1. Architectural Design
For this system, three tier architecture is used which includes user interface, web server and database. In architectural design, basic structure of the system is shown.
Figure3.7: Web Architectural Design of Smart library Management System
Figure3.8: Mobile Architectural Design of Smart library Management System
17
3.2.2System Flowchart
The figure below is the flowchart of smart library management system. Here, admin/librarian and students are login the system and if user is not register then they need to register first. After login success, it redirects to main page where student can view book, search book , reserve book, conform book which they want. Likewise The admin need to register and can directly login the system and after login success it redirects to dashboard of admin and admin can manage all the details of student. Then admin and student logout the system.
Figure3.8: System Flow diagram of Smart Library Management System
18
Database Schema Design
The figure below is the database schema design of smart library management system. represented by the arrow as shown in the diagram.
Figure3.9:Database Schema Design of Smart library Management System
19
Interface Design (UI Interface)
Interface design is used to design how the smart library management system looks like and this design is shown to user that how the system will look. And after finalizing the system development starts. The UI design of login page, view page, search page , Reserve book ,add and update student ,library member, publisher page, dashboard page and fine page of smart library management system are shown below:
Figure3.10:UI Login page of Smart library Management System
Figure3.11:UI view page of Smart library Management System
20
Figure3.12:UI search page of Smart library Management System
Figure3.13:UI Book update page of Smart library Management System
21
Figure3.14:UI Dashboard page of Smart library Management System
Figure3.15:UI Update library member page of Smart library Management System
22
Figure3.16:UI Book conformation page of Smart library Management System
Figure3.17:UI Add Library member page of Smart library Management System
23
Figure3.18:UI Add and update page of Smart library Management System
Figure3.19:UI Address bookshelves page of Smart library Management System
24
Figure3.20:UI Fine page of Smart library Management System
Figure3.21:UI Add and update Author page of Smart library Management System
25
Figure3.22:UI Add and Update faculty page of Smart library Management System
Figure3.23:UI Add and update publisher page of Smart library Management System
CHAPTER: 4
IMPLEMENTATION AND TESTING
4.1. Implementation
4.1.1 Tools Used (CASE tools, Programming language, Database platforms)
Following are the tools and framework used for the accomplishment of this project:
Front End Tools
HTML
In Smart Library Management System, html is used for creating different webpage and sites. It is used to create and structure sections, headings, links, paragraphs using various tags and elements. We also define headers, paragraphs, links, and images of Library management system by using html.
CSS
In Smart Library Management System, CSS is used for designing different tags of html. It is also used to design different component by the help of class and id. Different CSS are used such as inline CSS, internal CSS, and external CSS to design this system. It is used for defining the styles for web pages. By using CSS, we can control the text color, font style, the spacing between paragraphs, sizing of columns, layout designs, and many more.
JavaScript
In Smart Library Management System, JavaScript is used for client-side validation and to make dynamic, interactive and responsive web pages. It is used to add dynamic behavior to the webpage and add special effects to the webpage.
BackEnd Tools
PHP
In Smart Library Management System, PHP is used for the backend purpose and for making dynamic web pages. It is used for server side scripting purpose to add connectivity to the database and also used to encrypt the data, validate the user data, confirm user to go to certain pages, login pages. It also includes add, update and delete the data from the database
27
APACHE SERVER
In Smart Library management system, apache server is used to run PHP files and creating fast and dynamic web pages.
Database
MYSQL
MYSQL is use for storing all the information required to the database in Smart library management system. It is used for performing CRUD operation such as create, delete and update data from the database as requested by the user.
Documentation Tools
MS Office
This is used for writing and editing the documentation of Smart Library management system.
Draw.io
This is used to generate diagrams for system analysis and design of smart Library management system. Diagrams were created using this tool in order to save time since all components are available with drag and drop functions.
28
4.1.2. Implementation details of modules (Description of procedures/functions)
Different modules of this system are described as below:
Admin add/edit/delete category
The Admin module manages the entire library management functions and is the focal point on which the software is designed. The name, Id and respective password for the librarian are verified. The student are categories by name, address, Id, Email, Phone . The admin can add new Student into the existing system by entering their details and information by clicking on the add applicant item button. Likewise admin can view all the list of student by clicking on the list a student item button.
Librarian Module The operations of the user are managed by this Module. Name and ID of the user is verified. Information on the books accessed by each user is recorded. Accounting functions are also deal with by this module. This module keeps track of the borrowed books, reserved books, returned books, lost or missing books and the fine amounts due. The database of the library is controlled by this Module The list of books are classified and managed for easy search by this function. Books can be added, deleted, updated and displayed in the library management system software. Book Module All operations pertaining to the books are managed by this Module. Books are classified on the attributes of title, author, subject and date of publication. Student Module: The operations of the students are managed by this module. Books pertaining to the age and grade of the students are classified and frequently used books are saved for later reference.
Login Module
In login module, we have implemented three sub modules they are admin login, librarian login and student login. Admin, librarian and student log into the system using their valid username and password. This feature used by the user to login into system. They are required to enter user id and password before they are allowed to enter the system .
Register Module
In register module, we have implemented two sub modules they are applicant register and sponsor register. Applicants and sponsors register into the system by entering all the details such as name, address, email, username, password, phone, country and gender required to register. And then can log in to system with their valid username and password.
29
4.2 Testing
System testing is done by giving different training and testing datasets. This test is done to evaluate whether the system is providing accurate summary or not. During the phase of the development of the system, our system is tested time and again. The series of testing conducted are as follow:
4.2.1 Test Cases for Unit Testing
In unit testing, we designed the entire system in modularized pattern and each module is tested. Until we get the accurate output from the individual module, we work on the same module. The input forms is tested so that they do not accept invalid input.
User Registration
Table4.1:Test case for Smart Library Management System Public Panel
S.No.
Test Name
Input
Expected
Output
Actual
Output
Test
Result
1.
Open Application
http://localhost/libsystem/
Smart Library Panel
Smart Library Panel
Pass
2.
Search for available book
Category: All
Search: C Program
C PROGRAMMING ABSOLUTE BEGINNE
Book
C PROGRAMMING ABSOLUTE BEGINNE
Book
Pass
3
Search for available book
Category: C Programming
Search: C PROGRAMMING ABSOLUTE BEGINNE C PROGRAMMING ABSOLUTE BEGINNE
Pass
4.
Admin Login Navigation
Click on Admin Login button
Navigated to Admin Login Page
Navigated to Admin Login Page
Pass
5.
Student Login Navigation
Click on Student Login button
Navigated to Student Login Page
Navigated to Student Login Page
Pass
30
User Login
Table4.2: Test case forAdmin/Librarian Login panel
S.No.
Test Name
Input
ExpectedOutput
Actual Output
Test Result
1.
Admin Login
Username:admin
Password:Hello123
Login successful and Navigate to Dashboard
Login successful and Navigate to Dashboard
Pass
2.
Student Web Login
Username:jojo@gmail.com
Password:Hello123
Login successful and Navigate to Dashboard
Login successful and Navigate to Dashboard
Pass
31
Test Cases for System Testing
In system testing, whole system is tested as below:
Test Case for Smart Library Management System (Web Part)
Table4.3:Course Panel
TestCase1
Create Course
Test Data
Code: BCA
Title: Bachelor in Computer Application
Expected Result
Course Created successfully
Test Result
Course Created successfully
Test Case for Book Category
Table4.4:Category Panel
TestCase2
Create Book Category
Test Data
Name: Database Management System
Expected Result
Book Category Created successfully
Test Result
Book Category Created successfully
32
Test Case for Smart Library Management System (Mobile Part)
Table4.5:Student Signup Mobile View
TestCase1
SignUp Student
Test Data
FirstName: Monika
Lastname: Phuyal
Course: Bachelor in Computer Application
Email:Monika@gmail.com
Password:Hello123
Expected Result
Student Created successfully
Test Result
Student Created successfully
Test Case for Student Sign In
Table4.6: Sign in Mobile view
TestCase2
Sign In Student
Test Data
Email:Monika@gmail.com
Password:Hello123
Expected Result
Sign In Successful
Test Result
Sign In Successful
Test Case for Book List
Table4.7:Book Panel
TestCase3
Create Book
Test Data ISBN:9351761759 Title:E-Business: Second Edition Category: Business Author:BasantaChapagain Publisher:O?Reilly
Publish Date:2020-01-07
Expected Result
Book Created successfully
Test Result
Book Created successfully
33
Test Case for Books Borrow
Table4.8:Borrow Panel
TestCase4
Borrow Book
Test Data StudentID:OMS794130286 ISBN:0070411832
Expected Result
Borrowed successfully
Test Result
Borrowed successfully
Test Case for Book Return
Table4.9:Return Panel
TestCase5
Return Book
Test Data StudentID:VGE936401278 ISBN:0321399528
Expected Result
Returned successfully
Test Result
Returned successfully
CHAPTER: 5
CONCLUSION AND FUTURE RECOMMENDATIONS
5.1. Lesson Learnt / Outcome
Every project makes us to learn and gain the knowledge in different aspects. In the following project, we have learned lots of problem-solving skills and learn things like team work, finding the solution on our own, proper use of guidelines, communication and writing skills and management of team.
Teamwork
Since this is a team project, it teaches how to work with group members and develop the system together. We have learned how to work with team and divide our task with each other and deal with the problem and error occur in this system.
Problem Solving Skills
From this project, we have learned lots of problem-solving skills and also learned to recognize different errors occur in this system and solve it.
Writing Skills
We have learned how to prepare proposal and documentation related with project and also learned to use different case tools for use case diagram, schema diagram, data flow diagram, and ER- diagram and so on.
Manage time
The most important lesson learnt was management of time according to the complexity of the system components i.e. know which components to prioritize.
5.2 Conclusion
The Library Management System allows the user to store the book details and the person's details which will benefit the students as well as the librarian of the library. This software allows storing the details of all the data related to library. It makes entire process online where student can search books, librarian can generate reports and do book transactions. The implementation of the system will reduce data entry time and provide readily calculated reports. It also has a facility for student login where student can login and can see status of books issued as well request for book.
5.3 Future Recommendations
There is a future scope of this facility that many more features such as online lectures video tutorials can be added as well as online assignments submission facility , thus making it more interactive more user friendly and project which fulfills each users need in the best way possible.
35
REFRENCE
[1]
HonghaiKan,Zhimin Yang, Yue Wang, Nana Qi, “Research on Library Management System for CDs Attached to Books Based on Cloud Computing 2010.
[2]
Bao Sun, JiangweiFeng and Ling Liu, “A Study on How to Construct the Prediction Model of Library Lending of University 2011 Nanjing, Jiangsu, China.
[3]
ErxiangChen,MinghuiLiu,“Research and Design on Library Management System Based on Struts and Hibernate Framework 2009.
[4]
BGIL. (2017). BGIL. Retrieved 10 8, 2018, from Bharatiya Global Infomedia Ltd.: http://bgil.in/Download_PDF/catloge/Library%20Management%20System.pdf
[5]
WeihongYang,“Design and Implementation of Library Management System”, International Conference on MSIE (2015).
[6]
"geeksforgeeks," https://www.geeksforgeeks.org/types-of-feasibility-study-in-software-project-development/.
[7]
“greeksforgeeks.org,”[Online].Available:https://www.geeksforgeeks.org/dfd-for-library-management-system/"
[8]
"tutorialspoint," https://www.ukessays.com/essays/information-technology/methodology-the-waterfall-model-information-technology-essay..