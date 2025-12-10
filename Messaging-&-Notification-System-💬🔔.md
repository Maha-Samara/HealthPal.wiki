## **Overview**

The Messaging & Notification System in HealthPal facilitates secure communication between users (patients, doctors, and admins) and ensures timely delivery of important alerts such as prescription updates, reminders, and system actions.

This module is built using:

> * messageController.js
> * notificationController.js
> * Models: Message, Notification
> * Routes: /messages, /notifications
> * JWT Authentication & Role Verification

The system ensures privacy, role protection, and structured message storage.

***

## **💬 1. Messaging System**

The messaging feature allows users to exchange text messages securely inside the system.
Each message includes a sender, receiver, content, and timestamp.

### **Sending Messages 📩**
Endpoint: POST /messages/send

Handled by sendMessage() inside messageController.js.

**Workflow**

1. User sends a request with:

> * senderId
> * receiverId
> * content

2. The controller validates the request

3. Message is saved into the Message model

4. A success response is returned

**Message Data Structure**
> * id  
> * senderId  
> * receiverId  
> * content  
> * createdAt  

### **Viewing Message History 🗂**
Endpoint: GET /messages/conversation/:user1/:user2

Handled by getConversation() inside messageController.js.

**Features**

> * Retrieves all messages between two users
> * Ordered chronologically
> * Role-based validation prevents unauthorized access

**Message Filtering Options**

Potential filters (based on controller logic):

> * By user
> * By conversation
> * By date

### **Error Handling in Messaging ❌**

Examples:

> * Sending empty content

> * Invalid receiver

> * Unauthorized access

> * Sending messages without authentication

***

## **🔔 2. Notification System**

Notifications keep users updated on important events such as:

> * New prescriptions
> * Payment confirmations
> * Subscription renewals
> * Admin messages
> * Health progress reminders

This module is handled by:

> * notificationController.js
> * Notification Routes

### **Sending Notifications**
Endpoint: POST /notifications/create

Used by the system or admin to notify users about:

> * Prescription updates
> * New system features
> * Important alerts

### **Viewing Notifications**
Endpoint: GET /notifications/:userId

Returns a list of notifications for the logged-in user.

Each notification includes:
> * id  
> * userId  
> * message  
> * isRead  
> * createdAt  

### **Marking Notifications as Read ✔**
Endpoint: PUT /notifications/read/:id

This updates the isRead field to true, ensuring users can keep track of their alerts.

***

## **🛡 Role-Based Access Control**
**Patients Can:**

> * Send messages to doctors
> * View notifications
> * Communicate with admins in some workflows

**Doctors Can:**

> * Message patients
> * Receive critical patient updates
> * Create system notifications related to medical changes

**Admins Can:**

> * View system-wide communication
> * Send global or targeted notifications
> * Moderate inappropriate messages (if needed)

***

## **🔗 Endpoints Summary**

**Message Endpoints**

<img width="694" height="115" alt="image" src="https://github.com/user-attachments/assets/2ee8824a-7286-43ac-9a1e-bf1779d7df55" />

**Notification Endpoints**

<img width="692" height="163" alt="image" src="https://github.com/user-attachments/assets/f4d9d372-2526-4139-95f2-41be3c6b52a4" />

***

## **⚠️ Error Handling**

Handled within controllers:

> * Unauthorized user attempts
> * Invalid message ID
> * Missing fields
> * Accessing another user’s notifications

Consistent JSON response format ensures clear debugging and frontend compatibility.

***

## **💡 Usage Examples**
**Send a Message**
POST /messages/send
{
  "senderId": 2,
  "receiverId": 7,
  "content": "Hello, your prescription has been updated."
}

**Get Notifications**
GET /notifications/7

**Mark as Read**
PUT /notifications/read/3

***

## **📝 Conclusion**

The Messaging & Notification System provides an efficient communication layer that enhances coordination between doctors, patients, and administrators.
With structured models, clean controllers, and strong role-based access control, it ensures secure and meaningful interactions across the HealthPal ecosystem.
