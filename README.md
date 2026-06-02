# Calculator Using Java

A simple desktop calculator application built with **Java (Swing GUI)**.
The project source is provided in `calculator.rar` and contains a Maven-based Java project (`saqi`) created with NetBeans-style form files.

## Features

- Graphical calculator interface (Java Swing)
- Basic arithmetic operations:
  - Addition (`+`)
  - Subtraction (`-`)
  - Multiplication (`*`)
  - Division (`/`)
- Decimal number input (`.`)
- Clear button to reset the input

## Technologies Used

- Java
- Java Swing (GUI)
- Maven project structure (inside archive)

## Installation / Setup

1. Clone this repository.
2. Extract `calculator.rar` using a compatible tool (for example: 7-Zip, WinRAR, or `unrar`).
3. Open the extracted `saqi` project in your IDE (recommended: NetBeans/IntelliJ/Eclipse).

## How to Run

After extracting the archive, use one of the following approaches from the extracted `saqi` folder:

### Option 1: IDE (Recommended)
- Open `saqi` as a Java project.
- Run:
  - `src/main/java/com/mycompany/saqi/cal.java` (calculator window), or
  - set `com.mycompany.saqi.cal` as your run class.

### Option 2: Command Line (Maven + Java)

```bash
mvn clean package
java -cp target/classes com.mycompany.saqi.cal
```

## Basic Project Structure

Current repository root:

```text
calculator_using_java/
├── calculator.rar
└── README.md
```

Inside `calculator.rar`:

```text
saqi/
├── pom.xml
├── src/main/java/com/mycompany/saqi/
│   ├── Saqi.java
│   ├── cal.java
│   └── cal.form
└── target/
```

## Author

- **badar** (as referenced in source file headers)
