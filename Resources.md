# Resources
While you can certainly use MCP servers and functions to access resources, since one of the key use cases of frags is
data extraction, it was obvious for Frags to have a native way to load resources.

The resources model in Frags is simple: a resource loader is assigned to a Runner, and the plan is almost entirely
oblivious of how the files are loaded. From the plan point of view, all resource loaders have the same interface.

## FileResourceLoader
It's the default resource loader in the CLI, and allows you to access the local file system.

**BEWARE Security concern:** do not use this resource loader in internet accessible or shared applications! This
resource loader will  load any file described in a plan.

## BytesResourceLoader
This resource loader, to be used mostly in integrations scenarios, allows the plan to load a file that has already been
loaded into memory by the integration layer.

## MultiResourceLoader
Is an aggregation loader in which a plan can define which sub-loader to use using the `loader` parameter.

## CLI
The CLI uses the `FileResourceLoader` by default. To load a resource into the LLM context, use the `resources` block,
as in:
```yaml
sessions:
  basic_extraction:
    prompt: extract the patient details details from the attached discharge note
    nextPhasePrompt: also these visit details
    resources:
      - identifier: discharge.pdf
```

## Go
To instantiate a runner with a given resource loader:
```go
runner := frags.NewRunner[frags.ProgMap](sm, frags.NewFileResourceLoader(dir), ai)
```
and in the session, reference the resource loader by:
```go
session.Resources = []frags.Resource{
    {
        Identifier: "patient.pdf",
    },
}
```

To implement your own resource loader, implement the
[`frags.ResourceLoader` interface](https://github.com/theirish81/frags/blob/main/resource_loader.go).

## Caveats and limitations
The nature of the usable resources depends on the LLM implementation.
* Gemini supports most type of document files
* ChatGPT supports PDF files
* Ollama currently supports only text files