In LangChain, a Chat Model is a specific type of language model designed for conversations rather than just completing a single sentence.

* `Input/Output Style`: Unlike standard LLMs that take "plain text," Chat Models take a list of messages as input and return a message as output.
* `Message Roles`: It uses three main types of roles to understand context:
     * System Message: Tells the AI how to behave (e.g., "You are a helpful sous-chef").
     * Human Message: What you (the user) type.
     * AI Message: What the model says back.
* `Context Memory`: Because it accepts a list of messages, it is built to remember the "history" of the conversation so it doesn't forget what you said two turns ago.
* `Under the Hood`: While most modern models (like GPT-4 or Cohere’s Command) are technically text-based, LangChain's Chat Model interface wraps them so they are easier to use for building chatbots.

Refer to the section to see available chat models for different LLMs - https://docs.langchain.com/oss/python/integrations/chat
<br>Here we will use `ChatCohere` as we want to interact with cohere model.
<br>click on the model to get more details - https://docs.langchain.com/oss/python/integrations/chat/cohere
