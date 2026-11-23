# Tech Stack

This project runs locally in a web browser using a Kotlin-first architecture. Even though the app is only accessed on your local machine (`localhost`), Ktor includes a built-in embedded server that connects the browser UI directly to your Kotlin code and local CSV data files.

## Architecture Overview

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Language & Runtime** | [Kotlin](https://kotlinlang.org) (JVM 17+) | Core application logic, type-safe routing, and data handling. |
| **Web Framework & Server** | [Ktor](https://ktor.io) (with embedded Netty/CIO) | Handles HTTP routing and runs the local server at `127.0.0.1:8080` with no external runner needed. |
| **HTML Templating** | [Ktor HTML DSL](https://ktor.iodocs/server-html-dsl.html) | Builds type-safe HTML pages directly in Kotlin without separate template engines. |
| **Frontend & Styling** | HTML5 & [Tailwind CSS](https://tailwindcss.com) | Utility-first UI styling via CDN with zero Node.js or build tooling required. |
| **Data Storage** | Local CSV Files (`kotlin-csv`) | Stores structured records locally on disk with zero database setup. |
| **Build Tool** | [Gradle](https://gradle.org) (Kotlin DSL) | Manages dependencies and runs the application locally. |