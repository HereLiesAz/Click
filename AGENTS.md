## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` lists outcomes by original workflow (Execution: Central or Local). Append `&view=json` to a badge URL for the exact `execution_repository`, `run_id`, `attempt`, `run_url` and, when available, `logs_url`. Append `&view=run` for the stored outcome/log directory or native execution. After cloning a template, verify the badge URL uses the new repository ID and confirm it in JSON when an outcome exists.
- **Logs:** central outcomes and logs live on the original repository's `workflow-outcomes` branch under `runs/<run-id>/<attempt>/` (primary) or `runs/1504479950/<run-id>/<attempt>/` (secondary). Use the JSON or terminal Check Run rather than guessing the path. Concatenate numbered ZIP parts if needed. Local CI logs remain in native Actions. A green hand-off tracker is not a green execution; a pending archive is not missing or failed.
- **Live reporting:** subscribe to the PR (`subscribe_pr_activity`) where available and use [the Worker progress stream](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions) for run/job lifecycle and archive updates. Reconnect with the last sequence; identify runs by execution repository, run ID and attempt. Never put bearer credentials in URLs. Do not poll, sleep, add a reporting workflow, or dispatch a duplicate run just to get results.
- **Execution:** ordinary CI stays in the target repository; the Worker directly dispatches eligible registered central workflows without a runner-bound gateway. The secondary account is CodeQL-only overflow, not another controller; do not copy central secrets or choose an executor in target workflow requests.
- **How automation works here:** workflows are centralized in `HereLiesAz/workflows` (public; you need no access to it and should not ask for it, everything you need is in this section). The files in `.github/workflows/` are trackers that only hand off. The real source lives in the controller's `registry/<repository-id>/`. A Worker (`workflows.hereliesaz.workers.dev`) receives this repo's webhooks, matches them to the registered triggers and dispatches the shared implementation. Results return as commit statuses and Check Runs on the commit. This repo's own CI (one workflow, the only one allowed to stay local; it reports with the `ci-report` action) runs in this repo, and its progress is on the controller's `ci-status` branch under `repositories/<repository-id>.json`.
- **Rules:** you MUST use the generalized workflows. Do not add a new workflow file here to get new automation: sync rejects an unregistered workflow file, and editing a tracker changes nothing that runs. Do not hard-code a repository name, copy a central secret, or choose an executor. At most one local CI per repository.
- **Setting up or changing a workflow:** submit the capability to `HereLiesAz/workflows` (use its "Generalized workflow submission" issue form, or a PR built from `templates/generalized-workflow.yml`). The workflow must declare `# workflow-policy: generalized-v1` and a generic `# workflow-purpose:`, take a required `target_repository` input, parameterize every repository-specific path, branch, package ID and artifact, declare each secret as `# required-secret: NAME | purpose` (reuse names from `policy/workflow-policy.json#secret_catalog`) and start with a `policy_secret_preflight` job. Scripts and composite actions that belong to this project stay here; the central run checks this repo out at the triggering SHA. After it merges, run "Sync repository workflows" (`sync-repository.yml`) for this repo. Full rules: https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_POLICY.md and https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md.
- **Where a failure is:** a central run executes in the controller's Actions (or the overflow `Azcamehere/workflows-overflow`), never here. Read its archived log on `workflow-outcomes` (above) before opening the controller. A failed sync is a `sync-repository` run in the controller.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# Agent Developer Notes for Click

## **MANDATORY PRE-COMMIT REQUIREMENTS**

**WITHOUT EXCEPTION, all of the following conditions MUST be met before committing any changes:**

1.  **Complete Code Review:** The AI MUST request and receive a complete code review from a human developer.
2.  **Passing Build and Tests:** The AI MUST run a full build and execute all unit tests. The build MUST succeed, and all tests MUST pass.
3.  **Up-to-Date Documentation:** The AI MUST keep all documents and documentation (`/docs` directory) updated with any changes made to the codebase.

---

This document provides guidance for AI agents and human developers working on the Click application.

## 1. Documentation Index

The `/docs` directory contains a comprehensive set of documents that are an extension of this `AGENTS.md` file and are every bit as important. All agents and developers are required to be familiar with the contents of these documents.

-   `AGENT_GUIDE.md`: A guide for AI agents on how to work with this codebase.
-   `TODO.md`: A list of tasks to be completed.
-   `UI_UX.md`: An overview of the UI/UX design and principles.
-   `auth.md`: Details on authentication and authorization (if any).
-   `conduct.md`: The code of conduct for this project.
-   `data_layer.md`: Information about the data layer, including data sources and models.
-   `fauxpas.md`: A list of common mistakes to avoid.
-   `file_descriptions.md`: Descriptions of all files in the project.
-   `misc.md`: Miscellaneous notes and information.
-   `performance.md`: Performance considerations and guidelines.
-   `screens.md`: A breakdown of all screens in the application.
-   `task_flow.md`: A description of the user task flow.
-   `testing.md`: The testing strategy and guidelines.
-   `workflow.md`: The development workflow.

---

## 2. Project Overview

Click is an Android application that provides alternative methods for triggering the camera shutter using the phone's hardware sensors. It is designed to be a lightweight utility that runs in the background when a camera app is active.

## 3. Architecture

The application's architecture is designed to separate Android framework dependencies from the core business logic. This makes the application more modular, maintainable, and, most importantly, **testable**.

### Key Components

*   **`ClickAccessibilityService`**: This is the main entry point for the background service and the primary point of interaction with the Android framework.
    *   **Responsibilities:**
        *   Detecting when a known camera app is in the foreground using `AccessibilityEvent`s.
        *   Managing the lifecycle of sensor listeners (`SensorManager`).
        *   Displaying and managing the invisible overlay for the fingerprint trigger (`WindowManager`).
        *   Dispatching the final "tap" gesture to the screen (`dispatchGesture`).
    *   **It should NOT contain any complex business logic.** It acts as a bridge, sensing events and delegating the decision-making to the `CameraTriggerHandler`.

*   **`CameraTriggerHandler`**: This is a plain Kotlin class that contains all the business logic for the camera triggers.
    *   **Responsibilities:**
        *   Implementing the logic for the proximity, vibration, and fingerprint triggers.
        *   Managing the state for each trigger (e.g., cooldowns, sensor coverage).
        *   Determining if a given event should result in a picture being taken.
    *   **This class is framework-agnostic.** It should not have any `import android...` statements except for interfaces that are part of the dependency contract (like `SharedPreferences`).

*   **`Clock` interface (`Clock.kt`)**: This interface abstracts away the system clock.
    *   **`SystemClockImpl`**: The production implementation that uses the real `android.os.SystemClock`.
    *   **`TestClock`**: The test implementation that allows for manual time control, making time-dependent tests (like for cooldowns) deterministic and fast.

*   **`MainActivity`**: The main UI of the app. Its primary purpose is to guide the user through enabling the necessary permissions and to allow them to toggle the different trigger features.

## 4. How to Build the Project

This project uses the Gradle wrapper. All commands should be run from the root of the repository.

*   **To build a debug APK:**
    ```bash
    ./gradlew assembleDebug
    ```
    The output APK will be located in `app/build/outputs/apk/debug/`.

*   **To clean the project:**
    ```bash
    ./gradlew clean
    ```

## 5. How to Test the Project

The most important tests are the unit tests for the `CameraTriggerHandler`, as this class contains the core logic.

*   **To run all unit tests:**
    ```bash
    ./gradlew testDebugUnitTest
    ```
    The test report will be generated at `app/build/reports/tests/testDebugUnitTest/index.html`.

**Testing Strategy:** The `CameraTriggerHandlerTest.kt` file demonstrates the correct way to test the logic. It mocks the `SharedPreferences` dependency and injects a controllable `TestClock` to verify the behavior of the handler in isolation, without needing the Android framework.

## 6. Contribution Guidelines

*   **Maintain Separation of Concerns:** Any new trigger logic or complex decision-making should be added to `CameraTriggerHandler`, not the service. The service should only handle interactions with the Android OS.
*   **Write Unit Tests:** All new or modified logic in `CameraTriggerHandler` must be accompanied by unit tests.
*   **Preserve Documentation:** Ensure KDocs are updated for any changes to public or internal methods to keep the codebase clear and maintainable.
