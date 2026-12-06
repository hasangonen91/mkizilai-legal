# Kovan Privacy Policy

_Last updated: 6 December 2026 · Contact: hasangonen91@gmail.com_

Kovan (formerly mkizilAI / Apex AI Code) is an AI coding assistant for VS Code, JetBrains IDEs, the desktop and the terminal. This policy explains where your data goes when you use it.

## Three ways Kovan reaches a model
You choose the route. Every answer shows a badge telling you which route your request took.
- **Your own API key.** Requests go directly from your computer to the provider you chose (for example OpenAI, Anthropic, Google Gemini, Groq, OpenRouter). They do not pass through any server operated by us. Your key is stored only on your device, in the operating system's secure storage (VS Code SecretStorage, JetBrains PasswordSafe) or in a local file readable only by you (`~/.apex/config.json`, mode 0600).
- **Keyless free models.** Requests go directly from your computer to a free public model endpoint. They do not pass through our servers.
- **Kovan hosted pool (optional, access code required).** Requests go to the Kovan service, a Cloudflare Worker we operate, which forwards them to third-party model providers.

## What is sent
When you use the chat or agent, Kovan sends the messages you type, the code, files, images or screenshots you select or attach, and, in agent mode, the names and contents of files the agent reads from your open project. On the hosted pool it also sends your access code and the model you selected.

Kovan does not read files outside your project without asking. It never sends `.env` files, private keys or certificates, and it masks secrets it detects in prompts, tool output and logs before they leave your computer.

## Who receives it
On the first two routes, only the provider you chose. On the hosted pool, the Kovan service forwards your request to one or more providers in order to answer it. These may include Cloudflare Workers AI, Google, Groq, Cerebras, Mistral, NVIDIA, OpenRouter, OVHcloud and others. Each provider processes data under its own terms and privacy policy. Do not send confidential, proprietary or personal data unless your organization allows it.

## Storage
- Chat history, checkpoints and settings are stored locally on your computer.
- The Kovan service does not store your messages, code or images in a database and does not write request contents to long-term logs. It keeps anonymous per-model statistics (such as response time and error counts) to route requests. Cloudflare may briefly retain standard request metadata (such as IP address, time and response status) for security and abuse prevention, normally for no more than a few days.
- Access codes are used only to authenticate requests and for rate limiting; they are not linked to the content of your conversations.

## Your choices
You decide what is shared and which route is used. You can remove Kovan at any time. To request deletion of any data held by the service, write to the contact address above.

## Changes
We may update this policy; the date above shows the latest version.
