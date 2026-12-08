
# Installation & Setup Guide

## 1. Overview

This guide explains the initial setup requirements for the AI Receptionist Automation project.

## 2. Prerequisites

Before starting, make sure you have:

- An n8n Cloud account or self-hosted n8n instance.
- A Telegram Bot.
- An AI provider API key.
- Access to the integrations required by the imported workflows.

## 3. Environment Setup

### Step 1: Create an n8n Instance

1. Sign in to your n8n account.
2. Create a new workflow.
3. Prepare the required credentials.

### Step 2: Configure Telegram

1. Create a Telegram Bot using BotFather.
2. Obtain the bot token.
3. Configure Telegram credentials in n8n.
4. Connect the Telegram trigger to the workflow.

### Step 3: Configure AI Provider

1. Obtain an API key from your AI provider.
2. Add the credentials in n8n.
3. Configure the AI Agent with the appropriate model.

## 4. Workflow Import

1. Export the workflow JSON files from the original n8n instance.
2. Open your destination n8n instance.
3. Import the JSON workflow.
4. Configure credentials.
5. Verify node connections.

## 5. Testing

Verify the following:

- Telegram receives incoming messages.
- AI Agent generates appropriate responses.
- Appointment booking works correctly.
- Human handoff works correctly.
- Arabic and English responses are supported.

## 6. Security

- Never publish API keys.
- Never commit credentials.
- Use secure credential storage.
- Avoid uploading real patient information.

## 7. Deployment Notes

This guide describes the initial setup process.

Exact credential configurations, environment variables, and deployment requirements should be updated after validating the exported workflows.
