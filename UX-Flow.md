# User Experience (UX) Flow

[← Return to Home](Home)

## Purpose

This section describes how users navigate Envision and interact with its main features.

The goal is to provide a simple and intuitive experience for trainees and trainers.

## Primary User Roles

### Trainee

A trainee uses Envision to:

- Create and manage a profile.
- Connect with a trainer.
- View assigned workouts.
- Log completed exercises.
- Track nutrition.
- Monitor fitness progress.

### Trainer

A trainer uses Envision to:

- Manage connected trainees.
- Create and update workout plans.
- Monitor client activity.
- Review workout progress.

## Application Screens

| Screen | Purpose |
|---|---|
| Welcome / Login | Authenticate users |
| Signup | Create an account |
| Profile Setup | Collect required user information |
| Trainer Code | Connect trainees to their trainer |
| Home | Display today's workout and nutrition progress |
| Workouts | View assigned workout plans |
| Workout Details | View exercises, sets, and repetitions |
| Workout Logging | Record completed exercises |
| Nutrition | Track meals and macronutrients |
| Profile | Manage account settings |
| Trainer Dashboard | Monitor assigned clients |

## Application Screen Flow

```mermaid
flowchart TD
    A[Launch Envision] --> B{Authenticated?}

    B -->|No| C[Login / Signup]
    B -->|Yes| D{Profile Complete?}

    C --> D

    D -->|No| E[Profile Setup]
    D -->|Yes| G[Home Dashboard]

    E --> F[Trainer Code]
    F --> G

    G --> H[Today's Workout]
    G --> I[Nutrition]
    G --> J[Profile]

    H --> K[Workout Details]
    K --> L[Log Workout]

    I --> M[Log Meal]

    J --> N[Trainer Connection]

    G --> O{Trainer Account?}
    O -->|Yes| P[Trainer Dashboard]
    P --> Q[Client List]
    Q --> R[Client Progress]
```

> **A/B testing note:** The trainer-code may or may not be required pending on experiment variation.

## Wireframes


### Login Screen

![Login Screen](https://raw.githubusercontent.com/OWNER/REPO/main/docs/images/wireframes/login.png)

### Profile Setup

![Profile Setup](https://raw.githubusercontent.com/OWNER/REPO/main/docs/images/wireframes/profile-setup.png)

### Home Dashboard

![Home Dashboard](https://raw.githubusercontent.com/OWNER/REPO/main/docs/images/wireframes/home.png)

### Workout Screen

![Workout Screen](https://raw.githubusercontent.com/OWNER/REPO/main/docs/images/wireframes/workouts.png)

### Nutrition Screen

![Nutrition Screen](https://raw.githubusercontent.com/OWNER/REPO/main/docs/images/wireframes/nutrition.png)

### Trainer Dashboard

![Trainer Dashboard](https://raw.githubusercontent.com/OWNER/REPO/main/docs/images/wireframes/trainer-dashboard.png)

## UX Design Principles

1. **Simplicity:** Users should quickly understand how to navigate the application.
2. **Accessibility:** Important features should be easy to locate.
3. **Consistency:** Similar interactions should behave consistently.
4. **Efficiency:** Workout logging should require minimal effort.
5. **Feedback:** Users should receive clear confirmation after completing actions.

## Related Documentation

- [Project Overview](Project-Overview)
- [Metrics](Metrics)