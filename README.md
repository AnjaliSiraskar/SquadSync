<div align="center">

# 🏏 SquadSync

### Intelligent Sports Matchmaking, Dynamic Team Formation, Game Risk Assessment and Automated Squad Recovery System

**Find Players. Complete Your Squad. Keep the Game Alive.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Planning-orange?style=for-the-badge)

CDAC PGCP-AC Final Project · IACSD, Pune

[Overview](#-overview) • [Features](#-proposed-features) • [Architecture](#-system-architecture) • [Roadmap](#-development-roadmap)

</div>

---

## 📌 Overview

SquadSync is a proposed sports matchmaking and game recovery platform that connects individual players and incomplete squads based on location, sports preferences, skill level and availability. It aims to reduce avoidable game cancellations through rule-based risk assessment, automated replacement invitations and coordinated team formation.

Unlike a project focused primarily on venue reservations, SquadSync emphasizes the lifecycle of a game: discovering players, completing squads, identifying risks and recovering from last-minute cancellations. Existing sports platforms offer overlapping features; our intended differentiation is the integrated recovery workflow.

## 🎯 Problem Statement

- Players may struggle to find compatible playing partners nearby.
- Incomplete squads can prevent scheduled games from taking place.
- Last-minute cancellations can cause financial losses when venues are already booked.
- Organizers may fail to attend, leaving participants without a coordinated game.
- Manual coordination through messaging groups can be time-consuming.

## 💡 Real-World Use Case

Five friends want to play cricket and need six additional players to complete an eleven-player squad. They create a game with a location, schedule and player requirements. SquadSync recommends compatible players, accepts joining requests and maintains a waitlist.

If two confirmed players cancel shortly before the game, the proposed recovery engine recalculates the game risk score, reopens vacancies and sends time-limited invitations to eligible replacements. If recovery fails, the organizer can evaluate rescheduling or cancellation according to venue policies.

## 🚀 Proposed Features

| Module | Functionality | Priority |
|---|---|---|
| Authentication | Registration, JWT, CAPTCHA and role-based access | Core |
| Player discovery | Location, sport, skill and availability filters | Core |
| Dynamic squad formation | Game creation, join requests and participant approval | Core |
| Risk assessment | Rule-based score using vacancies, time and reconfirmation | Core |
| Automated recovery | Waitlist, replacement invitations and expiry handling | Core |
| Notifications | Game updates, reminders and vacancy alerts | Core |
| Venue coordination | Registered turf listings and manually entered external venues | Core (basic) |
| Squad merging | Recommend compatible incomplete squads with organizer consent | Extended |
| Reliability | Attendance and cancellation history | Extended |
| Turf management | Owner-specific venues, playing areas, slots and bookings | Extended |
| Location check-in | Permission-based geofence and attendance confirmation | Extended |
| Financial estimation | Revised contributions and potential booking losses | Extended |
| Payments | Payment gateway and refund workflows | Optional |

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| Player | Create a sports profile, discover games, join squads and organize games |
| Turf Owner | Manage owned venues, playing areas, availability and bookings |
| Admin | Approve venue owners, moderate reports and manage platform access |

A registered player becomes an organizer by creating a game; a separate organizer account is not required. Resource ownership checks will restrict organizers and turf owners to authorized records. Admin accounts will not have public registration.

## 🏗 System Architecture

```mermaid
flowchart TD
    UI[React Frontend] --> GW[API Gateway]
    GW --> US[User and Auth Service]
    GW --> GS[Game and Team Service]
    GW --> MS[Matching and Recovery Service]
    GW --> TS[Turf and Booking Service]
    GS --> MS
    GS --> US
    MS --> US
    GS --> TS
    US --> UDB[(User DB)]
    GS --> GDB[(Game DB)]
    TS --> TDB[(Venue DB)]
    MS --> MDB[(Recovery DB)]
    GW -. Discovery .-> E[Eureka Server]
    US -. Registers .-> E
    GS -. Registers .-> E
    MS -. Registers .-> E
    TS -. Registers .-> E
```

The initial design uses four business microservices, an API gateway and service discovery. Notifications may initially reside within the Game Service. Dedicated notification and payment services can be introduced later. Service-specific MySQL schemas may share one database server during development; cross-service references are logical IDs rather than cross-service foreign keys.

### Backend Layers

```text
Controller → Service → Repository → Database
                ↕
          DTOs / Validation
```

Each service will use appropriate entity models, DTOs, validation, custom exceptions and centralized exception handling.

## 🔄 Game Workflow

```mermaid
flowchart TD
    A[Register and create sports profile] --> B[Create or discover game]
    B --> C[Match compatible players]
    C --> D[Join request and approval]
    D --> E{Squad complete?}
    E -->|No| F[Waitlist and replacement invitations]
    F --> D
    E -->|Yes| G[Confirm venue and game]
    G --> H{Cancellation or risk detected?}
    H -->|Yes| I[Recalculate risk and attempt recovery]
    I --> J{Recovered before deadline?}
    J -->|Yes| G
    J -->|No| K[Organizer reviews reschedule or cancellation]
    H -->|No| L[Attendance and game completion]
```

## 🧠 Matching and Recovery Engine

Matching will first filter candidates by sport, availability and acceptable distance, then rank eligible candidates using configurable factors such as skill compatibility and reliability. Distance will be calculated using the Haversine formula.

The risk engine will consider missing players, time remaining, organizer reconfirmation and available reliability history. Risk scores are heuristic indicators, not statistically validated predictions. Recovery invitations will expire after a configured period; participant approval must prevent duplicate joins and overbooking through transactional checks.

## 🗃 Planned Data Model

| Service | Main entities |
|---|---|
| User | User, Sport, UserSport, TurfOwnerProfile, Review, Report |
| Game | Game, GameParticipant, JoinRequest, Waitlist, Notification |
| Matching and Recovery | RiskAssessment, RecoveryInvitation |
| Turf | Venue, PlayingArea, VenueSlot, Booking |
| Payment (optional) | Payment |

The entity list is preliminary and will be refined during ER diagram and API design.

## 🛠 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, JavaScript, Bootstrap, Axios |
| Backend | Java 21, Spring Boot, Spring MVC REST APIs |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Security | Spring Security, JWT, BCrypt, CAPTCHA |
| Microservices | Spring Cloud Gateway, Eureka, OpenFeign |
| Automation | Spring Scheduler |
| Location | Browser Geolocation API, Haversine algorithm |
| Maps | Leaflet, OpenStreetMap |
| Testing | JUnit, Mockito, Postman |
| Development | STS, VS Code, Maven, Git, GitHub |
| Optional | WebSocket, Razorpay test mode, Docker |

## 🔐 Security and Privacy

Planned controls include password hashing, JWT authentication, role and ownership checks, input validation, CAPTCHA, and permission-based location access. Users will be able to provide a manual location if browser permission is denied. Exact personal locations should not be exposed to other players. Location check-in is supporting evidence, not proof of identity or attendance by itself.

## 📁 Planned Repository Structure

```text
SquadSync/
├── frontend/
├── backend/
│   ├── discovery-server/
│   ├── api-gateway/
│   ├── user-service/
│   ├── game-service/
│   ├── matching-recovery-service/
│   └── turf-service/
├── database/
├── docs/
├── .gitignore
└── README.md
```

## 📅 Development Roadmap

- [ ] Repository setup and team collaboration
- [ ] Requirements, ER diagram and API design
- [ ] Spring Boot service setup and database configuration
- [ ] Authentication, authorization and player profiles
- [ ] Game creation, joining and location-based matching
- [ ] Risk assessment, waitlist and automated recovery
- [ ] Basic venue coordination and frontend integration
- [ ] Integration testing, documentation and final demonstration
- [ ] Extended features as time permits

## 🌱 Future Scope

- Data-driven no-show prediction and personalized recommendations
- Skill-based automatic team balancing
- Intelligent rescheduling and squad merging improvements
- Tournament and league coordination
- Mobile applications and opt-in arrival tracking
- Multi-city expansion and scalable deployment

## ⚙️ Getting Started

**Current status:** Planning and repository initialization. Application source code, configuration and runnable services are not yet available. Installation instructions, environment variable examples and API documentation will be added once the initial implementation is ready.

## 🤝 Collaboration

The planned Git workflow uses `main` for stable code, `develop` for integration and `feature/*` branches for individual modules. Changes should be reviewed before merging. Never commit passwords, JWT secrets, API keys or local environment files.

## 👩‍💻 Project Team

**Project idea proposed by:** Anjali Siraskar

**Academic project:** PGCP-AC, Centre for Development of Advanced Computing (C-DAC) · IACSD, Pune

---

<div align="center">

**SquadSync — Find Players. Complete Your Squad. Keep the Game Alive.**

</div>
