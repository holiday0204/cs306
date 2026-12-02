
# Android Trivia Quiz App

An Android trivia quiz application I developed as part of my Computer Science degree at Swansea University in 2024.

The app allows users to create an account, customise quizzes, answer timed questions and review their previous results. Questions are retrieved from the Open Trivia Database API, while Firebase is used to manage user accounts and quiz history.

## Demo

[![Watch the demo](https://img.youtube.com/vi/ri7kQOLqNU0/0.jpg)](https://youtu.be/ri7kQOLqNU0)

[Watch the full demonstration on YouTube](https://youtu.be/ri7kQOLqNU0)

## Features

- User registration and login
- Email and password validation
- Customisable quiz categories and difficulty levels
- Multiple-choice and true/false questions
- Random quiz generation
- Customisable question timers
- Instant answer feedback and score calculation
- Quiz history and detailed results
- Persistent user preferences

## Technologies Used

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| Android Studio | Development and debugging |
| Firebase Authentication | User registration and login |
| Firebase Firestore | Cloud database and quiz history |
| Retrofit | REST API integration |
| Gson | JSON data conversion |
| SharedPreferences | Local storage of user settings |
| Material Design | User interface components |
| Gradle | Build and dependency management |
| Git | Version control |

## How It Works

Users can register or sign in using their email and password. Once logged in, they can customise their quiz by selecting the number of questions, category, difficulty, question type and timer.

The application retrieves questions from the Open Trivia Database API using Retrofit. Users receive immediate feedback after answering each question, and their final results are stored in Firebase Firestore.

Previous quiz attempts can be accessed through the quiz history screen. User preferences are saved locally using SharedPreferences.

## Getting Started

1. Clone this repository.
2. Open the project in Android Studio.
3. Set up your own Firebase project.
4. Enable Email/Password Authentication and Cloud Firestore.
5. Add your own `google-services.json` file to the `app` directory.
6. Sync the Gradle dependencies.
7. Build and run the application on an Android emulator or physical device.

Firebase configuration and signing credentials should not be shared publicly.

## Project Reflection

This was one of my university projects where I gained practical experience in connecting a mobile application to an external API and cloud database.

I particularly enjoyed working on quiz customisation and storing individual quiz results. The project also helped me understand how different Android activities communicate and how user data can be managed across application sessions.

Areas for future improvement include notification reliability, accessibility and automated testing.

## Academic Background

- University: Swansea University
- Degree: BSc Computer Science
- Module: CSC306
- Year: 2024
- Coursework Grade: 72% (First-Class)

## Author

Cheuk Ki Ng

- [GitHub](https://github.com/holiday0204)
- [LinkedIn](https://www.linkedin.com/in/cheuk-ki-ng/)

Developed for academic and educational purposes.
