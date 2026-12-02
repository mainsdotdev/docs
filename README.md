# Mains documentation

The documentation for [Mains](https://mains.dev), an open-source workspace for AI agents across Code, Work, and Chat. Mates handle recurring work, and Atlas stores Pages, documents, images, and bookmarks.

The site uses [Mintlify](https://mintlify.com). Pages are `.mdx` files with YAML frontmatter. `docs.json` defines navigation and site configuration.

## Structure

- **Guides** covers getting started, core concepts, Mates, Atlas, everyday workflows, scheduling, Mains Connect, Bridge, and preferences.
- **Agents** covers provider setup and provider-specific capabilities.
- **Integrations** covers service connections, plugins, skills, and MCP.

Existing page paths remain stable even when their navigation group changes. In particular, the `/relay/*` paths now describe Mains Connect.

## Local development

Install the Mintlify CLI:

```bash
npm install -g mint
```

Run the preview from this repository:

```bash
mint dev
```

The default preview is `http://localhost:3000`.

Before publishing, run:

```bash
mint validate
mint broken-links
git diff --check
```

Preview changed tables, callouts, steps, and navigation. Every user-facing page should have a title, description, and navigation entry.

## Source of truth

The December 1, 2026 refresh was checked against the [Mains v1.0.0 release](https://github.com/mainsdotdev/mains/releases/tag/v1.0.0) at `a6cffba6c` and the live product site. The audit covers Mates on desktop, web, and iPhone, scheduled and webhook triggers, the native iPhone beta, Atlas bookmarks and tags, document edit requests, and GitHub PR previews. The v1.0.0 tag is the reference for release behavior. The separate `v1.1.0` development checkout has newer iPhone work in progress.

The October 10, 2026 refresh was checked against the sibling `mains` repository at `81588428` (v0.17.0), its current implementation, and the live website. Verify behavior again when the implementation changes.

| Area | Main implementation references in `mains` |
| --- | --- |
| Modes and capabilities | `packages/contracts/src/modes.ts`, desktop mode configuration, provider capability adapters |
| Projects, workspaces, and runs | Backend project/workspace/run modules and desktop workspace UI |
| Mates | `packages/backend/src/modules/assistants`, `packages/contracts/src/assistants.ts`, desktop `features/assistants`, and iPhone `MatesView.swift` and `MateInfoView.swift` |
| Atlas, Pages, and bookmarks | Backend `modules/atlas`, Bridge's Atlas replication tests, and desktop `features/atlas` |
| Provider settings and tools | Backend provider adapters, Mains tool registry, desktop provider settings |
| Connections and task context | Backend connections/sync modules and desktop Tasks UI |
| Pulse, webhooks, and Auto Sync | Backend Pulse and automation modules, desktop `features/pulse`, and `apps/webhooks` |
| Mains Connect, server, and iPhone | Backend transport, `apps/server`, the native SwiftUI app in `apps/ios`, and desktop backend settings |
| Bridge | `apps/bridge` (hub), `packages/backend/src/modules/bridge`, `packages/contracts/src/bridge*.ts`, `apps/server/src/bridge-cli.ts`, desktop `features/bridge`, the `/bridge` route, and `features/settings/components/bridge*` |
| Browser, Lens, voice, and shortcuts | Desktop main-process services and renderer feature/settings modules |

The Bridge pages (`bridge/*`) were added on October 20, 2026 and re-checked on October 27, 2026 against the sibling `mains` repository at `6999d21f` on its `v0.20` branch. Bridge is a closed beta, so those pages describe invitation-based access and omit work that `apps/bridge` lists as deferred hardening, such as key rotation and run-stream fences. Bridge is a top-level page in the navigation rail, and Mains Connect lives under Settings. The Atlas Pages autosave, history checkpoints, and cover gallery (`pages.mdx`) were checked against the same revision.

Read implementation and tests together when a README, release post, or old document disagrees with current behavior. Use official provider documentation for external prerequisites. Keep release announcements separate from shipping capabilities.

## v0.22 preview audit

On November 3, 2026, the v0.22 update was checked against product revision `9cfb6db8`, including the release tag `v0.22.0-preview.20261103` (`1b338cd8`). The update covers OpenCode setup and capability limits, project-grouped Code chats and search, Tasks scoping and status mapping, and Atlas history retention. Sources include the OpenCode driver and renderer provider descriptor, sidebar grouping implementation, Tasks status-mapping UI, and Atlas history service and tests. This release is a preview outside the stable automatic-update channel.

## Website link compatibility

The December audit covered the live sitemap, product pages for Work, Mates, Atlas, and Bridge, and the release posts for 0.22, 0.23, and 1.0. These documentation destinations appeared in rendered website links and remain available in this repository:

- `/` → `introduction`
- `/file-explorer`
- `/relay/overview`
- `/runs`
- `/plugins`

Preserve these paths, or configure redirects and check all referring pages before moving them. Check both rendered links and the website sitemap during later audits.

## Publishing and support

Deploy through the repository's Mintlify integration after review. A local preview does not publish the changes.

For help, contact [team@mains.dev](mailto:team@mains.dev).
