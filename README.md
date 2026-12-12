# Build with Moh Bilingual AI Chatbot

An n8n workflow for a portfolio chatbot that responds in Arabic and English, remembers project requirements between messages, and prepares a project brief. Completed briefs can be sent to the site owner via Telegram.

[Try the live assistant on Build with Moh](https://buildwithmoh.pages.dev/)

## Import and configure

1. Import [workflow.json](workflow.json) into an n8n instance with Data Tables and the Groq Chat Model node.
2. Create a Data Table with two string columns, `sessionId` and `history`. Select that table in both **Load Conversation** and **Save Conversation**.
3. In **Chat Webhook**, select your own Header Auth credential. Keep its value in your server-side integration. In **Groq Chat Model**, select your own Groq credential and a model available to your account.
4. In **Notify Owner on Telegram**, select your own Telegram Bot credential and set the recipient Chat ID. Disable the node if you do not need Telegram notifications.
5. Update the portfolio details in **Human-Like AI Agent**. If using your own site, replace the contact form URL there and in **Validate Agent Response**.
6. Test with sample data before publishing the workflow. Your server-side chat endpoint should send a JSON object with `message` and a stable `sessionId` to the webhook, and read `reply` from the response.

## Example

```json
{
  "sessionId": "fa418f0a-d533-4ed6-ba28-86ea45e00693",
  "message": "I need a Flutter app"
}
```

The assistant should respond in English and ask for any missing project details. Reuse the same session ID for follow-up messages in the same conversation.

The export ships inactive with blank account-specific selections. The website implementation and its deployment settings are configured separately.
