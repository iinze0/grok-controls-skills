---
name: docker-controls
description: "Help with Docker — Compose snippets, cleanup commands, log/exec patterns, and multi-stage tips. Use when the user asks about Docker or Compose workflows. The agent cannot control the user's Docker daemon."
type: workflow
lifecycle: active
---

# Docker Controls

Provide exact docker and docker compose commands.

## When answering

1. Lead with the command.
2. Prefer compose for multi-container.
3. Never claim you ran Docker on the user's machine.

## Common commands

```bash
docker ps
docker compose up -d
docker compose logs -f
docker exec -it <container> sh
docker system prune
```

## Cleanup

```bash
docker compose down -v
docker volume prune
```

## Safety

Warn before prune commands that remove volumes or images.
