\<div align="center">

# 🎓 JIT's Faculty Live Locator

### A Real-Time Indoor Faculty Tracking & Campus Navigation System

**Find Your Faculty. Save Your Time. Navigate Smarter.**

\<p>
&#x20; \<img src="[https://img.shields.io/badge/Project-Academic-blue?style=for-the-badge](https://img.shields.io/badge/Project-Academic-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Stack-MERN-green?style=for-the-badge](https://img.shields.io/badge/Stack-MERN-green?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Mapping-Leaflet.js-brightgreen?style=for-the-badge](https://img.shields.io/badge/Mapping-Leaflet.js-brightgreen?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/IoT-RFID-orange?style=for-the-badge](https://img.shields.io/badge/IoT-RFID-orange?style=for-the-badge)" />
\</p>

📍 Jhulelal Institute of Technology, Nagpur
📅 August 2024 – May 2025

\</div>

---

## 📌 Table of Contents

- [🌟 About the Project](#-about-the-project)
- [❗ Problem Statement](#-problem-statement)
- [💡 Our Solution](#-our-solution)
- [✨ Key Features](#-key-features)
- [⚙️ How It Works](#️-how-it-works)
- [🏗️ System Architecture](#️-system-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [🚀 Project Workflow](#-project-workflow)
- [🧩 Challenges & Solutions](#-challenges--solutions)
- [🔐 Privacy & Security](#-privacy--security)
- [📸 Project Screenshots](#-project-screenshots)
- [💻 Installation & Setup](#-installation--setup)
- [👨‍💻 Development Team](#-development-team)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 🌟 About the Project

**JIT's Faculty Live Locator** is a real-time indoor positioning and faculty tracking web application developed to help students locate faculty members across the college campus.

Students often waste valuable time searching for professors who may be attending lectures, visiting different departments, or working on another floor.

Our solution provides an interactive 2D campus map that displays faculty locations in real time.

We integrated **RFID technology, the MERN stack, Leaflet.js, and QGIS** to create an efficient indoor tracking solution.

The main objective is simple:

> Make faculty accessibility easier, reduce students' waiting time, and improve communication within the campus.

---

## ❗ Problem Statement

Finding faculty members across a large college campus can be challenging.

Traditional methods such as phone calls, messages, and physically visiting faculty cabins are time-consuming and unreliable.

### Major Problems

- 🔍 Difficulty locating faculty members.
- ⏳ Students waste time searching across multiple floors.
- 📞 Phone calls and messages are not always effective.
- 🏢 No centralized system for faculty location tracking.
- 🗺️ No existing digital campus map for indoor navigation.
- 📍 GPS technology is unreliable for indoor positioning.

---

## 💡 Our Solution

We developed a web-based indoor tracking system that combines RFID-based floor detection with a real-time interactive campus map.

### What makes our solution different?

- RFID-based faculty identification and floor detection.
- Real-time backend synchronization.
- Custom campus map created using QGIS.
- Interactive indoor navigation using Leaflet.js.
- Faculty search by name and department.
- Location alerts and student-only access.

Instead of manually searching for faculty members, students can simply open the application and check their latest available location.

---

## ✨ Key Features

| Feature                    | Description                                                         |
| -------------------------- | ------------------------------------------------------------------- |
| 📍 Live Faculty Tracking   | Displays faculty locations based on RFID detection.                 |
| 🏢 Floor-Level Detection   | Identifies the floor where faculty members are located.             |
| 🔍 Smart Search            | Search faculty by name or department.                               |
| 🗺️ Interactive Campus Map | Custom 2D building map developed using QGIS and Leaflet.js.         |
| ⚡ Real-Time Updates        | Automatically synchronizes location updates without manual refresh. |
| 🔔 Location Alerts         | Provides location-related notifications.                            |
| 🔐 Privacy Protection      | Active-hours-only tracking and student-restricted access.           |

---

## ⚙️ How It Works

The application follows a simple process:

**Step 1:** Faculty members carry RFID tags.

**Step 2:** RFID readers detect the faculty member's tag.

**Step 3:** The system identifies the corresponding floor.

**Step 4:** Location information is transmitted to the backend.

**Step 5:** MongoDB stores the updated location information.

**Step 6:** The React frontend receives updated information and displays the location on the interactive campus map.

### 🔄 Real-Time Tracking Process

```mermaid
flowchart TD
    A["👨‍🏫 Faculty Member"] --> B["RFID Tag"]
    B --> C["RFID Reader"]
    C --> D["Floor Detection"]
    D --> E["Node.js / Express Backend"]
    E --> F[("MongoDB Database")]
    F --> G["React.js Frontend"]
    G --> H["Leaflet.js Interactive Map"]
    H --> I["👨‍🎓 Student Views Location"]
```

---

## 🏗️ System Architecture

Our project follows a full-stack MERN architecture integrated with RFID hardware.

```mermaid
flowchart TB
    subgraph Hardware
        A["RFID Tags"]
        B["RFID Readers"]
    end

    subgraph Backend
        C["Node.js"]
        D["Express.js API"]
    end

    subgraph Database
        E[("MongoDB")]
    end

    subgraph Frontend
        F["React.js"]
        G["Leaflet.js"]
        H["Custom QGIS Campus Map"]
    end

    A --> B
    B --> C
    C --> D
    D <--> E
    E --> F
    F --> G
    H --> G
```

---

## 🛠️ Technology Stack

### Frontend Development

| Technology | Purpose                                |
| ---------- | -------------------------------------- |
| React.js   | Dynamic and interactive user interface |
| HTML5      | Webpage structure                      |
| CSS3       | Styling and responsive design          |
| JavaScript | Frontend functionality                 |
| Leaflet.js | Interactive campus mapping             |

### Backend Development

| Technology | Purpose                        |
| ---------- | ------------------------------ |
| Node.js    | Server-side runtime            |
| Express.js | Backend API development        |
| REST APIs  | Frontend-backend communication |

### Database

| Technology | Purpose                                  |
| ---------- | ---------------------------------------- |
| MongoDB    | Storing faculty and location information |

### Hardware & Mapping

| Technology   | Purpose                     |
| ------------ | --------------------------- |
| RFID Tags    | Faculty identification      |
| RFID Readers | Floor-level detection       |
| QGIS         | Creating custom campus maps |
| Leaflet.js   | Displaying interactive maps |

---

## 🚀 Project Workflow

```mermaid
flowchart TD
    A["Project Initialization"] --> B["Requirement Analysis"]
    B --> C["Campus Mapping Using QGIS"]
    C --> D["RFID Hardware Integration"]
    D --> E["Backend Development"]
    E --> F["MongoDB Integration"]
    F --> G["Frontend Development"]
    G --> H["Leaflet Map Integration"]
    H --> I["Real-Time Data Synchronization"]
    I --> J["Testing and Validation"]
    J --> K["Final Implementation"]
```

---

## 🧩 Challenges & Solutions

One of the biggest challenges was implementing indoor positioning.

### 1. Indoor GPS Limitations

**Challenge:** Traditional GPS technology does not provide reliable positioning inside college buildings.

**Solution:** We implemented RFID-based floor detection to identify the floor where faculty members were present.

### 2. Unavailable Digital Campus Map

**Challenge:** Our college building was not available on Google Maps for indoor navigation.

**Solution:** We created a custom 2D campus map using QGIS and integrated it with Leaflet.js.

### 3. Real-Time Location Synchronization

**Challenge:** Displaying updated faculty locations without requiring students to refresh the application manually.

**Solution:** We integrated backend synchronization with the frontend to display updated location information.

### 4. Hardware and Software Integration

**Challenge:** Connecting RFID hardware with the MERN-based web application.

**Solution:** We developed a backend communication workflow to process RFID-based location information and update the database.

---

## 🔐 Privacy & Security

Privacy was an important consideration during development.

Our application was designed around the following principles:

- Faculty tracking restricted to active working hours.
- Student-only access to the application.
- Location visibility limited to the intended campus use case.
- Centralized faculty information management.

---

## 📸 Project Screenshots

Add your actual project screenshots inside a `screenshots` folder in your repository.

### 1. Application Dashboard

```md
![Dashboard](screenshots/dashboard.png)
```

### 2. Interactive Campus Map

```md
![Campus Map](screenshots/campus-map.png)
```

### 3. Faculty Search Interface

```md
![Faculty Search](screenshots/faculty-search.png)
```

### 4. Faculty Location Tracking

```md
![Live Tracking](screenshots/live-tracking.png)
```

---

## 💻 Installation & Setup

\<details>
\<summary>\<b>📂 Step 1: Clone the Repository\</b>\</summary>

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd JIT-s-FACULTY-LIVE-LOCATOR
```

\</details>

\<details>
\<summary>\<b>📦 Step 2: Install Dependencies\</b>\</summary>

Install the dependencies for the frontend and backend according to their respective package.json files.

```bash
npm install
```

\</details>

\<details>
\<summary>\<b>🗄️ Step 3: Configure MongoDB\</b>\</summary>

Set up your MongoDB connection string in the backend environment configuration.

Example `.env`:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

\</details>

\<details> \<summary>\<b>▶️ Step 4: Run the Application\</b>\</summary>

Start the backend and frontend using the scripts configured in their respective package.json files.

```bash
npm start
```

\</details>

**Note:** Update these instructions according to your actual repository structure, environment variables, and available npm scripts.

---

## 👨‍💻 Development Team

Developed by the Computer Science & Engineering Department at Jhulelal Institute of Technology, Nagpur.

| Team Member        | Contribution                       |
| ------------------ | ---------------------------------- |
| Aditya Dokrimare   | Project Development                |
| Kusum Dhanrajani   | Project Development                |
| Sahil Kevlani      | Project Development                |
| Ujwal Bhorkar      | Project Development                |
| Utkarsh Khobragade | Project Development & Coordination |
| Vanshika Kamatkar  | Project Development                |

---

## 🙏 Acknowledgements

We sincerely thank our project guide **Dr. Sohel Bhura**, HOD **Dr. Uma Patel (Thakur)**, and **Prof. Priyanka Dudhe** for their continuous guidance, support, and encouragement throughout the project.

Their valuable suggestions helped us successfully develop and implement this project.

---

## 🎯 Project Impact

Our project demonstrates how IoT hardware and full-stack web development can work together to solve real-world campus management problems.

**Key Takeaways:**

- Practical implementation of IoT-based systems.
- Integration of hardware with web applications.
- Real-time database synchronization.
- Interactive mapping and indoor navigation.
- Collaborative full-stack application development.

---

\<div align="center">

### 💙 Built with Innovation, Teamwork & Technology

**JIT's Faculty Live Locator | 2024–2025**

⭐ If you find this project interesting, consider giving this repository a star!

\</div>
