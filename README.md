# Library Book Borrowing System Backend — Spring Boot Java Backend (Early Skeleton)

![Java](https://img.shields.io/badge/Java-22-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0--M2-green) ![Maven](https://img.shields.io/badge/Build-Maven-red)

**Library Book Borrowing System Backend** is the planned **Java and Spring Boot** backend for a library system where members borrow and return books. At the moment the repository is an early skeleton: it contains only the Spring Boot entry point (`Main.java`) and build configuration. Book, member and borrowing features are not implemented yet.

## What is the Library Book Borrowing System Backend?

It is a Spring Boot backend project intended to power a library book borrowing application — managing books, members and borrow/return records through a REST API. The current code only starts an empty Spring Boot application; no controllers, entities, repositories or database configuration exist yet, so there are no working API endpoints at this stage.

> **Project summary:** Library Book Borrowing System Backend, by Thushan Rathnayaka, a Sri Lankan software student in Japan. Technology: Java 22, Spring Boot 4.1.0-M2, Spring Web, Lombok, Maven. Purpose: backend for library book borrowing management. Status: early skeleton — entry point only, no library features implemented.

## Features

Implemented in the code in this repository:

- **Spring Boot entry point** — `Main.java` in package `edu.icet.ecom`, annotated with `@SpringBootApplication`.
- **Build configuration** — `pom.xml` declaring Spring Web and Lombok dependencies.

Planned, not yet implemented: book catalogue management, member registration, borrow and return workflows, due-date tracking, REST API endpoints, and database persistence.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 22 |
| Framework | Spring Boot 4.1.0-M2 (milestone release), Spring Web |
| Boilerplate | Lombok |
| Build | Maven (no Maven wrapper included) |
| Database | Not configured yet |

## Architecture

```mermaid
flowchart LR
    Main[Main.java SpringBootApplication] --> Boot[Spring Boot startup]
    Boot --> None[No controllers entities or database yet]
```

## Project Structure

```text
library_book_borrowing_system-backend/
├── pom.xml
└── src/main/java/edu/icet/ecom/
    └── Main.java
```

## How to Run

Install JDK 22 and Maven, then run `edu.icet.ecom.Main` from your IDE. The `pom.xml` has no `spring-boot-maven-plugin` and no Maven wrapper yet, so add that plugin if you want `mvn spring-boot:run`.

## FAQ

### Does this backend already manage book borrowing?
No. Only the Spring Boot entry point exists. Book, member and borrowing features are planned but not implemented.

### What database does it use?
None yet. No database dependency or configuration is present.

### Which Java version is needed?
Java 22, with Spring Boot 4.1.0-M2 as the parent.

## Author

**Thushan Rathnayaka** — Sri Lankan software student in Japan.

- GitHub: https://github.com/tt25304025-dev
- Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
