# Banking AI Analyzer 

### AI-Powered Personal Banking Assistant

Banking AI Analyzer is an AI-powered banking chatbot that helps users understand and analyze their financial information through natural language conversations.

Built using **Java, Spring Boot, React, MySQL-compatible TiDB, and Groq AI**, the application allows users to securely access their account information, explore transaction history, and gain insights into their income, expenses, and spending habits.

Users can simply ask questions in English and receive clear, conversational responses from the AI banking assistant.

## Project Overview

Banking AI Analyzer is a full-stack web application designed to make personal banking information easier to understand through AI-powered conversations.

After registering and logging in, users can interact with the banking assistant to:

- Check their bank account balance.
- View and understand transaction information.
- Analyze income and expenses.
- Explore spending patterns and transaction categories.
- Ask banking-related questions using natural language.

The application uses JWT-based authentication to protect user accounts and ensure that users can access only their own banking information.

The backend retrieves the authenticated user's financial data and integrates with Groq AI to generate conversational responses.

## Key Features

- **User Registration and Login:** Secure user signup and login functionality.
- **JWT Authentication:** Protects APIs and user-specific banking information.
- **Account Information:** Retrieve and check bank account details and balances.
- **Transaction Analysis:** Ask questions about banking transactions using natural language.
- **Income and Expense Insights:** Understand deposits, withdrawals, and spending patterns.
- **AI-Powered Chatbot:** Uses Groq AI to generate conversational responses to banking questions.
- **User Data Isolation:** Ensures users can access only their own accounts and transactions.
- **Responsive User Interface:** Simple and user-friendly interface built with React.
- **Cloud Deployment:** Frontend hosted on Vercel and backend hosted on Render.

## Technology Stack

### Frontend
- React.js
- JavaScript
- Vite
- Axios
- React Router
- CSS

### Backend
- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- Maven
- REST APIs

### Database
- TiDB Cloud (MySQL Compatible)

### Artificial Intelligence
- Groq API
- Model: `openai/gpt-oss-120b`

### Authentication and Security
- JSON Web Token (JWT)
- Password Hashing
- Spring Security

### Deployment and Tools
- Git and GitHub
- Render (Backend Hosting)
- Vercel (Frontend Hosting)
- Docker

## System Architecture

Banking AI Analyzer follows a full-stack architecture where the React frontend communicates with the Spring Boot backend through REST APIs.

### Application Workflow

1. **User Interface:** Users interact with the application through the React frontend.
2. **Authentication:** The backend validates user credentials and issues a JWT token.
3. **API Requests:** The frontend sends authenticated requests to the Spring Boot backend.
4. **Data Retrieval:** The backend retrieves the authenticated user's account and transaction information from TiDB Cloud.
5. **AI Processing:** The backend sends relevant banking information and the user's question to the Groq API.
6. **AI Response:** Groq generates a natural-language response.
7. **Display Result:** The backend returns the response to the frontend, where it is displayed in the chat interface.

### Architecture Diagram

```text
             USER
               |
               v
       REACT FRONTEND
          (Vercel)
               |
          REST API
               |
               v
      SPRING BOOT BACKEND
           (Render)
          /          \
         v            v
    TIDB CLOUD      GROQ AI
    DATABASE       (LLM API)
         \            /
          \          /
           v        v
        AI RESPONSE
               |
               v
        REACT FRONTEND
               |
               v
             USER
```

## Project Folder Structure

```text
banking-ai-analyzer/
│
├── banking-frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Chatbot.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Signup.jsx
│   │   ├── api.js
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   └── package.json
│
├── src/
│   ├── main/
│   │   ├── java/com/bank/bankingai/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── entity/
│   │   │   ├── exception/
│   │   │   ├── repository/
│   │   │   └── service/
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── Dockerfile
├── pom.xml
├── README.md
└── .gitignore
```

### Backend Package Responsibilities

- **config:** Application configuration, JWT authentication, and security.
- **controller:** REST API endpoints.
- **dto:** Data Transfer Objects for API requests and responses.
- **entity:** Database entities.
- **exception:** Global exception handling.
- **repository:** Database access operations.
- **service:** Business logic, authentication, account and transaction services, and Groq AI integration.

## Database Design

The Banking AI Analyzer uses **TiDB Cloud**, a MySQL-compatible database, to store user, account, and transaction information.

### Main Database Entities

| Entity | Description |
|---|---|
| **User** | Stores user registration and authentication information. |
| **Account** | Stores banking account details and balance information. |
| **Transaction** | Stores deposit and withdrawal records, including amounts, categories, descriptions, and transaction dates. |

### Entity Relationships

- One user can have multiple bank accounts.
- Each bank account belongs to a user.
- One bank account can have multiple transactions.
- Each transaction is associated with a bank account.

### Database Name

`banking_ai_analyzer`

### Database Technology

- TiDB Cloud
- MySQL-compatible database
- Spring Data JPA for database operations

## API Documentation

The backend exposes REST APIs for user authentication, account management, transaction management, and AI-powered banking conversations.

### Base URL

**Local Development**
```text
http://localhost:8080
```

**Production**
```text
https://banking-ai-analyzer-backend.onrender.com
```

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a new user |
| POST | `/api/auth/login` | Authenticate an existing user |

### AI Chat API

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/api/chat/ask` | Send a banking question and receive an AI-generated response | JWT required |

### Account and Transaction APIs

The backend also provides secured REST endpoints for retrieving account information and managing banking transactions.

These endpoints require a valid JWT access token.

### Authentication

Protected APIs use JWT-based authentication.

Include the access token in the request header:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

**Note:** For the complete list of account and transaction endpoints, refer to the backend controller classes.

## AI Integration – Groq

The Banking AI Analyzer integrates with the **Groq API** to provide AI-powered banking conversations.

### How It Works

1. The user submits a banking-related question through the React frontend.
2. The frontend sends the question to the Spring Boot backend.
3. The backend validates the user's JWT authentication.
4. The backend retrieves the authenticated user's account and transaction information.
5. The backend sends the relevant banking information and question to the Groq API.
6. Groq processes the information and generates a natural-language response.
7. The backend returns the AI-generated response to the frontend.

### AI Configuration

- **AI Provider:** Groq
- **Model:** `openai/gpt-oss-120b`
- **API:** Groq Chat Completions API

### Security and Data Handling

- Banking information is retrieved for the authenticated user.
- Full account numbers are excluded from the AI prompt.
- The Groq API key is configured through an environment variable.
- The AI is instructed to use the supplied banking information and avoid inventing financial details.

### AI Analysis

Users can ask questions about their account balances, income, expenses, transactions, and spending categories using natural language.

## Installation and Setup

Follow these steps to run the Banking AI Analyzer locally.

### Prerequisites

Make sure the following tools are installed:

- Java 17
- Maven
- Node.js and npm
- Git
- A TiDB Cloud or MySQL-compatible database
- A Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/devarajan-a/banking-ai-analyzer.git
cd banking-ai-analyzer
```

### 2. Configure the Backend

Configure the required environment variables for database connectivity, JWT authentication, and Groq API access.

Refer to the Environment Variables section for details.

### 3. Run the Backend

From the project root directory:

```bash
mvn spring-boot:run
```

The backend starts at:

```text
http://localhost:8080
```

### 4. Configure the Frontend

Open a new terminal:

```bash
cd banking-frontend
npm install
```

Create a `.env` file in the `banking-frontend` directory and configure:

```env
VITE_API_URL=http://localhost:8080
```

### 5. Run the Frontend

```bash
npm run dev
```

The frontend development server starts at:

```text
http://localhost:5173
```

### 6. Access the Application

Open `http://localhost:5173` in your browser.

Register a new account or log in to start using the Banking AI Assistant.

## Environment Variables

The application uses environment variables to configure database connectivity, AI integration, authentication, and frontend API communication.

### Backend Environment Variables

Configure these variables in your backend environment:

| Variable | Description |
|---|---|
| `DB_URL` | TiDB Cloud or MySQL database JDBC connection URL |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `GROQ_API_KEY` | API key for Groq AI integration |
| `JWT_SECRET` | Secret key used for JWT authentication |
| `PORT` | Backend server port |

### Frontend Environment Variable

Configure this variable in `banking-frontend/.env`:

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend API base URL |

Example for local development:

```env
VITE_API_URL=http://localhost:8080
```

### Security Notes

- Never commit `.env` files or secret values to GitHub.
- Keep database credentials, Groq API keys, and JWT secrets private.
- Configure production environment variables through the hosting platform's environment settings.
- Use `.env.example` to document required variable names without exposing actual secrets.

## Deployment

The Banking AI Analyzer is deployed using Render, Vercel, and TiDB Cloud.

### Deployment Architecture

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | TiDB Cloud |
| AI Service | Groq API |

### Backend Deployment – Render

- The Spring Boot backend is deployed on Render.
- Docker is used to build and run the backend.
- Production environment variables are configured in Render.
- The backend connects to TiDB Cloud.

**Backend URL:**

https://banking-ai-analyzer-backend.onrender.com

### Frontend Deployment – Vercel

- The React frontend is deployed on Vercel.
- Vercel builds the frontend using Vite.
- The `VITE_API_URL` environment variable points to the deployed backend.

**Frontend URL:**

https://banking-ai-analyzer.vercel.app

### Database – TiDB Cloud

- TiDB Cloud hosts the production database.
- The backend connects using a MySQL-compatible JDBC connection.
- Database credentials are stored securely as environment variables.

### Deployment Workflow

1. Push code changes to the GitHub `main` branch.
2. Render builds and deploys the backend.
3. Vercel builds and deploys the frontend.
4. The deployed frontend communicates with the backend API.

## Application Screenshots

### 1. Login Page

![Login Page](screenshots/login.png.png)

### 2. Signup Page

![Signup Page](screenshots/signup.png.png)

### 3. AI Chatbot Page

![AI Chatbot](screenshots/chatbot.png.png)

## Future Enhancements

- **Advanced AI Analysis:** Enable deeper analysis of large transaction histories using Groq AI.
- **Smart Spending Insights:** Identify spending patterns and provide personalized financial suggestions.
- **Budget Planning:** Allow users to set monthly budgets and track their spending.
- **Expense Forecasting:** Predict future expenses based on historical transaction data.
- **Transaction Search:** Support advanced filtering by date, amount, category, and transaction type.
- **Data Visualization:** Add interactive charts for income, expenses, and savings.
- **Improved AI Responses:** Enhance response accuracy, context handling, and token management.
