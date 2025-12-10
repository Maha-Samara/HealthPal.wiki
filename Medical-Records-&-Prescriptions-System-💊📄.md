## **Overview📌**

The Medical Records & Prescriptions System is one of the core modules in the HealthPal platform.
It allows doctors to create and manage prescriptions, and enables patients to securely access their prescribed medications and treatment information.

The module is built on top of:

> * prescriptionController.js
> * medicationController.js
> * Models: Prescription, Medication
> * Routes: /prescriptions, /medications

The system provides full CRUD functionality and enforces role-based permissions to ensure the privacy and integrity of medical data.

***

## **Prescription Creation Workflow 🧑‍⚕️✍️**
### **1. Doctor Creates a Prescription**

A doctor uses an authenticated endpoint to create a prescription for a patient.

The request includes:

> * Patient ID
> * Doctor ID
> * Medication details
> * Dosage
> * Duration
> * Instructions

Inside prescriptionController.js, the backend:

1. Validates the request
2. Ensures the requester has Doctor role
3. Creates a record in the Prescription model
4. Returns the new prescription to the client

***

## **Patient Prescription Access 👤📄**

Patients can view their prescriptions using:

Endpoint: GET /prescriptions/:patientId

The controller ensures:

> * Only the patient OR an admin may access the data

> * Returned data includes medication name, dosage, frequency, instructions

Patients cannot modify prescriptions—only doctors have that permission.

***

## **Medication Management 💊**

Medications are stored in a separate table and managed by:

> * medicationController.js
> * Routes /medications

This separation allows:

> * Reusability of medication types
> * Easier prescription creation
> * Standardized medication information

**Medication Operations Include:**

> * Adding a new medication
> * Fetching medication list
> * Updating medication details
> * Linking medication to a prescription

## **Data Structure Overview 🗂**
**Prescription Model**

Typical fields include:

> * id  
> * patientId  
> * doctorId  
> * medicationId  
> * dosage  
> * duration  
> * instructions  
> * createdAt  
> * updatedAt  

**Medication Model**
> * id  
> * name  
> * description  
> * sideEffects  
> * createdAt  
> * updatedAt  

***

## **Endpoints Summary 🔗**
**Prescription Endpoints**

<img width="781" height="277" alt="image" src="https://github.com/user-attachments/assets/8e5ac132-2d7d-4fd0-b230-a66974b54ed8" />

**Medication Endpoints**

<img width="782" height="207" alt="image" src="https://github.com/user-attachments/assets/9162f5d1-1be3-4c39-a6b4-19b9e88ecc90" />

***
## **Role-Based Access Enforcement 🛡**

Implemented through authMiddleware.js → verifyRole():

### **Doctors Can:**

> * Create prescriptions
> * Update prescriptions
> * View patient prescriptions

### **Patients Can:**

> * View ONLY their prescriptions
> * Download or check medication details

### **Admins Can:**

> * View all prescriptions
> * Delete or supervise medical records

## **Error Handling ❌**
Common errors handled:

> * Invalid prescription ID

> * Trying to access prescriptions belonging to another user

> * Missing medication fields

> * Unauthorized role

All error responses follow a structured JSON format for consistency.

***

## **Usage Example 💡**
**Doctor Creating a Prescription**
POST /prescriptions
{
  "patientId": 4,
  "medicationId": 2,
  "dosage": "2 pills daily",
  "duration": "7 days",
  "instructions": "Take after meals"
}

**Expected Response**
{
  "message": "Prescription created successfully",
  "prescription": { ... }
}

***

## **Conclusion 📝**

The Medical Records & Prescriptions System ensures accurate, secure, and role-controlled handling of sensitive medical information.
With separate medication and prescription modules, HealthPal enables a scalable and organized medical workflow suitable for real-world healthcare environments.