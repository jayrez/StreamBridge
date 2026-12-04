# Data model (draft)
- Provider: id, kind, configured endpoint reference, secret reference (external only), enabled. Admin-only config.
- MediaItem: provider_id + opaque item_id, title, type, duration, art ref. No tokens; fetched on demand.
- PlaybackSession: id, owner_subject, provider/item keys, mode, status, position_ms, expiry, last_seen. Transitions created -> ready -> playing/paused -> ended/failed/expired.
- Receiver: id, owner_subject, session_id nullable, capabilities, last_seen. Receiver IDs unguessable; scoped ownership.
- PairingToken: hashed token, owner_subject, receiver_id, expiry, consumed_at; atomic consume; bounded attempts.
- RemoteApp: id, configured service reference, enabled, limits. No client-supplied destination.
- PlaybackEvent: session_id, event kind, elapsed/duration, bounded client measurements, timestamp; short retention, no URL or token labels.
SQLite migrations enforce unique IDs and ownership queries. Do not store media credentials or raw media. Default telemetry aggregate; retention configurable. Expiry and cleanup tested.
