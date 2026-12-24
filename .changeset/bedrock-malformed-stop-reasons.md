---
'@tanstack/ai-bedrock': patch
---

Report the Bedrock Converse stop reasons `malformed_tool_use` and `malformed_model_output` as an error with that code in `chat()`, `structuredOutput`, and `structuredOutputStream`. Before, the run ended with a clean `stop`, and the adapter's `structuredOutput` returned the malformed input as the result.
