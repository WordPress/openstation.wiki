# Examples

Short, complete, copy-pasteable recipes. Each file is a working plugin snippet — drop it into a plugin file that starts with:

```php
<?php
/**
 * Plugin Name: My Desktop Extension
 */
defined( 'ABSPATH' ) || exit;
```

## Index

- [Add a dock item with a badge](example-dock-badge)
- [Give a tile two icons, one per state](example-tile-icon-state)
- [Decorate the dock without forking the renderer](example-dock-decoration-hooks)
- [Replace the dock rail entirely](example-dock-rail-renderer)
- [Gate OpenStation by role](example-gate-by-role)
- [React to window events](example-react-to-window-events)
- [Pin your app to the phone tab bar, and react to the mode](example-mobile-tab-bar)
- [WP Explorer — add a preview-pane action button](example-my-wordpress-media-action)
- [WP Explorer — custom post types and their folder](example-my-wordpress-cpt-section)
- [WP Explorer — add a column to the list view](example-my-wordpress-list-column)
- [Accept drops on your desktop icon](example-tile-drop-handler)
- [Add an action that works on a whole selection](example-multi-selection-action)
- [Window lifecycle hooks (one subscriber per state)](example-window-lifecycle)
- [Open a child window its owner can't cover](example-child-windows)
- [Ship a workspace template](example-workspace-preset)
- [Style a specific admin page inside the iframe](example-chromeless-style-override)
- [Window themes — per-window CSS variables](example-window-theme)
- [Register a desktop theme — whole-OS reskin from a plugin](example-register-desktop-theme)
- [Window controls — reorder / hide / replace close-min-max](example-window-controls)
- [Window slots — replace icon, title, banners above/below the title bar](example-window-slot)
- [Custom window chrome — full title-bar replacement (Experimental)](example-custom-chrome)
- [Register a custom unfocused-window effect (Experimental)](example-custom-unfocus-effect)
- [Register a custom window reveal (Experimental)](example-window-reveal)
- [Window links — relate windows and restyle the ties (Experimental)](example-window-links)
- [Related entities — extend the title bar's "Related" menu (Experimental)](example-related-entities)
- [Revisions in their own window — extend or redirect "View revisions" (Experimental)](example-revisions)
- [Add a row to a window's ⋯ menu (Experimental)](example-window-action)
- [React to a window being set free onto the real desktop (Experimental)](example-desktop-host)
- [Inject data into `openStationConfig`](example-inject-shell-config)
- [Code Blue — register your plugin's log file](example-code-blue-log-source)
- [Register a wallpaper (CSS + canvas)](example-register-wallpaper)
- [Register a game — launcher tile, scoreboard, challenges (Experimental)](example-register-game)
- [Restyle and drive Mio (Experimental)](example-mio-customization)
- [Register a window companion (Experimental)](example-mio-window-assistant)
- [Register a widget — polling, storage, canvas charts](example-register-widget)
- [Add an opt-in card to Station Home](example-station-home-card)
- [Register a desktop icon (Jorvy)](example-register-icon)
- [Register a slash-command for the AI palette](example-register-command)
- [Programmatic AI Copilot — `wp.os.ai.ask()`](example-ai-ask)
- [Tune the AI model config (tokens, temperature, reasoning)](example-ai-model-config)
- [AI Agents — extend and invoke from a plugin](example-agents)
- [Retune the Drafts widget's AI writing assistant (Experimental)](example-drafts-ai-suggestions)
- [Connect to a window — title-bar button + iframe pub/sub](example-connect-to-window)
- [Iframe-initiated window opens — open/talk to a sibling window from inside a chromeless iframe](example-iframe-initiated-window)
- [Native window with tabs (auto-swap pattern)](example-native-window-with-tabs)
- [Use `<os-*>` components from a plugin that ships as a zip](example-load-components)
- [App layouts: dashboard grids, scrolling settings, list/detail and editor/preview](example-app-layouts) — Stable
- [Layout primitives (body → panel → row → col)](example-layout-primitives)
- [`<os-flyout>` — sliding edge-anchored panel](example-os-flyout)
- [Render a data table — filters, sticky columns, sub-tables](example-data-table)
- [Ship a window as an `.os.php` app — state, actions, chrome, no JavaScript (Experimental)](example-os-app)
- [Loading spinner — presets and color overrides](example-spinner)
- [Progress bar — determinate, indeterminate, tones](example-progress-bar)
- [Window loading state — spinner overlay + ready signal](example-window-loading)
- [Native windows — overview + render-callback contract](example-native-windows)
- [Native window with bundle-bound config (REST URLs, nonces)](example-window-with-config)
- [The render `ctx` — `signal`, `onResize`, `onHide`, `onShow`, `markLoading`/`markReady`](example-render-ctx)
- [Open a file in the Code editor (deep-link from any window)](example-code-editor-open)
- [Cross-window devtools — instrumentation primitives](example-devtools-instrumentation)
- [Extend the Trash](example-recycle-bin)
- [Content changes — live-refresh every window listing your type](example-content-changes)
- [Customize note → post conversion — `openstation_notes_convert_post_args`](example-notes-convert-to-post)
- [Programmatic folder sharing — invite from PHP, listen for share events](example-share-folder)
- [Real file storage — react to uploads, gate policy, share files from PHP](example-desktop-file-storage)
- [Native Posts window — default-on, remap registry, hooks](example-native-posts)
- [Native Plugins window — Browse / Install / Reviews / Drag-to-dock](example-plugins-window-extras)
- [Window activity & the status ring — `wp.os.fetch`, `Window.trackActivity`](example-window-activity)
- [Pulse a window's icon — `Window.requestAttention()`](example-window-request-attention)
- [Render a keyed list without losing clicks — `renderKeyedList()`](example-keyed-list)
- [Build a feed reader without the bookkeeping — `wp.os.createInfiniteList()`](example-infinite-list)
- [Connect to an external service via OAuth — `openstation_register_oauth_relay()`](example-oauth-relay)
- [Share state across multi-bundle plugins — `wp.os.createSharedStore()`](example-shared-store)
- [Place something where the user can reach it — `wp.os.workArea`](example-work-area)
- [Track who's around — `wp.os.presence`](example-presence)
- [Surface a custom "Install as App" button](example-pwa-install)
- [Send a notification — `wp.os.notify()`](example-notify)
- [Show a banner at the top of a window — `openstation_register_window_notice()`](example-window-notice)
- [Catch files dragged in from the host OS — `os.drop.*`](example-os-file-drop)

- [Observe safely aborted stored-file cleanup](example-storage-cleanup-diagnostics)

If your use case isn't here, check [Hooks Reference](hooks-reference) and [JavaScript Reference](javascript-reference) — everything we fire is documented there.

- [Repairable form edits with MIO](example-mio-form-editing) — Experimental: structured validation, revisioned operations, status reconciliation, large-document history and receipt-bound Preview buttons.

- [Edit a mixed-field record](example-form-record-editor) — collect, populate and reset scalar, boolean and tag fields through one form API.
