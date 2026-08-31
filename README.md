# SkillHiive LiveKit Wrapper

LiveKit server configuration and deployment assets for **SkillHiive**'s real-time communication infrastructure.

This repository contains the production configuration for the LiveKit SFU (Selective Forwarding Unit) that powers live audio/video rooms, streaming, and real-time collaboration features across SkillHiive Web and SkillHiive Mobile.

## Purpose

SkillHiive uses LiveKit for:
- Live learning sessions and workshops
- Real-time collaboration in community spaces
- Audio/video communication between learners and mentors
- Screen sharing and presentation streaming

## Configuration

The primary configuration file is `livekit.yaml` which defines:

- **Port & Network** — Server port, Redis address for clustering, UDP/TCP media port ranges
- **Authentication** — API keys and secrets for room access control
- **Room Behavior** — Auto-creation, empty room timeouts, participant departure handling
- **Logging** — Structured JSON logging with configurable levels

All sensitive values (IP addresses, passwords, secrets) are parameterized and should be provided via environment variables or a secrets manager at deployment time.

## Deployment

This configuration is deployed as part of the SkillHiive infrastructure. The LiveKit server runs independently and is accessed by both the Web and Mobile clients via the LiveKit client SDKs.

### Environment Variables Required

| Variable | Description |
|----------|-------------|
| `PORT` | LiveKit server port (default 7880) |
| `IP` | Redis host address |
| `REDIS_PORT` | Redis port (default 6379) |
| `REDIS_USERNAME` | Redis username (if auth enabled) |
| `REDIS_PASSWORD` | Redis password |
| `RANGE_START` | UDP port range start for media |
| `RANGE_END` | UDP port range end for media |
| `FALLBACK_PORT` | TCP fallback port |
| `PUBLIC_IP` | Server's public IP address |
| `KEY` / `SECRET` | API key pair for room token generation |

## Related Repositories

- **[SkillHiive Web](https://github.com/skillhiive/web)** — Browser client integrating LiveKit for live sessions
- **[SkillHiive Mobile](https://github.com/skillhiive/mobile)** — Native mobile client with LiveKit integration
- **[SkillHiive API](https://github.com/skillhiive/backend)** — Backend service that generates LiveKit access tokens

## Security Notes

- Never commit actual secrets to this repository
- Rotate API keys periodically
- Restrict Redis access to trusted networks only
- Use TLS in production (configure reverse proxy/load balancer)

## License

AGPLv3 — consistent with the SkillHiive platform license.