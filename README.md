# DaftarMK — Java Desktop Course List Manager

A Java Swing desktop application for keeping a simple study-plan / course list, built as a
university Object-Oriented Programming project. Users can create an account, log in, view
their dashboard, and add courses, with data persisted in local text files.

## Features

- Login and registration screens.
- Dashboard with the saved course list.
- Add-course form for entering new course records.
- Pop-up dialogs for feedback.
- File-based persistence for users and courses.

## Tech stack

- Java 11
- Java Swing and NetBeans GUI Builder
- Maven
- Text-file persistence

## Run

Requirements: JDK 11 or newer and a graphical desktop session.

```bash
cd DaftarMK
java -jar DaftarMK-1.0-SNAPSHOT.jar
```

The app reads and writes `src/main/java/Databases/Data_MK.txt` and
`src/main/java/Databases/registrasi.txt`, so run it from the repository root where `src/`
exists. The repository includes a prebuilt executable JAR.

Build from source with Maven 3 and JDK 11+:

```bash
mvn clean package
```

## Project layout

```text
src/main/java/
  com/mycompany/daftarmk/   application entry point
  GUI/                      Login, Register, Dashboard, TambahMK, PopUp
  Classes/                  user and course models
  Databases/                text data files and storage helper
DaftarMK-1.0-SNAPSHOT.jar   prebuilt runnable JAR
pom.xml                     Maven build configuration
```

## Notes

- This is a teaching project; account credentials are stored in plain text in local files,
  not in a secured database.
- The app is intended for local, single-user use and has no test suite.
