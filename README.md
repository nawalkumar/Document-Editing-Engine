📄 Document Editing Engine (C++)

A modular, extensible document editing engine built in C++, inspired by core concepts of editors like Google Docs.
The system supports text, images, formatting elements, and flexible persistence using clean object-oriented design principles.

🚀 Features

Add text, images, line breaks, and tab spacing

Modular architecture for easy feature extension

Pluggable persistence layer (File / Database)

Clean separation of concerns

Console-based document rendering

🧠 Design Patterns Used
1. Decorator Pattern

Used to represent different document elements (Text, Image, NewLine, TabSpace)

Enables dynamic composition of document content

2. Strategy Pattern

Applied in the persistence layer

Allows switching between file storage and database storage without changing core logic

🏗️ Architecture Overview
DocumentElement (Abstract)
│
├── TextElement
├── ImageElement
├── NewLineElement
├── TabSpaceElement

Document
│
└── Holds a list of DocumentElement objects

Persistence (Interface)
│
├── FileStorage
└── DBStorage

DocumentEditor
│
└── Manages document creation, rendering, and saving

📂 Project Structure
.
├── DocumentElement.hpp
├── TextElement.cpp
├── ImageElement.cpp
├── NewLineElement.cpp
├── TabSpaceElement.cpp
├── Document.cpp
├── Persistence.hpp
├── FileStorage.cpp
├── DBStorage.cpp
├── DocumentEditor.cpp
└── main.cpp


(Note: Structure may vary if implemented in a single file.)

▶️ How to Run
Compile
g++ main.cpp -o document_editor

Execute
./document_editor

📌 Sample Output
Hello, world!
This is a real-world document editor example.
    Indented text after a tab space.
[Image: picture.jpg]


The rendered document is also saved as:

document.txt

🔧 Extensibility

You can easily extend the system by:

Adding new document elements (e.g., tables, headers, bold text)

Introducing new persistence strategies (e.g., cloud storage, REST APIs)

Integrating a GUI or web-based frontend in the future

🧪 Testability

Clear interfaces enable unit testing

Independent modules allow isolated testing of components

Persistence layer can be mocked for testing

🎯 Learning Outcomes

Practical use of OOP principles

Real-world application of design patterns

Understanding modular software architecture

Writing clean, maintainable C++ code

👤 Author

Naval Kumar
B.Tech Computer Science & Engineering
NIT Sikkim
