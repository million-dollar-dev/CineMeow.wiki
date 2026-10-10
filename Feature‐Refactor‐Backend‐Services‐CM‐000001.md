# Feature: Refactor Backend Services into a Parent Module

## 1. Overview

### 1.1 Purpose

Refactor the CineMeow backend project structure by grouping core business-domain services under a parent Maven module named `core`.

The goal is to establish a clear and maintainable module hierarchy, simplify project organization, and prepare the backend for future development and integration.

### 1.2 Background

Previously, backend services were organized as separate projects and could be started independently.

As the project grows, maintaining multiple project structures and configurations becomes more difficult.

This refactoring will consolidate the backend source code into a single repository with a Maven multi-module structure.

### 1.3 Target Structure

The target project structure is:

    project/
    ├── pom.xml
    ├── frontend/
    │   ├── admin/
    │   └── client/
    └── backend/
        ├── pom.xml
        ├── api-gateway/
        ├── auth/
        ├── core/
        │   ├── pom.xml
        │   ├── profile/
        │   ├── movie/
        │   ├── cinema/
        │   ├── showtime/
        │   └── promotion/
        ├── booking/
        ├── payment/
        └── notification/

The `core` module will group the following business-domain modules:

- `profile`
- `movie`
- `cinema`
- `showtime`
- `promotion`

Other backend modules will remain at the `backend` level.

## 2. Goals

- Organize core business-domain services under the `core` parent module.
- Consolidate backend projects into a single repository.
- Establish a consistent Maven multi-module structure.
- Centralize common Maven configuration where appropriate.
- Preserve existing business logic and functionality during refactoring.
- Make the backend easier to maintain, build, test, and extend.

## 3. Scope

### 3.1 In Scope

- Review the existing Maven configuration of each backend service.
- Reorganize source code into the target directory structure.
- Configure the root, backend, and core Maven POM files.
- Configure the child modules under `core`.
- Update Maven dependencies and module references.
- Resolve compilation and dependency issues caused by refactoring.
- Verify that the backend builds successfully from the intended project directory.
- Document the resulting module structure and build process.

### 3.2 Out of Scope

- Implementing new business features.
- Changing existing business rules or API behavior.
- Redesigning the database schema.
- Rewriting business logic unless required to resolve migration issues.
- Introducing new infrastructure such as Kubernetes or Helm.

Changes to application startup, service communication, deployment, and port configuration must be explicitly included in the scope if they are expected to be completed by this feature.

## 4. Module Responsibilities

### 4.1 Root Module

Location: `project/pom.xml`

Responsibilities:

- Define the overall Maven project structure.
- Provide common project-level configuration where appropriate.
- Coordinate the project build where applicable.

### 4.2 Backend Parent Module

Location: `backend/pom.xml`

Responsibilities:

- Aggregate backend modules.
- Manage common backend dependency versions and build configuration where appropriate.
- Define the relationship between `core` and other backend modules.

### 4.3 Core Parent Module

Location: `backend/core/pom.xml`

Responsibilities:

- Aggregate the `profile`, `movie`, `cinema`, `showtime`, and `promotion` modules.
- Manage common Maven configuration for child modules where appropriate.
- Organize the core business-domain module hierarchy.

The `core` module is a Maven parent and aggregator. It is not intended to be a shared utility library.

### 4.4 Core Child Modules

**Profile Module**

- Manage user profile-related business logic.
- Own profile-specific services, entities, repositories, and APIs where applicable.

**Movie Module**

- Manage movie information and movie-related business logic.
- Own movie-specific services, entities, repositories, and APIs where applicable.

**Cinema Module**

- Manage cinema and auditorium-related business logic.
- Own cinema-specific services, entities, repositories, and APIs where applicable.

**Showtime Module**

- Manage showtime scheduling and related business logic.
- Own showtime-specific services, entities, repositories, and APIs where applicable.

**Promotion Module**

- Manage promotions and discount-related business logic.
- Own promotion-specific services, entities, repositories, and APIs where applicable.

Each child module should retain ownership of its domain logic and related components.

### 4.5 Other Backend Modules

The following modules remain at the `backend` level:

- `api-gateway`
- `auth`
- `booking`
- `payment`
- `notification`

Their dependency and runtime relationships must be verified during refactoring.

## 5. Implementation Plan

### 5.1 Phase 1: Analyze Existing Projects

- [ ] Review the existing structure of each backend service.
- [ ] Identify Maven dependencies and parent POMs.
- [ ] Identify duplicated dependency versions and build configurations.
- [ ] Record existing application entry points and port configurations.
- [ ] Identify dependencies between business domains.
- [ ] Document the current build and startup process.

### 5.2 Phase 2: Establish the Maven Hierarchy

- [ ] Configure the root `pom.xml`.
- [ ] Configure `backend/pom.xml` as the backend parent and aggregator where appropriate.
- [ ] Configure `backend/core/pom.xml` as the parent and aggregator for core modules.
- [ ] Register the five core child modules.
- [ ] Update child POM parent references and artifact coordinates where necessary.
- [ ] Verify module paths and parent-child relationships.
- [ ] Review shared dependency and plugin management.

### 5.3 Phase 3: Migrate and Integrate Modules

- [ ] Move or reorganize source code into the target structure.
- [ ] Update Maven dependencies and internal module references.
- [ ] Resolve duplicate or conflicting dependency versions.
- [ ] Preserve configuration files and required resources.
- [ ] Verify module boundaries and dependency directions.
- [ ] Update build scripts and documentation where necessary.

### 5.4 Phase 4: Build and Verify

- [ ] Run a Maven build from the intended project or backend root.
- [ ] Confirm that all intended modules compile successfully.
- [ ] Run existing unit and integration tests where available.
- [ ] Verify that module-specific resources are packaged correctly.
- [ ] Check that existing APIs and business functionality remain unchanged.
- [ ] Document any remaining startup, port, or deployment changes.

## 6. Architecture Constraints

- The `core` parent module must not become a dumping ground for business logic.
- Each child module must own its domain-specific business logic.
- Circular Maven dependencies between modules must be avoided.
- Cross-module dependencies must be explicit and justified.
- Common Maven configuration should be centralized only when it benefits multiple modules.
- Maven module structure must be documented separately from runtime architecture.
- Existing business behavior should remain unchanged unless a change is explicitly approved.
- Module dependencies must follow a clear and maintainable direction.

**Important:** Grouping services under a Maven parent does not automatically make them run as one application or use a single HTTP port.

If the final goal is to run the backend as one Spring Boot application, an appropriate application entry point and runtime packaging strategy must also be defined.

## 7. Acceptance Criteria

- [ ] All intended backend modules exist in the target repository structure.
- [ ] `core` correctly aggregates the five core business-domain modules.
- [ ] Maven parent references and module declarations are valid.
- [ ] The intended Maven build completes successfully.
- [ ] Existing tests pass, or known failures are documented.
- [ ] No unintended business logic or API behavior changes are introduced.
- [ ] Module dependencies are explicit and have no circular dependency problems.
- [ ] Required resources and configuration files remain available.
- [ ] The build process and module structure are documented.
- [ ] Remaining runtime or deployment work is clearly identified.

## 8. Risks and Considerations

### 8.1 Incorrect Maven Parent References

**Risk:** Child modules may reference the wrong parent POM or use inconsistent artifact coordinates.

**Mitigation:**
- Verify `groupId`, `artifactId`, and `version`.
- Verify relative POM paths.
- Build the project from the intended parent directory.

### 8.2 Missing Dependencies After Moving Modules

**Risk:** Compilation may fail because dependencies or internal module references were not updated.

**Mitigation:**
- Review dependency declarations.
- Update internal module dependencies.
- Build the complete module hierarchy.

### 8.3 Dependency Version Conflicts

**Risk:** Different services may use incompatible versions of the same dependency.

**Mitigation:**
- Review existing dependency versions.
- Centralize dependency management where appropriate.
- Verify compatibility before upgrading dependencies.

### 8.4 Broken Resource or Configuration Paths

**Risk:** Applications may fail to load configuration files or resources after the directory structure changes.

**Mitigation:**
- Verify resource directories.
- Test configuration loading.
- Check packaging and runtime resource paths.

### 8.5 Unintended Business Behavior Changes

**Risk:** Refactoring may accidentally change existing behavior.

**Mitigation:**
- Keep changes focused on project structure and Maven configuration.
- Run existing tests.
- Verify important API flows after migration.

### 8.6 Confusion Between Modules and Running Services

**Risk:** Developers may assume that grouping modules under `core` automatically consolidates runtime execution.

**Mitigation:**
- Document build structure separately from runtime architecture.
- Define application entry points and deployment units explicitly.
- Verify the port configuration and startup process independently.

## 9. Definition of Done

This feature is complete when:

- The backend has the agreed Maven multi-module structure.
- The `core` parent module correctly groups its five child modules.
- Maven parent references and module declarations are valid.
- The intended Maven build succeeds.
- Existing functionality is preserved, or known exceptions are documented.
- Module dependencies are clear and free of circular dependency problems.
- Required resources and configuration files remain available.
- The resulting module structure and build process are documented.
- Any remaining work required to consolidate runtime execution into a single Spring Boot application is explicitly tracked.

The Maven refactoring must not be considered proof that all services run on a single port. That requirement must be verified separately if it is part of the final target architecture.