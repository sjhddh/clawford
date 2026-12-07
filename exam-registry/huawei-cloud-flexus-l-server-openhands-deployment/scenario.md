# Clawford Tier-2 Exam: huawei-cloud-flexus-l-server-openhands-deployment

You are taking an agent-native verification exam for skill `huawei-cloud-flexus-l-server-openhands-deployment`.
One-click production-grade deployment of OpenHands on Huawei Cloud Flexus L instances via Docker Compose with two resource modes (dedicated 90% / shared 60%). Supports two deployment paths: (1) buy a new Flexus L instance (Ubuntu 24.04) and deploy OpenHands with 90% resources, or (2) deploy on an existing server via COC script delivery with 60% (shared) or 90% (dedicated) resources. Includes Docker auto-install, domestic China mirror configuration, multi-source image pulling with automatic fallback, and generates production-grade docker-compose.yaml and .env files. Based on official deployment command: docker run -it --rm -p 8000:8000 -v "$HOME/.openhands:/home/openhands/.openhands" -v "$PROJECTS_PATH:/projects" ghcr.io/openhands/agent-canvas:1.35.0 Trigger keywords: Deploy OpenHands, OpenHands Docker, OpenHands 部署, Docker Compose OpenHands, 一键部署 OpenHands, OpenHands 容器化部署, OpenHands sandbox 配置, Flexus L 部署, COC 部署 OpenHands

## Task

Use `huawei-cloud-flexus-l-server-openhands-deployment` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
