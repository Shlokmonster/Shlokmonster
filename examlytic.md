<p align="center">
  <a href="https://examlyticmain.netlify.app/"><picture><source media="(max-width: 600px)" srcset="./assets/v5/examlytic-mobile.svg" /><img src="./assets/v5/examlytic.svg" alt="Examlytic, online exams with live AI proctoring" width="100%" /></picture></a>
</p>

# How Examlytic works

Examlytic runs online exams with live proctoring. The source is private, so this page covers how the pieces fit together.

| Part | What it does | Built with |
| --- | --- | --- |
| Exam rules | Enforces a single attempt per student on the server, not in the browser | PostgreSQL with row-level security, Deno edge functions |
| Vision | Checks the webcam feed and flags violations | FastAPI, OpenCV |
| Live proctoring | Streams students to the proctor | LiveKit |
| Grading | Helps grade answers | Groq |
| Interface | Exam screen for students, review dashboard for admins | React 19 |

## Design choices

- **The server decides.** Attempts are checked in the database, so refreshing or editing the page doesn't buy a second try.
- **Saving doesn't wait for uploads.** Answers are saved separately from recordings, so a slow upload can't hold up a submission.
- **People make the final call.** Violations go to an admin review screen.

[See it live](https://examlyticmain.netlify.app/) · [Back to my profile](https://github.com/Shlokmonster)
