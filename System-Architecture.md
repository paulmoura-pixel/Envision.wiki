# System Architecture

[← Return to Home](Home)

## Purpose

This section describes the structure of Envision, including its frontend components, backend services, and the interactions between them.

## Architecture Overview

Envision uses a client-server architecture in which the mobile application communicates with Firebase services to authenticate users, retrieve fitness information, and store workout and nutrition records.

> **Implementation note:** The following diagram represents the proposed architecture. Update it to match the services implemented in your repository.

## Architecture Diagram

```mermaid
flowchart TD
    A[Envision Mobile App]
    A --> B[Flutter / FlutterFlow Frontend]

    B --> C[Firebase Authentication]
    B --> D[Cloud Firestore]
    B --> E[Firebase Analytics]
    B --> F[Firebase Remote Config]

    D --> G[Cloud Functions]
    G --> H[External APIs]

    E --> I[Firebase A/B Testing]

    D --> J[(User Profiles)]
    D --> K[(Workout Plans)]
    D --> L[(Workout Logs)]
    D --> M[(Nutrition Logs)]
    D --> N[(Trainer Connections)]
```

## Frontend Architecture

The frontend is responsible for displaying information, collecting user input, and providing navigation between application screens.

### Major Frontend Components

| Component | Responsibility |
|---|---|
| Login / Signup | User authentication |
| Profile Setup | User information and trainer code |
| Home Dashboard | Daily workout and nutrition summary |
| Workout Screen | Assigned workouts and exercise details |
| Workout Logging | Record completed exercises |
| Nutrition Screen | Meal and calorie tracking |
| Progress Screen | Fitness statistics |
| Trainer Dashboard | Client management and monitoring |

### Frontend Responsibilities

- Display personalized workout plans.
- Allow users to record workout progress.
- Provide nutrition tracking interfaces.
- Display progress information.
- Handle navigation between screens.
- Communicate with Firebase services.
- Provide feedback when errors occur.

## Backend Architecture

The backend manages authentication, data storage, application configuration, and server-side operations.

### Firebase Authentication

Manages user accounts, login sessions, and authentication.

### Cloud Firestore

Stores application data such as:

- User profiles
- Trainer connections
- Workout plans
- Workout logs
- Nutrition logs

### Cloud Functions

Cloud Functions may be used for operations that require trusted server-side execution, such as validating trainer connections or processing data updates.

### Firebase Analytics

Records user interactions to support the team's HEART metrics and A/B testing.

### Firebase Remote Config

Controls configurable application behavior without requiring a new application release.

### External APIs

External APIs may provide additional information, such as nutritional data.

## Data Flow Example

The following diagram illustrates a proposed workout logging process.

```mermaid
sequenceDiagram
    participant User
    participant App as Envision App
    participant Auth as Firebase Auth
    participant DB as Cloud Firestore

    User->>App: Open assigned workout
    App->>Auth: Verify authentication
    Auth-->>App: Authentication state
    App->>DB: Request assigned workout
    DB-->>App: Workout information
    App-->>User: Display workout
    User->>App: Log completed exercise
    App->>DB: Save workout entry
    DB-->>App: Confirm successful write
    App-->>User: Display updated progress
```

## Related Documentation

- [Database Schema](Database-Schema)
- [API Documentation](API-Documentation)
- [Backend Services](Backend-Services)