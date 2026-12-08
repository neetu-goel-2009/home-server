# Ollama Compose deployment

The maintained Compose template is `roles/ollama/templates/compose.yml.j2`. Ollama is disabled by default, stores models under `/srv/data/ollama`, and binds the API only to `127.0.0.1:11434`. Stage 10 starts the service and downloads configured models only when enabled and the RAM check passes. The currently inventoried home server has 3.2 GiB RAM and is too small for the default 8B model; point inventory at a suitable Linux host first. See `docs/installation.md` for resource guidance and commands.
