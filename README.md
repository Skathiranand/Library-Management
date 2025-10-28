# Library-Management
## AIM:
To study the problem statement, SRS document and draw all the UML diagrams of a Library Management System.
## Procedure :
### Usecase Diagram
- First, identify the **actors** (like `Librarian` and `Student`) and the **system boundary** (the "Library Management" box). Then, list all the **use cases** (functions like `Issue Book`, `Return Book`, `Search for Books`) inside the boundary and connect the actors to the functions they perform.

### Class Diagram
- Identify the main **classes** (nouns like `Book`, `Member`, `Librarian`). For each class, define its **attributes** (data like `+bookID`, `+name`) and **methods** (actions like `+borrowBook()`). Finally, draw solid lines to show the associations (relationships) between the classes.

### Activity Diagram
- Map the step-by-step **workflow** for a single use case (like borrowing a book) from a start node to an end node. Use **action boxes** for steps (`Search Books`), **diamond shapes** for decisions (`Book Available?`), and arrows to show the sequence of activities.

### Sequence Diagram 
- Show how objects interact **over time** for one specific scenario (like "Issue Book"). Place the objects (`Librarian`, `Library System`, `Database`) as vertical **lifelines** across the top. Then, draw **numbered messages** from top to bottom to show the exact sequence of calls between them.

### Communication Diagram
- This diagram shows the **relationships** between objects for a scenario (like "Checkout Book"). Place the objects (`Librarian`, `LibrarySystem`, `Member`, `Database`) on the diagram, draw links between them, and then add **numbered messages** along those links to show the sequence of communication.

### Package Diagram
- Group related classes and functions into **packages** (like folders, e.g., `Members`, `Librarian`). This organizes your system into logical modules. Then, draw dashed arrows (dependencies) to show how these packages and other components (like `Library` or `Admin`) relate to each other.

<br>

## UML Diagrams:
### USE CASE DIAGRAM:
<img width="949" height="781" alt="Screenshot 2025-10-07 151354" src="https://github.com/user-attachments/assets/1f6d859e-961a-47e8-af59-183c0f2aae08" />

<br>
### CLASS DIAGRAM:
<img width="1039" height="762" alt="Screenshot 2025-10-07 151340" src="https://github.com/user-attachments/assets/896cef3d-0912-4fa8-9f52-e7c81d604f36" />

<br>
### SEQUENCE DIAGRAM:
<img width="1002" height="876" alt="Screenshot 2025-10-07 151327" src="https://github.com/user-attachments/assets/d26567cc-f8c5-497b-bd0d-8e851a67e059" />

<br>
### COMMUNICATION DIAGRAM:
<img width="1067" height="510" alt="Screenshot 2025-10-07 151318" src="https://github.com/user-attachments/assets/222fb63a-196b-43b6-b532-4b7ea32eec28" />

<br>
### ACTIVITY DIAGRAM:
<img width="986" height="874" alt="Screenshot 2025-10-07 151312" src="https://github.com/user-attachments/assets/ff0a4a15-de28-4124-8ae0-752f71abed22" />

<br>
### PACKAGE DIAGRAM:
<img width="870" height="586" alt="image" src="https://github.com/user-attachments/assets/390ecda2-5b45-4560-96f1-d16dee0d7d4d" />

<br>

### RESULT:
Thus the Library management system project was executed and the output was verified.
