# PreCalls
Sometimes there's no point in relying on the LLM to call functions **you already know** must be called for a certain
task. It's pointless to rely on the LLM decision, it wastes tokens, time, and the innate unreliability of LLMs can be
entirely avoided. For this reasons, pre-calls exist. Pre-calls are a way to invoke functions before the LLM gets
involved.

## YAML
It's as simple as:
```yaml
sessions:
  s1:
    preCalls:
      - name: postgres_query
        description: list all users
        args:
          query: select * from users
    prompt: fit the results in the schema
```
The results will be injected in the LLM context before the prompt happens.

## Go
There's nothing specific for the Go implementation. Simply recreate the preCalls structure with code.

## Notes
Notice how there's no `tools` section. PreCalls have access **to the entire function scope** and do not require explicit
enablement in the session. The `tools` simply controls the visibility of the functions for the LLM.