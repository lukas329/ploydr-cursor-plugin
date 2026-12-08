# Ploydr

Ploydr is hosting where your AI deploys and runs your app, including its backend, database, file storage and domain, through an MCP server instead of a dashboard.

This plugin adds the Ploydr MCP server (`https://app.ploydr.com/mcp`). It contains no code: only the server address.

## What your AI can do

- Create a project and deploy an app to it
- Read logs and run commands in the app's container
- Set environment variables
- Create a PostgreSQL database and file storage
- Connect a custom domain with automatic HTTPS
- Add cron jobs

Every tool is scoped to your own account and is annotated as read-only, write or destructive. The full tool reference is at <https://ploydr.com/docs>.

## Setup

1. Install the plugin.
2. The first time a Ploydr tool is used, a browser window opens for sign-in (OAuth 2.1). Sign in or create an account at <https://app.ploydr.com>.
3. Ask your AI to deploy your app.

No API key or other configuration is needed.

## Pricing

The Free plan (one app, no database, no custom domain) needs only a confirmed e-mail address, no card. Paid plans are listed at <https://ploydr.com/#pricing>.

## Links

- Website: <https://ploydr.com>
- Docs: <https://ploydr.com/docs>
- Terms: <https://ploydr.com/terms>
- Privacy: <https://ploydr.com/privacy>
- Support: support@ploydr.com

## License

MIT. The license covers this plugin (the files in this repository), not the Ploydr service.
