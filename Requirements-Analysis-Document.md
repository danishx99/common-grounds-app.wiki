## Overview
This project aims to develop a web-based application to streamline the management responsibilities of body corporates in sectional title properties. The application will facilitate tasks such as managing entry/exit, visitor logs, issue management, fines, notices, reporting, and notifications. It will cater to body corporates, residents, and staff of sectional title properties, adhering to Agile methodology, Continuous Integration/Continuous Deployment (CI/CD) principles, and a test-driven approach. By providing user verification, user management, issue management, fines, reporting, and notifications features, the application will enhance efficiency and communication within sectional title communities.

## Purpose, Audience, and Scope
### Purpose:
The purpose of this project is to develop a web-based application to streamline the management responsibilities of body corporates in sectional title properties. The application will facilitate tasks such as managing entry/exit, visitor logs, issue management, fines, notices, and reporting.
### Audience:
The primary audience for this application includes body corporates, residents, and staff (such as security and maintenance personnel) of sectional title properties. Additionally, the application may cater to property management companies and related stakeholders.
### Scope:
The scope of the project encompasses the design, development, and operationalization of a user-friendly, feature-rich platform. The platform will enable seamless management of various aspects of sectional title properties, including user verification, user management, issue management, fines, reporting, and notifications. The project will adhere to Agile methodology, incorporate Continuous Integration/Continuous Deployment (CI/CD) principles, and adopt a test-driven approach to ensure quality and efficiency throughout the development process.

## High-Level Functional and Non-Functional Requirements
### Functional Requirements:
Functional requirements define the basic system behavior. Essentially, they are what the system does or must not do, and can be thought of in terms of how the system responds to inputs. Functional requirements for our application include:
#### User Requirements:
- User Verification:
  Utilize a 3rd party identity provider for user authentication. Support three roles: Resident, Staff (security, maintenance, etc.), and Admin (Body corp). Employ camera technology for user identification.
  
- User Management:
  Admins should have the ability to manage users, including approving onboarding, removing access, and changing permissions.
  
- Issue Management:
  Allow residents to log different types of issues. Enable staff to update issue statuses and provide feedback.
  
- Fines:
  Admins should be able to issue fines with reasons specified. Notify residents of fines and enable them to pay fines. Maintain a record of fines, indicating if they are paid or outstanding.
  
- Reporting:
  Provide at least three types of reports on a dashboard: Fines per user (outstanding and historical), Maintenance issues (open vs. closed) over a specified time period, and a customizable view of choice. Allow export of reports in CSV or PDF format.
  
- Notifications:
  Allow Admins and Staff to send notifications visible on the user notifications board. Bonus: Implement automated weather extreme warnings to notify residents.


#### System Requirements:
Since the application is web-based, it will be able to be used on all browsers on all devices.
### Non-Functional Requirements:
Non-functional requirements are product properties that focus on user expectations and do not affect the basic functionality of the system. Non-Functional requirements for the Coding Competition Web Platform include:
#### Usability:
* The platform should be easy to use and navigate, with a simple and intuitive interface.

#### Accessibility:
* The platform should be accessible to users with disabilities and should comply with relevant accessibility guidelines and standards.

#### Reliability:
* The platform should be reliable and stable, with minimal downtime or errors. The server hosting the application should run without end(except for system maintenance) in order to make the application available at all times of the day, accommodating all users across the world.

#### Performance:
* The user must be able to switch between pages on the app promptly with the speed of their internet connection being the only bottleneck Models should have a fast enough response time in order to still provide a good user experience

#### Security:
* The platform should be secure, with robust measures in place to protect user data and prevent unauthorized access.

#### Maintainability:
* The platform should be easy to maintain and update, with clear and concise documentation and a well-organized codebase.

#### Scalability:
* The platform should be able to scale up as the user base grows, without compromising performance or stability.

#### Interoperability:
* The platform should be able to integrate with other systems and tools and should have a flexible and extensible architecture.

#### Data Integrity:
* The platform should ensure that user data is accurate, consistent, and up-to-date, with appropriate mechanisms in place to detect and correct errors.