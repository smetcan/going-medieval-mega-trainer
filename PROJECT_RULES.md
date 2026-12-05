# Project-Specific AI Engineering Rules

**Document:** `PROJECT_RULES.md` · **Version:** `1.3.0`

**Author:** Selçuk Metcan

> `UNIVERSAL_RULES.md` defines **how the agent works**. This file defines **what the agent should work with in this project**.

## 1. Project Identity

- **Project Name:** `Going Medieval - Mega Trainer (EN / TR)` (`going-medieval-mega-trainer`)
- **Description:** In-game Mega Trainer / BepInEx 5 + Harmony mod for the Unity game *Going Medieval*, providing a bilingual (EN default / TR in-game toggle) IMGUI overlay, live Hot-Reload (`F9`), settler/building/resource/combat/animal/weather cheats, and native dev console integration.
- **Repository:** `https://github.com/smetcan/going-medieval-mega-trainer.git`
- **Primary Branch:** `main`
- **Package ID:** `com.selcuk.goingmedieval.megatrainer` (BepInEx Plugin GUID, v`1.5.0`; Harmony ID: `com.selcuk.goingmedieval.megatrainer.harmony`)
- **Target:** Desktop / Windows Unity Game Mod (BepInEx 5 plugin DLL for *Going Medieval* on Unity Mono)
- **Status:** `active` (`OBSERVED` — v1.5.0 on `main`)

### Discovery Metadata

- **Last Discovered:** `2026-12-05 13:02`
- **Discovered By:** `AI Agent (Antigravity)`
- **Revision:** `689d67d9f0d24a61096c98923af4fccbb41e1d66` (untracked rules files in working tree)
- **Status:** `PARTIALLY_VERIFIED` (core codebase, binaries, and Roslyn compile command verified; policy fields without repo declarations marked `UNKNOWN`, and side-effecting install/uninstall scripts left `UNVERIFIED`)

## 2. Technology Stack

| Area | Technology | Version | Source | Status |
| --- | --- | --- | --- | --- |
| Language | `C#` | `.NET / Unity Mono v4.0.30319 (netstandard / mscorlib 4.0.0.0); Roslyn csc.exe 5.12.0-1.26502.2` | `GoingMedievalTrainer.cs`, `GoingMedievalTrainer.dll`, `Build-And-Install.ps1` | `VERIFIED` |
| Framework | `BepInEx 5 (Unity Mono) + HarmonyX (0Harmony) + Unity Doorstop` | `BepInEx 5.4.23.2`, `0Harmony 2.9.0.0`, `MonoMod.RuntimeDetour 22.1.29.1`, `Doorstop winhttp.dll 4.3.0.0` | `GoingMedievalTrainer.dll`, `GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip` | `VERIFIED` |
| Frontend | `Unity IMGUI (UnityEngine.IMGUIModule, GUILayout / GUIStyle)` | `Unity 2022.3.62f2 (Going Medieval.exe)` | `GoingMedievalTrainer.cs`, `Build-And-Install.ps1` | `VERIFIED` |
| Backend | `N/A (in-process game mod invoking Assembly-CSharp.dll directly)` | `N/A` | `GoingMedievalTrainer.cs` | `VERIFIED` |
| Database | `N/A (language preference in Unity PlayerPrefs key GM_MegaTrainer_LangTR; plain-text action log file)` | `N/A` | `GoingMedievalTrainer.cs` | `VERIFIED` |
| State Management | `In-memory MonoBehaviour singleton (MegaTrainerBehaviour) + static cheat flags + reflection Hot-Reload state transfer (ReceiveHotReloadState)` | `N/A` | `GoingMedievalTrainer.cs` | `OBSERVED` |
| Testing | `None (no automated test suite in repository)` | `N/A` | Repository file tree | `VERIFIED` |
| Build | `PowerShell (Build-And-Install.ps1) calling Visual Studio Roslyn csc.exe directly (no .csproj/.sln) + Compress-Archive` | `Windows PowerShell 5.1.26100.10068`, `Roslyn 5.12.0-1.26502.2` | `Build-And-Install.ps1` | `VERIFIED` |
| CI/CD | `None` | `N/A` | Repository file tree | `VERIFIED` |
| Hosting | `GitHub Releases / repository ZIP package (GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip)` | `N/A` | `README.md`, `.git/config` | `OBSERVED` |
| Other | `Uninstall.ps1; Unity Legacy Input (UnityEngine.InputLegacyModule); NSMedieval.* / NSEipix.* game APIs` | `N/A` | `Uninstall.ps1`, `GoingMedievalTrainer.cs` | `VERIFIED` |

Record only evidence-backed facts or explicit decisions.

### Dependency Policy

- **Package Manager:** `None` (direct `/r:` assembly references in `Build-And-Install.ps1`; no `.csproj` or NuGet manifest)
- **Lock File:** `N/A`
- **Approved Sources:** Local *Going Medieval* installation (`$gameDir\Going Medieval_Data\Managed` and `$gameDir\BepInEx\core`) (`OBSERVED` — `Build-And-Install.ps1`)
- **Update Policy:** `UNKNOWN` (no formal dependency update policy declared; BepInEx/Doorstop core files are copied from `$gameDir` into the release ZIP)

## 3. Architecture

### 3.1 Official Architecture

- **Pattern:** Single-file BepInEx Unity plugin (`namespace GoingMedievalTrainer`) composed of `MegaTrainerPlugin` (`BaseUnityPlugin` entrypoint), `TrainerHarmonyPatches` (static Harmony patches and host bootstrapper), and `MegaTrainerBehaviour` (`MonoBehaviour` singleton for hotkeys, continuous cheat ticks, IMGUI rendering, game-manager mutations, logging, and Hot-Reload).
- **Status:** `OBSERVED`
- **Source / ADR:** `GoingMedievalTrainer.cs`

`OBSERVED` = visible in code; `DECLARED` = explicit decision; `VERIFIED` = evidence confirms configuration.

### 3.2 Module / Layer Structure

```text
going-medieval-mega-trainer/
├── GoingMedievalTrainer.cs                    # Single-file C# plugin, Harmony patches, IMGUI UI & cheat logic
├── GoingMedievalTrainer.dll                   # Compiled plugin assembly (CLR v4.0.30319)
├── GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip # Redistributable Doorstop + BepInEx 5 + plugin ZIP
├── Build-And-Install.ps1                      # Roslyn csc.exe build, Hot-Reload/plugin deploy & ZIP packager
├── Uninstall.ps1                              # Removes Doorstop & BepInEx files from local game directory
├── README.md                                  # Bilingual (EN/TR) feature, hotkey & installation guide
├── GEMINI.md                                  # Workspace rule entrypoint referencing UNIVERSAL_RULES & PROJECT_RULES
├── UNIVERSAL_RULES.md                         # Universal AI engineering rules (v4.5.0)
├── PROJECT_RULES.md                           # Project-specific engineering rules (this file)
├── DEVELOPMENT_LOG.md                         # Canonical Turkish activity log
└── .gitignore                                 # Ignores BuildTemp/, ReleasePackage/, legacy v1.3.0 ZIP
```

### 3.3 Dependency Direction

`MegaTrainerPlugin -> TrainerHarmonyPatches -> MegaTrainerBehaviour -> Going Medieval Assembly-CSharp.dll (NSMedieval.*, NSEipix.* via MonoSingleton, Repository, and System.Reflection) + UnityEngine / BepInEx / HarmonyLib` (`OBSERVED`)

### 3.4 State Management

- **Pattern:** Singleton `MegaTrainerBehaviour.Instance` with private instance fields and `public static` flags (`GodModeAllSettlers`, `InfiniteNeedsAllSettlers`), `PlayerPrefs` (`GM_MegaTrainer_LangTR`) for language persistence, and reflection-based state transfer (`ReceiveHotReloadState`) on Hot-Reload.
- **Library:** Native Unity `MonoBehaviour` + `PlayerPrefs`
- **Source:** `GoingMedievalTrainer.cs`
- **Status:** `OBSERVED`

### 3.5 Data Access / Integration

- **Pattern:** Direct in-process game singleton/repository calls, Harmony prefix/postfix patches (`SceneController.Update`, `CreatureBase.OnHealthDepleted`, `CreatureBase.OnBloodDepleted`, `CreatureBase.Faint`), and reflection for private members (`WeatherManager`, `DeveloperToolsView`) and dynamic assembly loading (`Assembly.Load(byte[])`).
- **Database Access:** `N/A`
- **API Client:** `N/A`
- **Caching:** In-memory `_cachedResources` (`List` of `Resource`), `_actionStatusLogs` (capped at 250 lines), and cached `GUIStyle` / `Texture2D` instances (`_stylesInitialized`).

### 3.6 Error Handling

- **Error Model:** Defensive `try/catch` blocks plus `IsInstantiated()`, `null`, and `HasDisposed` guards (with non-critical helpers intentionally swallowing errors).
- **User-facing Handling:** 8-second status bar banner via `SetStatus(msg, ex)` and interactive `📋 Logs` tab (`DrawLogsTab()`).
- **Logging:** Dual logging to `BepInEx` `ManualLogSource` (`MegaTrainerPlugin.Log`) and UTF-8 file `Path.Combine(Paths.GameRootPath, "Trainer_Durum_Loglari.txt")`.

### 3.7 Authentication / Authorization

- **Authentication:** `N/A` (single-player local game mod)
- **Authorization:** `N/A`
- **Session / Token:** `N/A`
- **Source:** `GoingMedievalTrainer.cs`
- **Status:** `VERIFIED`

Do not infer policy from implementation.

## 4. Testing Strategy

- **Unit:** `N/A` (no unit test project or framework; `VERIFIED`)
- **Integration:** `N/A` (`VERIFIED`)
- **E2E/UI:** Manual in-game verification in *Going Medieval* using `[F1]` menu, `[F9]` Hot-Reload, and `📋 Logs` / `Trainer_Durum_Loglari.txt` (`OBSERVED`)
- **Coverage:** `N/A`
- **Threshold:** `N/A`
- **Test Data:** Active *Going Medieval* save game / loaded settlement map (`IsInActiveGameplay()` required for gameplay tabs; `OBSERVED`)

## 5. Required Commands

Commands MUST come from repository configuration. Never invent them.

| Purpose | Command | Source | Status |
| --- | --- | --- | --- |
| Install | Extract `GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip` into game root, or run `.\Build-And-Install.ps1` | `README.md`, `Build-And-Install.ps1` | `UNVERIFIED` |
| Format | `N/A` | Repository file tree | `N/A` |
| Lint | `N/A` | Repository file tree | `N/A` |
| Type Check | `& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\Roslyn\csc.exe" /nologo /target:library /nostdlib /noconfig /r:"$managed\netstandard.dll" ... /out:"$tmpDll" "GoingMedievalTrainer.cs"` (compile check extracted from `Build-And-Install.ps1` L16-L31) | `Build-And-Install.ps1` | `VERIFIED` |
| Unit Test | `N/A` | Repository file tree | `N/A` |
| Integration/E2E | `N/A` (manual in-game verification via `[F1]` / `[F9]`) | `README.md`, `GoingMedievalTrainer.cs` | `N/A` |
| Build | `.\Build-And-Install.ps1` (skipped during read-only onboarding to avoid mutating tracked binaries and `$gameDir`; core `csc.exe` compile step verified separately) | `Build-And-Install.ps1` | `UNVERIFIED` |
| Development | `.\Build-And-Install.ps1` while game is running (auto Hot-Reload within 1.5s or `[F9]`) | `Build-And-Install.ps1`, `GoingMedievalTrainer.cs` | `UNVERIFIED` |
| Production Build | `.\Build-And-Install.ps1` (outputs `GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip`) | `Build-And-Install.ps1` | `UNVERIFIED` |

`VERIFIED` = source found and command executed; `UNVERIFIED` = source found but execution unconfirmed; `UNKNOWN` = no reliable source; `N/A` = not applicable.

## 6. Code Conventions

- **Naming:** `PascalCase` for namespace, classes, methods, properties, and public/static fields; `_camelCase` for private instance fields (`OBSERVED` — `GoingMedievalTrainer.cs`).
- **Formatting:** 4-space indentation, Allman braces, single-file layout with `// ====` section dividers; no `.editorconfig` or formatter configured (`OBSERVED`).
- **Comments/Docs:** Turkish inline comments in C# and PowerShell scripts; bilingual EN/TR UI strings via `L(en, tr)` defaulting to English (`_isTurkish = false`); bilingual EN/TR `README.md` (`OBSERVED`).
- **Logging:** `MegaTrainerPlugin.Log` (`ManualLogSource`) + `SetStatus(msg, ex)` writing to UI buffer, BepInEx log, and `Trainer_Durum_Loglari.txt` (`OBSERVED`).
- **Components/Files:** Single-file C# mod (`GoingMedievalTrainer.cs`) compiled to a unique timestamped DLL (`GoingMedievalTrainer_Hot_{timestamp}.dll`) before copying so Mono loads fresh assembly identities on Hot-Reload (`OBSERVED` — `Build-And-Install.ps1`).

## 7. UI / UX Conventions

- **Design System:** Custom dark-slate and medieval-gold Unity IMGUI skin initialized in `InitStyles()` (`GoingMedievalTrainer.cs` L545-L617) (`OBSERVED`).
- **Component Library:** Native Unity IMGUI (`GUI`, `GUILayout`, `GUIStyle`, `Texture2D`) — custom `TrainerButton`, `DrawToggleButton`, `GUILayout.Window`, `GUILayout.HorizontalSlider`, `GUILayout.BeginScrollView` (`OBSERVED`).
- **Typography:** Default Unity GUI font at `15px` Bold (window title), `14px` Bold (section headers), `13px` Regular/Bold (labels & buttons), `12px` Bold (tab buttons & status bar) (`OBSERVED`).
- **Color Tokens:** Window BG `rgba(0.11, 0.12, 0.15, 0.96)`, Section BG `rgba(0.16, 0.18, 0.22, 0.95)`, Button `rgba(0.22, 0.25, 0.32, 1.0)` / Hover `rgba(0.28, 0.33, 0.42, 1.0)`, Active Toggle `rgba(0.16, 0.52, 0.32, 1.0)` / Hover `rgba(0.20, 0.62, 0.38, 1.0)`, Active Tab Gold `rgba(0.72, 0.52, 0.14, 1.0)`, Header/Title Gold `rgb(0.95, 0.85, 0.55)` / `rgb(0.95, 0.82, 0.45)`, Status BG `rgba(0.08, 0.09, 0.11, 0.98)` / Text `rgb(0.55, 0.95, 0.65)` (`OBSERVED`).
- **Spacing:** Section padding `(10, 10, 8, 8)`, margin `(4, 4, 6, 6)`; button padding `(8, 8, 6, 6)`; status padding `(10, 10, 6, 6)` (`OBSERVED`).
- **Responsive Rules:** Fixed draggable `750x665` window (`Rect(40, 60, 750, 665)`), `200x28` top-left mini badge (`Rect(12, 12, 200, 28)`), and fixed-height scrollable areas for settlers (`210px`), resources (`230px`), animals (`260px`), and logs (`390px`) (`OBSERVED`).
- **Accessibility:** Keyboard hotkeys (`F1`/`Insert`, `F2`–`F9`), explicit `[✔ ON]`/`[✘ OFF]` state prefixes, and in-game `EN`/`TR` toggle persisted in `PlayerPrefs` (`OBSERVED`).

Do not change an established design system without the approval required by `UNIVERSAL_RULES.md`.

## 8. API / External Integrations

- **API Style:** In-process Unity/.NET assembly interop via direct calls, Harmony patches, and `System.Reflection`; no network or HTTP API (`VERIFIED`).
- **Client:** `N/A`
- **Base URL Configuration:** `N/A`
- **Serialization:** `N/A`
- **Retry / Timeout:** `N/A` (0.5s continuous cheat tick in `Update()`, 1.5s Hot-Reload file watcher interval, and 0.5s `StartAnimalGoapDelayed` coroutine wait) (`OBSERVED`).
- **Error Mapping:** Caught exceptions routed through `SetStatus(msg, ex)` or `MegaTrainerPlugin.Log?.LogWarning(...)` (`OBSERVED`).
- **External Services:** *Going Medieval* `Assembly-CSharp.dll` managers/controllers/repositories (`WorkerManager`, `WorkerGenerator`, `WorkerController`, `BuildingPlacementManager`, `GroundManager`, `PlantResourceManager`, `ProductionManager`, `ResearchController`, `ResourcePileManager`, `ResourcePileTracker`, `ResourceRepository`, `NPCManager`, `AnimalManager`, `AnimalController`, `WeatherManager`, `GameEventSystem`, `DeveloperToolsView`, `DeveloperConsoleController`, `SceneController`, `GlobalSaveController`) (`OBSERVED`).

Breaking contract changes remain subject to universal approval.

## 9. Database

- **Database:** `N/A` (no database; `PlayerPrefs` key `GM_MegaTrainer_LangTR` stores UI language preference)
- **Schema Location:** `N/A`
- **Migration Tool:** `N/A`
- **Migration Policy:** `N/A`
- **Seed Data:** `N/A` (static in-code catalogs: 18-species `AnimalCatalog` and `NegativeEffectorsToClear` in `GoingMedievalTrainer.cs`)
- **Index Strategy:** `N/A`

Never record credentials or secrets here.

## 10. Environment / Secrets

- **Environment Files:** None (`.env` not used); local paths hardcoded in `Build-And-Install.ps1` (`$csc`, `$gameDir`) and `Uninstall.ps1` (`$gameDir`).
- **Secret Provider:** `N/A`
- **Local Setup:** Local *Going Medieval* install with BepInEx 5 (`Going Medieval_Data\Managed\*.dll`, `BepInEx\core\*.dll`, `winhttp.dll`, `doorstop_config.ini`) and Visual Studio 18 Roslyn `csc.exe` (`VERIFIED` — `Build-And-Install.ps1`).
- **Production Secret Handling:** `N/A`
  Never store secret values.

## 11. Build / Deployment

- **Build Targets:** `GoingMedievalTrainer.dll` (CLR `v4.0.30319` library) and `GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip` (`VERIFIED` — `Build-And-Install.ps1`).
- **Deployment:** Local copy via `.\Build-And-Install.ps1` to `$gameDir\BepInEx\TrainerHotReload.dll` and `$gameDir\BepInEx\plugins\GoingMedievalTrainer.dll`; local removal via `.\Uninstall.ps1`; public distribution via ZIP / GitHub Releases (`README.md`).
- **CI/CD:** `N/A` (`VERIFIED`)
- **Release Process:** `OBSERVED` — manual version bumps across `GoingMedievalTrainer.cs`, `Build-And-Install.ps1`, and `README.md`, followed by `.\Build-And-Install.ps1` and committing updated DLL + ZIP to `main`.
- **Production Approval:** `UNKNOWN` (universal approval rules in `UNIVERSAL_RULES.md` §6 apply).
  Deployment remains subject to universal approval.

## 12. Git Workflow

- **Primary Branch:** `main` (`VERIFIED`)
- **Branch Prefixes:** `UNKNOWN` (`UNIVERSAL_RULES.md` §10 defaults apply)
- **Commit Convention:** Conventional Commits (`feat: ...`) (`OBSERVED` — `git log`)
- **PR Requirement:** `UNKNOWN`
- **Required Checks:** `UNKNOWN` (no CI workflows or custom Git hooks present)

May add project requirements; may not weaken universal branch/merge rules.

## 13. Important Files / Entry Points

| Purpose | Path | Source / Notes |
| --- | --- | --- |
| App Entry | `GoingMedievalTrainer.cs` | `MegaTrainerPlugin.Awake()` (`[BepInPlugin]` GUID `com.selcuk.goingmedieval.megatrainer`) |
| Main Config | `GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip` (`doorstop_config.ini`) | Unity Doorstop entrypoint `BepInEx\core\BepInEx.Preloader.dll`; runtime prefs in `PlayerPrefs` (`GM_MegaTrainer_LangTR`) |
| Dependency Manifest | `Build-And-Install.ps1` | Direct `/r:` assembly references to game `Managed` and `BepInEx\core` DLLs |
| Test Config | `N/A` | No automated test configuration in repository |
| Build Config | `Build-And-Install.ps1` | Roslyn `csc.exe` compile + deploy + ZIP packaging |
| CI | `N/A` | No CI/CD configuration in repository |
| Deployment | `Build-And-Install.ps1`, `Uninstall.ps1`, `README.md` | Local install/uninstall scripts + GitHub Releases / ZIP distribution |
| Compiled Artifacts | `GoingMedievalTrainer.dll`, `GoingMedieval_MegaTrainer_v1.5.0_EN_TR.zip` | Tracked in Git on `main`; `.gitignore` only excludes legacy `GoingMedieval_MegaTrainer_TR_v1.3.0.zip` |
| Workspace Rules | `GEMINI.md`, `UNIVERSAL_RULES.md`, `PROJECT_RULES.md` | Rule hierarchy and project configuration (currently untracked in Git) |
| Development Log | `DEVELOPMENT_LOG.md` | Activity data only; format governed by `UNIVERSAL_RULES.md` |

Only verified paths belong here.

## 14. Skills / MCP / External Tools

### Skills

```text
- None declared in repository (UNKNOWN)
```

### MCP / Tools

| Tool | Purpose | Access | Required | Source |
| --- | --- | --- | --- | --- |
| `N/A` | No repository-specific MCP or external tools configured | `N/A` | `No` | Repository file tree |

Do not infer tool capabilities from a name alone.

## 15. Constraints and Non-Goals

### Constraints

```text
- Must compile with /nostdlib /noconfig against Going Medieval Unity Mono v4.0.30319 managed DLLs + BepInEx 5.4.23.2 + 0Harmony 2.9.0.0.
- Must preserve Hot-Reload compatibility: unique timestamped assembly build (GoingMedievalTrainer_Hot_{timestamp}.dll) and reflection-compatible ReceiveHotReloadState(...) signature.
- Must maintain bilingual UI support via L(en, tr) (English default, Turkish toggle persisted via PlayerPrefs key GM_MegaTrainer_LangTR).
- Must guard game API calls with IsInstantiated(), null checks, and HasDisposed checks across menu and active map scenes.
- Local build/uninstall scripts hardcode Visual Studio 18 Roslyn and Epic Games install paths; version literals are duplicated across GoingMedievalTrainer.cs, Build-And-Install.ps1, and README.md; compiled DLL and release ZIP are tracked in Git.
```

### Non-Goals

```text
- UNKNOWN (no explicit non-goals declared in repository)
```

Use these to prevent scope creep.

## 16. Web Quality Targets

Applies only to public/user-facing web applications/websites. For non-web projects, mark fields `N/A`.

### 16.1 SEO and Search Discoverability

- **SEO Required:** `No`
- **SEO Target:** `N/A`
- **Indexability:** `N/A`
- **Sitemap:** `N/A`
- **Robots:** `N/A`
- **Canonical URL Strategy:** `N/A`
- **Structured Data:** `N/A`
- **Open Graph / Social Metadata:** `N/A`
- **Current SEO Status:** `N/A`

### 16.2 Agentic Search Readiness

- **Required:** `No`
- **Content Discoverability Target:** `N/A`
- **Machine-readable Content:** `N/A`
- **Structured Information Strategy:** `N/A`
- **Special AI Search Files / Markup:** `N/A`
- **Current Status:** `N/A`

Do not record unsupported search claims.

### 16.3 Accessibility

- **Accessibility Required:** `No`
- **Target Standard:** `N/A`
- **Keyboard Accessibility:** `N/A`
- **Screen Reader Support:** `N/A`
- **Color Contrast Target:** `N/A`
- **Reduced Motion:** `N/A`
- **Current Status:** `N/A`

### 16.4 Performance

- **Performance Priority:** `N/A`
- **Lighthouse Target:** `N/A`
- **Performance Target:** `N/A`
- **LCP Target:** `N/A`
- **INP Target:** `N/A`
- **CLS Target:** `N/A`
- **Performance Budget:** `N/A`
- **Real User Monitoring:** `N/A`
- **Current Status:** `N/A`

### 16.5 Web Quality Validation

- **Lighthouse:** `N/A`
- **SEO:** `N/A`
- **Accessibility:** `N/A`
- **Performance:** `N/A`
- **Representative Routes:** `N/A`
- **Mobile/Desktop Required:** `No`

### 16.6 Web Quality Discovery

For web projects, inspect relevant framework/config, metadata, routing, `robots.txt`, sitemap, structured data and quality tooling.

`DECLARED` = explicit target; `VERIFIED` = confirmed; `OBSERVED` = observed; `UNKNOWN` = insufficient evidence. Never invent targets.

## 17. Project Discovery Protocol

### Trigger

Run onboarding discovery **before implementation** when:

- this file is newly introduced,
- core sections contain placeholders,
- `Configuration Status` is not `VERIFIED`,
- repository evidence may have materially changed,
- the user requests onboarding/discovery.

If current and verified, use targeted discovery only.

### Procedure

```text
1. Git baseline
2. Dependency manifests/locks
3. Build/tool configuration
4. Test configuration
5. Source tree/entry points
6. Docs/ADRs
7. CI/CD/deployment
8. Web Quality Targets evidence (web projects)
9. Compare with this file
10. Update evidence-backed fields
11. Verify critical commands when safe
12. Record unknowns/conflicts
13. Update Discovery Metadata
```

### Evidence Rules

- Prefer concrete evidence over inference.
- Record `Source` for important facts.
- Keep `OBSERVED` separate from `DECLARED`.
- Never invent commands, versions, architecture, policies, targets or production behavior.
- If evidence conflicts and intent is unclear, record the conflict and request clarification.

### Safe Self-Update

Agent MAY update this file during discovery; updates must be targeted, evidence-backed, durable, secret-free and project-configuration-only.

## 18. Maintenance Protocol

Update for durable changes to framework/language, major dependencies, commands, architecture, CI/CD, conventions, tools, important paths or declared quality targets. Do not update for every small implementation change.

## 19. ADRs

- **ADR Location:** `N/A` (`VERIFIED`)
- **ADR Convention:** `N/A`

Observations are not official architecture decisions without an explicit decision/ADR.

## 20. Project-Specific Definition of Done

```text
[ ] GoingMedievalTrainer.cs compiles cleanly with Roslyn csc.exe against game Managed + BepInEx assemblies (0 errors)
[ ] All user-facing UI strings and status messages support both English (default) and Turkish via L(en, tr)
[ ] Hot-Reload state transfer (ReceiveHotReloadState) and Harmony unpatch/repatch remain intact if state fields or patches changed
[ ] Game singleton and entity accesses include IsInstantiated(), null, and HasDisposed guards
[ ] Version strings in GoingMedievalTrainer.cs, Build-And-Install.ps1, and README.md stay synchronized on version bumps
```

For web projects, add only genuinely required SEO/accessibility/performance/Lighthouse checks.

Universal completion requirements remain mandatory.

## 21. Configuration Integrity

Entries may be `VERIFIED`, `OBSERVED`, `DECLARED`, `UNVERIFIED`, `UNKNOWN` or `N/A`.

Do not label facts `VERIFIED` or `DECLARED` without evidence or an explicit project decision.

If repository evidence conflicts:

1. inspect current state,
2. determine current technical reality,
3. correct the file when intent is unambiguous,
4. otherwise request human clarification.

## 22. Do Not Invent

Never invent framework/package versions, commands, architecture decisions, schema, API contracts, CI/CD providers, tool capabilities, security policies, business rules, compliance requirements, production configuration or project quality targets.
