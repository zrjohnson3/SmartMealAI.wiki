# Welcome to the SmartMealAI Wiki!

## A. Overview

**Project Name**: SmartMeal AI  
**Purpose**: SmartMeal AI is designed to streamline the process of meal planning and grocery shopping by using AI-powered recommendations tailored to users' dietary preferences, allergies, and health goals.

**Brief Description**:  
SmartMeal AI is a cross-platform application that generates personalized meal plans and grocery lists based on user inputs and preferences. The app uses AI (Gemini API) to craft tailored recipes, integrates with the Edamam API for nutrition information, and allows users to store and manage their preferences, saved meals, and goals via Firebase backend.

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

## B. App Flow Diagram & Architecture

![App Flow Diagram](https://github.com/zrjohnson3/SmartMealAI/blob/main/assets/images/app-flow.jpg)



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
_(Insert wireframes/screenshots of login, dashboard, meal planner, profile)_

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

### Database Diagram
_(Insert database diagram image here)_

### Collections and Documents
- **users**: Stores user profile, preferences, login timestamp.
- **userMeals**: Each document contains meal plans generated for a user.
- **npsFeedback**: NPS responses linked to userID.
- **surveyResponses**: Stores detailed onboarding and food preference data.

### Fields and Data Types
- `users/{uid}`: name (string), email (string), preferences (map), lastLogin (timestamp)
- `userMeals/{mealId}`: title (string), calories (int), items (array), createdAt (timestamp)
- `npsFeedback/{responseId}`: score (int), userId (ref), submittedAt (timestamp)
- `surveyResponses/{surveyId}`: diet (list), allergies (list), calorieTarget (int), goal (string)

### JSON Schema
_(Will follow standard 305Soft JSON conventions, to be detailed in file)_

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

Let me know if you want screenshots, schema images, or markdown formatting improvements included.


