
# AI Receptionist - System Architecture

## 1. Project Overview

The AI Receptionist is an AI-powered virtual assistant designed to automate patient communication and appointment management for clinics.

The system is built using n8n and an AI Agent, with Telegram as the current communication channel.

## 2. System Architecture

```mermaid
flowchart TD
    A[Patient] --> B[Telegram Bot]
    B --> C[n8n Workflow]
    C --> D[AI Agent]
    D --> E{Request Type}
    E -->|Appointment| F[Appointment Booking]
    E -->|Human Assistance| G[Human Handoff]
    E -->|General Inquiry| H[AI Response]
    F --> I[Booking Confirmation]
    G --> J[Human Support]
    H --> K[Patient Response]
    I --> B
    J --> B
    K --> B
```

## 3. Core Components

### Communication Layer
- Telegram Bot
- Receives patient messages
- Sends automated responses

### Automation Engine
- n8n workflow automation
- Processes incoming messages
- Executes business logic
- Connects external services

### AI Processing Layer
- AI Agent
- Understands patient requests
- Generates contextual responses
- Supports Arabic and English

### Appointment Management
- Collects appointment details
- Processes booking requests
- Handles booking confirmations

### Human Handoff
- Identifies requests requiring human assistance
- Transfers cases to human staff
- Supports escalation workflows

## 4. Main Workflow

1. Patient sends a message through Telegram.
2. n8n receives the incoming message.
3. AI Agent processes the request.
4. The request is classified.
5. Appointment requests enter the booking workflow.
6. Requests requiring human assistance enter the handoff workflow.
7. The system responds to the patient.

## 5. Current Implementation Status

| Component | Status |
|---|---|
| Telegram Integration | Implemented |
| AI Agent | Implemented |
| Appointment Booking | Working |
| Human Handoff | Working |
| Arabic / English Support | Implemented |

## 6. Future Improvements

- Additional communication channels
- Advanced monitoring and logging
- Automated appointment reminders
- Production deployment
- Automated testing

## 7. Architecture Notes

This document describes the current high-level architecture.

Detailed workflow configurations and integration specifications will be documented separately.
