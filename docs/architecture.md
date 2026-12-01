# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Use React 19 route components and the shared `src/api/client.ts` for all reads. Keep loading, success, empty, and error rendering in the capability components, with accessible `role="status"` loading text and `role="alert"` error text.
- Logic tier decision: Keep Express route handlers thin and put validation, data access, ranking, and workout selection in `backend/src/services/octofitService.ts`. Reject malformed IDs and missing records with deliberate `4xx` responses rather than allowing Mongoose cast or server errors.
- Data tier decision: Define required fields and ObjectId references in the Mongoose schemas, default team members to an empty array, and preserve the existing non-destructive seed behavior in `backend/src/scripts/seed.ts`. Seed stable demo records with upserts and reconcile demo user team membership.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes`; verify that both referenced records exist; compute `points` deterministically from the activity minutes; set `occurredAt` when the record is created; and return/serialize the stored activity with string IDs.
- Team management approach: Require a non-empty team name and mascot, default members to an empty array, preserve submitted team fields, and accept member ObjectId strings while relying on Mongoose validation.
- Leaderboard approach: Aggregate activity points by team, attach the team name, sort by descending `totalPoints`, and assign 1-based ranks to the ordered entries.
- Workout suggestions approach: Find the user by decoded email, derive the primary focus from the user's fitness goal or recent activity type, select matching seeded workouts, and include a user-facing reason. Return a `404`-class response when no user matches.

## Test plan

Use this order so each tier is verified before dependent work:

1. `npm run test:data --prefix octofit-tracker/backend`
   - Verifies required Mongoose fields, team member defaults, ObjectId references, and idempotent seed behavior.
   - Failures here indicate incomplete schema validation or incorrect seed/upsert membership reconciliation.
2. `npm run test:api --prefix octofit-tracker/backend`
   - Verifies the `/api/*` response contracts, status codes, data shapes, leaderboard ordering, and workout selection.
   - Failures here indicate incomplete service logic, route integration, validation, or deliberate `4xx` handling.
3. `npm test --prefix octofit-tracker/frontend`
   - Verifies route rendering, shared API calls, loading and empty states, API error alerts, and capability content.
   - Failures here indicate component, routing, fetch, or accessible-state gaps after the API contract is available.
4. `npm run build --prefix octofit-tracker/backend`
   - Verifies backend TypeScript and route/service types compile. A failure here means a compile/type integration issue, even if runtime tests pass.
5. `npm run build --prefix octofit-tracker/frontend`
   - Verifies frontend TypeScript and Vite bundling. A failure here means a React, route, API-client, or asset integration issue.
