# F. API Documentation

[← Return to Home](Home)

## Purpose

This section documents the APIs and Cloud Functions used by Envision, including their purpose, authentication, request formats, response formats, and error handling.

## API Overview

Envision uses Firebase services to support authentication, database access, and backend operations.

Additional APIs may be integrated to provide nutritional information or other application features.

> **Implementation note:** The Cloud Functions below are proposed examples. Replace them with the actual APIs and functions implemented by your team.

## API Endpoint Summary

| API / Function | Method | Purpose | Status |
|---|---|---|---|
| `validateTrainerCode` | Firebase Callable | Validate trainer connection codes | Proposed |
| `assignWorkoutPlan` | Firebase Callable | Assign a workout plan to a trainee | Proposed |
| `getClientProgress` | Firebase Callable | Retrieve authorized client progress | Proposed |

## API 1: Validate Trainer Code

### Function Name

`validateTrainerCode`

### Purpose

Validates a trainer code and identifies the associated trainer.

### Authentication

Firebase Authentication required.

### Request Format

```json
{
  "trainerCode": "ABC123"
}
```

### Successful Response

```json
{
  "valid": true,
  "trainerId": "trainer_001",
  "trainerName": "Example Trainer"
}
```

### Error Handling

| Error | Description |
|---|---|
| `unauthenticated` | User is not logged in |
| `invalid-argument` | Trainer code format is invalid |
| `not-found` | Trainer code does not exist |
| `unavailable` | Service is temporarily unavailable |

## API 2: Assign Workout Plan

### Function Name

`assignWorkoutPlan`

### Purpose

Allows an authorized trainer to assign a workout plan to a trainee.

### Authentication

Firebase Authentication required.

The user must be authorized to manage the selected trainee.

### Request Format

```json
{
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

### Successful Response

```json
{
  "success": true,
  "planId": "plan_001"
}
```

### Error Handling

| Error | Description |
|---|---|
| `unauthenticated` | User is not logged in |
| `permission-denied` | User cannot manage the selected trainee |
| `invalid-argument` | Workout information is invalid |
| `unavailable` | Service is temporarily unavailable |

## API 3: Get Client Progress

### Function Name

`getClientProgress`

### Purpose

Retrieves workout progress for a trainee associated with an authorized trainer.

### Authentication

Firebase Authentication required.

### Request Format

```json
{
  "userId": "user_001"
}
```

### Successful Response

```json
{
  "userId": "user_001",
  "workoutsCompleted": 12,
  "lastWorkout": "2026-11-08"
}
```

### Error Handling

| Error | Description |
|---|---|
| `unauthenticated` | User is not logged in |
| `permission-denied` | User cannot access this trainee |
| `not-found` | Trainee does not exist |

## API Authentication

Firebase Authentication is used to identify users.

Protected backend operations must verify the authenticated user's identity and permissions.

API keys and other secrets must not be stored directly in publicly accessible source code.

## Request and Response Formats

Firebase callable functions use Firebase's callable protocol rather than ordinary REST endpoint conventions.

The team should document the actual callable function names, request payloads, response structures, and error codes.

If HTTP endpoints are implemented, document:

- Endpoint URL
- HTTP method
- Headers
- Query parameters
- Request body
- Response body
- HTTP status codes

## JSON Schema

The team should include JSON schemas for implemented request and response payloads.

**TODO:** Add schemas for the actual APIs using the format required by CSC-305.

## Related Documentation

- [System Architecture](System-Architecture)
- [Backend Services](Backend-Services)