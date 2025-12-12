# 🏥 Welcome to the HealthPal Backend Wiki 
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4ba24aef-e2ce-4ac0-8fed-f63450950e8e" />

## **📌 Overview**

HealthPal is a comprehensive digital health management system designed to streamline communication between patients, doctors, and administrators, while providing tools to track medical records, prescriptions, workouts, meals, and overall wellness progress.

The platform empowers users to manage their health journey efficiently through a secure, user-friendly backend system. It combines authentication, data tracking, notifications, messaging, payments, and reporting—all under one unified architecture.

With its modular structure and maintainable codebase, HealthPal is built for scalability, enabling future expansions such as AI-based predictions, analytics dashboards, and mobile app integrations.

***

## **🎯 Core Features**
### 1. User Authentication & Roles

HealthPal uses JWT-based authentication with three main user roles:
> * Admin
> * Doctor
> * User (Patient)

Each role has specific permissions, enabling secure and structured access across the platform.

### 2. Medical Records & Health Tracking
The system allows users to:

> * View and manage prescriptions
> * Track medications
> * Log meals, workouts, and health progress
> * Maintain long-term medical timelines for doctors to review

### 3. Messaging & Communication 📨
A built-in messaging system allows patients and doctors to exchange messages securely, helping maintain continuous care.

### 4. Subscriptions & Payments 💳
The platform supports:

> * Subscription management
> * Payment tracking
> * Generating financial and activity reports
> * Secure handling of payment history

### 5. Notifications 🔔
Automatic notifications for:

> * Medication reminders
> * Appointment alerts
> * Prescription updates
> * Subscription renewals

### 6. Reviews & Reporting
Users can leave reviews for services, while admins can generate:

> * Monthly reports
> * User activity summaries
> * System performance insights

***

## **🛠️ Additional Features**
### Token Blacklist System 🔐

Ensures secure logout by invalidating tokens after use.

### PDF / Reporting Tools

The backend supports generating structured data ready for PDF reporting.

### External Integrations

The system is built to support future integrations such as:

> * Email systems
> * Analytics tools
> * AI recommendations

***

## **🧱 Project Architecture**

HealthPal follows a clean and modular backend architecture based on Node.js and Express using the MVC pattern.

Routes → Controllers → Models → Database (MySQL + Sequelize)

### Key Architectural Highlights

> **Separation of Concerns:** Every module has its own controller, route, and model.

> **Middleware Layer:** Handles authentication, role checks, and validation.

> **Database Layer:** Fully scalable SQL schema built using Sequelize migrations.

> **Extensibility:** New modules (e.g., analytics, notifications, AI scoring) can be plugged easily.

***

## **🤔 Why Node.js?**

Node.js was chosen as the backend technology for HealthPal due to its ability to handle multiple simultaneous requests efficiently—an essential requirement for real-time medical data management.

### Reasons for Choosing Node.js

1. **High Performance:** Built on the V8 engine, making API requests extremely fast.

2. **Scalability:** Perfect for applications with continuous and growing user interactions.

3. **Reusable Code with JavaScript:** Developers work with one language across routes, controllers, and services.

4. **Massive Ecosystem:** npm provides thousands of dependable packages (authentication, logging, ORM…).

5. **Community Support:** Huge community ensures constant updates, improvements & learning resources.

Node.js ensures HealthPal runs smoothly under high load and remains flexible for future enhancements.

***

## **🗂️ File Structure**

Here is the high-level structure of the HealthPal backend:

<img width="299" height="448" alt="image" src="https://github.com/user-attachments/assets/b5ff8bdf-5ae4-4b77-bf90-454f643a676b" />


### **📘 Detailed Description of Key Files & Folders**
**config/database.js**

Handles the database connection using Sequelize (host, credentials, dialect, pool settings).

**controllers/**

Contains logic that processes incoming requests and communicates with models.
Examples:
authController.js, userController.js, messageController.js, paymentController.js

**models/**

Defines database models such as:

* User
* Prescription
* Medication
* Progress
* Subscription
* Message

Each model maps directly to an SQL table.

**routes/**

Defines API endpoints and links them to controller functions.

**middleware/**

Handles:

* Auth verification
* Role-based access control
* Token blacklist checks

**migrations/**

Contains all Sequelize migration files for creating and modifying tables.

**utils/authMiddleware.js**

Reusable JWT validator and helper functions.

**app.js**

Initializes Express, loads middleware, and registers all routes.

**server.js**

Entry point of the application — launches the server.

***

## **🚀 API Documentation**

All API endpoints are documented in Postman.
The collection includes all request examples, response formats, and detailed parameter descriptions.

[Postman Documentation](https://sewarasaad21-2098702.postman.co/workspace/8b9c9c20-bb02-4034-874f-333b308506e9/documentation/49723859-ff63ddf4-3f0f-40f4-9c0f-7ce0a0f639e1)

***

## **🎥 Demo**

A demo video will be added here once available.
[View Demo](https://drive.google.com/file/d/1AtDXmHwg2l0t2oAtStNOiegvBCqUKp6a/view?usp=sharing)

***

## **🔷 UML Diagram**

<img width="1396" height="1141" alt="UML" src="https://github.com/user-attachments/assets/1bcd6231-cb33-49cb-8294-7646a8376e1f" />

***


🌟 Thank You for Exploring HealthPal!

Navigate the rest of the Wiki to learn more about our architecture, database schema, and API documentation.