 # Internet Search
 Some LLM providers offer special internal tools to perform web searches. Contrary to other tools, in which the agent
 is required to actually execute the functions, internet search happens behind the scenes. Clearly not all LLMs provide
 this service, so enabling it can cause varying results depending on the provider.
 
## YAML
Simply declare a tool with type `internet_search`.
```yaml
    tools:
      - type: internet_search
```

## Notes
* Among the existing LLMs available for Frags, only `Gemini` and `ChatGPT` support this feature.
* It seems that Internet Search and structured results don't go well together. Perform the searches in `prePrompt` and
  and have `prompt` doing the data preparation.