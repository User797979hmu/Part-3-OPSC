ST10394908 Neo Mothibedi's Group

# Part-3-OPSC
Repository for submission 
# MoneyMap 🗺️
> A smart, intuitive Android application built in Kotlin to redefine how users track, manage, and optimize their personal finances.

---

## 📌 Project Overview
MoneyMap is designed to bridge the gap between complex financial spreadsheets and overly restrictive budgeting apps. The purpose of this application is to empower users with real-time financial clarity, allowing them to visualize their spending habits, set intelligent savings goals, and take control of their financial future through a clean, modern user interface.

### Key Features
* **Dynamic Expense Tracking:** Log and categorize expenses seamlessly.
* **Smart Budgeting:** Set monthly thresholds and receive visual indicators when approaching limits.
* **Data Visualization:** Interactive charts displaying spending distributions.
* **Secure Local Storage:** Built utilizing modern Android Jetpack architecture components.

---

## 🎨 Design Considerations
To ensure MoneyMap stands out from traditional, cluttered fintech applications, the design prioritizes minimalist aesthetics and high functional clarity.

### 1. User Interface (UI) & Experience (UX)
* **Product Differentiation:** Unlike standard budgeting tools that rely on dense data grids, MoneyMap utilizes a card-based layout with intentional whitespace to reduce cognitive overload.
* **Color Psychology:** A curated palette of calming blues and grays is used for navigation, while high-contrast accent colors (like coral and emerald) are reserved strictly for critical financial alerts and positive progress bars.
* **Accessibility:** Fully compliant with Material Design 3 guidelines, ensuring high contrast text, readable typography, and touch targets of at least 48x48dp.

### 2. Architecture & Patterns
* **MVVM Architecture:** Clean separation of concerns between the UI (View), Business Logic (ViewModel), and Data Layer (Repository/Room DB).
* **Reactive UI:** Utilizing Kotlin Coroutines and StateFlow to ensure the UI updates instantly whenever the underlying financial data changes.

---

## ⚙️ DevOps & Automation (GitHub Actions)
This project implements **Continuous Integration (CI)** using GitHub Actions to maintain high code quality and automate the build process.

### CI Workflow Pipeline
Every time code is pushed to the `main` or `develop` branches, or a pull request is created, our automated workflow triggers the following steps:
1.  **Environment Setup:** Configures the virtual runner with Java 17.
2.  **Linting & Quality Checks:** Runs Android Lint to enforce coding standards and detect static code issues.
3.  **Automated Testing:** Executes local unit tests to ensure business logic remains intact.
4.  **Build Verification:** Compiles the application to ensure there are no breaking syntax or configuration errors.
---

---

## 🛠️ Technical Implementation & Practices

### Code Comments & Documentation
The codebase is thoroughly documented using **KDoc** syntax for class and function headers. Inline comments are strategically utilized to explain *why* complex financial calculations or state mutations are occurring, rather than just *what* the code is doing.

### Logging Strategy
To demonstrate explicit control over the application lifecycle and data flow, structural logging is implemented via the Android `Log` utility:
* `Log.d()` (Debug) is used to track state changes in ViewModels and database transaction successes.
* `Log.e()` (Error) is paired with `try-catch` blocks during database migrations or user input parsing to catch exceptions gracefully.

* ## 📚 References & Bibliography

This project was built using industry-standard architectural patterns, official documentation, and open-source libraries. Below are the comprehensive references used during the research, design, and development phases of MoneyMap.

### 1. Android Architecture & Core Development
* **Android Jetpack Architecture Guides:** Followed the official recommendations for building robust, production-quality apps using the MVVM pattern.
  * *Google Developer Documentation.* (2025). *Guide to App Architecture*. Available at: [https://developer.android.com/topic/architecture](https://developer.android.com/topic/architecture) (Accessed: March 2026).
* **Kotlin Coroutines & Flow:** Utilized for handling asynchronous data streams from the local database to the UI layer without blocking the main execution thread.
  * *JetBrains.* (2025). *Asynchronous Flow in Kotlin*. Available at: [https://kotlinlang.org/docs/flow.html](https://kotlinlang.org/docs/flow.html) (Accessed: March 2026).
* **Room Persistence Library:** Used to abstract SQLite operations and enforce secure, local user data caching.
  * *Google Developer Documentation.* (2025). *Save data in a local database using Room*. Available at: [https://developer.android.com/training/data-storage/room](https://developer.android.com/training/data-storage/room) (Accessed: March 2026).

### 2. UI/UX Design & Product Differentiation
* **Material Design 3 (M3):** Implemented for typography, color tokens, and accessible component design (ensuring minimum 48x48dp touch targets and appropriate contrast ratios).
  * *Google Design.* (2024). *Material Design 3 Specifications*. Available at: [https://m3.material.io/](https://m3.material.io/) (Accessed: March 2026).
* **Fintech UX Best Practices:** Researched to ensure MoneyMap actively differentiated its layout from traditional, data-dense financial grids by favoring intentional whitespace and card-based visibility.
  * *Interaction Design Foundation.* (2024). *Information Search and Data Display in Interface Design*. Available at: [https://www.interaction-design.org/](https://www.interaction-design.org/) (Accessed: March 2026).

### 3. DevOps & Automated Testing (GitHub Actions)
* **GitHub Actions Workflow Documentation:** Referenced to construct the continuous integration automated build and linting pipeline inside `.github/workflows/android-ci.yml`.
  * *GitHub Docs.* (2026). *Building and Testing Android Applications*. Available at: [https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-android](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-android) (Accessed: March 2026).
* **Android Lint & Logging Best Practices:** Used to structure clean diagnostic outputs and code quality checks.
  * *Android Tools Project.* (2025). *Lint Static Code Analysis*. Available at: [https://developer.android.com/studio/write/lint](https://developer.android.com/studio/write/lint) (Accessed: March 2026).

---
