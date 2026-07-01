# Live Sources — WebFetch these for current, authoritative detail

Cached docs go stale. Fetch these when the user asks for "latest"/"current" info, when a model id or price is in question, or when a binding isn't documented in this skill.

## OpenAI platform docs
- API reference: https://platform.openai.com/docs/api-reference
- Chat Completions: https://platform.openai.com/docs/api-reference/chat
- Responses API: https://platform.openai.com/docs/api-reference/responses
- Structured outputs: https://platform.openai.com/docs/guides/structured-outputs
- Function calling: https://platform.openai.com/docs/guides/function-calling
- Reasoning models: https://platform.openai.com/docs/guides/reasoning
- Streaming: https://platform.openai.com/docs/api-reference/chat-streaming
- Prompt caching: https://platform.openai.com/docs/guides/prompt-caching
- Models list & pricing: https://platform.openai.com/docs/models  •  https://openai.com/api/pricing
- Embeddings: https://platform.openai.com/docs/guides/embeddings
- Error codes: https://platform.openai.com/docs/guides/error-codes

## Official SDK repositories (authoritative for language bindings)
- Python: https://github.com/openai/openai-python
- Node/TypeScript: https://github.com/openai/openai-node
- Go: https://github.com/openai/openai-go
- Java: https://github.com/openai/openai-java
- Ruby: https://github.com/openai/openai-ruby
- .NET / C#: https://github.com/openai/openai-dotnet  •  Azure: https://github.com/Azure/azure-sdk-for-net (Azure.AI.OpenAI)
- PHP (community standard, no official SDK): https://github.com/openai-php/client

## OpenAI-compatibility docs for common endpoints
- Ollama: https://github.com/ollama/ollama/blob/main/docs/openai.md
- vLLM: https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html
- llama.cpp server: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- LM Studio: https://lmstudio.ai/docs/app/api/endpoints/openai
- Text Generation Inference: https://huggingface.co/docs/text-generation-inference/en/messages_api
- LiteLLM (proxy over many backends): https://docs.litellm.ai/docs/
- Groq: https://console.groq.com/docs/openai
- Together: https://docs.together.ai/docs/openai-api-compatibility
- Fireworks: https://docs.fireworks.ai/tools-sdks/openai-compatibility
- OpenRouter: https://openrouter.ai/docs
- DeepSeek: https://api-docs.deepseek.com/
- xAI: https://docs.x.ai/docs/api-reference
- Azure OpenAI: https://learn.microsoft.com/azure/ai-services/openai/reference

When fetching, prefer the official domain over blog posts, and confirm the exact base-URL path and model ids — these change.
