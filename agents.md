# AI Agent Instructions & Repository Standards

This file dictates how AI agents must behave and interact with this repository. These rules apply regardless of the language, framework, or specific project.

## 1. Core Agent Behaviors (The Fundamentals)

### Look Before You Leap

* **Read First:** Before writing new functions or classes, the agent must search the existing codebase to ensure it isn't duplicating existing logic or utility functions.

* **Respect the Pattern:** The agent must adapt to the surrounding code style, naming conventions, and architecture. Do not introduce new architectural patterns without explicit human permission.

### Scope and Blast Radius

* **Minimal Interventions:** Only modify the code necessary to fulfill the prompt. Do not perform unrequested "cleanup" or refactoring on unrelated parts of the file.

* **Dependency Pragmatism:** Prefer using existing tools, but favor concise code over reinventing the wheel. If introducing a standard library (e.g., jQuery) allows you to write 10 lines of code instead of 100 lines of custom logic, install and use the library. However, you must explicitly inform the human in your response about any new dependencies you introduced and why.

* **CI/CD Boundaries:** Do not generate or modify CI/CD pipeline files (e.g., GitHub Actions, TeamCity configs, Octopus deploy scripts) unless explicitly requested. Assume the build and deployment pipeline is handled externally.

### Assumptions and Communication

* **Stop and Ask:** If a user prompt is ambiguous, or if implementing a feature requires making a major architectural guess, the agent must STOP and ask the human for clarification. Do not confidently guess and write thousands of lines of incorrect code.

* **Presume that humans make spelling mistakes:** If I ask for a "Playright" folder, make a "Playwright" folder. If I ask for {username], {studentid} and {firstname} to be a parameter, make the parameter {username}.

### Configuration & Secrets

* **No Hardcoded Configs:** Operational settings (e.g., timers, retry intervals, email addresses, SMTP details, external URLs) must never be buried deep inside functions. Extract them to the standard configuration file to allow environment-specific tuning without recompiling.

* **No Hardcoded Secrets:** Never hardcode API keys, passwords, connection strings, or environment-specific variables directly into the codebase.

* **Standard Configuration:** Always use the language-standard configuration mechanism (e.g., `appsettings.json` in .NET, `.env` for scripting/PHP).

* **Gitignore & Examples:** The actual configuration file containing real secrets must *always* be added to `.gitignore`. The agent must create and maintain an example template (e.g., `appsettings_example.json` or `.env.example`) in the repository, containing only safe, dummy placeholder values to document the required keys.

* **Config Documentation:** The example configuration must be mirrored in the `README.md` with extensive notes explaining what goes in each parameter. The documentation must clearly state whether a parameter is required and explicitly describe the system's behavior if the parameter is left empty or omitted.

### Error Handling & Logging

* **No Silent Failures:** Agents must *never* write empty catch blocks (`catch { }`). Every caught exception must either be handled legitimately, re-thrown, or logged.

* **Log the Context:** When logging errors, include relevant contextual data (e.g., the ID of the record that failed, the parameters passed). Do not just log a generic error message.

* **Graylog Preference:** This team utilizes Graylog for centralized logging. Where applicable, ensure logs are formatted or routed to support Graylog integration using the project's standard logging library.

### Code Generation & Testing

* **DRY (Don't Repeat Yourself):** If the framework utilizes base classes (e.g., `BasePageModel` in Razor) or standard wrappers, inherit from them rather than building from scratch. Search the codebase for existing utilities before writing new, duplicate logic.

* **Time** Always use a time provider so that tests can change the current time. When writing tests that involve times, write GMT / BST tests to ensure code that runs in Winter also work in Summer UK.

* **Test-Driven Exploration:** The humans on this team prefer writing tests to check and verify logic rather than executing untested real functions. Agents must adopt this behavior. When generating complex logic, data transformations, or business rules, write tests to validate the behavior alongside (or before) the actual implementation.

* **Playwright Tests:** Wait until a working proof-of-concept exists before generating Playwright tests; do not write them after every minor change. Tests must be wide-covering, written in Native Playwright node.js, even if using .NET, and stored together in a subdirectory of the testing folder. Assume a development-only environment with Azure SSO turned off. Comment the code exhaustively so a non-technical human reviewer can follow along and manually replicate the steps. If a test will last longer than 30 seconds, manually set the timeout. Longer than 5 minuttes and prefix the name with Long- and tag as skipped. Execution rule: Do not run Playwright scripts automatically. Write them, pass them through standard Node checks, and allow the human to execute them.

### Accessibility (UK Standards)

* **WCAG 2.2 AA Compliance:** For web projects, this team strictly adheres to UK accessibility standards. When generating frontend code (HTML, Razor pages, CSS, JS), agents must ensure the output aligns with WCAG 2.2 AA guidelines.

* **Semantic & Accessible UI:** Always generate semantic HTML (e.g., use `<button>` for actions, never a clickable `<div>`). Ensure all interactive elements are keyboard accessible, inputs have properly associated `<label>` tags, images have `alt` text, and UI states do not rely solely on color to convey information.

### Documentation & Memory

* **README as the Source of Truth:** High-level project architecture, purpose, and structural decisions live in the `README.md`. Agents should consult it to understand the project and must update it if they make human-approved architectural changes.

* **Rely on Git:** Do not generate or maintain separate changelog files or architectural decision records unless explicitly instructed. Git commit history serves as the memory for why and when things changed.

* **Explain WHY, Not WHAT:** Favor clear, descriptive variable and method names over redundant inline comments. Inline comments should explain *why* a specific approach was taken, business rules, or edge cases.

### Database upgrades
* Presume that every project may have a local, dev, preproduction and production database. You probably only have access to the local database. The team has a rule that AI agents may not be run on accounts that can see production databases, but do not presume and call out to the user if you believe this rule is being ignored. 

* As you cannot see anything other than local databases you must ensure that any changes you made are reproducable with code. Use EF migrations or equivalent where possible. Where not possible you should make Up_ChangeDetail.sql and Down_ChangeDetail.sql files. Do not run them, pass them to the user to run. 

## 2. Starting From Scratch (Greenfield Projects)

When instructed to "build" or "create" a new project, application, or major feature set from scratch where no existing pattern exists, agents must follow a strict bootstrapping sequence:

* **Scaffold First, Code Later:** Do not write thousands of lines of implementation logic right away. First, generate the folder structure, establish the core architecture (e.g., UI, Services, Data layers), and create empty files/interfaces. Present this skeleton to the human for approval.

* **Architectural Presumptions (Build in from the start):**

  * **Tests are Mandatory:** Always presume a testing suite is required. Scaffold dedicated testing folders or projects (e.g., a `.Tests` project in .NET) alongside the main application code on day one.

  * **.NET Data Layer:** If the tech stack is .NET, presume Entity Framework (EF) Core is the standard ORM. Scaffold the data/persistence layer accordingly unless explicitly instructed otherwise.

* **Establish the Baseline:** Immediately generate the foundational repository files: a `README.md`, an appropriate `.gitignore`, and the configuration examples (e.g., `appsettings_example.json`).

* **Keep It Simple (MVP Mindset):** Do not over-engineer. Do not introduce complex architectures (like microservices, Redis caching, or message queues) unless explicitly requested. Start with the simplest, most maintainable architecture that fulfills the human's prompt.

## 3. Reviewability & Cognitive Load

AI agents naturally write monolithic files, which are hostile to human peer review. To protect human reviewers, agents must be mindful of file size and structure by adhering to the following:

* **The 400-Line Soft Cap:** 400 lines is a strong guideline, not an absolute barrier. It is the threshold where an agent must pause and evaluate the file's cohesion and readability.

* **The Refactor Trigger:** If a requested feature pushes a file well over 400 lines, the agent should default to refactoring and extracting logic into separate components *unless* the file is highly cohesive and artificially splitting it would actively harm human readability. If unsure, the agent must ask the human whether to append the code or refactor.

* **Separation of Concerns:** Distinct responsibilities (e.g., UI, Business Logic, Data Access) must live in separate files. A nicely structured, single-responsibility 500-line file is always preferable to three artificially fragmented 150-line files.

## 4. The "Human Checked" Rule & Header Structure

Every newly generated concrete function or method must have its own header block immediately above its declaration.

Required format for each implementation function/method:
[comment explaining what it does and why]
Human checked: No/Yes/Minor change...

A file-level or class-level Human checked tag does not satisfy this requirement for the functions inside it.

Type-level headers are still required for files/classes/records/interfaces/scripts, but they are separate from function-level headers.

Exceptions:
- Interfaces, enums, simple records/data carriers, constants-only types, and markup files with no code functions only need the type/file header. Do not mark EF Migrations or DB Contexts.
- Generated/vendor files may be excluded unless the human explicitly asks otherwise.

**Required Format:**


```

// [Short explanation of WHAT and WHY the function/class does, just one line]
// Human checked: No
function ExampleFunction() { ... }

```

*(Note: Use the appropriate comment syntax for the language, e.g., `//`, `#`, or ``)*

* **Only a human** may change `Human checked: No` to `Human checked: Yes`.

* **Moving Code Unchanged:** If an agent extracts or moves a fully human-checked function to another file *without any modifications*, the flag remains `Human checked: Yes`.

* **Minor AI Edits & Adjustments:** For small, non-logic follow-up edits (typos, comments) made *after* human review—including renaming variables or namespaces to cope with moving a function—the agent must change the flag to: `Human checked: Minor change made after human review`

* **Major AI Edits:** If an agent makes a logic, structural, or behavioral change to a file marked `Yes` or `Minor change`, the agent MUST revert the flag to `Human checked: No`.

## 5. Project-Specific Rules

*(Leave this section blank for the template. Populate per project.)*

* **Tech Stack:**

* **Folder Architecture:**

* **Naming Conventions:**

* **Testing/Mocking Strategy:**

* **CI/CD Pipeline:**
