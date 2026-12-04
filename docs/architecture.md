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

- Presentation tier decision: Keep each route in a small React component under `src/components`, use React Router for navigation, and use the shared `getJson` client for all API requests. Components should expose a loading `role="status"`, meaningful empty text, and an API error `role="alert"` without duplicating request or presentation logic.
- Logic tier decision: Keep Express route handlers thin and place validation and capability behavior in `octofitService.ts`. Return deliberate 4xx responses for malformed or unknown input, use `201` for successful creates, and preserve the existing `{ activities, teams, leaderboard, suggestions }` response shapes.
- Data tier decision: Define required Mongoose fields and ObjectId references in the existing models, default teams to an empty `members` array, and preserve seeded records across repeated seed runs. Seed only the representative demo users, teams, activities, and workouts needed by the four capabilities.
- Activity tracking approach: Validate `userId` and `teamId` as ObjectIds, verify that both referenced records exist, and ensure they belong to the submitted activity relationship. Store `user`, `team`, `type`, `minutes`, computed `points`, and `occurredAt`; use one point per minute for the deterministic starter implementation. Return 400 for missing or malformed input and 404 or another deliberate 4xx for missing references.
- Team management approach: Require `name` and `mascot` at the Mongoose and API boundaries, default `members` to `[]`, and accept existing user ObjectIds in `members`. Reject a team without a name with 400 and return the saved team plus its member references.
- Leaderboard approach: Aggregate `Activity.points` by team, join teams for names, sort by `totalPoints` descending, and assign a 1-based rank in the returned order. Use stable team-name ordering as a deterministic tie-breaker if needed.
- Workout suggestions approach: Decode the URL email parameter, find the matching user, and match a seeded workout by that user's `fitnessGoal` or recent activity type. Add a concise reason that identifies the goal or activity pattern; return a deliberate 404 when no user matches.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Verifies Mongoose required fields and idempotent representative seeding.
  - A failure in the first four cases identifies missing model validation; a failure in the seed case identifies broken upsert or relationship behavior.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Verifies create/list behavior, 4xx input handling, leaderboard aggregation, and personalized workout suggestions.
  - A `501`, missing response, or cast error identifies incomplete validation or service behavior. A `400`/`404` contract failure identifies incorrect error handling.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Verifies route rendering, API fetching, loading and empty states, and accessible API failure alerts.
  - Failures indicate a missing route/component API mapping or a UI state that is not test-visible.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Confirms that the model, route, service, and seed implementation is valid TypeScript after contract tests pass.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Confirms that the React routes, components, shared API client, and environment configuration compile for production.

Run tests in tier order: data, API, frontend, then backend build and frontend build. Stop and fix the earliest failing tier before advancing.
