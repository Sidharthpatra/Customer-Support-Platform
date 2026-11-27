# Helio Support Desk

Helio is a responsive customer support workspace for a small support team. It runs entirely in the browser with realistic local demo data and persists ticket changes in local storage.

## Features

- Three-pane inbox, ticket conversation, and customer profile, adapting to tablet and mobile layouts
- Search across ticket ID, customer, subject, and message body; status, priority, and agent filters; newest/oldest sorting
- Conversation replies and private team notes with inline validation and Ctrl/Cmd+Enter submission
- Ticket status, priority, assignment, close, and reopen actions with confirmation and toast feedback
- Activity timeline, customer history, unread indicators, keyboard shortcuts, and persistent dark mode
- Overview dashboard with live ticket counts, recent conversations, trend, status, priority, and agent charts
- Responsive loading and empty states, attachment chips, emoji insertion, and a saved response shortcut

## Tech stack

React 18, Vite, strict TypeScript, React Router, Zustand with `persist`, Tailwind CSS with custom component styling, Radix Dialog for keyboard-accessible confirmations, Recharts, lucide-react, react-hook-form, Zod, Sonner, date-fns, Vitest, React Testing Library, and Playwright for screenshots.

Zustand is used because the ticket actions and cross-view derived data need a small shared store without reducer ceremony. The `persist` middleware keeps ticket state, activity, filters, selection, and theme in local storage. Dashboard statistics and charts are derived from the current ticket and activity records. Ticket conversations are kept with their ticket objects to make the local-only data model easy to inspect and reset.

## Run locally

```sh
npm install
npm run dev
```

## Quality checks

```sh
npm run lint
npm run typecheck
npm test
npm run build
npm run format
```

## Keyboard shortcuts

| Shortcut                   | Action                                                   |
| -------------------------- | -------------------------------------------------------- |
| `/`                        | Focus ticket search                                      |
| `j` / `k`                  | Move to the next / previous visible ticket               |
| `r`                        | Focus the reply box                                      |
| `Ctrl+Enter` / `Cmd+Enter` | Send the current reply or note                           |
| `Escape`                   | Close the profile drawer or return to the list on mobile |

## Architecture and structure

`src/App.tsx` composes the inbox, ticket detail, customer panel, and dashboard views. Shared domain types live in `types.ts`; deterministic fixtures live in `data/index.ts`; selectors and all cross-view mutations live in `store.ts`. The dashboard reads the same live ticket state as the inbox, so a status change updates both views and appends a conversation event and activity record in one store action.

Zustand keeps actions lightweight and directly testable without coupling business rules to components. Its `persist` middleware stores only the demo records and user preferences. Search, filtering, dashboard metrics, and customer ticket counts are derived from the current records, so there is no second copy of computed state to become stale.

The Vite `@/` alias is configured for future feature-level imports. The current implementation keeps related views together in `App.tsx` to make this take-home project straightforward to run and review; a production expansion should split those view components into feature folders and lazy-load the chart-heavy dashboard route.

## Structure

```text
src/
  App.tsx             Main routed workspace and dashboard
  data/index.ts       Mock agents, customers, tickets, and initial activity
  main.tsx            Vite entry point and React Router
  store.ts            Persisted Zustand state, actions, and selectors
  store.test.ts       Store selector and Open → Resolved acceptance tests
  styles.css          Responsive visual system and component styling
  types.ts            Shared domain types
docs/screenshots/     Desktop, tablet, mobile, dark mode, and dashboard captures
```

## Performance and accessibility

The inbox uses incremental “Load more” pagination and debounced search. The chart library is split into its own production bundle. Controls have accessible names, keyboard focus styles, and semantic buttons and form labels. The responsive workspace changes from three panes to a single-pane mobile flow; the customer profile becomes a mobile drawer.

## Design decisions and limitations

- Demo ticket data is generated deterministically from small source lists, giving the inbox 48 varied tickets and 15 customers without a backend.
- Ticket state persists under `helio-support-v1`; use Reset in the sidebar to restore the initial demo state.
- Customer responses are not sent to a server. Attachments are UI-only chips, and the average response time is calculated from the seeded conversation timestamps.
- Data is stored as typed ticket and activity arrays rather than normalized entity maps. The small local dataset keeps the demo easy to inspect; a backend-backed version should normalize records and use server pagination.
- Assignment, status, priority, replies, and notes are immediately reflected across the inbox, detail view, activity feed, and dashboard.
- Close, reopen, and reassign confirmations use a keyboard-accessible Radix dialog. The layout and styling are custom rather than relying on a stock component theme.

## Deployment

Run `npm run build` and deploy the generated `dist/` directory to any static host. Configure SPA fallback routing to `index.html` for direct ticket URLs.

## Screenshots

Run `npm run dev` in one terminal and `npm run screenshots` in another to capture desktop, tablet, mobile, dark-mode, and dashboard views into `docs/screenshots/`. The script uses Playwright Chromium; install it once with `npx playwright install chromium` if needed.
