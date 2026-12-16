# Source Code Documentation

## Overview

This repository contains the complete source code for the **Online Event Registration Testing System** developed using Java, Selenium WebDriver, TestNG, and Maven.

---

## Source Code Organization

```
src/
│
├── main/
│   └── java/
│       ├── pages/
│       └── utils/
│
└── test/
    └── java/
        └── tests/
```

---

## Page Classes

The **pages** package implements the Page Object Model (POM).

- LoginPage.java
- EventSearchPage.java
- EventDetailsPage.java
- ParticipantRegistrationPage.java
- RegistrationConfirmationPage.java
- RegistrationHistoryPage.java
- CancellationPage.java

---

## Utility Classes

The **utils** package contains reusable helper classes.

- ExcelUtil.java
- ScreenshotUtil.java
- TestDelay.java

---

## Test Classes

The **tests** package contains automation test scripts.

- BaseTest.java
- LoginTest.java
- EventSearchTest.java
- EventDetailsAndSelectionTest.java
- RegistrationTest.java
- RegistrationHistoryAndCancellationTest.java

---

## Configuration Files

- pom.xml
- testng.xml

---

## Design Pattern

The project follows the **Page Object Model (POM)** design pattern to improve code maintainability, reusability, and readability.
