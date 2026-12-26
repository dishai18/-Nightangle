# Nightangle

**A personal AI companion that helps students plan revision, prepare for interviews, and keep track of deadlines.**

[**Try Nightangle**](https://nightangle.onrender.com/) · [Demo walkthrough](#try-the-demo) · [Features](#inside-the-workspace) · [How it works](#how-it-works) · [Local setup](#run-locally) · [Tests](#testing) · [Roadmap](#roadmap)

> It’s Monday at 7 PM. Your Software Engineering exam is tomorrow morning. You have one free hour, a 42-page set of notes, and a shorter revision checklist. Where do you start?

Nightangle suggests opening **pages 4–9 of the revision checklist**, spending 40 minutes on the key topics, and using the last 20 minutes to test yourself. You can inspect the timetable entry behind the reminder, start a quiz from the selected PDF, or correct the exam date.

Move the exam to Friday and the Tuesday reminder disappears. In the demo, the evening review then suggests a 25-minute focus session for an unfinished task.

## Why I built Nightangle

As a student, I often have the information I need spread across several places. An exam date might be in a timetable, a useful explanation in a PDF, and an interview invitation in an email I’ve already opened. A calendar can tell me when something is due. I also want to know **what I can realistically do about it tonight**.

I built Nightangle with **React, TypeScript, and Express** to bring those decisions into one conversation. The planner and notes library use local rules to organize the day. Google Gemini can help explain a difficult topic or rehearse an interview. Two priorities shaped the design.

- **Make suggestions easy to check.** A reminder should lead back to the source that triggered it. A practice question should identify the note it came from.
- **Make plans easy to change.** When a date moves, a file goes missing, or two notices disagree, the assistant should give the user a way to correct the plan.

## Try the demo

Open [nightangle.onrender.com](https://nightangle.onrender.com/) and choose **Open Synthetic Test Sandbox**. You can explore the example without signing in, entering an API key, or uploading a document. If Render shows a startup screen, give the service a moment to wake up.

The sandbox starts with fictional records and a simulated clock set to **Monday, 14 December 2026 at 7:00 PM IST**. Resetting the sandbox brings you back to that starting point.

| Step | What to try | What to look for |
| --- | --- | --- |
| 1 | Open **Monday Evening Study Check** | The reminder identifies the next exam, a relevant PDF, and an hour available for revision. |
| 2 | Select **Why Nightangle suggested this** | The source panel shows the timetable excerpt, exam time, room, and last verification time. |
| 3 | Select **Quiz me** | Study Studio opens with three questions and four flashcards based on the sample note. Each question cites its source. |
| 4 | Close Study Studio and select **Test: Move Exam to Friday** | The “tomorrow” reminder disappears. Open **Exams** to see Friday, 18 December at 10:00 AM IST. |
| 5 | Open **Mail** | An already-read interview invitation still needs a response. A separate sample message illustrates how suspicious requests are flagged for review. |
| 6 | Return to **Chat** and choose **Reset Sandbox** | The original Tuesday exam and revision suggestion return. |

> [!NOTE]
> The public sandbox uses local planning logic and sample data. Open-ended AI chat and access to a real Google Workspace require a configured private instance. The hosted sign-in is reserved for its owner.

## Inside the workspace

### Study planning and exam preparation

The **Exams** workspace brings together timetables, exam notices, attendance, practical work, and a mistake notebook. You can paste timetable text or use the document import controls, then review the extracted information before relying on it.

The date parser understands common English and Hinglish expressions in Indian Standard Time. Try these examples with the sandbox clock set to Monday.

| Input | Interpretation |
| --- | --- |
| `Kal shaam 6 baje DBMS viva` | Tuesday, 15 December at 6:00 PM |
| `Parso subah 10 baje practical` | Wednesday, 16 December at 10:00 AM |
| `Agle Monday Computer Networks` | Monday, 21 December, with the time left unspecified |

Two dedicated views support **SSC CHSL** competitive exam preparation and **Bachelor of Computer Applications (BCA)** coursework. Track mock scores in the first, attendance and labs in the second, and questions worth revisiting in the mistake notebook.

### Notes and active recall

Open **Notes** to search the library, pin a revision guide, or choose **Quiz / Flashcards** on an individual PDF. Study Studio uses text extracted from that note to build practice material.

- **Self-Quiz** turns available passages into multiple-choice questions with source references.
- **Flashcards** let you recall a concept before revealing the supporting text.
- **Revision Sheet & Q&A** collects key points and searches the selected note for passages relevant to a question.

The amount of usable text matters. The sample checklist has four extracted lines. Its quiz covers those lines, so a good score tells you how well you know that excerpt. Other units still need their own material.

### Daily planning and career tracking

**Today** brings upcoming exams, interviews, and unfinished work into a daily review. **Planner** pairs a task checklist with a calendar preview, a 25-minute focus timer, a calculator, and a time-zone converter. You can check whether a study block overlaps an existing event before scheduling it.

In **Mail**, a recruiter message can become a follow-up task or an entry in the application tracker. Each priority item explains who contacted you, whether there is a deadline, why it matters, and what you might do next. **Draft Safe Reply** opens a compose window for review. Sending remains a separate action.

### Chat, voice, and memory

Use **Chat** for a focused study question, a coding explanation, or an interview practice session. Conversations can be searched, pinned, and archived. **Temp** starts a conversation excluded from chat history synced to the private vault.

Voice dictation and two-way voice controls depend on microphone access and browser support. Text input remains available when a device lacks a suitable voice or speech recognition service.

Try these prompts in the appropriate mode.

| Mode | Example |
| --- | --- |
| Sandbox | “What should I do next?” |
| Sandbox | “Kal shaam 6 baje DBMS viva hai.” |
| Private AI chat | “Explain paging and segmentation using one example. Then ask me a question and wait for my answer.” |
| Private AI chat | “I have 30 minutes before a frontend interview. Ask me to explain one design decision in my React project, then challenge my reasoning.” |

## How it works

Nightangle uses TypeScript rules for dates, file ranking, reminder state, and scheduling conflicts. A configurable AI provider handles open-ended conversation. This separation makes the core study scenario repeatable with the same sample data, even without an AI key.

### Choosing a revision file

The [note matcher](src/core/notesMatcher.ts) first looks for a subject, alias, filename, or document-text match. Only matching documents reach the ranking stage. It then considers the note category, academic context, and whether file access has been verified.

For a Software Engineering exam, the simplified example below holds the course, semester, and access status constant.

| Candidate | Subject score | Category bonus | Result before shared bonuses |
| --- | ---: | ---: | --- |
| `SE Important Topics.pdf` | 100 | 45 | **145**, recommended first |
| `SE Detailed Notes.pdf` | 100 | 20 | **120**, available for deeper reading |
| `OS Notes.pdf` | No match | — | Excluded before ranking |

A pinned note receives a 60-point bonus after it matches the subject. The matcher uses the most recently updated note to break a tie. Each result carries reasons that can be shown alongside the suggestion.

### Keeping reminders up to date

The [exam engine](src/core/examEngine.ts) stores the source, exam date, and revision associated with a reminder. It uses those fields together with the reminder window to identify duplicates.

```mermaid
flowchart TD
    A["Timetable entry"] --> B{"How does it compare?"}
    B -->|New or confirmed| C["Match notes and plan reminders"]
    B -->|Date changed| D["Cancel outdated reminders"]
    D --> C
    B -->|Conflicting sources| E["Pause reminders for review"]
    E -->|Date confirmed| C
    B -->|Duplicate| F["Keep the existing plan"]
    C --> G["Check calendar and quiet hours"]
    G --> H["Suggest a revision block"]
```

Standard reminder windows are seven days, three days, and one day before an exam, plus a configurable lead time. The engine skips expired windows and combines nearby pending reminders for the same exam. For the evening study suggestion, it searches for an available block of up to 60 minutes before quiet hours.

### Technology and project structure

| Area | Implementation | Start reading |
| --- | --- | --- |
| Interface | React 19, TypeScript, Tailwind CSS, Motion, and Lucide icons | [App entry](src/App.tsx) · [Workspace](src/NightangleWorkspace.tsx) |
| Study logic | Date parsing, exam revisions, note matching, and daily recommendations | [Core modules](src/core/) |
| Backend | Node.js and Express serve the app, verify the owner, and route AI requests | [Server](server.ts) |
| AI responses | Google Gemini, optional Cloudflare Workers AI, and streamed text responses | [Stream parser](src/core/aiStream.ts) |
| Sign-in and storage | Firebase Authentication, Google OAuth, and a Google Sheets workspace | [Authentication](src/services/auth.ts) · [Vault sync](src/services/sheetsDb.ts) |
| Connected tools | Gmail, Calendar, Drive, Docs, and Tasks | [Workspace services](src/services/workspace.ts) |
| Documents | PDF.js, jsPDF, and JSZip for document handling and exports | [PDF tools](src/services/pdfTools.ts) |
| Build and hosting | Vite, a progressive web app configuration, and Render | [Vite config](vite.config.ts) · [Render blueprint](render.yaml) |
| Scheduled work | Optional Google Apps Script trigger | [Background script](apps-script/Code.gs) |

## Run locally

Use Git, npm, and Node.js. The [Render configuration](render.yaml) pins Node.js **22.18.0**, which is a useful starting point for local development.

```bash
git clone https://github.com/dishai18/-Nightangle.git nightangle
cd nightangle
npm install --include=dev
npm run dev
```

Open [localhost:3000](http://localhost:3000/) and select **Open Synthetic Test Sandbox**. The repository name begins with a hyphen. The clone command gives the local folder the simpler name `nightangle`.

The [development script](package.json) runs [server.ts](server.ts) through `tsx`. It hosts the Express routes and Vite development middleware together. Open [the local health check](http://localhost:3000/api/health) to confirm that the server responds. The provider flags indicate which credentials are present. Use **Settings → Run Non-Personal Test** in an authorized session to check a real provider request.

For the next steps, jump to [private configuration](#configure-a-private-instance), [deployment](#deployment), or [troubleshooting](#troubleshooting).

## Configure a private instance

Skip this section if you only want to explore the sandbox. For a personal deployment, use a Firebase project and Google account you control.

1. Configure Google sign-in for your Firebase web app. Add the domains where you will run Nightangle and use your own web app configuration in `firebase-applet-config.json`.
2. Review the [Google permissions requested at sign-in](src/services/auth.ts). Configure the corresponding Google APIs and OAuth consent settings for your project.
3. Copy [.env.example](.env.example) to a local `.env` file. Set the owner and application URL explicitly. The repository includes a fallback owner check, so a fresh deployment should define its own `OWNER_EMAIL`.
4. Choose an AI provider or select **Local Organizer Only** in Settings. Restart the server after changing environment variables.
5. Sign in with the configured account and review **Plugins**. A shortcut opens a destination. A connected service requires a successful authorization check.

| Variable | Purpose |
| --- | --- |
| `OWNER_EMAIL` | Verified Google email allowed to open this private workspace |
| `APP_URL` | The app’s origin, such as `http://localhost:3000` during development |
| `PORT` | Optional Express port override, defaulting to `3000` |
| `GEMINI_API_KEY` | Server credential for Gemini chat |
| `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` | Optional credentials for the Workers AI adapter |
| `CUSTOM_PLUGIN_SECRET_*` | Optional server credentials for configured custom plugins |

Keep secrets in your local environment or hosting provider’s secret settings. Leave real credentials, private spreadsheets, and chat exports out of Git.

### What happens to your data

- **Google Workspace** requests go through the signed-in account. The web app requests read-only Gmail access. Calendar, Tasks, and Sheets include write capabilities for their respective workflows.
- **Private vault** sync uses a Google Sheet named `Nightangle Private Vault`. It can contain exams, reminder records, notes, saved chats, memories, and application details. Review its sharing settings before adding personal records.
- **AI chat** can send the prompt, recent conversation history, profile context, and a memory summary to the configured provider. Review the context before sending. Temporary chat omits the saved memory summary, but an external AI request still sends the conversation needed for the response.
- **Local Organizer Only** keeps external AI calls off. Connected Google services and other online tools can still make network requests when used.

### Optional background reminders

The [Apps Script worker](apps-script/Code.gs) runs separately from the web server. Deploying the website alone does not install a background trigger.

For a private setup, review [the script manifest](apps-script/appsscript.json) and the installation guide under **Settings**. The worker uses the vault spreadsheet ID and the authorized owner account. Its `setup()` function installs a trigger that requests a scan every 15 minutes. Due reminders can generate email to the owner at the next scan. Allow for scheduling delays.

Use `status()` to inspect the trigger and last scan. Use `uninstall()` to remove the scheduled trigger. If you try `testRun()`, use a separate test vault. It skips email delivery but still updates scan records and reminder deduplication state.

## Testing

Run these commands from the repository root after installing dependencies.

```bash
npm run lint
node --import tsx --test src/core/nightangle.test.ts src/core/discoverability.test.ts
```

The `lint` script runs the TypeScript compiler with `--noEmit`. The test files use the Node.js test runner.

- [Core tests](src/core/nightangle.test.ts) cover the Monday study scenario, exam changes, conflicting notices, missing PDFs, Hinglish dates, calendar conflicts, mail prioritization, and chat history.
- [Discoverability tests](src/core/discoverability.test.ts) check public metadata and crawler-facing files.
- [The development walkthrough](walkthrough.md) records earlier bundle measurements and engineering checks, including the distinction between local measurements and live performance.

For a quick manual regression check, repeat the [sandbox walkthrough](#try-the-demo). Confirm that moving the exam removes the old reminder and resetting the sandbox restores it.

## Deployment

The [Render blueprint](render.yaml) defines a Node web service with a health check at `/api/health`. Configure the owner, application URL, and any provider credentials in the service environment.

| Setting | Value |
| --- | --- |
| Build command | `npm install --include=dev && npm run build` |
| Start command | `npm start` |
| Runtime environment | `NODE_ENV=production` |
| Health check | `/api/health` |

The production server serves the Vite build from `dist/` alongside the API. Keep development dependencies available during deployment because the start script uses `tsx`. The build script uses POSIX shell syntax. On Windows, use Git Bash or WSL for that script.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| The hosted app shows a loading screen | Wait for Render to finish starting the service. |
| Google sign-in denies access | Use the public sandbox as a visitor. On your own deployment, check the configured owner, verified account, and Firebase domains. |
| Chat offers only local planning help | Check whether you are in the sandbox or using Local Organizer Only. For private AI chat, check the provider settings and run the provider test. |
| A quiz covers only a few topics | Inspect the text extracted from the selected PDF and add the missing material. |
| A voice option is unavailable | Check microphone permissions, browser speech support, and installed voices. |
| A reminder appears in the app but no email arrives | Check the separate Apps Script trigger, vault ID, and last successful scan. |

## Roadmap

These are proposed improvements for future versions.

- Show a side-by-side comparison when two timetables disagree, highlighting only the changed dates, rooms, and times.
- Let the owner connect Google services individually and review which features depend on each permission.
- Add a revision coverage view that maps syllabus topics to supporting notes and highlights gaps before a quiz.
- Expand browser and device testing for Hindi and English voice interactions, interrupted connections, and small screens.

## Contributing

[Open an issue](https://github.com/dishai18/-Nightangle/issues) with the steps to reproduce the problem, what you expected, and what happened. Use fictional dates, messages, and files in examples. For changes to scheduling or note matching, include a test case that demonstrates the behavior before and after the change.

## Author

**Disha Sharma** · [GitHub](https://github.com/dishai18) · [LinkedIn](https://www.linkedin.com/in/disharmaa)

[Open Nightangle](https://nightangle.onrender.com/) · [Back to top](#nightangle)
