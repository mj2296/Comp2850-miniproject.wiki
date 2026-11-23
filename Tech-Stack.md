# Tech Stack

This project is a locally hosted web application built with a **Kotlin** backend, **Tailwind CSS** for styling, and **CSV files** for lightweight local data storage.

## Architecture Overview

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Language & Runtime** | [Kotlin](https://kotlinlang.org) (JVM 17+) | Core application logic, type-safe routing, and data processing. |
| **Web Framework & Server** | [Ktor](https://ktor.io) (with embedded Netty/CIO) | Handles HTTP routing and runs the local server at `127.0.0.1:8080`. |
| **HTML Templating** | [Ktor HTML DSL](https://ktor.iodocs/server-html-dsl.html) | Generates type-safe HTML pages directly in Kotlin without separate template files. |
| **Frontend & Styling** | HTML5 & [Tailwind CSS](https://tailwindcss.com) | Provides responsive, utility-first UI styling via CDN with zero build tooling required. |
| **Data Storage** | Local CSV Files (`kotlin-csv`) | Stores structured records locally on disk with no database installation required. |
| **Build Tool** | [Gradle](https://gradle.org) (Kotlin DSL) | Manages project dependencies and runs the application locally. |

---
