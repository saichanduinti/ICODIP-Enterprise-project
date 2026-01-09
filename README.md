# 📌 BACKEND README.md (Spring Boot)

## 📖 Project Overview

This is the **Backend service** for the ICODIP Enterprise Hackathon project.
It is built using **Spring Boot** and exposes **REST APIs** that handle authentication, business logic, and data persistence.

The backend communicates with the frontend via **HTTP (JSON-based REST APIs)**.

---

## 🛠️ Tech Stack

* Java 17+
* Spring Boot
* Spring Security
* Spring Data JPA
* MySQL
* JWT Authentication
* Maven

---

## 📂 Project Structure

```
backend/
 ├── controller/     # REST Controllers
 ├── service/        # Business Logic
 ├── repository/     # Database Access
 ├── model/          # Entity Classes
 ├── dto/            # Request / Response Objects
 ├── config/         # Security, CORS, JWT Config
 └── PlatformApplication.java
```

---

## 🔐 Authentication Flow (JWT)

1. User sends **login request** from frontend
2. Backend validates credentials
3. Backend generates **JWT token**
4. Token is returned to frontend
5. Frontend sends token in `Authorization` header
6. Backend validates token for secured APIs

---

## 🔗 API Endpoints

| Method | Endpoint            | Description   |
| ------ | ------------------- | ------------- |
| POST   | `/api/auth/login`   | User Login    |
| GET    | `/api/user/profile` | Get User Info |
| GET    | `/api/data`         | Secured API   |

---

## ⚙️ Configuration

`application.properties`

```properties
server.port=8080
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## 🌐 CORS Configuration

Frontend is allowed using CORS configuration:

```
http://localhost:3000
```

---

## ▶️ How to Run Backend

```bash
mvn clean install
mvn spring-boot:run
```

Backend will start at:

```
http://localhost:8080
```

---

## ✅ Testing

* Use **Postman** to test APIs
* Verify login endpoint before frontend integration

---

## 📈 Backend Flow Diagram

```
Frontend → REST API → Controller → Service → Repository → Database
```

---

---

# 📌 FRONTEND README.md (React)

## 📖 Project Overview

This is the **Frontend application** for the ICODIP Enterprise Hackathon project.
It provides a **user interface** and communicates with the backend using **REST APIs**.

---

## 🛠️ Tech Stack

* React
* JavaScript (ES6)
* Axios
* HTML5 / CSS3
* Node.js

---

## 📂 Project Structure

```
frontend/
 ├── src/
 │   ├── components/     # UI Components
 │   ├── services/       # API Calls
 │   ├── pages/          # Page Views
 │   ├── App.js
 │   └── index.js
 └── package.json
```

---

## 🔗 API Integration

All backend calls are centralized using **Axios**.

### API Base URL

```javascript
http://localhost:8080/api
```

---

## 🔐 Authentication Flow

1. User enters credentials
2. Frontend sends login request to backend
3. Receives JWT token
4. Token stored in browser storage
5. Token sent with every secured API request

---

## 📡 Example API Call

```javascript
axios.post("/auth/login", {
  username,
  password
});
```

---

## ▶️ How to Run Frontend

```bash
npm install
npm start
```

Frontend will run at:

```
http://localhost:3000
```

---

## 🚀 Build for Production

```bash
npm run build
```

---

## 📈 Frontend Flow Diagram

```
User Action → UI Component → API Service → Backend → Response → UI Update
```

---

---

# 🔁 COMPLETE SYSTEM FLOW (IMPORTANT)

## 🌐 End-to-End Integration Flow

```
1. User opens browser
2. Frontend loads UI
3. User submits login form
4. Frontend sends API request
5. Backend validates request
6. Backend returns response/JWT
7. Frontend displays result
8. Secured APIs use JWT token
```

---

## 🧠 How to Explain in Hackathon / Interview

> “The frontend and backend communicate via REST APIs.
> Spring Boot handles business logic and security.
> React handles UI and API consumption using Axios.
> JWT ensures secure authentication.”

---

## 🔥 OPTIONAL (Production Deployment)

* Frontend build files can be placed inside:

```
backend/src/main/resources/static
```

* Access application from backend URL

