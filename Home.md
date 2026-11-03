# Project Documentation

## A. Overview

- **Project Name: Envision**
- **Purpose:** Connecting coaches with their clients, and combining many different workout applications into one. 
- **Brief Description:** Users are able to select if they are a coach or client. Coaches are able to create workouts and workout schedules for their clients. Clients are able to log their workout and view their progress. 
- **Main Features:** 
*Clients*
-Create account and get connected with your coach fast
-view your progress
-Connect with your coach with ease
*Coaches*
-Create account and get connected with your students fast. 
-View your students progress 
-Create custom workouts to send to your students 

- **Technologies Used:** Dart, FlutterFlow, Firestore, Firebase

***CONTINUE FROM HERE***


## B. Architecture

- **Architecture Diagram:** Visual representation of the system architecture, showing the interaction between different components.
- **Frontend Architecture:** Overview of the frontend structure, major components, and libraries used.
- **Backend Architecture:** Overview of the backend structure, including the server, database, and third-party services.



## C. UX Flow

**Purpose:** Describe the user experience flow, including navigation and interactions within the app.
<img width="1203" height="945" alt="Screenshot 2026-11-03 084212" src="https://github.com/user-attachments/assets/411623d9-e8d1-4cd9-803a-2cfdb3892fd3" />

- **Wireframes:** Visual sketches of each app screen.
- **App Screen Flow:** Flowchart showing the sequence of user interactions and transitions between screens.

## D. Database Schema

**Purpose:** Detail the structure of the Firestore database used in the app.

- **Database Diagram:** Visual representation of the collections and documents.
- **Collections and Documents:** Description of each collection and the structure of its documents.
- **Fields and Data Types:** Details of the fields within each document, including data types and relationships between collections.
- **JSON Schema:** JSON Schema documentation following the 305Soft standard.

## E. Metrics

- **Metrics Description:** Documentation of metrics using the HEART framework.
- **Metrics Collection:** Documentation of how metrics are collected and stored (formerly `METRICS.md`).

## F. API Documentation

**Purpose:** Document the Web APIs and custom Cloud Functions used by the app, including endpoints, request methods, and data formats.

- **API Endpoints:** List of API endpoints with descriptions of their purpose.
- **Request and Response Formats:** Details of expected request and response formats, including headers, parameters, and body content. If JSON is used, provide the corresponding JSON Schema.
- **Authentication:** Description of authentication mechanisms used (e.g., API keys and how they are managed).

## G. Backend Services

**Purpose:** Detail the configuration and usage of various services integrated into the app.

- **Authentication:** Configuration and usage of authentication, including the authentication methods used (e.g., email/password, Google, Facebook), custom rules, and integrations.
- **Cloud Functions:** Overview of Cloud Functions used, their triggers, code, code documentation, and deployment.
- **Database Security:** Describe database security rules and explain how and where they are configured.
- **Metrics/Analytics:** Describe how metrics are collected, referring to specific backend services (e.g., Firebase Analytics).
- **A/B Testing:** Describe any A/B tests configured, including what is being tested and the metrics used to evaluate results.
- **Remote Configuration:** If Firebase Remote Config is used, describe the configurations controlled by it and the circumstances in which a component would be updated.
- **Other Services:** List and describe any additional services used (e.g., Firebase Cloud Messaging).