## **📌Overview**

The Subscription & Payment Processing module manages user subscription plans, payment tracking, and financial reporting within the HealthPal platform.

This system ensures:

> * Smooth onboarding into subscription tiers
> * Accurate payment recording
> * Transparent financial history
> * Automatic plan activation and deactivation

Backend components:

> * Controllers: subscriptionController.js, paymentController.js
> * Models: Subscription, Payment
> * Routes: /subscriptions, /payments
> * Authentication: JWT + Role Validation

***

## **⭐ Subscription System**

HealthPal allows users to subscribe to different plans (e.g., Basic or Premium), each offering access to specific features.

### **1. Creating a Subscription Plan 📦**

Admins can create subscription plans that define:

> * Plan name
> * Price
> * Duration (e.g., 30 days)
> * Description

Endpoint: POST /subscriptions/create

Only admins are allowed to create plans.

### **2. User Subscription Activation 🔓**

When a user subscribes:

> * The subscription is linked to their userId
> * Start and end dates are automatically calculated
> * Payment is logged immediately after successful subscription

Endpoint: POST /subscriptions/activate
Fields:
> * userId  
> * subscriptionPlanId  
> * startDate  
> * endDate  

### **3. Viewing User Subscription Status 📅**

Users can check whether:

> * Their subscription is active
> * When it expires
> * What plan they belong to

Endpoint: GET /subscriptions/user/:id
### **4. Subscription Expiration Handling ⏳**

The system calculates:

> * Remaining validity
> * Expiration date
> * Whether renewal is required

Admins can mark subscriptions as expired manually if needed.

***

## **💰 Payment Processing System**

Payments are tracked through the Payment model and handled via paymentController.js.

### **1. Adding a Payment Record 🧾**

When a user subscribes or renews their plan, a payment entry is created with:

> * Amount
> * Payment method
> * Subscription ID
> * Status
> * Date

Endpoint: POST /payments/create
### **2. Viewing Payment History 📄**

Users and admins may view past transactions.

Endpoint: GET /payments/user/:id

→ Returns all payments made by a user.

Endpoint: GET /payments/all

→ Admin-only access to all system-wide transactions.

### **3. Updating Payment Status 🟡🟢🔴**

Admins can update failed or pending payments.

Endpoint: PUT /payments/update/:id

Possible statuses:

> * pending
> * success
> * failed

### **4. Payment Failures & Error Handling ❌**

Common issues include:

> * Missing payment fields
> * Invalid subscription ID
> * Tried accessing another user’s payment history
> * Unauthorized access

Error responses follow standardized JSON formatting.

***

## **🧮 Financial Reports 📊**

Admins can generate monthly or overall revenue reports using payment data.

Although not implemented as a separate controller, the structure supports:

> * Total revenue
> * Monthly user subscriptions
> * Most popular plans
> * Failed vs successful payment ratios

Data is easily accessible via:

Payment.findAll()
Subscription.findAll()

***

## **🗂 Models Overview**
**Subscription Model**
> * id  
> * planName  
> * description  
> * price  
> * duration  
> * createdAt  
> * updatedAt  

UserSubscription (if used)

Some projects store an intermediate table.
If not present, subscription data is stored directly on user.

**Payment Model**
> * id  
> * userId  
> * subscriptionId  
> * amount  
> * status  
> * paymentMethod  
> * createdAt  
> * updatedAt  

***
## **🔗 Endpoints Summary**

**Subscription Endpoints**

<img width="710" height="212" alt="image" src="https://github.com/user-attachments/assets/23c9e8c5-b30a-4d2f-880a-4a8b19a10b10" />

**Payment Endpoints**

<img width="704" height="203" alt="image" src="https://github.com/user-attachments/assets/f2c43e81-e29c-420a-a24d-7d8ee16d3ba6" />


***
## **🛡 Role-Based Access Control**
**Users Can:**

> * Activate subscriptions
> * View their own payment history
> * Make payments

**Admins Can:**

> * Create subscription plans
> * View all payment logs
> * Update payment status
> * Manage active/expired plans

***

## **💡 Usage Example**
**Activate Subscription**
POST /subscriptions/activate
{
  "userId": 4,
  "subscriptionPlanId": 2
}

**Add Payment**
POST /payments/create
{
  "userId": 4,
  "subscriptionId": 2,
  "amount": 20,
  "paymentMethod": "Credit Card"
}

***

## **📝 Conclusion**

The Subscription & Payment Processing system provides robust financial and plan management features that ensure smooth operation of HealthPal’s premium services.
With cleanly structured models and secure role-based access control, this module enables scalable and transparent handling of subscriptions and payments.