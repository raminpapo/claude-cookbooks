# Documentation: docker-compose.yml

## File Metadata

- **Path:** `claude_agent_sdk/observability_agent/docker/docker-compose.yml`
- **Size:** 492 bytes
- **Lines:** 18
- **Type:** application/yaml

## Original Source

```yaml
services:
  observability-agent:
    build: 
      context: ../..
      dockerfile: observability_agent/docker/Dockerfile
    ports:
      - "8001:8000"  # Different port to avoid conflict with research agent
    env_file:
      - ../../.env
    environment:
      - DOCKER_HOST=unix:///var/run/docker.sock
    volumes:
      # Mount Docker socket for MCP server containers
      - /var/run/docker.sock:/var/run/docker.sock
    dns:
      - 8.8.8.8
      - 8.8.4.4
    restart: unless-stopped
```

## High-Level Overview

This is a configuration file.



## Performance & Security Notes

- No obvious security concerns detected

## Related Files

- No explicit file references found


## Tests & Usage

- No test framework detected
- No specific test execution instructions available
