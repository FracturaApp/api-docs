# Fractura developer documentation

Published at [frta.dev/docs](https://frta.dev/docs). Append `.md` to any `/docs/<slug>` URL (or fetch `/docs.md` / `/llms.txt`) for raw Markdown.

## Structure

- Each folder is a sidebar section. The folder name becomes the section label.
- `order` in frontmatter sorts pages; each section uses the lowest `order` among its pages.
- `sidebarTitle` (optional) overrides `title` in the sidebar.
- `keywords` (optional array of strings) helps search find the page.
- Internal links use `/docs/<file-name-without-.mdx>`. File names must be unique across folders.

## MDX components

The developer portal registers these components globally (do not import them):

- `<Endpoint method="POST" path="/channels/:channelId/messages" auth="Bot token" scopes={["messages.read"]} permissions={["View Channels", "Send Messages"]} status={200} />`
- `<CodeGroup>` for multi-language fenced code blocks (`typescript`, `python`, `curl`, etc.)
- `<Note>`, `<Tip>`, `<Caution>`, `<Danger>` callouts (optional `title` prop; leave a blank line inside opening and closing tags)
- `<Badge tone="default|primary|info|success|warning|danger">`
- `<Fields title="..." kind="request|response" nested>` and `<Field name="..." type="..." required optional nullable readOnly deprecated defaultValue="..." constraint="...">`
- `<Steps>` and `<Step title="...">`
- `<CardGrid cols={2|3}>` and `<Card title="..." description="..." href="..." badge="..." />`
- `<Tabs>` and `<Tab label="...">`
- `<Accordion title="..." badge="..." defaultOpen={false}>`
- `<ComponentPreview components={[...]} content="..." />` and `<ComponentPreview modal={{ ... }} />`
- `<PermissionsCalculator />`

## Writing conventions

- Base URL: `https://app.fractura.org/api`. Gateway URL: call `GET /gateway/bot`. CDN: `https://fracturacdn.org`.
- TypeScript examples target Node.js 22+ or Bun using `fetch`, `ws`, and `async` arrow functions.
- Python examples target Python 3.10+ using `httpx` (and `aiohttp` for the gateway).
- Short examples use the `api` helper from [HTTP API](/docs/http).
- Define each enum once in its own table and link to it by name elsewhere instead of repeating numeric codes in prose.
- Use `<Fields kind="response">` for response objects (never mark response fields `required`) and `<Fields nested>` for sub-objects instead of inline `{ a, b, c }` strings.
- Leave table cells empty instead of writing `None` or a dash.
- Error tables use `| Code | Status | What happened |`. Query tables use `| Query | Description |`.
- Write limits in words: "up to 100 characters", not `<=100`.
- In code, name enum values in a comment: `type: 1, // Message`.
- Document only the fields a bot receives or can send.
- Never document internal-only fields, operational implementation details, anti-abuse thresholds, or hardcoded rate-limit numbers.
