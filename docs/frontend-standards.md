---
description: Frontend standards for El Espía del Día — React Native, Expo SDK 54, TypeScript strict, Supabase client, Realtime subscriptions
globs: ["mobile/**/*.ts", "mobile/**/*.tsx", "mobile/src/**/*"]
alwaysApply: true
---

# Frontend Standards — El Espía del Día (React Native + Expo)

## Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| React Native | 0.76.9 | Mobile UI framework |
| Expo SDK | 54.0.0 | Managed workflow, tooling, native APIs |
| React | 18.3.2 | Component model |
| TypeScript | 5.3.3 (strict) | Type safety |
| expo-status-bar | ~2.0.0 | Status bar control |
| @supabase/supabase-js | ^2.0.0 | Database, Auth, Realtime client |

## Project Structure

```
mobile/
├── src/
│   ├── lib/           ← Supabase client functions (one file per spec domain)
│   ├── screens/       ← Full-screen components (one per route/state)
│   ├── components/    ← Reusable UI components
│   └── types/         ← Shared TypeScript types
├── assets/            ← Icons and images
├── App.tsx            ← Root component, navigation setup
├── index.ts           ← Entry point (registerRootComponent)
├── app.json           ← Expo configuration
├── tsconfig.json      ← extends expo/tsconfig.base, strict: true
└── package.json
```

## Expo SDK 54 Configuration

### `app.json`

```json
{
  "expo": {
    "name": "El Espía del Día",
    "slug": "espia-del-dia",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "ios": { "supportsTablet": true },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/android-icon-foreground.png",
        "backgroundImage": "./assets/android-icon-background.png",
        "monochromeImage": "./assets/android-icon-monochrome.png",
        "backgroundColor": "#E6F4FE"
      },
      "predictiveBackGestureEnabled": false
    }
  }
}
```

### `tsconfig.json`

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true
  }
}
```

## Supabase Client Setup

```typescript
// mobile/src/lib/supabase.ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

Environment variables prefixed with `EXPO_PUBLIC_` are safe to expose — they are the public anon key, which is protected by RLS policies.

## Supabase Client Functions

All Supabase interactions live in `mobile/src/lib/`. One file per spec domain:

```
mobile/src/lib/
├── supabase.ts       ← client singleton
├── groups.ts         ← spec-01: createGroup, joinGroup, leaveGroup, getUserGroups
├── seasons.ts        ← spec-02: startSeason, getActiveSeason
├── rounds.ts         ← spec-03: getRound, subscribeToRound
└── answers.ts        ← spec-05: submitAnswer
```

### Function Pattern

```typescript
// mobile/src/lib/groups.ts
import { supabase } from './supabase'

export type CreateGroupResult = {
  group_id: string
  name: string
  invite_code: string
  creator_id: string
  created_at: string
}

export async function createGroup(name: string): Promise<CreateGroupResult> {
  const { data, error } = await supabase
    .from('groups')
    .insert({ name })
    .select('id, name, invite_code, creator_id, created_at')
    .single()

  if (error) throw new Error(error.message)
  return {
    group_id: data.id,
    name: data.name,
    invite_code: data.invite_code,
    creator_id: data.creator_id,
    created_at: data.created_at,
  }
}
```

## Calling Edge Functions

```typescript
// Call create-round Edge Function from mobile
const { data, error } = await supabase.functions.invoke('create-round', {
  body: { group_id: groupId },
})

if (error) {
  // handle domain error codes: 'GROUP_NOT_READY', 'ALREADY_ACTIVE_ROUND', etc.
}
```

## Realtime Subscriptions

```typescript
// Subscribe to round status changes
const channel = supabase
  .channel(`round:${roundId}`)
  .on(
    'postgres_changes',
    {
      event: 'UPDATE',
      schema: 'public',
      table: 'rounds',
      filter: `id=eq.${roundId}`,
    },
    (payload) => {
      const updatedRound = payload.new
      // update local state
    }
  )
  .subscribe()

// Cleanup on unmount
return () => { supabase.removeChannel(channel) }
```

## Component Conventions

### Functional components only

```typescript
// screens/GroupScreen.tsx
import { View, Text, StyleSheet } from 'react-native'

type Props = {
  groupId: string
}

export function GroupScreen({ groupId }: Props): JSX.Element {
  return (
    <View style={styles.container}>
      <Text>{groupId}</Text>
    </View>
  )
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
})
```

### Hooks and async

```typescript
import { useState, useEffect } from 'react'
import { getUserGroups } from '../lib/groups'
import type { Group } from '../types'

export function useGroups() {
  const [groups, setGroups] = useState<Group[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    getUserGroups()
      .then(setGroups)
      .catch((e: Error) => setError(e.message))
      .finally(() => setLoading(false))
  }, [])

  return { groups, loading, error }
}
```

## Critical Mobile Rules

- **Never put spy logic in mobile** — `spy_user_id` assignment happens only in the `create-round` Edge Function
- **Never read `spy_user_id` from active rounds** — omit the column in queries when `status` is `answering` or `voting`
- **Never use `require()`** — use ES module `import`/`export`
- **Never use `any`** — define proper types for all data structures
- **All Supabase calls go through `mobile/src/lib/`** — screens and components don't import `supabase` directly

## TypeScript Rules

- `strict: true` is mandatory (extends `expo/tsconfig.base`)
- Explicit return types on all exported functions
- Define interfaces for all Supabase response shapes
- Use `unknown` instead of `any` when the type is truly unknown, then narrow with type guards

## Development Commands

```bash
cd mobile && npx expo start          # start Expo dev server (scan QR)
cd mobile && npx expo start --ios    # open iOS simulator
cd mobile && npx expo start --android
cd mobile && npx tsc --noEmit        # type check without building
```

## Expo SDK 54 Notes

- `expo-status-bar` version: `~2.0.0`
- Entry point: `index.ts` calls `registerRootComponent(App)`
- Default orientation: `portrait` (locked — the game is portrait-only)
- `predictiveBackGestureEnabled: false` on Android (prevents accidental back navigation during gameplay)
