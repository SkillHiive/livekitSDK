# livekitSDK (SkillHiive/livekitSDK)

LiveKit server configuration for SkillHiive rooms and cubicles: one `livekit.yaml`, deployed with Docker Compose, served at `rooms.skillhiive.com`. Rooms are never recorded.

The global rules in `../CLAUDE.md` and `../docs/brief.md` apply here. The name is SkillHiive, two i's.

## Notes

- `livekit.yaml` and `docker-compose.yml` are the whole project. `.env` holds secrets: never read it; `.env.example` shows the shape.
- The README plans Prometheus metrics and structured logging (Phase 2). The brief now says servers keep operational logs for security and faults, never to analyse people. Structured logging at `info` is already on, so what needs the owner's yes is anything that ships logs off the host, expands what is logged, or adds analytics. Log rotation must stay capped at 30 days to match the privacy policy.
- Room limits (12 per room) and codecs are relied on by `backend` and `platform`. Post an `ask` to both before changing them.

## Licence

`AGPL-3.0-only` (`LICENSE`, README). Configs with real secrets or StarWalk internals never go in this repo (G11).
