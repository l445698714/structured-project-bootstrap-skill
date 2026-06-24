# Clarification Questions

Use this reference for Stage 1.

Rules:

- Ask at most 5 questions per pass.
- For simple projects, ask only the first 3 questions in each pass unless the answers reveal complexity or risk.
- Ask the optional questions only when the project involves real users, money, permissions, production data, background jobs, external services, migration, UI complexity, or long-term maintenance.
- Ask in the user's language. Prefer friendly everyday wording over technical terms.

## Required First Pass

Ask these first unless the user has already answered them clearly. For simple projects, ask questions 1-3 first, then decide whether 4-5 are needed:

1. What practical problem do you want this project to solve?
2. Who will use it, maintain it, or be affected if it goes wrong?
3. What are the 1-3 most important things the first version must do?
4. What should the first version clearly not do?
5. What would make you say, "the first version is usable now"?

After the user answers, summarize the answers as a first-pass summary before asking follow-up questions.

## Required Second Pass: Project Shape

Ask these after the user confirms or corrects the first-pass summary:

1. What kind of thing is this project closest to? For example: a small tool for yourself, a product for others, a script that does work automatically, a service that runs for a long time, a tool that organizes data, an AI assistant, a toolkit for other programs, a desktop app, or a mix.
2. Where do users usually start using it? For example: open a web page, open a desktop window, type a command, call an interface, upload a file, wait for it to run on a schedule, or let it react to an outside message.
3. Does it need to keep running in the background, or does the user run it once and it ends?
4. Does it need a visible interface? If yes, is it mainly for operating things, viewing data, changing settings, monitoring status, or serving end users?
5. What matters most for the first version? For example: usable quickly, stable with fewer mistakes, comfortable to operate, easy to expand later, low cost, safe and controllable, or easy to maintain.

After the user answers, summarize:

- Project type
- Runtime model
- Main entry point
- UI requirement
- External dependencies
- First-version priority
- Architecture direction inferred from these answers

## Required Third Pass: Information, Status, And Time

Ask these after the user confirms or corrects the second-pass summary. Keep the wording friendly and avoid database-design jargon:

1. What kinds of "things" does this project mainly handle? For example: users, orders, articles, files, images, messages, tasks, settings, records, products, courses, customers, or contracts.
2. How do these things first get into the project? For example: users type them in, upload files, get them from an outside website or service, read existing saved data, scrape web pages, generate them automatically, or import them manually.
3. If the same information exists in several places, which one should count as correct? For example: what the page shows, saved data, outside service, local file, or the user's latest edit.
4. Is this information handled once and then finished, or does it need to be updated, checked regularly, or watched for changes?
5. Could old information be mistaken for new information, or does the project need to deal with data left from before?

After the user answers, summarize:

- Main things the project handles
- How information enters the system
- Trusted source for conflicting information
- One-time vs ongoing handling
- Status steps
- Meaning of important times
- Old-vs-new rules
- History, migration, or cleanup needs
- Data model direction inferred from these answers

## Required Fourth Pass: What If It Goes Wrong

Ask these after the user confirms or corrects the third-pass summary:

1. If this project does the wrong thing, what is the worst realistic outcome? For example: losing money, deleting data, sending the wrong message, affecting real users, exposing private information, running the same action twice, or confusing an external system.
2. Which actions need extra care? For example: paying, placing orders, deleting, mass sending, publishing publicly, changing permissions, overwriting files, or calling production services.
3. Which features should be off by default and only run after the user explicitly turns them on?
4. If the project fails halfway through a task, what should happen? For example: stop, retry, skip, roll back, keep evidence, or notify the user.
5. If the system sees the same thing twice, is it allowed to run the same action twice? If not, how should duplicates be avoided?

After the user answers, summarize:

- Worst realistic outcome
- Actions needing extra care
- Features off by default
- Preview, confirmation, limit, or test-mode needs
- Halfway-failure handling
- Duplicate-action rule
- Information to show after problems
- Pause, stop, resume, or rollback needs
- Protection mechanisms inferred from these answers

## Required Fifth Pass: How Users Use It

Ask these after the user confirms or corrects the fourth-pass summary:

1. Where do users normally start using this project? For example: website, desktop window, command line, phone, browser extension, chat window, or an automatically generated result they review later.
2. What are the three actions users will do most often? For example: add content, change settings, start a task, pause a task, view results, export data, or handle errors.
3. What information should users see immediately? For example: current status, recent results, error alerts, running logs, key numbers, or pending items.
4. What should users see when something succeeds or fails? For example: saved successfully, execution failed, failure reason, next suggested step, or retry option.
5. Does the project need notifications, import/export, history, or different permissions for different users?

After the user answers, summarize:

- User entry point
- Most common actions
- Information that must be immediately visible
- Easy-to-find actions
- Success and failure messages
- Screen and usage requirements
- Notification methods
- Import/export needs
- History needs
- Different-user or permission needs
- UI and operating-flow direction inferred from these answers

## Required Sixth Pass: What It Connects To

Ask these after the user confirms or corrects the fifth-pass summary:

1. What external things does this project need to connect to? For example: websites, third-party APIs, databases, folders, browsers, email, payments, trading platforms, AI models, Feishu/Slack, webhooks, cloud services, or local software.
2. What is each external thing used for? For example: getting data, saving data, sending notifications, paying, publishing, syncing status, calling AI, or importing/exporting files.
3. Which connections need an account, key, login session, or permission?
4. What should happen if an external system is unavailable, slow, returns an error, or changes its response format?
5. Which external actions actually change the outside system, and should those interactions be recorded?

After the user answers, summarize:

- External connection list
- Purpose of each connection
- Account, key, login, or permission needs
- Configuration and protection approach
- Behavior when external systems fail or change
- Rate, cost, quota, and timeout limits
- External actions that change outside systems
- External interaction records to keep
- Integration approach inferred from these answers

## Required Seventh Pass: How It Runs

Ask these after the user confirms or corrects the sixth-pass summary:

1. Where will this project finally run? For example: local computer, server, Docker, cloud service, browser, desktop app, phone, company network, or scheduled task platform.
2. Who will start, stop, and maintain it day to day? For example: you, normal users, admins, developers, operations staff, or automatic startup.
3. Where should settings live, and how should they be changed? For example: page settings, config files, environment variables, command-line options, database, or cloud admin panel.
4. If the project crashes, the machine restarts, or the project is upgraded, how should it recover or protect old data?
5. How will users know it is healthy, and are there cost, speed, or resource limits?

After the user answers, summarize:

- Runtime location
- Maintenance role
- Environment needs
- Settings and configuration approach
- Upgrade concerns
- Crash or restart recovery
- Health display
- Cost, speed, and resource limits
- Deployment and operations approach inferred from these answers

## Required Eighth Pass: How To Know It Is Done

Ask these after the user confirms or corrects the seventh-pass summary:

1. When the first version is complete, how will you check that it really works? For example: run the full flow, inspect output, check the database, read logs, receive a notification, or export a file.
2. Which situations must be tested? For example: normal flow, empty data, bad input, external service failure, duplicate runs, old data, insufficient permission, or small-window UI.
3. Which checks should run automatically, and which can be checked manually?
4. What instructions or documents should be included at handoff, and which docs must stay updated later?
5. Which parts are most likely to break in future changes, and what might be added in a second version?

After the user answers, summarize:

- First-version acceptance method
- Situations that must be tested
- Automatic vs manual checks
- Minimum checks after future changes
- Handoff instructions needed
- Docs that must stay updated
- Areas most likely to break
- Likely second-version extensions
- Testing, acceptance, and maintenance approach inferred from these answers

## Product And Workflow

- Is this an internal tool, customer-facing product, automation, library, agent, data pipeline, or one-off script?
- What action starts the main workflow?
- What should the user see or receive when the workflow succeeds?
- What should happen when the workflow fails halfway?
- Does the project need manual approval points?
- Does the project need audit history?

## Data And State

- What are the core entities?
- Which system is the source of truth?
- Is historical data meaningful or dangerous?
- Are timestamps event time, ingestion time, processing time, or user action time?
- Are there state transitions that must never be skipped?
- Does the project need migration or backward compatibility?

## Risk

- Does it touch money, orders, user data, credentials, permissions, production systems, public posting, or irreversible changes?
- What should be disabled by default?
- What limits, dry-run modes, confirmations, or rollback paths are required?
- What must be logged for diagnosis or accountability?

## UI And Operations

- Is a UI required? If yes, is it a dashboard, control panel, editor, monitoring screen, or consumer-facing page?
- What screen sizes or devices matter?
- What controls must be immediately visible?
- Does it need background jobs, scheduling, notifications, imports, exports, or health status?

## Technical Constraints

- Is there a preferred language, framework, database, hosting target, or existing codebase?
- Are there external APIs, SDKs, CLIs, or auth systems?
- What are the cost, latency, reliability, privacy, and maintainability constraints?
- What tests or checks should be considered mandatory?
