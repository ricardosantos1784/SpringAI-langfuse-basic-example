# Spring AI + LangFuse Integration Example

![Project Cover](a7ec26a6-d8c0-4cdd-bfa1-7979eb7453fe.png)

## Purpose
This project serves as a simple example to demonstrate the integration between **Spring AI** and **LangFuse**. It showcases how to instrument a Spring Boot application using OpenTelemetry to send AI generation traces to a self-hosted LangFuse instance.

## Prerequisites
- Java 17 or later
- Docker & Docker Compose
- Google Gemini API Key

## How to Run

### 1. Start LangFuse
Start the self-hosted LangFuse instance using Docker Compose:
```bash
docker-compose up -d
```

### 2. Configure Application
Update `src/main/resources/application.properties` with your credentials:
- Set `spring.ai.google.gemini.api-key` to your Google Gemini API Key.
- Ensure `management.otlp.tracing.endpoint` points to your LangFuse instance (default: `http://localhost:3000/api/public/otlp`).

### 3. Run the Application
Execute the Spring Boot application:
```bash
./mvnw spring-boot:run
```

### 4. Test
Access the chat endpoint to generate traces:
```bash
curl "http://localhost:8080/chat?message=Hello%20World"
```

Visit the LangFuse dashboard at `http://localhost:3000` to view the traces.
