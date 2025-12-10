# **📌Overview**

The User Authentication & Role Management module in HealthPal ensures secure and reliable access control across the platform.
The system manages user registration, login, logout, token handling, and role-based permissions by leveraging JWT, middleware validation, and a structured user model.

HealthPal supports multiple roles:

> * User (Patient)
> * Doctor
> * Admin

Each role has unique permissions and access levels enforced throughout the backend.

***
# **User Registration Process 📝**

Registration is handled through the /auth/register endpoint and processed in authController.js.

## **Registration Steps**

1. User submits registration details (name, email, password, role, etc.).

2. The system validates input data.

3. Passwords are hashed before saving.

4. A new account is created in the User model.

## **Patient Registration 👤**

Patients register using default user permissions.

## **Doctor Registration 🧑‍⚕️**

Doctors have additional responsibilities in the system, such as creating prescriptions.
Their role is stored in the role field of the User model.

## **Admin Account Creation 🛠**

Admins are usually created manually or through database seeding.
They have full platform access.

***
# **Authentication Features 🔒**

HealthPal uses JWT tokens for secure authentication.

## 1. JWT Token-Based Authentication

Handled through:

> * authController.js → login()

> * authMiddleware.js → verifyToken()

> * Once a user logs in:

> * A JWT token is created

> * Token includes user ID + role

> * Token is returned to the client for future requests

## 2. Token Blacklisting 🗑

When a user logs out, the token is stored in the TokenBlacklist table via:

/api/token/blacklist


This ensures:

> * Logged-out tokens cannot be reused

> * Sessions remain secure

## 3. Refresh Tokens (Optional Support)

The structure supports adding refresh tokens later if needed.

***
# **Password & Account Management 🔐**
## **Password Reset (Future Feature Ready)**

The project structure allows easy implementation of email-based password resets.

## **Change Password**

Users can update their password through user management endpoints inside userController.js.

***
# **Role-Based Access Control (RBAC) 🛡**

The system uses middleware to enforce role-based permissions.

## **Roles in HealthPal**

**Admin**→ Full access to all modules

**Doctor**→ Can create prescriptions and interact with patient records

**User (Patient)** → Can view their own prescriptions, progress, messages

### **RBAC Implementation**

In authMiddleware.js you can find:

exports.verifyRole = (requiredRole) => { ... }


This checks:

> * User is authenticated

> * User's role matches the required role

Used across routes such as:

> * /admin/... → Admin-only

> * /prescriptions/create → Doctor-only

> * /users/me → Patient-only

***
# **Validation & Error Handling ⚠️**
## **Input Validation**

Examples:

> * Email must be unique

> * Password must meet minimum length

> * Missing fields return a structured error

## **Authentication Errors**

> * Invalid token

> * Expired token

> * Blacklisted token

> * Unauthorized role

> * Invalid credentials

## **Handled inside:**

> * authController.js

> * authMiddleware.js

***
# **Endpoints Summary 🔗**
<img width="633" height="247" alt="image" src="https://github.com/user-attachments/assets/8ef9206f-fe5e-4954-8cd8-27a0acd4bb94" />

***
# **Database Models Involved 🗂**
### **User Model**

Fields:

> * id
> * name
> * email
> * password
> * role
> * createdAt
> * updatedAt

### **TokenBlacklist Model**

Fields:

> * id
> * token
> * createdAt

***

# **Conclusion 📝**

The Authentication & Role Management module forms the security backbone of HealthPal.
With JWT authentication, token blacklisting, and RBAC, the platform ensures secure access and reliable identity validation across all its medical and administrative features.