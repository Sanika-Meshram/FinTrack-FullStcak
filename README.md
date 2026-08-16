# FinTrack Pro

## Smart Expense & Recurring Payment Manager with Expense Anomaly Detection

FinTrack Pro is a smart personal finance management application designed to help users track expenses, manage recurring payments, monitor spending patterns, and identify unusual financial transactions.

The application combines a modern web interface with a secure backend and machine learning techniques to provide users with better visibility into their financial activities and spending behavior.

---

## Project Overview

Managing daily expenses and recurring payments manually can make it difficult to understand spending behavior and identify unusual transactions.

FinTrack Pro addresses this problem by providing a centralized platform where users can:

* Record and manage daily expenses
* Categorize transactions
* Track recurring payments
* Monitor spending patterns
* Identify unusual expenses
* View financial insights
* Securely manage their accounts

The system integrates **React.js, Spring Boot, MySQL, REST APIs, JWT Authentication, and Machine Learning** to create a complete full-stack financial management solution.

---

## Objectives

* Develop a centralized expense management system.
* Allow users to record and categorize financial transactions.
* Manage recurring payments and upcoming expenses.
* Analyze user spending patterns.
* Detect unusual or potentially anomalous transactions.
* Provide meaningful financial insights.
* Implement secure user authentication and authorization.
* Build a scalable full-stack web application.

---

## Key Features

### User Authentication

* User registration and login
* JWT-based authentication
* Secure API access
* Authentication-based user data management

### Expense Management

* Add new expenses
* Update expense details
* Delete expenses
* View transaction history
* Categorize expenses
* Track spending amounts

### Recurring Payment Management

* Add recurring payments
* Define payment frequency
* Track upcoming payments
* Monitor recurring financial commitments
* Manage subscription-related expenses

### Expense Analysis

The system analyzes spending behavior based on transaction history.

Users can gain insights into:

* Monthly spending
* Category-wise expenses
* Spending trends
* Frequent transactions
* Unusual spending patterns

### Expense Anomaly Detection

Machine learning techniques can be used to identify transactions that differ significantly from normal spending behavior.

Potentially anomalous transactions can be flagged for further review.

---

## Machine Learning Approach

FinTrack Pro can use multiple machine learning techniques for financial analysis and anomaly detection.

### Isolation Forest

Isolation Forest is used for detecting unusual transactions by identifying data points that are significantly different from normal spending patterns.

Example features:

* Transaction amount
* Expense category
* Transaction frequency
* Time-based spending behavior

### Autoencoder

An Autoencoder can learn normal spending patterns from historical transactions.

Transactions with high reconstruction errors can be considered potential anomalies.

### LSTM

Long Short-Term Memory networks can be used to analyze sequential spending behavior and identify patterns over time.

LSTM can also support future spending trend analysis.

### Linear Regression

Linear Regression can be used for basic financial trend analysis and expense forecasting based on historical spending data.

---

## System Architecture

```text
                ┌───────────────────────┐
                │       User            │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │     React.js          │
                │     Frontend          │
                └───────────┬───────────┘
                            │
                     REST API Requests
                            │
                            ▼
                ┌───────────────────────┐
                │     Spring Boot      │
                │       Backend        │
                ├───────────────────────┤
                │ Controller            │
                │ Service               │
                │ Repository            │
                │ JWT Authentication    │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │        MySQL          │
                │       Database        │
                └───────────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │ Machine Learning      │
                │ Anomaly Detection     │
                ├───────────────────────┤
                │ Isolation Forest      │
                │ Autoencoder           │
                │ LSTM                  │
                │ Linear Regression     │
                └───────────────────────┘
```

---

## Technology Stack

### Frontend

* React.js
* HTML5
* CSS3
* JavaScript
* Bootstrap / Tailwind CSS

### Backend

* Java
* Spring Boot
* Spring MVC
* Spring Data JPA
* Hibernate
* REST APIs
* JWT Authentication

### Database

* MySQL

### Machine Learning

* Python
* Pandas
* NumPy
* Scikit-learn
* TensorFlow / Keras

### Development Tools

* IntelliJ IDEA
* VS Code
* Postman
* Git
* GitHub

---

## Application Architecture

The backend follows a layered architecture:

```text
Controller Layer
       ↓
Service Layer
       ↓
Repository Layer
       ↓
Database Layer
```

### Controller Layer

Handles HTTP requests and provides REST APIs to the frontend.

### Service Layer

Contains business logic related to expenses, recurring payments, users, and financial analysis.

### Repository Layer

Uses Spring Data JPA to communicate with the MySQL database.

### Database Layer

Stores user information, expenses, recurring payments, categories, and other financial records.

---

## Database Design

Major entities include:

### User

Stores user account information.

Possible fields:

```text
id
name
email
password
```

### Expense

Stores individual expense transactions.

Possible fields:

```text
id
user_id
amount
category
description
date
payment_method
```

### Recurring Payment

Stores recurring financial commitments.

Possible fields:

```text
id
user_id
name
amount
frequency
start_date
next_payment_date
status
```

### Category

Used to organize expenses into meaningful groups.

Examples:

```text
Food
Travel
Shopping
Bills
Entertainment
Healthcare
Education
Others
```

---

## REST API Modules

The application can expose REST APIs for:

### Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

### Expenses

```text
POST   /api/expenses
GET    /api/expenses
GET    /api/expenses/{id}
PUT    /api/expenses/{id}
DELETE /api/expenses/{id}
```

### Recurring Payments

```text
POST   /api/recurring-payments
GET    /api/recurring-payments
GET    /api/recurring-payments/{id}
PUT    /api/recurring-payments/{id}
DELETE /api/recurring-payments/{id}
```

---

## Expense Anomaly Detection Workflow

```text
Transaction Data
       ↓
Data Cleaning
       ↓
Feature Engineering
       ↓
Model Training
       ↓
Anomaly Detection
       ↓
Flag Unusual Transactions
       ↓
Display Financial Insights
```

---

## Example Anomaly Detection Features

The machine learning model can consider:

| Feature           | Description                       |
| ----------------- | --------------------------------- |
| Amount            | Transaction amount                |
| Category          | Expense category                  |
| Frequency         | Number of similar transactions    |
| Date              | Transaction date                  |
| Monthly Spending  | Total monthly expense             |
| Average Expense   | User's average transaction amount |
| Category Spending | Spending within a category        |




## Testing

REST APIs can be tested using **Postman**.

Testing includes:

* User registration
* User login
* Add expense
* Get expenses
* Update expense
* Delete expense
* Add recurring payment
* Get recurring payments
* Update recurring payment
* Delete recurring payment
* Authentication and authorization
* Anomaly detection results

---

## Security

The application uses JWT-based authentication to protect user-specific financial information.

The authentication flow is:

```text
User Login
    ↓
Validate Credentials
    ↓
Generate JWT Token
    ↓
Client Stores Token
    ↓
Token Sent With API Requests
    ↓
Backend Validates Token
    ↓
Authorized Request
```

---

## Benefits

* Centralized expense management
* Easy recurring payment tracking
* Improved financial awareness
* Identification of unusual transactions
* Secure user authentication
* Data-driven financial insights
* Scalable full-stack architecture
* Potential for intelligent financial recommendations

---

## Future Enhancements

Future versions of FinTrack Pro can include:

* AI-powered financial recommendations
* Budget creation and monitoring
* Monthly financial reports
* Email and notification reminders
* Subscription management
* Advanced spending prediction
* Interactive financial dashboards
* Mobile application
* Cloud deployment
* Personalized savings recommendations
* Advanced anomaly detection models

---

## Skills Demonstrated

**Programming:**
Java, Python, JavaScript

**Frontend:**
React.js, HTML, CSS, Bootstrap, Tailwind CSS

**Backend:**
Spring Boot, Spring MVC, REST APIs, Spring Data JPA, Hibernate

**Database:**
MySQL

**Machine Learning:**
Scikit-learn, TensorFlow/Keras, Isolation Forest, Autoencoder, LSTM, Linear Regression

**Tools:**
Git, GitHub, Postman, IntelliJ IDEA, VS Code

**Concepts:**
OOP, MVC, Layered Architecture, REST API Development, JWT Authentication, CRUD Operations, Data Analysis, Anomaly Detection


## License

This project is developed for educational and academic purposes.
