# ServiceDemo

### An Android demo application built with Kotlin.
The app showcases how to register and run a background service that monitors user interactions across the system and displays short pop-up messages (Toast) indicating the type of view the user clicked (e.g., “You clicked on an ImageView”).

### 🚀 Purpose

This project is intended as a learning and demonstration tool for:

Registering and managing a background service.

Listening to user interactions outside the host app.

Identifying UI elements (e.g., ImageView, Button, TextView) being clicked.

Providing real-time feedback using lightweight pop-up notifications.

### 📂 Project Structure

MainActivity – Launch point of the app, provides the UI for starting/stopping the service.

Service implementation – Handles background monitoring logic.

Toast feedback – Displays the type of view clicked in any app.

### 🛠️ Tech Stack

Language: Kotlin

UI: XML layouts (no Jetpack Compose)

Service Type: Background service

Minimum SDK: 35 (Android 15)

Target SDK: 36 (Android 16)

### ⚠️ Disclaimer

This application is a demo project.
It is not intended for production use, as monitoring interactions across apps may involve sensitive permissions and privacy implications.
