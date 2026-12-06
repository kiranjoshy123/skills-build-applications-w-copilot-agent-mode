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

Record your plan here before editing code.
Tier boundaries

- Presentation: React 19 and Vite in octofit-tracker/frontend/src. It consumes relative /api routes and must provide loading, empty, success, and error states.
- Logic: Express/TypeScript in octofit-tracker/backend/src, exposing /api/* on port 8000 through routes and services.
- Data: Mongoose models and seed.ts in the backend, persisting to MongoDB on port 27017.
- Activity tracking approach:Add required Mongoose fields and validation, then implement createActivity to validate ObjectIds and verify existing users/teams before creation. Store submitted user, team, type, and minutes, plus computed points and occurredAt; return 400/404-style errors for invalid input.
- Team management approach:Require name and mascot in the team schema, default members to an empty array, and implement a service for creating and listing teams. Preserve submitted names and mascots, and expose member ObjectIds through the API.
- Leaderboard approach:  Aggregate activities by team, sum their points, sort descending, and assign 1-based ranks. Match team names and totals in the GET /api/leaderboard response.
- Workout suggestions approach: Find the user by email and recommend workouts matching their fitnessGoal or recent activity type. Return the matching workout with an explanatory reason; return a deliberate 4xx, such as 404, for unknown emails.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- API command: `npm run test:api --prefix octofit-tracker/backend`
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`

* npm run test:data --prefix octofit-tracker/backend — 4 failures: missing required Mongoose fields for users, teams, activities, and workouts. The seed/idempotency test passes.
* npm run test:api --prefix octofit-tracker/backend — 4 failures: placeholder 501 activity/team responses, missing leaderboard aggregation, and incorrect workout matching.
* npm test --prefix octofit-tracker/frontend — 15 failures: components show only pending placeholders instead of API data and accessible loading, empty, and error states.
* npm run build --prefix octofit-tracker/backend — Pass: no TypeScript build errors.
* npm run build --prefix octofit-tracker/frontend — Pass: frontend TypeScript and Vite builds complete successfully.
