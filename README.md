# Hotel Reservation and Billing System 

1.Team Members

- 1: [Dagim Moges.        RCD/1708/2017]
- 2: [Estifanos Meles.    RCD/0598/2017]
- 3: [Natan Tariku.       RCD/0619/2017]
- 4: [Hailu Assefa.       RCD/0599/2017]
- 5: [Sudies Bahiru.      RCD/0634/2017]

**Project Phase:** Phase 2 – Planning and Design

---

## 1. Project Overview

The **Hotel Reservation and Billing System** is a web-based application designed to manage hotel operations, including room management, guest registration, reservations, payments, and billing.

The system provides separate access for administrators and guests. The frontend will be developed using **HTML, CSS, and JavaScript**, and will communicate with the existing **Node.js and MySQL backend** through REST API endpoints.

## 2. Page Plan

The following table describes the main pages, their purposes, the backend API endpoints they use, and the intended user roles.

| Page | Purpose / Requirements | API Endpoint(s) | User Role |
|---|---|---|---|
| **Login** | Allows administrators and guests to sign in and receive an authentication token. | `POST /api/auth?action=login` | Guest, Admin |
| **Guest Registration** | Allows new guests to create an account. | `POST /api/auth?action=register` | Guest |
| **Dashboard** | Displays hotel summary information, including total guests, rooms, reservations, and revenue. | `GET /api/statistics` | Admin |
| **Rooms** | Lists available rooms and supports room-type filtering, date-based availability searches, and pagination. | `GET /api/rooms`<br>`GET /api/rooms?room_type=...`<br>`GET /api/rooms?check_in=...&check_out=...&page=...&limit=...` | Guest, Admin |
| **Room Details and Management** | Displays individual room details. Administrators can add rooms and update room information and status. | `GET /api/rooms?id=1`<br>`POST /api/rooms`<br>`PUT /api/rooms?id=1` | Guest (View), Admin (Manage) |
| **Room Types** | Displays room types and nightly prices. Administrators can add new room types. | `GET /api/room-types`<br>`POST /api/room-types` | Guest (View), Admin (Add) |
| **Reservations** | Allows guests to create and view their own reservations. Administrators can view all reservations and perform check-in and check-out operations. | `GET /api/reservations`<br>`GET /api/reservations?id=...`<br>`POST /api/reservations`<br>`PUT /api/reservations?id=...&action=cancel`<br>`PUT /api/reservations?id=...&action=check-in`<br>`PUT /api/reservations?id=...&action=check-out` | Guest, Admin |
| **Guest Management** | Allows administrators to view guest accounts and activate or suspend accounts. | `GET /api/users`<br>`GET /api/users?id=...`<br>`PUT /api/users?id=...&action=suspend`<br>`PUT /api/users?id=...&action=activate` | Admin |
| **Payments** | Allows guests to view payments related to their reservations. Administrators can record payments. | `GET /api/payments?reservation_id=...`<br>`POST /api/payments?reservation_id=...` | Guest (View), Admin (Record) |
| **Profile and Password** | Allows signed-in users to view their profiles, change passwords, and log out. | `GET /api/auth?action=profile`<br>`PUT /api/auth?action=change-password`<br>`POST /api/auth?action=logout` | Guest, Admin |

## 3. Authentication and Authorization

The backend uses **Bearer Token Authentication** to protect authenticated API requests.
The frontend must follow these requirements:

- Include the authentication token in the `Authorization` header for protected requests.
- Allow guests to access only their own reservations and related payment information.
- Restrict administrator-only operations and endpoints to authenticated administrators.
- Provide appropriate access based on the user's role.
- Handle unauthorized requests and expired authentication tokens.


## 4. Proposed Team Extension Features

The team proposes the following two frontend extensions, subject to confirmation that they do not duplicate existing backend or frontend requirements.

### 4.1 Dark Mode

- Provide a switch between light mode and dark mode.

### 4.2 Printable Payment Receipt

- Provide a print-friendly receipt view.

## 5. Wireframe Plan

The team will design both **desktop and mobile wireframes** to represent the system's user interface and main workflows.

The following pages will be prioritized:

1. Login and Guest Registration
2. Administrator Dashboard
3. Room List, Room Details, and Availability Search
4. Reservation Form and Reservation List
5. Guest Management
6. Payment Details and Printable Receipt
7. User Profile

The wireframes should follow the project's general design requirements and maintain a consistent layout, navigation structure, and user experience across desktop and mobile screens.

## 6. Team Responsibilities

The following table shows the assigned responsibilities for each team member during the planning and design phase.

| Team Member | Responsibilities |
|---|---|
| **Dagim** | Coordinate the page plan; design Login, Guest Registration, and Profile wireframes; coordinate frontend integration. |
| **Estifanos** | Design the Administrator Dashboard and shared navigation wireframes. |
| **Hailu** | Design Rooms, Room Details, Availability Search, and Room Types wireframes. |
| **Nathan** | Design Reservations and Guest Management wireframes. |
| **Sudies** | Design Payments and Printable Payment Receipt wireframes. |

## 7. Development Notes
- The frontend must communicate with the existing backend through the provided API endpoints.
- The frontend should not duplicate backend functionality.
- All API requests must follow the backend's expected request methods, parameters, and authentication requirements.
- Desktop and mobile layouts should be responsive.
- Each team member should follow the agreed design requirements when creating their assigned wireframes.
- Integration should maintain consistent navigation, styling, and functionality across all pages.

