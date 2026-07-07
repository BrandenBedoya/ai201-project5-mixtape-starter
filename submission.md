# Mixtape Bug Hunt — Submission

---

## AI Usage

GitHub Copilot (Claude Sonnet 4.6) was used throughout this project with explicit disclosure below.

**Codebase orientation:** I used the AI to read all service files in parallel and asked it to summarize each module's responsibility and trace data flows. For example, I asked it to explain what `update_listening_streak` does step by step and what could cause it to return wrong values. This was accurate and saved time compared to reading every line manually.

**Bug diagnosis:** For each bug I followed the workflow recommended in the brief — I identified suspicious code myself first, then used AI to confirm the analysis. The AI accurately identified that `today.weekday() != 6` was an erroneous Sunday guard (Issue #1), that the outerjoin on `song_tags` was unnecessary and could cause duplicates (Issue #3), that `rate_song()` was missing a `create_notification()` call (Issue #4), and that `songs[:-1]` excluded the last song (Issue #5). I verified each diagnosis by reading the code myself before making any changes.

**Test writing:** I asked the AI to draft the regression test for Issue #4 and then trimmed a test that was out of scope (it exposed a separate pre-existing limitation in `add_to_playlist`'s use of the secondary relationship with non-nullable columns).

**Where I overrode AI output:** The initial regression test file included a `test_add_to_playlist_sends_notification` test that failed because `playlist.songs.append(song)` can't satisfy the NOT NULL `position` and `added_by` columns on `playlist_entries` in an isolated test context. I identified this as a pre-existing limitation out of scope for the regression test and removed the test.

---

## Codebase Map

### Main Files

**`app.py`** — Flask application factory (`create_app()`). Initialises SQLAlchemy, registers the four route blueprints (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. The `db` object is defined here and imported everywhere else.

**`models.py`** — Defines six SQLAlchemy models and two association tables:
- `User` — username, email, `listening_streak` (int), `last_listened_at` (datetime). Has `friends` as a self-referential many-to-many via the `friendships` association table.
- `Song` — title, artist, album, genre, `shared_by` (FK to User), `share_note`. Has a many-to-many relationship to `Tag` via the `song_tags` association table.
- `Tag` — simple name table, linked to Songs via `song_tags`.
- `ListeningEvent` — records each time a user listens to a song. Has `user_id`, `song_id`, `listened_at`.
- `Rating` — one rating per (user, song) pair enforced by a UniqueConstraint. Stores `score` (1–5).
- `Playlist` — `name`, `created_by`, `is_collaborative`. Songs are linked via `playlist_entries`, which is an association table that adds `position` (explicit ordering), `added_by`, and `added_at` columns.
- `Notification` — `user_id`, `notification_type` (string label), `body` (human-readable message), `read` (bool).

**`seed_data.py`** — Populates the DB with 5 users, 13 songs (varying tag counts), 3 playlists, listening events, and one pre-seeded `song_added_to_playlist` notification. The listening event timestamps are deliberately structured: events within the last 30 minutes (should appear in "listening now"), and events 2–58 hours ago (should not).

### Routes (`routes/`)

Each blueprint does minimal work: parse the JSON body, call one service function, and return JSON. All business logic lives in services.

- `routes/songs.py` — share a song (`POST /songs/`), rate a song (`POST /songs/<id>/rate`), search (`GET /songs/search`).
- `routes/playlists.py` — create playlist, get songs, add song to playlist.
- `routes/users.py` — user profile, listening streak, notifications, mark notification read.
- `routes/feed.py` — friends listening now, activity feed.

### Services (`services/`)

- `streak_service.py` — `record_listening_event()` creates a `ListeningEvent` and calls `update_listening_streak()`, which compares today's date to `user.last_listened_at` to decide whether to increment, leave, or reset the streak.
- `feed_service.py` — `get_friends_listening_now()` queries `ListeningEvent` for friend IDs within a recent cutoff. `get_activity_feed()` does the same without a time limit (most recent N events).
- `search_service.py` — `search_songs()` queries `Song` filtering by title or artist with `ilike`.
- `notification_service.py` — `create_notification()` is the low-level creator. `add_to_playlist()` adds a song to a playlist and notifies the sharer. `rate_song()` saves a Rating. `get_notifications()` retrieves notifications for a user.
- `playlist_service.py` — `get_playlist_songs()` queries Songs joined to `playlist_entries`, ordered by `position`.

### Data Flow Example — User Rates a Song

1. Client sends `POST /songs/<song_id>/rate` with `{"user_id": "...", "score": 4}`.
2. `routes/songs.py` parses the body and calls `notification_service.rate_song(user_id, song_id, score)`.
3. `rate_song()` validates the score range, fetches the `Song` and `User` from the DB, upserts a `Rating` record, commits, then (after the fix) calls `create_notification()` for the song's original sharer.
4. `create_notification()` inserts a `Notification` row with type `"song_rated"` and a human-readable body, commits, and returns the instance.
5. The route returns `{"message": "Rating saved"}` (or the rating dict) with HTTP 200.

### Architectural Pattern

Every route immediately delegates to a service. Routes only handle request parsing and response formatting. Services contain all business logic and DB access. The pattern is consistent across all four blueprints.

---

## Root Cause Analyses

---

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** I ran the existing test `test_streak_increments_on_sunday` in `tests/test_streaks.py`, which creates a user, calls `update_listening_streak()` with a Saturday datetime, then calls it again with the following Sunday datetime, and asserts the streak is 2. Before the fix the assertion failed — the streak was 1 (reset).

**How I found the root cause:** I opened `services/streak_service.py` and read `update_listening_streak()` top to bottom. The three-branch `if/elif/else` on `days_since_last` immediately stood out. The `elif` condition read `days_since_last == 1 and today.weekday() != 6`. Python's `datetime.weekday()` returns 6 for Sunday. The compound condition made the streak increment contingent on the day NOT being Sunday, which is the opposite of what's needed.

**The root cause:** Python's `datetime.weekday()` returns 6 for Sunday. The streak code was using `today.weekday() != 6` as a guard inside the "increment" branch. Any time a user listened on a Sunday (after listening Saturday), `days_since_last == 1` was True but `today.weekday() != 6` was False, so the condition failed and execution fell through to `else: user.listening_streak = 1`, resetting the streak. Listening on any other weekday after a consecutive previous day worked correctly because `weekday()` is 0–5 for Monday–Saturday, all of which satisfy `!= 6`.

**My fix and side-effect check:** I removed `and today.weekday() != 6` from the `elif`, making it simply `elif days_since_last == 1:`. This correctly increments the streak whenever the user listened exactly one calendar day ago, regardless of day of week. I verified with the full streak test suite (5 tests): new user, consecutive days, same-day double count, skipped day, and Sunday — all pass.

---

### Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it:** I ran the app (`FLASK_APP=app:create_app flask run`) after seeding, then hit `GET /feed/now?user_id=<nova_id>`. The response included friends who had listening events from 2, 10, and 18 hours ago — clearly not "now". The seed data labels events within the past 30 minutes as "should appear in listening now" and events 2+ hours ago as "should NOT appear after fix", confirming the bug.

**How I found the root cause:** I opened `services/feed_service.py`. The constant at the top, `RECENT_THRESHOLD = timedelta(hours=24)`, was the only configurable value. The cutoff calculation `datetime.now(timezone.utc) - RECENT_THRESHOLD` was otherwise correct. A 24-hour window means anyone who listened within the past day appears as "listening now" — which matches what users report as "showing people from yesterday".

**The root cause:** `RECENT_THRESHOLD` was set to `timedelta(hours=24)`, meaning any listening event in the last 24 hours qualified as "listening now". This is semantically wrong for a feature called "Friends Listening Now" — it should reflect real-time or near-real-time activity. The seed data makes the intended threshold explicit: recent events are placed 10–20 minutes ago; older events start at 2 hours ago and go backward. A 30-minute window correctly separates the two groups.

**My fix and side-effect check:** I changed the constant to `timedelta(minutes=30)`. The `get_activity_feed()` function in the same file uses no threshold (shows all historical activity), so it is unaffected. I confirmed after the change that the seeded "recent" events (10–20 minutes ago) are returned by `GET /feed/now` and the 2-hour-old events are not.

---

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it:** I searched for a song that has multiple tags (e.g., "Crown Heights Anthem" with tags rap, hip-hop, boom bap). Under certain SQLAlchemy identity-map conditions — particularly when the session cache is cold — the `outerjoin` on `song_tags` causes the SQL to return one row per tag, and SQLAlchemy may yield the same ORM object multiple times in the `.all()` list, producing duplicate dicts from `to_dict()`.

**How I found the root cause:** I read `services/search_service.py`. The query joined `song_tags` before filtering, but the filter only used `Song.title` and `Song.artist` — the join added no filtering power. I noticed that `Song.tags` is declared with `lazy="subquery"` in `models.py`, meaning tags are already automatically loaded in a separate subquery whenever a Song is accessed. The `outerjoin` was redundant and harmful: for a song with N tags, the join creates N SQL rows for that song. If SQLAlchemy's identity map deduplication doesn't collapse them (which depends on session state), the `results` list contains the same Song object N times, and the list comprehension `[song.to_dict() for song in results]` produces N identical dicts.

**The root cause:** The `search_songs()` query included an `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` that served no filtering purpose. A song with multiple tags produces multiple rows in the join result. The `Song.tags` relationship (`lazy="subquery"`) already handles tag loading independently via a separate subquery, so the join was entirely unnecessary. Removing it eliminates the duplicate rows at the SQL level.

**My fix and side-effect check:** I removed the `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` line and the now-unused `Tag, song_tags` imports. Songs with 0, 1, and 3 tags all return exactly once per unique song. I ran all 5 search tests — all pass. I also verified that `song.to_dict()` still includes `"tags"` correctly, since tag loading is handled by the relationship, not the query join.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** I called `POST /songs/<song_id>/rate` with a user who did not share the song. Then I called `GET /users/<sharer_id>/notifications`. The response was an empty list. By contrast, the seed data contained a pre-existing `song_added_to_playlist` notification, confirming that type of notification does work — only ratings were silent.

**How I found the root cause:** I traced the rating path: `POST /songs/<id>/rate` → `routes/songs.py` → `notification_service.rate_song()`. I then read `rate_song()` from top to bottom and compared it line-by-line with `add_to_playlist()` in the same file. `add_to_playlist()` ends with a conditional `create_notification()` call that notifies the sharer. `rate_song()` had no such call — it saved the Rating and returned immediately after `db.session.commit()`.

**The root cause:** `rate_song()` was architecturally incomplete. It correctly validated the score, fetched the song and rater, upserted the Rating, and committed. But it never called `create_notification()`, so the sharer of the rated song received no alert. The `add_to_playlist()` function in the same file demonstrates the correct pattern: after committing the data change, check `song.shared_by != acting_user_id` and call `create_notification()` if they differ.

**My fix and side-effect check:** I added the notification block after `db.session.commit()` in `rate_song()`:
```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score}/5.",
    )
```
I then wrote a regression test (`tests/test_notifications.py`) with two cases: a rater different from the sharer (notification expected) and a user rating their own song (no notification expected). Both pass. The rating upsert logic, score validation, and `get_notifications()` retrieval are all unaffected.

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** I called `GET /playlists/<playlist_id>/songs` for the "Late Night Vibes" playlist seeded with 7 songs. The response showed only 6. The count in the JSON also read 6. Swapping playlists confirmed it was consistently the last position that was missing.

**How I found the root cause:** I opened `services/playlist_service.py` and read `get_playlist_songs()`. The query correctly joins `playlist_entries`, filters by `playlist_id`, and orders by `asc(position)`. The final line was:
```python
return [song.to_dict() for song in songs[:-1]]
```
`songs[:-1]` is Python slice notation for "everything except the last element". This unconditionally drops the last song from every playlist, regardless of playlist length.

**The root cause:** `songs[:-1]` slices off the final element of the ordered song list. A Python list slice `[:-1]` returns all elements up to but not including the last one. For a 7-song playlist this returns 6 songs, for a 5-song playlist it returns 4, and for a 1-song playlist it returns an empty list. The docstring even says "This function returns all songs in the playlist", confirming this was unintentional.

**My fix and side-effect check:** I changed `songs[:-1]` to `songs`. All songs in the playlist are now returned. I ran the full playlist test suite: `test_playlist_returns_all_songs` (expects 5, now gets 5), `test_playlist_returns_songs_in_order` (expects Tracks 1–5, now gets all 5), and `test_empty_playlist_returns_empty_list` (still returns `[]` correctly since the slice of an empty list was also empty). All 3 tests pass.

---

## Git Log Screenshot

```
$ git log --oneline
22a21a1 (HEAD -> bugfix/mixtape) test: add regression tests for Issue #4 — rate_song() must send song_rated notification
fe2e647 fix: change songs[:-1] to songs in get_playlist_songs() so the last track is included
ece91e8 fix: add missing song_rated notification in rate_song(), matching the pattern used by add_to_playlist()
049fdec fix: remove unnecessary outerjoin on song_tags that caused duplicate results for multi-tag songs
75d538b fix: change RECENT_THRESHOLD from 24 hours to 30 minutes so Friends Listening Now reflects current activity
8ac8d73 fix: remove erroneous weekday() Sunday guard that reset streak instead of incrementing
```
