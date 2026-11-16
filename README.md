# Arsenii · Backend Developer (Java / Spring Boot)

📍 Murcia, Spain · Open to remote and hybrid internships · ✉️ [github@arseniig.me](mailto:github@arseniig.me)

## About

Computer Engineering student (Computing specialisation) at the **University of Murcia**, with an Erasmus year at **Johannes Kepler University Linz** (Austria, Sep 2025 – Jun 2026). I build **backend systems in Java and Spring Boot**, from layered REST-style applications with JPA to a peer-to-peer file-sharing system with a custom TCP/UDP protocol and concurrent threads. Most recently, I built the risk engine and much of the backend of **AstroMed**, my team's astronaut health monitor for **NASA Space Apps 2026**. I am looking for an **internship** where I can work on real production systems and write my final-year thesis in a professional environment.

## 🛠️ Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino_%2F_ESP32-00878F?style=flat&logo=arduino&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

- **Languages:** Java, Python, SQL, C++, JavaScript, Bash.
- **Backend & Data:** Spring Boot, Spring Data JPA, H2, Jackson, FastAPI, SQLAlchemy, Pydantic, SQLite.
- **Networking & Concurrency:** Sockets, TCP, UDP, WebSocket, multithreading.
- **Testing:** pytest.
- **Hardware integration:** Arduino UNO and ESP32 telemetry over Wi-Fi, JSON data contracts.
- **Tools & DevOps:** Git, GitHub Actions, Maven, CMake, Linux.
- **Methodologies:** OOP, layered architecture, design patterns, data structures and algorithms.
- **AI-assisted development:** Claude Code, Codex and Gemini for coding, debugging and documentation.

## 🚀 Projects

### ⭐ Featured: NASA Space Apps 2026

**[AstroMed](https://github.com/arsenii-g/AntaresAstroMed)** · Python · FastAPI · SQLite · WebSocket · Arduino · ESP32 · [Live demo](https://arsenii-g.github.io/AntaresAstroMed/)

Team Antares' entry for the challenge *Create Health Monitoring Software for Astronauts on Space Missions*: an Arduino and ESP32 sensor station, a backend and a web console that tell the crew what is wrong and what to do next, without waiting for Earth.

- Built the **risk engine** in Python: explainable rules for four body systems, with thresholds based on NASA-STD-3001, AHA/ACC, ADA and NOAA guidance where available, and a reason for every alert.
- Reduced false alarms by confirming levels over several readings and accounting for exercise, and added **7-day linear trends** that warn before a threshold is crossed.
- Built the **FastAPI backend** with a teammate: telemetry ingestion with duplicate-safe retries, SQLite persistence and live updates over WebSocket.
- Defined the **JSON data contracts** between firmware, API, engine and web, and wrote a simulator of two ESP32 devices to test and demo without hardware, covered with pytest.

### More projects

**[Trello Task Manager](https://github.com/arsenii-g/trello-task-manager)** · Java · Spring Boot · JPA · H2 · JavaFX
- Designed a board, list, card and checklist manager with a clean three-layer architecture (UI, business logic, data access).
- Implemented board templates loaded from YAML files, so new boards can be created without touching the code.

**[NanoFiles](https://github.com/arsenii-g/nanofiles)** · Java · Sockets · TCP · UDP · Threads
- Built a peer-to-peer file-sharing system with a UDP directory that locates files and servers.
- Designed a custom TCP protocol that transfers files in blocks between peers, handling several connections concurrently with threads.

**[Expense Manager](https://github.com/arsenii-g/expense-manager)** · Java · JavaFX · Jackson
- Developed an expense tracker with statistics, shared accounts, spending limits and alerts.
- Added JSON persistence and CSV/JSON import.

> 🔧 **In progress:** a personal backend project, to be added here when it is ready.

## 🌍 Languages

Spanish, Russian and Ukrainian (native) · English (C1)

## 📫 Let's connect

I am always happy to talk with engineers and recruiters about backend work, internships and distributed systems.

- ✉️ [github@arseniig.me](mailto:github@arseniig.me)
- 📍 Murcia, Spain
