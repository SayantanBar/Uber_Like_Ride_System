# 🚖 Uber like Ride System (Microservices)

## 📌 Overview
This project is an **Uber like ride application** built using **Spring Boot** and designed with a **microservices architecture**. The system enables users to book taxis from nearby locations, communicate in real time, and manage rides efficiently. It focuses on scalability, real-time communication, and high-performance location tracking.

## 🏗️ Architecture
The application is composed of **seven independent microservices**, each responsible for a specific business capability.

- 🚕 **Booking Service**  
  Handles taxi booking, ride lifecycle management, and trip status updates.

- ⭐ **Review Service**  
  Manages user reviews and ratings after ride completion.

- 🧩 **Entity Service**  
  Maintains core domain entities and shared business data used across services.

- 📍 **Location Service**  
  Tracks nearby drivers using **Redis in-memory storage** and **geospatial data structures** for fast location queries.

- 🔐 **Auth Service**  
  Handles user authentication and authorization using **Spring Security** and **JWT**.

- 🔄 **Uber Socket Service**  
  Provides **real-time, full-duplex, persistent communication** using **WebSocket** for live ride updates.

- 🧭 **Eureka Service Discovery**  
  Enables dynamic service registration and discovery for seamless inter-service communication.

## 🔗 Repositories
Each microservice is maintained in a separate GitHub repository:

- 🚕 Booking Service: https://github.com/SayantanBar/UberBookingService 
- ⭐ Review Service: https://github.com/SayantanBar/UberReviewService
- 🧩 Entity Service: https://github.com/SayantanBar/UberProjectEntityService  
- 📍 Location Service: https://github.com/SayantanBar/UberProjectLocationService 
- 🔐 Auth Service: https://github.com/SayantanBar/UberProjectAuthService
- 🔄 Uber Socket Service: https://github.com/SayantanBar/UberSocketServer 
- 🧭 Eureka Service Discovery: https://github.com/SayantanBar/UberProjectServiceDiscovery

## 🛠️ Tech Stack
- ☕ Java, Spring Boot (Microservices)
- 🔐 Spring Security, JWT
- 🔄 REST APIs & WebSocket
- ⚡ Redis (In-memory & Geospatial indexing)
- 🧭 Eureka Service Discovery
 
## 📄 Notes
This repository serves as the **central documentation hub** for the entire system.  
Please refer to individual service repositories for implementation details and setup instructions.
