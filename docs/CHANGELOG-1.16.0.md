# Retcon's Mod 1.16.0

- **Trains start on their tracks:** `func_tracktrain` and `func_train` begin at their first `path_track` or `path_corner`, facing along the route; entities parented to trains move with them. Fixes TF2 payload carts such as those on High Tower appearing suspended in the air.
- **Passable track trains** no longer block players.
- **Map props:** physics props marked Motion Disabled stay still and solid, and `prop_dynamic` entities that start disabled or are never drawn are omitted.
- These are converter changes. Reconvert maps to apply the fixes; no game-data format bump is required.
- Network protocol remains 15; 1.16.0 plays with 1.12.0–1.16.0.
