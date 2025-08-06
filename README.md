# Spring Boot ChatGPT API with JWT Security

This is a secure RESTful API built using **Spring Boot** that allows authenticated users to interact with **OpenAI's ChatGPT** via a `/api/chat` endpoint. The project includes:

- JWT Authentication
- Spring Security
- ChatGPT (gpt-3.5-turbo) integration
- Role-based access control
- Custom request/response logging

---

## Tech Stack

- Java 17
- Spring Boot 3.x
- Spring Security
- JWT (Java JWT - JJWT)
- OpenAI API
- Maven

---

## JWT Authentication Flow

1. `GET /auth/token`: Generate a mock JWT token (for testing)  
2. `POST /api/chat`: Send a prompt to ChatGPT (requires `Bearer <token>`)

---

## Project Structure

```
spring-boot-chatgpt-api/
├── controller/
│   └── ChatController.java
├── dto/
│   ├── ChatRequest.java
│   └── ChatResponse.java
├── service/
│   └── ChatService.java
├── security/
│   ├── JwtUtil.java
│   └── JwtAuthenticationFilter.java
├── config/
│   └── SecurityConfig.java
├── logging/
│   └── RequestResponseLoggingFilter.java
└── SpringBootChatgptApiApplication.java
```

---

## Setup OpenAI API Key

Add your OpenAI key to `application.properties`:

```properties
openai.api.key=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

## Running the Project

**Step 1: Clone & Build**
```bash
git clone https://github.com/your-username/spring-boot-chatgpt-api.git
cd spring-boot-chatgpt-api
./mvnw clean install
```

**Step 2: Start the App**
```bash
./mvnw spring-boot:run
```

---

## Testing with Postman

**1. Generate Token**  
- Endpoint: `GET http://localhost:8080/auth/token`  
- Response:  
```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0dXNlciIs...
```

**2. Chat with GPT**  
- Endpoint: `POST http://localhost:8080/api/chat`  
- Headers:
  ```
  Authorization: Bearer <your_token>
  Content-Type: application/json
  ```
- Body:
```json
{
  "prompt": "Tell me a joke about Java"
}
```
- Response:
```json
{
  "reply": "Why do Java developers wear glasses? Because they can't C#!"
}
```

---

## Notes

- You can modify the roles and token generation logic for production use.
- OpenAI model used: gpt-3.5-turbo by default.
- This is a backend-only project — feel free to plug in a frontend (React, Vue, etc.).

---

## License

MIT License

---

## Author

Built by Anmol Jaising