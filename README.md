# SkillHive LiveKit SDK

LiveKit Server Configuration for SkillHive - Single YAML, Docker Compose deployed.

## Quick Start

```bash
# Copy example env
cp .env.example .env

# Edit .env with your values
# Then deploy:
docker compose up -d
```

## Configuration

All configuration is in `livekit.yaml`. Environment variables in `.env` are substituted at runtime.

### Phase 1: Config Hardening ✅
- Room participant limit (12 max)
- Simulcast for adaptive bitrate
- TURN server for restrictive NATs
- Codec preferences (VP8/VP9/opus)

### Phase 2: Observability (planned)
- Prometheus metrics on :9090/metrics
- Webhook callbacks to Backstage
- Structured JSON logging
- Health check endpoint on :7881/health

### Phase 3: Scale Hardening (planned)
- Resource limits (2 CPU, 4Gi RAM)
- Redis clustering
- Load balancer config docs

### Phase 4: Advanced Features (planned)
- Egress (recording to S3)
- Ingress (RTMP/SIP ingest)
- Analytics export

## Deployment

```bash
# Ensure Tailscale network exists
docker network create skillhiive-tailnet --driver=bridge --opt com.docker.network.driver.mtu=1500

# Deploy
docker compose up -d

# Check health
curl http://localhost:7881/health
curl http://localhost:9090/metrics
```

## TURN Server

The TURN server (coturn) runs as a separate container. Configure in `.env`:

```bash
TURNSERVER_CREDENTIAL=your_turn_password
```

## Webhook Integration

Configure webhook endpoint in `livekit.yaml`:

```yaml
webhook:
  urls:
    - "https://api.skillhiive.com/v1/livekit/webhook"
  events:
    - "room_started"
    - "room_finished"
    - "participant_joined"
    - "participant_left"
    - "track_published"
    - "track_unpublished"
  api_key: "LIVEKIT_WEBHOOK_API_KEY"
```

## License

GNU Affero General Public License v3.0 (`AGPL-3.0-only`). See `LICENSE`. The SkillHiive name and logo are trademarks and are not covered by the code licence.
