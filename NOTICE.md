# Notice

This repository is a standalone copy of **RPG Framework** by **Aizekhan**, used for the game *Elei 1500*.

- Original project: https://github.com/Aizekhan/RPG-Framework
- Original author and copyright holder: Aizekhan ("Copyright (c) 2026 Aizekhan")
- Licence: MIT, see [`LICENSE`](LICENSE) (unchanged) and `Packages/com.aizekhan.rpg-framework/LICENSE.md`
- Starting point: upstream commit `fa71843` (release v0.46.0, 2026-11-09)

## Changes in this copy

- Ported to **Unity 6.7 LTS (6000.7.1f1)**: UniTask 2.5.11, Unity Pipeline 1.2.0, editor-upgraded packages
  (Addressables 4.2.0, Input System 6.7.0, Test Framework 1.9.0, uGUI 2.7.0, Multiplayer 2.5.1); API changes
  (`GetEntityId`, `FindAnyObjectByType`, `FindObjectsByType` without sort mode); test assemblies list their transitive
  framework references (Unity 6.7 Jobs IL post-processor). Same changes as the public fork branch
  https://github.com/janlu89/RPG-Framework/tree/unity-6.7.
- Upstream GitHub Actions workflows removed (`.github/workflows`): they need the upstream Unity licence secrets.
- Verified on Unity 6.7: 0 compile errors, EditMode 2223/2223, PlayMode 25/25, Linux player build of the reference
  game runs without errors.

Modifications Copyright (c) 2026 Gianluca Meola, released under the same MIT licence.
Third-party components keep their own licences (UniTask: MIT; Moq in `Assets/Plugins/Moq`: BSD-3-Clause;
NuGetForUnity: MIT).
