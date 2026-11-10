# G. Backend Services

[← Return to Home](Home)

## Purpose

This section describes the backend services used by Envision, including authentication, database security, Cloud Functions, analytics, A/B testing, and remote configuration.

## 1. Firebase Authentication

Firebase Authentication manages user identity and login sessions.

### Authentication Features

- Account creation.
- User login.
- User logout.
- Password recovery.
- Authentication error handling.

### Authentication Methods

**Proposed:** Email and password authentication.

Additional authentication methods should only be documented if implemented.

### Authentication Flow

```mermaid
flowchart TD
    A[User Opens Envision] --> B{Logged In?}
    B -->|No| C[Login / Signup]
    C --> D[Firebase Authentication]
    D --> E{Successful?}
    E -->|No| F[Display Error]
    E -->|Yes| G[Load User Profile]
    B -->|Yes| G
    G --> H[Home Dashboard]
```

## 2. Cloud Functions

Cloud Functions may be used for backend operations that require trusted server-side execution.

### Proposed Functions

| Function | Trigger | Purpose |
|---|---|---|
| `validateTrainerCode` | Callable | Validate trainer connection codes |
| `assignWorkoutPlan` | Callable | Assign workout plans |
| `getClientProgress` | Callable | Retrieve authorized client progress |

### Function Documentation

Each implemented function should include:

- Function name.
- Purpose.
- Trigger type.
- Input parameters.
- Output.
- Error handling.
- Source code location.
- Deployment instructions.

### Deployment

If Cloud Functions are used, document the deployment commands and Firebase project configuration used by the team.

**TODO:** Add the actual deployment procedure.

## 3. Database Security

Cloud Firestore Security Rules control which users can read and modify database information.

### Security Requirements

- Users should only access their own private profile information.
- Trainees should only access assigned workout plans.
- Trainers should only access authorized client information.
- Users should not modify another user's workout logs.
- Administrative operations should require appropriate permissions.

### Security Rules Location

Firestore rules can be managed in:

**Firebase Console → Firestore Database → Rules**

Or through a `firestore.rules` file in the repository.

### Actual Security Rules

**TODO:** Insert the implemented Firestore Security Rules and explain how each rule protects application data.

## 4. Firebase Analytics

Firebase Analytics records application events used to evaluate Envision's HEART metrics.

### Proposed Events

| Event | Purpose |
|---|---|
| `sign_up` | Track account creation |
| `login` | Track user logins |
| `profile_setup_complete` | Track onboarding completion |
| `trainer_code_entered` | Track trainer connections |
| `workout_opened` | Track workout plan views |
| `workout_logged` | Track workout logging |

### Metrics

The application uses Analytics data to evaluate:

- Daily Active Users.
- New Accounts Created.
- Average Logins per Week.
- Workouts Logged.
- Profile Completion Rate.
- Workout Plan Access Rate.
- Day-7 Retention.

See [Metrics](Metrics) for additional information.

## 5. Firebase A/B Testing

Envision's team has designed A/B tests to evaluate different application experiences.

### A/B Test 1: Daily Workout Access

**Hypothesis:**

Displaying a workout preview directly on the home screen will increase the percentage of users who access their assigned workouts.

**Variation A:**

Workout navigation button.

**Variation B:**

Daily workout preview.

**Primary Metric:**

Workout Plan Access Rate.

### A/B Test 2: Trainer Code Onboarding

**Hypothesis:**

Allowing users to skip trainer code entry during onboarding will increase profile completion without significantly reducing trainer connection rates.

**Variation A:**

Trainer code required.

**Variation B:**

Trainer code optional.

**Primary Metric:**

Profile Completion Rate.

### Experiment Distribution

The proposed distribution is:

- 50% of eligible users assigned to Variation A.
- 50% of eligible users assigned to Variation B.

### Documentation

See the repository's `docs/ABTEST.md` for complete experiment descriptions.

## 6. Firebase Remote Config

Firebase Remote Config allows the team to control selected application behaviors without requiring a new application release.

### Proposed Configuration Parameters

| Parameter | Values | Purpose |
|---|---|---|
| `daily_workout_layout` | `button`, `preview` | Controls workout presentation |
| `trainer_code_required` | `true`, `false` | Controls trainer code requirement |

### Configuration Behavior

The application should use safe default values if remote configuration cannot be retrieved.

Users participating in A/B tests should remain assigned to a consistent variation throughout the experiment.

### Typical Uses

Remote Config may be used to:

- Compare different onboarding experiences.
- Test home-screen layouts.
- Enable or disable selected features.
- Adjust application behavior without publishing a new version.

## 7. Other Backend Services

Document any additional services implemented by the team.

Examples include:

- Firebase Cloud Messaging.
- External nutrition databases.
- Payment processing integrations.
- File storage services.

For each service, explain:

1. Its purpose.
2. How Envision uses it.
3. Its configuration.
4. Authentication or security requirements.
5. Any relevant limitations.

## Related Documentation

- [System Architecture](System-Architecture)
- [Database Schema](Database-Schema)
- [Metrics](Metrics)
- [API Documentation](API-Documentation)