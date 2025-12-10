## **📌Overview**

The Health Profile & Progress Tracking System enables users to monitor their daily health activities, including meals, workouts, weight changes, and overall progress.
This module is essential for helping patients maintain consistent habits and providing doctors with insights into a patient’s lifestyle and improvements.

This system is powered by these backend components:

> * progressController.js
> * mealController.js
> * workoutController.js
> * Models: Progress, Meal, Workout
> * Routes: /progress, /meals, /workouts

Each module supports logging, updating, retrieving, and analyzing health-related activities.

***

## **🧭 Core Functionalities 🎯**

**1. Daily Progress Tracking**

Users can log:

> * Calories consumed
> * Calories burned
> * Weight changes
> * Notes on daily activity

The backend stores each entry with the user ID and timestamp.

**2. Meal Logging System 🍽**

Meals are stored as individual entries linked to a user.

Users can:

> * Add meals
> * Edit meals
> * View all meals
> * Filter by date

Fields include:

> * mealName
> * calories
> * mealType (Breakfast / Lunch / Dinner / Snack)
> * date

**3. Workout Tracking System 🏋️‍♀️🔥**

Workouts allow users to log physical activity.

Each workout includes:

> * workoutType
> * duration
> * caloriesBurned
> * notes
> * date

Doctors can use this information to analyze patient activity levels.

**4. Weight & Health Metrics ⚖️**

Through the Progress model, users can record:

> * Weight
> * BMI (optional)
> * Daily notes
> * Health indicators

This enables the system to generate insight into long-term habits.

***

## **🗂 Data Models Overview**

**Progress Model**
> * id  
> * userId  
> * weight  
> * caloriesConsumed  
> * caloriesBurned  
> * notes  
> * date  
> * createdAt  
> * updatedAt  

**Meal Model**
> * id  
> * userId  
> * mealName  
> * calories  
> * mealType  
> * date  
> * createdAt  
> * updatedAt  

**Workout Model**
> * id  
> * userId  
> * workoutType  
> * duration  
> * caloriesBurned  
> * notes  
> * date  
> * createdAt  
> * updatedAt 

***

## **🔗 Endpoints Summary**

**Progress Endpoints**

<img width="707" height="205" alt="image" src="https://github.com/user-attachments/assets/db8135cf-210f-43cd-b5de-43f2ef985cd2" />

**Meal Endpoints**

<img width="656" height="201" alt="image" src="https://github.com/user-attachments/assets/577adf3c-a55c-47e9-a100-6a16171fe2fc" />

**Workout Endpoints**

<img width="664" height="203" alt="image" src="https://github.com/user-attachments/assets/c49d80af-9a68-4bee-8359-d5c4eee50457" />

***

## **🛡 Role-Based Access Control**
**Patients Can:**

> * Add/edit/delete their meals
> * Add/edit/delete workouts
> * View their daily progress
> * Update health logs

**Doctors Can:**

> * View patient progress
> * Access meals/workouts for medical assessment

**Admins Can:**

> * View all user progress
> * Remove inappropriate or corrupted entries

***

## **⚠️ Error Handling**

Common handled errors:

> * Invalid entry ID
> * Attempt to access another user’s data
> * Missing required fields
> * Incorrect date format

Backend controllers return:

> * 400 Bad Request for invalid input
> * 401 Unauthorized for missing/invalid token
> * 403 Forbidden for role violation
> * 404 Not Found for missing records

***

## **💡 Usage Example**
**Add a Meal Entry**
POST /meals
{
  "userId": 5,
  "mealName": "Grilled Chicken",
  "calories": 450,
  "mealType": "Lunch",
  "date": "2025-01-10"
}

**Expected Response**
{
  "message": "Meal added successfully",
  "meal": { ... }
}

***

## **📊 Future Enhancements (Supported by Structure)**

> * Weekly & monthly analytics

> * Auto-generated health recommendations

> * Trend detection (weight loss, calorie balance)

> * PDF reporting

***

## **📝 Conclusion**

The Health Profile & Progress Tracking System enables continuous monitoring of user lifestyle patterns, giving both patients and doctors the ability to track improvements, identify issues, and adjust health plans accordingly.
Its modular design and rich data structure allow for future expansion into AI-driven analytics.