## **📌Overview**

The Reviews & Feedback Management module allows users to submit feedback regarding their experience with doctors, system features, or overall service quality.

The module is essential for:

> * Enhancing quality of care
> * Improving platform trust
> * Allowing users to express their satisfaction
> * Helping admins monitor user sentiment

This system is implemented using:

> * reviewController.js
> * Model: Review
> * Routes: /reviews

***

## **⭐ Core Features**
### **1. Add Review ✍️**

Users can submit a review after experiencing a service or interacting with a doctor.

A review typically includes:

> * Rating (1–5 stars)
> * Review text
> * User ID
> * Optional doctorId (if reviewing a doctor)

Endpoint: POST /reviews/create

Data structure:

{
  "userId": 4,
  "doctorId": 2,
  "rating": 5,
  "comment": "Very helpful and responsive!"
}

### **2. View All Reviews 🗂**

Admins and users can fetch all available reviews in the system.

Endpoint: GET /reviews/all

This is useful for:

> * Admin feedback dashboards
> * Doctor performance monitoring
> * User-facing review sections

### **3. View Reviews by User or Doctor 👤🧑‍⚕️**

The system supports filtering reviews based on:

> * User ID → patient’s feedback history
> * Doctor ID → doctor rating & comments

Possible Endpoints:
GET /reviews/user/:id
GET /reviews/doctor/:id

### **4. Delete Review (Admin Only) 🗑**

Admins may remove a review if:

> * It violates guidelines
> * Contains inappropriate content
> * Requested by user

Endpoint: DELETE /reviews/:id

***

## **🗂 Review Model Structure**

The Review model contains the following fields:

> * id  
> * userId  
> * doctorId (optional)  
> * rating  
> * comment  
> * createdAt  
> * updatedAt  


This flexible structure allows reviews to apply to:

> * Doctors
> * System features
> * User experience

***

## **🛡 Role-Based Access Control**
**Users Can:**

> * Add reviews
> * View their own reviews
> * View reviews of doctors

**Doctors Can:**

> * View feedback related to them
> * Cannot modify feedback
> * Cannot delete comments

**Admins Can:**

> * View all reviews
> * Delete inappropriate reviews
> * Moderate the feedback system

***

## **❌ Error Handling**

The module handles:

> * Missing rating or invalid numeric values
> * Empty or overly long comment text
> * Attempt to delete another user’s review
> * Requesting reviews for non-existing user/doctor
> * Unauthorized access

All errors return consistent JSON responses for the frontend.

***
## **🔗 Endpoints Summary**

<img width="746" height="255" alt="image" src="https://github.com/user-attachments/assets/b4731e25-5ce8-4a5c-8e23-f1bdd4a7b015" />

***
## **💡 Usage Example**
**Add Review**
POST /reviews/create
{
  "userId": 5,
  "doctorId": 3,
  "rating": 4,
  "comment": "Helpful consultation."
}

**Expected Response**
{
  "message": "Review added successfully",
  "review": { ... }
}

***

## **📝 Conclusion**

The Reviews & Feedback Management module provides an essential communication channel between users and the platform.
It enables transparency, accountability, and continuous improvement through structured feedback and a well-designed moderation system.