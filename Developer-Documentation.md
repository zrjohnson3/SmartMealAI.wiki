# SmartMealAI — AI-Powered Personalized Nutrition and Meal Planning
> _Repository: [SmartMealAI](https://github.com/zrjohnson3/SmartMealAI)_

## A. Overview

**Project Name**: SmartMeal AI  
**Purpose**: SmartMeal AI is designed to streamline the process of meal planning and grocery shopping by using AI-powered recommendations tailored to users' dietary preferences, allergies, and health goals.

**Brief Description**:  
SmartMeal AI is a cross-platform application that generates personalized meal plans and grocery lists based on user inputs and preferences. The app uses AI (Gemini API) to craft tailored recipes, integrates with the Edamam API for nutrition information, and allows users to store and manage their preferences, saved meals, and goals via Firebase backend.

**Ideal Users**:
- Health-conscious individuals
- Users with dietary restrictions (vegan, gluten-free, etc.)
- Busy professionals seeking meal/grocery automation

**Main Features**:
- Account signup/login with Firebase Authentication
- Personalized user profile and meal planning survey
- Meal plan generation based on diet, allergies, goals
- Quickly regenerate a meals using plan
- Recipe generation using AI
- Save, edit, and view meal plans
- Net Promoter Score survey popup
- Metrics tracking (HEART framework) via Firebase Analytics
- Google AdMob

**Technologies Used**:
- **FlutterFlow** (UI + low-code integration)
- **Dart / Flutter**
- **Firebase (Firestore, Auth, Analytics)**
- **Gemini API (AI/LLM)**
- **Edamam Nutrition/Meal Planner API**

---

## B. Architecture

### Frontend Architecture
- Built in FlutterFlow using Dart.
- Responsive components.
- State management through FF state widgets and actions.
- Custom functions for computing grade, handling Firebase integration.

### Backend Architecture
- Firebase Auth for user management
- Firestore for real-time database
- Firebase Cloud Functions (planned for future enhancement)
- Firebase Analytics for tracking behavior
- Integration with:
  - Gemini API for AI-generated recipes
  - Edamam API for nutritional data and meal suggestions

---

## C. UX Flow

### Wireframes
![App Flow Diagram](https://github.com/zrjohnson3/SmartMealAI/blob/main/assets/images/app-flow.jpg)

### App Screen Flow
1. Login/Signup Screen
2. Onboarding Survey (preferences/goals)
3. Dashboard (View meal plan, regenerate meals)
4. Meal Detail Page
5. Grocery List
6. Profile and Preferences
7. Metrics/NPS popup (after 5 logins)

---

## D. Database Schema

### 📊 Firebase Firestore Schema – SmartMealAI

This document outlines the structured schema used in the SmartMealAI application. It reflects how collections and documents are organized across Firestore, ensuring maintainability, data integrity, and scalability for both development and production environments.

---

## 🔹 Collection: `users`

Stores primary user profile and account metadata.

| Field Name           | Data Type         | Description                                               |
|----------------------|------------------|-----------------------------------------------------------|
| `email`              | `String`         | User's email address                                      |
| `display_name`       | `String`         | User’s full name or display name                          |
| `photo_url`          | `Image Path`     | Optional profile image                                    |
| `uid`                | `String`         | Unique identifier (Auth UID)                              |
| `created_time`       | `DateTime`       | Timestamp of account creation                             |
| `phone_number`       | `String`         | Optional contact number                                   |
| `birthday`           | `DateTime`       | User’s birth date                                         |
| `login_count`        | `Integer`        | Number of logins                                          |
| `net_promoter_score` | `List<Double>`   | NPS scores (e.g., [8, 9, 10])                             |
| `feedback`           | `List<String>`   | Written user feedback entries                             |
| `last_meal_creation` | `DateTime`       | Timestamp of last AI meal generation                      |
| `one_or_three_days`  | `Boolean`        | Toggle for meal frequency preference                      |

---

## 🔹 Subcollection: `users → preferences`

Captures onboarding and dietary survey data for each user.

| Field Name             | Data Type          | Description                                              |
|------------------------|-------------------|----------------------------------------------------------|
| `uid`                  | `Doc Reference`   | Link to parent user                                      |
| `goals`                | `String`          | User-defined health goals                                |
| `notes`                | `String`          | Optional notes or freeform feedback                      |
| `gender`               | `String`          | User's gender                                            |
| `allergies_restrictions` | `List<String>` | Allergy/dietary restrictions                             |
| `weight`               | `String`          | User's weight (string to allow units flexibility)        |
| `height`               | `String`          | User's height                                            |
| `age`                  | `String`          | User's age                                               |
| `weekly_meal`          | `String`          | Number of meals per week targeted                        |
| `favorite_cuisine`     | `List<String>`    | Favorite cuisine types                                   |
| `dietary_preferences`  | `String`          | Vegan, Keto, etc.                                        |
| `activity_level`       | `String`          | Sedentary, Active, etc.                                  |
| `cal_target`           | `Integer`         | Daily calorie target                                     |

---

## 🔹 Subcollection: `users → userMeals`

Stores generated meal plans and associated metadata.

| Field Name     | Data Type         | Description                        |
|----------------|------------------|------------------------------------|
| `uid`          | `Doc Reference`  | Reference to user                  |
| `mealName`     | `String`         | Name of the generated meal         |
| `mealCalories` | `Double`         | Total calories                     |
| `mealItems`    | `List<String>`   | List of ingredients or items       |
| `createdAt`    | `DateTime`       | Timestamp when meal was created    |

---

## 🔹 Subcollection: `users → userFavoriteMeals`

Stores favorited meals with quick lookup capability.

| Field Name        | Data Type         | Description                      |
|-------------------|------------------|----------------------------------|
| `uid`             | `Doc Reference`  | Link to user                     |
| `mealNameFav`     | `String`         | Favorited meal name              |
| `mealCaloriesFav` | `Double`         | Calories                         |
| `mealRecipeFav`   | `List<String>`   | Step-by-step instructions        |
| `mealImageFav`    | `Image Path`     | Display image                    |

---

## 🔹 Subcollection: `users → aiRecipes`

Stores AI-generated recipes (via Gemini).

| Field Name     | Data Type         | Description                              |
|----------------|------------------|------------------------------------------|
| `uid`          | `Doc Reference`  | Link to user                             |
| `messageText`  | `String`         | AI response / recipe body                |
| `whenCreated`  | `DateTime`       | Timestamp of recipe generation           |

---

### 🔐 Best Practices

- **Environment Separation:** Each environment (Dev, Prod) has its own Firebase project.
- **Security Rules:** Enforce role-based access using Firestore Rules (`uid == request.auth.uid`).
- **Validation:** Prefer Firebase schema validation or FlutterFlow field constraints.

---

## E. Metrics

**Metrics Tracked (HEART Framework)**:
- Happiness: NPS survey on 5th login (Firebase + Custom Collection)
- Engagement: Firebase Analytics - avg. meal plans generated per session
- Adoption: Count of new signups via Firebase Auth
- Retention: Weekly returning users + plans generated
- Task Success: Completion of "Generate Meal Plan" & "Save Grocery List"

**Metric Collection**:
- Custom Events: `generate_meal`, `regenerate_meal`, `save_grocery_list`, `submit_nps`
- Firebase Analytics for session data, page views, active time
- Firestore for storing NPS, survey and meal generation data

---

## F. API Documentation

### API Endpoints
- **Gemini/OpenAI API**: Prompt-based recipe generation
- **Edamam Meal Planner API**: `/search` with parameters: `diet`, `health`, `calories`, etc.

### Request and Response Formats
- Edamam accepts JSON payloads
- Gemini API uses structured prompt and returns recipe text

### Authentication
- API Keys stored securely in environment variables in FlutterFlow
- Firebase Authentication for user sessions and data access

---

## G. Backend Services

### Authentication
- Firebase Email/Password login
- Google OAuth login (FlutterFlow integration)

### Cloud Functions *(future)*
- Planned for AI cache, scheduled notifications, etc.

### Database Security
- Firestore Rules:
  - Users can only read/write their own data
  - NPS and survey fields restricted to authenticated users

### Metrics/Analytics
- Firebase Analytics custom events
- FF automatic metrics (page views, button clicks, screen time)

### Remote Configuration
- *(Planned)* for toggling NPS prompt, survey questions, and feature flags

---

