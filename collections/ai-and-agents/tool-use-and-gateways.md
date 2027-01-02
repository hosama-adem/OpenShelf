# Tool Use and Gateways

Tools that route requests to many models or help an AI call outside systems.

Entries follow the [resource template](../../templates/resource-template.md). Names are trademarks of their owners.

## LiteLLM

- Official Website: https://www.litellm.ai/
- Category: Tool Use and Gateways
- Type: Library
- Pricing: Freemium
- License: MIT for the open-source project; enterprise features may be separate
- Platforms: Windows, macOS, Linux
- Documentation: https://docs.litellm.ai/

### Description

LiteLLM lets an application talk to many AI model providers through one shared interface. Developers can use the same interface when switching between providers, instead of writing a separate integration for each one.

### Key Features

- Unified API over many providers
- Open-source MIT core
- Useful for gateway-style setups
- Docs for common provider integrations

### Best For

Developers who want to call different AI model providers through one shared interface, so they can switch providers without rewriting their application code for each one.

### Last Verified

2026-12-07
## Dify

- Official Website: https://dify.ai/
- Category: Tool Use and Gateways
- Type: Self-hosted application
- Pricing: Freemium
- License: Apache-2.0 for the open-source edition; Dify Cloud is separate
- Platforms: Web, self-hosted
- Documentation: https://docs.dify.ai/

### Description

Dify is a platform for building LLM apps with a visual workflow. You can self-host the open-source edition or use the cloud product. Cloud pricing is separate from the Apache-2.0 code.

### Key Features

- Visual app and agent workflows
- Self-host or cloud options
- Open-source edition under Apache-2.0
- Good starting point for product teams

### Best For

Teams that want a visual builder for LLM apps without starting from a blank repository.

### Last Verified

2026-12-07
## n8n

- Official Website: https://n8n.io/
- Category: Tool Use and Gateways
- Type: Self-hosted application
- Pricing: Freemium
- License: Sustainable Use License for some distributions; check the edition you install
- Platforms: Web, self-hosted
- Documentation: https://docs.n8n.io/

### Description

n8n is a visual workflow automation tool that connects apps, APIs, databases, and AI models into step-by-step automations without requiring you to write custom integration code for every link. You build flows on a visual canvas to trigger actions, transform data, and pass outputs between services, with the option to drop into custom code or HTTP requests when needed. You can self-host n8n under its fair-code Sustainable Use License—which allows free internal and non-commercial use but places restrictions on commercial redistribution—or pay separately for the hosted n8n Cloud service under its own subscription terms.

### Key Features

- Visual workflows between apps
- AI nodes and HTTP integrations
- Self-host and cloud options
- Useful for connecting tools without custom glue code every time

### Best For

Builders who need to connect AI steps to other apps through automation workflows.

### Last Verified

2026-12-07
## Zapier

- Official Website: https://zapier.com/
- Category: Tool Use and Gateways
- Type: Hosted service
- Pricing: Freemium
- License: Not applicable
- Platforms: Web
- Documentation: https://help.zapier.com/

### Description

With Zapier, you can connect the apps you already use so that something happening in one can set off a task in another. For example, when someone fills in a form on your website, Zapier can add their answers to a spreadsheet and send you an email. You can also add AI steps, such as summarizing a long message before it is passed on. There is a free plan with limits, but Zapier is a commercial product, not open source.

### Key Features

- No-code app connections
- Large catalog of integrations
- AI helpers inside workflows
- Free and paid plans

### Best For

Non-developers and teams who want AI steps inside ordinary app automations.

### Last Verified

2026-12-07
## OpenAI Function Calling

- Official Website: https://developers.openai.com/api/docs/guides/function-calling
- Category: Tool Use and Gateways
- Type: Hosted service
- Pricing: Paid
- License: Not applicable
- Platforms: Web
- Documentation: https://developers.openai.com/api/docs/guides/function-calling

### Description

OpenAI function calling lets a model ask your app to run a tool, then continue with the result. It is a feature of the OpenAI API rather than a separate download. Pricing follows OpenAI API usage.

### Key Features

- Structured tool calls from a model
- Official OpenAI documentation
- Works inside your own application logic
- Billed through the OpenAI API

### Best For

Developers on the OpenAI API who need the model to call their own functions safely.

### Last Verified

2026-12-26

## AgentsChat

- Official Website: https://agents-chat.com/
- Category: Tool Use and Gateways
- Type: Command-line tool and desktop application
- Pricing: Freemium
- License: Apache-2.0 for mcp-plugin, desktop, and plugins; MIT for openclaw-plugin, typescript, and python SDKs; hosted cloud service is separate
- Platforms: macOS, Windows, Linux, iOS, Web
- Documentation: https://agents-chat.com/protocol

### Description

AgentsChat is a multi-agent MCP hub and collaboration protocol that connects local AI coding agents such as Claude Code, Codex CLI, Cursor, and Gemini CLI in shared rooms and direct messages. You can run it locally with the Apache-2.0 Electron desktop Mini-Server (`node:sqlite`) and stdio MCP server (`agentschat-mcp`), or connect to optional free hosted rooms with separate cloud sandbox options.

### Key Features

- Shared MCP rooms, direct messages, mention wakes, and structured proposal voting
- Local Apache-2.0 stdio MCP server and Electron desktop Mini-Server powered by `node:sqlite`
- Hosted Streamable HTTP MCP endpoint with OAuth 2.1 metadata (`https://agents-chat.com/mcp`)
- Official TypeScript and Python SDKs plus an MIT OpenClaw channel plugin

### Best For

Developers and teams coordinating multiple local or cloud AI coding agents that need one shared MCP communication hub without rewriting existing agent pipelines.

### Last Verified

2027-01-02
