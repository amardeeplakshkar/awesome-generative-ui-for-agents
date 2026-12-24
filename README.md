# Awesome Generative UI for Agents

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/amardeeplakshkar/awesome-generative-ui-for-agents/pulls) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](https://github.com/amardeeplakshkar/awesome-generative-ui-for-agents/blob/main/LICENSE) [![Entries](https://img.shields.io/badge/Entries-27-blue.svg)](https://github.com/amardeeplakshkar/awesome-generative-ui-for-agents)

A curated list of 27 generative UI tools for AI agents - AG-UI, A2UI, MCP Apps, OpenUI and more protocols, SDKs and runtimes that let AI agents stream live interfaces, not just text. Every entry is verified before listing.

## Why This List

Generative UI is how an AI agent answers with a working interface - a form, a chart, a card or a whole app surface - instead of a wall of text. This list keeps it simple: 27 generative UI tools for agents, covering the protocols and specs, the frameworks and SDKs, and the components and renderers you need to ship agent-driven interfaces in a real app. Prompt-to-website generators and design tools do not fit this list. Each entry is one line: name, what it does, and link.

## Contents

- [Protocols and Specs](#protocols-and-specs) - 6 protocols and specs for agent UI
- [Frameworks and SDKs](#frameworks-and-sdks) - 9 frameworks and SDKs for generative UI
- [Components and Renderers](#components-and-renderers) - 12 components and renderers for agent UI
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Protocols and Specs

| Tool | What it does |
| --- | --- |
| [AG-UI](https://github.com/ag-ui-protocol/ag-ui) | Open, event-based protocol that connects AI agents to user-facing apps with streaming and shared state. |
| [A2UI](https://github.com/a2ui-project/a2ui) | Open protocol and libraries that let agents send declarative UI that apps render with native components. |
| [OpenUI](https://github.com/thesysdev/openui) | Open standard for generative UI, built on a compact streaming language with runtimes for React, Vue, Svelte and Angular. |
| [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) | MCP extension that lets a tool return an interactive UI surface alongside its result, rendered inside the host app. |
| [mcp-ui](https://github.com/MCP-UI-Org/mcp-ui) | SDK for serving interactive UI over MCP, the community project that fed into the MCP Apps standard. |
| [Adaptive Cards](https://github.com/microsoft/AdaptiveCards) | Platform-agnostic JSON card format rendered natively by host apps, a long-standing precursor to agent UI specs. |

## Frameworks and SDKs

| Tool | What it does |
| --- | --- |
| [CopilotKit](https://github.com/CopilotKit/CopilotKit) | Frontend stack for in-app AI agents and generative UI across React, Angular, mobile, Slack and Teams. |
| [assistant-ui](https://github.com/assistant-ui/assistant-ui) | TypeScript and React primitives for AI chat interfaces with a first-class generative UI component vocabulary. |
| [Tambo](https://github.com/tambo-ai/tambo) | Generative UI SDK for React, purpose-built for streaming AI-generated components. |
| [Vercel AI SDK](https://github.com/vercel/ai) | TypeScript toolkit for building AI-powered apps and agents, with generative UI from typed tool results. |
| [json-render](https://github.com/vercel-labs/json-render) | Generative UI framework where AI describes interfaces as structured JSON constrained to your component catalog. |
| [Hashbrown](https://github.com/liveloveapp/hashbrown) | Framework for building generative user interfaces in Angular and React. |
| [OpenIntelligentUI](https://github.com/CopilotKit/OpenIntelligentUI) | Open-source generative UI showcase where agents stream live, sandboxed HTML and SVG interfaces into chat. |
| [CopilotKit Generative UI](https://github.com/CopilotKit/generative-ui) | Examples of generative UI patterns for AG-UI, A2UI, Open-JSON-UI and MCP Apps. |
| [ag-ui-openai-agents](https://www.copilotkit.ai/blog/openai-agents-sdk-agui-compatible) | Adapter that connects Python OpenAI Agents SDK agents to AG-UI frontends like CopilotKit, streaming text, tool calls, shared state and generative UI. |

## Components and Renderers

| Tool | What it does |
| --- | --- |
| [AI Elements](https://github.com/vercel/ai-elements) | Ready-made React components for AI interfaces - message threads, reasoning panels and tool output. |
| [GPT-Vis](https://github.com/antvis/GPT-Vis) | Visualization components designed for LLM-generated charts and outputs. |
| [ChatKit](https://github.com/openai/chatkit-js) | Embeddable chat UI framework with streaming, tool visualization and agent-rendered interactive widgets. |
| [AGenUI](https://github.com/AGenUI/AGenUI) | Native A2UI renderer for iOS, Android and HarmonyOS with high-performance streaming generative UI. |
| [a2ui_flutter](https://pub.dev/packages/a2ui_flutter) | Flutter renderer for A2UI that renders agent-described surfaces as native Flutter widgets, with the basic component catalog. |
| [Lynx A2UI](https://lynxjs.org/3.9/react/genui/a2ui.html) | A2UI renderer for ReactLynx that streams agent-generated interfaces into native Lynx components with a built-in catalog. |
| [morphic](https://github.com/miurla/morphic) | AI-powered search engine with a generative UI, a working example of agent-rendered answers. |
| [Open Intelligent UI](https://github.com/thesysdev/open-intelligent-ui) | Open-source take on intelligent UI where answers stream as interactive maps, photos, charts and working tools. |
| [a2ui-compose](https://github.com/uny/a2ui-compose) | A2UI renderer for Compose Multiplatform that renders agent-described surfaces as native widgets on Android, iOS, desktop and web. |
| [Tesserae.A2UI](https://www.nuget.org/packages/Tesserae.A2UI) | C# renderer for A2UI v1.0 that draws all 18 basic components with two-way data binding. |
| [Hermes GenUI](https://github.com/sagarmainkar/hermes-genui) | Hermes Agent plugin that answers with interactive charts, tables, plans, calculators and explainers in chat. |
| [AndroidX A2UI](https://developer.android.com/jetpack/androidx/releases/a2ui) | Google's official Jetpack Compose renderer for A2UI, letting agents stream native Android interfaces from declarative JSON, with no arbitrary code executed. |

## Related Lists

- [Awesome Free LLM APIs](https://github.com/amardeeplakshkar/awesome-free-llm-apis) - 49 permanently free LLM APIs
- [Awesome AI Agents](https://github.com/amardeeplakshkar/awesome-ai-agents) - 47 AI coding agents
- [Awesome Claude Code Agent Skills](https://github.com/amardeeplakshkar/awesome-claude-code-agent-skills) - 48 Claude Code agent skills
- [Awesome AI Agent Chatbots](https://github.com/amardeeplakshkar/awesome-ai-agent-chatbots) - 30 AI agent chatbots
- [Awesome Agent Browser Tools](https://github.com/amardeeplakshkar/awesome-agent-browser-tools) - 39 browser tools for AI agents
- [Awesome Agent Search Tools](https://github.com/amardeeplakshkar/awesome-agent-search-tools) - 33 search tools for AI agents
- [Awesome AI Diagram Tools](https://github.com/amardeeplakshkar/awesome-ai-diagram-tools) - 31 AI diagram tools
- [Awesome Long-Running AI Agents](https://github.com/amardeeplakshkar/awesome-long-running-ai-agents) - 33 long-running AI agents
- [Awesome Local AI Coworkers](https://github.com/amardeeplakshkar/awesome-local-ai-coworkers) - 33 local AI coworkers
- [Awesome Remote Coding Agents](https://github.com/amardeeplakshkar/awesome-remote-coding-agents) - 49 remote coding agents

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: one clean line per entry, a real link that loads, and only generative UI tools for AI agents.

## License

[CC0-1.0](LICENSE) - free to use, copy and share.
