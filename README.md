# Connect Me – Employee Management System

A desktop application for Connect Me, a mobile service provider, to help HR staff manage departments, designations and employees. Built with Java Swing (NetBeans) using object-oriented design.

## Features
- HR Manager and HR Assistant account screens
- Add departments and designations
- Add new employees to departments and designations, with input validation
- Search employees by name, department or designation
- Swing (JFrame) interface designed in NetBeans

## Screenshots
| Welcome | Login |
|---|---|
| <img src="screenshots/welcome.png" width="400"> | <img src="screenshots/login.png" width="400"> |

| HR Manager | Add Department |
|---|---|
| <img src="screenshots/hr-manager.png" width="400"> | <img src="screenshots/add-department.png" width="400"> |

| Add Employee | Search Employee |
|---|---|
| <img src="screenshots/add-employee.png" width="400"> | <img src="screenshots/search-employee.png" width="400"> |

## Tech Stack
Java, Swing (JFrame), NetBeans, UML (use case, class and sequence diagrams)

## Project Structure
- `src/connectme/`: Java classes, NetBeans `.form` files and images
- `docs/`: UML diagram

## How to Run
1. Install a JDK and NetBeans
2. Create a new Java Application project, add a package named `connectme` and copy the files from `src/connectme/` into it
3. Run the class that contains the `main` method

## Known Limitations
- Data is held in the application tables while it is running and is not saved to a file or database
- Login uses hard-coded demo credentials
- NetBeans project files are not included

## About
Developed as an HND Computing & Software Engineering assignment (OOP module) at ICBT Campus, Cardiff Metropolitan University.
