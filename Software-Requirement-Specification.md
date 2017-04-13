# Simple Messenger
Software Requirement Specification (SRS) for Simple Messenger

## Changelog
Date | Version | Description | Author
--- | --- | --- | ---
April 9th 2017 | 0.1 | Draft for section 2, 4 | Cika Desela
April 10th 2017 | 0.2 | Draft for section 1 | Livia Lohanda
April 10th 2017 | 0.3 | Draft for section 7 | Alvin Callysta
April 11th 2017 | 0.4 | Draft for section 3 | Nathania
April 12th 2017 | 0.5 | Draft for section 5 | Cika Desela
April 13th 2017 | 0.6 | Additional contents | Livia Lohanda

---

## 1. Introduction

### 1.1 Purpose
This SRS is made to inform users and stakeholders about _Simple Messenger_ application, its description and requirements, main features and constraints.

### 1.2 Scope
The overall software system for _Simple Messenger_ will be made in Eclipse IDE and using Java 8 as its main coding language. Main features for this application is communication between users, socket programming implementation and implicit client-server communication.

For more information, please refer to [product function]() and [software product features]().

### 1.3 Definitions, Acronyms, Abbreviations, References
- _CSC_: coding standard and conventions
- _SRS_: software requirement specification
- Client-server: relationship between client (end-users) and server (provider, admin)
- _JRE_: Java Runtime Environment, required to run the program.
- _JDK_: Java Development Kit, required in development stage.
- _GUI_: graphical user interface
- _Repo_: repository

### 1.4 Overview
This SRS will generally describe what and how to develop _Simple Messenger_ application. The document will particularly explains general description, functional and non-functional requirements, constraints and dependencies, interfaces and attributes.

---

## 2. Overall Description

### 2.1 Product Perspective
_Simple Messenger_ is a chatting application at its core. It includes basic necessities of a messenger and involve client-server communication.

### 2.2 Product Function
- Chatting between users in chat rooms.
- See online users in particular chat room.
- See user that has just entered the chat room.
- Leave chat room.
- Chat with multiple users (group chatting).
- Send private messages between users.
- Send files between users.

### 2.3 User Characteristics
End-users are expected to have basic competency in using chatting applications and how to access them.

### 2.4 Constraint
- Hardware limitations
- Dependency to JRE

### 2.5 Assumptions and Dependencies
- Actors:
  - Client
  - Server
- Role:
  - Clients as _Simple Messenger's_ end-user
  - Server as facilitator among clients
- Assumption and dependencies:
  - _Simple Messenger_ can be used without internet connection
  - _Simple Messenger_ can be used by multiple clients at the same time
  - _Simple Messenger_ needs JRE to run the application
  - Client cannot be online if server is not online

---

## 3. External Interface Requirement

### 3.1 User Interface
Both user and server needs to run with GUI. Information about basic socket programming such as `socket opened` or `socket closed` can be shown in console, but any interaction and input must be done via GUI.

The GUI will be divided in three to four section:
- Top section  
  This section includes status bar for both user and system. It shows the connection status of the program, port number and username, and other information needed. User will be able to change their display name here.
- Middle section  
  This section contains chatlog and should be the biggest section in the application. Any information regarding to interaction among users and server will be shown here, such as messages and connection/disconnection message.
- Bottom section  
  For user's GUI display, this section contains text area to input chat message and send button.
- Sidebar section  
  This section contains list of online users.

### 3.2 Hardware Interface
_Simple Messenger_ has no hardware requirement.

### 3.3 Software Interface
_Simple Messenger_ use Eclipse (min. Mars) as default IDE and Java 8 for programming language. Any system operating with JRE installed will be able to support the application, while JDK 8u121 is needed in development stage.

### 3.4 Communication Interface
_Simple Messenger_ implements **socket programming** to enable client-server connection and chatting sessions.

---

## 4. Software Product Features
- Unique username for each client
- Information about online users
- Client-server communication
- Disconnection by client to server
- Information about user that has just joined the chat room
- Information about user that has just left the chat room
- Private messaging
- General messaging
- File transfer via private messaging

---

## 5. Other Requirements

### 5.1 Performance Requirements
_Simple Messenger_ tries to accommodate all client's specification. As long as the minimum requirements are fulfilled, the application will run smoothly. Also, a user will be able to connect with more than one server, according to the inputted port number (this does not mean a user can connect to many server at the same time, instead they can choose which server to connect by entering the server's port number). A server will also be able to connect with more than one client at the same time to enable client's group chat in the application.

### 5.2 Operational Requirements
Since _Simple Messenger_ in user's perspective is going to facillitate users to communicate with each other, _Simple Messenger_ will become a medium for users to be connected with others by message sent by a user. This user must be connected to the server via the chosen port. 

---

## 6. Design Constraints

---

## 7. Software System Attributes: Non-functional Requirements

### 7.1 Reliability
_Simple Messenger_ provides user-friendly layout so that users can use the application's features easily, thus lessen human error. By using Git as version control, updates can be tracked easily and so does previous version of any data.

### 7.2 Availability
User can access _Simple Messenger_ at any condition since it does not require Internet connection. User requires JRE installed in their system to access _Simple Messenger_.

### 7.3 Security
Security will be maintained with these three principal:
- _Administrative control_. Before using the chatting service, user should follow a certain predefined procedure. Any suspicious activity not following these procedure will results in immediate inspection.
- _Logical control_. User's information will be encrypted properly. Also, users are required to provide strong password to avoid any attemps by unauthorized users.
- _Physical control_. Our server is well protected by credible and guaranteed security system. We also regularly assess our server's security level.

### 7.4 Maintainability
Users can easily give feedback and error reports while using our service, such as [GitHub Issues in our repo](http://github.com/chocochino/PPL-Jarkom/issues), since these issues can be easily documented and maintained. We also use continuous integration services to keep our project compatible with every updates.

---

## 8. Lesson Learned
- Version control is important to keep track of changes, especially when the rate of changes is really high.
- Documentations are important, as it is the underlying basis and guidelines before development stage begins.