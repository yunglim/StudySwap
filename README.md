# StudySwap
### AI-Enabled Academic Resource Sharing Platform

**University of Wisconsin–Madison | KCU Team Project | Fall 2026**

[Live Website](https://studyswap-frontend.onrender.com) | [Frontend Repository](https://github.com/KCU-Group-2/Front-End) | [Backend Repository](https://github.com/KCU-Group-2/Back-End)

<p align="center">
  <img src="screenshots/homepage.webp" width="100%" alt="StudySwap Homepage">
</p>

## Project Overview

StudySwap is an academic resource-sharing platform designed for UW–Madison students. Students can upload, discover, request, and unlock course-specific study materials through a point-based exchange system. The platform also provides PDF-based AI assistance and a content moderation workflow.

This repository documents the project and my individual contributions as Team Leader and Backend Developer. The original source code and collaborative development history are maintained in the linked team repositories.

## Key Features

- Course search and organized academic resources
- Anonymous PDF uploads and resource sharing
- Point-based rewards, transactions, and resource unlocking
- PDF previews and backend-controlled access to full documents
- Personal library for uploaded and unlocked resources
- Resource requests with additional contribution rewards
- PDF-based AI chatbot for summaries and document-specific questions
- Content reporting, administrative review, automated refunds, and repeat-violation restrictions

## My Role & Contributions

**Team Leader & Backend Developer | September – December 2026**

- Led a four-member development team, coordinating weekly meetings, task delegation, feature priorities, and development milestones.
- Co-developed RESTful APIs and relational database infrastructure using FastAPI and Supabase.
- Developed the PDF-based AI chatbot using PDF text extraction and the OpenAI API.
- Co-developed point transactions, resource access control, and content moderation workflows.
- Coordinated frontend-backend integration, debugging, system testing, and final refinements.
- Oversaw deployment on Render and GitHub-based automated redeployment.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI, REST APIs |
| Database | PostgreSQL, Supabase |
| Authentication & Storage | Supabase Auth, Supabase Storage |
| AI Integration | OpenAI API, PDF Text Extraction |
| Deployment | Render |
| Version Control | Git, GitHub |

## System Architecture

```mermaid
flowchart TD
    U[User] --> F[Frontend - Render Static Site]
    F --> B[FastAPI Backend - Render Web Service]
    B --> D[Supabase - PostgreSQL Database]
    B --> S[Supabase - PDF Storage]
    B --> A[OpenAI API]
```

## Database Architecture

StudySwap uses PostgreSQL through Supabase, with seven interconnected application tables integrated with Supabase Authentication.

The relational database supports course management, academic resource sharing, point-based access control, resource requests, transaction tracking, and content moderation.


## Security & Access Control

- Supabase Authentication with UW–Madison email restriction.
- Server-side authentication and resource authorization.
- Row-Level Security (RLS) enabled across all seven application tables.
- Private PDF storage with time-limited signed URLs.
- Environment-based management of API keys and credentials.
- Atomic point deductions and duplicate-unlock prevention using PostgreSQL.

### Post-Project Security Hardening

During a post-deployment security review, I identified that the `unlock_resource` PostgreSQL RPC function allowed execution by anonymous and authenticated database roles.

To strengthen access control, I:

- Revoked RPC execution privileges from `PUBLIC`, `anon`, and `authenticated`.
- Restricted RPC execution to `service_role`.
- Updated the SQL setup script to preserve the corrected permissions.
- Verified that resource unlocking, point deductions, and library access continued to function correctly.
- Enabled GitHub Secret Scanning for both repositories and confirmed zero reported alerts at the time of review.

### Entity Relationship Diagram

```mermaid
erDiagram
    AUTH_USERS ||--o| PROFILES : has
    AUTH_USERS |o--o{ RESOURCES : uploads
    AUTH_USERS ||--o{ RESOURCE_UNLOCKS : unlocks
    AUTH_USERS |o--o{ RESOURCE_REQUESTS : submits
    AUTH_USERS ||--o{ RESOURCE_REPORTS : reports
    AUTH_USERS ||--o{ POINT_TRANSACTIONS : records

    COURSES |o--o{ RESOURCES : contains
    COURSES ||--o{ RESOURCE_REQUESTS : has

    RESOURCES ||--o{ RESOURCE_UNLOCKS : grants_access
    RESOURCES ||--o{ RESOURCE_REPORTS : receives
    RESOURCES |o--o{ RESOURCE_REQUESTS : fulfills
    RESOURCES |o--o{ POINT_TRANSACTIONS : associated_with
    RESOURCE_REQUESTS |o--o{ POINT_TRANSACTIONS : associated_with

    AUTH_USERS {
        uuid id PK
    }

    PROFILES {
        uuid user_id PK, FK
        integer points
        integer violation_count
        boolean upload_restricted
        integer false_report_count
        boolean reporting_restricted
        timestamptz created_at
    }

    COURSES {
        bigint id PK
        text subject
        text course_number
        text title
        text description
        smallint credits
        text requisites
        timestamptz created_at
    }

    RESOURCES {
        bigint id PK
        bigint course_id FK
        uuid uploader_id FK
        text title
        text course
        text resource_type
        text description
        text pdf_path
        text pdf_filename
        integer unlock_cost
        text moderation_status
        timestamptz created_at
    }

    RESOURCE_UNLOCKS {
        uuid user_id PK, FK
        bigint resource_id PK, FK
        integer points_spent
        timestamptz unlocked_at
    }

    RESOURCE_REQUESTS {
        bigint id PK
        bigint course_id FK
        uuid requester_id FK
        bigint fulfilled_resource_id FK
        text content
        text status
        timestamptz created_at
    }

    RESOURCE_REPORTS {
        bigint id PK
        bigint resource_id FK
        uuid reporter_id FK
        text reason
        text details
        text status
        timestamptz created_at
    }

    POINT_TRANSACTIONS {
        bigint id PK
        uuid user_id FK
        bigint resource_id FK
        bigint request_id FK
        integer amount
        text transaction_type
        timestamptz created_at
    }
```

### Database Design

| Table | Purpose |
|---|---|
| `profiles` | Stores user point balances, violation counts, and activity restrictions. |
| `courses` | Maintains course information and academic metadata. |
| `resources` | Stores resource metadata, uploader references, PDF storage paths, unlock costs, and moderation status. |
| `resource_unlocks` | Tracks resources unlocked by individual users and the points spent. |
| `resource_requests` | Manages student requests and links fulfilled requests to uploaded resources. |
| `resource_reports` | Stores user reports, report reasons, and moderation decisions. |
| `point_transactions` | Maintains a history of point-related transactions associated with users, resources, and requests. |

### Key Database Design Decisions

- **Referential Integrity:** Foreign key constraints maintain relationships between users, courses, resources, requests, reports, and transactions.
- **Composite Primary Key:** The `resource_unlocks` table uses `(user_id, resource_id)` to prevent duplicate unlock records.
- **Data Validation:** Database-level CHECK constraints enforce non-negative point balances, unlock costs, and violation counts, as well as valid status values.
- **Transaction Tracking:** Point balances and transaction history are maintained separately to support rewards, deductions, and refunds.
- **Content Moderation:** Dedicated report records and user restriction fields support administrative review and enforcement.
- **Authentication Integration:** Application tables reference Supabase's `auth.users` table to associate records with authenticated users while allowing anonymous display at the application level.
- **File Storage Separation:** PDF files are stored in Supabase Storage, while PostgreSQL maintains their file paths and associated metadata.

## Point-Based Exchange System

| User Action | Points |
|---|---:|
| Account registration | +50 |
| Resource upload | +20 |
| Fulfilling a resource request | +10 additional |
| Unlocking a resource | -10 |

Previously unlocked resources remain accessible without additional payment while they remain available on the platform.

## Content Moderation

Based on feedback received during our midterm presentation, we developed a moderation workflow that balances uploader privacy with accountability.

- Uploader identities are hidden from regular users but retained internally.
- Eligible users can report inappropriate resources without duplicate reports.
- Flagged resources enter administrative review, restricting new unlocks.
- Approved reports trigger resource removal, point refunds, and reversal of uploader rewards.
- Repeated confirmed violations or false reports result in functional restrictions.

## Application Screenshots

### Course Discovery

Search for courses by code or title and browse course-specific academic resources.

| Course Search | Course Resources |
|:---:|:---:|
| ![Course Search](screenshots/course-search.webp) | ![Course Resources](screenshots/course-resources.webp) |

### PDF Preview & Access Control

Preview a resource before spending 10 points to unlock the full PDF.

| Before Unlock | After Unlock |
|:---:|:---:|
| ![PDF Preview](screenshots/pdf-preview.webp) | ![Unlocked PDF](screenshots/pdf-unlocked.webp) |

### Resource Sharing & Requests

Upload materials anonymously or fulfill resource requests to earn additional points.

| Anonymous Upload | Resource Request Board |
|:---:|:---:|
| ![Resource Upload](screenshots/resource-upload.webp) | ![Resource Requests](screenshots/resource-requests.webp) |

### My Library

Access previously uploaded and unlocked resources through a centralized personal library.

![My Library](screenshots/my-library.webp)

### PDF-Based AI Chatbot

Ask document-specific questions, extract key information, and generate summaries directly from unlocked PDF resources using the OpenAI API.

![AI Chatbot](screenshots/ai-chatbot.webp)

### Reporting & Administrative Moderation

Submit reports on inappropriate resources and review flagged content through an administrative interface with automated point refund and recovery workflows.

| Resource Reporting | Admin Review |
|:---:|:---:|
| ![Report and Refund](screenshots/report-refund.webp) | ![Admin Review](screenshots/admin-review.webp) |

## Project Outcome

The team developed the initial resource-sharing prototype into a deployed web application integrating authentication, relational data management, PDF storage, point transactions, AI-assisted document Q&A, and moderation.

## Limitations & Future Improvements

- AI-generated responses may require independent verification.
- Automatic topic tagging and page-level citations remain future improvements.
- Additional performance optimization and testing would be beneficial before broader adoption.

## Source Code

- [Frontend](https://github.com/KCU-Group-2/Front-End)
- [Backend](https://github.com/KCU-Group-2/Back-End)

## Team

Developed collaboratively as a Fall 2026 KCU team project at the University of Wisconsin–Madison.
