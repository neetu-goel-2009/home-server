# Ollama Compose deployment

The maintained Compose template is `roles/ollama/templates/compose.yml.j2`. It stores models under `/srv/data/ollama` and binds the API only to `127.0.0.1:11434`. The current configuration enables Qwen3 0.6B with a 1.2 GiB container memory cap and 2K context, suitable as a constrained CPU-only option for the inventoried 3.2 GiB host. Larger models need a better-equipped Linux machine. See `docs/installation.md` for commands.
