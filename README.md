# Digital Library & Course Management System

A full-stack platform that allows users to browse, borrow books, and enroll in courses with role-based access control (free vs. premium). The backend is built with TypeScript/Node.js/Express using a clean layered architecture, backed by PostgreSQL (Neon), with JWT authentication. The frontend is React (TSX) + Tailwind CSS.

## Project Structure

```
SD_Project/
├── backend/        # Node.js + TypeScript + Express + Prisma
└── frontend/       # React (TSX) + Tailwind CSS
```

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, TypeScript, Express |
| ORM | Prisma |
| Database | PostgreSQL (Neon) |
| Auth | JWT + bcrypt |
| Frontend | React (TSX), Tailwind CSS |
| Validation | Zod |

## Architecture

```mermaid
graph TD
    Client["React Frontend (TSX + Tailwind)"]
    API["Express API (Node.js + TypeScript)"]
    Auth["Auth Middleware (JWT)"]
    Controllers["Controllers Layer"]
    Services["Services Layer"]
    Repositories["Repositories Layer"]
    DB["PostgreSQL Database"]

    Client -->|HTTP/REST| API
    API --> Auth
    Auth --> Controllers
    Controllers --> Services
    Services --> Repositories
    Repositories --> DB
```

### Layer Responsibilities

- controllers — parse HTTP requests, validate input, delegate to services, return responses
- services — enforce business rules (availability, access control, enrollment logic)
- repositories — execute Prisma queries, map rows to domain models
- models — OOP class hierarchy (Resource → Book / Course)
- routes — bind HTTP verbs + paths to controller methods
- config — database pool setup, environment config

## Core Features

- Users can search books & courses
- Users can borrow books (availability check, max 3 concurrent borrows)
- Users can enroll in courses (progress tracking 0–100%)
- Free vs Premium access control
- JWT-based register/login authentication

## Database Schema

```
users
resources (base table)
books       → extends resources
courses     → extends resources
borrow_records
enrollments
```

## OOP Design

```typescript
abstract class Resource {
  id, title, description, type, isPremium, createdAt, updatedAt
  abstract getDisplayInfo(): ResourceDisplayInfo
}

class Book extends Resource {
  author, isbn, availableCopies, totalCopies
  isAvailable(): boolean
}

class Course extends Resource {
  instructor, durationHours, modules
  getTotalModules(): number
}
```

## System Flows

### Borrow Book Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant Auth as JWT Middleware
    participant BC as BookController
    participant BS as BookService
    participant DB as PostgreSQL

    C->>Auth: POST /api/books/:id/borrow (Bearer token)
    Auth-->>BC: decoded userId
    BC->>BS: borrowBook(userId, bookId)
    BS->>BS: checkAvailability + checkBorrowLimit + checkPremiumAccess
    BS->>DB: INSERT borrow_record + DECREMENT available_copies
    BS-->>BC: BorrowRecord
    BC-->>C: 201 { borrowRecord }
```

### Course Enrollment Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant Auth as JWT Middleware
    participant CC as CourseController
    participant CS as CourseService
    participant DB as PostgreSQL

    C->>Auth: POST /api/courses/:id/enroll (Bearer token)
    Auth-->>CC: decoded userId
    CC->>CS: enrollUser(userId, courseId)
    CS->>CS: checkPremiumAccess + checkDuplicateEnrollment
    CS->>DB: INSERT enrollment
    CS-->>CC: Enrollment
    CC-->>C: 201 { enrollment }
```

## API Endpoints (Planned)

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login + get JWT |
| GET | /api/books | Search books |
| POST | /api/books/:id/borrow | Borrow a book |
| POST | /api/books/:id/return | Return a book |
| GET | /api/courses | Search courses |
| POST | /api/courses/:id/enroll | Enroll in course |
| PATCH | /api/courses/:id/progress | Update progress |

## Business Rules

- Max 3 active borrows per user at any time
- Premium resources only accessible to premium/admin users
- Duplicate borrow or enrollment not allowed
- Progress percent must be in range [0, 100]
- On progress = 100, enrollment status auto-set to `completed`

## Getting Started

```bash
# Backend
cd backend
npm install
cp .env.example .env   # add your DATABASE_URL and JWT_SECRET
npm run db:generate
npm run dev
```

## Environment Variables

```env
DATABASE_URL=your_neon_postgresql_url
JWT_SECRET=your_jwt_secret
PORT=3000
```

## Class Diagram

```mermaid
classDiagram
    direction TB

    %% ═══════════════════════════════════════════════
    %% ENUMERATIONS
    %% ═══════════════════════════════════════════════

    class Role {
        <<enumeration>>
        FREE
        PREMIUM
        ADMIN
    }

    class ResourceType {
        <<enumeration>>
        BOOK
        COURSE
    }

    class BorrowStatus {
        <<enumeration>>
        ACTIVE
        RETURNED
        OVERDUE
    }

    class EnrollmentStatus {
        <<enumeration>>
        ACTIVE
        COMPLETED
        DROPPED
    }

    class LearningDifficulty {
        <<enumeration>>
        BEGINNER
        INTERMEDIATE
        ADVANCED
    }

    class UserLearningPathStatus {
        <<enumeration>>
        ACTIVE
        COMPLETED
        ABANDONED
    }

    %% ═══════════════════════════════════════════════
    %% INTERFACES
    %% ═══════════════════════════════════════════════

    class IResourceAccess {
        <<interface>>
        +getById(id, userId) Resource
        +getAll(params, userId) ResourceList
    }

    %% ═══════════════════════════════════════════════
    %% DOMAIN — CORE ENTITIES
    %% ═══════════════════════════════════════════════

    class User {
        <<entity>>
        +String id
        +String username
        +String email
        -String passwordHash
        +Role role
        +DateTime createdAt
        +hasRole(role: Role) Boolean
    }

    class Resource {
        <<abstract>>
        +String id
        +String title
        +String description
        +ResourceType type
        +String category
        +String[] tags
        +Boolean isPremium
        +DateTime createdAt
        +DateTime updatedAt
        +getDisplayInfo() ResourceDisplayInfo
    }

    class Book {
        <<entity>>
        +String author
        +String isbn
        +Int availableCopies
        +Int totalCopies
        +isAvailable() Boolean
        +getRemainingCopies() Int
    }

    class Course {
        <<entity>>
        +String instructor
        +Int durationHours
        +CourseModule[] modules
        +getTotalModules() Int
        +getModuleById(id: String) CourseModule
    }

    class BorrowRecord {
        <<entity>>
        +String id
        +DateTime borrowedAt
        +DateTime dueDate
        +DateTime returnedAt
        +BorrowStatus status
        +isOverdue() Boolean
        +getDaysRemaining() Int
    }

    class Enrollment {
        <<entity>>
        +String id
        +DateTime enrolledAt
        +Int progressPercent
        +DateTime completedAt
        +EnrollmentStatus status
        +isCompleted() Boolean
        +updateProgress(pct: Int) void
    }

    class CourseModuleProgress {
        <<entity>>
        +String id
        +String moduleId
        +Int moduleIndex
        +String title
        +Boolean completed
        +DateTime completedAt
        +markComplete() void
    }

    class LearningPath {
        <<entity>>
        +String id
        +String title
        +String description
        +String slug
        +LearningDifficulty difficulty
        +Int estimatedHours
        +String[] tags
        +Boolean isPremium
        +getTotalItems() Int
    }

    class LearningPathItem {
        <<entity>>
        +String id
        +Int position
        +String notes
    }

    class UserLearningPath {
        <<entity>>
        +String id
        +DateTime startedAt
        +DateTime completedAt
        +UserLearningPathStatus status
        +Int progressPercent
        +String[] completedItemIds
        +markItemComplete(itemId: String) void
        +calculateProgress() Int
    }

    %% ═══════════════════════════════════════════════
    %% DESIGN PATTERNS
    %% ═══════════════════════════════════════════════

    class BaseWorkflow~TInput TOutput~ {
        <<abstract>>
        +run(input: TInput) TOutput
        #validate(input: TInput) void*
        #execute(input: TInput) TOutput*
        #postProcess(input, result) void
    }

    class BorrowWorkflow {
        <<Template Method>>
        #validate(input: BorrowInput) void
        #execute(input: BorrowInput) BorrowRecord
        #postProcess(input, result) void
    }

    class ReturnWorkflow {
        <<Template Method>>
        #validate(input: BorrowInput) void
        #execute(input: BorrowInput) BorrowRecord
        #postProcess(input, result) void
    }

    class EnrollWorkflow {
        <<Template Method>>
        #validate(input: EnrollInput) void
        #execute(input: EnrollInput) Enrollment
        #postProcess(input, result) void
    }

    class RealResourceService {
        <<service>>
        +getById(id: String) Resource
        +getAll(params: SearchParams) ResourceList
    }

    class ResourceAccessProxy {
        <<Proxy>>
        -real: RealResourceService
        +getById(id, userId) Resource
        +getAll(params, userId) ResourceList
        -checkPremiumAccess(userId: String) void
        -getUserRole(userId: String) Role
    }

    %% ═══════════════════════════════════════════════
    %% INHERITANCE
    %% ═══════════════════════════════════════════════

    Resource <|-- Book : extends
    Resource <|-- Course : extends

    BaseWorkflow <|-- BorrowWorkflow : extends
    BaseWorkflow <|-- ReturnWorkflow : extends
    BaseWorkflow <|-- EnrollWorkflow : extends

    IResourceAccess <|.. RealResourceService : implements
    IResourceAccess <|.. ResourceAccessProxy : implements

    %% ═══════════════════════════════════════════════
    %% COMPOSITION — child cannot exist without parent
    %% ═══════════════════════════════════════════════

    User "1" *-- "0..3" BorrowRecord : owns
    User "1" *-- "0..*" Enrollment : owns
    User "1" *-- "0..*" UserLearningPath : owns

    Enrollment "1" *-- "0..*" CourseModuleProgress : composed of

    LearningPath "1" *-- "1..*" LearningPathItem : composed of

    %% ═══════════════════════════════════════════════
    %% AGGREGATION — child can exist independently
    %% ═══════════════════════════════════════════════

    Book "1" o-- "0..*" BorrowRecord : aggregates
    Course "1" o-- "0..*" Enrollment : aggregates
    Resource "1" o-- "0..*" LearningPathItem : aggregates

    LearningPath "1" o-- "0..*" UserLearningPath : aggregates

    %% ═══════════════════════════════════════════════
    %% DEPENDENCY
    %% ═══════════════════════════════════════════════

    ResourceAccessProxy ..> RealResourceService : delegates to
    BorrowWorkflow ..> BorrowRecord : creates
    ReturnWorkflow ..> BorrowRecord : updates
    EnrollWorkflow ..> Enrollment : creates

    %% ═══════════════════════════════════════════════
    %% ENUM USAGE
    %% ═══════════════════════════════════════════════

    User ..> Role : uses
    Resource ..> ResourceType : uses
    BorrowRecord ..> BorrowStatus : uses
    Enrollment ..> EnrollmentStatus : uses
    LearningPath ..> LearningDifficulty : uses
    UserLearningPath ..> UserLearningPathStatus : uses
```

## Use Case Diagram

```mermaid
graph LR
    %% ── Actors ──────────────────────────────────────────────
    Guest(["👤 Guest"])
    FreeUser(["👤 Free User"])
    PremiumUser(["👤 Premium User"])
    Admin(["👤 Admin"])

    %% ── Actor Generalisation (inheritance) ──────────────────
    Guest        -. "generalises" .-> FreeUser
    FreeUser     -. "generalises" .-> PremiumUser
    PremiumUser  -. "generalises" .-> Admin

    %% ══════════════════════════════════════════════════════════
    subgraph SYSTEM ["LearnVault System"]

        %% ── Authentication ───────────────────────────────────
        subgraph AUTH ["Authentication"]
            UC1(["Register"])
            UC2(["Login / Email & Password"])
            UC3(["Login / Google OAuth"])
            UC4(["Logout"])
            UC_JWT(["Validate JWT Token"])
        end

        %% ── Books ────────────────────────────────────────────
        subgraph BOOKS ["Book Management"]
            UC5(["Browse & Search Books"])
            UC6(["View Book Details"])
            UC7(["Borrow Book"])
            UC8(["Return Book"])
            UC9(["View Active Borrows"])
            UC10(["View Borrow History"])
            UC11(["Access Premium Book"])
            UC_OVER(["Auto-detect Overdue"])
        end

        %% ── Courses ──────────────────────────────────────────
        subgraph COURSES ["Course Management"]
            UC12(["Browse Courses"])
            UC13(["Enroll in Course"])
            UC14(["Update Course Progress"])
            UC15(["Complete Course Module"])
            UC16(["View My Enrollments"])
            UC17(["Access Premium Course"])
            UC_COMP(["Auto-complete Enrollment"])
        end

        %% ── Learning Paths ───────────────────────────────────
        subgraph LP ["Learning Paths"]
            UC18(["Browse Learning Paths"])
            UC19(["View Learning Path Details"])
            UC20(["Start Learning Path"])
            UC21(["Mark Path Item Complete"])
            UC22(["View My Learning Paths"])
            UC23(["Access Premium Learning Path"])
        end

        %% ── Recommendations ──────────────────────────────────
        subgraph REC ["Recommendations"]
            UC24(["Get Personalised Recommendations"])
            UC_SIG(["Compute Interest Signals"])
        end

    end

    %% ══════════════════════════════════════════════════════════
    %% Guest associations
    Guest --> UC1
    Guest --> UC2
    Guest --> UC3
    Guest --> UC5
    Guest --> UC6
    Guest --> UC12
    Guest --> UC18
    Guest --> UC19

    %% Free User associations (logged-in, free tier)
    FreeUser --> UC4
    FreeUser --> UC7
    FreeUser --> UC8
    FreeUser --> UC9
    FreeUser --> UC10
    FreeUser --> UC13
    FreeUser --> UC14
    FreeUser --> UC15
    FreeUser --> UC16
    FreeUser --> UC20
    FreeUser --> UC21
    FreeUser --> UC22
    FreeUser --> UC24

    %% Premium User — unlocks premium-gated use cases
    PremiumUser --> UC11
    PremiumUser --> UC17
    PremiumUser --> UC23

    %% Admin — same functional access as Premium
    Admin --> UC11
    Admin --> UC17
    Admin --> UC23

    %% ══════════════════════════════════════════════════════════
    %% <<include>> — mandatory sub-steps always executed
    UC7  -- "<<include>>" --> UC_JWT
    UC8  -- "<<include>>" --> UC_JWT
    UC9  -- "<<include>>" --> UC_JWT
    UC10 -- "<<include>>" --> UC_JWT
    UC13 -- "<<include>>" --> UC_JWT
    UC14 -- "<<include>>" --> UC_JWT
    UC15 -- "<<include>>" --> UC_JWT
    UC16 -- "<<include>>" --> UC_JWT
    UC20 -- "<<include>>" --> UC_JWT
    UC21 -- "<<include>>" --> UC_JWT
    UC22 -- "<<include>>" --> UC_JWT
    UC24 -- "<<include>>" --> UC_JWT
    UC24 -- "<<include>>" --> UC_SIG

    %% <<extend>> — optional behaviour triggered under a condition
    UC7  -- "<<extend>>\n[copies available = 0]" --> UC_OVER
    UC10 -- "<<extend>>\n[dueDate passed]"        --> UC_OVER
    UC14 -- "<<extend>>\n[progress = 100%]"       --> UC_COMP
    UC15 -- "<<extend>>\n[all modules done]"      --> UC_COMP
    UC11 -- "<<extend>>\n[role = FREE]"           --> UC17
```
