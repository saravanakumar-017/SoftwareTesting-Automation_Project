# Source Code

This folder contains the complete source code for the Online Event Registration Testing System.

## Source Code Structure

```
src/
│
├── main/
│   ├── java/
│   │   ├── pages/
│   │   └── utils/
│
└── test/
    └── java/
        └── tests/
```

## Main Components

### Pages
- LoginPage
- EventSearchPage
- EventDetailsPage
- ParticipantRegistrationPage
- RegistrationConfirmationPage
- RegistrationHistoryPage
- CancellationPage

### Utilities
- ExcelUtil
- ScreenshotUtil
- TestDelay

### Test Classes
- LoginTest
- EventSearchTest
- EventDetailsAndSelectionTest
- RegistrationTest
- RegistrationHistoryAndCancellationTest

### Configuration Files

- pom.xml
- testng.xml

The project follows the Page Object Model (POM) design pattern for better code reusability and maintainability.
