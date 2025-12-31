# Transformers
This functionality may feel updated in an year or two, but the truth is nowadays most MCP servers are *remedial
wrappers* around REST APIs, and provide bloated information that an LLM may find difficult to use, or the mere size
of it may pollute the context to the point of making them unusable.
Transformers are a way to sanitize the MCP data before it is made available to LLMs.

Transformers are defined outside the realm of sessions, and are triggered by hooks.

Transformers main language is [JSONata](https://jsonata.org/), but scripting is also available if the Frags
implementation enables it.

## YAML
This example sanitizes GitHub pull request data:
```yaml
transformers:
  - name: cleanup_atlassian
    onFunctionOutput: search_pull_requests
    jsonata: |-
      items.{
        "title": title,
        "state": state,
        "url": html_url,
        "author": user.login
      }
```
* **onFunctionOutput:** defines that the transformer will trigger at/on the output of the `search_pull_requests` function.
  Another option is `onFunctionInput` to manipulate function inputs.
* **jsonata:** defines the [JSONata](https://jsonata.org/) expression to apply to the output.

## Go
Same as the YAML version, nothing special here.