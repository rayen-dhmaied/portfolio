---
title: QuizShip - Live Interactive Quiz Platform
sidebar_position: 4
tags: [Python, Flask, Go, WebSocket, React, TypeScript, Stripe, Claude, LTI, Kubernetes, ArgoCD, Prometheus, Grafana, PostgreSQL, Redis, Celery, k6]
description: Live multiplayer quiz SaaS built as a Go game server and a Python API with a React frontend, Stripe subscriptions, and GitOps deploys on Kubernetes. Load-tested to 30,000 concurrent players on two game pods with zero errors.
---

import Architecture from './images/architecture.svg';

**Live App:** [quizship.com](https://quizship.com)  
**API Docs:** [api.quizship.com/store/docs](https://api.quizship.com/store/docs)  
**Load Test Write-up:** [Load Testing QuizShip's Game Servers and API with k6](/blog/load-testing-quizship-with-k6)

## Overview

### What it is
QuizShip is a live multiplayer quiz platform. A teacher hosts a game, students join from their phones, and a Go server sends each question to every player and tracks answers and scores in real time. Hosts write quizzes in one of six game formats or generate them with Claude. QuizShip also opens from inside a course in a learning management system (LMS) and sends each student's score to that course's gradebook.

I led QuizShip's development at CraftSchoolship and built both backend services, which are my strongest work on the project. The Go service runs the live games, and the Python service runs accounts, billing, quotas, the quiz library, AI generation, and LMS integration. I also worked on the React and TypeScript frontend.

### Why two services
Python's libraries made the product side fast to build, but its support for WebSockets and concurrency is weaker. Go's goroutines (lightweight threads) suit long-lived game sessions, but rebuilding what Flask, SQLAlchemy, and the Stripe SDK provide would have cost months in Go and given users nothing new.

The two services share the secret that signs login tokens (JWTs), so the Go service checks a token's signature itself. Go calls the Python service twice per game, to check the host's plan when the game is created and to save the result when it ends, because the Python service owns plans and results. The plan check also tells Go whether the host's session was revoked, which only the Python service knows, and Go asks the same before it saves an uploaded image.

### Outcome

:::tip[Key Results]
- In a k6 load test on an isolated copy of production, two copies (pods) of the Go game server held 30,000 simulated players with zero errors, and 95% of question deliveries arrived within 13 ms of the host's click, against a 500 ms target. That latency was measured inside the cluster, without the players' own internet connections, and 30,000 was the most the test environment could generate.
- The load tests also found that production was sending every live game to one of its two game pods. After my routing fix, the two pods' CPU stayed within 10% of each other under the same load.
- Gzipping the copy of each live game kept in Redis, and writing it at most every 2 seconds, cut the bytes sent to Redis by 93% in a replayed class. Priced at AWS on-demand rates from the load test's usage, that lowers the estimated cost of 30,000 players from $4.66 to $2.03 an hour.
- Tiered Stripe subscriptions with a metered AI quota. I rebuilt billing to handle late and out-of-order Stripe events, simultaneous requests, refunds, and disputes, and none of the original billing races has recurred in production.
- Quiz generation with Claude from a prompt or a PDF.
- LMS integration through LTI 1.3, the standard LMSs use to open external tools. An LMS administrator can register QuizShip from one link (Dynamic Registration), teachers add it to a course from the LMS's content picker, and each student's score goes to the activity's gradebook column when the game ends. From the gradebook, a teacher can open a student's QuizShip marks for that activity.
- Six game formats, each a separate module on the Go server and the frontend.
- About 2,500 Python tests and a Go suite run under the race detector must pass before CI builds each image.
:::

---

## Architecture

<figure className="diagram">
  <Architecture />
</figure>

:::info[Architecture Overview]
The Python service (Flask) handles auth, billing, content, AI generation, LTI, admin, and Stripe webhooks, and uses Redis for caching, rate limits, and locks. The Go service runs the live games and keeps their snapshots in Redis. Celery workers take background jobs from Redis, write to PostgreSQL, and post grades to LMS gradebooks.
:::

---

## Implementation Highlights

### Backend

- **Live games.** Each game runs as an actor, a single goroutine that owns the game's state and handles player events one at a time from its mailbox, so game code needs no locks. WebSocket heartbeats every 10 seconds drop dead connections, so abandoned games get cleaned up.
- **Game state.** After each burst of player events the game encodes its state, and a panic (Go's unhandled runtime error) rolls the game back to it while the pod keeps running. That state goes to Redis as the game's snapshot, so another pod can take the game over. Snapshots were 62% of the estimated AWS cost at 30,000 players, so they are gzipped and written at most every 2 seconds. A pod that crashes instead of shutting down cleanly can lose up to 2 seconds of play.
- **Results.** Each finished game's result goes into an outbox in Redis, a queue that holds it until the Python service accepts it. Retries back off exponentially, a time-limited claim (lease) stops two pods from posting the same result, and entries that run out of retries move to a dead-letter set. An outage of the Python service delays results and loses none.
- **Grades.** A student who opens a graded activity from their LMS gets a seat, an id for them on that activity, inside the signed pass that lets them into the game, so the Go service never sees their LMS user id. When the game ends, the Python service turns each seat's points into a mark out of 10, where speed doesn't count, and drops any seat from an LMS the host's account doesn't own, so one account's game can't write grades into another's course. A Celery worker posts each mark to the activity's gradebook column through Assignment and Grade Services (AGS), LTI's grade API. Workers claim marks with a 15-minute lease, so two can't send the same mark. A mark the LMS might accept later (after a server error, a rate limit, or no answer) is tried 6 times over about 9 hours, and any other refusal fails at once with the LMS's reason, which the teacher sees with the game's results. If a later game grades the same student before an earlier mark is sent, the earlier one is dropped, so a late send can't put an older score over a newer one.
- **Billing and margins.** Every payment, refund, and dispute goes into a ledger that feeds MRR (monthly recurring revenue), ARPU (average revenue per user), the paid churn rate, and MRR movements split into new, expansion, contraction, and churn. Each AI generation records its tokens and cost, and the admin view shows AI spend per account next to the plan's price, which gives each tier's margin. Plans are cached, and during a Stripe outage feature checks use a cached plan up to 7 days old.
- **Sessions and security.** Signing in gives the page a 15-minute access token and sets a 30-day refresh token in an httpOnly cookie, which the page's scripts can't read. Each refresh replaces the refresh token, and if a replaced one is used again, the session ends, because someone else holds a copy. A password change or reset, a ban, and a deletion end every session of the account, including a sign-in made while the change was being saved. Emailed links are stored only as hashes, and the signup form doesn't reveal which emails have an account. Auth, billing, and AI routes are rate limited, and wrong passwords are also limited per account. LTI 1.3 launches verify the LMS's signed ID token against its published signing keys (JWKS), fetched only from public HTTPS hosts to block server-side request forgery (SSRF). The tokens a launch hands out go in the URL fragment, which browsers don't send to the server, so they never reach server logs.
- **Delivery.** Helm packages both services and the Celery workers, ArgoCD keeps the cluster in sync with Git (GitOps), and CI builds each image only after its tests pass. Prometheus and Grafana alert on latency, error rate, uptime, and stuck background jobs.

### Frontend

- **Game modules.** The frontend is React 19 and TypeScript, built with Vite. Each of the six game formats is a module with its own editor, host screen, player screen, and results view. Each part loads the first time it's used, so the dashboard doesn't download every format's editor just to list the formats.
- **Real-time client.** One React hook manages the WebSocket connection for every format. It retries a dropped connection with capped backoff, keeps retrying longer on close code 1001, which the Go server sends when a pod shuts down for a deploy, and stops on 1000, which it sends when the game ends.

---

## Key Challenges & Solutions

### Challenge 1: Adding New Game Formats Without Rewriting Every Page

**Problem:** The first version assumed one game format. A second would have meant if/else branches across the authoring page, the host screen, the player view, the LTI flow, and the dashboard, and more branches for every format after it.

**Solution:** I moved everything specific to a format behind a contract interface and a registry keyed by `kind` (the format's id), with sub-contracts for authoring, hosting, and playing. Pages look up the format in the registry instead of branching on string literals. For LMS launches that don't specify a `kind`, the frontend asks each registered contract whether it recognizes the launch data. The Go server does the same with a `game.Type` interface, so its room, snapshot, and result code never branch on `kind`.

:::success[Result]
On both the frontend and the Go server, a new format is one directory with one contract and one registration. The second format shipped without changes to the host, play, or dashboard pages, and each later format was added the same way.
:::

---

### Challenge 2: Scaling a Stateful WebSocket Server Behind a Stateless Ingress

**Problem:** Each live game's state lives in memory on one Go pod, so all of that game's HTTP and WebSocket traffic must reach that pod. Round-robin balancing at the ingress (the cluster's entry point for outside traffic) would break games in progress as soon as the deployment ran more than one pod.

**Solution:** Clients send the game id as a `?g=` query parameter on every WebSocket and status request, and the nginx ingress hashes on it with `upstream-hash-by: "$arg_g"`. The same game always reaches the same pod, and different games spread across pods. A pod that receives a game it doesn't hold loads it from its Redis snapshot. On shutdown, a pod closes its sockets with code 1001. Clients reconnect, and the pod that now owns the game restores the snapshot and reschedules its running timers.

The first version hashed on a game id that a regex captured from the request path. The regex ran before the ingress stripped the `/game` prefix, so it never matched, every request hashed an empty key, and every game went to the same pod. That configuration was in production. Requests still succeeded and total CPU looked normal, so no dashboard showed the problem. I found it in the first k6 load test, where one game pod did all the work while the other was idle. Hashing on a query parameter needs no regex, so the path rewrite can't break it.

:::success[Result]
After the fix, the two game pods' CPU stayed within 10% of each other in the load test, so adding pods adds capacity. Scaling out and rolling deploys don't end games in progress.
:::

---

### Challenge 3: Keeping Stripe and Local State in Sync Under Real Traffic

**Problem:** Stripe reports subscription and payment changes through webhooks, and those arrive late, out of order, and again after transient failures. Concurrent actions from one user, such as a double-click on upgrade or a reactivate while a downgrade is queued, can reach Stripe at the same time and conflict. The first version trusted the data in each webhook and let one user's updates run at the same time, and both failed under live traffic. Mid-period plan changes caused more bugs. A last-day upgrade handed out a full month of AI quota, and a refund left the paid plan running.

**Solution:** I rebuilt the billing flow around four rules.
- Each webhook handler fetches the subscription's current state from Stripe and writes local state from that response, so an old or out-of-order event can't overwrite newer state. A handler that fails returns HTTP 500 so Stripe retries, and a stored event id stops a retry from being applied twice.
- A per-user lock in Redis and a row lock in PostgreSQL make update, cancel, and reactivate for one user run one at a time.
- Each customer has at most one live subscription. The Python service refuses a second checkout, expires stale checkout sessions, and cancels duplicates.
- Upgrades invoice the prorated difference immediately and grant only the remaining share of the new plan's AI quota. Downgrades take effect at period end through a Stripe subscription schedule. A dispute or a full refund of the current period ends the paid plan.

:::success[Result]
Wrong local subscription state is fixed on the next Stripe event for that customer, because each handler rewrites it from Stripe. I verified each billing path end to end with Stripe test clocks, which simulate time passing on a test subscription, and none of the original races has recurred in production.
:::

---

### Challenge 4: Getting Playable Quizzes Out of a Language Model

**Problem:** Each format has its own JSON shape and rules, such as answer counts, fields that must agree, and values that must stay hidden from players. A reply can pass a JSON schema and still be unplayable or padded with placeholder text.

**Solution:** Generation runs on Claude with structured output, which makes each reply follow the format's JSON schema, so every reply parses. A per-format validator checks the rules a schema can't express and catches placeholder text. If validation fails and the time budget allows, the service sends Claude the exact problems for up to two repair rounds, and only the failing questions are rewritten. Input is a text prompt or a PDF, and the system prompt shared by all formats is cached.

:::success[Result]
A draft that still fails after two repair rounds returns an error and costs the host no quota. Its token cost still counts toward the plan's margin.
:::

---

### Challenge 5: Generating Quizzes From Material Nobody Checked

**Problem:** Teachers generate quizzes from PDFs they find online, and nothing vets those files. A worksheet with hidden text could write instructions of its own and change the answer key, or put its own words in front of a class. A PDF of a few kilobytes could keep the PDF parser busy for hours and hold a server worker with it. A failed generation costs the host no quota but still costs QuizShip what Claude charged, up to about $3.50 for a long quiz, and nothing stopped a request written to fail from being sent again and again.

**Solution:**
- The PDF is read in a separate Python process with 20 seconds of CPU, 1 GiB of memory, 30 seconds on the clock, and an empty environment.
- The teacher's prompt goes in its own block, outside the material, and the system prompt tells Claude that only the teacher's words are instructions. Text in the material that reads like an instruction stays material, never followed and never copied into the quiz.
- Every generated field is cleaned of invisible characters and direction overrides before the teacher sees it, and a link or email address the teacher didn't ask for sends the question back to Claude for repair.
- Each failed generation adds what Claude charged for it to the account's daily tally, and past $5 the account can't generate until a day after its first failure. A request refused before Claude starts costs nothing, so an outage doesn't count against anyone.
- A watchdog closes the connection at the 90-second deadline, even while the model is still thinking and sending nothing, and billing stops with it.

:::success[Result]
A PDF that held the parser for hours is now refused within 30 seconds. Failed generations an account can force cost at most about $5 a day, where before each could cost up to $3.50 with no limit on how many.
:::

---

### Challenge 6: One LTI Integration for Every LMS

**Problem:** LTI 1.3 and its registration and grade services leave room for each LMS to differ, and they do. The registration request Canvas needs is one Brightspace refuses.

**Solution:** I handled each difference in the code, so no setting asks an administrator which LMS they run.
- Canvas shows a tool only in the places (placements) its registration lists, and sends no student names unless asked. Brightspace refuses a registration that lists placements, so only an LMS that identifies itself as Canvas gets them.
- Brightspace wants a different audience in grade token requests than its token URL. QuizShip reads it from the settings Brightspace publishes at registration and uses it for every grade.
- Moodle's gradebook offers every LTI grade a review launch, whether or not the tool declared it, and sends the student's id in it as a number where its other messages send text. It also takes the student from a URL anyone can edit, so QuizShip compares the ids as text and lets students review only their own marks. Sakai offers the review only on gradebook columns that declare it, so QuizShip's columns declare it.

:::success[Result]
Each difference has its own test, so a change made for one LMS fails the suite if it breaks another.
:::
