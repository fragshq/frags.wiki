# Phases
Sometimes the output for an entire [[session|Sessions]] is too large for the output token limitations of the LLM. Other
times, even if the size of the output is compatible, the LLM happens to be too concise. For this purpose it's possible
to split a [[session|Sessions]] session into multiple phases.

Phases share the session context, and are the result of consecutive interactions. Each phase operates on a specific
subset of the [[schema|Schema]] assigned to the session. This approach is quite useful when a high level of detail in
the already  acquired context is useful for subsequent phases.

## YAML
In this example, the session is split into two phases which will run consecutively. `nextPhasePrompt` is used as the
prompt of the second phase (and third, and fourth and so on).
```yaml
sessions:
  s1:
    prompt: obtain and organize the required information about lions
    nextPhasePrompt: also these pieces of information
schema:
  type: object
  required:
    - classification
    - other_family_members
  properties:
    classification:
      x-session: s1
      x-phase: 0
      description: the classification of the animal
      type: object
      required:
        - scientific_name
        - common_name
        - taxonomy
      properties:
        scientific_name:
          type: string
        common_name:
          type: string
        taxonomy:
          type: object
          description: the full taxonomy of the animal
          required:
            - kingdom
            - phylum
            - class
            - order
          properties:
            kingdom:
              type: string
            phylum:
              type: string
            class:
              type: string
            order:
              type: string
            family:
              type: string
            genus:
              type: string
            species:
              type: string
    other_family_member:
      type: array
      x-session: s1
      x-phase: 1
      description: other animals of the same family
      items:
        type: string
```

## Go
Same example as above, but in Go.
```go
sm := frags.NewSessionManager()
	sm.Sessions = frags.Sessions{
		"s1": frags.Session{
			Prompt:          "obtain and organize the required information about lions",
			NextPhasePrompt: "also these pieces of information",
		},
	}
	session := "s1"
	sm.Schema = &frags.Schema{
		Type:     "object",
		Required: []string{"classification", "other_family_members"},
		Properties: map[string]*frags.Schema{
			"classification": {
				Type:     "object",
				XSession: &session,
				XPhase:   0,
				Required: []string{"scientific_name", "common_name", "taxonomy"},
				Properties: map[string]*frags.Schema{
					"scientific_name": {Type: "string"},
					"common_name":     {Type: "string"},
					"taxonomy": {
						Type:     "object",
						Required: []string{"kingdom", "phylum", "class", "order", "family", "genus", "species"},
						Properties: map[string]*frags.Schema{
							"kingdom": {Type: "string"},
							"phylum":  {Type: "string"},
							"class":   {Type: "string"},
							"order":   {Type: "string"},
							"family":  {Type: "string"},
							"genus":   {Type: "string"},
							"species": {Type: "string"},
						},
					},
				}},
			"other_family_members": {

				Type:     "array",
				XSession: &session,
				XPhase:   1,
				Items:    &frags.Schema{Type: "string"},
			},
		},
	}
```