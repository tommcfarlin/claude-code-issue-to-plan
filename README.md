# Issue-to-Plan

Turn a GitHub issue into a function-level implementation plan you can hand to Claude and say "build this."

## The Problem

You grab a GitHub issue, paste it into Claude, and say "fix this." Claude starts coding immediately — no questions, no orientation, no plan. It guesses at scope, invents acceptance criteria, and produces a PR that misses the point. You spend more time correcting the AI than you saved by using it.

Or you do it yourself: you read the issue, scan the codebase, figure out which files are involved, and start coding. But you skip the step where you write down your understanding and verify it. Two hours later, you realize you misread a requirement.

## How It Works

This skill enforces the discipline most developers skip. Given a GitHub issue, it:

1. **Fetches the issue** from GitHub using `gh` CLI
2. **Reads the codebase** to understand where changes will land
3. **States its understanding back to you** — you correct it before it goes further
4. **Asks clarifying questions** one at a time until it's confident in the scope
5. **Checks for linked issues** and lets you decide which ones matter
6. **Produces a plan** — a markdown file with function-level implementation steps

The plan is structured as an executable prompt. Hand it to a new Claude session and it can start building without asking "what do you mean by...?"

## Requirements

- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated
- A checked-out repository as your working directory

## Usage

Give Claude a GitHub issue and ask for a plan:

```
Plan this issue: https://github.com/your-org/your-repo/issues/42
```

Or use org/repo and issue number:

```
Turn your-org/your-repo #42 into an implementation plan
```

Or just say:

```
Issue to plan: #42
```
(Works when you're already in the repo.)

## What Happens

**1. Claude reads the issue and the codebase**, then tells you what it thinks the issue is asking for:

> **What I understand the issue is asking for:**
> The session timeout middleware is failing to refresh tokens for users who have been inactive for 15-30 minutes. The token refresh endpoint exists but isn't being called when the middleware detects an expired token — it goes straight to logout instead.
>
> **Where I think the changes will land:**
> - `src/Middleware/AuthMiddleware.php` — add token refresh check before logout redirect
> - `src/Services/TokenService.php` — the refresh logic exists here, just needs to be called
> - `tests/Middleware/AuthMiddlewareTest.php` — add test for the refresh path
>
> **Acceptance criteria:**
> 1. Users with expired tokens (15-30 min inactive) get a refreshed token instead of being logged out
> 2. Users with tokens expired beyond the refresh window still get logged out
> 3. Token refresh is logged for audit trail

**2. It asks clarifying questions** — one at a time, only what it needs:

> Should the token refresh be silent (transparent to the user) or should the UI show a brief "session refreshed" indicator?

**3. If linked issues exist**, it summarizes them and asks which matter:

> **I found these linked issues:**
> - **#38 — Add audit logging for auth events**: Adds a logging service for auth-related actions
> - **#45 — Rate limit token refresh endpoint**: Prevents abuse of the refresh mechanism
>
> **Which of these should I factor into the plan?**

**4. It produces the plan** — a markdown file saved to your project:

```
plans/42-fix-session-timeout.md
```

The plan has function-level steps like:

> ### Step 1 — Add refresh check in `src/Middleware/AuthMiddleware.php`
>
> **Function:** `AuthMiddleware::handle()`
>
> **What to do:**
> Before the logout redirect on line 67, add a check: if the token is expired but within the refresh window (30 minutes), call `TokenService::refresh()` instead of redirecting to `/logout`.
>
> **Verify:**
> Set a breakpoint or add a log line in the new branch. Hit an authenticated route with an expired token (15 min old). Confirm the refresh path is taken, not the logout path.

## What Gets Created

```
plans/
└── 42-fix-session-timeout.md    # The implementation plan (structured as a prompt)
```

Hand the plan file to a new Claude session:

```
Read plans/42-fix-session-timeout.md and execute the implementation steps.
```

## Installation

Clone the repo directly into your Claude Code skills directory:

```bash
git clone https://github.com/tommcfarlin/claude-code-issue-to-plan.git ~/.claude/skills/issue-to-plan
```

After that, `/issue-to-plan` is available in any Claude Code session.
