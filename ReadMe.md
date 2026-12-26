# Fractura developer documentation

Published at [frta.dev/docs](https://frta.dev/docs).

## Structure

- Each folder is a sidebar section. The folder name becomes the section label.
- `order` in frontmatter sorts pages; each section uses the lowest `order` among its pages.
- `sidebarTitle` (optional) overrides `title` in the sidebar.
- `keywords` (optional array of strings) improves sidebar filtering.
- Internal links use `/docs/<file-name-without-.mdx>`. File names must be unique across folders.

## MDX components

The developer portal provides these components automatically (do not import them):

- `<Endpoint method="POST" path="/channels/:channelId/messages" auth="Bot token" scopes={["messages.read"]} permissions={["View Channels", "Send Messages"]} status={200} />` — HTTP route bar with copy button and optional metadata.
- `<CodeGroup>` — Tabbed code blocks synced by selected language (`javascript`, `python`, `curl`, etc.).
- `<Note>`, `<Tip>`, `<Caution>`, `<Danger>` — Callout boxes (optional `title` prop). Put a blank line after the opening tag and before the closing tag.
- `<Badge tone="default|primary|info|success|warning|danger">` — Inline monospace badge.
- `<Fields title="...">` and `<Field name="..." type="..." required optional nullable readOnly deprecated defaultValue="..." constraint="...">` — Structured object/parameter schemas.
- `<Steps>` and `<Step title="...">` — Numbered vertical walkthroughs.
- `<CardGrid cols={2|3}>` and `<Card title="..." description="..." href="..." badge="..." />` — Navigation card grids.
- `<Tabs>` and `<Tab label="...">` — General-purpose tabbed content.
- `<Accordion title="..." badge="..." defaultOpen={false}>` — Collapsible disclosure for long payloads and reference details.
- `<ComponentPreview components={[...]} content="..." />` and `<ComponentPreview modal={{ ... }} />` — Live interactive message/modal preview with Preview/JSON toggle.
- `<PermissionsCalculator />` — Interactive permission bitfield generator.

## Writing conventions

- Base URL: `https://app.fractura.org/api`. Gateway URL: call `GET /gateway/bot` (stable `wss://app.fractura.org/gateway`). CDN: `https://fracturacdn.org`.
- JavaScript examples target Node.js 22+ or Bun (`fetch` and native `WebSocket`).
- Python examples target Python 3.10+ with `asyncio` and `aiohttp`.
- Short examples use the `api` helper from [HTTP API](/docs/http).
- Only document public bot and OAuth2 endpoints, payloads, and events.
