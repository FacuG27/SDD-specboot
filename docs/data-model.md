---
description: Data model for El Espía del Día — entity definitions, field constraints, relationships, and domain vocabulary
alwaysApply: true
---

# Data Model — El Espía del Día

## Domain Vocabulary

| Term | Description |
|---|---|
| **User** | Registered player with a unique `uuid`. Can belong to multiple groups simultaneously. |
| **Group** | 3–10 members sharing daily rounds. Has a visible name and a 6-letter uppercase `invite_code`. |
| **Member** | User-group relationship. Accumulates `season_points` and `total_points`. |
| **Season** | 21-round cycle within a group. Has a sequential number, status, and an end champion. |
| **Round** | One full game within a group. Has exactly one spy, one `topic_normal`, one `topic_spy`. |
| **Spy** | One randomly selected member per round (server-side only). Identity hidden until reveal. |
| **Answer** | Free-text response submitted during `answering` state. Exactly one per member per round. |
| **Vote** | Accusation cast during `voting` state. One per member per round. Cannot self-vote. |
| **Topic** | Pair of related strings: `topic_normal` (most players) and `topic_spy` (the spy). |
| **Invite Code** | 6 uppercase letters A–Z, unique system-wide, auto-generated on group creation. |
| **Streak** | Consecutive days within a season where all members completed the round. |

## Tables

### `groups`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `name` | VARCHAR(30) | NOT NULL, CHECK(length >= 3) |
| `invite_code` | VARCHAR(6) | NOT NULL, UNIQUE, CHECK(^[A-Z]{6}$) |
| `creator_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |

### `group_members`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `group_id` | UUID | NOT NULL, REFERENCES groups(id) ON DELETE CASCADE |
| `user_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `season_points` | INTEGER | NOT NULL, DEFAULT 0 |
| `total_points` | INTEGER | NOT NULL, DEFAULT 0 |
| `times_spy` | INTEGER | NOT NULL, DEFAULT 0 |
| `correct_detections` | INTEGER | NOT NULL, DEFAULT 0 |
| `joined_at` | TIMESTAMPTZ | DEFAULT NOW() |
| | | UNIQUE(group_id, user_id) |

**Rules:**
- `season_points` reset to 0 at the start of each new season.
- `total_points` never reset.
- Max 10 members per group (enforced at application level).

### `seasons`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `group_id` | UUID | NOT NULL, REFERENCES groups(id) ON DELETE CASCADE |
| `season_number` | INTEGER | NOT NULL |
| `status` | TEXT | NOT NULL, CHECK(status IN ('active', 'completed')) |
| `champion_user_id` | UUID | REFERENCES auth.users(id) |
| `started_at` | TIMESTAMPTZ | DEFAULT NOW() |
| `ended_at` | TIMESTAMPTZ | |
| | | UNIQUE(group_id, season_number) |

**Rules:**
- Only one active season per group at a time.
- A new season is started manually by the group creator, or auto-starts 24 hours after the previous one completed.
- `champion_user_id` is set when the season completes (member with most `total_points` that season). Ties allowed.

### `rounds`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `season_id` | UUID | NOT NULL, REFERENCES seasons(id) ON DELETE CASCADE |
| `group_id` | UUID | NOT NULL, REFERENCES groups(id) ON DELETE CASCADE |
| `spy_user_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `topic_normal` | TEXT | NOT NULL |
| `topic_spy` | TEXT | NOT NULL |
| `status` | TEXT | NOT NULL, DEFAULT 'waiting', CHECK(status IN ('waiting','answering','voting','reveal','closed')) |
| `round_number` | INTEGER | NOT NULL |
| `closes_at` | TIMESTAMPTZ | |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| | | UNIQUE(season_id, round_number) |

**Critical:** `spy_user_id` must NEVER be returned by any query while `status != 'reveal'` and `status != 'closed'`.

**Round state machine:**
```
waiting → answering → voting → reveal → closed
```

### `answers`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `round_id` | UUID | NOT NULL, REFERENCES rounds(id) ON DELETE CASCADE |
| `user_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `content` | TEXT | NOT NULL |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| | | UNIQUE(round_id, user_id) |

**Rules:**
- Only one answer per member per round.
- Cannot be edited once submitted.
- Can only be submitted during `answering` state.

### `votes`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `round_id` | UUID | NOT NULL, REFERENCES rounds(id) ON DELETE CASCADE |
| `voter_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `accused_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| | | UNIQUE(round_id, voter_id) |
| | | CHECK(voter_id != accused_id) |

**Rules:**
- Only one vote per member per round.
- Cannot vote for yourself (`voter_id != accused_id`).
- Can only vote during `voting` state.

### `topics`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `topic_normal` | TEXT | NOT NULL |
| `topic_spy` | TEXT | NOT NULL |
| `category` | TEXT | |
| `is_active` | BOOLEAN | DEFAULT true |

Topics are copied into rounds at creation time. The `topics` table is the source pool.

### `ad_events`

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() |
| `round_id` | UUID | NOT NULL, REFERENCES rounds(id) |
| `user_id` | UUID | NOT NULL, REFERENCES auth.users(id) |
| `action` | TEXT | NOT NULL |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |

Records when a member watches a rewarded ad and what benefit was unlocked. Cannot be used after `reveal` or `closed` states.

## Entity Relationship Diagram

```mermaid
erDiagram
    groups {
        UUID id PK
        VARCHAR name
        VARCHAR invite_code UK
        UUID creator_id FK
        TIMESTAMPTZ created_at
    }
    group_members {
        UUID id PK
        UUID group_id FK
        UUID user_id FK
        INT season_points
        INT total_points
        INT times_spy
        INT correct_detections
        TIMESTAMPTZ joined_at
    }
    seasons {
        UUID id PK
        UUID group_id FK
        INT season_number
        TEXT status
        UUID champion_user_id FK
        TIMESTAMPTZ started_at
        TIMESTAMPTZ ended_at
    }
    rounds {
        UUID id PK
        UUID season_id FK
        UUID group_id FK
        UUID spy_user_id FK
        TEXT topic_normal
        TEXT topic_spy
        TEXT status
        INT round_number
        TIMESTAMPTZ closes_at
        TIMESTAMPTZ created_at
    }
    answers {
        UUID id PK
        UUID round_id FK
        UUID user_id FK
        TEXT content
        TIMESTAMPTZ created_at
    }
    votes {
        UUID id PK
        UUID round_id FK
        UUID voter_id FK
        UUID accused_id FK
        TIMESTAMPTZ created_at
    }
    topics {
        UUID id PK
        TEXT topic_normal
        TEXT topic_spy
        TEXT category
        BOOLEAN is_active
    }

    groups ||--o{ group_members : "has members"
    groups ||--o{ seasons : "has seasons"
    groups ||--o{ rounds : "has rounds"
    seasons ||--o{ rounds : "contains"
    rounds ||--o{ answers : "receives"
    rounds ||--o{ votes : "receives"
```

## Key Design Principles

1. **`spy_user_id` is a security boundary** — RLS policies and query layers must never expose it while the round is active.
2. **`total_points` are sacred** — never reset, they represent a player's all-time history.
3. **`season_points` are ephemeral** — reset to 0 at each new season start.
4. **Invite codes are immutable** — once generated, never regenerated.
5. **One active instance per group** — enforced for both seasons and rounds.
6. **Spy selection is server-only** — `spy_user_id` is populated only by the `create-round` Edge Function.
