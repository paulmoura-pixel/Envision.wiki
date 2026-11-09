## **Proposed Architecture Diagram**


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

## **Frontend Architecture**

Component / Responsibility

Login and Signup / User authentication

Profile Setup / User information and trainer code

Home Dashboard / Daily workout and nutrition summary

Workout Screen / Assigned workouts and exercise details

Workout Logging / Record completed exercises

Nutrition Screen / Meal and calorie tracking

Progress Screen / Fitness statistics

Trainer Dashboard / Client management and monitoring

## **Backend Architecture**

Firebase Authentication: Manages user identity and login sessions. (Implemented)

Cloud Firestore: Stores profiles, trainer connections, workout plans, and tracking information. (Implemented)

Cloud Functions: Can handle backend operations requiring trusted server-side execution. (In Progress)

Firebase Analytics: Records application events for usage analysis. (Implemented)

Firebase Remote Config: Controls configurable application behavior without requiring a new application release. (Implemented)

External APIs: Provide additional information or functionality when required. (In Progress)