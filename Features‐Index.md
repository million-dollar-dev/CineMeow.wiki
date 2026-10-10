# CineMeow Features Index

This page is the central index for all CineMeow feature specifications.

Use this page to find feature documentation, track implementation progress, and maintain a consistent overview of the project.

## 1. Backend Features

| Feature | Description | Status |
|---|---|---|
| [Refactor Backend Services](Feature-Refactor-Backend-Services) | Organize backend services into a Maven multi-module structure and group core domains under the `core` parent module. | Planned |
| [Authentication](Feature-Authentication) | Authentication and authorization functionality. | Not Started |
| [User Profile](Feature-User-Profile) | User profile management. | Not Started |

## 2. Movie and Cinema Features

| Feature | Description | Status |
|---|---|---|
| [Movie Management](Feature-Movie-Management) | Manage movie information. | Not Started |
| [Cinema Management](Feature-Cinema-Management) | Manage cinemas and auditoriums. | Not Started |
| [Showtime Management](Feature-Showtime-Management) | Manage movie showtimes and schedules. | Not Started |

## 3. Booking and Payment Features

| Feature | Description | Status |
|---|---|---|
| [Booking](Feature-Booking) | Manage ticket booking and seat selection. | Not Started |
| [Payment](Feature-Payment) | Process payments and track payment status. | Not Started |

## 4. Other Features

| Feature | Description | Status |
|---|---|---|
| [Promotion Management](Feature-Promotion-Management) | Manage promotions and discount rules. | Not Started |
| [Notification](Feature-Notification) | Send booking and payment notifications. | Not Started |

## 5. Status Definitions

- **Planned**: Documented and planned for implementation.
- **In Progress**: Currently being implemented.
- **Completed**: Implementation and verification are complete.
- **Blocked**: Implementation is blocked by a dependency or unresolved issue.
- **Not Started**: Not yet scheduled or started.

## 6. Documentation Guidelines

- Create one Wiki page for each major feature.
- Use the naming convention `Feature-Feature-Name`.
- Include the purpose, scope, implementation plan, acceptance criteria, risks, and definition of done.
- Add each new feature page to this index.
- Update the feature status when implementation progresses.
- Keep detailed implementation tasks and bug reports in GitHub Issues.