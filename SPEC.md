# Sewenty Bot v3 — Product and Technical Specification

**Status:** Proposed implementation plan  
**Prepared:** 2026-12-11  
**Purpose:** Rebuild the abandoned bot as a small, maintainable Discord application, preserving games and useful non-moderation utilities while removing moderation functionality.

## 1. Product direction

Rebuild from a clean codebase rather than incrementally modernizing the old bot. The existing repository is a feature reference, not a supported implementation or database contract. Use Discord application commands and interaction components as the primary interface; do not depend on message-prefix parsing or message-content access.

The bot should be friendly, quick to use, inexpensive to host, and usable in more than one server. Initial scope should favor well-defined features that need few permissions and no fragile third-party integrations.

### Goals

- Ship reliable casual games and a small set of useful profile, status, and game-stat utilities.
- Use modern `discord.py`, current Discord interaction patterns, typed configuration, automated tests, and reproducible dependencies.
- Persist only data needed for game statistics, user preferences, and explicitly configured suggestion delivery.
- Make a local development setup straightforward and document deployment and bot installation.

### Non-goals

- No moderation, automoderation, anti-spam, member screening, punishments, moderation logs, or message surveillance.
- No prefix-command compatibility layer, arbitrary command execution, or message-content processing.
- No economy, paid features, loot boxes, gambling for real value, or user-to-user transfer of points.
- No Spotify, osu!, Google Sheets, Wikipedia scraping, translation provider, or other remote API integration in the first release. Add one later only with an actively supported API, documented terms, and a separate feature proposal.
- No attempt to migrate the legacy MongoDB/PostgreSQL data automatically. Any legacy export/import is a separate opt-in project.

## 2. Feature scope

### MVP — required for v3.0

**Games**

- **Rock-paper-scissors:** `/game rps` starts a round against the bot; the user selects an option with buttons. Show the result and update the user's game totals.
- **Tic-tac-toe:** `/game tictactoe @opponent` creates an invitation with Accept/Decline controls. Only the two players can make moves. Enforce turn order, reject stale/unauthorized clicks, detect wins/draws, and expire unanswered invitations and inactive games.
- **Minesweeper:** `/game minesweeper` starts a board with button/select interaction. Provide at least a standard board and a difficulty option. First revealed cell must be safe; validate dimensions/mine count; show a clear win/loss state.
- **Guessing game:** `/game guess` starts a private or ephemeral round with bounded attempts and a bounded range, using buttons or a modal rather than reading arbitrary chat messages.
- All games must have per-user/channel concurrency limits, timeouts, clear help text, and interaction-specific errors. Do not award points for a game unless its result has been validated by the game service.

**Useful utilities**

- `/ping`: bot and database health/latency where available; do not expose credentials or internal network details.
- `/about` and `/help`: explain capabilities, links, privacy/data behavior, and invite support.
- `/avatar [user]`, `/banner [user]`, and `/userinfo [user]`: show information Discord makes available through the command interaction or normal API fetches. Handle missing banners, unavailable guild-member data, and DMs cleanly. Do not request presence intent just to display activity.
- `/game-stats [user]`: show games played, wins, losses, draws, and a small leaderboard. Users with no recorded results get an empty-state response.
- `/game-stat weapon ...` and `/game-stat pet ...`: retain the legacy game's weapon/pet stat calculators as pure, validated calculations, with formulas and ranges documented and covered by tests. These are calculators, not an external game's account integration.
- `/suggestion submit`: accept a length-limited suggestion. Delivery is disabled until an owner configures a destination; submissions then go to that configured channel. Provide a clear unavailable response if not configured.
- `/privacy delete-my-data`: remove that user's stored game totals and preferences, with confirmation and a clear statement about what is deleted. This command must not erase suggestions already submitted to a server channel.

### Later, not MVP

- Rebuild the legacy custom battle/team/boss-raid game only after a short separate game-design decision covering rules, balance, persistence, and whether its old character/weapon data is still desired.
- Optional lightweight social commands (hug, pat, etc.) only if still wanted; do not carry over message-triggered aliases or automatic message reactions.
- Server-specific configuration for suggestions and game availability, limited to bot-owner/server-owner settings; configuration must not grow into moderation controls.

### Explicitly remove

Remove `blockingcog`, moderation-related commands and checks, `jishaku` from production, hidden message-triggered command aliases, legacy event listeners that scan or mutate arbitrary messages, and all old database-specific feature settings. Do not preserve moderation capabilities under different names.

## 3. Command and interaction contract

- Register commands with `discord.app_commands` (or `commands.hybrid_command` only when there is a concrete UX need); slash commands are canonical.
- Group the command tree as `/game ...`, `/game-stats ...`, `/game-stat ...`, and top-level `/ping`, `/about`, `/help`, `/avatar`, `/banner`, `/userinfo`, `/suggestion`, `/privacy`.
- Use `discord.ui.View`, buttons, selects, and modals for all game inputs. Every callback checks the actor, current game state, and expiry before changing state.
- Acknowledge interactions promptly; defer long-running requests before database/network work. Handle expired interaction tokens and deleted messages without crashing.
- Use ephemeral responses for private prompts, errors, and data-deletion confirmation; use public game boards only where the game is intended to be shared.
- Disable or remove controls at terminal game states. Components must not permit duplicate moves, out-of-turn moves, or replay after a result.
- Avoid mentions by default (`AllowedMentions.none()`); mention a selected opponent only where the user explicitly initiated an invitation.
- Provide guild command sync for development and global command sync for release. Never sync global commands on every startup.

## 4. Runtime, library, and dependency decisions

Use Python **3.12 or newer supported Python** for v3, selecting the newest version supported by the deployment platform and all locked packages when implementation begins. As of this document date, PyPI reports `discord.py 2.7.1`; the implementer must recheck the latest stable `discord.py` and its Python compatibility before creating the lock file. Pin the resolved production dependency graph in `uv.lock`; avoid unbounded floating installs.

Recommended tooling and libraries:

- **discord.py 2.x (latest stable at implementation):** gateway client, slash commands, embeds, and interaction components.
- **SQLAlchemy 2.x async + asyncpg + Alembic:** PostgreSQL access, async driver, and versioned schema migrations. Use explicit transactions and parameterized queries.
- **PostgreSQL:** single durable store for game statistics, user preferences, and server suggestion configuration. Do not retain both MongoDB and PostgreSQL.
- **pydantic-settings:** typed environment configuration and startup validation.
- **python-dotenv:** local `.env` loading only; production secrets come from deployment environment/secrets.
- **pytest + pytest-asyncio:** unit and async integration tests.
- **Ruff:** formatting and linting. Add mypy/pyright only if the project can keep a useful strictness baseline without pervasive suppression.
- **Docker Compose:** local PostgreSQL for development and integration tests. Do not require Docker in production.
- **aiohttp:** use only for a later approved HTTP integration; it is already used by discord.py and is not otherwise a direct MVP requirement.

Use `pyproject.toml` as the single project/tool configuration and `uv` for environment and lock-file management. Do not add a generic HTTP framework, Redis, a task queue, or a cache until a measured requirement exists.

## 5. Discord permissions and intents

- Request only the `guilds` intent needed for guild context and interaction features. Do not enable privileged `members`, `presences`, or `message_content` intents for MVP.
- Do not subscribe to `on_message` to inspect user content. Slash commands, component interactions, and explicit command inputs are the only user input paths.
- Installation permissions should be least-privilege: application commands, send messages, embed links, and use external emojis only if the final UI requires them. Do not request Manage Messages, Kick Members, Ban Members, Moderate Members, Manage Roles, or Administrator.
- Document which intents and permissions are enabled in the Developer Portal, and test the bot with only the documented permissions.

## 6. Architecture

Keep the application modular without adding a framework of abstractions:

```text
src/sewenty_bot/
  __main__.py            # startup and shutdown
  bot.py                 # Bot subclass, setup_hook, command tree
  config.py              # validated environment settings
  cogs/
    general.py           # help, about, ping, profile utilities
    games.py             # slash command and UI orchestration
    game_stats.py        # summaries and leaderboard
    game_calculators.py  # pure weapon/pet calculators
    suggestions.py       # opt-in submission/configuration
    privacy.py           # user's data deletion
  games/
    rps.py
    tictactoe.py
    minesweeper.py
    guessing.py
  services/               # game coordinator, stats, suggestion delivery
  repositories/           # persistence operations
  db/
    models.py
    migrations/
  errors.py
tests/
```

Rules:

- Keep game rules and calculator formulas independent of Discord classes so they can be unit-tested directly.
- Cogs parse and validate command input, call services, then render Discord responses. Repositories own database queries; never put SQL in command callbacks.
- Use dependency injection through the bot/service container rather than module-level database connections or global mutable state.
- Startup validates configuration, opens the database pool, applies/validates migrations, loads cogs, then syncs only the configured development guild if enabled.
- Shutdown closes the database engine cleanly and lets discord.py close its HTTP session. Use `async with`/lifespan patterns; do not leave background tasks untracked.
- Fail startup explicitly for missing required configuration or an unusable database. Do not silently run with a broken persistence layer.

## 7. Data model and behavior

Use Discord snowflake IDs as `BIGINT`, UTC timestamps, foreign keys, unique constraints, and migrations. Minimum tables:

- `user_game_stats(user_id, game_key, played, wins, losses, draws, updated_at)`, unique on `(user_id, game_key)`.
- `guild_settings(guild_id, suggestions_channel_id, created_at, updated_at)`, with nullable suggestion channel.
- `user_preferences(user_id, created_at, updated_at)` only if a real preference is introduced; do not create an empty profile at every command.
- `game_sessions(session_id, game_key, guild_id, channel_id, message_id, player_ids, state_json, status, expires_at, created_at, updated_at)` only if sessions are persisted. For MVP, in-memory active sessions are acceptable; on restart their controls must fail safely and the user must be told to start a new game. Store completed aggregate stats durably.

Database invariants:

- Update a game result and its aggregate stats atomically; ensure exactly one result is recorded per session.
- Use a unique session/result key and transactions to prevent double-counting from repeated clicks.
- Leaderboards have a documented tie-break (wins descending, then games played ascending, then user ID ascending), bounded page size, and exclude users with zero games.
- `/privacy delete-my-data` deletes the user's stats/preferences in a transaction and returns a truthful result. Avoid collecting message contents, presence, or unrelated profile data.
- Store IDs and config only where needed; never store the bot token, interaction tokens, or raw user content in logs or analytics.

## 8. Configuration and operations

Required configuration:

- `DISCORD_TOKEN`
- `DATABASE_URL`
- `ENVIRONMENT` (`development`, `test`, or `production`)

Optional:

- `DEV_GUILD_ID` (for rapid development command registration; never required for production)
- `LOG_LEVEL`
- `SUGGESTIONS_CHANNEL_ID` only if using a single global owner-managed suggestion destination; prefer per-guild DB configuration if multi-server support is needed.

Requirements:

- Commit `.env.example` with names and safe placeholders only; ignore `.env`, credentials, logs, local database files, and generated artifacts.
- Provide Docker Compose and documented commands for local setup, migrations, tests, lint, and startup.
- Log structured, timestamped events to stdout. Include command name, outcome, and non-sensitive correlation identifiers; do not log full interaction payloads, content, tokens, or stack traces to public channels.
- Handle Discord rate limits through discord.py; do not implement manual retry loops that ignore `Retry-After`.
- Add a health/startup log showing version, environment, database readiness, and registered command count, without exposing connection strings.
- Document hosting assumptions, restart behavior, backups, migration rollback/forward-fix policy, and how to rotate a compromised bot token.

## 9. Reliability, privacy, and abuse controls

- Validate command bounds before allocating a board or starting a session; set a maximum board size and active games per user/channel.
- Enforce interaction ownership and game state server-side; never trust custom IDs or client-submitted values as authoritative state.
- Use interaction checks, cooldowns, and user-friendly errors to prevent spam without moderation behavior or message surveillance.
- Escape/limit user-provided text in suggestions and embeds; disable unintended mentions and fit Discord embed/component limits.
- Bound database work and external network work with timeouts. MVP should not need external service calls beyond Discord and PostgreSQL.
- Catch expected errors at the command boundary and report them clearly; log unexpected errors with a traceback to the process logger, not to an arbitrary owner DM.
- Make user data deletion explicit and test it. Publish a short privacy notice through `/about` or linked documentation.

## 10. Testing and acceptance criteria

### Automated checks

- Unit tests cover RPS outcomes, tic-tac-toe win/draw rules and invalid moves, Minesweeper first-click safety/neighbor counts/win/loss, guessing bounds, and every retained calculator boundary/formula.
- Async tests cover command/service calls, database repository behavior, transactional single-result recording, leaderboard ordering, and data deletion.
- Component tests cover unauthorized users, wrong turn, repeated/stale click, expired session, timeout, and restart-safe failure behavior.
- Integration tests run against PostgreSQL and apply migrations from an empty database. Do not use a production database for tests.
- CI runs Ruff format check, Ruff lint, type check if configured, and the complete test suite on supported Python.

### Release acceptance

- Fresh clone can be configured from `.env.example`, started locally, and tested with the documented commands.
- Bot starts with only required environment settings and documented Discord permissions/intents; startup fails with a clear message when required settings or DB connectivity are invalid.
- All MVP commands appear in the intended command scope and respond within Discord's interaction acknowledgement deadline.
- Game rules are deterministic under tests, all game state transitions are validated, and no user can control another user's game.
- Game results update once, leaderboard and deletion behavior match the data model, and restart-expired sessions give a helpful response.
- No moderation command, hidden message parser, content listener, privileged intent, moderation permission, legacy database, or production-only debugging extension remains.
- No secrets or user message contents are present in logs, repository files, or test fixtures.

## 11. Implementation sequence

1. **Foundation:** create package layout, `pyproject.toml`/`uv.lock`, configuration validation, logging, bot lifecycle, local PostgreSQL Compose setup, CI, and command sync modes.
2. **Persistence:** add SQLAlchemy models, Alembic migrations, repositories, transaction conventions, and database integration tests.
3. **General utilities:** implement help/about/ping/avatar/banner/userinfo and their permissions/error handling.
4. **Pure game logic:** implement and test game engines and retained calculators before adding Discord UI.
5. **Game interactions:** add RPS, tic-tac-toe, Minesweeper, guessing, expirations, cooldowns, state checks, and user-facing help.
6. **Statistics and privacy:** add atomic result tracking, leaderboard, and data deletion.
7. **Suggestions and release:** add optional suggestion configuration/delivery, review least-privilege installation, write operator/privacy docs, run acceptance checks, then deploy.
8. **Post-release design review:** decide independently whether the old custom battle/team/boss-raid system or external integrations merit a later version.

Each phase should land with its tests and documentation; do not start importing legacy code wholesale. Keep features independently removable through cogs/services, but do not add a plugin system until there is a real second-party extension use case.

## 12. Current reference and version note

- Existing project inspected: `main.py`, `extensions/game.py`, `extensions/games/minesweeper.py`, `extensions/misc.py`, `extensions/general.py`, `extensions/helper.py`, `extensions/action.py`, and `requirements.txt`.
- Current source includes games, profile utilities, game-stat calculators, social actions, and integrations alongside legacy database/event code. This spec intentionally selects a smaller core and excludes moderation and fragile integrations.
- At preparation time, PyPI reports `discord.py 2.7.1`, `asyncpg 0.32.0`, and Python requirement `>=3.8` for discord.py. Recheck current stable releases and compatible Python versions when implementation starts; this document is a design baseline, not a package lock.
- Discord documentation recommends interactions as an alternative to privileged message-content access; MVP therefore avoids message-content intent and message scanning.

References:

- [discord.py on PyPI](https://pypi.org/project/discord.py/)
- [discord.py stable documentation](https://discordpy.readthedocs.io/en/stable/)
- [Discord Interactions and Commands](https://docs.discord.com/developers/platform/interactions)
- [Discord guidance on whether an app needs privileged intents](https://docs.discord.com/developers/gateway/you-might-not-need-a-privileged-intent)
