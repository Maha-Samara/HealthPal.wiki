## **📌Overview**

The System Administration & User Management module is responsible for overseeing platform-wide operations, managing user accounts, supervising system activity, and ensuring secure access control.

Admins have the highest level of authority and can:

> * View and manage all users
> * Oversee medical records and prescriptions
> * Manage subscriptions & payments
> * Moderate reviews
> * Handle messages or notifications if needed

This module uses:

> * adminController.js
> * userController.js
> * Routes: /admin, /users
> * Models: User, Subscription, Payment, Prescription, etc.
> * Role-Based Access Control via authMiddleware.js

***

## **👥 User Management**
### **1. Viewing All Users**

Admins can fetch all users registered in the system.

Endpoint: GET /admin/users

Response includes:

> * User ID
> * Name
> * Email
> * Role
> * Account status

### **2. Updating User Information**

Admins may update user details such as:

> * Name
> * Email
> * Role
> * Subscription link
> * Status (active / deactivated)

Endpoint: PUT /admin/users/:id
### **3. Deleting or Deactivating Users 🚫**

To maintain platform security or remove inactive accounts, admins may delete a user.

Endpoint: DELETE /admin/users/:id

Deactivation instead of deletion is also possible depending on implementation.

***

## **🧑‍⚕️ Managing Doctors & Medical Activity**

Admins can:

> * View all doctors
> * Check patient-doctor interactions
> * Review prescriptions added by doctors
> * Remove invalid or incorrect medical records

Prescription supervision is implemented through the models:

> * Prescription
> * Medication

This ensures medical data integrity.

***

## **💳 Managing Subscriptions & Payments**

Admins are responsible for:

> * Approving or updating payment statuses
> * Viewing all user subscriptions
> * Viewing platform-wide transaction logs

Example Endpoints:
GET /subscriptions/all
GET /payments/all
PUT /payments/update/:id


These endpoints help admins supervise revenue and user plan status.

***

## **⭐ Review Moderation**

Admins may delete inappropriate or abusive reviews.

Endpoint: DELETE /reviews/:id

This maintains a healthy and respectful environment on HealthPal.

***

## **🔔 Notification Oversight**

Admins may:

> * Create system-wide notifications
> * Monitor user notifications
> * Ensure accurate delivery of reminders

Example:
POST /notifications/create


This is helpful for announcements, system updates, or medical alerts.

***

## **🛡 Role-Based Access Control (RBAC)**

Admin privileges are enforced through middleware:

verifyRole("admin")


This ensures:

> * No unauthorized user performs admin actions
> * Secure and clean separation of responsibilities

Role permissions summary:

<img width="554" height="160" alt="image" src="https://github.com/user-attachments/assets/c497b109-fbea-42e5-bf52-b0b45668b728" />

***
## **📊 System Reports & Monitoring**

HealthPal allows admins to view:

> * User activity
> * Subscription history
> * Financial reports
> * System growth indicators

Although not in a dedicated controller, all necessary data is accessible via:

> * Payment model
> * Subscription model
> * User model

This enables easy integration with dashboards or reporting systems.

***

## **🧭 Admin Endpoints Summary**
<img width="690" height="295" alt="image" src="https://github.com/user-attachments/assets/fd10b611-1b96-4644-b14b-a56881783d79" />

***
## **📝 Conclusion**

The System Administration & User Management module provides centralized control over the platform. By enabling administrators to manage users, medical records, payments, and communication channels, HealthPal maintains a secure, scalable, and well-organized ecosystem.

This module creates the foundation for future enhancements like:

> * Admin dashboards
> * Advanced reporting
> * System analytics
> * AI-based anomaly detection