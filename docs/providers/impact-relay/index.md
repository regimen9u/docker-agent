---
title: "Impact Relay"
description: "Use Impact Relay models with Docker Agent."
keywords: docker agent, ai agents, model providers, llm, impact relay
weight: 145
canonical: https://docs.docker.com/ai/docker-agent/providers/impact-relay/
---

## Overview

[Impact Relay](https://impact-relay.com) is a multi-model API gateway. One API
key and one prepaid balance reach GPT, Claude, Gemini, Grok and open-weight
models through an OpenAI-compatible API, billed per token. Docker Agent includes
Impact Relay as a built-in provider in its embedded provider catalog.

## Setup

1. [Create an account](https://impact-relay.com/sign-up) and create a key on the
   [API keys page](https://impact-relay.com/api-keys). Keys start with `sk-imp-`.
2. Set the environment variable:

   ```bash
   export IMPACT_API_KEY=your-api-key
   ```

Models marked `(free)` on the [models page](https://impact-relay.com/models),
including the default one, cost nothing. Their capacity is shared and limited:
when it is used up, a request returns `503 server_is_overloaded` with a
`Retry-After` header. Other models are paid from the account balance, which is
topped up on the [billing page](https://impact-relay.com/billing); a request
that the balance cannot cover returns `402`.

## Usage

### Inline Syntax

Prefix an Impact Relay model ID with `impact-relay/`:

```yaml
agents:
  root:
    model: impact-relay/deepseek-v4.1-flash-free
    description: Assistant using Impact Relay
    instruction: You are a helpful assistant.
```

### Named Model

```yaml
models:
  impact_relay_model:
    provider: impact-relay
    model: deepseek-v4.1-flash-free
    max_tokens: 8192

agents:
  root:
    model: impact_relay_model
    description: Assistant using Impact Relay
    instruction: You are a helpful assistant.
```

When Impact Relay is selected automatically from available credentials, the
default model is `deepseek-v4.1-flash-free`. Model IDs are passed through as
supplied.

## Available Models

The model list is public, so no key is needed to read it:

```bash
curl https://api.impact-relay.com/v1/models
```

Use an ID from the response unchanged as the `model` value, for example
`claude-sonnet-5-5`, `gpt-6.1-sol` or `gemini-3.8-flash`. Each entry lists its
`context_length`, `max_output_tokens`, `capabilities`,
`architecture.input_modalities` and `pricing`. The same list is on the
[models page](https://impact-relay.com/models).

Impact Relay is absent from Docker Agent's embedded models.dev catalog. Docker
Agent does not import pricing, context limits or attachment capabilities from
Impact Relay's model list. Attachment detection falls back to text-only, so
image and PDF attachments are dropped, with a warning logged once per model. If
the model you chose lists `image` in `architecture.input_modalities`, set
`models.<name>.capabilities`; see
[Attachment Capability Overrides](../../configuration/models/index.md#attachment-capability-overrides):

```yaml
models:
  impact_relay_vision:
    provider: impact-relay
    model: deepseek-v4.1-flash-free
    capabilities:
      image: true
```

## How It Works

Impact Relay is an entry in Docker Agent's built-in provider catalog
(`pkg/model/provider/catalog/providers.json`) that uses the existing OpenAI
implementation:

- **API type:** OpenAI-compatible Chat Completions (`openai_chatcompletions`)
- **Base URL:** `https://api.impact-relay.com/v1`
- **Token variable:** `IMPACT_API_KEY`

See the [Impact Relay API docs](https://impact-relay.com/docs/api) for request
options.

## Example: Code Assistant

```yaml
agents:
  coder:
    model: impact-relay/deepseek-v4.1-flash-free
    description: Code assistant using Impact Relay
    instruction: |
      You are an expert programmer.
      Write clean code and follow language best practices.
    toolsets:
      - type: filesystem
      - type: shell
      - type: think
```
