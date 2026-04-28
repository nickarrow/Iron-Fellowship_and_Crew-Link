# PRD: Content Ownership Mode — Ownership Enforcement for Iron Fellowship & Crew Link

**Author:** NickArrow
**Status:** Draft
**Created:** April 28, 2026
**Last Updated:** April 28, 2026

---

## 1. Overview

Content Ownership mode brings per-entity ownership enforcement to Iron Fellowship and Crew Link campaigns. Inspired by the [Ironverse](https://ironverse.quest/) — a shared Obsidian vault for collaborative Ironsworn/Starforged play — this feature ensures that players can only edit the world content they create, while still being able to read and reference everything in the shared world.

### Problem Statement

In the current system, any campaign member can edit any world entity (NPCs, locations, lore, sectors). This works well for tightly coordinated groups, but breaks down in larger or more loosely organized campaigns where players want creative ownership over their contributions. The Ironverse solved this in Obsidian using a GitHub Actions enforcement script and a YAML ownership registry. This feature brings the same philosophy natively into Iron Fellowship and Crew Link, with zero setup friction for players.

### Goals

- Players can only edit world entities they created
- Everyone can read everything in the shared world
- GMs retain full edit access to all content
- Zero barrier to entry — no external tools, scripts, or plugins required
- Existing campaigns and data are unaffected unless the feature is explicitly enabled

### Non-Goals (for now)

- Per-entity granular permissions (e.g., unlocking a specific NPC for another player to edit)
- Cross-campaign ownership conflict resolution (shared worlds across multiple campaigns with different settings)
- Automated migration/backfill of `createdBy` on existing entities

---

## 2. Background & Inspiration

The [Ironverse](https://github.com/nickarrow/ironverse-temp) is a collaborative storytelling repository where players using Obsidian + Iron Vault share a single vault via GitHub. Its core ownership model:

- Every file has exactly one owner — whoever created it
- You can read everyone's files
- You can only edit, rename, move, or delete your own files
- Unauthorized edits are silently reverted by an enforcement script
- A repo admin can override ownership when needed

The enforcement script (`enforce_ownership.py`) maintains a YAML registry tracking `owner`, `created`, `modified`, and `checksum` per file. On every push, it validates changes against the registry and restores unauthorized edits.

Iron Fellowship and Crew Link already have the collaborative infrastructure — campaigns with shared worlds, multiple players, GM roles, and real-time sync. The missing pieces are creator attribution on world entities and enforcement logic that respects it.

---

## 3. Design Decisions

The following decisions were made during the design discussion:

| Decision | Rationale |
|---|---|
| `createdBy` is stamped on ALL new entities, regardless of whether enforcement is on | Good data hygiene. The data is always there for future use, attribution, and potential granular permissions later. |
| `ownershipEnforced` flag lives on the `WorldDocument` | Firestore rules for world entities can check the parent world document directly, avoiding cross-collection lookups. Keeps rules simple and cheap. |
| Campaign UI manages the world's flag | The campaign is where players and roles are managed, so it's the natural place for the setting in the UI. It writes directly to the world document. |
| Entities without `createdBy` are unrestricted | Graceful handling of legacy data. No migration needed. Enforcement only kicks in for entities that have the field. |
| GM override is always available | GMs can edit any entity regardless of ownership. Matches the Ironverse's admin override concept. |
| Campaign creator is always the GM | In all campaign types (solo, co-op, guided), the creator is added to `gmIds` at creation. This ensures there is always at least one GM with override access. |
| Ownership enforcement works the same across all campaign types | Co-op and guided campaigns follow the same rules: only creators can edit their content, GMs can edit anything. No special-casing by campaign type. |
| `campaignGuides` sync is conditionally restricted when enforcement is on | When `ownershipEnforced` is true, only users in `gmIds` get guide-level world access. When enforcement is off, existing behavior is preserved (all co-op members get guide access). This scoping ensures zero impact on campaigns that don't opt into enforcement. |
| Shared campaign tracks are GM-only when enforcement is on | Keeps it simple. Can be opened up with granular permissions later. |
| Relationship fields (bonds, connections) are exempt | A player bonding their character to an NPC is about their character, not the NPC. This matches the Ironverse philosophy of "write what's yours." |

---

## 4. Existing Infrastructure

Before detailing changes, it's worth documenting what already exists that this feature builds on.

### 4.1 GM & Permissions Infrastructure Already in Place

- **`CampaignDocument.gmIds?: string[]`** — Tracks which users are GMs in a campaign. Currently set at campaign creation: co-op campaigns set the creator as GM (`gmIds: [uid]`); guided campaigns start empty (`gmIds: []`). **This feature changes this:** all campaign types will set `gmIds: [uid]` at creation, ensuring the campaign creator is always a GM (see §5.7).
- **`World.ownerIds: string[]`** — Full owners of a world. When a campaign is linked to a world via `updateCampaignWorld`, all campaign GMs are added to `ownerIds` via `arrayUnion`.
- **`World.campaignGuides?: string[]`** — Users who have guide-level access to a world through a campaign. Synced automatically by `useSyncCampaignWorldPermissions`. **Current behavior:** all co-op campaign members are added as campaign guides regardless of GM status. **Required behavior:** when `ownershipEnforced` is true on the world, only users in `gmIds` should be added as campaign guides. When enforcement is off, existing behavior is preserved (see §5.7).
- **Firestore rules `checkIsOwner()` function** — Already exists on world entity rules. Checks `request.auth.uid in world.ownerIds || request.auth.uid in world.campaignGuides`. This is the function we'll extend for ownership enforcement.
- **`CharacterDocument.uid: string`** — Characters already track their owner. Firestore rules enforce `request.auth.uid == resource.data.uid` for writes.
- **`BaseRoll.uid: string`** — Game log entries already track which user made the roll.
- **`useCampaignType()` hook** — Determines campaign type and whether to show GM-specific UI. Returns `showGuidedPlayerView` (true for non-GM players in guided campaigns).
- **`useWorldPermissions()` hook** — Returns `showGMFields`, `showGMTips`, `isGuidedGame`, `isSinglePlayer`. Currently used throughout entity editors to gate GM-only sections. This is the natural place to add ownership-aware permission checks.
- **Feature flag system** — PostHog-based feature flags with local beta test overrides (`useFeatureFlag` hook, `activeFeatureFlags` config). Can be used to gate the rollout of ownership enforcement.

### 4.2 Current UI Permission Patterns

Understanding how entity editors currently gate controls is critical for planning the ownership UI changes:

- **Delete buttons** — Gated by `showGMFields` (only visible to GMs in guided games). Example: `{showGMFields && <IconButton onClick={handleNPCDelete}><DeleteIcon /></IconButton>}`
- **GM-only fields** (descriptor, role, disposition, etc.) — Wrapped in `{showGMFields && (<>...</>)}` blocks
- **`sharedWithPlayers` toggle** — Gated by `showGMFields && isGuidedGame`
- **Rich text editors** — Use `onSave` prop pattern: pass callback for editable, pass `undefined` for read-only. The `RtcRichTextEditor` component sets `readOnly={!onSave}` internally.
- **Public notes** — In guided games, rendered in a "Guide & Player Section" with `onSave` always passed (both GMs and players can edit)
- **GM notes** — Rendered in a "Guide Only Section", only visible when `showGMFields` is true
- **Create buttons** (Add NPC, New Location, etc.) — **Not gated by any permission**. Any user can create entities. This aligns with our design (creation is always allowed).
- **Core field inputs** (name, pronouns, species, location, rank, callsign) — **Not gated by any permission**. Always editable by anyone who can see the entity. This is the main gap that ownership enforcement needs to address.
- **Image uploads** — **Not gated by any permission**. The `handleImageUpload` callback is always passed to `PageWithImage`.
- **Bond/connection toggles** — Always available for the current character. In guided games, rendered in the "Guide & Player Section".
- **World description** — Gated by `canEdit` prop, which checks `world.ownerIds.includes(uid)` in `WorldSheetPage` and `!showGuidedPlayerView` in `WorldTab`.

### 4.3 What's Missing

- **No `createdBy` on world entities.** NPCs, Locations, Lore, Sectors, Sector Locations, Notes, and Tracks have no creator attribution. The `addDoc` calls write data with timestamps but no user UID.
- **No per-entity ownership enforcement.** Firestore rules for world sub-entities are permissive — locations, lore, and NPCs allow `create, update: if true` (any authenticated user). Sectors allow `create, update: if request.auth.uid != null`.
- **No `ownershipEnforced` concept.** No mechanism exists to toggle between permissive and ownership-enforced modes.
- **Core field inputs are ungated.** Unlike delete buttons and GM-only sections, the main editable fields (name, pronouns, species, etc.) have no permission check. Any user who opens an entity can edit these fields.


---

## 5. Data Model Changes

### 5.1 WorldDocument

Add to `World` interface in `src/api-calls/world/_world.type.ts`:

```typescript
export interface World {
  // ... existing fields ...
  ownershipEnforced?: boolean; // NEW — enables Content Ownership mode
}
```

### 5.2 World Entity Types

Add `createdBy?: string` (Firebase Auth UID) to the following types:

| Type | File | Notes |
|---|---|---|
| `NPC` | `src/types/NPCs.type.ts` | Add to the `NPC` interface |
| `Location` | `src/types/Locations.type.ts` | Add to the `Location` interface |
| `Lore` | `src/types/Lore.type.ts` | Add to the `Lore` interface |
| `Sector` | `src/types/Sector.type.ts` | Add to the `Sector` interface |
| `BaseStarforgedLocation` | `src/api-calls/world/sectors/sectorLocations/_sectorLocations.type.ts` | Add to the base interface so all sector location variants inherit it |
| `NoteDocument` | `src/api-calls/notes/_notes.type.ts` | Notes are stored under both characters and campaigns |
| `BaseTrack` | `src/types/Track.type.ts` | Add to `BaseTrack` so `ProgressTrack`, `Clock`, and `SceneChallenge` all inherit it |

The field is:
- **Always written** on entity creation (regardless of enforcement setting)
- **Never updated** after creation
- **Optional** (`?`) to maintain backward compatibility with existing data

### 5.3 API Call Changes

Every create function for the above entity types must include `createdBy: currentUserUid` in the document data.

**Functions that build the document internally** (add `createdBy` directly):

| Function | File |
|---|---|
| `createNPC` | `src/api-calls/world/npcs/createNPC.ts` |
| `createLocation` | `src/api-calls/world/locations/createLocation.ts` |
| `createLore` | `src/api-calls/world/lore/createLore.ts` |
| `createSector` | `src/api-calls/world/sectors/createSector.ts` |
| `addNote` | `src/api-calls/notes/addNote.ts` |

**Functions that receive document data from the caller** (add `createdBy` at the call site):

| Function | File | Call Sites |
|---|---|---|
| `createSectorLocation` | `src/api-calls/world/sectors/sectorLocations/createSectorLocation.ts` | `OpenSector.tsx` — constructs `SectorLocationDocument` objects for stars, planets, settlements, derelicts, vaults, and other locations |
| `addProgressTrack` | `src/api-calls/tracks/addProgressTrack.ts` | Store layer — constructs `Track` objects before passing to API |

### 5.4 Complete List of Update/Delete API Calls Affected

For reference during implementation, here is every write operation that needs ownership enforcement:

**NPCs** (`src/api-calls/world/npcs/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateNPC` | Core fields | Yes — creator or GM |
| `updateNPCGMProperties` | GM properties (role, disposition, etc.) | Yes — creator or GM |
| `updateNPCGMNotes` | GM notes | Yes — creator or GM (already restricted to world owners/guides) |
| `updateNPCNotes` | Public notes | Yes — creator or GM |
| `uploadNPCImage` | Image | Yes — UI layer only (see §6.3) |
| `removeNPCImage` | Image | Yes — UI layer only |
| `deleteNPC` | Delete | Yes — creator or GM |
| `deleteAllNPCs` | Bulk delete | GM only (used when deleting a world) |
| `updateNPCCharacterBond` | Relationship | Exempt — character owner can update their own bond |
| `updateNPCCharacterConnection` | Relationship | Exempt — character owner can update their own connection |
| `updateNPCCharacterBondProgress` | Relationship | Exempt — character owner can update their own bond progress |

**Locations** (`src/api-calls/world/locations/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateLocation` | Core fields | Yes — creator or GM |
| `updateLocationGMProperties` | GM properties (descriptor, trouble, etc.) | Yes — creator or GM |
| `updateLocationGMNotes` | GM notes | Yes — creator or GM |
| `updateLocationNotes` | Public notes | Yes — creator or GM |
| `uploadLocationImage` | Image | Yes — UI layer only |
| `removeLocationImage` | Image | Yes — UI layer only |
| `uploadLocationMapBackgroundImage` | Image | Yes — UI layer only |
| `removeLocationMapBackgroundImage` | Image | Yes — UI layer only |
| `deleteLocation` | Delete | Yes — creator or GM |
| `deleteAllLocations` | Bulk delete | GM only (used when deleting a world) |
| `updateLocationCharacterBond` | Relationship | Exempt — character owner can update their own bond |

**Lore** (`src/api-calls/world/lore/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateLore` | Core fields | Yes — creator or GM |
| `updateLoreGMProperties` | GM properties | Yes — creator or GM |
| `updateLoreGMNotes` | GM notes | Yes — creator or GM |
| `updateLoreNotes` | Public notes | Yes — creator or GM |
| `uploadLoreImage` | Image | Yes — UI layer only |
| `removeLoreImage` | Image | Yes — UI layer only |
| `deleteLore` | Delete | Yes — creator or GM |
| `deleteAllLoreDocuments` | Bulk delete | GM only (used when deleting a world) |

**Sectors** (`src/api-calls/world/sectors/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateSector` | Core fields | Yes — creator or GM |
| `updateSectorNotes` | Public/private notes | Yes — creator or GM |
| `deleteSector` | Delete | Yes — creator or GM |
| `deleteAllSectors` | Bulk delete | GM only (used when deleting a world) |

**Sector Locations** (`src/api-calls/world/sectors/sectorLocations/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateSectorLocation` | Core fields | Yes — creator or GM |
| `updateSectorLocationNotes` | Public/private notes | Yes — creator or GM |
| `deleteSectorLocation` | Delete | Yes — creator or GM |
| `deleteAllSectorLocations` | Bulk delete | GM only (used when deleting a sector) |

**Notes** (`src/api-calls/notes/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateNote` | Title + content | Yes — creator or GM |
| `removeNote` | Delete | Yes — creator or GM |

**Tracks** (`src/api-calls/tracks/`):
| Function | Type | Ownership Enforced? |
|---|---|---|
| `updateProgressTrack` | Core fields | Yes — creator or GM (campaign tracks: GM only) |
| `removeProgressTrack` | Delete | Yes — creator or GM (campaign tracks: GM only) |

### 5.5 Passing the Current User UID

The create functions currently don't receive the user's UID. There are two approaches:

1. **Pass UID as a parameter** — Add `uid` to each create function's params. Consistent with how `createCampaign` already works (it receives `uid`).
2. **Read from Firebase Auth directly** — Call `getAuth().currentUser?.uid` inside the API function. Avoids threading the UID through every call.

Recommendation: Pass as a parameter for consistency with existing patterns (e.g., `createCampaign`, `addCharacterToCampaign`). It's explicit and testable. The store layer already has access to `getState().auth.uid`.

### 5.6 World-Level Entities

The world document itself (`World`) also has editable content:
- **World name** — via `updateWorld`
- **World description** — via `updateWorldDescription` (rich text, supports beacon requests)
- **World truths** — via `updateWorldTruth`

These are already gated by `world.ownerIds` in Firestore rules (`allow write: if request.auth.uid in resource.data.ownerIds`). Since world owners and campaign guides already have GM-level access, no additional changes are needed for world-level fields. The existing `canEdit` check in `WorldSheetPage` (`world.ownerIds.includes(uid)`) and `WorldTab` (`!showGuidedPlayerView`) already handle this correctly.

### 5.7 GM Assignment and Campaign Guide Sync Changes (Prerequisite)

For ownership enforcement to work consistently across all campaign types, two existing behaviors must change:

**Change 1: Campaign creator is always a GM**

Currently in `createCampaign` (`src/api-calls/campaign/createCampaign.ts`):
```typescript
// CURRENT — only co-op campaigns set the creator as GM
gmIds: campaignType === CampaignType.Coop ? [uid] : [],
```

Must change to:
```typescript
// NEW — all campaign types set the creator as GM
gmIds: [uid],
```

This ensures every campaign has at least one GM from the start. The campaign creator is the natural GM — they set up the campaign, invite players, and manage the world. This eliminates the "campaign with no GM" edge case entirely.

**Impact on existing behavior:**
- **Co-op campaigns:** No change — creator was already in `gmIds`.
- **Guided campaigns:** Creator is now automatically a GM. Previously they had to be added manually. This is a quality-of-life improvement regardless of ownership enforcement.
- **Solo campaigns:** Creator is now in `gmIds`. No practical impact since solo campaigns have one user.

**Change 2: `useSyncCampaignWorldPermissions` — only GMs become campaign guides**

Currently in `useSyncCampaignWorldPermissions` (`src/stores/campaign/useSyncCampaignWorldPermissions.ts`):
```typescript
// CURRENT — all co-op members become campaign guides
if (
  worldId &&
  (campaign.type === CampaignType.Coop ||
    (campaign.type === CampaignType.Guided &&
      campaign.gmIds?.includes(uid)))
) {
  map[worldId] = campaignKey;
}
```

Must change to:
```typescript
// NEW — when ownership is enforced, only GMs become campaign guides
// When enforcement is off, preserve existing behavior (all co-op members get guide access)
if (worldId) {
  const world = worlds[worldId]; // need access to world data in this scope
  const isEnforced = world?.ownershipEnforced === true;

  if (isEnforced) {
    // Enforcement on: only GMs get guide access
    if (campaign.gmIds?.includes(uid)) {
      map[worldId] = campaignKey;
    }
  } else {
    // Enforcement off: preserve existing behavior
    if (
      campaign.type === CampaignType.Coop ||
      (campaign.type === CampaignType.Guided &&
        campaign.gmIds?.includes(uid))
    ) {
      map[worldId] = campaignKey;
    }
  }
}
```

This is the critical change that makes ownership enforcement work in co-op campaigns. When `ownershipEnforced` is true, only users in `gmIds` get `campaignGuides` access — preventing non-GM co-op members from getting GM-level override in Firestore rules. When enforcement is off, the existing behavior is completely preserved.

**Impact on existing behavior:**
- **When `ownershipEnforced` is false (default):** Zero change. All co-op members still get guide access. Guided campaigns still only add GMs. Everything works exactly as before.
- **When `ownershipEnforced` is true:** Non-GM co-op members are not added as `campaignGuides`. This means they lose guide-level world access (GM-only fields, private notes) and Firestore `checkIsOwner()` will not match for them. This is the intended behavior — only the creator of an entity (or a GM) can edit it.
- **Guided campaigns with enforcement:** Same as current guided behavior — only GMs get guide access. No change.
- **Solo campaigns:** No practical impact — solo players are typically world owners.

**Note on UI visibility:** The `useCampaignType()` hook determines `showGMFields` based on campaign type, not `campaignGuides`. For co-op campaigns, `showGuidedPlayerView` is `false` for all members (everyone sees GM fields). This means the UI visibility of GM-only sections is not affected by the `campaignGuides` sync change — it's driven by campaign type. The ownership enforcement UI changes (§7) handle the per-entity gating separately.

---

## 6. Enforcement Rules

### 6.1 Permission Matrix

When `ownershipEnforced` is `true` on the world:

| Action | Allowed By |
|---|---|
| **Create** any world entity | Any campaign member |
| **Read** any world entity | Anyone (existing behavior) |
| **Edit core fields** (name, description, species, type, rank, etc.) | Creator OR GM* |
| **Edit public notes** (rich text on entities) | Creator OR GM* |
| **Edit GM-only private notes** | Creator OR GM* (already restricted to world owners/guides) |
| **Delete** an entity | Creator OR GM* |
| **Upload/replace/remove images** | Creator OR GM* (enforced at UI layer — see §6.3) |
| **Toggle `sharedWithPlayers`** | Creator OR GM* |
| **Edit relationship fields** (`characterBonds`, `characterConnections`, `characterBondProgress`) for own character | The character's owner |
| **Edit shared campaign tracks** | GM* only |
| **Edit entities without `createdBy`** | Anyone (legacy behavior) |
| | |
| **Campaign Management** | |
| **Edit campaign** (name, type) | GM* only |
| **Delete campaign** | GM* only |
| **Attach/detach world** | GM* only |
| **Add character to campaign** | GM* OR the player adding their own character |
| **Remove character from campaign** | GM* OR the character's own player |
| **Add/remove shared campaign assets** | GM* only |
| **Update shared campaign asset controls** (checkboxes, options, counters) | Any campaign member (these are gameplay interactions, not structural changes) |
| **Update shared campaign condition meters** (supply, etc.) | Any campaign member (gameplay interaction) |
| **Add/remove users** | GM* only |
| **Make/remove guide** | GM* only |
| **Expansions & Homebrew selection** | GM* only |
| **Leave campaign** | Any campaign member (self-removal is always allowed) |

*GM = user whose UID is in `world.ownerIds` or `world.campaignGuides` (matching the existing `checkIsOwner()` pattern in Firestore rules). For campaign-level actions, GM = user in `campaign.gmIds`.

When `ownershipEnforced` is `false` or absent: all existing behavior is unchanged.

### 6.2 Firestore Rules

The existing `checkIsOwner()` function in `firestore.rules` already checks:
```
request.auth.uid in world.ownerIds || request.auth.uid in world.campaignGuides
```

We'll add a new function alongside it for entity-level ownership:

```
// Pseudocode — actual syntax will be Firestore rules language
function canEditEntity(worldId) {
  let world = get(/databases/$(database)/documents/worlds/$(worldId)).data;

  // If enforcement is off, use existing behavior
  if (world.ownershipEnforced != true) {
    return true;
  }

  // If entity has no createdBy, allow (legacy data)
  if (!('createdBy' in resource.data)) {
    return true;
  }

  // Creator can always edit their own entity
  if (request.auth.uid == resource.data.createdBy) {
    return true;
  }

  // World owners and campaign guides (GMs) can edit anything
  if (request.auth.uid in world.ownerIds || request.auth.uid in world.campaignGuides) {
    return true;
  }

  return false;
}
```

**`createdBy` immutability rule:** Updates must not modify the `createdBy` field. For entity updates, add a check:
```
// Reject writes that attempt to change createdBy
allow update: if canEditEntity(worldId)
  && (!('createdBy' in resource.data) || request.resource.data.createdBy == resource.data.createdBy);
```

**Relationship field exemption:** For updates that only modify bond/connection fields, we'll allow writes when `request.resource.data.diff(resource.data).affectedKeys()` only contains allowed relationship keys. This pattern already exists in the codebase — see the world document's rule allowing updates that only affect `["ownerIds", "campaignGuides"]`.

The specific exempted field patterns:
- `characterBonds.*` — NPC and Location bond toggles
- `characterConnections.*` — NPC connection toggles (Starforged)
- `characterBondProgress.*` — NPC bond progress values (Starforged)

**Implementation note:** These relationship updates use dot-notation keys like `characterBonds.${characterId}`, which Firestore sees as top-level field updates on `characterBonds`. The `affectedKeys()` check would look for `hasOnly(["characterBonds", "characterConnections", "characterBondProgress"])`.

**Firestore `get()` cost note:** The `canEditEntity` function does a `get()` on the world document. This is the same `get()` that `checkIsOwner()` already performs, and Firestore caches `get()` results within a single rule evaluation. So if both functions are called in the same rule, it's only one read.

**Campaign track rules:** Campaign tracks live under `/campaigns/{campaignId}/tracks/`. The enforcement rule here needs to check the campaign's `gmIds` and the world's `ownershipEnforced` flag. This requires:
1. A `get()` on the campaign document to read `gmIds` and `worldId`
2. A `get()` on the world document to read `ownershipEnforced`

When enforcement is on, only users in `campaign.gmIds` can create/update/delete campaign tracks. When enforcement is off, existing behavior applies (any authenticated user).

### 6.3 Cloud Storage Rules

**Important limitation:** Firebase Cloud Storage rules cannot perform Firestore document lookups. They can only check `request.auth` and file path metadata. This means we **cannot enforce entity-level ownership in storage rules** the way we can in Firestore rules.

Current storage rules for world entities:
```
match /worlds/{worldId}/locations/{locationId}/{allPaths=**} {
  allow read: if request.auth.uid != null;
  allow write: if request.auth.uid != null && request.resource.size < 5 * 1024 * 1024 && request.resource.contentType.matches('image/.*');
  allow delete: if request.auth.uid != null;
}
// Same pattern for /npcs/ and /lore/
```

**Approach:** Enforce image upload restrictions at the **UI and API layer** instead:
- The UI hides upload/replace/delete controls for images on entities the user doesn't own
- Image upload API calls (`uploadNPCImage`, `uploadLocationImage`, `uploadLoreImage`, `uploadLocationMapBackgroundImage`) check ownership before proceeding
- Storage rules remain as-is (authenticated users can upload to world entity paths)

This is a soft enforcement — a determined user could bypass it by calling the Storage API directly. For the threat model of a collaborative RPG app, this is acceptable. If stronger enforcement is needed later, image uploads could be routed through a Cloud Function that validates ownership before writing to Storage.

---

## 7. UI Changes

### 7.1 Campaign Settings

**Campaign creation flow:**
- Add a **"Content Ownership"** toggle to the campaign creation page
- Only relevant when a world is being created/attached — could be a second step or shown after world selection

**Campaign settings dialog** (`EditCampaign.tsx`):
- Add **"Content Ownership"** toggle below the campaign type chooser
- Toggle writes `ownershipEnforced` directly to the associated world document via `updateWorld`
- **Warning when world is shared:** If the world is attached to multiple campaigns, display a warning: "This world is shared with other campaigns. Enabling ownership enforcement will apply to all campaigns using this world."
- **No world attached:** If the campaign doesn't have a world yet (`!campaign.worldId`), the toggle should be disabled with a note: "Add a world to your campaign to enable ownership enforcement."
- Available for all campaign types (solo, co-op, guided) — enforcement works the same way across all types

### 7.2 Creator Attribution Badge

- Display creator name/avatar on world entities (NPCs, locations, lore, sectors)
- Subtle badge or byline: "Created by [PlayerName]"
- Resolve display name from the `users` store — the app already loads user profiles via `useStore((store) => store.users)`
- Visible regardless of whether enforcement is on (since `createdBy` is always stamped)
- Serves dual purpose: social attribution + explains edit restrictions
- For entities without `createdBy` (legacy data): no badge displayed
- **Placement:** In the entity header area, near the name. Could be part of the `PageWithImage` component or added to each entity's open view.

### 7.3 Edit/Delete Controls

The current UI gates controls using `showGMFields` from `useWorldPermissions()`. With ownership enforcement, we need a more granular check: `canEditEntity` which considers `showGMFields` AND entity ownership.

**When enforcement is on and the current user is NOT the creator or a GM:**
- Core field inputs (name, pronouns, species, location, rank, callsign, etc.) are **disabled**
- Rich text editors render as **read-only** (pass `onSave={undefined}`)
- Delete button is **hidden**
- `sharedWithPlayers` toggle is **hidden**
- Image upload/replace/remove controls are **hidden**
- Icon selection is **disabled**
- Tooltip on disabled controls: "Only [CreatorName] or a GM can edit this"

**When enforcement is on and the current user IS the creator or a GM:**
- All controls function normally
- Creator badge still visible for attribution

**When enforcement is off:**
- All controls function normally (existing behavior)
- Creator badge still visible if `createdBy` exists (attribution without restriction)

**Specific component changes needed:**

| Component | File | Changes |
|---|---|---|
| `OpenNPC` | `src/components/features/worlds/NPCSection/OpenNPC.tsx` | Gate all input fields, image upload, icon selection, delete button with ownership check |
| `OpenLocation` | `src/components/features/worlds/Locations/OpenLocation.tsx` | Gate all input fields, image upload, map controls, move location, delete button |
| `OpenLore` | `src/components/features/worlds/Lore/OpenLore.tsx` | Gate all input fields, image upload, tags, delete button |
| `OpenSector` | `src/components/features/worlds/SectorSection/OpenSector.tsx` | Gate sector fields, hex editing, delete button |
| `PageWithImage` | `src/components/features/worlds/common/PageWithImage.tsx` | Accept `canEdit` prop to gate image upload and icon selection |

### 7.4 Relationship Fields

Bond/connection controls on entities the user doesn't own remain interactive for the user's own character. This is already the pattern — bond toggles use `currentCharacterId` and only update the bond for that specific character.

Specific fields that remain editable for the character's owner:
- `NPC.characterBonds[characterId]` — via `updateNPCCharacterBond`
- `NPC.characterConnections[characterId]` — via `updateNPCCharacterConnection`
- `NPC.characterBondProgress[characterId]` — via `updateNPCCharacterBondProgress` (in `updateNPCCharacterBond copy.ts`)
- `Location.characterBonds[characterId]` — via `updateLocationCharacterBond`

**No UI changes needed for bonds/connections** — they already only update the current character's entry. The Firestore rule exemption handles the backend.

### 7.5 Ownership-Aware Permissions Hook

Extend or create a hook (building on `useWorldPermissions()`) that provides:

```typescript
interface EntityOwnershipInfo {
  // From existing useWorldPermissions
  showGMFields: boolean;
  showGMTips: boolean;
  isGuidedGame: boolean;
  isSinglePlayer: boolean;

  // New ownership fields
  isOwnershipEnforced: boolean;
  canEditEntity: (entity: { createdBy?: string }) => boolean;
  isEntityOwner: (entity: { createdBy?: string }) => boolean;
  getEntityCreatorName: (entity: { createdBy?: string }) => string | undefined;
}
```

This hook centralizes the permission logic so individual components don't need to duplicate it. It reads:
- `ownershipEnforced` from the current world in the store
- `uid` from the auth store
- `world.ownerIds` and `world.campaignGuides` from the world store
- User display names from the users store

### 7.6 Campaign Management Controls

When Content Ownership is enabled, campaign management actions must be restricted to GMs. Currently, many of these actions are gated by `!showGuidedPlayerView`, which works for guided campaigns but allows all co-op members full access. With enforcement on, these need to check GM status directly via `campaign.gmIds`.

**Components and changes needed:**

| Component | File | Changes |
|---|---|---|
| `CampaignSettingsMenu` | `src/pages/Campaign/CampaignPage/components/CampaignSettingsMenu/CampaignSettingsMenu.tsx` | When enforcement is on, gate Edit Campaign, Delete Campaign, Expansions & Homebrew, Change Theme, and Change Layout behind GM check (`campaign.gmIds.includes(uid)`) instead of `!showGuidedPlayerView` |
| `CharacterTab` | `src/pages/Campaign/CampaignPage/components/Tabs/CharacterTab/CharacterTab.tsx` | When enforcement is on, "Add a Character" button only visible to GM or the player themselves (the dialog already only shows the current user's characters, so a player can only add their own) |
| `CharacterCard` | `src/pages/Campaign/CampaignPage/components/Tabs/CharacterTab/CharacterCard/CharacterCard.tsx` | When enforcement is on, "Remove Character" only visible to GM or the character's own player (`uid === currentUserUid`) |
| `UserCard` | `src/pages/Campaign/CampaignPage/components/Tabs/CharacterTab/UserCard.tsx` | When enforcement is on, "Remove" and "Make Guide" buttons only visible to GMs |
| `SharedAssetSection` | `src/pages/Campaign/CampaignPage/components/Tabs/CharacterTab/SharedAssetSection.tsx` | When enforcement is on, hide "Add Shared Asset" button and asset remove controls for non-GMs. Asset gameplay controls (checkboxes, options, counters) remain interactive for all players. |
| `WorldTab` | `src/pages/Campaign/CampaignPage/components/Tabs/WorldTab.tsx` | When enforcement is on, hide "Remove World" button and world selection for non-GMs |

**Note:** "Leave Campaign" remains available to all players regardless of enforcement — a player should always be able to remove themselves.

**Firestore rules for campaign management:** Campaign document writes are currently `allow read, write, delete: if request.auth.uid != null` — any authenticated user can modify any campaign. When enforcement is on, campaign document updates need nuanced rules:
- **Structural changes** (name, type, worldId, characters array, users array, gmIds, expansionIds) — restricted to users in `gmIds`
- **Gameplay interactions** (conditionMeters, specialTracks) — allowed for any campaign member (user in `campaign.users`)
- **Self-removal** (leaveCampaign removes the user from `users` and their characters from `characters`) — allowed for the user being removed
- **Self-addition via join link** (addUserToCampaign adds the user to `users`) — allowed for the user being added
- **Adding own character** (adding to `characters` array where `uid` matches `request.auth.uid`) — allowed for any campaign member

This is a significant Firestore rules change on the `/campaigns/{campaignId}` path. The rule will need to inspect `affectedKeys()` to distinguish structural changes from gameplay interactions.

---

## 8. Edge Cases

| Scenario | Behavior |
|---|---|
| **Player leaves campaign** | Their created entities remain, owned by them. If they rejoin, they can edit again. GM can edit/delete in the meantime. |
| **World shared across multiple campaigns** | The world's `ownershipEnforced` flag applies universally. If Campaign A enables it, it's on for Campaign B too. The campaign UI warns about this. |
| **Player creates entity, enforcement is later enabled** | Entity has `createdBy` (always stamped), so enforcement works immediately for that entity. |
| **Enforcement enabled on world with legacy entities (no `createdBy`)** | Legacy entities remain editable by anyone. Only entities with `createdBy` get enforcement. |
| **GM is removed from campaign** | `useSyncCampaignWorldPermissions` removes them from `campaignGuides`. They lose GM override. Their created entities are still theirs via `createdBy`. |
| **Entity created outside of a campaign context** (solo character with a world) | `createdBy` is still stamped. Enforcement only applies if the world has `ownershipEnforced: true`. Solo players are typically world owners, so they'd have full access anyway. |
| **Co-op campaign** | Ownership enforcement works the same as guided campaigns. The campaign creator is in `gmIds` and gets GM override. Other co-op members can only edit entities they created. The `useSyncCampaignWorldPermissions` change (§5.7) ensures non-GM co-op members are not added as `campaignGuides`, so Firestore rules correctly restrict their access. |
| **Campaign creator is always GM** | All campaign types set `gmIds: [uid]` at creation (§5.7). This guarantees at least one GM exists with override access. Additional GMs can be added via `updateCampaignGM`. |
| **`createdBy` field is tampered with** | Firestore rules prevent `createdBy` from being changed after creation (see §6.2). |
| **NPC `lastLocationId` / `lastSectorId` updates** | These are core fields on the NPC (which location/sector the NPC is in). They should follow ownership rules — only the NPC's creator or a GM can change where the NPC is located. |
| **Location `parentLocationId` updates** | Moving a location to be a sub-location of another is a core field edit. Only the location's creator or a GM can do this. |
| **Sector map hex editing** | Adding/removing hexes on a sector map is a core field edit on the sector. Only the sector's creator or a GM can modify the map. However, creating a new sector location within a hex creates a new entity — that's always allowed. |
| **World truths and description** | Already gated by `world.ownerIds` in Firestore rules. No changes needed. |
| **Character-level notes and tracks** | Notes and tracks stored under `/characters/{characterId}/` are already protected by character ownership (`uid == resource.data.uid`). Ownership enforcement only applies to campaign-level notes/tracks. |
| **Beacon requests** | `updateNote` and `updateWorldDescription` support beacon requests (fire-and-forget on page close). These bypass normal promise handling but still go through Firestore rules, so enforcement applies. No special handling needed. |

---

## 9. Implementation Phases

### Phase 1: Data Foundation & Prerequisites
- **Change `createCampaign` to set `gmIds: [uid]` for all campaign types** (§5.7)
- **Change `useSyncCampaignWorldPermissions` to conditionally restrict guide sync when enforcement is on** (§5.7)
- Add `createdBy?: string` field to all world entity type definitions (§5.2)
- Update all create API calls to accept and stamp `createdBy` with current user UID (§5.3)
- Add `ownershipEnforced?: boolean` field to `World` interface and `WorldDocument` (§5.1)
- No enforcement yet — just data collection and prerequisite behavioral changes
- **Verification:** 
  - Create entities of each type and confirm `createdBy` appears in Firestore console
  - Create campaigns of each type and confirm creator is in `gmIds`
  - Verify co-op campaign with enforcement ON: non-GM members are NOT added as `campaignGuides`
  - Verify co-op campaign with enforcement OFF: all members ARE added as `campaignGuides` (existing behavior preserved)

### Phase 2: Firestore Enforcement
- Add `canEditEntity()` function to `firestore.rules` (§6.2)
- Update world entity write rules for all entity types: locations, NPCs, lore, sectors, sector locations (§6.2)
- Add `createdBy` immutability rule (§6.2)
- Add relationship field exemption rules for bonds/connections (§6.2)
- Update campaign track rules for GM-only enforcement (§6.2)
- **Verification:** Manual tests or Firestore rules emulator tests confirming:
  - Creator can edit their entity ✓
  - Non-creator, non-GM cannot edit ✓
  - GM can edit any entity ✓
  - Legacy entities (no `createdBy`) remain editable ✓
  - Relationship fields are exempt for character owners ✓
  - `createdBy` cannot be modified after creation ✓
  - Campaign tracks are GM-only when enforcement is on ✓

### Phase 3: UI — Campaign Settings
- Add ownership enforcement toggle to campaign settings dialog (`EditCampaign.tsx`) (§7.1)
- Add toggle to campaign creation flow
- Toggle writes `ownershipEnforced` to world document via `updateWorld`
- Add warning when world is shared across campaigns
- Disable toggle when no world is attached
- **Verification:** Toggle persists, writes to world document, warning displays correctly, available for all campaign types

### Phase 4: UI — Read-Only Experience
- Create ownership-aware permissions hook (§7.5)
- Add creator attribution badges to entity views (§7.2)
- Gate core field inputs with ownership check in `OpenNPC`, `OpenLocation`, `OpenLore`, `OpenSector` (§7.3)
- Gate image upload/remove controls (§7.3)
- Set rich text editors to read-only for non-owners (§7.3)
- Hide delete controls for non-owners (§7.3)
- Add tooltips explaining restrictions (§7.3)
- Ensure relationship fields remain interactive for own character (§7.4)
- **Verification:** Non-owner sees read-only view with attribution; owner and GM see full controls

### Phase 5: UI — Campaign Tracks
- Restrict shared campaign track creation/editing/deletion to GMs when enforcement is on
- Display appropriate UI state for non-GM players (disabled controls, tooltip)
- **Verification:** Non-GM players cannot add/edit/delete shared tracks; GMs can

### Phase 6: UI — Campaign Management
- Gate campaign settings menu actions behind GM check when enforcement is on (§7.6)
- Gate add/remove character controls (§7.6)
- Gate shared asset add/remove controls (§7.6)
- Gate world attach/detach controls (§7.6)
- Gate user management controls (remove user, make guide) (§7.6)
- Update Firestore rules for campaign document writes when enforcement is on
- **Verification:**
  - Non-GM co-op player cannot edit campaign settings, manage shared assets, attach/detach world, or remove other players
  - Non-GM co-op player CAN: leave campaign, add their own character, remove their own character, interact with shared asset gameplay controls (checkboxes, counters), update shared condition meters (supply, etc.)
  - GM can do everything
  - All controls work normally when enforcement is off

### Optional: Feature Flag Rollout
- Add `ownership-enforcement` to `activeFeatureFlags` in `src/hooks/featureFlags/activeFeatureFlags.ts`
- Gate the campaign settings toggle behind the feature flag
- Roll out via PostHog to a subset of users before general availability

---

## 10. Future Considerations

- **Per-entity permissions:** Allow creators or GMs to unlock specific entities for other players to edit. Would require an `editableBy?: string[]` field on entities.
- **Transfer ownership:** Allow a creator to hand off ownership of an entity to another player. Would update `createdBy` (requires a rule exception for this specific operation).
- **Ownership dashboard:** A view showing all entities grouped by creator, useful for GMs managing large worlds.
- **Bulk operations:** GM ability to claim/reassign ownership of unclaimed (legacy) entities.
- **Audit log:** Track who edited what and when, similar to the Ironverse's registry with timestamps.
- **Cloud Function for storage enforcement:** Route image uploads through a Cloud Function that validates entity ownership before writing to Storage, for stronger enforcement than UI-only gating.
- **Sundered Isles support:** If/when Iron Fellowship adds Sundered Isles as a game system, ownership enforcement should work out of the box since it's entity-type agnostic.

---

## 11. Open Questions

1. **Multi-campaign world warning:** What should the exact UI copy say when enabling enforcement on a world attached to multiple campaigns?
2. **Feature flag:** Should we gate the initial rollout behind a PostHog feature flag, or ship it directly as a stable feature?
3. **Existing co-op campaign migration:** When a co-op campaign enables ownership enforcement, the `useSyncCampaignWorldPermissions` change will stop adding non-GM members as `campaignGuides`. Existing `campaignGuides` entries for non-GM co-op members would remain in the world document until the sync logic removes them on the next reactive cycle. Should we proactively clean up stale `campaignGuides` entries when enforcement is toggled on? Or let the reactive sync handle it naturally?
4. **Guided campaign creator GM backfill:** Existing guided campaigns have `gmIds: []` — the creator was never added. Should we backfill these so the creator is in `gmIds`? This would be a data migration on existing campaigns.
