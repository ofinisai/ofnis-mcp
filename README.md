# Ofnis Android MCP server

Clean, hosted Android devices for AI agents. Connect your agent to the Ofnis MCP server and it can lease an Android device, install the APK it has just built, take screenshots, read the screen's accessibility tree, tap, swipe, type and read logs. Each device is used by one customer at a time and is deleted and rebuilt when its lease ends.

- **Endpoint:** `https://mcp.ofnis.com/v1` (Streamable HTTP, hosted)
- **Auth:** `Authorization: Bearer <Ofnis API key>` — create a key at https://app.ofnis.com
- **Official MCP Registry:** `com.ofnis/android`
- **Docs:** https://ofnis.com/agents/ (Markdown for models: https://ofnis.com/agents.md)

This repository documents the hosted server; the server itself runs on Ofnis infrastructure and its source is not public.

## Connect

Claude Code:

```
claude mcp add --transport http ofnis https://mcp.ofnis.com/v1 \
  --header "Authorization: Bearer $OFNIS_API_KEY"
```

Cursor, Windsurf and other clients with a JSON config:

```json
{
  "mcpServers": {
    "ofnis": {
      "url": "https://mcp.ofnis.com/v1",
      "headers": { "Authorization": "Bearer ofn_live_..." }
    }
  }
}
```

OpenAI Codex CLI (`~/.codex/config.toml`):

```toml
[mcp_servers.ofnis]
url = "https://mcp.ofnis.com/v1"
bearer_token_env_var = "OFNIS_API_KEY"
```

Clients that only support OAuth sign-in (such as custom connectors in the Claude apps) are not supported yet.

## Tools

| Tool | What it does |
| --- | --- |
| `lease_device` | Lease a clean Android device for 5 to 120 minutes (default 30), optionally of an Android version (`android`: "11" or "14"). Returns a `leaseId`. |
| `list_versions` | The Android versions on offer and how many devices of each are free. |
| `list_devices` | The devices you hold, with lease IDs and end times. |
| `release_device` | Release a device; it is wiped. |
| `screenshot` | PNG of the screen. |
| `get_ui_tree` | Accessibility tree: each element's class, text, description, resource ID, centre point and state. |
| `tap` | Tap at `x`, `y` in pixels. |
| `swipe` | Swipe from `fromX`,`fromY` to `toX`,`toY`. |
| `type_text` | Type into the focused text field. |
| `press_key` | `back`, `home`, `enter`, `delete`, `tab`, `menu`, `app_switch` or an Android keycode. |
| `install_app` | Install an APK from a public `https://` URL. |
| `launch_app`, `stop_app` | Start or force-stop an app by package name. |
| `get_logs` | Recent logcat lines, optionally filtered. |

Device tools take an optional `leaseId`; leave it out when you hold exactly one device.

## Devices and pricing

- Open-source Android (AOSP) without Google Play services: Android 11 and Android 14 today, with newer versions being added. Screen 720 × 1280. Apps need x86 or x86_64 native code, or none.
- Hosted in London, UK. Devices cannot reach each other or private networks.
- New accounts building AI agents get 50 free device-minutes (30 days, up to 2 devices, no card). After that £0.015 per device-minute or £39 per concurrent device a month, excluding VAT.

Ofnis is a trading name of Ofinis Limited (England and Wales, company 17173207). Contact: hello@ofnis.com.
