## AI Assistants

Create an assistant that answers directly or gets help from one or more
configured AI agents. AI Assistants supplies the runtime. You can display it
on a page with [AI Chatbot](https://github.com/backdrop-contrib/ai_chatbot).

## Set up an assistant

1. Install AI Assistants and AI Agents, then configure your AI provider.
2. With `administer site configuration`, open **AI Assistants**
   (`admin/config/ai/ai-assistants`) and select **Add AI assistant**.
3. Set a label and system prompt. Select **Direct answer model**. The model
   also applies to backing agents and overrides their model settings.
4. Use **Route mode** to choose a direct answer or agent-backed routing.
   Select a **Primary backing agent** or **Additional backing agents** as
   needed. Set **Allowed roles** to limit who can use the assistant. An
   empty selection allows any role.
5. Set **Thread storage** to session, database, or none. For database storage,
   set **Thread TTL** in seconds to expire old threads. Zero keeps threads
   without a time limit.

## Use and troubleshoot

- Place an AI Chatbot block and select the assistant, or integrate
  `ai_assistants_send()` in custom code. See
  [ai_assistants.api.php](https://github.com/backdrop-contrib/ai_assistants/blob/1.x-1.x/ai_assistants.api.php)
  for extension hooks.
- If a user cannot send a message, check **Allowed roles** and test as that
  user role.
- If an agent-backed route fails, check the assistant's model, selected agents,
  and each agent's tools. Use a model that supports the required operations.
- If earlier messages are unavailable, check the thread storage mode and
  database thread TTL.
