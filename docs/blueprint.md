# CryptoPing: Personal Crypto Price Alerts — Bot specification

**Archetype:** custom

**Voice:** professional and concise — write every user-facing message, button label, error, and empty state in this voice.

A Telegram bot that lets users track crypto price movements via customizable threshold/percent-change alerts, quiet hours, and daily digests. Owner gains insights into usage patterns and alert frequency.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- cryptocurrency traders
- price monitoring enthusiasts
- Telegram bot users

## Success criteria

- User can create and manage watchlists with alerts
- Owner receives daily top-triggered ticker report
- System suppresses notifications during quiet hours

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Initialize bot, show onboarding with quick-add buttons for popular coins
- **Add Custom Ticker** (button, actor: user, callback: add_custom) — Prompt for manual ticker entry with validation
  - inputs: ticker
  - outputs: watchlist confirmation
- **/price** (command, actor: user, command: /price) — Check price of specific coin or full watchlist

## Flows

### Onboarding
_Trigger:_ /start

1. Show quick-add buttons for BTC/ETH/TON
2. Prompt for custom ticker addition

_Data touched:_ User, WatchlistEntry

### Alert Setup
_Trigger:_ alert_setup

1. Select coin from watchlist
2. Choose alert type (threshold/percent-change)
3. Set numeric value and time window (if applicable)

_Data touched:_ AlertRule

### Daily Digest
_Trigger:_ scheduled_digest

1. Compile watchlist prices with notable changes
2. Format summary respecting quiet hours

_Data touched:_ User, WatchlistEntry

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Telegram user with preferences and metrics
  - fields: telegram_id, display_name, notification_settings, last_digest_time
- **WatchlistEntry** _(retention: persistent)_ — Cryptocurrency ticker with user preferences
  - fields: ticker, display_name, nickname, added_at
- **AlertRule** _(retention: persistent)_ — Price alert configuration with cooldown tracking
  - fields: type, direction, value, time_window, last_triggered_at, cooldown_duration
- **OwnerMetrics** _(retention: persistent)_ — Aggregated usage statistics
  - fields: total_users, active_users_30d, top_tickers, alert_counts

## Integrations

- **Telegram** (required) — User notifications and inline buttons
- **PriceDataProvider** (required) — Cryptocurrency price API with retry logic
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- /owner_stats - Show aggregated usage metrics
- /owner_alerts - View top-triggered alerts

## Notifications

- Price threshold crossed alert
- Percent change alert
- Daily digest summary
- Error notifications for invalid tickers

## Permissions & privacy

- All user data is private and not shared
- Quiet hours suppress notifications during specified window
- Watchlist entries are encrypted at rest

## Edge cases

- Unknown ticker validation with suggestions
- API rate limiting during price checks
- Alert deduplication during price oscillations

## Required tests

- Verify alert suppression during quiet hours
- Test percent-change detection across time windows
- Validate cooldown expiration behavior

## Assumptions

- Default 6-hour alert cooldown
- 1-hour percent-change window
- 100-entry watchlist limit
