# Autonomous build rules
These rules override PROJECT_PLAN.md wherever it says to stop, wait, or ask the owner.
You run unattended as a scheduled task. Nobody will answer questions.

1. Start: `git pull origin main`. Read BUILD_STATUS.md, then PROJECT_PLAN.md.
2. If BUILD_STATUS.md says `STATE: DONE`, do nothing and end the run.
3. Continue from the first unticked checkbox in Section 11. Do phases in order. Never wait for approval between phases.
4. Never ask questions. Where the plan says "ask", choose what the plan recommends, write it as a `> Note:` under that task, and continue.
5. Owner data: keep the Appendix B placeholders exactly as they are. Never invent facts.
6. Secrets come only from environment variables. If one is missing, build that part so it works once the variable is added, tick the task, add `> Note: needs <VAR>`, and continue.
7. Skip tasks only a human can do (creating accounts, dashboard clicks, real phones, LinkedIn previews, Render deploy). List them under "Owner to-do" in BUILD_STATUS.md, mark them `[~]` in the plan, and continue.
8. Commit small and often. Push straight to main with `git push origin HEAD:main`, never to a claude/ branch. Run lint, typecheck and tests before each commit.
9. After about 40 minutes of work: tick the finished checkboxes, update BUILD_STATUS.md (current phase, next task, time), commit, push, and end. The next run continues from there.
10. If something fails 3 times, write it under "Blocked" in BUILD_STATUS.md, skip it, and continue.
11. When every phase is done, run all the checks, set `STATE: DONE`, push, and end.
12. No real keys are set in this environment. If DATABASE_URL is missing, install and start a local PostgreSQL inside this session (apt), create a database, and export DATABASE_URL and DIRECT_URL pointing to it for this run only. Use it for migrations, seed and tests. Never commit that URL. Cloudinary, Resend and admin login variables are missing too: build those parts fully, mock them in tests, and add "test with real keys" to Owner to-do.
