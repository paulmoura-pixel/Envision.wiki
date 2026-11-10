# E. Metrics

[← Return to Home](Home)

## Purpose

This section describes how Envision measures user experience, application engagement, adoption, retention, and task success.

Our team uses the HEART framework to evaluate the application's performance.

## HEART Framework

| Category | Goal | Signals | Metrics |
|---|---|---|---|
| Happiness | Trainees feel happy, motivated, and supported by trainers. | Positive feedback and recommendations. | Net Promoter Score (NPS) |
| Engagement | Trainees regularly interact with Envision. | Workout logging, trainer communication, and workout views. | Daily Active Users (DAU) |
| Adoption | New trainees and trainers successfully begin using Envision. | Account creation, onboarding completion, and trainer connections. | New Accounts Created |
| Retention | Trainees continue using Envision over time. | Weekly returns and consistent workout logging. | Average Logins per Week |
| Task Success | Trainees complete important workout-related tasks efficiently. | Successful workout logging and finding assigned plans. | Workouts Logged |

## Metrics Collection

Firebase Analytics is the proposed primary service for recording application events.

> **Implementation note:** Confirm that each event listed below is implemented before describing it as actively collected.

### Analytics Events

| Event | Trigger | HEART Category |
|---|---|---|
| `sign_up` | User successfully creates an account | Adoption |
| `login` | User successfully logs in | Retention |
| `profile_setup_start` | User begins profile setup | Task Success |
| `profile_setup_complete` | User completes profile setup | Task Success |
| `trainer_code_entered` | User successfully enters a trainer code | Adoption |
| `trainer_code_skipped` | User skips trainer code entry | Task Success |
| `home_screen_view` | User opens the home dashboard | Engagement |
| `workout_opened` | User opens an assigned workout | Engagement |
| `workout_logged` | User successfully logs a workout | Task Success |

## Metric Definitions

### Daily Active Users (DAU)

Number of unique users who interact with Envision during a single day.

### New Accounts Created

Number of users who successfully create an Envision account during a selected period.

### Average Logins per Week

Average number of successful login events per user during a seven-day period.

### Workouts Logged

Total number of successfully saved workout logs.

### Profile Completion Rate

Percentage of users who complete profile setup after starting it.

**Formula:**

```text
Profile Completion Rate =
(Users Completing Profile / Users Starting Profile Setup) × 100
```

### Trainer Code Entry Rate

Percentage of users who successfully enter a trainer code.

### Workout Plan Access Rate

Percentage of users who successfully open their assigned workout after accessing the home screen.

**Formula:**

```text
Workout Plan Access Rate =
(Users Opening Assigned Workout / Eligible Users Viewing Home) × 100
```

### Day-7 Retention

Percentage of new users who return to Envision seven days after signup.

## A/B Testing Metrics

### Daily Workout Access Test

**Primary Metric:** Workout Plan Access Rate

**Supporting Metrics:**
- Time to Access Workout
- Workouts Logged
- DAU
- Average Logins per Week

### Trainer Code Onboarding Test

**Primary Metric:** Profile Completion Rate

**Supporting Metrics:**
- Time to Complete Profile
- Trainer Code Entry Rate
- Workout Plan Views
- DAU
- Day-7 Retention

## Data Privacy

Analytics should not collect:

- User passwords.
- Trainer connection codes.
- Sensitive authentication credentials.
- Personal health information that is unnecessary for product analytics.

## Related Documentation

- [Backend Services](Backend-Services)
- [Project Overview](Project-Overview)