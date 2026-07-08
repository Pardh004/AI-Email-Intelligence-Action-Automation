# AI Email Intelligence & Action Automation

An AI-powered email automation workflow built with n8n and Google Gemini that understands incoming emails, extracts structured information, routes messages based on context, creates calendar events, generates AI reply drafts, and uses human approval before sending replies.

## Overview

Managing emails is not just about reading messages. Some emails are urgent, some contain events, some only need a quick summary, and others require a reply.

This workflow was built to automatically understand incoming emails and take different actions based on their content.

Instead of applying the same automation to every email, the workflow uses AI to extract structured information and intelligently route each message.

## Workflow Architecture

![AI Email Intelligence N8N Workflow](AI%20Email%20Intelligence%20N8N%20Workflow.jpeg)

The workflow follows this architecture:

Incoming Email Trigger  
↓  
Email Relevance Filter  
↓  
AI Email Information Extractor + Gemini AI Model  
↓  
Intelligent Email Router  
↓  

High Priority → Send High Priority Alert

Calendar Event → Create Google Calendar Event → Send Calendar Confirmation

Low / General Priority → Send General Email Summary

Reply Required → AI Reply Generator → Human Approval → Reply to Original Email

## How the Workflow Works

### 1. Incoming Email Detection

The Gmail Trigger checks for new incoming emails and passes the email metadata and content into the workflow.

### 2. Email Relevance Filtering

The Email Relevance Filter prevents workflow-generated emails and self-sent messages from being processed again.

This helps avoid automation loops.

### 3. AI Email Information Extraction

Google Gemini analyzes the sender, subject, and email content.

The Information Extractor converts the email into structured data:

- Category
- Priority
- Summary
- Sender
- Action Required
- Event Name
- Event Date
- Event Time
- Reply Requirement

Relative dates such as "tomorrow", "this Friday", and "next Monday" are converted into actual calendar dates using the current date as context.

### 4. Intelligent Email Routing

The extracted information is passed to an intelligent Switch router.

The workflow can route a single email through multiple branches when multiple conditions are true.

For example, an email can be:

- High Priority
- A Calendar Event
- Reply Required

All three actions can be triggered from the same email.

### 5. High Priority Email Alerts

Emails classified as high priority automatically generate an alert email.

The alert contains:

- Email summary
- Sender
- Required action
- Category
- Event information, when available

## High Priority Alert Output

![High Priority Email Alert Output](High%20Priority%20Email%20Alert%20Output.jpeg)

### 6. Automatic Calendar Event Creation

When both an event date and event time are detected, the workflow automatically creates a Google Calendar event.

The event includes:

- Event name
- Start time
- End time
- Email summary
- Required action
- Sender information

The workflow only creates calendar events when both the date and time are available.

This prevents the automation from inventing event times.

After successful event creation, a confirmation email is automatically generated.

## Calendar Event Confirmation

![Calendar Event Confirmation Output](Calendar%20Event%20Confirmation%20Output.jpeg)

### 7. General Email Summaries

Low-priority and general emails are converted into short structured summaries.

The summary includes:

- Category
- Email summary
- Sender
- Required action
- Priority

This provides a quick understanding of the email without manually reading the complete message.

### 8. AI Reply Generation

If the AI detects that an email requires a reply, the Reply Required branch is activated.

Google Gemini generates a contextual reply draft using the extracted email information.

The AI is instructed to:

- Keep the reply natural and concise
- Respond directly to the required action
- Avoid inventing commitments or availability
- Ask for clarification when information is missing
- Generate only the reply content

### 9. Human-in-the-Loop Approval

The AI-generated reply is not sent automatically.

The workflow sends an approval email containing:

- Original sender
- Email summary
- Required action
- Suggested AI reply

The user can choose:

- Approve & Send
- Reject

Only after approval does the workflow continue to the Gmail Reply node.

## AI Reply Approval Output

![AI Reply Approval Output](AI%20Reply%20Approval%20Output.jpeg)

### 10. Reply to the Original Email

After approval, the workflow uses the original Gmail Message ID to reply directly to the original email conversation.

This keeps the response inside the existing Gmail thread instead of creating a new email.

## Tech Stack

- n8n — Workflow orchestration and automation
- Google Gemini 2.5 Flash — Email understanding and AI reply generation
- Gmail — Email trigger, alerts, summaries, approval, and replies
- Google Calendar — Automatic event creation
- Luxon DateTime — Date parsing, timezone handling, and event time formatting

## Key Features

- AI-powered email classification
- Structured email information extraction
- Priority-based intelligent routing
- Multi-branch workflow execution
- High-priority email alerts
- Automatic Google Calendar event creation
- Relative date understanding
- General email summaries
- AI-generated contextual reply drafts
- Human-in-the-loop approval
- Approve or reject AI replies
- Reply to the original Gmail thread
- Self-email loop protection
- Context-aware automation decisions

## Safety and Usage Note

The workflow is intentionally kept inactive by default.

A Gmail Trigger connected to a high-volume primary inbox may process a large number of incoming emails and consume AI model usage or workflow execution limits.

For testing and demonstration, it is recommended to use a controlled inbox, Gmail filters, or specific labels before activating the workflow continuously.

AI-generated replies are protected by a human approval step and are not automatically sent without user confirmation.

## Setup

1. Import `workflow.json` into n8n.
2. Configure Gmail OAuth2 credentials.
3. Configure Google Calendar OAuth2 credentials.
4. Connect a Google Gemini Chat Model.
5. Replace placeholder email addresses with your own email address.
6. Select the required Google Calendar.
7. Review the Email Relevance Filter conditions.
8. Test the workflow using controlled test emails.
9. Keep the workflow inactive until the Gmail Trigger and usage limits are properly configured.

## Workflow File

The sanitized n8n workflow is available in:

`workflow.json`

Credential references, personal email addresses, webhook identifiers, and instance metadata have been removed from the public workflow file.

## Project Status

Completed and tested successfully.

The workflow was tested with:

- High-priority emails
- Casual and low-priority emails
- Calendar event emails
- Relative event dates
- Emails requiring replies
- AI-generated reply drafts
- Human approval and rejection controls
- Approved replies to original Gmail conversations

## Future Improvements

- Gmail label-based trigger filtering
- Dedicated email automation inbox
- Email category analytics dashboard
- Persistent email action logging
- Custom reply tone selection
- Approval through Telegram or Slack
- Email attachment understanding
- Multiple calendar support
- User-defined priority rules
