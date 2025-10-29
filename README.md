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

![UseCaseDiagram1](https://github.com/user-attachments/assets/e472ac9d-740d-4d5b-891c-88ca7cd8ca39)

<br>

### CLASS DIAGRAM:

![ClassDiagram1](https://github.com/user-attachments/assets/ae207a34-7221-489a-976d-8c4c255faf33)

<br>

### SEQUENCE DIAGRAM:

![SequenceDiagram1](https://github.com/user-attachments/assets/329c84fe-0df3-4fe8-8716-2612d9457710)

<br>

### COMMUNICATION DIAGRAM:

![CommunicationDiagram1](https://github.com/user-attachments/assets/79869ab4-308c-4e3b-affc-b999b276beb6)

<br>

### ACTIVITY DIAGRAM:

![ActivityDiagram1](https://github.com/user-attachments/assets/13b804a5-3bdb-4d77-b625-9fa71849e039)

<br>

### PACKAGE DIAGRAM:

![PackageDiagram1](https://github.com/user-attachments/assets/731b47c8-9b46-41e2-9e5f-81b8ce8ad2ea)

<br>

### RESULT:
Thus the Library management system project was executed and the output was verified.
