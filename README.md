<p align="center">
  <img src="assets/banner/banner.png" alt="Habitii, habit tracker for Android" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Local first" src="https://img.shields.io/badge/local--first-100%25%20offline-4cc46a?style=for-the-badge">
</p>

<h1 align="center">Habitii</h1>
<p align="center"><b>Small steps, every day.</b><br>A habit tracker that lives entirely and only on your phone.</p>

<p align="center">
  <img src="assets/hero.png" alt="Habitii screens" width="85%">
</p>

> **About this repository.** This repository is a showcase: screenshots, a tour of the features and a high-level look at how the app is built.

---

## What is Habitii?

Habitii helps you build routines that stick. Check off your day in one tap, then zoom out to see how your consistency grows over weeks, months and a whole year.

It has no account, no backend and no tracking. Everything is stored on the device, so it opens instantly and works anywhere, even without a connection.

## Screenshots

<table align="center"><tr>
<td align="center" width="25%"><img src="assets/screenshots/home.png" width="220" alt="Daily habits"><br><sub><b>Daily habits</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/create.png" width="220" alt="New habit"><br><sub><b>New habit</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/weekly.png" width="220" alt="Weekly insights"><br><sub><b>Weekly insights</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/yearly.png" width="220" alt="Yearly heatmap"><br><sub><b>Yearly heatmap</b></sub></td>
</tr></table>

<table align="center"><tr>
<td align="center" width="25%"><img src="assets/screenshots/reminders.png" width="220" alt="Reminders"><br><sub><b>Reminders</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/categories.png" width="220" alt="Categories"><br><sub><b>Categories</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/accent.png" width="220" alt="Accent colors"><br><sub><b>Accent colors</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/preferences.png" width="220" alt="Preferences"><br><sub><b>Preferences</b></sub></td>
</tr></table>


## Features

| | |
|---|---|
| **Daily check-in** | A weekly calendar and a clean list. Complete a habit with a single tap, or several. |
| **Streaks** | Current and best streak for every habit, so you can see what you are building. |
| **Statistics** | Summary, weekly, monthly and yearly views with completion rate, extra effort and total time spent. |
| **Activity heatmap** | A 12-month heatmap that shows each day you showed up. |
| **Custom habits** | Pick the name, description, icon and color, the days of the week and the estimated time it will take you to complete the habit, so you can see the hours you invest in it. |
| **Reminders** | Local notifications at the time you choose. |
| **Categories** | Organize your habits with custom categories. |
| **Personalization** | Dark, light or system theme, and choose any accent color for the whole interface. |
| **Flexible layout** | List or heatmap view, custom habit order and the first day of the week you prefer. |
| **Trash and archive** | Deleted habits go to the trash first, and finished ones can be archived. |
| **Your data, portable** | Export and import everything as JSON to move between devices. |
| **Onboarding** | A short welcome flow to get set up in seconds. |

## How it works

Habitii follows **Clean Architecture** with three layers. The UI never talks to the database directly: it observes streams of data, and every change flows back up on its own.

<p align="center">
  <img src="assets/diagrams/architecture.svg" alt="Habitii architecture diagram" width="100%">
</p>

- **Presentation.** Jetpack Compose screens with MVVM. Each ViewModel exposes a `StateFlow` that the UI renders.
- **Domain.** Pure Kotlin: the models, the repository contracts and the use cases that hold the business rules, like counting progress or calculating a streak.
- **Data.** Repositories on top of a Room (SQLite) database and Preferences DataStore. Reminders are scheduled with Android's `AlarmManager`.
- **Dependency injection.** Dagger Hilt wires all the layers together.

### What happens when you check a habit

<p align="center">
  <img src="assets/diagrams/habit-completion-flow.svg" alt="Flow when completing a habit" width="100%">
</p>

The use case asks the repository to save the progress, and the repository writes it to Room through the DAOs in a single database transaction, so a habit's entry, its time spent and its streak are always saved together. Because the UI is observing the database, the list updates by itself the moment the transaction finishes.

## Tech stack

| Area | Tools |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose with type-safe routes |
| Architecture | Clean Architecture, MVVM |
| Async | Kotlin Coroutines, Flow, StateFlow |
| Dependency injection | Dagger Hilt |
| Storage | Room, Preferences DataStore |
| Notifications | AlarmManager, BroadcastReceivers |

## Design

A dark interface, with one accent color per habit. Custom charts, a color picker and a UX flow that keep every screen light and fast to use.

## Status

Habitii is under active development and everything is subject to change. The MVP will soon be available on the Play Store.

---

<p align="center"><sub>Habitii · Habit tracker for Android · By Tomil Labs</sub></p>
