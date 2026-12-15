# Open-source guardrails for any AI agent.

**Write a policy once. Enforce it across your agents, tools, and workflows.**

[Quickstart](https://openguardrails.com/docs/quickstart/) · [Source code](https://github.com/openguardrails/openguardrails) · [Documentation](https://openguardrails.com/docs/) · [Roadmap](https://github.com/openguardrails/openguardrails/blob/main/ROADMAP.md)

OpenGuardrails lets you control what models see and what agents can do from one console.

## One refund policy, two ways to call a tool

A support agent can issue a refund through a built-in tool or an MCP server. Set a $500 limit once. OpenGuardrails checks both the model’s proposed tool call and the request to the MCP server. If the agent tries to refund $600, it gets an explanation and can offer the customer another option.

[![OpenGuardrails console showing the refund limit alongside secret redaction and prompt injection policies, using sample data](https://raw.githubusercontent.com/openguardrails/openguardrails/main/docs/screenshots/guardrails.png)](https://openguardrails.com/docs/policies/)

## What you can control

| Component | What you can do |
| --- | --- |
| [Gateway](https://openguardrails.com/docs/llm/) | Route requests to model providers and inspect prompts, responses, and tool calls together. |
| [Guardrails](https://openguardrails.com/docs/policies/) | Redact secrets before they reach a model and check tool results for prompt injection. |
| [Permissions](https://openguardrails.com/docs/permissions/) | Allow or deny tool calls, or require a person to approve a single call. |
| [Sandboxes](https://openguardrails.com/docs/sandboxes/) · Experimental | Run commands in isolated environments with time and resource limits. |
| [Edge](https://openguardrails.com/docs/edge/) | Choose which AI apps and MCP servers can connect on enrolled devices. |

## Try it locally

Follow the [Docker quickstart](https://openguardrails.com/docs/quickstart/) to start the gateway and test a policy with one allowed request and one blocked request. You only need Docker and curl. No model API key is required.

To contribute, [browse open issues](https://github.com/openguardrails/openguardrails/issues) or [open a pull request](https://github.com/openguardrails/openguardrails/pulls).
