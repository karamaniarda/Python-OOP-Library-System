# Python OOP Library Management System

This repository demonstrates the fundamental differences between Procedural Programming and Object-Oriented Programming (OOP) using a Library Management System. 

## Project Overview
The project includes two different implementations to highlight how OOP solves the complexities and data vulnerabilities of procedural code:
* **Procedural Approach (`library_nonOOP.ipynb`):** Shows how global data structures leave data vulnerable to uncontrolled modifications without encapsulation.
* **OOP Approach (`library_OOP.ipynb`):** Demonstrates a modular and secure architecture using specific classes (`Book`, `Library`, `Admin`, `User`).

## OOP Principles Applied
* **Encapsulation:** Book attributes are protected from direct external access and managed through getter and setter methods to ensure data integrity.
* **Inheritance:** The `User` class inherits from the `Admin` class, preventing code duplication and adhering to the DRY (Don't Repeat Yourself) principle.
* **Polymorphism:** Methods like `display_info()` are implemented to exhibit different behaviors depending on the object type calling them.

*(Please review the included PDF report for a detailed theoretical analysis and architecture comparison in Turkish.)*
