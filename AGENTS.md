# AGENTS

- Voie de livraison : « sans PR » (`tier = 0` dans `.agents/workflow.toml` sur `origin/main`).
- Chemins directs (`direct_paths`) : `["**"]`.
- Livrer les commits locaux vérifiés (`verify_fast` : validation JSON de `plugins/follow-ups/plugin.json`) directement sur `main` via `trunk-land` (jamais de `git push` brut vers `main`, bascule en branche typée et PR sur tout refus).
