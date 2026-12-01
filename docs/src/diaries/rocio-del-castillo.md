# Work diary · Rocío del Castillo

> Student: **Rocío del Castillo** (`relentedeaso@gmail.com`, `Rocdel@taltech.ee`)  
> Repository: `ite4120-vessel-and-license-register`  
> Component: **Vessel and License Register** (`vessels`)

This diary tracks development hours, interactions with the AI assistant, mistakes/deviations encountered, and how they were corrected, as required by the course workflow (Section 6 of [Development workflow](../development-workflow.md)).

---

## Log Entries

### Entry 1: GitHub Onboarding, Class Recording Review & VS Code Setup

* **Date**: 2026-11-19
* **Duration**: 5.0 hours
* **Target Milestone**: Session 1 — Onboarding, Git & GitHub workflow, access setup, and Visual Studio Code integration.

#### 1. What was done
1. **Course & GitHub Self-Study**:
   * Rewatched the 2nd class recording session to review the course architecture, specification-first workflow, and database layer expectations.
   * Watched approximately 3 hours of YouTube tutorials on Git and GitHub fundamentals (repositories, cloning, branching, commits, and pull requests) to get comfortable with version control before modifying project files.
2. **Peer-Assisted Environment & VS Code Setup**:
   * Worked alongside classmate and groupmate **Aleksandr Anchimiuk**, who walked through unfamiliar technical and Git concepts.
   * Configured repository access requirements, installed initial prerequisite software, and set up the workspace in Visual Studio Code so the project opened cleanly and was ready for development.

#### 2. What I asked the AI agent
* N/A — This onboarding session was completed through class recordings, video tutorials, and direct peer mentoring before starting work with the AI coding extension.

#### 3. What the agent got wrong / Pitfalls encountered
* **Initial GitHub & environment learning curve**: Navigating repository permissions, branching conventions, and multi-layer project tooling in VS Code required hands-on walkthroughs before starting autonomous implementation.

#### 4. How it was corrected
* Combined the class recording review and GitHub tutorials with direct assistance from Aleksandr to verify access, understand the project structure, and establish a working VS Code setup.

---

### Entry 2: Prompt Engineering & Vessel/License Database Layer Design and Implementation

* **Date**: 2026-11-21
* **Duration**: 5.0 hours
* **Target Milestone**: Session 2 — PostgreSQL schema, Liquibase migrations, domain models, and Data Access Layer (DAL) repositories.

#### 1. What was done
1. **Prompt Design (Gemini Web Chat)**:
   * Requested a structured prompt tailored for using the Antigravity extension in Visual Studio Code against the existing repository specifications.
   * Prepared a 3-phase prompt enforcing: (1) full repository exploration before coding, (2) a confirmation gate with an ER model and explicit technical decisions, and (3) strict implementation of schemas, migrations, DAL repositories, and maritime demo data with no silent assumptions.
2. **Repository Exploration & Database Design Plan (Phase 1 & 2 — Antigravity)**:
   * Scanned [VESSELS.01-vessel-register.md](../specifications/VESSELS.01-vessel-register.md), [VESSELS-US-001](../user-stories/VESSELS-US-001.md) through [VESSELS-US-004](../user-stories/VESSELS-US-004.md), [database.md](../manuals/database.md), [liquibase-guide.md](../liquibase-guide.md), `scripts/check_changesets.py`, and `AGENTS.md`.
   * Designed the 5-table relational schema under `vessels`: 2 reference catalogs (`vessel_type`, `retirement_reason`) and 3 business tables (`vessel`, `license`, `vessel_ownership`).
   * Aligned technical choices with platform rules before implementation: `core.seq_id` (`bigint`) instead of UUIDs, trigger-managed `sys_*` audit columns via `core.create_table_metadata()`, `ON DELETE RESTRICT` referential integrity, partial unique indexes for soft-delete registry code reuse (`where sys_status = 'A'`) and single active ownership (`where owned_until is null`), and dynamic derivation of license `effectiveStatus`.
3. **Liquibase Migrations & Maritime Seed Data (Phase 3 — Antigravity)**:
   * Created `backend/src/main/resources/vessels/db/changelog/vessels/`:
     * `vessels-schema.sql` (`vessels` schema).
     * `01-vessel-type.sql` and `02-retirement-reason.sql` (natural-key reference tables and convergent `ON CONFLICT DO NOTHING` seeds).
     * `03-vessel.sql`, `04-license.sql`, and `05-vessel-ownership.sql` (business tables, `CHECK` constraints, audit triggers, and partial indexes).
     * `90-demo-data.sql` (`context:demo` sample maritime vessels, multi-period ownership history, and licenses across all effective statuses).
     * `changelog.xml`, registered via `<include>` in the master changelog (`animals/db/changelog/changelog.xml`).
   * Verified all 13 changelogs with `python3 scripts/check_changesets.py` (0 formatting or grammar violations).
4. **Domain Models, DTOs & DAL Repositories**:
   * Created entity models in `ee.taltech.ite4120.vessels.model`: `Vessel`, `License`, `VesselOwnership`, `VesselType`, `RetirementReason`, and `LicenseEffectiveStatus`.
   * Created query and view DTOs in `ee.taltech.ite4120.vessels.dto`: `VesselQueryParams`, `ExpiringLicenseQueryParams`, and `ExpiringLicenseView`.
   * Implemented `VesselRepository`, `LicenseRepository`, and `VesselOwnershipRepository` extending `BaseRepository` with `PgBeanProcessor` and `SqlBuilder`.

#### 2. What I asked the AI agent
* **Gemini Web Chat**: *"Provide a prompt for using Antigravity as an extension in Visual Studio Code, given that I have already added a GitHub repository containing the specifications and key documents for building the database layer of our solution—a Vessel and License Register."*
* **Antigravity Extension**: Pasted the 3-phase Database Architect & Senior Backend Developer prompt to scan the repository, produce the ER model and implementation plan, wait for confirmation, and implement the database layer, followed by *"Confirmed"* to authorize Phase 3.

#### 3. What the agent got wrong / Pitfalls encountered
* **Generic prompt assumptions vs. Helex platform idioms**: The initial prompt generated by Gemini Web suggested checking for generic ORMs, UUID primary keys, and manual `created_at`/`updated_at` audit columns, whereas this project strictly uses `core.seq_id` (`bigint`), database-trigger-managed `sys_*` columns, `BaseRepository`/`SqlBuilder` (JDBC) instead of an ORM, and Liquibase formatted-SQL.

#### 4. How it was corrected
* During Phase 2 (before writing any code), the agent surfaced the project-specific conventions from `AGENTS.md` and `database.md`, replaced UUIDs/ORMs/manual timestamps with the Helex platform patterns, resolved ambiguities (`license_type` and dynamic validity derivation), and waited for explicit user confirmation before generating files.

---

### Entry 3: Build Toolchain Integration, GitHub Packages Setup & Repository Debugging

* **Date**: 2026-11-22
* **Duration**: 4.0 hours
* **Target Milestone**: Session 3 Prep — Toolchain setup (JDK 25, GitHub Packages credentials) and resolving Java compilation errors in the database layer.

#### 1. What was done
1. **Diagnostics of Database Layer Compilation Errors (Antigravity)**:
   * Investigated all errors reported in the VS Code "Problems" panel after generating the database layer (`org.helex cannot be resolved`, `BaseRepository`, `PgBeanProcessor`, `QueryResult`, `SqlBuilder`, and `ApiClientException` unresolved across controllers and repositories).
   * Identified two missing environment prerequisites: (a) no local JDK 25 runtime installed (`Unable to locate a Java Runtime`), and (b) missing GitHub Packages `read:packages` credentials needed by `backend/settings.gradle.kts` to download `org.helex.emr:*` artifacts.
2. **Toolchain & GitHub Packages Token Integration (Gemini Web Chat + Antigravity)**:
   * Generated a classic GitHub Personal Access Token with `read:packages` scope.
   * Consulted Gemini Web on where to paste the token in Visual Studio Code; confirmed that credentials do not go into VS Code settings, but into the global configuration of the Java build tool (`~/.m2/settings.xml` for Maven or `~/.gradle/gradle.properties` for Gradle).
   * Identified that this backend uses Gradle (`backend/build.gradle.kts` and `backend/settings.gradle.kts`), which reads `gpr.user` and `gpr.key`.
   * Installed and registered required software (JDK 25 / Homebrew toolchain via `scripts/setup-tools.sh`) and placed `gpr.user` and `gpr.key` in global `~/.gradle/gradle.properties` so Gradle could download the Helex packages cleanly.
3. **Repository Bug Fixes (`VesselRepository` & `LicenseRepository`)**:
   * Audited `SqlBuilder` parameter chaining in `VesselRepository` and `LicenseRepository`.
   * Investigated and resolved the remaining compilation error in `LicenseRepository.searchExpiring` (`QueryResult.getItems()`).

#### 2. What I asked the AI agent
* **Antigravity Extension**:
  * *"Can you check all the problems?"* (after the database layer creation)
  * *"Check the last `LicenseRepository` problem."*
* **Gemini Web Chat**:
  * *"To fix the errors that appear after running the Java code, I'm told that one of the steps is to configure the `read:packages` credentials. I've already done this by generating a token, and I have the link—but what am I supposed to do with it? Where do I paste it in Visual Studio Code?"*

#### 3. What the agent got wrong / Pitfalls encountered
* **Non-existent `QueryResult.getItems()` method**: In `LicenseRepository.searchExpiring`, the agent initially called `result.getItems()` on Helex's `QueryResult<ExpiringLicenseView>`, whereas the platform class exposes `getData()`, causing a compilation error on line 92.
* **`SqlBuilder` constructor mismatch**: In `VesselRepository` and `LicenseRepository`, the agent initially passed bind parameters directly into `new SqlBuilder(sql, param)` instead of chaining `sb.append(sql, param)`.
* **Credential placement & secret exposure risk**: The `gpr.user` and `gpr.key` credentials were initially placed inside the repository-tracked `backend/gradle.properties` file instead of the user-level `~/.gradle/gradle.properties`, creating a risk of committing a personal GitHub token.
* **Missing local runtime & dependencies**: Until JDK 25 was installed/linked and `~/.gradle/gradle.properties` was configured, the Java Language Server could not resolve `org.helex.*` packages (`backend/bin/` contained `Unresolved compilation problems`).

#### 4. How it was corrected
* **Fixed `LicenseRepository`**: Refactored `listExpiring(...)` to compute `LicenseEffectiveStatus.derive(...)` on each `ExpiringLicenseView` item before returning the list to `query(...)`, eliminating the invalid `result.getItems()` call.
* **Fixed `SqlBuilder` calls**: Updated `VesselRepository` and `LicenseRepository` to instantiate `SqlBuilder` with SQL text and append parameters via `sb.append(..., param)`.
* **Secured Gradle credentials & installed JDK 25**: Moved `gpr.user` and `gpr.key` into `~/.gradle/gradle.properties` (following Gemini Web's Option B for Gradle), reverted `backend/gradle.properties` so no secret remained in the repository, installed JDK 25, and refreshed the Java/Gradle workspace so dependencies downloaded and compiled cleanly.

---

### Time Summary

| Milestone / Task | Date | Hours |
| :--- | :--- | :--- |
| Session 1: Class 2 recording review, GitHub tutorials, peer-assisted VS Code & environment setup | 2026-11-19 | 5.0 h |
| Session 2: Prompt engineering, schema design, Liquibase migrations, models & DAL repositories | 2026-11-21 | 5.0 h |
| Session 3 Prep: JDK 25 setup, GitHub Packages Gradle config, `SqlBuilder` & `LicenseRepository` fixes | 2026-11-22 | 4.0 h |
| **Total** | | **14.0 h** |
