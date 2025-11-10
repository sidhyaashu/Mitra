# **Mitra: Digital Psychological Intervention System - Documentation**

## 1. Overview

**Mitra** is a comprehensive, multi-service platform designed to provide accessible and culturally-aware mental wellness support for students in higher education institutions. It integrates AI-powered tools, professional counseling, and peer support to create a holistic and confidential ecosystem for mental health care.

The platform is architected as a set of three distinct services that work in concert to deliver a seamless experience across different user roles: Students, Counsellors, Volunteers, and Administrators.

### Key Features by Role

| Role | Key Features |
| :--- | :--- |
| **Student** | **AI-Powered Support:** 24/7 AI chat for initial support, symptom screening (PHQ-9, GAD-7), and generation of personalized wellness reports. <br> **Conversational AI:** Real-time audio/video interaction with a conversational AI for immediate support. <br> **Professional Connection:** Securely book confidential sessions with on-campus counsellors. <br> **Peer Support:** Anonymously join moderated, topic-based chat rooms. <br> **Resource Hub:** Access a library of psychoeducational resources (videos, articles, audio) in multiple languages. <br> **Self-Monitoring:** Track wellness trends through weekly check-ins and review personalized learning pathways. |
| **Counsellor** | **Dashboard:** View key metrics like pending reports and upcoming bookings. <br> **Case Management:** Review and manage student reports assigned by administrators. <br> **Schedule Management:** Set weekly availability and manage incoming booking requests. <br> **Student Roster:** Manage a list of connected students and engage in private, secure messaging. <br> **Performance Analytics:** Track personal metrics like report resolution rates and session completion. |
| **Volunteer** | **Moderation:** Oversee and guide discussions in assigned peer support rooms. <br> **Peer Connection:** View and securely chat with students who have connected with them. <br> **Performance Tracking:** Monitor personal activity metrics, including messages sent and moderated rooms. <br> **Training Hub:** Access training materials to enhance peer support skills. |
| **Administrator** | **System-Wide Oversight:** A comprehensive dashboard with real-time statistics on users, reports, and bookings. <br> **User Management:** Onboard, manage, and monitor all user accounts (Students, Counsellors, Volunteers). <br> **Case Delegation:** Assign student reports to the appropriate counsellors. <br> **Advanced Analytics:** Generate and view in-depth, anonymized analytics snapshots to identify campus-wide mental health trends and measure intervention impact. <br> **Content Management:** Curate and manage the psychoeducational resource library. |

---

## 2. Architectural Design

Mitra employs a microservices-oriented architecture, separating the core application logic from the intensive AI processing. This design ensures scalability, maintainability, and resilience.

### High-Level Architecture

```
+----------------+      +---------------------+      +---------------------+
|   Web Client   |      |    Backend Server   |      |   Agentic Server    |
|   (Next.js)    |<---->|      (Node.js)      |<---->|      (Python)       |
+----------------+      +----------+----------+      +----------+----------+
       ^                           |                           |
       |                           |                           |
       |       +-------------------+-------------------+       |
       |       |                                       |       |
       +-------+----------------> MongoDB <------------+-------+
                               (Database)
```

### Service Breakdown

1.  **`web` (Frontend Application)**
    *   **Purpose:** Provides the complete user interface for all roles. It is a dynamic, responsive, and secure single-page application.
    *   **Technology Stack:**
        *   **Framework:** Next.js 15 (with Turbopack)
        *   **Language:** TypeScript
        *   **UI:** React 19, shadcn/ui, Tailwind CSS, Recharts
        *   **State Management:** Zustand (global auth), Tanstack Query (server state)
        *   **Real-time:** `socket.io-client`

2.  **`server` (Core Backend API)**
    *   **Purpose:** Acts as the central nervous system of the platform. It handles all business logic, user authentication, data persistence, and real-time communication.
    *   **Technology Stack:**
        *   **Framework:** Node.js with Express.js
        *   **Language:** JavaScript (ESM)
        *   **Database:** MongoDB with Mongoose ODM
        *   **Real-time:** Socket.IO
        *   **Validation:** Zod

3.  **`agentic-server` (AI & Analytics Engine)**
    *   **Purpose:** A specialized Python microservice dedicated to executing complex, AI-driven, multi-agent workflows. It offloads computationally expensive tasks from the main backend.
    *   **Technology Stack:**
        *   **Framework:** Python 3.11 with FastAPI
        *   **AI/ML:** LangChain, LangGraph, Google Generative AI (Gemini)
        *   **Data Processing:** Pandas, NumPy

### Key Data Flows

*   **AI Report Generation:**
    1.  `web`: Student submits a conversation history from the AI chatbot.
    2.  `server`: The `/api/ai-reports` endpoint receives the request and proxies it to the Agentic Server.
    3.  `agentic-server`: The `/generate-report` endpoint triggers a LangGraph workflow. Agents analyze sentiment, estimate scores, summarize, and retrieve resources.
    4.  `server`: Receives the structured JSON reports, saves them to MongoDB, and links them to the student.
    5.  `web`: The student is redirected to the newly created report page.

*   **Advanced Analytics Generation:**
    1.  `web`: Admin clicks "Generate New Snapshot" on the Advanced Analytics page.
    2.  `server`: The `/api/admin/analytics/generate` endpoint proxies the request.
    3.  `agentic-server`: The `/generate-analytics` endpoint triggers a long-running LangGraph workflow. Agents fetch all relevant data (reports, user info, check-ins) from MongoDB, process it with Pandas, perform aggregations, and generate insights.
    4.  `agentic-server`: The final agent in the workflow saves the complete `AnalyticsSnapshot` document back into MongoDB.
    5.  `web`: The UI is updated to show the new snapshot is available.

---

## 3. Developer Setup

### Prerequisites

*   **Node.js:** v20.x or later
*   **Python:** v3.11
*   **MongoDB:** v6.0 or later (running locally or on a cloud service)
*   **Git**

### Installation Steps

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/sidhyaashu/Mitra.git
    cd Mitra
    ```

2.  **Setup `server` (Node.js Backend)**
    ```bash
    cd server
    npm install
    npm run setup # Creates necessary upload directories
    cp config.env.example .env
    ```
    *   Edit the `.env` file and provide your `MONGO_URI` and a `JWT_SECRET`.

3.  **Setup `agentic-server` (Python AI Service)**
    ```bash
    cd agentic-server
    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    cp .env.example .env
    ```
    *   Edit the `.env` file and provide API keys for `GOOGLE_API_KEY` and other tools (e.g., `TAVILY_API_KEY`). Ensure `MONGO_URI` is the same as the one used for the Node.js server.

4.  **Setup `web` (Next.js Frontend)**
    ```bash
    cd web
    npm install
    cp env.example .env.local
    ```
    *   The default values in `.env.local` should work for local development (`NEXT_PUBLIC_API_URL=http://localhost:5000/api`).

### Environment Variables

A detailed explanation of all required environment variables across the three services.

**`server/.env`**
| Variable | Description | Example |
| :--- | :--- | :--- |
| `MONGO_URI` | **Required.** Connection string for your MongoDB database. | `mongodb://localhost:27017/manomitra` |
| `JWT_SECRET` | **Required.** A long, random string for signing JWTs. | `your-super-secret-key-that-is-very-long` |
| `JWT_EXPIRE` | Token expiration duration. | `7d` |
| `PORT` | Port for the Node.js server to run on. | `5000` |
| `CLIENT_URL`| URL of the frontend application for CORS. | `http://localhost:3000` |
| `SUPER_ADMIN_...` | Credentials used by the `setup:admin` script. | (see `scripts/createSuperAdmin.js`) |

**`agentic-server/.env`**
| Variable | Description | Example |
| :--- | :--- | :--- |
| `GOOGLE_API_KEY`| **Required.** Your API key for Google Generative AI (Gemini). | `AIzaSy...` |
| `TAVILY_API_KEY`| API key for the Tavily search tool. | `tvly-...` |
| `MONGO_URI` | **Required.** Same MongoDB connection string as the Node.js server. | `mongodb://localhost:27017/manomitra` |
| `BACKEND_API_URL` | Full URL to the Node.js backend API. | `http://localhost:5000/api` |

**`web/.env.local`**
| Variable | Description | Example |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | **Required.** Full URL to the Node.js backend API. | `http://localhost:5000/api` |
| `NEXT_PUBLIC_WS_URL` | **Required.** WebSocket URL for the Node.js server. | `ws://localhost:5000` |
| `NEXT_PUBLIC_GEMINI_API_KEY` | Your Google API Key for the frontend conversational AI. | `AIzaSy...` |

### Running the Application

1.  **Start MongoDB:** Ensure your MongoDB instance is running.
2.  **Start the Backend Server:**
    ```bash
    cd server
    npm run dev
    ```
3.  **Start the Agentic Server:**
    ```bash
    cd agentic-server
    source venv/bin/activate
    uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    ```
4.  **Start the Frontend Application:**
    ```bash
    cd web
    npm run dev
    ```

The application will be accessible at `http://localhost:3000`.

### Initial Admin Setup

After starting the database and `server`, run the following command to create the first super administrator account using the credentials from your `server/.env` file.
```bash
cd server
npm run setup:admin
```

---

## 4. Backend Documentation (`server`)

The Node.js server is the core API gateway, managing data, authentication, and real-time events.

### API Endpoints

The API is versioned under `/api`. All routes are protected by JWT authentication unless specified otherwise.

<details>
<summary><strong>Authentication Routes (`/api/auth`)</strong></summary>

| Method | Path | Description | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/login` | Universal login for any role. | Public |
| `POST` | `/{role}/register`| Register a new student, counsellor, or volunteer. | Public |
| `POST` | `/forgot-password`| Sends a password reset link. | Public |
| `PATCH`| `/reset-password/:token` | Resets the password using a valid token. | Public |
| `POST` | `/change-password` | Allows a logged-in user to change their password. | Required |
| `GET` | `/me` | Fetches the profile of the currently authenticated user. | Required |
| `POST` | `/socket-token` | Generates a short-lived JWT for authenticating WebSocket connections. | Required |
| `POST` | `/logout` | Invalidates the user's session (client-side). | Required |

</details>

<details>
<summary><strong>Student Routes (`/api/students`)</strong></summary>

| Method | Path | Description | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/profile` | Get the current student's profile. | Student |
| `PUT` | `/profile` | Update the current student's profile. | Student |
| `GET` | `/dashboard` | Get dashboard statistics for the student. | Student |
| `GET` | `/counsellors` | Get a list of available counsellors. | Student |
| `POST` | `/counsellors/connect` | Connect with a counsellor. | Student |
| `DELETE`| `/counsellors/:id` | Disconnect from a counsellor. | Student |
| `GET` | `/connections`| Get all of the student's connections. | Student |

</details>

<details>
<summary><strong>Admin Routes (`/api/admin`)</strong></summary>

| Method | Path | Description | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | Get system-wide statistics. | Admin |
| `GET` | `/users/students` | Get a paginated list of all students. | Admin |
| `POST`| `/users/counsellors` | Create a new counsellor account. | Admin |
| `PATCH`| `/users/status` | Activate or deactivate any user account. | Admin |
| `PATCH`| `/reports/assign` | Assign a report to a counsellor. | Admin |
| `POST` | `/analytics/generate` | Trigger the advanced analytics workflow on the agentic server. | Admin |
| `GET` | `/analytics/advanced/latest` | Get the most recent analytics snapshot from the database. | Admin |

</details>

*(Other routes for reports, bookings, notifications, etc., follow a similar RESTful pattern and are documented within their respective controller and route files.)*

### Database Schema

The MongoDB database `manomitra` contains collections for each major entity. Key models include:
*   **`students`, `counsellors`, `volunteers`, `admins`**: Store user profile information, credentials, and role-specific data.
*   **`reports`**: Stores student-submitted confidential reports. Includes fields for `owner`, `assignedTo`, `status`, and `priority`.
*   **`aireports`**: Stores the JSON output from the agentic server's report generation workflow, separated into `demo_report` and `standard_report`.
*   **`bookings`**: Manages appointments between students and counsellors, tracking `start`, `end`, and `status`.
*   **`conversations` & `privatemessages`**: Manages one-on-one chat sessions.
*   **`rooms` & `messages`**: Manages the multi-user peer support chat rooms.
*   **`analyticssnapshots`**: A denormalized collection where the results of the advanced analytics workflow are stored. Each document is a complete snapshot of system-wide trends for a given period.
*   **`learningpathways`**: Stores personalized learning plans for students, generated from their AI reports.

### Real-time Services (Socket.IO)

The server hosts two Socket.IO namespaces for real-time features:

1.  **`/peer` (Peer Support Chat)**
    *   **Authentication:** Requires a short-lived JWT passed in `socket.handshake.auth.token`.
    *   **Events:**
        *   `join({ topic })`: Client joins a topic-based room.
        *   `message({ roomId, text })`: Client sends a message to a room.
        *   `history({ roomId })`: Client requests recent message history for a room.
        *   Server emits `userJoined`, `userLeft`, and `message` events to clients in the room.

2.  **`/private-chat` (One-on-One Messaging)**
    *   **Authentication:** Same JWT mechanism.
    *   **Events:**
        *   `join({ recipientId, recipientRole })`: Client initiates or joins a private chat, creating a unique room based on participant IDs.
        *   `message({ roomId, conversationId, text })`: Client sends a private message.
        *   Server emits `message` to the specific private room and creates a `Notification` for the recipient.

---

## 5. Agentic Server Documentation (`agentic-server`)

This FastAPI service provides specialized, asynchronous AI capabilities.

### API Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `POST` | `/generate-report` | **Input:** `{ "conversation_history": "..." }`. <br> **Output:** A JSON object containing `demo_report` and `standard_report`. |
| `POST` | `/generate-pathway` | **Input:** `{ "key_stressors": [], "suggested_resource_topics": [] }`. <br> **Output:** A structured `LearningPathwayOutput` JSON. |
| `POST` | `/generate-analytics`| Triggers the advanced analytics generation workflow. Takes an optional date range. |
| `GET` | `/analytics/latest` | Retrieves the most recently generated `AnalyticsSnapshot` from the database. |
| `GET` | `/analytics/:id` | Retrieves a specific `AnalyticsSnapshot` by its MongoDB `_id`. |

### Multi-Agent Workflows (LangGraph)

The server leverages LangGraph to orchestrate sequences of AI agents, where the output of one agent becomes the input for the next.

1.  **AI Report Generation (`supervisor.py`)**
    This workflow processes a student's chat history to produce a comprehensive two-part report.
    *   **Flow:**
        1.  `sentiment_risk_agent`: Analyzes text for sentiment, emotional intensity, and risk flags.
        2.  `screening_agent`: Estimates PHQ-9 and GAD-7 scores based on conversational cues.
        3.  `conversation_summarizer_agent`: Creates clinical and student-facing summaries and extracts key topics for resource retrieval.
        4.  `resource_retrieval_agent`: Fetches internal (from Node.js backend) and external (via YouTube, Tavily) resources based on the identified topics.
        5.  `report_generator`: Compiles the outputs from all previous agents into the final `DemoReport` and `StandardReport` JSON structures.

2.  **Advanced Analytics Generation (`analytic_supervisor.py`)**
    This is a data-intensive workflow that generates a system-wide health snapshot.
    *   **Flow:**
        1.  `report_ingestion_agent`: Fetches all necessary raw data (reports, users, check-ins) from MongoDB within a specified date range.
        2.  `data_preprocessing_agent`: Converts the raw JSON data into Pandas DataFrames for efficient processing and cleaning.
        3.  **Analyzer Agents:** A series of agents run in parallel or sequence to calculate specific metrics:
            *   `sentiment_risk_analyzer`
            *   `screening_score_aggregator`
            *   `stressor_concern_extractor`
            *   `resolution_efficiency_metrics`
            *   `user_engagement_metrics`
        4.  `emerging_theme_detector_agent`: Uses an LLM to analyze a sample of report content and identify new or emerging mental health themes.
        5.  `snapshot_generator`: Consolidates all calculated metrics into a single `AnalyticsSnapshot` Pydantic model.
        6.  `db_saver_agent`: Saves the final snapshot document to the `analyticssnapshots` collection in MongoDB.

---

## 6. Frontend Documentation (`web`)

The frontend is a modern React application built with Next.js, providing a rich, role-based user experience.

### Component Architecture

*   **App Router:** The application uses the Next.js App Router paradigm, with routes organized by directories within the `app/` folder.
*   **Layouts (`layout.tsx`):** The root layout sets up global providers. The dashboard layout (`app/(dashboard)/layout.tsx`) implements the main sidebar and header structure.
*   **UI Components (`components/ui`):** A collection of reusable, unstyled components built with `shadcn/ui`.
*   **Custom Components:**
    *   `components/layout`: Contains the `Header` and `Sidebar` components.
    *   `components/forms`: Contains complex forms like `CreateBookingForm` and `ChangePasswordForm`.
    *   `components/ai-reports`: Contains components (`DemoReportDisplay`, `StandardReportDisplay`) for rendering the structured AI report JSON.
    *   `components/ai-elements`: Low-level components for building the AI chat interface.

### State Management

*   **Zustand (`store/auth.store.ts`):** Used for managing global, client-side authentication state. It stores the user object, JWT token, and authentication status, and persists this information to local storage.
*   **Tanstack Query (`hooks/api/`):** The primary tool for managing server state. It handles data fetching, caching, and mutations (POST, PUT, DELETE requests) with automatic UI updates. Custom hooks (e.g., `useStudentProfile`, `useMyReports`) are created for every API interaction, abstracting away the data-fetching logic and providing a simple, declarative API for components.

### Routing & Authentication

*   **Protected Routes:** The `middleware.ts` file intercepts all incoming requests. It checks for the presence of the `token` cookie. If a user is unauthenticated and tries to access a protected route, they are redirected to `/login`.
*   **Role-Based Redirects:** After a successful login, the `app/(dashboard)/page.tsx` component acts as a client-side router, redirecting the user to their specific dashboard (`/student`, `/admin`, etc.) based on the role stored in the Zustand auth store.

---

## 7. Deployment

Deploying this multi-service application requires each of the three components to be built and run in a production environment, connected to a shared MongoDB database.

### General Guidance

1.  **Database:** Provision a production MongoDB instance (e.g., on MongoDB Atlas). Ensure the connection string is securely stored.
2.  **Environment Variables:** All three services rely on `.env` files. In production, these variables must be managed securely through your hosting provider's environment variable settings or a secrets manager. **Do not commit `.env` files to Git.**
3.  **Build Steps:**
    *   **`server`:** Run `npm install --production` and then `npm run start`.
    *   **`agentic-server`:** Install dependencies and run with a production-grade ASGI server like Gunicorn: `gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app`.
    *   **`web`:** Run `npm run build` and then `npm run start`.

### Recommended Approach: Docker

Using Docker and Docker Compose is the recommended method for simplifying deployment and ensuring consistency across environments. A sample `docker-compose.yml` structure would look like this:

```yaml
version: '3.8'
services:
  mongo:
    image: mongo:6.0
    # ... volume and port configuration ...

  server:
    build: ./server
    ports:
      - "5000:5000"
    environment:
      - MONGO_URI=mongodb://mongo:27017/manomitra
      # ... other env vars ...
    depends_on:
      - mongo

  agentic-server:
    build: ./agentic-server
    ports:
      - "8000:8000"
    environment:
      - MONGO_URI=mongodb://mongo:27017/manomitra
      # ... other env vars ...
    depends_on:
      - mongo

  web:
    build: ./web
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://server:5000/api
      # ... other env vars ...
    depends_on:
      - server
```
