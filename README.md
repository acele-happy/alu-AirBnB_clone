# AirBnB Clone – Console

## Project Overview
This project is the initial step in creating an AirBnB clone.  
In this phase, we develop a **command-line interpreter** (console) to manage the core AirBnB objects.

---

## Objectives
- Implement a **BaseModel** class to handle:
  - Instance initialization  
  - Serialization  
  - Deserialization  

- Establish a simple serialization/deserialization process:  
  `Instance ↔ Dictionary ↔ JSON string ↔ File`

- Define all AirBnB-related classes (e.g., `User`, `State`, `City`, `Place`, etc.) that inherit from **BaseModel**.

- Develop the first storage engine for the project: **FileStorage**.

- Write **unit tests** to validate:
  - All classes  
  - The storage engine  

---

## Features of the Command Interpreter
The console will be able to:

- **Create** new objects (e.g., a `User` or a `Place`).  
- **Retrieve** objects from storage (files, databases, etc.).  
- **Perform operations** on objects (e.g., count, compute statistics).  
- **Update** attributes of an object.  
- **Delete** objects.  

---
