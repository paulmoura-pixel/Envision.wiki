# D. Database Schema

[← Return to Home](Home)

## Purpose

This section documents the structure of the Cloud Firestore database used by Envision.

It describes collections, documents, fields, data types, and relationships between stored information.

> **Implementation note:** The following schema is a proposed example. Replace it with your actual Firestore structure before submission.

## Database Diagram

```mermaid
erDiagram
    USERS ||--o{ WORKOUT_LOGS : creates
    USERS ||--o{ NUTRITION_LOGS : creates
    TRAINERS ||--o{ USERS : coaches
    TRAINERS ||--o{ WORKOUT_PLANS : creates
    USERS ||--o{ WORKOUT_PLANS : receives

    USERS {
        string userId
        string name
        string email
        string role
        string trainerId
    }

    TRAINERS {
        string trainerId
        string name
        string trainerCode
    }

    WORKOUT_PLANS {
        string planId
        string trainerId
        string userId
        string workoutName
    }

    WORKOUT_LOGS {
        string logId
        string userId
        string planId
        timestamp completedAt
    }

    NUTRITION_LOGS {
        string logId
        string userId
        number calories
        timestamp loggedAt
    }
```

## Firestore Collections

| Collection | Purpose |
|---|---|
| `users` | Stores user profile information |
| `trainers` | Stores trainer information |
| `workoutPlans` | Stores assigned workout plans |
| `workoutLogs` | Stores completed workout activity |
| `nutritionLogs` | Stores meal and nutrition entries |

## Collection: users

### Description

Stores user profiles and information required for authentication and trainer connections.

### Example Document

```json
{
  "name": "Example User",
  "email": "user@example.com",
  "role": "trainee",
  "trainerId": "trainer_001",
  "profileComplete": true,
  "createdAt": "2026-11-09T12:00:00Z"
}
```

### Fields and Data Types

| Field | Type | Description |
|---|---|---|
| `name` | String | User's display name |
| `email` | String | User's email address |
| `role` | String | Trainee or trainer |
| `trainerId` | String / Null | Associated trainer |
| `profileComplete` | Boolean | Whether onboarding is complete |
| `createdAt` | Timestamp | Account creation time |

## Collection: trainers

### Description

Stores trainer profile information and trainer connection codes.

### Example Document

```json
{
  "name": "Example Trainer",
  "trainerCode": "ABC123",
  "active": true
}
```

### Fields and Data Types

| Field | Type | Description |
|---|---|---|
| `name` | String | Trainer's display name |
| `trainerCode` | String | Code used for trainer connections |
| `active` | Boolean | Whether trainer account is active |

## Collection: workoutPlans

### Description

Stores workout plans assigned to trainees.

### Example Document

```json
{
  "trainerId": "trainer_001",
  "userId": "user_001",
  "workoutName": "Upper Body",
  "exercises": [
    {
      "name": "Bench Press",
      "sets": 3,
      "repetitions": 10
    }
  ]
}
```

### Fields and Data Types

| Field | Type | Description |
|---|---|---|
| `trainerId` | String | Trainer who created the plan |
| `userId` | String | Trainee assigned to the plan |
| `workoutName` | String | Workout title |
| `exercises` | Array of Maps | Exercises and instructions |

## Collection: workoutLogs

### Description

Stores completed workout information.

### Example Document

```json
{
  "userId": "user_001",
  "planId": "plan_001",
  "exerciseName": "Bench Press",
  "weight": 135,
  "repetitions": 10,
  "setsCompleted": 3
}
```

### Fields and Data Types

| Field | Type | Description |
|---|---|---|
| `userId` | String | User who completed the workout |
| `planId` | String | Associated workout plan |
| `exerciseName` | String | Exercise performed |
| `weight` | Number | Weight used |
| `repetitions` | Number | Repetitions completed |
| `setsCompleted` | Number | Completed sets |

## Collection: nutritionLogs

### Description

Stores daily food and nutrition information.

### Example Document

```json
{
  "userId": "user_001",
  "foodName": "Chicken Breast",
  "calories": 165,
  "protein": 31,
  "carbohydrates": 0,
  "fat": 3.6
}
```

### Fields and Data Types

| Field | Type | Description |
|---|---|---|
| `userId` | String | User who logged the food |
| `foodName` | String | Name of the food |
| `calories` | Number | Calories consumed |
| `protein` | Number | Protein in grams |
| `carbohydrates` | Number | Carbohydrates in grams |
| `fat` | Number | Fat in grams |

## Collection Relationships

- A trainer may manage multiple trainees.
- A trainee may have a trainer connection.
- A trainer may create multiple workout plans.
- A trainee may receive multiple workout plans.
- A trainee may create multiple workout logs.
- A trainee may create multiple nutrition logs.

## JSON Schema

The course requires documentation using the **305Soft standard JSON schema**.

The team should include the schema corresponding to the implemented database collections.

The schema should define:

- Required fields.
- Optional fields.
- Data types.
- Valid values.
- Relationships.
- Validation constraints.

**TODO:** Insert the 305Soft JSON schema using the course's required format.

## Related Documentation

- [System Architecture](System-Architecture)
- [Backend Services](Backend-Services)