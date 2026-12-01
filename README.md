# Braver Bots AI Weights

Public static weight files for live AI updates in Braver Bots.

- Managed automatically by `Tools/PlayFab/publish_networks.py` in the main game repo.
- Files under `ai/v<N>/` are gzipped neural-network weight matrices (`value-*.json.gz`, `policy-*.json.gz`), referenced by immutable commit SHA from PlayFab Title Data (`AINetworks`).
