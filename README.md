text
# cf_ai_AIAgents

Cloudflare AI-powered Agent Demo  
Fast track assignment for Cloudflare AI engineering screening.

## Overview

This project demonstrates an AI-powered application built on Cloudflare, featuring:

- **LLM integration**: Uses Workers AI (Llama 3.3) or OpenAI for real-time chat.
- **Workflow coordination**: Durable Objects and agent workflows for stateful, scalable reasoning.
- **User input**: Chat via HTTP endpoints (can be extended for voice/front-end).
- **Memory/state**: Each Agent persists state using Durable Objects and database-backed methods.

## Running Locally

1. **Clone this repo**  
git clone https://github.com/jyotsna06/cf_ai_AIAgents.git
cd cf_ai_AIAgents/agents-starter

text
2. **Install dependencies**  
npm install

text
3. **Set environment secrets**  
npx wrangler secret put OPENAI_API_KEY

text
(For Workers AI, update bindings/config if needed)

4. **Deploy to Cloudflare**  
npx wrangler deploy

text

5. **Try Endpoints**  
- Visit: [https://agents-starter.jpathak.workers.dev/](https://agents-starter.jpathak.workers.dev/)
- Try `/` for health, `/check-open-ai-key` for API key setup, and agent chat endpoints.

## Features

- Chat agent implementation in `src/server.ts`
- Durable Object-based memory and workflow
- LLM inference via Workers AI or OpenAI

## Extending

- Add front-end UI using Cloudflare Pages or any preferred framework.
- Use Workers AI models ([Docs](https://developers.cloudflare.com/workers/ai/models/)) for improved cost/performance.

## Deployed App

- [Live Demo](https://agents-starter.jpathak.workers.dev/)

## Repository

- [GitHub Repo](https://github.com/jyotsna06/cf_ai_AIAgents)
