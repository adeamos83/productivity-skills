# Connector and fallback setup

Read this only when the Obsidian connector is unavailable, the vault cannot be found, or the user explicitly asks to configure the integration.

## Preferred path: Obsidian connector

When connector tools are available:

1. List the vault root to confirm access.
2. Read the root organizational schema when present.
3. List the daily-note and project areas rather than relying on a periodic-note shortcut.
4. Perform a read-only inspection before proposing structural changes.

Do not create a redundant local path configuration merely because a connector is available.

## One-time activation choices

Before automatic writes begin, establish only the choices not already clear from the vault:

- whether missing daily notes may be created automatically using the existing template;
- whether existing project notes may receive maintained state sections;
- whether established framework notes may be created in an existing Concepts folder;
- which conversations or domains are excluded from automatic capture.

Opt-in to automatic capture does not authorize renaming, moving, deleting, or reorganizing the vault.

## Local filesystem fallback

If the connector is unavailable and the user wants direct local writes, ask for the absolute vault path. Verify it exists before storing configuration. Prefer:

```json
{
  "vault_path": "/absolute/path/to/vault",
  "daily_notes_folder": "Daily Notes",
  "projects_folder": "Projects",
  "allow_create_daily_notes": false,
  "allow_update_existing_projects": true,
  "allow_create_framework_notes": false,
  "excluded_domains": []
}
```

Store this at `~/.claude/obsidian-config.json` (or the equivalent config folder for your agent). If two agents keep separate configs, do not silently overwrite or merge them.

Resolve `~` before using paths, quote paths containing spaces, and request only the filesystem permission needed for the configured vault.

## Missing or moved vault

If the connector cannot list the vault or a configured local path no longer exists, explain the specific failure and ask whether the vault moved. Do not create a replacement vault automatically.

## Optional live integrations

Do not recommend another REST API or MCP server when the existing Obsidian connector works. Consider alternatives only when the user asks for a different delivery mechanism or the current connector cannot support required operations.

