# Dageno AI Marketing for Claude

Dageno AI Marketing helps teams understand and improve how their brands appear in AI search and answer experiences.

## What you can do

- Check a public website and review changes after updates
- Inspect a public page, page metadata, or published article
- Analyze brand visibility, citations, competitors, and trends
- Create marketing content and landing pages when the connected project allows it
- Generate brand visibility, competitor, website audit, weekly, and management summary reports
- Continue an existing analysis, answer follow-up questions, revise drafts, and review task results

## Connection and authorization

The plugin connects to a remote MCP server hosted by Dageno. Public checks may be available before sign-in. For project analysis, private drafts, content creation, reports, and follow-ups, sign in to Dageno through the OAuth prompt and select the project to authorize. Your project permissions and plan determine which actions are available.

## Data handling

When you use a Dageno tool, Claude sends the tool arguments to Dageno. Depending on the task, these may include public URLs, page metadata, article drafts, project identifiers, date ranges, market filters, or content requirements.

For a public page check, Dageno fetches the URL you provide. For project tasks, Dageno checks your account and project permissions, processes the request, and returns the result to Claude. Dageno stores task information and results so you can reopen or continue a task.

The plugin files contain no API keys, access tokens, or customer credentials. Do not include secrets in prompts or tool arguments. See the [Dageno Privacy Policy](https://www.dageno.ai/legal/privacy-policy) for details.

## Support

For help with the plugin, email [contact@dageno.ai](mailto:contact@dageno.ai). Include the action you tried and a redacted error message. Omit credentials, private drafts, and customer data.

[Documentation](https://docs.dageno.ai/) and [Terms of Service](https://www.dageno.ai/legal/terms)

## Examples

- "Check the public homepage for my brand and summarize the most important issues."
- "Analyze our brand visibility for the selected project and explain the main citation gaps."
- "Create a concise landing page draft for this product and target audience."
- "Generate a management summary of the latest brand visibility results."
