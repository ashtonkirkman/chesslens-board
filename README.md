# ChessLens Board

A two-person ticket and idea board that stores everything as GitHub Issues in a repo you choose. One static page, no server, no outside scripts.

- Tickets: drag between Backlog, To do, In progress and In review. "Pick up" assigns it to you.
- Completed: a ticket only gets here when a person ticks "Human reviewed" on it. An issue closed by a merged pull request waits in In review until then.
- Rework: leave review comments on a ticket and drag it back to To do (or use "Send back to To do"). It gets a `rework` label and the feedback goes into its AI brief.
- Ideas: quick capture, votes, discussion, and one click to turn an idea into a ticket.
- Every ticket has an AI brief you can copy and paste to a coding assistant.
- Paste or drop screenshots and files on a ticket. They are stored on a `board-attachments` branch of the repo.

Open the page, enter `owner/repo` and a GitHub token. Add `?demo` to the URL to look around without connecting.
