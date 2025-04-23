![](https://github.com/Shlobro/Magen-Dvorim-Adom/blob/main/public/images/Architechture.png?raw=true)




# Presentation Layer

The Presentation Layer is the topmost layer of a software architecture responsible for interacting directly with users (both end-users and administrators). It handles user input, renders views, and provides feedback based on application state.

## Responsibilities

- **User Interface Rendering**: Displays visual components such as pages, forms, dashboards, and controls.
- **Input Handling & Validation**: Captures user actions (clicks, form submissions), performs client-side validation, and forwards valid requests to the Business Logic Layer.
- **Navigation & Routing**: Manages page transitions and UI state changes, ensuring users see the correct views based on their actions and roles.
- **Error Display**: Shows errors from validation, authentication failures, or network issues in a user-friendly manner.
- **User Feedback**: Provides success messages, loading indicators, and prompts (e.g., confirmation modals, toast notifications).

## Typical Components

- **Login Page**: Allows users to enter credentials (email/password, phone+OTP) and handles retry, lockout, and network-error scenarios.
- **Homepage / Landing Page**: Public entry point with navigation links to core features (login, inquiry submission).
- **Inquiry Form Page**: A structured form that collects user data and photo attachments, with client-side checks for required fields and file formats.
- **Role-Specific Dashboards**: Customized interfaces for End-Users, Volunteers, Coordinators, and Admins, showing only the features pertinent to the logged-in role.

---

# Data Layer

The Data Layer is responsible for persistent storage, retrieval, and management of all application data. It abstracts away the underlying storage technologies, providing a consistent API for the Business Logic Layer to interact with.

## Responsibilities

- **Data Storage & Retrieval**: Saves and fetches entities such as user profiles, inquiries, feedback, and media metadata.
- **Media Management**: Handles upload, storage, and serving of user-uploaded files (e.g., photos) via a dedicated media service.
- **Data Integrity & Security**: Ensures data is stored securely, with appropriate access controls, encryption, and validation.
- **Backup & Scalability**: Supports backups, replication, and horizontal scaling to handle growing data volumes.

## Typical Components

- **Firebase**
  - Stores structured application data: users, inquiries, volunteer/coordinator profiles, feedback entries.
  - Provides real-time synchronization, authentication services, and role-based access control.

- **Cloudinary**
  - Manages media assets (photos, attachments).
  - Offers on-the-fly transformations, CDN delivery, and secure upload APIs.

## DB Design
![](https://github.com/Shlobro/Magen-Dvorim-Adom/blob/main/public/images/Design.png?raw=true)


---

*This document outlines the key purposes and components of both the Presentation Layer and Data Layer in a three-tier architecture.*
