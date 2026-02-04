# RoboBracket
## BUILD_SHEET.md

---

## 0. Product Summary

A web-based robotics tournament manager for **single-arena** events that supports:

- Tournament creation by an **Administrator**
- Team registration and pool assignment
- Pool-based or single-pool **round-robin scheduling** (single or double)
- Configurable points for **win / draw / loss**
- Configurable match duration, start time, breaks, and minimum rest time
- Schedule regeneration **before results exist**
- Judges enter **winner or draw only**
- Live standings table with real-time updates
- Optional **finals bracket** (4 / 8 / 16 teams), manually activated
- Public dashboards for projection
- Printable PDF schedule
- Access via **unguessable URLs** (admin + multiple judge links + viewer link)
- **Full audit log** ("all inputs logged"), visible to the administrator
- Open-source, Git-managed, self-hosted on a VM

---

## 1. Roles, Links, and Access Model

### 1.1 Roles

| Role | Description |
|---|---|
| **Administrator** | Creates and manages the tournament |
| **Judge** | Enters and edits match results |
| **Viewer** | Views dashboards only |

---

### 1.2 Authentication Model

- No user accounts
- Access via **unguessable tokenized URLs**
- Tokens are stored **hashed** in the database

---

### 1.3 Tournament Links

Each tournament generates:

| Link Type | Purpose |
|---|---|
| **Admin Link** | Full tournament control |
| **Viewer Link** | Read-only dashboard access |
| **Judge Links** | Result entry (multiple allowed) |

- Administrator email is required at creation
- Admin + Viewer links are emailed automatically
- Judge links are created and managed by the administrator

---

### 1.4 Permissions Matrix

| Capability | Admin | Judge | Viewer |
|---|:---:|:---:|:---:|
| Create tournament | ✅ | ❌ | ❌ |
| Edit setup (pre-schedule) | ✅ | ❌ | ❌ |
| Generate / regenerate schedule | ✅ | ❌ | ❌ |
| Shift schedule start time | ✅ | ❌ | ❌ |
| Enter / edit match results | ✅ | ✅ | ❌ |
| Advance to finals | ✅ | ❌ | ❌ |
| View dashboards | ✅ | ✅ | ✅ |
| View audit log | ✅ | ❌ | ❌ |
| Export / print | ✅ | ❌ | ❌ |
| Create / disable judge links | ✅ | ❌ | ❌ |

---

## 2. Tournament State Machine

### 2.1 States

| State | Description |
|---|---|
| `DRAFT` | Setup and teams editable |
| `SCHEDULED` | Schedule generated, no results yet |
| `IN_PROGRESS` | Results being entered |
| `FINALS_READY` | Round-robin complete, finals available |
| `FINALS_ACTIVE` | Finals bracket in play |
| `COMPLETED` | Tournament winner determined |

---

### 2.2 State Transitions

- `DRAFT → SCHEDULED` (Generate schedule)
- `SCHEDULED → IN_PROGRESS` (First result entered)
- `IN_PROGRESS → FINALS_READY` (All RR matches complete, finals enabled)
- `FINALS_READY → FINALS_ACTIVE` (Admin advances)
- `FINALS_ACTIVE → COMPLETED` (Final match complete)
- If finals disabled: `IN_PROGRESS → COMPLETED`

---

### 2.3 Lock Rules

- Teams **cannot** be added or removed after scheduling
- Schedule regeneration allowed **only if no match results exist**
- Match results are always editable (with audit logging)

---

## 3. Pages and Screens

### 3.1 Public Marketing (SEO)

- Landing page
- Product overview
- "Create Tournament" CTA
- Indexable by search engines

---

### 3.2 Tournament Creation

**Create Tournament Page**
- Tournament name
- Administrator email
- Sends admin + viewer links
- Redirects to Admin Console

---

### 3.3 Administrator Pages

#### Admin Console
- Overview + tournament state
- Tabs:
  - Setup
  - Schedule
  - Results
  - Finals
  - Links
  - Logs
  - Export

---

#### Setup Tab
- Team management (DRAFT only)
- Pool configuration:
  - Single pool or multiple pools
  - Manual team assignment
- Round-robin count (1 or 2)
- Scoring rules (win/draw/loss)
- Match duration
- Day schedule:
  - Start time
  - Break windows
  - Minimum rest time
- Finals configuration:
  - Enabled / disabled
  - Bracket size: **4 / 8 / 16**
  - Qualifier rule:
    - Top N per pool
    - Top K overall
- Tournament logo upload

---

#### Schedule Tab
- Match list view
- Match numbering
- Shift schedule start time
- Regenerate schedule (if allowed)

---

#### Results Tab
- Live standings table
- Match result editing (admin)

---

#### Finals Tab
- Manual "Advance to Finals" action
- Finals bracket view
- Finals match editing

---

#### Links Tab
- Viewer link (copy)
- Admin link (copy + warning)
- Judge link management:
  - Create
  - Label
  - Disable

---

#### Logs Tab
- Full audit trail
- Filter by:
  - Action
  - Actor
  - Time
  - Match / Team

---

#### Export Tab
- Printable schedule view
- PDF schedule download
- CSV exports (optional)

---

### 3.4 Judge Pages

**Judge Console**
- Enter/edit match results
- Winner selection:
  - Team A / Team B / Draw
- **Finals: Draw option disabled**
- Live standings view
- Connectivity status indicator

---

### 3.5 Viewer Pages

**Viewer Dashboard**
- Current match
- Upcoming matches
- Standings table
- Projection-friendly layout

**Finals Dashboard**
- Finals bracket (when active)

---

### 3.6 Winner Page

- Displayed when tournament completes
- Shows tournament winner (and optional podium)

---

## 4. Scheduling Engine

### 4.1 Scope

- **One arena only**
- Scheduling performed independently per pool

---

### 4.2 Algorithm

- Generate round-robin pairings (circle method)
- Double round-robin repeats pairings
- Build timeline sequentially

---

### 4.3 Constraints

- No back-to-back matches for any team
- Enforce minimum rest time
- Honor break windows
- Skip matches that violate constraints and retry
- Regenerate schedule = new random seed

---

### 4.4 Schedule Shift

- Administrator can shift start time
- Applies to all **uncompleted matches**
- Action is logged

---

## 5. Match Results, Standings, Finals

### 5.1 Match Result Format

- `A_WIN`
- `B_WIN`
- `DRAW`
- `UNSET`

---

### 5.2 Standings Calculation

- Points assigned per setup
- Stats tracked:
  - Wins
  - Draws
  - Losses
  - Total points
- Sort order:
  1. Total points (descending)
  2. Team name (ascending)

---

### 5.3 Current Match Logic

- First match with `UNSET` result
- Dashboards update in real time

---

### 5.4 Finals Rules

- Finals activated manually by administrator
- Bracket sizes: **4 / 8 / 16**
- Seeding by rank
- **Draws are NOT allowed in finals**
  - UI disables draw
  - API rejects draw
- Winner determination:
  - Finals enabled → finals champion
  - Finals disabled → top-ranked round-robin team

---

## 6. Data Model

### Core Tables

- `tournaments`
- `pools`
- `teams`
- `matches`
- `breaks`
- `judge_links`
- `admin_links`
- `viewer_links`
- `audit_log`

---

### Audit Log Requirements

Each log entry includes:
- Actor (administrator or judge)
- Action type
- Target entity
- Timestamp
- Before → After state
- Optional metadata (IP, user agent)

Logs are **viewable only by the administrator**.

---

## 7. API Design

### Authentication Pattern

Token-based routing:
- `/t/{id}/admin/{token}`
- `/t/{id}/judge/{token}`
- `/t/{id}/view/{token}`

---

### Core Endpoints

- Tournament creation and configuration
- Team and pool management
- Schedule generation, regeneration, and shift
- Match result updates
- Finals advancement
- Judge link management
- Audit log retrieval
- PDF / CSV export

---

## 8. Realtime Requirements

- WebSockets or Server-Sent Events
- Broadcast events:
  - Match result updates
  - Schedule changes
  - Tournament state transitions
- Show connection status in UI
- If conflicting updates occur, accept one at random

---

## 9. PDF Export

Printable schedule PDF includes:
- Tournament name and logo
- Pools
- Match list with times and teams
- Optional current results snapshot

---

## 10. Non-Functional Requirements

### Performance
- Fast standings recalculation
- Smooth real-time updates

### Security
- Unguessable token URLs
- Hashed tokens
- Tournament pages set to `noindex`
- Judge links revocable

### Hosting
- Single VM deployment
- App server + database
- TLS enabled
- Daily database backups recommended

---

## 11. Definition of Done

- All success criteria met
- Multiple judges supported concurrently
- Real-time updates across all views
- Full audit logging
- Printable PDF schedule
- Open-source repository with deployment instructions
- Reliable performance under real tournament conditions

---

**Status:**  
- Spec complete  
- Ambiguity resolved  
- Ready for Ralph Loop execution
