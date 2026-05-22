# Baseera (بصيرة) - Smart Campus Portal 🎓🚀

> A comprehensive Full-Stack campus portal solving student communication and resource fragmentation through AI, Azure AD SSO, and centralized campus services.

## 🎯 The Problem We Solved
University campuses often suffer from fragmented communication. Students struggle to find academic resources, track upcoming events, calculate their GPAs effectively, or even recover lost items. Communication is scattered across different unofficial groups, and finding official answers can be tedious.

**Baseera** is not just another web app; it is a **centralized solution** engineered to unify the student experience. By combining social interaction, academic tools, and AI-driven assistance into a single, intuitive portal, Baseera transforms how students interact with their college environment.

## 👑 My Role: Team Lead & Full-Stack Developer
As the **Team Leader** of a 4-person development team, my core responsibilities included:
* **Project Management & Architecture:** Engineered the project's file structure (separating UI, API handlers, and core configurations) and delegated tasks efficiently among team members.
* **UI/UX & Frontend Development:** Designed and implemented a fully responsive, modern interface from scratch using a custom CSS Design System (supporting Dark/Light modes and AR/EN localization).
* **Full-Stack Integration:** Connected the frontend seamlessly with the PHP backend using asynchronous JavaScript (`Fetch API`) to create a smooth, SPA-like (Single Page Application) experience without page reloads.

## ✨ Core Features & Solutions
* **🤖 Smart AI Assistant:** Integrated Google Gemini API to serve as a 24/7 virtual advisor, answering students' academic and general campus queries instantly.
* **🔐 Enterprise-Level Authentication:** Implemented Microsoft Azure AD (OAuth 2.0) restricting access strictly to official university emails (`@tvtc.edu.sa`).
* **🔍 Centralized Lost & Found:** A real-time reporting system bridging the gap between lost and found items on campus, complete with smart notifications.
* **📚 Academic Hub & GPA Tracker:** A dedicated space for students to share study materials securely and track their cumulative GPA dynamically.
* **🗺️ Interactive Campus Map:** Engineered a custom SVG-based interactive map for seamless campus navigation.
* **🎛️ Admin Dashboard:** A robust control panel for administrators to manage users, moderate events, and oversee the lost & found system.

---

## 📸 Application Previews & Screenshots
A visual showcase of the **Baseera** portal interfaces, demonstrating the custom responsive UI/UX design, adaptive layout systems, and core feature views:

### 🔐 Authentication Flow
| Login Interface (Themed Views) | Registration Portal |
|---|---|
| ![Login Screen 1](images/login1.jpg) | ![Register Screen 1](images/register1.png) |
| ![Login Screen 2](images/login2.jpg) | ![Register Screen 2](images/register2.png) |

### 💻 Core Portal & Services
* **Dynamic Student Services Dashboard:**
  ![Services Interface](images/services.png)
  
* **Interactive Application Layouts & Feeds:**
  ![Application View 1](images/interface1.png)
  ![Application View 2](images/interface2.png)
  
* **User Profile Management:**
  ![Profile Management](images/edit_profile.png)

---

## 🛠️ Tech Stack & Architecture
* **Frontend:** HTML5, CSS3 (Custom Variables, Flexbox/Grid, Theming), Vanilla JavaScript (Async/Await, DOM Manipulation).
* **Backend:** PHP 8+ (Vanilla), PDO for secure database interactions.
* **Database:** MySQL (Relational Database Design) + Local JSON mapping.
* **Integrations:** * Microsoft Graph API / Azure AD (SSO).
  * Google Gemini AI API (Chatbot).
* **Architecture Concept:** Modular Monolith with a central `handler.php` acting as a REST-like API to process async frontend requests.

## 📂 Project Architecture & Folder Structure
As the Team Lead, I engineered a clean, scalable folder structure ensuring a strict **Separation of Concerns**. This approach allowed the team to work concurrently without merge conflicts.

```text
Base/
├── 📁 api/             # Dedicated endpoint controllers for isolated logic (e.g., posts_sugg.php)
├── 📁 data/            # Local JSON storage for lightweight, non-relational data handling
├── 📁 db/              # Database schemas and SQL initialization scripts (baseera_db.sql)
├── 📁 icons/           # SVGs and UI iconography
├── 📁 images/          # Static assets and project illustrations
├── 📁 uploads/         # Dynamically generated directory for user-uploaded media
│
├── 📄 config.php       # Centralized configuration (DB credentials, Azure AD keys)
├── 📄 handler.php      # The Core Gateway (REST-like API) utilizing Switch-Cases
├── 📄 index.php        # Main Application UI (Single-Page App approach)
├── 📄 login.php        # Secure Entry Point with Azure AD SSO integration
├── 📄 admin.php        # Dedicated Admin Dashboard
└── 📄 style.css        # Global Design System (CSS Variables, Themes)